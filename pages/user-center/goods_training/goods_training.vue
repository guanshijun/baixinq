<template>
	<view class="training-page">
		<!-- 顶部月份筛选 -->
		<view class="month-bar">
			<view class="month-switch" @tap="prev_month">
				<text class="month-arrow">‹</text>
			</view>
			<picker mode="date" fields="month" :value="month_value" @change="on_month_change" class="month-picker">
				<view class="month-label">{{ current_month_label }}</view>
			</picker>
			<view class="month-switch" @tap="next_month">
				<text class="month-arrow">›</text>
			</view>
			<view v-if="!is_current_month" class="month-reset" @tap="reset_month">本月</view>
		</view>

		<!-- 头部汇总 -->
		<view class="training-header">
			<view class="training-header-stat">
				<view class="stat-item">
					<view class="stat-num">{{ list.length }}</view>
					<view class="stat-label">训练次数</view>
				</view>
				<view class="stat-item" v-if="total_seconds > 0">
					<view class="stat-num">{{ format_seconds_short(total_seconds) }}</view>
					<view class="stat-label">总时长</view>
				</view>
				<view class="stat-item" v-if="total_score > 0">
					<view class="stat-num">{{ total_score }}</view>
					<view class="stat-label">总积分</view>
				</view>
			</view>
		</view>

		<!-- 列表 -->
		<view v-if="loading" class="training-loading">
			<view class="spinner"></view>
			<text class="loading-text">加载中...</text>
		</view>

		<view v-else-if="list.length === 0" class="training-empty">
			<text class="empty-icon">📋</text>
			<text class="empty-text">本月暂无训练记录</text>
		</view>

		<view v-else class="training-list">
			<view class="training-card" v-for="(item, idx) in list" :key="item.id || idx"
				@tap="go_detail(list[idx])">
				<view class="card-top">
					<view class="card-no">#{{ list.length - idx }}</view>
					<view class="card-goods">{{ item.goods_name || item.goods_title || item.title || ('训练 #' + (item.id || idx + 1)) }}</view>
				</view>
				<view class="card-body">
					<view class="card-meta" v-if="item.seconds || item.duration || item.training_time">
						<text class="meta-icon">⏱</text>
						<text class="meta-text">{{ format_seconds(item.seconds || item.duration || item.training_time) }}</text>
					</view>
					<view class="card-meta" v-if="item.score || item.like_count || item.point">
						<text class="meta-icon">⭐</text>
						<text class="meta-text">{{ (item.score || item.like_count || item.point) }} 分</text>
					</view>
					<view class="card-meta" v-if="item.member_name || item.name">
						<text class="meta-icon">👤</text>
						<text class="meta-text">{{ item.member_name || item.name }}</text>
					</view>
					<view class="card-meta" v-if="item.address || item.store">
						<text class="meta-icon">📍</text>
						<text class="meta-text">{{ item.address || item.store }}</text>
					</view>
				</view>
				<view class="card-foot">
					<text class="card-time">{{ format_time(item.add_time) }}</text>
					<text class="card-arrow">›</text>
				</view>
			</view>
		</view>

		<view class="training-footer" v-if="!loading && list.length > 0">— 本月记录已全部加载 —</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			list: [],
			loading: true,
			mobile: '',
			disease_id: '',
			// 月份选择
			selected_year: 0,
			selected_month: 0   // 1-12
		};
	},
	computed: {
		month_value() {
			var y = this.selected_year;
			var m = this.selected_month;
			if (!y) {
				var d = new Date();
				y = d.getFullYear();
				m = d.getMonth() + 1;
			}
			return y + '-' + (m < 10 ? '0' + m : m);
		},
		current_month_label() {
			return this.selected_year + '年' + this.selected_month + '月';
		},
		is_current_month() {
			var d = new Date();
			return this.selected_year === d.getFullYear() && this.selected_month === d.getMonth() + 1;
		},
		total_seconds() {
			var sum = 0;
			for (var i = 0; i < this.list.length; i++) {
				var v = Number(this.list[i].seconds || this.list[i].duration || this.list[i].training_time || 0);
				if (v) sum += v;
			}
			return sum;
		},
		total_score() {
			var sum = 0;
			for (var i = 0; i < this.list.length; i++) {
				var v = Number(this.list[i].score || this.list[i].like_count || this.list[i].point || 0);
				if (v) sum += v;
			}
			return sum;
		}
	},
	onLoad(options) {
		var now = new Date();
		this.selected_year = now.getFullYear();
		this.selected_month = now.getMonth() + 1;

		try {
			var info = app.globalData.get_user_cache_info ? app.globalData.get_user_cache_info() : null;
			this.mobile = (info && info.mobile) ? info.mobile : '';
		} catch (e) {}
		this.disease_id = options.id || options.category_id || '';
		this.fetch_list();
	},
	onPullDownRefresh() {
		this.fetch_list(true);
	},
	methods: {
		// 月份切换
		prev_month() {
			var y = this.selected_year;
			var m = this.selected_month - 1;
			if (m < 1) { m = 12; y -= 1; }
			this.setData({ selected_year: y, selected_month: m });
			this.fetch_list();
		},
		next_month() {
			var y = this.selected_year;
			var m = this.selected_month + 1;
			if (m > 12) { m = 1; y += 1; }
			var now = new Date();
			if (y > now.getFullYear() || (y === now.getFullYear() && m > now.getMonth() + 1)) {
				app.globalData.showToast('不能超过当前月份');
				return;
			}
			this.setData({ selected_year: y, selected_month: m });
			this.fetch_list();
		},
		reset_month() {
			var now = new Date();
			this.setData({ selected_year: now.getFullYear(), selected_month: now.getMonth() + 1 });
			this.fetch_list();
		},
		on_month_change(e) {
			// e.detail.value = '2026-09'
			var v = e.detail.value;
			var parts = v.split('-');
			if (parts.length === 2) {
				this.setData({ selected_year: Number(parts[0]), selected_month: Number(parts[1]) });
				this.fetch_list();
			}
		},
		format_seconds_short(s) {
			var n = Number(s) || 0;
			if (!n) return '0';
			if (n < 60) return n + 's';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			if (sec === 0) return m + '分';
			return m + '分' + sec + '秒';
		},

		fetch_list(is_refresh) {
			if (!is_refresh) this.setData({ loading: true });

			// 后端需要支持 month 参数才能跨月查询
			var month_str = this.selected_year + '-' + (this.selected_month < 10 ? '0' + this.selected_month : this.selected_month);

			uni.request({
				url: app.globalData.get_request_url('Index', 'GoodsTraining'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str   // 如 '2026-09'
				},
				dataType: 'json',
				success: (res) => {
					console.log('GoodsTraining/Index 原始返回:', res.data);
					if (res.data.code == 0) {
						var data = res.data.data;
						var arr = Array.isArray(data) ? data : ((data && Array.isArray(data.list)) ? data.list : []);
						if (arr.length > 0) {
							console.log('GoodsTraining 首条字段:', JSON.stringify(arr[0]));
						}
						this.setData({ list: arr.slice(), loading: false });
					} else {
						app.globalData.showToast(res.data.msg || '获取失败');
						this.setData({ loading: false });
					}
				},
				fail: (err) => {
					console.log('GoodsTraining 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				},
				complete: () => {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			var d = new Date(n * 1000);
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return pad(d.getMonth() + 1) + '-' + pad(d.getDate()) + ' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		},

		format_seconds(s) {
			var n = Number(s) || 0;
			if (!n) return '';
			if (n < 60) return n + '秒';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			return m + '分' + (sec > 0 ? sec + '秒' : '');
		},

		go_detail(item) {
			console.log('点击训练记录:', item);
			if (!item || !item.id) {
				app.globalData.showToast('缺少记录 ID');
				return;
			}
			uni.navigateTo({
				url: '/pages/user-center/goods_training/get_training?id=' + item.id
			});
		}
	}
};
</script>

<style>
.training-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* Header */
.month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx;
	border-radius: 16rpx; margin-bottom: 16rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.04);
}
.month-switch {
	width: 60rpx; height: 60rpx; border-radius: 50%;
	background: #f5f5f7; display: flex; align-items: center; justify-content: center;
}
.month-switch:active { background: #ebebef; }
.month-arrow { font-size: 44rpx; color: #303133; font-weight: bold; line-height: 1; }
.month-picker { flex: 1; text-align: center; }
.month-label {
	font-size: 32rpx; font-weight: bold; color: #303133;
	padding: 6rpx 0;
}
.month-reset {
	margin-left: 16rpx; padding: 8rpx 20rpx;
	font-size: 24rpx; color: #c8161d; font-weight: bold;
	background: rgba(200,22,29,0.1); border-radius: 24rpx;
}

.training-header {
	background: linear-gradient(135deg, #cf202d, #a90f16);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 16rpx;
	box-shadow: 0 8rpx 24rpx rgba(200, 22, 29, 0.25);
}
.training-header-stat {
	display: flex; justify-content: space-around;
	margin-top: 32rpx; background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 24rpx 0;
}
.stat-item { text-align: center; }
.stat-num { color: #fff; font-size: 40rpx; font-weight: bold; }
.stat-label { color: rgba(255,255,255,0.85); font-size: 24rpx; margin-top: 4rpx; }

/* Loading / Empty */
.training-loading, .training-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #c8161d; border-radius: 50%;
	animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text, .empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.empty-icon { font-size: 88rpx; }

/* List */
.training-list { padding: 24rpx 24rpx 0; }
.training-card {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	border-left: 6rpx solid #c8161d;
}
.card-top { display: flex; align-items: center; margin-bottom: 16rpx; }
.card-no {
	background: #c8161d; color: #fff; font-size: 22rpx;
	padding: 4rpx 14rpx; border-radius: 20rpx; margin-right: 16rpx;
	flex-shrink: 0;
}
.card-goods { flex: 1; font-size: 30rpx; font-weight: bold; color: #303133; }

.card-body { display: flex; flex-wrap: wrap; gap: 12rpx 28rpx; margin-bottom: 16rpx; }
.card-meta { display: flex; align-items: center; }
.meta-icon { font-size: 26rpx; margin-right: 6rpx; }
.meta-text { font-size: 26rpx; color: #606266; }

.card-foot {
	display: flex; justify-content: space-between; align-items: center;
	padding-top: 12rpx; border-top: 1rpx solid #f0f0f0;
}
.card-time { font-size: 24rpx; color: #909399; }
.card-arrow { font-size: 40rpx; color: #ccc; font-weight: 300; }

.training-footer {
	text-align: center; font-size: 24rpx; color: #c0c4cc;
	padding: 40rpx 0 20rpx;
}
</style>
