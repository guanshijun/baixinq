<template>
	<view class="count-page">
		<!-- 下拉刷新提示 -->
		<view v-if="refreshing" class="refresh-tip">正在刷新...</view>

		<!-- 搜索筛选 -->
		<view class="filter-bar">
			<input class="filter-input" v-model="filter_keyword" placeholder="输入店员名称" confirm-type="search" @confirm="on_filter" @input="on_input_filter" />
			<view class="filter-btn" @tap="on_filter">搜索</view>
		</view>

		<!-- 列表数据 -->
		<view v-if="load_status == 0" class="loading-content">
			<text class="loading-text">加载中...</text>
		</view>
		

		<block v-else>
			<view v-if="data_list.length > 0" class="answer-list">
				<view v-for="(item, idx) in data_list" :key="idx" class="answer-item"  @tap="select_item" :data-item="item" >
					<view class="answer-header">
						<view class="answer-title">
							<text class="answer-name">{{ item.member_name || '--' }}</text>
							<text class="answer-nick">{{ item.nickname || '' }}</text>
						</view>
						<view class="answer-score">{{ item.score || 0 }}分</view>
					</view>
					<view class="answer-body">
						<view class="answer-row">
							<text class="answer-label">核验者</text>
							<text class="answer-value">{{ item.audit || '--' }}</text>
						</view>
						
						<view v-if="item.scene_type < 2" class="answer-row">
							<text class="answer-label">场景类型</text>
							<text class="answer-value answer-content">{{ item.scene_type == 1 ? '真实场景' : '模拟场景' }}</text>
						</view>

						<view  class="answer-row">
							<text class="answer-label">核验时间</text>
							<text class="answer-value answer-content">{{  format_time(item.add_time) || '--' }}</text>
						</view>
						
					</view>
					<view v-if="item.add_time" class="answer-footer">
						<text class="answer-time">{{ format_time(item.add_time) }}</text>
					</view>
				</view>
			</view>

			<!-- 空数据 -->
			<view v-else class="no-data">
				<text class="no-data-icon">📋</text>
				<text class="no-data-text">暂无数据</text>
			</view>

			<!-- 加载更多 -->
			<view class="load-more" v-if="data_list.length > 0">
				<text v-if="loading_more" class="load-more-text">加载中...</text>
				<text v-else-if="no_more" class="load-more-text">没有更多数据了</text>
				<text v-else class="load-more-tip">上拉加载更多</text>
			</view>
		</block>
	</view>
</template>

<script>
	const app = getApp();

	export default {
		data() {
			return {
				load_status: 0,
				data_list: [],
				page: 1,
				page_size: 10,
				total: 0,
				no_more: false,
				loading_more: false,
				refreshing: false,
				filter_keyword: '',
				filter_member_id: '',
				filter_member_name: '',
				scene_id: '',
			};
		},

		onLoad(options) {
			if (options) {
				var data = {};
				if (options.member_id) {
					data.filter_member_id = options.member_id;
				}
				if (options.scene_id) {
					data.scene_id = options.scene_id;
				}
				if (options.sname) {
					data.sname = options.sname;
				}
				
				this.setData(data);
				
			}
			this.load_data(true);
		},

		// 下拉刷新
		onPullDownRefresh() {
			this.setData({ refreshing: true });
			this.load_data(true, () => {
				uni.stopPullDownRefresh();
				this.setData({ refreshing: false });
			});
		},

		// 上拉加载
		onReachBottom() {
			if (!this.no_more && !this.loading_more && this.data_list.length > 0) {
				this.load_data(false);
			}
		},

		methods: {
			// 选择项
			select_item(e) {
				var item = e.currentTarget.dataset.item;
				if (item) {
					uni.navigateTo({
						url: '/pages/user-center/scene-cont/scene-detail/scene-detail?id=' + item.id + '&scene_id=' + item.scene_id + '&sname=' + this.sname,
					});
				}
			},
			// 键盘输入防抖筛选
			on_input_filter(e) {
				var val = (e.detail.value || '').trim();
				if (this._filter_timer) {
					clearTimeout(this._filter_timer);
				}
				this._filter_timer = setTimeout(() => {
					this.on_filter();
				}, 500);
			},

			// 筛选
			on_filter() {

				var val = this.filter_keyword.trim();
				this.setData({
					filter_member_name: val,
					page: 1,
					data_list: [],
					no_more: false,
				});



				this.load_data(true);
			},

			// 加载数据
			load_data(isRefresh, callback) {
				if (isRefresh) {
					this.setData({ page: 1 });
				} else {
					if (this.no_more || this.loading_more) return;
					this.setData({ loading_more: true });
				}

				console.log('scene_id:', this.scene_id);

				var params = {
					page: this.page,
					page_size: this.page_size,
					scene_id: this.scene_id,
				};
				if (this.filter_member_name) {
					params.member_name = this.filter_member_name;
				}

				uni.request({
					url: app.globalData.get_request_url('list', 'MemberAnswer'),
					method: 'POST',
					data: params,
					dataType: 'json',
					success: (res) => {
						//console.log('MemberAnswer/list 响应:', JSON.stringify(res.data));
						if (res.data.code == 0) {
							var payload = res.data.data || {};
							var list = [];
							if (Array.isArray(payload)) {
								list = payload;
							} else if (Array.isArray(payload.list)) {
								list = payload.list;
							} else if (Array.isArray(payload.rows)) {
								list = payload.rows;
							} else if (Array.isArray(payload.data)) {
								list = payload.data;
							}

							var total   = payload.total || 0;
							var newPage = isRefresh ? 1 : this.page;
							var newList = isRefresh ? list : this.data_list.concat(list);
							var hasMore = newList.length < total;

							this.setData({
								data_list: newList,
								total: total,
								page: newPage + 1,
								no_more: !hasMore,
								load_status: 1,
								loading_more: false,
							});
						} else {
							uni.showToast({ title: res.data.msg || '加载失败', icon: 'none' });
							this.setData({ load_status: 1, loading_more: false });
						}
					},
					fail: () => {
						uni.showToast({ title: '网络错误', icon: 'none' });
						this.setData({ load_status: 1, loading_more: false });
					},
					complete: () => {
						if (callback) callback();
					}
				});
			},

			// 格式化时间
			format_time(timestamp) {
				if (!timestamp) return '';
				var d = new Date(timestamp * 1000);
				if (isNaN(d.getTime())) {
					d = new Date(timestamp);
				}
				var y = d.getFullYear();
				var m = (d.getMonth() + 1).toString().padStart(2, '0');
				var day = d.getDate().toString().padStart(2, '0');
				var h = d.getHours().toString().padStart(2, '0');
				var mi = d.getMinutes().toString().padStart(2, '0');
				return y + '-' + m + '-' + day + ' ' + h + ':' + mi;
			},
		}
	};
</script>

<style>
	.count-page {
		min-height: 100vh;
		background: linear-gradient(180deg, #e8f0fe 0%, #f0f2f5 30%, #f5f7fa 100%);
		padding-bottom: 40rpx;
	}

	/* 刷新提示 */
	.refresh-tip {
		text-align: center;
		padding: 20rpx;
		font-size: 26rpx;
		color: #1677ff;
	}

	/* 筛选栏 */
	.filter-bar {
		display: flex;
		align-items: center;
		padding: 20rpx 24rpx;
		background: #fff;
		box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.04);
	}
	.filter-input {
		flex: 1;
		height: 72rpx;
		line-height: 72rpx;
		padding: 0 24rpx;
		background: #f5f7fa;
		border-radius: 36rpx;
		font-size: 28rpx;
		color: #333;
	}
	.filter-btn {
		margin-left: 16rpx;
		padding: 0 28rpx;
		height: 72rpx;
		line-height: 72rpx;
		background: linear-gradient(135deg, #1677ff, #4096ff);
		color: #fff;
		font-size: 28rpx;
		border-radius: 36rpx;
		box-shadow: 0 4rpx 12rpx rgba(22, 119, 255, 0.25);
	}

	/* 加载中 */
	.loading-content {
		display: flex;
		justify-content: center;
		align-items: center;
		padding-top: 200rpx;
	}
	.loading-text {
		font-size: 28rpx;
		color: #999;
	}

	/* 列表 */
	.answer-list {
		padding: 24rpx;
	}
	.answer-item {
		background: #fff;
		border-radius: 20rpx;
		margin-bottom: 24rpx;
		overflow: hidden;
		box-shadow: 0 8rpx 24rpx rgba(22, 119, 255, 0.08);
		position: relative;
	}
	.answer-item::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 8rpx;
		background: linear-gradient(180deg, #1677ff, #4096ff);
	}

	.answer-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 28rpx 32rpx;
		border-bottom: 1rpx solid #f5f5f5;
		background: linear-gradient(90deg, #f8faff 0%, #fff 60%);
	}
	.answer-title {
		display: flex;
		align-items: center;
		flex-wrap: wrap;
	}
	.answer-name {
		font-size: 32rpx;
		font-weight: 600;
		color: #1a1a1a;
		margin-right: 12rpx;
	}
	.answer-nick {
		font-size: 24rpx;
		color: #999;
		background: #f0f5ff;
		padding: 4rpx 16rpx;
		border-radius: 20rpx;
	}
	.answer-score {
		font-size: 36rpx;
		font-weight: 600;
		color: #1677ff;
		background: linear-gradient(135deg, #e8f0fe, #f0f5ff);
		padding: 8rpx 24rpx;
		border-radius: 28rpx;
	}

	.answer-body {
		padding: 24rpx 32rpx;
	}
	.answer-row {
		display: flex;
		align-items: flex-start;
		padding: 12rpx 0;
	}
	.answer-label {
		font-size: 26rpx;
		color: #999;
		width: 160rpx;
		flex-shrink: 0;
	}
	.answer-value {
		font-size: 26rpx;
		color: #333;
		flex: 1;
	}
	.answer-content {
		line-height: 1.6;
		word-break: break-all;
	}

	.answer-footer {
		padding: 20rpx 32rpx;
		background: #fafbfc;
		border-top: 1rpx solid #f0f0f0;
	}
	.answer-time {
		font-size: 24rpx;
		color: #999;
	}

	/* 空数据 */
	.no-data {
		display: flex;
		flex-direction: column;
		align-items: center;
		padding-top: 200rpx;
	}
	.no-data-icon {
		font-size: 120rpx;
		margin-bottom: 24rpx;
	}
	.no-data-text {
		font-size: 28rpx;
		color: #999;
	}

	/* 加载更多 */
	.load-more {
		padding: 32rpx;
		text-align: center;
	}
	.load-more-text {
		font-size: 26rpx;
		color: #999;
	}
	.load-more-tip {
		font-size: 26rpx;
		color: #1677ff;
	}
</style>
