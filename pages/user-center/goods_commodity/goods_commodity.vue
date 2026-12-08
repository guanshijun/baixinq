<template>
	<view class="gc-page">
		<!-- 头部标题 -->
		<view class="gc-header">
			<view class="gc-header-title">商品列表</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading && !loading_more" class="gc-loading">
			<view class="gc-spinner"></view>
			<text class="gc-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="list.length === 0" class="gc-empty">
			<text class="gc-empty-icon">📦</text>
			<text class="gc-empty-text">暂无商品数据</text>
		</view>

		<!-- 列表 -->
		<view v-else class="gc-list">
			<view class="gc-card" v-for="(item, idx) in list" :key="item.id || idx">
				<!-- <image class="gc-card-img" :src="item.image || item.img || item.thumb || '/static/placeholder.png'"
					mode="aspectFill" @error="on_img_error($event)"></image> -->
				<view class="gc-card-body">
					<view class="gc-card-row"><text class="gc-card-sn">编码 {{ item.sn || '-' }}</text><text class="gc-card-price" v-if="item.pirce"> 零售价：¥{{ item.pirce }}</text></view>
					<view class="gc-card-title">{{ item.title || item.name || '未命名商品' }}</view>
					<view class="gc-card-sub" v-if="item.address">🏪 {{ item.address }}</view>
					<view class="gc-card-sub" v-if="item.spec">📦 {{ item.spec }}</view>
					<view class="gc-card-sub" v-if="item.spec">有货门店数 {{ item.snum }}</view>
					<view class="gc-card-foot" v-if="item.add_time">
						<text class="gc-card-time">{{ format_time(item.add_time) }}</text>
					</view>
				</view>
			</view>
		</view>

		<!-- 加载更多状态 -->
		<view class="gc-footer" v-if="list.length > 0">
			<text v-if="loading_more" class="gc-footer-loading">加载中...</text>
			<text v-else-if="no_more" class="gc-footer-text">— 没有更多数据了 —</text>
			<text v-else class="gc-footer-text">上拉加载更多</text>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			list: [],
			page: 1,
			limit: 10,
			total: 0,
			page_total: 0,
			loading: false,
			loading_more: false,
			no_more: false
		};
	},
	onLoad() {
		this.fetch_list(true);
	},
	onPullDownRefresh() {
		this.fetch_list(true);
	},
	onReachBottom() {
		if (this.no_more || this.loading || this.loading_more) return;
		this.load_more();
	},
	methods: {
		// 首次 / 下拉刷新
		fetch_list(is_refresh) {
			if (!is_refresh) this.setData({ loading: true });
			var self = this;
			uni.request({
				url: app.globalData.get_request_url('List', 'Commodity'),
				method: 'POST',
				data: { page: 1, limit: this.limit },
				dataType: 'json',
				success: function (res) {
					var raw = res.data || {};
					// 兼容 ApiDataReturn → data 里有 list/total 等
					var payload = (raw && raw.data) || {};
					var arr = [];
					if (Array.isArray(payload.list)) arr = payload.list;
					else if (Array.isArray(payload)) arr = payload;
					else if (raw && Array.isArray(raw.data)) arr = raw.data;
					else if (Array.isArray(raw)) arr = raw;

					self.setData({
						list: arr,
						page: 1,
						total: Number(payload.total || raw.total || arr.length || 0),
						page_total: Number(payload.page_total || 0),
						no_more: arr.length >= (Number(payload.total) || arr.length),
						loading: false
					});
				},
				fail: function (err) {
					console.log('Commodity/List 请求失败:', err);
					app.globalData.showToast('网络异常');
					self.setData({ loading: false });
				},
				complete: function () {
					if (is_refresh) uni.stopPullDownRefresh();
				}
			});
		},

		// 上拉加载更多
		load_more() {
			var next_page = this.page + 1;
			if (this.page_total && next_page > this.page_total) {
				this.setData({ no_more: true });
				return;
			}
			this.setData({ loading_more: true });
			var self = this;
			uni.request({
				url: app.globalData.get_request_url('List', 'Commodity'),
				method: 'POST',
				data: { page: next_page, limit: this.limit },
				dataType: 'json',
				success: function (res) {
					var raw = res.data || {};
					var payload = (raw && raw.data) || {};
					var arr = [];
					if (Array.isArray(payload.list)) arr = payload.list;
					else if (Array.isArray(payload)) arr = payload;
					else if (raw && Array.isArray(raw.data)) arr = raw.data;

					var combined = self.list.concat(arr);
					var total = Number(payload.total || raw.total || combined.length || 0);
					var no_more = combined.length >= total || arr.length < self.limit;
					self.setData({
						list: combined,
						page: next_page,
						total: total,
						page_total: Number(payload.page_total || 0),
						no_more: no_more,
						loading_more: false
					});
				},
				fail: function (err) {
					console.log('Commodity/List load_more 失败:', err);
					app.globalData.showToast('加载失败');
					self.setData({ loading_more: false });
				}
			});
		},

		on_img_error(e) {
			// 图片加载失败时隐藏（uni-app 无法动态换 src，这里直接不处理，保持原占位）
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
.gc-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* Header */
.gc-header {
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	padding: 32rpx 32rpx 36rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(43,92,255,0.25);
	margin-top: 16rpx;
}
.gc-header-title { color: #fff; font-size: 34rpx; font-weight: bold; }

/* Loading / Empty */
.gc-loading, .gc-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 160rpx 0;
}
.gc-spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #2b5cff; border-radius: 50%;
	animation: gc-spin 0.8s linear infinite;
}
@keyframes gc-spin { to { transform: rotate(360deg); } }
.gc-loading-text, .gc-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.gc-empty-icon { font-size: 88rpx; }

/* List */
.gc-list { padding: 24rpx 24rpx 0; }
.gc-card {
	display: flex;
	background: #fff; border-radius: 20rpx;
	padding: 24rpx; margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
	border-left: 6rpx solid #2b5cff;
}
.gc-card-body { flex: 1; min-width: 0; display: flex; flex-direction: column; }

/* 顶部行：左编码 右价格 */
.gc-card-row { display: flex; align-items: center; justify-content: space-between; }
.gc-card-sn {
	font-size: 22rpx; color: #909399;
	background: #f0f4ff; padding: 4rpx 16rpx; border-radius: 6rpx;
	letter-spacing: 1rpx;
}
.gc-card-price { color: #ff4d4f; font-size: 36rpx; font-weight: bold; }

/* 商品名（主标题） */
.gc-card-title {
	font-size: 32rpx; font-weight: bold; color: #303133;
	margin-top: 10rpx;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}

/* 副标题行（地址 / 规格） */
.gc-card-sub {
	font-size: 24rpx; color: #606266; margin-top: 6rpx;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}

/* 底部分隔线 + 时间 */
.gc-card-foot {
	margin-top: 14rpx; padding-top: 12rpx; border-top: 1rpx dashed #eaeaea;
}
.gc-card-time { font-size: 22rpx; color: #b0b3bb; }

/* Footer */
.gc-footer {
	text-align: center; padding: 32rpx 0;
}
.gc-footer-text { font-size: 24rpx; color: #c0c4cc; }
.gc-footer-loading { font-size: 24rpx; color: #2b5cff; }
</style>
