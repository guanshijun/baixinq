<template>
	<view class="courseware-page">
		<!-- 横向滚动 -->
		<scroll-view
			scroll-x
			class="courseware-scroll"
			:scroll-into-view="scroll_into"
			:scroll-with-animation="true"
			@scroll="on_scroll"
		>
			<view class="courseware-list">
				<view
					v-for="(item, index) in photos"
					:key="index"
					:id="'page-' + index"
					class="courseware-item"
					@tap="preview_image(item, index)"
				>
					<image
						:src="item.images"
						mode="widthFix"
						class="courseware-img"
					></image>
				</view>
			</view>
		</scroll-view>

		<!-- 页码指示器 -->
		<view class="courseware-indicator">
			<text class="courseware-indicator-text">{{ current_index + 1 }} / {{ photos.length }}</text>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			photos: [],
			current_index: 0,
			scroll_into: ''
		}
	},
	methods: {
		onLoad(options) {
			var raw = options.i || '';
			try {
				var parsed = JSON.parse(decodeURIComponent(raw));
				this.setData({
					photos: Array.isArray(parsed) ? parsed : [parsed]
				});
			} catch (e) {
				this.setData({ photos: [raw] });
			}
		},
		// 点击图片放大预览
		preview_image(item, index) {
			var urls = this.photos.map(function(p) {
				return p.images || p.url || p.src || p.image || p;
			});
			uni.previewImage({
				current: urls[index] || urls[0],
				urls: urls
			});
		},
		// 滚动事件：更新当前页码
		on_scroll(e) {
			var scroll_left = e.detail.scrollLeft;
			var sys = uni.getSystemInfoSync();
			// 横屏时屏幕宽度作为单页宽度
			var item_width = sys.windowWidth;
			var idx = Math.round(scroll_left / item_width);
			if (idx !== this.current_index && idx >= 0 && idx < this.photos.length) {
				this.setData({ current_index: idx });
			}
		}
	}
}
</script>

<style>
.courseware-page {
	width: 100vw;
	height: 100vh;
	background: #1a1a1a;
	overflow: hidden;
	position: relative;
}

/* 横向滚动 */
.courseware-scroll {
	width: 100%;
	height: 100%;
	white-space: nowrap;
}
.courseware-list {
	display: flex;
	height: 100%;
	align-items: center;
}
.courseware-item {
	flex-shrink: 0;
	width: 100vw;
	height: 100%;
	display: flex;
	align-items: center;
	justify-content: center;
	padding: 0 20rpx;
	box-sizing: border-box;
}
.courseware-img {
	width: 100%;
	height: auto;
	max-height: 100%;
	border-radius: 8rpx;
	background: #fff;
}

/* 页码指示器 */
.courseware-indicator {
	position: fixed;
	bottom: calc(20rpx + env(safe-area-inset-bottom));
	left: 50%;
	transform: translateX(-50%);
	background: rgba(0,0,0,0.5);
	padding: 8rpx 28rpx;
	border-radius: 30rpx;
	z-index: 10;
}
.courseware-indicator-text {
	font-size: 24rpx;
	color: #fff;
}
</style>
