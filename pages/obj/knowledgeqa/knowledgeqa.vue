<template>
	<view class="qa-page">
		<!-- 加载中 -->
		<view v-if="loading" class="qa-loading">
			<view class="qa-spinner"></view>
			<text class="qa-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="!has_data" class="qa-empty">
			<text class="qa-empty-icon">📭</text>
			<text class="qa-empty-text">暂无问答数据</text>
		</view>

		<!-- 问答卡片 -->
		<view v-else class="qa-body">
			<view class="qa-card">
				<view class="qa-card-row">
					<text class="qa-label qa-label-q">问题：</text>
					<text class="qa-content qa-content-q">{{ current_qa.ask || current_qa.question || current_qa.title || '未知问题' }}</text>
				</view>
				<view class="qa-card-row">
					<text class="qa-label qa-label-a">答案：</text>
					<rich-text class="qa-content qa-content-a" :nodes="current_qa.answer || current_qa.reply || current_qa.content || ''"></rich-text>
				</view>
			</view>

			<!-- 上一题 / 下一题 -->
			<view class="qa-nav">
				<view class="qa-nav-btn" :class="{ 'qa-nav-btn-disabled': active_page <= 1 }" @tap="prev">上一题</view>
				<view class="qa-nav-btn" :class="{ 'qa-nav-btn-disabled': has_next_page }" @tap="next">下一题</view>
			</view>

			<!-- 跳转输入 -->
			<view class="qa-jump">
				<text class="qa-jump-label">跳转到</text>
				<input class="qa-jump-input" type="number" v-model="jump_page" placeholder="" confirm-type="done" />
				<text class="qa-jump-page">页</text>
				<view class="qa-jump-btn" @tap="jump">跳转</view>
				<text class="qa-jump-tip">（共 {{ total_count }} 题，当前 {{ active_page }}）</text>
			</view>

			<view class="qa-footer-space"></view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			list: [],            // 后端返回全部题目 [{id, category_name, category_id, ask, answer}, ...]
			total_count: 0,      // list.length 同步后端 total
			current_index: 0,    // 0-based，对应 active_page - 1
			jump_page: '',
			loading: true,
			category_id: 0
		};
	},
	computed: {
		current_qa() {
			return this.list[this.current_index] || null;
		},
		has_data() {
			return !!this.current_qa && (this.current_qa.ask || this.current_qa.answer);
		},
		active_page() {
			return this.current_index + 1;
		},
		has_next_page() {
			return this.current_index >= this.total_count - 1;
		},
		has_prev_page() {
			return this.current_index <= 0;
		}
	},
	onShow() {
		app.globalData.page_event_onshow_handle();
	},
	onLoad(options) {
		// 后端 List 接收 category_id；前端从 disease 详情页传过来
		this.category_id = parseInt(options.category_id || options.id || '0', 10);
		this.fetch_list();
	},
	methods: {
		// 只请求一次，后端 List 返回 { list: [...], total: N }
		fetch_list() {
			this.setData({ loading: true });
			uni.request({
				url: app.globalData.get_request_url('List', 'Knowledgeqa'),
				method: 'POST',
				// category_id=0 表示全部问答；传真实分类ID则过滤
				data: { category_id: this.category_id },
				dataType: 'json',
				success: (res) => {
					console.log('Knowledgeqa/List 原始返回:', res.data);
					if (res.data.code == 0) {
						// ApiService::ApiDataReturn(SystemBaseService::DataReturn($result, ...))
						// 项目里 SystemBaseService::DataReturn($data, $msg, $code) → res.data.data.data = $result
						var result = null;
						var dd = res.data.data;
						if (dd && typeof dd === 'object') {
							result = dd.data !== undefined ? dd.data : dd;
						}

						var arr = [];
						var count = 0;
						if (result) {
							if (Array.isArray(result.list)) {
								arr = result.list;
							} else if (Array.isArray(result)) {
								arr = result;
							}
							count = Number(result.total || count || arr.length);
						}
						console.log('Knowledgeqa/List 解析: count=' + count + ', arr.length=' + arr.length + ', 首条=', arr.length ? arr[0] : '(空)');
						this.setData({
							list: arr.slice(),
							total_count: count || arr.length,
							current_index: 0,
							loading: false
						});
					} else {
						app.globalData.showToast(res.data.msg || '数据获取失败');
						this.setData({ loading: false });
					}
				},
				fail: (err) => {
					console.log('Knowledgeqa 请求失败:', err);
					app.globalData.showToast('网络异常，请稍后重试');
					this.setData({ loading: false });
				}
			});
		},

		prev() {
			if (this.has_prev_page) return;
			this.setData({ current_index: this.current_index - 1 });
			uni.pageScrollTo({ scrollTop: 0, duration: 200 });
		},
		next() {
			if (this.has_next_page) return;
			this.setData({ current_index: this.current_index + 1 });
			uni.pageScrollTo({ scrollTop: 0, duration: 200 });
		},
		jump() {
			var raw = String(this.jump_page || '').trim().replace(/[^0-9]/g, '');
			var n = raw ? parseInt(raw, 10) : 0;
			if (!n || n < 1) {
				app.globalData.showToast('请输入有效的页码');
				this.setData({ jump_page: '' });
				return;
			}
			if (n > this.total_count) {
				app.globalData.showToast('超出范围，共 ' + this.total_count + ' 题');
				this.setData({ jump_page: '' });
				return;
			}
			this.setData({ current_index: n - 1, jump_page: '' });
			uni.pageScrollTo({ scrollTop: 0, duration: 200 });
		}
	}
};
</script>

<style>
.qa-page { min-height: 100vh; background: #f4f5f7; padding: 24rpx; box-sizing: border-box; }

/* 加载中 */
.qa-loading { display: flex; flex-direction: column; align-items: center; padding: 160rpx 0; }
.qa-spinner { width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea; border-top-color: #c8161d; border-radius: 50%; animation: qa-spin 0.8s linear infinite; }
@keyframes qa-spin { to { transform: rotate(360deg); } }
.qa-loading-text { margin-top: 24rpx; font-size: 26rpx; color: #999; }

/* 空状态 */
.qa-empty { display: flex; flex-direction: column; align-items: center; padding: 160rpx 0; }
.qa-empty-icon { font-size: 88rpx; }
.qa-empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }

/* 问答卡片 */
.qa-body { padding-bottom: 20rpx; }
.qa-card {
	background: #fff; border-radius: 20rpx; padding: 40rpx 30rpx;
	box-shadow: 0 6rpx 20rpx rgba(0,0,0,0.08);
	border-top: 4rpx solid #c8161d;
}
.qa-card-row { display: flex; align-items: flex-start; margin-bottom: 30rpx; }
.qa-card-row:last-child { margin-bottom: 0; }

.qa-label { flex-shrink: 0; font-size: 30rpx; font-weight: bold; margin-right: 10rpx; line-height: 1.6; }
.qa-label-q { color: #c8161d; }
.qa-label-a { color: #333; }

.qa-content { flex: 1; font-size: 30rpx; line-height: 1.7; word-break: break-all; }
.qa-content-q { color: #c8161d; font-weight: bold; }
.qa-content-a { color: #333; }

/* 上一题 / 下一题 */
.qa-nav { display: flex; margin-top: 40rpx; }
.qa-nav-btn {
	flex: 1; text-align: center; padding: 24rpx 0; margin-right: 30rpx;
	font-size: 30rpx; color: #fff; font-weight: bold;
	background: linear-gradient(135deg, #cf202d, #a90f16);
	border-radius: 34rpx; box-shadow: 0 6rpx 16rpx rgba(200, 22, 29, 0.25);
}
.qa-nav-btn:last-child { margin-right: 0; }
.qa-nav-btn-disabled {
	color: #aaa; background: #e0e0e0; box-shadow: none;
}

/* 跳转输入 */
.qa-jump {
	display: flex; align-items: center; flex-wrap: wrap;
	margin-top: 36rpx; padding: 24rpx 0;
	border-top: 1rpx solid #eaeaea;
}
.qa-jump-label { font-size: 28rpx; color: #555; margin-right: 12rpx; }
.qa-jump-input {
	width: 110rpx; height: 60rpx; padding: 0 16rpx;
	text-align: center; font-size: 28rpx;
	background: #fff; border: 2rpx solid #ddd; border-radius: 10rpx;
}
.qa-jump-page { font-size: 28rpx; color: #555; margin: 0 12rpx 0 10rpx; }
.qa-jump-btn {
	padding: 12rpx 32rpx; font-size: 28rpx; color: #fff; font-weight: bold;
	background: linear-gradient(135deg, #cf202d, #a90f16); border-radius: 30rpx;
}
.qa-jump-tip { width: 100%; margin-top: 16rpx; font-size: 24rpx; color: #999; }

.qa-footer-space { height: 50rpx; }
</style>
