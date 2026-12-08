<template>
	<view class="disease-node-block" :class="'disease-node-l' + level">
		<view v-for="(item, index) in nodes" :key="index" class="disease-node-item">
			<!-- 节点头部行 -->
			<view class="disease-node-head" @tap="node_tap(index)">
				<view class="disease-node-head-left">
					<view v-if="level === 1" class="disease-node-icon">
						<image v-if="(item.icon || item.image || item.thumb || null) != null" :src="item.icon || item.image || item.thumb" mode="aspectFill" class="disease-node-icon-img"></image>
						<text v-else class="disease-node-icon-text">{{ (item.title || item.name || '').substring(0, 1) }}</text>
					</view>
					<view v-else class="disease-node-dot"></view>
					<view class="disease-node-info">
						<view class="disease-node-title">{{ item.title || item.name || '' }}</view>
						<view v-if="(item.description || item.desc || item.content || null) != null && level === 1" class="disease-node-desc">
							{{ item.description || item.desc || item.content }}
						</view>
					</view>
				</view>
				<text v-if="has_children(item)" class="disease-node-arrow" :class="{ 'disease-node-arrow-open': expanded_idx === index }">›</text>
			</view>

			<!-- 展开内容 -->
			<view v-if="expanded_idx === index">
				<!-- intro -->
				<view v-if="item.intro" class="disease-node-intro">
					<rich-text :nodes="item.intro"></rich-text>
				</view>
				<!-- 图片 -->
				<view v-if="item.images" class="disease-node-image" @tap.stop="preview_image(item.images)">
					<image :src="item.images" mode="widthFix" class="disease-node-img"></image>
				</view>
				<!-- 子级（递归） -->
				<view v-if="has_children(item)" class="disease-node-children">
					<view v-if="cur_loading" class="disease-node-loading">
						<view class="disease-node-spinner"></view>
						<text class="disease-node-loading-text">加载中...</text>
					</view>
					<disease-node v-else-if="cur_children.length > 0" :nodes="cur_children" :level="level + 1"></disease-node>
					<view v-else class="disease-node-empty">
						<text>暂无数据</text>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
import DiseaseNode from './disease-node.vue';
const app = getApp();
export default {
	name: 'DiseaseNode',
	components: { DiseaseNode },
	props: {
		nodes: {
			type: Array,
			default: () => []
		},
		level: {
			type: Number,
			default: 1
		}
	},
	data() {
		return {
			expanded_idx: -1,
			cur_loading: false,
			cur_children: []
		}
	},
	methods: {
		// 判断节点是否有子级
		has_children(item) {
			if (item.children && item.children.length > 0) return true;
			if (item.images) return false;
			if (item.id) return true;
			return false;
		},
		// 点击节点
		node_tap(index) {
			var item = this.nodes[index];
			if (!item.intro && !item.images && !this.has_children(item)) return;

			// 收起
			if (this.expanded_idx === index) {
				this.setData({ expanded_idx: -1, cur_children: [], cur_loading: false });
				return;
			}

			// 先清空旧的子级
			this.setData({ expanded_idx: index, cur_children: [], cur_loading: false });

			// 有图片不需要请求
			if (item.images) return;

			// 有原始 children 直接用
			if (item.children && item.children.length > 0) {
				this.setData({ cur_children: item.children });
				return;
			}

			if (!item.id) return;

			// 请求子级
			this.setData({ cur_loading: true });
			uni.request({
				url: app.globalData.get_request_url('TreeList', 'Disease'),
				method: 'POST',
				data: { pid: item.id },
				dataType: 'json',
				success: (res) => {
					var list = (res.data && res.data.data && res.data.data.data) || [];
					this.setData({ cur_children: list, cur_loading: false });
				},
				fail: () => {
					this.setData({ cur_children: [], cur_loading: false });
				}
			});
		},
		// 预览图片
		preview_image(url) {
			uni.previewImage({ urls: [url] });
		}
	}
}
</script>

<style>
.disease-node-block {
	width: 100%;
}
.disease-node-l1 .disease-node-item {
	background: #fff;
	border-radius: 20rpx;
	padding: 28rpx 24rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.05);
}
.disease-node-l2 .disease-node-item {
	background: transparent;
	border-bottom: 1rpx solid #eee;
	padding: 0;
}
.disease-node-l2 .disease-node-item:last-child {
	border-bottom: none;
}
.disease-node-l3 .disease-node-item {
	background: transparent;
	padding: 0;
	border-bottom: 1rpx solid #f0f0f0;
}
.disease-node-l3 .disease-node-item:last-child {
	border-bottom: none;
}

.disease-node-head {
	display: flex;
	align-items: center;
	justify-content: space-between;
}
.disease-node-l1 .disease-node-head:active {
	transform: scale(0.98);
}

.disease-node-head-left {
	display: flex;
	align-items: center;
	flex: 1;
	overflow: hidden;
}

.disease-node-icon {
	width: 96rpx;
	height: 96rpx;
	border-radius: 20rpx;
	background: linear-gradient(135deg, #fff0ee 0%, #ffe8e5 100%);
	display: flex;
	align-items: center;
	justify-content: center;
	overflow: hidden;
	flex-shrink: 0;
}
.disease-node-icon-img {
	width: 60rpx;
	height: 60rpx;
	border-radius: 10rpx;
}
.disease-node-icon-text {
	font-size: 42rpx;
	font-weight: bold;
	color: #e64c3c;
}

.disease-node-dot {
	width: 10rpx;
	height: 10rpx;
	border-radius: 50%;
	background: #e64c3c;
	flex-shrink: 0;
	margin-right: 18rpx;
}
.disease-node-l3 .disease-node-dot {
	width: 8rpx;
	height: 8rpx;
	background: #ff6b5b;
	margin-right: 14rpx;
}

.disease-node-info {
	flex: 1;
	overflow: hidden;
}
.disease-node-title {
	
	font-weight: 600;
	color: #1a1a1a;
	overflow: hidden;
	text-overflow: ellipsis;
	white-space: nowrap;
}
.disease-node-l2 .disease-node-title {
	font-size: 30rpx;
	font-weight: 500;
}
.disease-node-l3 .disease-node-title {
	font-size: 28rpx;
	color: #333;
}
.disease-node-desc {
	margin-top: 8rpx;
	font-size: 25rpx;
	color: #999;
	line-height: 1.5;
	overflow: hidden;
	text-overflow: ellipsis;
	display: -webkit-box;
	-webkit-box-orient: vertical;
	-webkit-line-clamp: 2;
}

.disease-node-arrow {
	font-size: 40rpx;
	color: #ccc;
	flex-shrink: 0;
	margin-left: 10rpx;
	transition: transform 0.2s;
}
.disease-node-l2 .disease-node-arrow {
	font-size: 32rpx;
}
.disease-node-arrow-open {
	transform: rotate(90deg);
}

.disease-node-intro {
	margin-top: 20rpx;
	padding: 20rpx 24rpx;
	background: #fafbfc;
	border-radius: 16rpx;
	font-size: 28rpx;
	color: #333;
	line-height: 1.8;
	word-break: break-all;
}
.disease-node-intro image {
	max-width: 100%;
	height: auto;
}
.disease-node-l2 .disease-node-intro,
.disease-node-l3 .disease-node-intro {
	margin-left: 28rpx;
	margin-bottom: 16rpx;
	padding: 16rpx 20rpx;
	
}

.disease-node-image {
	margin-top: 20rpx;
	border-radius: 16rpx;
	overflow: hidden;
}
.disease-node-l2 .disease-node-image,
.disease-node-l3 .disease-node-image {
	margin-left: 28rpx;
	margin-bottom: 16rpx;
}
.disease-node-img {
	width: 100%;
	border-radius: 16rpx;
}

.disease-node-children {
	margin-top: 20rpx;
	background: #fafbfc;
	border-radius: 16rpx;
	padding: 10rpx 20rpx;
}
.disease-node-l2 .disease-node-children,
.disease-node-l3 .disease-node-children {
	margin-left: 28rpx;
	background: #fff;
	padding: 10rpx 16rpx;
	border-radius: 12rpx;
	border: 1rpx solid #f0f0f0;
}

.disease-node-loading {
	display: flex;
	align-items: center;
	justify-content: center;
	padding: 30rpx 0;
}
.disease-node-spinner {
	width: 40rpx;
	height: 40rpx;
	border: 4rpx solid #eee;
	border-top-color: #e64c3c;
	border-radius: 50%;
	animation: disease-node-spin 0.8s linear infinite;
	margin-right: 16rpx;
}
@keyframes disease-node-spin {
	to { transform: rotate(360deg); }
}
.disease-node-loading-text {
	font-size: 26rpx;
	color: #999;
}
.disease-node-empty {
	text-align: center;
	padding: 30rpx 0;
	font-size: 26rpx;
	color: #bbb;
}
</style>
