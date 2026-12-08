<template>
	<view :class="theme_view">
		<view v-if="goods != null" class="goods-detail-page">

			<!-- 商品图片 -->
			<view class="detail-photo">
				<image v-if="goods_photo.length > 0" :src="goods_photo[0].images" mode="widthFix" class="detail-photo-img"></image>
			</view>

			<!-- 商品信息卡片 -->
			<view class="detail-card">

				<view class="detail-row">
					<text class="detail-label">产品名称：</text>
					<text class="detail-value">{{ goods.title || '' }}</text>
				</view>

				<view class="detail-row">
					<text class="detail-label">产品规格：</text>
					<text class="detail-value">{{ goods.spec_desc || '' }}</text>
				</view>

				<view class="detail-row">
					<text class="detail-label">生产公司：</text>
					<text class="detail-value">{{ goods.produce_company || '' }}</text>
				</view>

				<view class="detail-row">
					<text class="detail-label">审批编号：</text>
					<text class="detail-value">{{ goods.approval_number || '' }}</text>
				</view>

			</view>

			<!-- Q&A 评分卡片 -->
			<view class="detail-card">
				<view v-for="(item, idx) in rate_items" :key="item.key" class="rate-block">
					<view class="rate-question">{{ item.question }}</view>
					<view class="rate-answer">{{ item.answer }}</view>
					<view class="rate-row">
						<view class="rate-thumbs">
							<view v-for="(t, tIdx) in 5" :key="tIdx"
								:class="['rate-thumb', 'cp', tIdx < item.like_count ? 'rate-thumb-active' : '', item.like_count >= item.max_likes && tIdx >= item.like_count ? 'rate-thumb-disabled' : '']"
								:data-index="idx" :data-thumb="tIdx" @tap="rate_item">
								<text class="rate-thumb-icon">👍</text>
							</view>
							<view class="rate-tip">(点击左侧手势评分)</view>
						</view>
					</view>
					<view v-if="idx < rate_items.length - 1" class="rate-divider"></view>
				</view>

				<!-- 提交评分按钮 -->
				<view class="rate-submit-wrap">
					<button class="rate-submit-btn" :disabled="rate_submitting" @tap="submit_rating">
						<text v-if="rate_submitting">提交中...</text>
						<text v-else>提交评分</text>
					</button>
				</view>
			</view>

			<!-- 商品详情参数 -->
			<view v-if="goods.parameters && goods.parameters.detail && goods.parameters.detail.length > 0" class="detail-card">
				<view v-for="(item, index) in goods.parameters.detail" :key="'detail-' + index" class="detail-row detail-row-block">
					<text class="detail-label">{{ item.name }}：</text>
					<text class="detail-value">{{ item.value }}</text>
				</view>
			</view>

			<!-- 商品详情图文 -->
			<view v-if="goods_content_app.length > 0 || (goods.content_web && goods.content_web.length > 0)" class="detail-content">
				<view v-for="(item, index) in goods_content_app" :key="'content-' + index" class="detail-content-item">
					<image v-if="item.images" :src="item.images" mode="widthFix" class="detail-content-img"></image>
					<view v-if="item.content && item.content.length > 0" class="detail-content-text">
						<view v-for="(txt, tIdx) in item.content" :key="tIdx" class="detail-content-p">{{ txt }}</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 空数据 -->
		<view v-else class="no-data">
			<text class="no-data-text">{{ data_list_loding_msg || '加载中...' }}</text>
		</view>
	</view>
</template>

<script>
	const app = getApp();

	export default {
		data() {
			return {
				theme_view: app.globalData.get_theme_value_view(),
				params: {},
				goods: null,
				goods_photo: [],
				goods_content_app: [],
				data_list_loding_status: 1,
				data_list_loding_msg: '加载中...',
				rate_items: [],
				max_items: 0,
				goods_id: 0,
				rate_submitting: false,
			};
		},

		onLoad(params) {
			app.globalData.page_event_onload_handle(params);
			params = app.globalData.launch_params_handle(params);
			if (!params.id && params.goods_id) {
				params.id = params.goods_id;
			}


				if(params.member) {
					params.member = JSON.parse(params.member);
				}

			this.setData({ params: params });
			this.get_data();
			this.get_user();
		},

		methods: {

			get_user() {
                uni.request({
                    url: app.globalData.get_request_url('center', 'user'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        //console.log('get_data:', res.data.data.level);
                        var userinfo =res.data.data.level;

                        if(!userinfo.username){
                            uni.showToast({ title: '审核人姓名不能为空', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }
                        if(!userinfo.mobile){
                            uni.showToast({ title: '请先绑定手机号', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }
                        if(!userinfo.store){
                            uni.showToast({ title: '请先绑定店铺', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }


                        this.setData({
                            userinfo: userinfo,
                        });


                    },
                });
            },
			get_data() {
				uni.request({
					url: app.globalData.get_request_url('detail', 'goods'),
					method: 'POST',
					data: this.params,
					dataType: 'json',
					success: (res) => {
						uni.stopPullDownRefresh();
						if (res.data.code == 0) {
							var data = res.data.data;
							var goods = data.goods || null;
							this.init_result_data_handle(goods);
							this.setData({
								data_list_loding_status: 0,
								data_list_loding_msg: '',
							});
						} else {
							this.setData({
								data_list_loding_status: 0,
								data_list_loding_msg: res.data.msg || '加载失败',
							});
							app.globalData.is_login_check(res.data, this, 'get_data');
						}
					},
					fail: () => {
						uni.stopPullDownRefresh();
						this.setData({
							data_list_loding_status: 2,
							data_list_loding_msg: '网络异常，请稍后再试',
						});
					}
				});
			},

			init_result_data_handle(goods) {
				if (goods == null) {
					this.setData({ goods: null, rate_items: [] });
					return;
				}
				var photo = goods.photo || [];
				var content_app = goods.content_app || [];
				var rate_items = this.build_rate_items(goods);

				console.log(rate_items);

				this.setData({
					goods: goods,
					goods_photo: photo,
					goods_content_app: content_app,
					rate_items: rate_items,
				});
			},

			build_rate_items(goods) {
				var fields = [
					{ key: 'indication', question: '本品的适应症是？', field: 'indication' },
					{ key: 'usage_dosage', question: '本品的用法用量是？', field: 'usage_dosage' },
					{ key: 'contraindication', question: '本品的注意事项是？', field: 'contraindication' },
					{ key: 'relate_category', question: '本品可以和什么品关联？', field: 'relate_category' },
					{ key: 'relate_talk', question: '关联推荐话术是？', field: 'relate_talk' },
					{ key: 'treatment_talk', question: '疗程推荐话术是？', field: 'treatment_talk' },
				];
				var rate_map = goods.rate_data || {};
				var list = [];
				var MAX_LIKES = 5;
				for (var i = 0; i < fields.length; i++) {
					var f = fields[i];
					var answer = goods[f.field] || '';
					//if (!answer) continue;
					var existing = rate_map[f.key] || {};
					list.push({
						key: f.key,
						question: f.question,
						answer: answer,
						max_likes: MAX_LIKES,
						like_count: existing.like_count || 0,
					});
				}
				return list;
			},

			rate_item(e) {

				var idx = e.currentTarget.dataset.index;
				var thumb_idx = e.currentTarget.dataset.thumb;
				var items = this.rate_items.slice();

				

				var item = items[idx];
				if (!item) return;

				if (thumb_idx < item.like_count) {
					item.like_count = thumb_idx;
				} else {
					var new_count = thumb_idx + 1;
					if (new_count > item.max_likes) {
						uni.showToast({ title: '本题点赞已用完', icon: 'none' });
						return;
					}
					item.like_count = new_count;
				}
				items[idx] = item;
				var max_likes = 0;
				
				for( var i = 0; i < items.length; i++) {
					var item   = items[i];
					max_likes += item.like_count;
				}

				//console.log(max_likes * 3.3 + 1);
				//console.log(this.params.id);

				
				this.setData({ max_items: max_likes * 3.3 + 1  ,goods_id:this.params.id});

				
			},

			// 提交评分
			submit_rating() {
				// 检查是否有点赞
				var total = 0;
				for (var i = 0; i < this.rate_items.length; i++) {
					total += this.rate_items[i].like_count;
				}
				if (total == 0) {
					uni.showToast({ title: '请至少点一个赞', icon: 'none' });
					return;
				}
				if (this.rate_submitting) return;
				this.setData({ rate_submitting: true });

				var user_info = app.globalData.get_user_cache_info() || {};
				//var user_info = app.globalData.get_user_cache_info() || {};
				var uid = user_info.id || user_info.uid || 0;

				

				// 组装每道题的评分数据
				var list = [];
				for (var j = 0; j < this.rate_items.length; j++) {
					var it = this.rate_items[j];
					// list.push({
					// 	field_key: it.key,
					// 	like_count: it.like_count,
					// });
				}

				list.push({
					goods_id  : this.goods_id,
					like_count: this.max_items,
				});

				

				
				

				uni.request({
					url: app.globalData.get_request_url('Save', 'Training'),
					method: 'POST',
					data: {
						uid			: user_info.id ,
						items		: list,
						nickname	: user_info.nickname || '',
						member_id   : this.params.member.id || '',
						member_name : this.params.member.name || '',
						mobile 		: this.params.member.mobile || '',
						address		: this.params.member.area + '_' + this.params.member.store || '',
						seconds		: this.params.seconds || 0,
						audit		: this.userinfo.area + '_'+ this.userinfo.store + '_' + this.userinfo.username,
						
					},
					dataType: 'json',
					success: (res) => {
						this.setData({ rate_submitting: false });

						
						if (res.data.code == 0) {
							uni.showToast({ title: '提交成功', icon: 'success' });
							setTimeout(() => {
								uni.navigateBack();
							}, 1500);
						} else {
							uni.showToast({ title: res.data.msg || '提交失败', icon: 'none' });
							app.globalData.is_login_check(res.data, this, 'submit_rating');
						}
					},
					fail: () => {
						this.setData({ rate_submitting: false });
						uni.showToast({ title: '网络异常，请稍后再试', icon: 'none' });
					}
				});
			}
		}
	}
</script>

<style>
.goods-detail-page {
	min-height: 100vh;
	background-color: #f5f5f5;
}

.detail-photo {
	width: 100%;
	background-color: #fff;
}
.detail-photo-img {
	width: 100%;
	display: block;
}
.detail-card {
	background-color: #fff;
	padding: 30rpx;
	margin-bottom: 20rpx;
}
.detail-row {
	color:#8b0ac7;
	font-size: 28rpx;
	line-height: 44rpx;
	margin-bottom: 16rpx;
}
.detail-row:last-child {
	margin-bottom: 0;
}

.detail-label {
	flex-shrink: 0;
}

.detail-value {
	color: #333;
	flex: 1;
}
.detail-row-block {
	flex-direction: column;
}
.detail-row-block .detail-label {
	width: auto;
	margin-bottom: 8rpx;
}
.detail-content {
	background-color: #fff;
	padding: 30rpx;
}
.detail-content-item {
	margin-bottom: 20rpx;
}
.detail-content-img {
	width: 100%;
	display: block;
	border-radius: 8rpx;
}
.detail-content-text {
	margin-top: 10rpx;
}
.detail-content-p {
	font-size: 28rpx;
	color: #333;
	line-height: 44rpx;
	margin-bottom: 8rpx;
}
.no-data {
	padding: 200rpx 0;
	text-align: center;
}
.no-data-text {
	color: #999;
	font-size: 28rpx;
}

.rate-block {
	padding: 10rpx 0;
}
.rate-question {
	font-size: 30rpx;
	font-weight: bold;
	color: #8b0ac7;
	margin-bottom: 12rpx;
	line-height: 44rpx;
}
.rate-answer {
	font-size: 28rpx;
	color: #333;
	line-height: 44rpx;
	margin-bottom: 16rpx;
}
.rate-row {
	display: flex;
	align-items: center;
}
.rate-thumbs {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
}
.rate-thumb {
	margin-right: 20rpx;
	padding: 8rpx 12rpx;
	border-radius: 12rpx;
	background-color: #f5f5f5;
	transition: all 0.2s;
}
.rate-thumb-active {
	background-color: #FFF8E1;
	border: 2rpx solid #FFC107;
	padding: 6rpx 10rpx;
}
.rate-thumb-disabled {
	opacity: 0.3;
}
.rate-thumb-icon {
	font-size: 36rpx;
	line-height: 1;
	filter: grayscale(1);
	opacity: 0.4;
}
.rate-thumb-active .rate-thumb-icon {
	filter: none;
	opacity: 1;
}
.rate-tip {
	font-size: 24rpx;
	color: #999;
	margin-left: 16rpx;
}
.rate-divider {
	height: 1rpx;
	background-color: #eee;
	margin: 20rpx 0;
}
.rate-submit-wrap {
	margin-top: 30rpx;
	padding-top: 24rpx;
	border-top: 1rpx solid #f0f0f0;
}
.rate-submit-btn {
	width: 100%;
	height: 88rpx;
	line-height: 88rpx;
	text-align: center;
	background: linear-gradient(90deg, #8b0ac7, #a640d4);
	color: #fff;
	font-size: 32rpx;
	border-radius: 44rpx;
	border: none;
}
.rate-submit-btn[disabled] {
	opacity: 0.6;
	color: #fff;
}
</style>
