<template>
	<view class="pf-page">
		<!-- 顶部月份筛选 -->
		<view class="pf-month-bar">
			<view class="pf-month-switch" @tap="prev_month">
				<text class="pf-month-arrow">‹</text>
			</view>
			<picker mode="date" fields="month" :value="month_value" @change="on_month_change" class="pf-month-picker">
				<view class="pf-month-label">{{ current_month_label }}</view>
			</picker>
			<view class="pf-month-switch" @tap="next_month">
				<text class="pf-month-arrow">›</text>
			</view>
			<view v-if="!is_current_month" class="pf-month-reset" @tap="reset_month">本月</view>
		</view>

		<!-- 顶部汇总 -->
		<view class="pf-header">
			<view class="pf-header-title">专业知识学习</view>
			<view class="pf-search">
				<view class="pf-search-box">
					<text class="pf-search-icon">🔍</text>
					<input class="pf-search-input" :value="keyword" placeholder="请输入店员姓名查询"
						placeholder-class="pf-search-ph" confirm-type="search"
						@input="on_keyword_input" @confirm="do_search" />
					<text class="pf-search-clear" v-if="keyword" @tap="clear_search">✕</text>
				</view>
				<view class="pf-search-btn" @tap="do_search">查询</view>
			</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="pf-loading">
			<view class="pf-spinner"></view>
			<text class="pf-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="list.length === 0" class="pf-empty">
			<text class="pf-empty-icon">📚</text>
			<text class="pf-empty-text">{{ current_month_label }} 暂无学习记录</text>
		</view>

		<!-- 列表 -->
		<view v-else class="pf-list">
			<view class="pf-card" v-for="(item, idx) in list" :key="item.id || idx" @tap="open_detail(list[idx])">
				<view class="pf-card-thumb">
					<text class="pf-card-play">▶</text>
				</view>
				<view class="pf-card-body">
					<view class="pf-card-title">{{ item.store || '专业知识视频' }}</view>
					<view class="pf-card-meta" v-if="item.username">
						<text class="pf-meta-icon">👤</text>
						<text class="pf-meta-text">{{ item.username }}</text>
					</view>
					<view class="pf-card-foot">
						<text class="pf-card-time">{{ format_time(item.add_time) }}</text>
					</view>
				</view>
				<view class="pf-card-count" v-if="get_detail_count(item) > 0">
					<text class="pf-count-num">{{ get_detail_count(item) }}</text>
					<text class="pf-count-label">次</text>
				</view>
			</view>
		</view>

		<view class="pf-footer" v-if="!loading && list.length > 0">— 本月记录已全部加载 —</view>

		<!-- 右侧详情弹层 -->
		<view class="pf-mask" :class="{ show: show_popup }" @tap="close_detail"></view>
		<view class="pf-panel" :class="{ show: show_popup }">
			<view class="pf-panel-header">
				<text class="pf-panel-title">学习详情</text>
				<text class="pf-panel-close" @tap="close_detail">✕</text>
			</view>
			<scroll-view scroll-y class="pf-panel-body">
				<view class="pf-section" v-if="popup_item && popup_item.detail" >

					<view class="pf-row" v-for="(item, idx) in popup_item.detail"  :key=" idx">
						<text class="pf-label">{{item.title || item.name || '-'}} </text>
						<text class="pf-val">学习时长: {{ format_duration(item.play_time) }}</text>
					</view>
					
					
					
					
				</view>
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
			all_list: [],
			keyword: '',
			loading: true,
			mobile: '',
			selected_year: 0,
			selected_month: 0,
			show_popup: false,
			popup_item: null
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
			var parts = e.detail.value.split('-');
			if (parts.length === 2) {
				this.setData({ selected_year: Number(parts[0]), selected_month: Number(parts[1]) });
				this.fetch_list();
			}
		},

		fetch_list(is_refresh) {
			if (!is_refresh) this.setData({ loading: true });

			var month_str = this.selected_year + '-' + (this.selected_month < 10 ? '0' + this.selected_month : this.selected_month);

			uni.request({
				url: app.globalData.get_request_url('Get', 'Profession'),
				method: 'POST',
				data: {
					mobile: this.mobile,
					month: month_str
				},
				dataType: 'json',
				success: (res) => {
					
					console.log('raw:', res.data);



					var arr = [];
					var raw = res.data;

					// 逐层尝试找数组
					if (Array.isArray(raw)) {
						arr = raw;
						console.log('命中: raw 是数组');
					} else if (raw && Array.isArray(raw.data)) {
						arr = raw.data;
						console.log('命中: raw.data 是数组');
					} else if (raw && raw.data && Array.isArray(raw.data.data)) {
						arr = raw.data.data;
						console.log('命中: raw.data.data 是数组');
					} else if (raw && raw.data && Array.isArray(raw.data.list)) {
						arr = raw.data.list;
						console.log('命中: raw.data.list 是数组');
					} else {
						console.log('未命中数组，尝试从 raw.data 里找 keys:', Object.keys((raw && raw.data) || {}));
					}

					console.log('最终解析条数:', arr.length);
					if (arr.length > 0) {
						console.log('首条:', JSON.stringify(arr[0]));
					} else {
						console.log('完整返回体:', JSON.stringify(raw));
					}

					this.all_list = arr;
					this.apply_filter();
					this.setData({ loading: false });
				},
				fail: (err) => {
					console.log('Profession/Get 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				},
				complete: () => {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		// ========== 店员查询（当月数据前端过滤） ==========
		on_keyword_input(e) {
			var val = (e && e.detail && e.detail.value) || '';
			this.setData({ keyword: val });
			// 清空输入时自动恢复全部
			if (!val) this.apply_filter();
		},
		do_search() {
			this.apply_filter();
		},
		clear_search() {
			this.setData({ keyword: '' });
			this.apply_filter();
		},
		apply_filter() {
			var kw = (this.keyword || '').trim();
			var src = Array.isArray(this.all_list) ? this.all_list : [];
			var result;
			if (!kw) {
				result = src.slice();
			} else {
				result = src.filter(function (it) {
					var name = it.username || '';
					var store = it.store || '';
					return name.indexOf(kw) !== -1 || store.indexOf(kw) !== -1;
				});
			}
			this.setData({ list: result });
		},

		// 统计 detail 观看次数（兼容数组 / JSON 字符串）
		get_detail_count(item) {
			if (!item) return 0;
			var d = item.detail;
			if (Array.isArray(d)) return d.length;
			if (typeof d === 'string' && d) {
				try {
					var p = JSON.parse(d);
					if (Array.isArray(p)) return p.length;
				} catch (e) {}
			}
			return 0;
		},

		// 点击记录：打开详情弹层
		open_detail(item) {
			console.log('item:', item);
			if (!item) return;
			this.setData({ popup_item: item, show_popup: true });
		},
		close_detail() {
			this.setData({ show_popup: false });
			setTimeout(() => this.setData({ popup_item: null }), 300);
		},
		// 在详情弹层里重新观看
		replay() {
			var item = this.popup_item;
			if (!item || !item.video_url) {
				app.globalData.showToast('该记录没有视频地址');
				return;
			}
			this.close_detail();
			setTimeout(() => {
				app.globalData.url_open('/pages/obj/knowledge/video?v=' + encodeURIComponent(item.video_url) + '&title=' + encodeURIComponent(item.name || ''));
			}, 200);
		},

		// 秒数格式化为时长
		format_duration(s) {
			var n = Number(s) || 0;
			if (n < 60) return n + '秒';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			if (m < 60) return m + '分' + (sec > 0 ? sec + '秒' : '');
			var h = Math.floor(m / 60);
			var mm = m % 60;
			return h + '时' + (mm > 0 ? mm + '分' : '');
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
		}
	}
};
</script>

<style>
.pf-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 月份筛选 */
.pf-month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; padding: 18rpx 24rpx; margin: 24rpx 24rpx 0;
	border-radius: 16rpx;
	box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.04);
}
.pf-month-switch {
	width: 60rpx; height: 60rpx; border-radius: 50%;
	background: #f5f5f7; display: flex; align-items: center; justify-content: center;
}
.pf-month-switch:active { background: #ebebef; }
.pf-month-arrow { font-size: 44rpx; color: #303133; font-weight: bold; line-height: 1; }
.pf-month-picker { flex: 1; text-align: center; }
.pf-month-label { font-size: 32rpx; font-weight: bold; color: #303133; padding: 6rpx 0; }
.pf-month-reset {
	margin-left: 16rpx; padding: 8rpx 20rpx;
	font-size: 24rpx; color: #2b5cff; font-weight: bold;
	background: rgba(43,92,255,0.1); border-radius: 24rpx;
}

/* Header */
.pf-header {
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(43,92,255,0.25);
	margin-top: 16rpx;
}
.pf-header-title { color: #fff; font-size: 30rpx; font-weight: bold; }

/* 店员查询 */
.pf-search { display: flex; align-items: center; margin-top: 20rpx; }
.pf-search-box {
	flex: 1; display: flex; align-items: center;
	background: #fff; border-radius: 36rpx;
	padding: 0 20rpx; height: 72rpx;
}
.pf-search-icon { font-size: 28rpx; margin-right: 10rpx; }
.pf-search-input { flex: 1; height: 72rpx; font-size: 28rpx; color: #303133; }
.pf-search-ph { color: #b0b3bb; font-size: 28rpx; }
.pf-search-clear {
	width: 40rpx; height: 40rpx; line-height: 38rpx; text-align: center;
	background: #dcdfe6; color: #fff; border-radius: 50%; font-size: 22rpx;
}
.pf-search-btn {
	margin-left: 16rpx; flex-shrink: 0;
	height: 72rpx; line-height: 72rpx; padding: 0 32rpx;
	background: #fff; color: #2b5cff;
	font-size: 28rpx; font-weight: bold;
	border-radius: 36rpx;
}
.pf-search-btn:active { opacity: 0.85; }
.pf-header-stat {
	display: flex; justify-content: space-around;
	margin-top: 24rpx; background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 20rpx 0;
}
.pf-stat-item { text-align: center; }
.pf-stat-num { color: #fff; font-size: 36rpx; font-weight: bold; }
.pf-stat-label { color: rgba(255,255,255,0.85); font-size: 22rpx; margin-top: 4rpx; }

/* Loading / Empty */
.pf-loading, .pf-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.pf-spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #2b5cff; border-radius: 50%;
	animation: pf-spin 0.8s linear infinite;
}
@keyframes pf-spin { to { transform: rotate(360deg); } }
.pf-loading-text, .pf-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.pf-empty-icon { font-size: 88rpx; }

/* List */
.pf-list { padding: 24rpx 24rpx 0; }
.pf-card {
	display: flex; align-items: center;
	background: #fff; border-radius: 20rpx;
	padding: 24rpx; margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	border-left: 6rpx solid #2b5cff;
}
.pf-card-thumb {
	width: 96rpx; height: 96rpx; border-radius: 16rpx;
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	display: flex; align-items: center; justify-content: center;
	margin-right: 20rpx; flex-shrink: 0;
}
.pf-card-play { color: #fff; font-size: 32rpx; margin-left: 4rpx; }
.pf-card-body { flex: 1; min-width: 0; }
.pf-card-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.pf-card-meta { display: flex; align-items: center; margin-top: 8rpx; }
.pf-meta-icon { font-size: 24rpx; margin-right: 6rpx; }
.pf-meta-text { font-size: 24rpx; color: #909399; }
.pf-card-foot {
	display: flex; align-items: center; justify-content: space-between;
	margin-top: 12rpx; padding-top: 12rpx; border-top: 1rpx dashed #eee;
}
.pf-card-time { font-size: 22rpx; color: #b0b3bb; }
.pf-card-badge {
	display: flex; align-items: center;
	font-size: 22rpx; font-weight: bold; color: #2b5cff;
	background: rgba(43,92,255,0.08);
	padding: 6rpx 14rpx; border-radius: 20rpx;
}
.pf-badge-icon { margin-right: 4rpx; font-size: 22rpx; }

/* 卡片右侧观看次数 */
.pf-card-count {
	flex-shrink: 0; margin-left: 16rpx;
	width: 84rpx; height: 84rpx; border-radius: 50%;
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	display: flex; flex-direction: column; align-items: center; justify-content: center;
	box-shadow: 0 4rpx 12rpx rgba(43,92,255,0.3);
}
.pf-count-num { color: #fff; font-size: 32rpx; font-weight: bold; line-height: 1.1; }
.pf-count-label { color: rgba(255,255,255,0.9); font-size: 20rpx; line-height: 1.1; }

.pf-footer {
	text-align: center; font-size: 24rpx; color: #c0c4cc;
	padding: 40rpx 0 20rpx;
}

/* ===== 右侧详情弹层 ===== */
.pf-mask {
	position: fixed; top: 0; left: 0; right: 0; bottom: 0;
	background: rgba(0,0,0,0); z-index: 99; pointer-events: none;
	transition: background 0.3s;
}
.pf-mask.show { background: rgba(0,0,0,0.4); pointer-events: auto; }
.pf-panel {
	position: fixed; top: 0; right: 0; bottom: 0;
	width: 92%; background: #fff;
	z-index: 100; transform: translateX(100%);
	transition: transform 0.3s ease-out;
	display: flex; flex-direction: column;
	pointer-events: none; visibility: hidden;
}
.pf-panel.show { transform: translateX(0); pointer-events: auto; visibility: visible; }

.pf-panel-header {
	display: flex; align-items: center; justify-content: space-between;
	padding: 40rpx 32rpx 24rpx; border-bottom: 1rpx solid #f0f0f0; flex-shrink: 0;
}
.pf-panel-title { font-size: 34rpx; font-weight: bold; color: #303133; }
.pf-panel-close { font-size: 40rpx; color: #909399; padding: 10rpx 20rpx; }
.pf-panel-body { flex: 1; padding: 24rpx 28rpx; }

.pf-section { margin-bottom: 32rpx; }
.pf-row {
	display: flex; justify-content: space-around; align-items: flex-start;
	padding: 14rpx 0; border-bottom: 1rpx solid #f7f7f8;
}
.pf-label {
	width:180px;
	
	font-size: 26rpx; color: #909399; margin-right: 16rpx;
	 min-width: 0;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.pf-val {
	font-size: 26rpx; color: #303133; text-align: right;
	flex-shrink: 0; word-break: break-all;
}
.pf-val-link { color: #2b5cff; text-decoration: underline; }

.pf-replay-btn {
	display: flex; align-items: center; justify-content: center;
	margin-top: 20rpx; padding: 24rpx 0;
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	color: #fff; font-size: 30rpx; font-weight: bold;
	border-radius: 16rpx;
}
.pf-replay-btn:active { opacity: 0.85; }
.pf-replay-icon { margin-right: 10rpx; font-size: 28rpx; }

.pf-empty-tip { text-align: center; padding: 40rpx 0; font-size: 26rpx; color: #c0c4cc; }
</style>
