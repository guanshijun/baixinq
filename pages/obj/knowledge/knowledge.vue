<template>
	<view class="knowledge-page">
		<!-- 顶部头部 -->
		

		<!-- 主容器 -->
		<view v-if="goods" class="knowledge-body">
			<!-- 标题 -->
			<view class="knowledge-title">{{ goods.title || goods.name || '' }}</view>

			<!-- 课程视频 -->
			<view v-if="video_list.length > 0" class="knowledge-section">
				<view class="knowledge-section-head">
					<view class="knowledge-section-icon">
						<text class="knowledge-section-icon-text">▶</text>
					</view>
					<text class="knowledge-section-title">课程视频</text>
				</view>
				<view v-for="(v, vi) in video_list" :key="vi" class="knowledge-card" @tap="play_video(v)">
					<view class="knowledge-card-thumb">
						<image :src="v.thumb || v.image || v.cover || default_thumb" mode="aspectFill" class="knowledge-card-img"></image>
						<view class="knowledge-card-play-mask">
							<text class="knowledge-card-play-icon">▶</text>
						</view>
					</view>
					<view class="knowledge-card-info">
						<view class="knowledge-card-name">{{ goods.category_names[0] || '' }}</view>
						<view  class="knowledge-card-tag">
							<text>{{ v.status || '正在热播' }}</text>
						</view>
						<view v-if="goods.upd_time || goods.updated_at" class="knowledge-card-date">
							更新日期：{{ goods.upd_time || goods.updated_at }}
						</view>
					</view>
				</view>
			</view>

			<!-- 培训课件 -->
			<view  class="knowledge-section">
				<view class="knowledge-section-head">
					<view class="knowledge-section-icon knowledge-section-icon-file">
						<text class="knowledge-section-icon-text">📄</text>
					</view>
					<text class="knowledge-section-title">培训课件</text>
				</view>
				<view  class="knowledge-card" @tap="open_file(goods.photo)">
					<view class="knowledge-card-thumb">
						<image :src="goods.images" mode="aspectFill" class="knowledge-card-img"></image>
					</view>
					<view class="knowledge-card-info">
						<view class="knowledge-card-name">{{ goods.category_names[0] || '' }}</view>
						<view v-if="goods.upd_time || goods.updated_at" class="knowledge-card-date">
							更新日期：{{ goods.upd_time || goods.updated_at }}
						</view>
					</view>
				</view>
			</view>

			<!-- intro 详情 -->
			<view v-if="goods.intro || goods.content || goods.description" class="knowledge-section">
				<view class="knowledge-section-head">
					<view class="knowledge-section-icon knowledge-section-icon-doc">
						<text class="knowledge-section-icon-text">📖</text>
					</view>
					<text class="knowledge-section-title">课程详情</text>
				</view>
				<view class="knowledge-intro">
					<rich-text :nodes="goods.intro || goods.content || goods.description"></rich-text>
				</view>
			</view>

			<!-- 底部留白 -->
			<view class="knowledge-footer-space"></view>
		</view>

		<!-- 加载中 -->
		<view v-else class="knowledge-loading">
			<view class="knowledge-loading-spinner"></view>
			<text class="knowledge-loading-text">加载中...</text>
		</view>
	</view>
</template>

<script>
const app = getApp();
export default {
	data() {
		return {
			goods: null,
			default_thumb: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=rustic%20pink%20book%20cover%20with%20chinese%20calligraphy&image_size=square'
		}
	},
	computed: {
		video_list() {
			if (!this.goods) return [];
			var g = this.goods;
			if (g.videos && g.videos.length > 0) return g.videos;
			if (g.video_list && g.video_list.length > 0) return g.video_list;
			if (g.video) return [g.video];
			return [];
		},
		courseware_list() {
			if (!this.goods) return [];
			var g = this.goods.photo;
			if (g.courseware && g.courseware.length > 0) return g.courseware;
			if (g.files && g.files.length > 0) return g.files;
			if (g.attachments && g.attachments.length > 0) return g.attachments;
			if (g.file) return [g.file];
			return [];
		}
	},
	methods: {
		onShow() {
			app.globalData.page_event_onshow_handle();
		},
		onLoad(options) {
			this.init(options);
		},
		init(options) {
			uni.request({
				url: app.globalData.get_request_url('detail', 'goods'),
				method: 'POST',
				data: { id: options.id },
				dataType: 'json',
				success: (res) => {
					if (res.data.code == 0) {
						var payload = res.data.data.goods || res.data.data || {};
						console.log('商品 请求成功:', payload);
						this.setData({ goods: payload });
					}
				},
				fail: (err) => {
					console.log('请求失败:', err);
				}
			});
		},
		
		play_video(v) {
			
			//console.log('视频地址:', this.goods.title);
			
			

			app.globalData.url_open('/pages/obj/knowledge/video?v=' + (v ) + '&title=' + this.goods.title ); 
			

			
		},
		open_file(c) {
			// 数组/对象序列化后传递
			var str = encodeURIComponent(JSON.stringify(c));
			app.globalData.url_open('/pages/obj/knowledge/courseware?i=' + str);
		}
	}
}
</script>

<style>
.knowledge-page {
	min-height: 100vh;
	background: #f5f7fa;
}





.knowledge-header-user {
	font-size: 28rpx;
	color: rgba(255,255,255,0.9);
}

.knowledge-header-right {
	flex-shrink: 0;
	display: flex;
	align-items: center;
	font-size: 28rpx;
	color: #fff;
}
.knowledge-header-back-arrow {
	margin-left: 4rpx;
	font-size: 32rpx;
}

/* 主容器 */
.knowledge-body {
	padding: 0 30rpx;
	margin-top: 20rpx;
}

/* 标题 */
.knowledge-title {
	font-size: 34rpx;
	font-weight: bold;
	color: #1a1a1a;
	line-height: 1.5;
	margin-bottom: 30rpx;
}

/* section */
.knowledge-section {
	background: #fff;
	border-radius: 16rpx;
	padding: 24rpx;
	margin-bottom: 24rpx;
	box-shadow: 0 2rpx 12rpx rgba(0,0,0,0.04);
}
.knowledge-section-head {
	display: flex;
	align-items: center;
	margin-bottom: 20rpx;
}
.knowledge-section-icon {
	width: 48rpx;
	height: 48rpx;
	border-radius: 10rpx;
	background: #fef2f2;
	display: flex;
	align-items: center;
	justify-content: center;
	margin-right: 14rpx;
}
.knowledge-section-icon-file {
	background: #eff6ff;
}
.knowledge-section-icon-doc {
	background: #f0fdf4;
}
.knowledge-section-icon-text {
	font-size: 26rpx;
}
.knowledge-section-title {
	font-size: 30rpx;
	font-weight: 600;
	color: #333;
}

/* 卡片 */
.knowledge-card {
	display: flex;
	align-items: stretch;
	padding: 16rpx;
	background: #fff;
	border-radius: 12rpx;
	margin-bottom: 16rpx;
}
.knowledge-card:last-child {
	margin-bottom: 0;
}
.knowledge-card:active {
	background: #fafafa;
}
.knowledge-card-thumb {
	width: 180rpx;
	height: 140rpx;
	border-radius: 10rpx;
	overflow: hidden;
	position: relative;
	flex-shrink: 0;
	background: #fff0ee;
}
.knowledge-card-img {
	width: 100%;
	height: 100%;
}
.knowledge-card-play-mask {
	position: absolute;
	top: 0; left: 0; right: 0; bottom: 0;
	display: flex;
	align-items: center;
	justify-content: center;
	background: rgba(0,0,0,0.15);
}
.knowledge-card-play-icon {
	width: 56rpx;
	height: 56rpx;
	border-radius: 50%;
	background: rgba(255,255,255,0.9);
	color: #e64c3c;
	font-size: 24rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	padding-left: 4rpx;
}
.knowledge-card-info {
	flex: 1;
	margin-left: 20rpx;
	display: flex;
	flex-direction: column;
	justify-content: center;
	overflow: hidden;
}
.knowledge-card-name {
	font-size: 28rpx;
	font-weight: 500;
	color: #1a1a1a;
	line-height: 1.4;
	overflow: hidden;
	text-overflow: ellipsis;
	display: -webkit-box;
	-webkit-box-orient: vertical;
	-webkit-line-clamp: 2;
}
.knowledge-card-tag {
	margin-top: 10rpx;
	display: inline-block;
	padding: 4rpx 16rpx;
	background: linear-gradient(135deg, #fee2e2, #fecaca);
	border-radius: 20rpx;
	align-self: flex-start;
}
.knowledge-card-tag text {
	font-size: 22rpx;
	color: #dc2626;
}
.knowledge-card-date {
	margin-top: 8rpx;
	font-size: 24rpx;
	color: #999;
}

/* intro */
.knowledge-intro {
	font-size: 28rpx;
	color: #333;
	line-height: 1.8;
	word-break: break-all;
}
.knowledge-intro image {
	max-width: 100%;
	height: auto;
}

/* 底部留白 */
.knowledge-footer-space {
	height: 60rpx;
}

/* 加载中 */
.knowledge-loading {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 120rpx 0;
}
.knowledge-loading-spinner {
	width: 60rpx;
	height: 60rpx;
	border: 5rpx solid #eee;
	border-top-color: #e64c3c;
	border-radius: 50%;
	animation: knowledge-spin 0.8s linear infinite;
}
@keyframes knowledge-spin {
	to { transform: rotate(360deg); }
}
.knowledge-loading-text {
	margin-top: 20rpx;
	font-size: 26rpx;
	color: #999;
}
</style>
