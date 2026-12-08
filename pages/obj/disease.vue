<template>
	<view class="disease-page">
		<!-- 顶部渐变头部 -->
		<view class="disease-header">
			<view class="disease-header-bg"></view>
			<view class="disease-header-content">
				<view class="disease-header-title">疾病分类</view>
				<view class="disease-header-sub">选择对应的分类查看详情</view>
			</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="disease-loading">
			<view class="disease-loading-spinner"></view>
			<text class="disease-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="!obj_popup_disease || obj_popup_disease.length === 0" class="disease-empty">
			<text class="disease-empty-icon">📭</text>
			<text class="disease-empty-text">暂无分类数据</text>
		</view>

		<!-- 分类列表（递归渲染） -->
		<view v-else class="disease-list">
			<disease-node :nodes="obj_popup_disease" :level="1"></disease-node>
		</view>

		<!-- 底部留白 -->
		<view class="disease-footer-space"></view>
	</view>
</template>

<script>
import diseaseNode from './disease-node.vue';
const app = getApp();
export default {
	components: { diseaseNode },
	data() {
		return {
			pid: '',
			loading: true,
			obj_popup_disease: []
		}
	},
	methods: {
		onShow() {
			app.globalData.page_event_onshow_handle();
		},
		onLoad(options) {
			var pid = options.pid || '';
			this.init(pid);
		},
		init(pid) {
			this.setData({ loading: true });
			uni.request({
				url: app.globalData.get_request_url('TreeList', 'Disease'),
				method: 'POST',
				data: { pid: pid || '' },
				dataType: 'json',
				success: (res) => {
					if (res.data && res.data.data && res.data.data.total > 0) {
						this.setData({
							obj_popup_disease: res.data.data.data || [],
							loading: false
						});
					} else {
						this.setData({
							obj_popup_disease: [],
							loading: false
						});
					}
				},
				fail: () => {
					this.setData({ loading: false });
				}
			});
		}
	}
}
</script>

<style>
/* 页面背景 */
.disease-page {
	min-height: 100vh;
	background: #f5f7fa;
}

/* 顶部渐变头部 */
.disease-header {
	position: relative;
	padding: 0 30rpx 50rpx;
	overflow: hidden;
}
.disease-header-bg {
	position: absolute;
	top: 0; left: 0; right: 0;
	height: 100%;
	background: linear-gradient(135deg, #e64c3c 0%, #ff6b5b 100%);
}
.disease-header-content {
	position: relative;
	padding-top: 180rpx;
}
.disease-header-title {
	font-size: 40rpx;
	font-weight: bold;
	color: #fff;
}
.disease-header-sub {
	margin-top: 10rpx;
	font-size: 32rpx;
	color: rgba(255,255,255,0.8);
}

/* 加载中 */
.disease-loading {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 120rpx 0;
}
.disease-loading-spinner {
	width: 60rpx;
	height: 60rpx;
	border: 5rpx solid #eee;
	border-top-color: #e64c3c;
	border-radius: 50%;
	animation: disease-spin 0.8s linear infinite;
}
@keyframes disease-spin {
	to { transform: rotate(360deg); }
}
.disease-loading-text {
	margin-top: 20rpx;
	font-size: 26rpx;
	color: #999;
}

/* 空状态 */
.disease-empty {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 150rpx 0;
}
.disease-empty-icon {
	font-size: 80rpx;
}
.disease-empty-text {
	margin-top: 20rpx;
	font-size: 32rpx;
	color: #999;
}

/* 分类列表 */
.disease-list {
	padding: 0 24rpx;
	margin-top: -30rpx;
	position: relative;
}

/* 底部留白 */
.disease-footer-space {
	height: 40rpx;
}
</style>
