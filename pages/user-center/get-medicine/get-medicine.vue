<template>
	<view class="gm-page">
		<!-- 顶部月份筛选 -->
		<view class="gm-month-bar">
			<view class="gm-month-switch" @tap="prev_month">
				<text class="gm-month-arrow">‹</text>
			</view>
			<picker mode="date" fields="month" :value="month_value" @change="on_month_change" class="gm-month-picker">
				<view class="gm-month-label">{{ current_month_label }}</view>
			</picker>
			<view class="gm-month-switch" @tap="next_month">
				<text class="gm-month-arrow">›</text>
			</view>
			<view v-if="!is_current_month" class="gm-month-reset" @tap="reset_month">本月</view>
		</view>

		<!-- 头部汇总 -->
		<view class="gm-header">
			<view class="gm-header-stat">
				<view class="gm-stat-item">
					<view class="gm-stat-num">{{ list.length }}</view>
					<view class="gm-stat-label">拿药次数</view>
				</view>
				<view class="gm-stat-item" v-if="total_seconds > 0">
					<view class="gm-stat-num">{{ format_seconds_short(total_seconds) }}</view>
					<view class="gm-stat-label">总时长</view>
				</view>
				<view class="gm-stat-item" v-if="total_score > 0">
					<view class="gm-stat-num">{{ total_score }}</view>
					<view class="gm-stat-label">总积分</view>
				</view>
			</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="gm-loading">
			<view class="gm-spinner"></view>
			<text class="gm-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="list.length === 0" class="gm-empty">
			<text class="gm-empty-icon">💊</text>
			<text class="gm-empty-text">本月暂无拿药记录</text>
		</view>

		<!-- 列表 -->
		<view v-else class="gm-list">
			<view class="gm-card" v-for="(item, idx) in list" :key="item.id || idx" @tap="open_detail(list[idx])">
				<view class="gm-card-left"></view>
				<view class="gm-card-body">
					<view class="gm-card-title">{{ item.member_name || item.goods_title || item.title || ('拿药记录 #' + (item.id || idx + 1)) }}</view>
					<view class="gm-card-meta" >
						<text class="gm-meta-icon">⏱</text>
						<text class="gm-meta-text"> {{item.address}} </text>
					</view>
					<view class="gm-card-foot">
						<text class="gm-card-time">{{ format_time(item.add_time) }}</text>
						<text class="gm-card-arrow">›</text>
					</view>
				</view>
				<view class="gm-item-badge" v-if="item.score || item.like_count || item.point">
					{{ item.score || item.like_count || item.point }}分
				</view>
			</view>
		</view>

		<view class="gm-footer" v-if="!loading && list.length > 0">— 本月记录已全部加载 —</view>

		<!-- 纯 CSS 右侧弹层 -->
		<view class="gm-mask" :class="{ show: show_popup }" @tap="close_detail"></view>
		<view class="gm-panel" :class="{ show: show_popup }">
			<view class="gm-panel-header">
				<text class="gm-panel-title">拿药详情</text>
				<text class="gm-panel-close" @tap="close_detail">✕</text>
			</view>
			<scroll-view scroll-y class="gm-panel-body">
				<view class="gm-section">
					<view class="gm-row" v-if="popup_item">
						<text class="gm-label">药品名称</text>
						<text class="gm-val">{{ popup_item.goods_name || popup_item.title || '-' }}</text>
					</view>
					<view class="gm-row" v-if="popup_item && (popup_item.seconds || popup_item.duration || popup_item.training_time)">
						<text class="gm-label">训练时长</text>
						<text class="gm-val">{{ format_seconds(popup_item.seconds || popup_item.duration || popup_item.training_time) }}</text>
					</view>
					<view class="gm-row" v-if="popup_item && (popup_item.score || popup_item.like_count || popup_item.point)">
						<text class="gm-label">获得积分</text>
						<text class="gm-val">{{ popup_item.score || popup_item.like_count || popup_item.point }} 分</text>
					</view>
					<view class="gm-row" v-if="popup_item && popup_item.add_time">
						<text class="gm-label">时间</text>
						<text class="gm-val">{{ format_time(popup_item.add_time) }}</text>
					</view>
				</view>

				<!-- 答题数据 -->
				<view class="gm-section" v-if="answer_rows.length">
					<view class="gm-sec-title">答题记录</view>
					<view class="gm-answer-card" v-for="(row, ri) in answer_rows" :key="ri">
						
						<view class="gm-answer-a"  >题目：   {{ row.title }}</view>
						<view class="gm-answer-a"  >分数： {{ row.like_count }}</view>
					</view>
				</view>
				<view v-else-if="popup_item && !answer_rows.length" class="gm-empty-tip">暂无答题数据</view>
			</scroll-view>
		</view>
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
			selected_month: 0,
			show_popup: false,
			popup_item: null,
			answer_rows: []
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
				url: app.globalData.get_request_url('Manager', 'Training'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str
				},
				dataType: 'json',
				success: (res) => {
					console.log('Training/Manager 原始返回:', res.data);

					// 兼容多种返回结构：
					// 1) res.data 直接是数组
					// 2) { code, msg, data: [...] }
					// 3) { code, msg, data: { data: [...] } }  （ApiDataReturn + DataReturn 双层）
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
						console.log('Training 首条字段:', JSON.stringify(arr[0]));
						console.log('Training 解析条数:', arr.length);
					} else {
						console.log('Training 未解析到数组，res.data =', JSON.stringify(raw).slice(0, 300));
					}

					this.setData({ list: arr.slice(), loading: false });
				},
				fail: (err) => {
					console.log('Training/Manager 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				},
				complete: () => {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		// 详情弹层
		open_detail(item) {
			console.log('open_detail:', item);
			if (!item) return;
			this.setData({
				popup_item: item,
				answer_rows: this.parse_answer(item.answer),
				show_popup: true
			});
		},
		close_detail() {
			this.setData({ show_popup: false });
			setTimeout(() => this.setData({ popup_item: null, answer_rows: [] }), 300);
		},
		// 后端已 unserialize answer，这里兼容数组/对象/字符串结构
		parse_answer(ans) {

			//console.log('parse_answer 原始:', ans);
			
			var rows = [];
			if (!ans) return rows;
			if (Array.isArray(ans)) {
				for (var i = 0; i < ans.length; i++) {
					var it = ans[i];
					if (it && typeof it === 'object') {
						rows.push(it);
					} else {
						rows.push({ answer: String(it) });
					}
				}
			} else if (typeof ans === 'object') {
				for (var k in ans) {
					rows.push({ q: k, answer: String(ans[k]) });
				}
			} else {
				rows.push({ answer: String(ans) });
			}
			return rows;
		},

		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			if (n < 10000000000) n = n * 1000;
			var d = new Date(n);
			if (isNaN(d.getTime())) return ts;
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()) + ' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		},
		format_seconds(s) {
			var n = Number(s) || 0;
			if (!n) return '';
			if (n < 60) return n + '秒';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			return m + '分' + (sec > 0 ? sec + '秒' : '');
		},
		format_seconds_short(s) {
			var n = Number(s) || 0;
			if (!n) return '0';
			if (n < 60) return n + 's';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			if (sec === 0) return m + '分';
			return m + '分' + sec + '秒';
		}
	}
};
</script>

<style>
.gm-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 月份筛选 */
.gm-month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx; margin: 24rpx 24rpx 0;
	border-radius: 16rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.04);
}
.gm-month-switch {
	width: 60rpx; height: 60rpx; border-radius: 50%;
	background: #f5f5f7; display: flex; align-items: center; justify-content: center;
}
.gm-month-switch:active { background: #ebebef; }
.gm-month-arrow { font-size: 44rpx; color: #303133; font-weight: bold; line-height: 1; }
.gm-month-picker { flex: 1; text-align: center; }
.gm-month-label {
	font-size: 32rpx; font-weight: bold; color: #303133;
	padding: 6rpx 0;
}
.gm-month-reset {
	margin-left: 16rpx; padding: 8rpx 20rpx;
	font-size: 24rpx; color: #c8161d; font-weight: bold;
	background: rgba(200,22,29,0.1); border-radius: 24rpx;
}

/* Header */
.gm-header {
	background: linear-gradient(135deg, #cf202d, #a90f16);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(200,22,29,0.25);
	margin-top: 16rpx;
}
.gm-header-stat {
	display: flex; justify-content: space-around;
	background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 24rpx 0;
}
.gm-stat-item { text-align: center; }
.gm-stat-num { color: #fff; font-size: 40rpx; font-weight: bold; }
.gm-stat-label { color: rgba(255,255,255,0.85); font-size: 24rpx; margin-top: 4rpx; }

/* Loading / Empty */
.gm-loading, .gm-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.gm-spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #c8161d; border-radius: 50%;
	animation: gm-spin 0.8s linear infinite;
}
@keyframes gm-spin { to { transform: rotate(360deg); } }
.gm-loading-text, .gm-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.gm-empty-icon { font-size: 88rpx; }

/* List */
.gm-list { padding: 24rpx 24rpx 0; }
.gm-card {
	display: flex; align-items: center;
	background: #fff; border-radius: 20rpx;
	padding: 28rpx; margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.gm-card-left {
	width: 6rpx; align-self: stretch;
	background: linear-gradient(180deg, #cf202d, #a90f16);
	border-radius: 6rpx; margin-right: 20rpx; flex-shrink: 0;
}
.gm-card-body { flex: 1; min-width: 0; }
.gm-card-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.gm-card-meta { display: flex; align-items: center; margin-top: 10rpx; }
.gm-meta-icon { font-size: 24rpx; margin-right: 6rpx; }
.gm-meta-text { font-size: 24rpx; color: #909399; }
.gm-card-foot {
	display: flex; align-items: center; justify-content: space-between;
	margin-top: 14rpx; padding-top: 14rpx; border-top: 1rpx dashed #eee;
}
.gm-card-time { font-size: 22rpx; color: #b0b3bb; }
.gm-card-arrow { font-size: 36rpx; color: #ccc; }

.gm-item-badge {
	align-self: center; flex-shrink: 0;
	margin-left: 16rpx;
	min-width: 56rpx; text-align: center;
	padding: 10rpx 16rpx; border-radius: 12rpx;
	font-size: 24rpx; font-weight: bold; color: #c8161d;
	background: rgba(200,22,29,0.08);
	border: 1rpx solid rgba(200,22,29,0.2);
}

.gm-footer {
	text-align: center; font-size: 24rpx; color: #c0c4cc;
	padding: 40rpx 0 20rpx;
}

/* ===== 右侧弹层 ===== */
.gm-mask {
	position: fixed; top: 0; left: 0; right: 0; bottom: 0;
	background: rgba(0,0,0,0); z-index: 99; pointer-events: none;
	transition: background 0.3s;
}
.gm-mask.show { background: rgba(0,0,0,0.4); pointer-events: auto; }
.gm-panel {
	position: fixed; top: 0; right: 0; bottom: 0;
	width: 80%; background: #fff;
	z-index: 100; transform: translateX(100%);
	transition: transform 0.3s ease-out;
	display: flex; flex-direction: column;
}
.gm-panel.show { transform: translateX(0); }

.gm-panel-header {
	display: flex; align-items: center; justify-content: space-between;
	padding: 40rpx 32rpx 24rpx; border-bottom: 1rpx solid #f0f0f0; flex-shrink: 0;
}
.gm-panel-title { font-size: 34rpx; font-weight: bold; color: #303133; }
.gm-panel-close { font-size: 40rpx; color: #909399; padding: 10rpx 20rpx; }
.gm-panel-body { flex: 1; padding: 24rpx 28rpx; }

.gm-section { margin-bottom: 32rpx; }
.gm-row {
	display: flex; justify-content: space-between; align-items: flex-start;
	padding: 14rpx 0; border-bottom: 1rpx solid #f7f7f8;
}
.gm-label { font-size: 26rpx; color: #909399; flex-shrink: 0; margin-right: 16rpx; }
.gm-val { font-size: 26rpx; color: #303133; text-align: right; flex: 1; word-break: break-all; }

.gm-sec-title {
	font-size: 26rpx; font-weight: bold; color: #c8161d; padding-bottom: 16rpx;
	display: flex; align-items: center;
}
.gm-sec-title::before {
	content: ''; display: inline-block; width: 6rpx; height: 26rpx;
	background: linear-gradient(180deg, #cf202d, #a90f16);
	border-radius: 4rpx; margin-right: 12rpx;
}

.gm-answer-card {
	background: #fafbfc; border-radius: 16rpx; padding: 20rpx 24rpx;
	margin-bottom: 16rpx; border: 1rpx solid #f0f0f2;
}
.gm-answer-q { font-size: 26rpx; font-weight: bold; color: #303133; }
.gm-answer-a { font-size: 26rpx; color: #606266; margin-top: 8rpx; }
.gm-empty-tip { text-align: center; padding: 40rpx 0; font-size: 26rpx; color: #c0c4cc; }
</style>
