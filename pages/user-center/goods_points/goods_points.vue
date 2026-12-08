<template>
	<view class="gp-page">
		<!-- 顶部月份切换 -->
		<view class="gp-month-bar">
			<view class="gp-month-arrow" @tap="prev_month">
				<text class="gp-arrow-ic">‹</text>
			</view>
			<picker mode="date" fields="month" :value="month_value" @change="on_month_change">
				<view class="gp-month-label">{{ current_month_label }}</view>
			</picker>
			<view class="gp-month-arrow" @tap="next_month">
				<text class="gp-arrow-ic">›</text>
			</view>
			<view v-if="!is_current_month" class="gp-month-reset" @tap="reset_month">本月</view>
		</view>

		<!-- 汇总卡 -->
		<view class="gp-header">
			<view class="gp-header-title">商品积分明细</view>
			<view class="gp-header-stat">
				<view class="gp-stat-item">
					<view class="gp-stat-num">{{ list.length }}</view>
					<view class="gp-stat-label">记录条数</view>
				</view>
				<view class="gp-stat-item">
					<view class="gp-stat-num">{{ total_points }}</view>
					<view class="gp-stat-label">累计积分</view>
				</view>
				<view class="gp-stat-item">
					<view class="gp-stat-num">{{ positive_count }}</view>
					<view class="gp-stat-label">获得次数</view>
				</view>
			</view>
		</view>

		<!-- Loading / 空 -->
		<view v-if="loading" class="gp-loading">
			<view class="gp-spinner"></view>
			<text class="gp-loading-text">加载中...</text>
		</view>
		<view v-else-if="list.length === 0" class="gp-empty">
			<text class="gp-empty-icon">📭</text>
			<text class="gp-empty-text">{{ current_month_label }} 暂无积分记录</text>
		</view>

		<!-- 列表 -->
		<view v-else class="gp-list">
			<view class="gp-card" v-for="(item, idx) in list" :key="item.id || idx">
				<view class="gp-card-left" :class="gp_points_sign(item)"></view>
				<view class="gp-card-body">
					<view class="gp-card-title">{{ item.username ||   ('积分记录 #' + (item.id || idx + 1)) }}</view>
					<view class="gp-card-meta">
						<text class="gp-meta-ic">🏷</text>
						<text class="gp-meta-text">{{ type_text(item) }}</text>
						<text v-if="item.gid" class="gp-meta-text"> · 商品ID: {{ item.gid }}</text>
					</view>
					<view class="gp-card-time">{{ format_time(item.add_time) }}</view>
				</view>
				<view class="gp-card-points" :class="gp_points_sign(item)">
					<text class="gp-points-val">{{ item.points || 0 }}</text>
					<text class="gp-points-lbl">分</text>
				</view>
			</view>
		</view>

		<view class="gp-footer" v-if="!loading && list.length > 0">— 本月记录已全部加载 —</view>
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
		total_points() {
			var sum = 0;
			for (var i = 0; i < this.list.length; i++) {
				sum += Number(this.list[i].points || 0);
			}
			return sum;
		},
		positive_count() {
			var n = 0;
			for (var i = 0; i < this.list.length; i++) {
				if (Number(this.list[i].points || 0) > 0) n++;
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
				url: app.globalData.get_request_url('Manager', 'GoodsPoints'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str
				},
				dataType: 'json',
				success: (res) => {
					console.log('GoodsPoints/Manager 原始返回:', res.data);

					// 兼容多种返回结构
					// 1) res.data 直接是数组
					// 2) { code, msg, data: [...] }
					// 3) { code, msg, data: { data: [...] } }
					// 4) { code, msg, data: { list: [...] } }
					var arr = [];
					var raw = res.data;
					if (Array.isArray(raw)) {
						arr = raw;
					} else if (raw && Array.isArray(raw.data)) {
						arr = raw.data;
					} else if (raw && raw.data && Array.isArray(raw.data.data)) {
						arr = raw.data.data;
					} else if (raw && raw.data && Array.isArray(raw.data.list)) {
						arr = raw.data.list;
					}

					if (arr.length > 0) {
						console.log('GoodsPoints/Manager 首条字段:', JSON.stringify(arr[0]));
						console.log('GoodsPoints/Manager 解析条数:', arr.length);
					} else {
						console.log('GoodsPoints/Manager 未解析到数组，res.data =', JSON.stringify(raw).slice(0, 300));
					}

					this.setData({ list: arr.slice(), loading: false });
				},
				fail: (err) => {
					console.log('GoodsPoints/Manager 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				},
				complete: () => {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		// 积分正负号样式
		gp_points_sign(item) {
			var v = Number(item.points || 0);
			if (v > 0) return 'gp-positive';
			if (v < 0) return 'gp-negative';
			return 'gp-zero';
		},
		points_prefix(item) {
			var v = Number(item.points || 0);
			return v > 0 ? '+' : '';
		},

		// 类型文字
		type_text(item) {
			var t = item.type || item.point_type || item.action || '';
			var map = {
				'add': '获得积分',
				'sub': '扣除积分',
				'consume': '消费积分',
				'reward': '奖励积分',
				'practice': '练习奖励',
				'test': '测试积分',
				'sign': '签到奖励',
				'sign_in': '签到奖励',
				'admin': '管理员调整'
			};
			if (t && map[t]) return map[t];
			if (t) return t;
			var v = Number(item.points || 0);
			return v >= 0 ? '获得积分' : '扣除积分';
		},

		// 时间格式化
		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			// 秒级时间戳
			if (n < 10000000000) n = n * 1000;
			var d = new Date(n);
			if (isNaN(d.getTime())) return ts;
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()) + ' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		}
	}
};
</script>

<style>
.gp-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 月份切换 */
.gp-month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx; margin: 24rpx 24rpx 0;
	border-radius: 16rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.04);
}
.gp-month-arrow {
	width: 60rpx; height: 60rpx; border-radius: 50%;
	background: #f5f5f7; display: flex; align-items: center; justify-content: center;
}
.gp-month-arrow:active { background: #ebebef; }
.gp-arrow-ic { font-size: 44rpx; color: #303133; font-weight: bold; line-height: 1; }
.gp-month-label { font-size: 32rpx; font-weight: bold; color: #303133; padding: 6rpx 40rpx; }
.gp-month-reset {
	margin-left: 16rpx; padding: 8rpx 20rpx;
	font-size: 24rpx; color: #c8161d; font-weight: bold;
	background: rgba(200,22,29,0.1); border-radius: 24rpx;
}

/* Header */
.gp-header {
	background: linear-gradient(135deg, #cf202d, #a90f16);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(200,22,29,0.25);
	margin-top: 16rpx;
}
.gp-header-title { color: #fff; font-size: 30rpx; font-weight: bold; }
.gp-header-stat {
	display: flex; justify-content: space-around;
	margin-top: 24rpx; background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 20rpx 0;
}
.gp-stat-item { text-align: center; }
.gp-stat-num { color: #fff; font-size: 36rpx; font-weight: bold; }
.gp-stat-label { color: rgba(255,255,255,0.85); font-size: 22rpx; margin-top: 4rpx; }

/* Loading / Empty */
.gp-loading, .gp-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.gp-spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #c8161d; border-radius: 50%;
	animation: gp-spin 0.8s linear infinite;
}
@keyframes gp-spin { to { transform: rotate(360deg); } }
.gp-loading-text, .gp-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.gp-empty-icon { font-size: 88rpx; }

/* List */
.gp-list { padding: 24rpx 24rpx 0; }
.gp-card {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	display: flex; align-items: stretch;
}
.gp-card-left {
	width: 8rpx; border-radius: 8rpx; margin-right: 20rpx; flex-shrink: 0;
}
.gp-card-left.gp-positive { background: linear-gradient(180deg, #ff6a00, #cf202d); }
.gp-card-left.gp-negative { background: linear-gradient(180deg, #909399, #606266); }
.gp-card-left.gp-zero { background: #dcdfe6; }

.gp-card-body { flex: 1; min-width: 0; display: flex; flex-direction: column; justify-content: center; }
.gp-card-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.gp-card-meta { display: flex; align-items: center; margin-top: 8rpx; }
.gp-meta-ic { font-size: 24rpx; margin-right: 6rpx; }
.gp-meta-text { font-size: 24rpx; color: #909399; }
.gp-card-time { font-size: 22rpx; color: #b0b3bb; margin-top: 10rpx; }

.gp-card-points { flex-shrink: 0; text-align: right; margin-left: 10rpx; align-self: center; }
.gp-card-points.gp-positive .gp-points-val { color: #cf202d; }
.gp-card-points.gp-positive .gp-points-lbl { color: #cf202d; }
.gp-card-points.gp-negative .gp-points-val { color: #606266; }
.gp-card-points.gp-negative .gp-points-lbl { color: #606266; }
.gp-card-points.gp-zero .gp-points-val { color: #909399; }
.gp-card-points.gp-zero .gp-points-lbl { color: #909399; }
.gp-points-val { font-size: 34rpx; font-weight: bold; }
.gp-points-lbl { font-size: 22rpx; margin-left: 2rpx; }

.gp-footer {
	text-align: center; font-size: 24rpx; color: #c0c4cc;
	padding: 40rpx 0 20rpx;
}
</style>
