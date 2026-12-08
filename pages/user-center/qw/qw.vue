<template>
	<view class="qw-page">
		<!-- 订阅卡片格子 -->
		<view class="qw-grid">
			<view class="qw-card-cell">
				<view class="qw-card-icon qw-icon-contract">
					<text class="qw-icon-emoji">📄</text>
				</view>
				<view class="qw-card-main">
					<view class="qw-card-title">合同通知</view>
					<view class="qw-card-desc">合同有新动态时及时推送</view>
				</view>
				<button class="qw-sub-btn" :class="{ 'qw-sub-btn-done': subscribedContract }" @tap="subscribeMessage">
					{{ subscribedContract ? '已订阅' : '订阅' }}
				</button>
			</view>

			<view class="qw-card-cell">
				<view class="qw-card-icon qw-icon-approval">
					<text class="qw-icon-emoji">✅</text>
				</view>
				<view class="qw-card-main">
					<view class="qw-card-title">审批通知</view>
					<view class="qw-card-desc">审批进度更新第一时间送达</view>
				</view>
				<button class="qw-sub-btn" :class="{ 'qw-sub-btn-done': subscribedApproval }" @tap="approvalMessage">
					{{ subscribedApproval ? '已订阅' : '订阅' }}
				</button>
			</view>

			<view class="qw-card-cell">
				<view class="qw-card-icon qw-icon-approval-list">
					<text class="qw-icon-emoji">📋</text>
				</view>
				<view class="qw-card-main">
					<view class="qw-card-title">待办审批</view>
					<view class="qw-card-desc">查看并处理待办审批事项</view>
				</view>
				<button class="qw-sub-btn qw-sub-btn-enter" @tap="approvalEnter">进入</button>
			</view>
		</view>

		<!-- 订阅状态 -->
		<view v-if="subscribeStatus" class="qw-status" :class="'qw-status-' + subscribeStatus.type">
			<text class="qw-status-icon">{{ subscribeStatus.type === 'success' ? '✓' : '!' }}</text>
			<text class="qw-status-text">{{ subscribeStatus.msg }}</text>
		</view>

		<!-- 底部说明 -->
		<view class="qw-tips">
			<text>说明：订阅消息由微信提供。您可多次点击续期，每次授权对应一条推送额度。</text>
		</view>
	</view>
</template>

<script>
	var app = getApp();

	export default {
		data() {
			return {
				tmplId: 'oa96m-4wo_hAiv_fOrk2sN0NgSOoNZMIiuyzwB056uE',
				template_title: '订阅项目进展更新提醒',
				approvalTmplId: '-Ny-EPMXdV9-WhFeYh4KNWzGtcJ-8aPBelLfCMY48dg',
				approval_template_title: '您有新的审批通知!  请通过企微处理',
				subscribedContract: false,
				subscribedApproval: false,
				currentType: 'contract',
				subscribeStatus: null
			};
		},
		methods: {
			subscribeMessage() {
				this.currentType = 'contract';
				// #ifdef MP-WEIXIN
				var self = this;
				var tmplId = this.tmplId;
				if (!tmplId) {
					self.subscribeStatus = { type: 'warn', msg: '该模板暂未配置，请联系管理员' };
					app.globalData.showToast('模板未配置');
					return;
				}
				uni.requestSubscribeMessage({
					tmplIds: [tmplId],
					success: (res) => {
						console.log('合同订阅授权结果:', res);
						if (res.errMsg !== 'requestSubscribeMessage:ok') {
							self.subscribeStatus = { type: 'warn', msg: '订阅请求失败：' + res.errMsg };
							app.globalData.showToast('订阅请求失败');
							return;
						}
						var result = res[tmplId];
						if (result === 'accept') {
							uni.showLoading({ title: '保存中...' });
							var req_data = {
								tmpl_id: tmplId,
								subscribe_title: self.template_title
							};
							console.log('Qwapi/SaveAuthorize 请求体:', req_data);
							uni.request({
								url: app.globalData.get_request_url('SaveAuthorize', 'Qwapi'),
								method: 'POST',
								data: req_data,
								dataType: 'json',
								success: (r) => {
									uni.hideLoading();
									console.log('Qwapi/SaveAuthorize 返回:', r.data);
									var d = r.data || {};
									self.subscribedContract = true;
									self.subscribeStatus = {
										type: 'success',
										msg: d.code == 0 ? self.template_title + ' 订阅成功！' : '订阅成功（后端保存失败：' + (d.msg || '未知') + '）'
									};
									app.globalData.showToast('订阅成功', 'success');
								},
								fail: (err) => {
									uni.hideLoading();
									console.log('Qwapi/SaveAuthorize 请求失败:', err);
									self.subscribedContract = true;
									self.subscribeStatus = {
										type: 'success',
										msg: '订阅成功（网络异常，刷新页面后可同步到服务器）'
									};
									app.globalData.showToast('订阅成功');
								}
							});
						} else if (result === 'reject') {
							self.subscribeStatus = { type: 'warn', msg: '您已拒绝订阅，将无法收到通知' };
							app.globalData.showToast('您已拒绝订阅');
						} else if (result === 'ban') {
							self.subscribeStatus = { type: 'warn', msg: '模板已被禁用，请联系管理员' };
							app.globalData.showToast('模板已被禁用');
						} else if (result === 'filter') {
							self.subscribeStatus = { type: 'warn', msg: '订阅消息被过滤，请稍后重试' };
							app.globalData.showToast('订阅消息被过滤');
						} else {
							self.subscribeStatus = { type: 'warn', msg: '订阅状态：' + result };
						}
					},
					fail: (err) => {
						console.log('合同订阅授权失败:', err);
						self.subscribeStatus = { type: 'warn', msg: '授权失败：' + (err.errMsg || '未知错误') };
						app.globalData.showToast('授权失败');
					}
				});
				// #endif

				// #ifndef MP-WEIXIN
				app.globalData.showToast('仅支持微信小程序端订阅');
				// #endif
			},

			approvalEnter() {
				uni.navigateTo({
					url: '/pages/user-center/qw/approval'
				});
			},

			approvalMessage() {
				this.currentType = 'approval';
				// #ifdef MP-WEIXIN
				var self = this;
				var tmplId = this.approvalTmplId;
				if (!tmplId) {
					self.subscribeStatus = { type: 'warn', msg: '该模板暂未配置，请联系管理员' };
					app.globalData.showToast('模板未配置');
					return;
				}
				uni.requestSubscribeMessage({
					tmplIds: [tmplId],
					success: (res) => {
						console.log('审批订阅授权结果:', res);
						if (res.errMsg !== 'requestSubscribeMessage:ok') {
							self.subscribeStatus = { type: 'warn', msg: '订阅请求失败：' + res.errMsg };
							app.globalData.showToast('订阅请求失败');
							return;
						}
						var result = res[tmplId];
						if (result === 'accept') {
							
							var req_data = {
								tmpl_id: tmplId,
								subscribe_title: self.approval_template_title
							};
							console.log('Qwapi/approval 请求体:', req_data);
							

						} else if (result === 'reject') {
							self.subscribeStatus = { type: 'warn', msg: '您已拒绝订阅，将无法收到通知' };
							app.globalData.showToast('您已拒绝订阅');
						} else if (result === 'ban') {
							self.subscribeStatus = { type: 'warn', msg: '模板已被禁用，请联系管理员' };
							app.globalData.showToast('模板已被禁用');
						} else if (result === 'filter') {
							self.subscribeStatus = { type: 'warn', msg: '订阅消息被过滤，请稍后重试' };
							app.globalData.showToast('订阅消息被过滤');
						} else {
							self.subscribeStatus = { type: 'warn', msg: '订阅状态：' + result };
						}
					},
					fail: (err) => {
						console.log('审批订阅授权失败:', err);
						self.subscribeStatus = { type: 'warn', msg: '授权失败：' + (err.errMsg || '未知错误') };
						app.globalData.showToast('授权失败');
					}
				});
				// #endif

				// #ifndef MP-WEIXIN
				app.globalData.showToast('仅支持微信小程序端订阅');
				// #endif
			},

			doSubscribe() {
				var self = this;
				var tmplId = this.currentType === 'approval' ? this.approvalTmplId : this.tmplId;
				if (!tmplId) {
					self.subscribeStatus = { type: 'warn', msg: '该模板暂未配置，请联系管理员' };
					app.globalData.showToast('模板未配置');
					return;
				}
				uni.requestSubscribeMessage({
					tmplIds: [tmplId],
					success: (res) => {
						console.log('订阅消息授权结果:', res);
						if (res.errMsg !== 'requestSubscribeMessage:ok') {
							self.subscribeStatus = { type: 'warn', msg: '订阅请求失败：' + res.errMsg };
							app.globalData.showToast('订阅请求失败');
							return;
						}
						var result = res[tmplId];
						if (result === 'accept') {
							self.saveAuthorize(tmplId);
						} else if (result === 'reject') {
							self.subscribeStatus = { type: 'warn', msg: '您已拒绝订阅，将无法收到通知' };
							app.globalData.showToast('您已拒绝订阅');
						} else if (result === 'ban') {
							self.subscribeStatus = { type: 'warn', msg: '模板已被禁用，请联系管理员' };
							app.globalData.showToast('模板已被禁用');
						} else if (result === 'filter') {
							self.subscribeStatus = { type: 'warn', msg: '订阅消息被过滤，请稍后重试' };
							app.globalData.showToast('订阅消息被过滤');
						} else {
							self.subscribeStatus = { type: 'warn', msg: '订阅状态：' + result };
						}
					},
					fail: (err) => {
						console.log('订阅消息授权失败:', err);
						self.subscribeStatus = { type: 'warn', msg: '授权失败：' + (err.errMsg || '未知错误') };
						app.globalData.showToast('授权失败');
					}
				});
			},

			saveAuthorize(tmplId) {
				var self = this;
				var isApproval = this.currentType === 'approval';
				var title = isApproval ? this.approval_template_title : this.template_title;
				var subscribedKey = isApproval ? 'subscribedApproval' : 'subscribedContract';

				uni.showLoading({ title: '保存中...' });
				var req_data = {
					tmpl_id: tmplId,
					subscribe_title: title
				};
				var action = isApproval ? 'approval' : 'SaveAuthorize';
				console.log(action + ' 请求体:', req_data);
				uni.request({
					url: app.globalData.get_request_url(action, 'Qwapi'),
					method: 'POST',
					data: req_data,
					dataType: 'json',
					success: (res) => {
						uni.hideLoading();
						console.log('SaveAuthorize 返回:', res.data);
						var d = res.data || {};
						self[subscribedKey] = true;
						if (d.code == 0) {
							self.subscribeStatus = {
								type: 'success',
								msg: title + ' 订阅成功！'
							};
							app.globalData.showToast('订阅成功', 'success');
						} else {
							self.subscribeStatus = {
								type: 'success',
								msg: '订阅成功（后端保存失败：' + (d.msg || '未知') + '）'
							};
							app.globalData.showToast('订阅成功');
						}
					},
					fail: (err) => {
						uni.hideLoading();
						console.log('SaveAuthorize 请求失败:', err);
						self[subscribedKey] = true;
						self.subscribeStatus = {
							type: 'success',
							msg: '订阅成功（网络异常，刷新页面后可同步到服务器）'
						};
						app.globalData.showToast('订阅成功');
					}
				});
			}
		}
	};
</script>

<style>
	.qw-page {
		min-height: 100vh;
		background: #f4f5f7;
		padding: 30rpx;
		box-sizing: border-box;
	}

	/* 卡片格子容器 */
	.qw-grid {
		display: flex;
		flex-direction: column;
		gap: 24rpx;
	}

	/* 单个订阅卡片 */
	.qw-card-cell {
		background: #fff;
		border-radius: 20rpx;
		padding: 32rpx 28rpx;
		display: flex;
		align-items: center;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
		transition: transform 0.2s;
	}
	.qw-card-cell:active {
		transform: scale(0.98);
	}

	/* 图标区 */
	.qw-card-icon {
		width: 88rpx;
		height: 88rpx;
		border-radius: 20rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 24rpx;
		flex-shrink: 0;
	}
	.qw-icon-contract {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	}
	.qw-icon-approval {
		background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
	}
	.qw-icon-approval-list {
		background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
	}
	.qw-icon-emoji {
		font-size: 44rpx;
	}

	/* 文字信息区 */
	.qw-card-main {
		flex: 1;
		min-width: 0;
	}
	.qw-card-title {
		font-size: 30rpx;
		font-weight: 600;
		color: #1f2937;
		margin-bottom: 8rpx;
	}
	.qw-card-desc {
		font-size: 24rpx;
		color: #9ca3af;
	}

	/* 订阅按钮 */
	.qw-sub-btn {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: #fff;
		font-size: 26rpx;
		font-weight: 500;
		border-radius: 32rpx;
		height: 60rpx;
		line-height: 60rpx;
		padding: 0 28rpx;
		border: none;
		flex-shrink: 0;
		margin-left: 16rpx;
	}
	.qw-sub-btn::after {
		border: none;
	}
	.qw-sub-btn-done {
		background: #f0f0f0;
		color: #9ca3af;
		box-shadow: none;
	}
	.qw-sub-btn-enter {
		background: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
	}

	/* 状态提示 */
	.qw-status {
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 20rpx 24rpx;
		border-radius: 16rpx;
		margin-top: 24rpx;
		margin-bottom: 30rpx;
	}
	.qw-status .qw-status-icon {
		margin-right: 12rpx;
		font-weight: bold;
		font-size: 28rpx;
	}
	.qw-status .qw-status-text {
		font-size: 26rpx;
	}
	.qw-status-success {
		background: rgba(103, 194, 58, 0.1);
		color: #67c23a;
	}
	.qw-status-success .qw-status-icon {
		color: #67c23a;
	}
	.qw-status-warn {
		background: rgba(230, 162, 60, 0.1);
		color: #e6a23c;
	}
	.qw-status-warn .qw-status-icon {
		color: #e6a23c;
	}

	/* 底部说明 */
	.qw-tips {
		text-align: center;
		font-size: 22rpx;
		color: #b0b3bb;
		line-height: 1.6;
	}
</style>
