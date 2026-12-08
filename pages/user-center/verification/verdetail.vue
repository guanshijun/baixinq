<template>
	<view class="detail-page">
		<!-- 加载中 -->
		<view v-if="loading" class="detail-loading">
			<view class="spinner"></view>
			<text class="loading-text">加载中...</text>
		</view>

		<!-- 无数据 -->
		<view v-else-if="!detail" class="detail-empty">
			<text class="empty-icon">📄</text>
			<text class="empty-text">核验记录不存在</text>
		</view>

		<!-- 详情 -->
		<view v-else class="detail-body">
			<!-- 顶部大卡片 -->
			<view class="detail-hero">
				<view class="hero-title">{{ detail.disease || detail.goods_name || detail.title || ('核验 #' + detail.id) }}</view>
				<view class="hero-sub">{{ detail.member_name || detail.name || detail.mobile || '' }}</view>
				<view class="hero-stats">
					<view class="hero-stat">
						<text class="hero-stat-val">{{ detail.score || 0 }}</text>
						<text class="hero-stat-lbl">得分</text>
					</view>
					<view class="hero-stat-divider"></view>
					<view class="hero-stat">
						<text class="hero-stat-val">{{ status_text }}</text>
						<text class="hero-stat-lbl">状态</text>
					</view>
				</view>
			</view>

			<!-- 基础信息 -->
			<view class="detail-section">
				<view class="section-title">基础信息</view>
				<view class="info-row">
					<text class="info-label">核验时间</text>
					<text class="info-value">{{ format_time(detail.add_time) }}</text>
				</view>
				<view class="info-row" v-if="detail.member_address">
					<text class="info-label">核验门店</text>
					<text class="info-value">{{ detail.member_address }}</text>
				</view>
				<view class="info-row" v-if="detail.member_name">
					<text class="info-label">核验人</text>
					<text class="info-value">{{ detail.member_name }}</text>
				</view>
				<view class="info-row" v-if="detail.mobile">
					<text class="info-label">手机号</text>
					<text class="info-value">{{ detail.mobile }}</text>
				</view>
				<view class="info-row" v-if="detail.audit">
					<text class="info-label">审核信息</text>
					<text class="info-value">{{ detail.audit }}</text>
				</view>
				<view class="info-row" v-if="detail.scene_type">
					<text class="info-label">场景类型</text>
					<text class="info-value">{{ detail.scene_type }}</text>
				</view>
				<view class="info-row" v-if="detail.scene_id">
					<text class="info-label">场景ID</text>
					<text class="info-value">{{ detail.scene_id }}</text>
				</view>
			</view>

			<!-- 答题内容 -->
			<view v-if="answer_list.length > 0" class="detail-section">
				<view class="section-title">答题内容（{{ answer_list.length }}）</view>
				<view class="answer-list">
					<view class="answer-item" v-for="(item, idx) in answer_list" :key="idx">
						<view class="answer-idx">{{ idx + 1 }}</view>
						<view class="answer-body">
							<view v-if="item.type === 'str'" class="answer-text">{{ item.text }}</view>
							<template v-else>
								<view v-if="item.goods_name" class="answer-goods">{{ item.goods_name }}</view>
								<view v-if="item.desc" class="answer-desc">{{ item.desc }}</view>
								<view v-if="item.title" class="answer-scene">{{ item.title }}</view>
								<view v-if="item.score > 0" class="answer-result result-correct">✓ 正确 +{{ item.score }}分</view>
								<view v-else class="answer-result result-wrong">✗ 错误 0分</view>
								

							</template>
						</view>
					</view>
				</view>
			</view>

			<!-- content 字段直显 -->
			<view v-if="detail.content && detail.content !== ''" class="detail-section">
				<view class="section-title">核验内容</view>
				<rich-text class="content-text" :nodes="detail.content"></rich-text>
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
			detail: null,
			loading: true
		};
	},
	computed: {
		answer_list() {
			var a = this.detail && this.detail.answer;
			if (!a) return [];
			var raw;
			if (Array.isArray(a)) raw = a;
			else if (typeof a === 'object') {
				raw = [];
				for (var k in a) raw.push(a[k]);
			} else raw = [a];

			var out = [];
			for (var i = 0; i < raw.length; i++) {
				var it = raw[i];
				if (typeof it === 'string') out.push({ type: 'str', text: it });
				else if (it && typeof it === 'object') {
					out.push({
						type: 'obj',
						goods_name: it.name || it.title || it.goods_name || '',
						desc: it.content || it.desc || it.text || '',
						score: it.like_count || it.score || it.point || 0,
						scene_name: it.scene_name || '',
						question: it.question || null,
						group_title: (it.question && it.question.group_title) || it.group_title || '',
						title: it.title || it.question.title || ''
					});
				} else out.push({ type: 'str', text: String(it) });
			}
			return out;
		},
		status_text() {
			if (!this.detail) return '';
			var v = this.detail.status;
			if (v === undefined || v === null || v === '') v = this.detail.is_pass;
			if (v === undefined || v === null || v === '') v = this.detail.passed;
			if (v === undefined || v === null || v === '') v = this.detail.result;
			if (v === 1 || v === '1' || v === true || v === 'pass' || v === '通过') return '已通过';
			if (v === 0 || v === '0' || v === false || v === 'fail' || v === '未通过') return '未通过';
			if (Number(this.detail.score) > 0) return '已通过';
			return '待核验';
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
				url: app.globalData.get_request_url('Detail', 'MemberAnswer'),
				method: 'POST',
				data: { id: this.id },
				dataType: 'json',
				success: (res) => {
					console.log('MemberAnswer/Detail 原始返回:', res.data);
					var d = this.unwrap_data(res.data);
					if (d) {
						console.log('MemberAnswer/Detail 解析:', d);
						this.setData({ detail: d, loading: false });
					} else {
						app.globalData.showToast((res.data && res.data.msg) || '获取失败');
						this.setData({ detail: null, loading: false });
					}
				},
				fail: (err) => {
					console.log('MemberAnswer/Detail 请求失败:', err);
					app.globalData.showToast('网络异常');
					this.setData({ loading: false });
				}
			});
		},

		// 多层兼容解析
		unwrap_data(raw) {
			if (!raw) return null;
			if (Array.isArray(raw)) return raw[0] || null;
			if (raw.data && Array.isArray(raw.data)) return raw.data[0] || null;
			if (raw.data && raw.data.data && Array.isArray(raw.data.data)) return raw.data.data[0] || null;
			if (raw.data && typeof raw.data === 'object' && !Array.isArray(raw.data.data)) return raw.data;
			if (raw.data && raw.data.data && typeof raw.data.data === 'object') return raw.data.data;
			if (typeof raw === 'object' && raw.id !== undefined) return raw;
			return null;
		},

		format_time(ts) {
			if (!ts) return '';
			var n = Number(ts);
			if (!n) return ts;
			var d = new Date(n * 1000);
			var pad = function (v) { return v < 10 ? '0' + v : '' + v; };
			return d.getFullYear() + '-' + pad(d.getMonth() + 1) + '-' + pad(d.getDate()) +
				' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
		}
	}
};
</script>

<style>
.detail-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 60rpx; }

.detail-loading, .detail-empty {
	display: flex; flex-direction: column; align-items: center;
	padding: 200rpx 0;
}
.spinner {
	width: 64rpx; height: 64rpx; border: 5rpx solid #eaeaea;
	border-top-color: #1e8e3e; border-radius: 50%;
	animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text, .empty-text { margin-top: 24rpx; font-size: 28rpx; color: #999; }
.empty-icon { font-size: 88rpx; }

.detail-body { padding: 24rpx; }
.detail-hero {
	background: linear-gradient(135deg, #1e8e3e, #137333);
	border-radius: 20rpx; padding: 36rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(30, 142, 62, 0.25);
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

.detail-section {
	background: #fff; border-radius: 16rpx; padding: 28rpx;
	margin-top: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.section-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	margin-bottom: 20rpx; padding-left: 16rpx;
	border-left: 6rpx solid #1e8e3e;
}
.info-row {
	display: flex; justify-content: space-between; align-items: center;
	padding: 16rpx 0; border-bottom: 1rpx solid #f0f0f0;
}
.info-row:last-child { border-bottom: none; }
.info-label { font-size: 26rpx; color: #909399; flex-shrink: 0; }
.info-value { font-size: 26rpx; color: #303133; text-align: right; flex: 1; margin-left: 20rpx; word-break: break-all; }

.answer-list { margin-top: 8rpx; }
.answer-item {
	display: flex; padding: 20rpx 0;
	border-bottom: 1rpx dashed #eee;
}
.answer-item:last-child { border-bottom: none; }
.answer-idx {
	width: 48rpx; height: 48rpx; border-radius: 50%;
	background: #1e8e3e; color: #fff; font-size: 26rpx; font-weight: bold;
	display: flex; align-items: center; justify-content: center;
	flex-shrink: 0; margin-right: 20rpx;
}
.answer-body { flex: 1; }
.answer-text { font-size: 28rpx; color: #303133; line-height: 1.6; }
.answer-goods { font-size: 28rpx; font-weight: bold; color: #303133; }
.answer-desc { font-size: 26rpx; color: #606266; margin-top: 8rpx; line-height: 1.6; }
.answer-score { font-size: 24rpx; color: #1e8e3e; margin-top: 8rpx; }
.answer-result {
	font-size: 26rpx; font-weight: bold; margin-top: 10rpx;
	padding: 8rpx 20rpx; border-radius: 24rpx; display: inline-block;
}
.result-correct { background: #e6f4ea; color: #137333; }
.result-wrong { background: #fce8e6; color: #c5221f; }
.answer-scene {
	font-size: 24rpx; color: #1e8e3e; margin-top: 8rpx;
	background: rgba(30,142,62,0.08); padding: 6rpx 14rpx; border-radius: 8rpx;
	display: inline-block;
}

.content-text { font-size: 28rpx; color: #303133; line-height: 1.7; }
</style>
