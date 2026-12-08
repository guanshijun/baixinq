<template>
	<view class="detail-page">
		<!-- 加载中 -->
		<view v-if="loading" class="detail-loading">
			<view class="spinner"></view>
			<text class="loading-text">加载中...</text>
		</view>

		<!-- 无数据 -->
		<view v-else-if="!detail.id" class="detail-empty">
			<text class="empty-icon">📄</text>
			<text class="empty-text">训练记录不存在</text>
		</view>

		<!-- 详情 -->
		<view v-else class="detail-body">
			<!-- 顶部大卡片 -->
			<view class="detail-hero">
				<view class="hero-title">{{ detail.goods_name || detail.title || ('训练 #' + detail.id) }}</view>
				<view class="hero-sub">{{ detail.member_name || detail.name || detail.mobile || '' }}</view>
				<view class="hero-stats">
					<view class="hero-stat">
						<text class="hero-stat-val">{{ detail.timekeep }} 秒</text>
						<text class="hero-stat-lbl">训练时长</text>
					</view>
					<view class="hero-stat-divider"></view>
					<view class="hero-stat">
						<text class="hero-stat-val">{{ (detail.score || detail.like_count || detail.point || 0) }}</text>
						<text class="hero-stat-lbl">训练得分</text>
					</view>
				</view>
			</view>

			<!-- 基础信息 -->
			<view class="detail-section">
				<view class="section-title">基础信息</view>
				<view class="info-row">
					<text class="info-label">训练时间</text>
					<text class="info-value">{{ format_time(detail.add_time) }}</text>
				</view>
				<view class="info-row" v-if="detail.address || detail.store">
					<text class="info-label">训练门店</text>
					<text class="info-value">{{ detail.address || detail.store }}</text>
				</view>
				<view class="info-row" v-if="detail.audit">
					<text class="info-label">审核信息</text>
					<text class="info-value">{{ detail.audit }}</text>
				</view>
				<view class="info-row" v-if="detail.mobile">
					<text class="info-label">手机号</text>
					<text class="info-value">{{ detail.mobile }}</text>
				</view>
			</view>

			<!-- answer 详情（后端已 unserialize，前端直接渲染） -->
				<view v-if="answer_list.length > 0" class="detail-section">
				<view class="section-title">训练内容（{{ answer_list.length }}）</view>
				<view class="answer-list">
					<view class="answer-item" v-for="(item, idx) in answer_list" :key="idx">
						<view class="answer-idx">{{ idx + 1 }}</view>
						<view class="answer-body">
							<view v-if="item.type === 'str'" class="answer-text">{{ item.text }}</view>
							<template v-else>
								<view v-if="item.goods_name" class="answer-goods">{{ item.goods_name }}</view>
								<view v-if="item.desc" class="answer-desc">{{ item.desc }}</view>
								<view v-if="item.score" class="answer-score">得分：{{ item.score }}</view>
							</template>
						</view>
					</view>
				</view>
			</view>

			<!-- 原始数据（调试用，正式上线可删） -->
			<view v-if="show_raw" class="detail-section">
				<view class="section-title">原始数据（调试）</view>
				<view class="raw-data">{{ raw_json }}</view>
			</view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			id: 0,
			detail: {},
			loading: true,
			show_raw: false
		};
	},
	computed: {
		answer_list() {
			var a = this.detail.answer;
			if (!a) return [];
			var raw;
			if (Array.isArray(a)) {
				raw = a;
			} else if (typeof a === 'object') {
				raw = [];
				for (var k in a) raw.push(a[k]);
			} else {
				raw = [a];
			}
			// 统一成 {type:'str', text:'...'} 或 {type:'obj', goods_name:'...', ...}
			var out = [];
			for (var i = 0; i < raw.length; i++) {
				var it = raw[i];
				if (typeof it === 'string') {
					out.push({ type: 'str', text: it });
				} else if (it && typeof it === 'object') {
					out.push({
						type: 'obj',
						goods_name: it.name || it.title || it.goods_name || '',
						desc: it.content || it.desc || it.text || '',
						score: it.like_count || it.score || it.point || 0
					});
				} else {
					out.push({ type: 'str', text: String(it) });
				}
			}
			return out;
		},
		raw_json() {
			try { return JSON.stringify(this.detail, null, 2); }
			catch (e) { return ''; }
		}
	},
	onLoad(options) {
		this.id = options.id || 0;
		if (!this.id) {
			app.globalData.showToast('缺少 id 参数');
			setTimeout(() => uni.navigateBack(), 1500);
			return;
		}
		this.fetch_detail();
	},
	methods: {
		fetch_detail() {
			this.setData({ loading: true });
			uni.request({
				url: app.globalData.get_request_url('GetTraining', 'GoodsTraining'),
				method: 'POST',
				data: { id: this.id },
				dataType: 'json',
				success: (res) => {
					console.log('GetTraining 原始返回:', res.data);
					if (res.data.code == 0) {
						var d = res.data.data || {};
						console.log('GetTraining answer 类型:', typeof d.answer, d.answer);
						this.setData({ detail: d, loading: false });
					} else {
						app.globalData.showToast(res.data.msg || '获取失败');
						this.setData({ loading: false });
					}
				},
				fail: (err) => {
					console.log('GetTraining 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				}
			});
		},

		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			var d = new Date(n * 1000);
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()) +
				' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		},

		format_seconds(s) {
			var n = Number(s) || 0;
			if (!n) return '0秒';
			if (n < 60) return n + '秒';
			var m = Math.floor(n / 60);
			var sec = n % 60;
			return m + '分' + (sec > 0 ? sec + '秒' : '');
		}
	}
};
</script>

<style>
.detail-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 60rpx; }

/* Loading / Empty */
.detail-loading, .detail-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 200rpx 0;
}
.spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #c8161d; border-radius: 50%;
	animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text, .empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.empty-icon { font-size: 88rpx; }

/* Hero */
.detail-body { padding: 24rpx; }
.detail-hero {
	background: linear-gradient(135deg, #cf202d, #a90f16);
	border-radius: 20rpx; padding: 36rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(200, 22, 29, 0.25);
	color: #fff;
}
.hero-title { font-size: 34rpx; font-weight: bold; }
.hero-sub { font-size: 26rpx; opacity: 0.85; margin-top: 8rpx; }
.hero-stats {
	display: flex; align-items: center; justify-content: center;
	margin-top: 32rpx; background: rgba(255,255,255,0.15);
	border-radius: 16rpx; padding: 24rpx 0;
}
.hero-stat { flex: 1; text-align: center; }
.hero-stat-val { display: block; font-size: 40rpx; font-weight: bold; }
.hero-stat-lbl { font-size: 22rpx; opacity: 0.85; margin-top: 4rpx; }
.hero-stat-divider { width: 1rpx; height: 60rpx; background: rgba(255,255,255,0.3); }

/* Section */
.detail-section {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-top: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.section-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	margin-bottom: 20rpx; padding-left: 16rpx;
	border-left: 6rpx solid #c8161d;
}
.info-row {
	display: flex; justify-content: space-between; align-items: center;
	padding: 16rpx 0; border-bottom: 1rpx solid #f0f0f0;
}
.info-row:last-child { border-bottom: none; }
.info-label { font-size: 26rpx; color: #909399; flex-shrink: 0; }
.info-value { font-size: 26rpx; color: #303133; text-align: right; flex: 1; margin-left: 20rpx; }

/* Answer list */
.answer-list { margin-top: 8rpx; }
.answer-item {
	display: flex; padding: 20rpx 0;
	border-bottom: 1rpx dashed #eee;
}
.answer-item:last-child { border-bottom: none; }
.answer-idx {
	width: 48rpx; height: 48rpx; border-radius: 50%;
	background: #c8161d; color: #fff; font-size: 26rpx; font-weight: bold;
	display: flex; align-items: center; justify-content: center;
	flex-shrink: 0; margin-right: 20rpx;
}
.answer-body { flex: 1; }
.answer-text { font-size: 28rpx; color: #303133; line-height: 1.6; }
.answer-goods { font-size: 28rpx; font-weight: bold; color: #303133; }
.answer-desc { font-size: 26rpx; color: #606266; margin-top: 8rpx; line-height: 1.6; }
.answer-score { font-size: 24rpx; color: #c8161d; margin-top: 8rpx; }

.raw-data {
	font-size: 22rpx; color: #606266;
	background: #f4f5f7; padding: 20rpx;
	border-radius: 10rpx; word-break: break-all;
}
</style>
