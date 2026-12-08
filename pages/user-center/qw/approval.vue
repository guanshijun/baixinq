<template>
	<view class="ap-page">
		<!-- 待办统计 -->
		<view class="ap-summary">
			<view class="ap-summary-num">{{ list.length }}</view>
			<view class="ap-summary-text">个审批分类</view>
		</view>

		<!-- 分类列表（点击展开子菜单） -->
		<view v-if="list.length > 0" class="ap-list">
			<view
				v-for="(item, index) in list"
				:key="index"
				class="ap-item"
			>
				<view class="ap-item-head" @tap="toggleItem(item)">
					<view class="ap-item-title">{{ item.name || item.title || '审批分类' }}</view>
					<view class="ap-item-count">{{ item.templates.length }} 项</view>
					<view class="ap-item-arrow" :class="{ 'ap-arrow-open': expanded_id === item.id }">▾</view>
				</view>
				<view v-if="expanded_id === item.id" class="ap-sub-list">
					<view
						v-for="(sub, si) in item.templates"
						:key="si"
						class="ap-sub-item"
						@tap="tapTemplate(sub)"
					>
						<view class="ap-sub-dot"></view>
						<view class="ap-sub-name">{{ sub.name }}</view>
					</view>
					<view v-if="item.templates.length === 0" class="ap-sub-empty">该分类暂无审批模板</view>
				</view>
			</view>
		</view>

		<!-- 空状态 -->
		<view v-if="!loading && list.length === 0" class="ap-empty">
			<view class="ap-empty-icon">📋</view>
			<view class="ap-empty-text">{{ error_msg || '暂无审批分类' }}</view>
			<view v-if="error_msg" class="ap-empty-retry" @tap="getList">重新加载</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="ap-loading">
			<text>加载中...</text>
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
				error_msg: '',
				expanded_id: null
			};
		},

		onLoad() {
			this.getList();
		},

		onPullDownRefresh() {
			this.getList();
		},

		methods: {
			getList() {
				var self = this;
				self.loading = true;
				self.error_msg = '';
				var base = ((app.globalData.data && app.globalData.data.request_url) || '').replace(/\/$/, '');
				var api_url = base + '/api/plugins/index?pluginsname=qw&pluginscontrol=category&pluginsaction=index';
				uni.request({
					url: api_url,
					method: 'GET',
					data: {},
					dataType: 'json',
					success: (res) => {
						uni.stopPullDownRefresh();
						var d = res.data || {};
						console.log('审批列表接口返回:', d);
						var list = self.extractList(d);
						console.log('审批列表解析结果:', list);
						// 规范化：保证 templates 一定是数组（模板中直接使用 item.templates）
						list = list.map(function(it) {
							it = Object.assign({}, it);
							it.templates = Array.isArray(it.templates) ? it.templates : [];
							return it;
						});
						if (list.length === 0 && d.code != 0 && d.code != '0' && d.code != 200) {
							self.error_msg = d.msg || '获取待办审批失败';
						}
						self.list = list;
					},
					fail: (err) => {
						uni.stopPullDownRefresh();
						console.log('审批列表接口请求失败:', err);
						self.list = [];
						self.error_msg = '网络异常，请稍后重试';
					},
					complete: () => {
						self.loading = false;
					}
				});
			},

			// 从任意层级的返回结构中提取对象数组
			extractList(d) {
				if (!d) return [];
				if (Array.isArray(d)) return d;
				var direct = d.list || d.items || d.rows || d.records || d.data;
				if (Array.isArray(direct)) return direct;
				var found = null;
				var walk = function(node, depth) {
					if (found || !node || depth > 4) return;
					if (Array.isArray(node)) {
						if (node.length > 0 && typeof node[0] === 'object' && node[0] !== null) {
							found = node;
						}
						return;
					}
					if (typeof node === 'object') {
						for (var k in node) {
							if (!Object.prototype.hasOwnProperty.call(node, k)) continue;
							walk(node[k], depth + 1);
							if (found) return;
						}
					}
				};
				walk(d, 0);
				if (found) return found;
				// 兜底：对象字典转数组（如 { "1": {...}, "2": {...} }）
				var obj = (d.data && typeof d.data === 'object' && !Array.isArray(d.data)) ? d.data : d;
				var keys = Object.keys(obj).filter(function(k) {
					var v = obj[k];
					return v && typeof v === 'object' && !Array.isArray(v);
				});
				return keys.map(function(k) {
					var item = Object.assign({}, obj[k]);
					if (!item.id) item.id = k;
					return item;
				});
			},

			toggleItem(item) {
				var templates = item.templates || [];
				if (templates.length === 0) {
					app.globalData.showToast('该分类暂无审批模板');
					return;
				}
				this.expanded_id = this.expanded_id === item.id ? null : item.id;
			},

			tapTemplate(sub) {
				if (!sub) return;
				if (!sub.template_id) {
					app.globalData.showToast('该模板缺少模板ID');
					return;
				}
				uni.navigateTo({
					url: '/pages/user-center/qw/templist?template_id=' + encodeURIComponent(sub.template_id) + '&name=' + encodeURIComponent(sub.name || '')
				});
			}
		}
	};
</script>

<style>
	.ap-page {
		min-height: 100vh;
		background: #f4f5f7;
		padding: 30rpx;
		box-sizing: border-box;
	}

	/* 统计 */
	.ap-summary {
		display: flex;
		align-items: baseline;
		padding: 8rpx 8rpx 26rpx;
	}
	.ap-summary-num {
		font-size: 52rpx;
		font-weight: 700;
		color: #f5576c;
		line-height: 1;
	}
	.ap-summary-text {
		margin-left: 12rpx;
		font-size: 26rpx;
		color: #9ca3af;
	}

	/* 列表 */
	.ap-list {
		display: flex;
		flex-direction: column;
		gap: 24rpx;
	}
	.ap-item {
		background: #fff;
		border-radius: 20rpx;
		padding: 30rpx 28rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
		transition: transform 0.2s;
	}
	.ap-item:active {
		transform: scale(0.98);
	}
	.ap-item-head {
		display: flex;
		align-items: center;
	}
	.ap-item-title {
		flex: 1;
		min-width: 0;
		font-size: 30rpx;
		font-weight: 600;
		color: #1f2937;
		line-height: 1.4;
	}
	.ap-item-count {
		flex-shrink: 0;
		font-size: 22rpx;
		color: #9ca3af;
		margin-right: 12rpx;
	}
	.ap-item-arrow {
		flex-shrink: 0;
		width: 32rpx;
		text-align: center;
		font-size: 26rpx;
		color: #b0b3bb;
		transition: transform 0.25s;
		transform: rotate(-90deg);
	}
	.ap-item-arrow.ap-arrow-open {
		transform: rotate(0deg);
	}

	/* 子菜单 */
	.ap-sub-list {
		margin-top: 20rpx;
		padding-top: 12rpx;
		border-top: 1rpx solid #f0f1f3;
	}
	.ap-sub-item {
		display: flex;
		align-items: center;
		padding: 20rpx 4rpx;
	}
	.ap-sub-item:active {
		background: #f7f8fa;
	}
	.ap-sub-dot {
		width: 10rpx;
		height: 10rpx;
		border-radius: 50%;
		background: #667eea;
		margin-right: 18rpx;
		flex-shrink: 0;
	}
	.ap-sub-name {
		flex: 1;
		min-width: 0;
		font-size: 27rpx;
		color: #4b5563;
		line-height: 1.5;
	}
	.ap-sub-empty {
		padding: 24rpx 4rpx;
		font-size: 24rpx;
		color: #b0b3bb;
		text-align: center;
	}

	/* 空状态 */
	.ap-empty {
		padding: 160rpx 40rpx;
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.ap-empty-icon {
		font-size: 96rpx;
		margin-bottom: 20rpx;
	}
	.ap-empty-text {
		font-size: 26rpx;
		color: #9ca3af;
		text-align: center;
		line-height: 1.6;
	}
	.ap-empty-retry {
		margin-top: 30rpx;
		padding: 14rpx 44rpx;
		font-size: 26rpx;
		color: #fff;
		border-radius: 32rpx;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	}

	/* 加载 */
	.ap-loading {
		padding: 40rpx 0;
		text-align: center;
		font-size: 26rpx;
		color: #9ca3af;
	}
</style>
