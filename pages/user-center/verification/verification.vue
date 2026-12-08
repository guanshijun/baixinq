<template>
	<view class="verify-page">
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
		<view class="verify-header">
			<view class="verify-header-stat">
				<view class="stat-item">
					<view class="stat-num">{{ list.length }}</view>
					<view class="stat-label">核验次数</view>
				</view>
				<view class="stat-item" v-if="total_score > 0">
					<view class="stat-num">{{ total_score }}</view>
					<view class="stat-label">总积分</view>
				</view>
				<view class="stat-item" v-if="pass_count > 0">
					<view class="stat-num">{{ pass_count }}</view>
					<view class="stat-label">通过次数</view>
				</view>
			</view>
		</view>

		<!-- 列表 -->
		<view v-if="loading" class="verify-loading">
			<view class="spinner"></view>
			<text class="loading-text">加载中...</text>
		</view>

		<view v-else-if="list.length === 0" class="verify-empty">
			<text class="empty-icon">✅</text>
			<text class="empty-text">本月暂无核验记录</text>
		</view>

			<view v-else class="verify-list">
			<view class="verify-card" v-for="(item, idx) in list" :key="item.id || idx" @tap="go_detail(list[idx])">
				<view class="card-top">
					<view class="card-no">#{{ list.length - idx }}</view>
					<view class="card-title">{{ item.disease || item.scene_name || item.title || item.name || ('核验 #' + (item.id || idx + 1)) }}</view>
					<view class="card-status" :class="'status-' + status_of(item)">
						{{ status_text(item) }}
					</view>
				</view>
				<view class="card-body">
					<view class="card-meta" v-if="item.score">
						<text class="meta-icon">⭐</text>
						<text class="meta-text">得分：{{ item.score }}</text>
					</view>
					<view class="card-meta" v-if="item.member_name">
						<text class="meta-icon">👤</text>
						<text class="meta-text">{{ item.member_name }}</text>
					</view>
					<view class="card-meta" v-if="item.member_address">
						<text class="meta-icon">📍</text>
						<text class="meta-text">{{ item.member_address }}</text>
					</view>
					<view class="card-meta" v-if="item.audit">
						<text class="meta-icon">🔍</text>
						<text class="meta-text">{{ item.audit }}</text>
					</view>
				</view>
				<view class="card-foot">
					<text class="card-time">{{ format_time(item.add_time) }}</text>
					<text class="card-arrow">›</text>
				</view>
			</view>
		</view>

		<view class="verify-footer" v-if="!loading && list.length > 0">— 本月记录已全部加载 —</view>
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
			selected_year: 0,
			selected_month: 0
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
		total_score() {
			var sum = 0;
			for (var i = 0; i < this.list.length; i++) {
				var v = Number(this.list[i].score || 0);
				if (v) sum += v;
			}
			return sum;
		},
		pass_count() {
			var n = 0;
			for (var i = 0; i < this.list.length; i++) {
				if (this.status_of(this.list[i]) === 'pass') n++;
			}
			return n;
		}
	},
	onLoad() {
		var now = new Date();
		this.selected_year = now.getFullYear();
		this.selected_month = now.getMonth() + 1;

		try {
			var info = app.globalData.get_user_cache_info ? app.globalData.get_user_cache_info() : null;
			this.mobile = (info && info.mobile) ? info.mobile : '';
		} catch (e) {}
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
			var v = e.detail.value;
			var parts = v.split('-');
			if (parts.length === 2) {
				this.setData({ selected_year: Number(parts[0]), selected_month: Number(parts[1]) });
				this.fetch_list();
			}
		},

		fetch_list(is_refresh) {
			if (!is_refresh) this.setData({ loading: true });

			var month_str = this.selected_year + '-' + (this.selected_month < 10 ? '0' + this.selected_month : this.selected_month);

			uni.request({
				url: app.globalData.get_request_url('index', 'MemberAnswer'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str
				},
				dataType: 'json',
				success: (res) => {
					console.log('MemberAnswer/index 原始返回:', res.data);

					// 兼容多种返回结构：
					// 1) res.data 直接是数组
					// 2) { code, msg, data: [...] }
					// 3) { code, msg, data: { data: [...] } }  （ApiDataReturn + DataReturn 双层）
					var arr = [];
					var raw = res.data;
					if (Array.isArray(raw)) {
						arr = raw;
					} else if (raw && Array.isArray(raw.data)) {
						arr = raw.data;
					} else if (raw && raw.data && Array.isArray(raw.data.data)) {
						arr = raw.data.data;
					} else if (raw && raw.data && raw.data.list && Array.isArray(raw.data.list)) {
						arr = raw.data.list;
					}

					if (arr.length > 0) {
						console.log('MemberAnswer 首条字段:', JSON.stringify(arr[0]));
						console.log('MemberAnswer 解析条数:', arr.length);
					} else {
						console.log('MemberAnswer 未解析到数组，res.data =', JSON.stringify(raw).slice(0, 300));
					}

					this.setData({ list: arr.slice(), loading: false });
				},
				fail: (err) => {
					console.log('MemberAnswer 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				},
				complete: () => {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		// 状态：1 通过 / 0 未通过（兼容多种字段名）
		status_of(item) {
			if (!item) return 'unknown';
			var v = item.status;
			if (v === undefined || v === null || v === '') v = item.is_pass;
			if (v === undefined || v === null || v === '') v = item.passed;
			if (v === undefined || v === null || v === '') v = item.result;
			if (v === 1 || v === '1' || v === true || v === 'pass' || v === '通过') return 'pass';
			if (v === 0 || v === '0' || v === false || v === 'fail' || v === '未通过') return 'fail';
			// 无状态字段时，有 score 视为通过
			if (v === undefined || v === null || v === '') {
				return (Number(item.score) > 0) ? 'pass' : 'unknown';
			}
			return 'unknown';
		},
		status_text(item) {
			var s = this.status_of(item);
			if (s === 'pass') return '已通过';
			if (s === 'fail') return '未通过';
			return '待核验';
		},

		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			var d = new Date(n * 1000);
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return pad(d.getMonth() + 1) + '-' + pad(d.getDate()) + ' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		},

		go_detail(item) {
			if (!item || !item.id) {
				app.globalData.showToast('缺少记录 ID');
				return;
			}
			uni.navigateTo({
				url: '/pages/user-center/verification/verdetail?id=' + item.id
			});
		}
	}
};
</script>

<style>
.verify-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 月份筛选 */
.month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx; margin: 24rpx 24rpx 0;
	border-radius: 16rpx;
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
	font-size: 24rpx; color: #137333; font-weight: bold;
	background: rgba(30,142,62,0.1); border-radius: 24rpx;
}

/* Header */
.verify-header {
	background: linear-gradient(135deg, #1e8e3e, #137333);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 16rpx; margin: 24rpx 24rpx 0;
	box-shadow: 0 8rpx 24rpx rgba(30, 142, 62, 0.25);
}
.verify-header-stat {
	display: flex; justify-content: space-around;
	background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 24rpx 0;
}
.stat-item { text-align: center; }
.stat-num { color: #fff; font-size: 40rpx; font-weight: bold; }
.stat-label { color: rgba(255,255,255,0.85); font-size: 24rpx; margin-top: 4rpx; }

/* Loading / Empty */
.verify-loading, .verify-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #1e8e3e; border-radius: 50%;
	animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text, .empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.empty-icon { font-size: 88rpx; }

/* List */
.verify-list { padding: 24rpx 24rpx 0; }
.verify-card {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	border-left: 6rpx solid #1e8e3e;
}
.card-top { display: flex; align-items: center; margin-bottom: 16rpx; }
.card-no {
	background: #1e8e3e; color: #fff; font-size: 22rpx;
	padding: 4rpx 14rpx; border-radius: 20rpx; margin-right: 16rpx;
	flex-shrink: 0;
}
.card-title { flex: 1; font-size: 30rpx; font-weight: bold; color: #303133; }

.card-status {
	flex-shrink: 0; font-size: 22rpx; padding: 4rpx 14rpx; border-radius: 20rpx;
	margin-left: 12rpx;
}
.status-pass { background: #e6f4ea; color: #137333; }
.status-fail { background: #fce8e6; color: #c5221f; }
.status-unknown { background: #f1f3f4; color: #5f6368; }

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

.verify-footer {
	text-align: center; font-size: 24rpx; color: #c0c4cc;
	padding: 40rpx 0 20rpx;
}
</style>
