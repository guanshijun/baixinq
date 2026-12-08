<template>
	<view class="question-page">
		<!-- 加载中 -->
		<view v-if="loading" class="question-loading">
			<view class="question-loading-spinner"></view>
			<text class="question-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="!obj_popup_category || (Array.isArray(obj_popup_category) ? obj_popup_category.length === 0 : Object.keys(obj_popup_category).length === 0)" class="question-empty">
			<text class="question-empty-icon">📭</text>
			<text class="question-empty-text">暂无数据</text>
		</view>

		<!-- 数据渲染 -->
		<view v-else class="question-body">
			<!-- 数组类型 -->
			<template v-if="Array.isArray(obj_popup_category)">
				<view v-for="(item, index) in obj_popup_category" :key="index" class="question-card" @tap="item_tap(item)">
					<view class="question-card-index">{{ index + 1 }} </view>
					<view class="question-card-body">
						<view class="question-card-title">{{ item.title || item.name || '' }}</view>
						<view v-if="item.intro || item.description || item.content" class="question-card-desc">
							{{ item.intro || item.description || item.content }}
						</view>
						<view v-if="item.images" class="question-card-img-wrap">
							<image :src="item.images" mode="widthFix" class="question-card-img"></image>
						</view>
					</view>
				</view>
			</template>

			<!-- 对象类型 -->
			<template v-else>
				<view class="question-card" @tap="item_tap(obj_popup_category)">
					<view class="question-card-body">
						<view class="question-card-title">{{ obj_popup_category.title || obj_popup_category.name || '' }}</view>
						<view v-if="obj_popup_category.intro || obj_popup_category.description || obj_popup_category.content" class="question-card-desc">
							<rich-text :nodes="obj_popup_category.intro || obj_popup_category.description || obj_popup_category.content"></rich-text>
						</view>
						<view v-if="obj_popup_category.images" class="question-card-img-wrap">
							<image :src="obj_popup_category.images" mode="widthFix" class="question-card-img"></image>
						</view>
					</view>
				</view>
			</template>

			<view class="question-footer-space"></view>
		</view>
	</view>
</template>

<script>
var app = getApp()

export default {
	data() {
		return {
			obj_popup_category: null,
			loading: true
		}
	},
	methods: {
		onShow() {
			app.globalData.page_event_onshow_handle();
		},
		onLoad(options) {
			this.init(options)
		},
		init(options) {
			uni.request({
				url: app.globalData.get_request_url('GoodsUp', 'Goods'),
				method: 'POST',
				data: { id: options.id },
				dataType: 'json',
				success: (res) => {
					if (res.data.code == 0) {
						var payload = res.data.data.category || {};
						this.setData({
							obj_popup_category: payload,
							loading: false
						});
					} else {
						this.setData({ loading: false });
					}
				},
				fail: (err) => {
					console.log('分类 请求失败:', err);
					this.setData({ loading: false });
				}
			});
		},
		item_tap(item) {
			console.log('item_tap', item)

			
			if (item.photo) {
				app.globalData.url_open('/pages/obj/knowledge/knowledge?id=' + (item.id || '')  ); 
			}

			if (item.name == '公共课程') {
				this.searchdatalist(item.id)
			}

			if (item.pid == 921) {
				this.articlelist(item.id)
			}

			if (item.dis_id != undefined) {
				console.log('item.dis_id', item.dis_id)
				if (item.dis_id != 9) {
					app.globalData.url_open('/pages/user-center/scene-cont/entry/entry?scene_id=' + (item.dis_id || '') + '&sname=' + (item.title || '') ); 
				}else{
					app.globalData.url_open('/pages/user-center/scene-cont/disease/disease?scene_id=' + (item.dis_id || '') + '&sname=' + (item.title || '') ); 
				}
			}
			
			

			
		},
		articlelist(id){
			uni.request({
                    url: app.globalData.get_request_url('DataListByCategory', 'article'),
                    method: 'POST',
                    data: {category_id: id},
                    dataType: 'json',
                    success: (res) => {

						//console.log('分类 请求成功:', res.data);

                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            this.setData({
                                // 分类显示在弹出层内、不更新页面列表    
                                obj_popup_category: payload
                            });
                        } 
                    },
                    fail: (err) => {
                        console.log('分类 请求失败:', err);
                    }
                });
		},

		searchdatalist(id){
			uni.request({
                    url: app.globalData.get_request_url('datalist', 'search'),
                    method: 'POST',
                    data: {category_id: id},
                    dataType: 'json',
                    success: (res) => {
                        if (res.data.code == 0) {
                            var payload = res.data.data.data || {};
                            this.setData({
                                // 分类显示在弹出层内、不更新页面列表    
                                obj_popup_category: payload
                            });
                        } 
                    },
                    fail: (err) => {
                        console.log('分类 请求失败:', err);
                    }
                });
		}
	}
}
</script>

<style>
.question-page {
	min-height: 100vh;
	background: #f5f7fa;
}

/* 加载中 */
.question-loading {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 120rpx 0;
}
.question-loading-spinner {
	width: 60rpx;
	height: 60rpx;
	border: 5rpx solid #eee;
	border-top-color: #e64c3c;
	border-radius: 50%;
	animation: question-spin 0.8s linear infinite;
}
@keyframes question-spin {
	to { transform: rotate(360deg); }
}
.question-loading-text {
	margin-top: 20rpx;
	font-size: 26rpx;
	color: #999;
}

/* 空状态 */
.question-empty {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 150rpx 0;
}
.question-empty-icon {
	font-size: 80rpx;
}
.question-empty-text {
	margin-top: 20rpx;
	font-size: 28rpx;
	color: #999;
}

/* 主容器 */
.question-body {
	padding: 24rpx;
}

/* 卡片 */
.question-card {
	display: flex;
	background: #fff;
	border-radius: 20rpx;
	padding: 28rpx 24rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.05);
}
.question-card:active {
	transform: scale(0.98);
}

/* 序号 */
.question-card-index {
	width: 48rpx;
	height: 48rpx;
	border-radius: 50%;
	background: linear-gradient(135deg, #e64c3c, #ff6b5b);
	color: #fff;
	font-size: 26rpx;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
	margin-right: 20rpx;
	margin-top: 4rpx;
}

/* 卡片内容 */
.question-card-body {
	flex: 1;
	overflow: hidden;
}
.question-card-title {
	font-size: 31rpx;
	font-weight: 600;
	color: #1a1a1a;
	line-height: 1.5;
}
.question-card-desc {
	margin-top: 12rpx;
	font-size: 28rpx;
	color: #555;
	line-height: 1.8;
}
.question-card-img-wrap {
	margin-top: 16rpx;
	border-radius: 12rpx;
	overflow: hidden;
}
.question-card-img {
	width: 100%;
	border-radius: 12rpx;
}

.question-footer-space {
	height: 40rpx;
}
</style>
