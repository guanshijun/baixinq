<template>
	<view class="gk-page">
		<!-- 顶部月份切换 -->
		<view class="gk-month-bar">
			<view class="gk-month-arrow" @tap="prev_month">
				<text class="gk-arrow-ic">‹</text>
			</view>
			<picker mode="date" fields="month" :value="month_value" @change="on_month_change">
				<view class="gk-month-label">{{ current_month_label }}</view>
			</picker>
			<view class="gk-month-arrow" @tap="next_month">
				<text class="gk-arrow-ic">›</text>
			</view>
			<view v-if="!is_current_month" class="gk-month-reset" @tap="reset_month">本月</view>
		</view>

		<!-- 汇总卡 -->
		<view class="gk-header">
			<view class="gk-header-title">商品练习</view>
			<view class="gk-header-stat">
				<view class="gk-stat-item">
					<view class="gk-stat-num">{{ poin_list.length }}</view>
					<view class="gk-stat-label">练习商品数</view>
				</view>
				<view class="gk-stat-item">
					<view class="gk-stat-num">{{ total_points }}</view>
					<view class="gk-stat-label">累计积分</view>
				</view>
				<view class="gk-stat-item">
					<view class="gk-stat-num">{{ month_short }}</view>
					<view class="gk-stat-label">练习月份</view>
				</view>
			</view>
		</view>

		<!-- Loading / 空 -->
		<view v-if="loading" class="gk-loading">
			<view class="gk-spinner"></view>
			<text class="gk-loading-text">加载中...</text>
		</view>
		<view v-else-if="poin_list.length === 0" class="gk-empty">
			<text class="gk-empty-icon">📚</text>
			<text class="gk-empty-text">{{ current_month_label }} 暂无练习数据</text>
		</view>

		<!-- 列表 -->
		<view v-else class="gk-list">
			<view class="gk-card" v-for="(item, idx) in poin_list" :key="item.gid || idx" @tap="go_detail(item)">
				<view class="gk-card-no">#{{ idx + 1 }}</view>
				<view class="gk-card-body">
					<view class="gk-card-name">{{ item.goods_name || ('商品 #' + (item.gid || idx + 1)) }}</view>
					<view class="gk-card-meta">
						<text class="gk-meta-ic">🏷</text>
						<text class="gk-meta-text">商品ID：{{ item.gid }}</text>
					</view>
				</view>
				<view class="gk-card-points">
					<text class="gk-points-val">+{{ item.points || 0 }}</text>
					<text class="gk-points-lbl">分</text>
				</view>
			</view>
		</view>
	</view>
</template>

<script>

var app = getApp();
export default {
		data() {
		return {
			mobile: '',
			selected_year: 0,
			selected_month: 0,
			loading: true,
			gk_data: {},
			poin_list: []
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
		month_short() {
			return this.selected_year + '.' + (this.selected_month < 10 ? '0' + this.selected_month : this.selected_month);
		},
		is_current_month() {
			var d = new Date();
			return this.selected_year === d.getFullYear() && this.selected_month === d.getMonth() + 1;
		},
		total_points() {
			// goods_total 是后端给的总积分，或从 goods_list 累加
			var t = Number(this.gk_data.goods_total || 0);
			if (!t && this.poin_list.length > 0) {
				for (var i = 0; i < this.poin_list.length; i++) {
					t += Number(this.poin_list[i].points || 0);
				}
			}
			return t;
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
		this.fetch_data();
	},
	methods: {
		prev_month() {
			var y = this.selected_year;
			var m = this.selected_month - 1;
			if (m < 1) { m = 12; y -= 1; }
			this.setData({ selected_year: y, selected_month: m });
			this.fetch_data();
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
			this.fetch_data();
		},
		reset_month() {
			var now = new Date();
			this.setData({ selected_year: now.getFullYear(), selected_month: now.getMonth() + 1 });
			this.fetch_data();
		},
		on_month_change(e) {
			var v = e.detail.value;
			var parts = v.split('-');
			if (parts.length === 2) {
				this.setData({ selected_year: Number(parts[0]), selected_month: Number(parts[1]) });
				this.fetch_data();
			}
		},

		fetch_data() {
			this.setData({ loading: true });
			var month_str = this.selected_year + '-' + (this.selected_month < 10 ? '0' + this.selected_month : this.selected_month);

			uni.request({
				url: app.globalData.get_request_url('Test', 'GoodsPoints'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str
				},
				dataType: 'json',
				success: (res) => {
					console.log('GoodsPoints/Test 原始返回:', res.data);
					var raw = res.data;

					// 真实结构: { code:0, data:{ goods_list:[...], goods_total:N, record:{...} } }
					var d = raw.data || {};
					var arr = [];
					if (Array.isArray(d.goods_list)) {
						arr = d.goods_list;
					} else if (d.goods_list && typeof d.goods_list === 'object') {
						for (var k in d.goods_list) arr.push(d.goods_list[k]);
					} else if (Array.isArray(d)) {
						arr = d;
					}

					console.log('GoodsPoints 解析 goods_list:', arr.length, arr);

					this.setData({
						gk_data: d,
						poin_list: arr.slice(),
						loading: false
					});
				},
				fail: (err) => {
					console.log('GoodsPoints/Test 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				}
			});
		},

		go_detail(item) {
			console.log('点击商品练习:', item);
			if (!item || !item.gid) {
				app.globalData.showToast('缺少商品ID');
				return;
			}
			// 暂未接详情页，先提示
			app.globalData.showToast(item.name || '商品详情页待接入', 'success');
		}
	}
};
</script>

<style>
.gk-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 月份切换 */
.gk-month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx; margin: 24rpx 24rpx 0;
	border-radius: 16rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.04);
}
.gk-month-arrow {
	width: 60rpx; height: 60rpx; border-radius: 50%;
	background: #f5f5f7; display: flex; align-items: center; justify-content: center;
}
.gk-month-arrow:active { background: #ebebef; }
.gk-arrow-ic { font-size: 44rpx; color: #303133; font-weight: bold; line-height: 1; }
.gk-month-label { font-size: 32rpx; font-weight: bold; color: #303133; padding: 6rpx 40rpx; }
.gk-month-reset {
	margin-left: 16rpx; padding: 8rpx 20rpx;
	font-size: 24rpx; color: #c8161d; font-weight: bold;
	background: rgba(200,22,29,0.1); border-radius: 24rpx;
}

/* Header */
.gk-header {
	background: linear-gradient(135deg, #cf202d, #a90f16);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(200,22,29,0.25);
	margin-top: 16rpx;
}
.gk-header-title { color: #fff; font-size: 30rpx; font-weight: bold; }
.gk-header-stat {
	display: flex; justify-content: space-around;
	margin-top: 24rpx; background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 20rpx 0;
}
.gk-stat-item { text-align: center; }
.gk-stat-num { color: #fff; font-size: 36rpx; font-weight: bold; }
.gk-stat-label { color: rgba(255,255,255,0.85); font-size: 22rpx; margin-top: 4rpx; }

/* Loading / Empty */
.gk-loading, .gk-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.gk-spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #c8161d; border-radius: 50%;
	animation: gk-spin 0.8s linear infinite;
}
@keyframes gk-spin { to { transform: rotate(360deg); } }
.gk-loading-text, .gk-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.gk-empty-icon { font-size: 88rpx; }

/* List */
.gk-list { padding: 24rpx 24rpx 0; }
.gk-card {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	border-left: 6rpx solid #c8161d;
	display: flex; align-items: center;
}
.gk-card-no {
	background: #c8161d; color: #fff; font-size: 22rpx;
	padding: 4rpx 14rpx; border-radius: 20rpx; margin-right: 20rpx;
	flex-shrink: 0;
}
.gk-card-body { flex: 1; min-width: 0; }
.gk-card-name { font-size: 30rpx; font-weight: bold; color: #303133; }
.gk-card-meta { display: flex; align-items: center; margin-top: 10rpx; }
.gk-meta-ic { font-size: 24rpx; margin-right: 6rpx; }
.gk-meta-text { font-size: 24rpx; color: #909399; }
.gk-card-points { flex-shrink: 0; text-align: right; margin-left: 10rpx; }
.gk-points-val { font-size: 32rpx; font-weight: bold; color: #c8161d; }
.gk-points-lbl { font-size: 22rpx; color: #c8161d; margin-left: 2rpx; }
.gk-card-arrow { font-size: 40rpx; color: #ccc; font-weight: 300; margin-left: 10rpx; }
</style>
