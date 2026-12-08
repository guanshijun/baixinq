<template>
	<view class="ll-page">
		<!-- 顶部头图 -->
		<view class="ll-header">
			<text class="ll-header-icon">🔑</text>
			<view class="ll-header-title">登录记录</view>
			<view class="ll-header-sub">共 {{ list.length }} 条</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="ll-loading">
			<view class="ll-spinner"></view>
			<text class="ll-loading-text">加载中...</text>
		</view>

		<!-- 空状态 -->
		<view v-else-if="list.length === 0" class="ll-empty">
			<text class="ll-empty-icon">📭</text>
			<text class="ll-empty-text">暂无登录记录</text>
		</view>

		<!-- 列表 -->
		<view v-else class="ll-list">
			<view class="ll-item" v-for="(it, i) in list" :key="it.id || i" @tap="open_detail(i)">
				<view class="ll-item-left"></view>
				<view class="ll-item-body">
					<view class="ll-item-title">{{ it.sign_name || it.template_value || ('登录记录') }}</view>
					<view class="ll-item-sub">{{ it.template_value || '' }}</view>

					<view class="ll-item-foot">
						<text class="ll-item-time">{{ fmt_time(it.add_time) }}</text>
						<text class="ll-item-arrow">›</text>
					</view>
				</view>
				<!-- 登录次数：最右侧 -->
				<view class="ll-item-badge">{{ it.login.length }}次</view>
			</view>
		</view>

		<!-- 纯 CSS 右侧弹层 -->
		<view class="rp-mask" :class="{ show: show_popup }" @tap="close_detail"></view>
		<view class="rp-panel" :class="{ show: show_popup }">
			<view class="rp-header">
				<text class="rp-title">登录详情</text>
				<text class="rp-close" @tap="close_detail">✕</text>
			</view>
			<scroll-view scroll-y class="rp-body">
				<view class="rp-section">
					
					<block v-if="login_keys.length">
						<view class="rp-row" v-for="val in login" :key="val">
							<text class="rp-label">{{ fmt_time(val)   }}</text>
						</view>
					</block>
					<view v-else class="rp-empty">暂无详情数据</view>
				</view>
			</scroll-view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			loading: true,
			list: [],
			show_popup: false,
			popup_index: -1,
			login: null,       // login 原始值（对象/数组）
			login_keys: []     // Object.keys(login) 或展开后的 keys
		};
	},
	computed: {
		popup_item() {
			return this.popup_index >= 0 ? (this.list[this.popup_index] || null) : null;
		}
	},
	onLoad() {
		this.fetch_list();
	},
	methods: {
		fetch_list() {
			this.setData({ loading: true });
			var self = this;
			uni.request({
				url: app.globalData.get_request_url('Index', 'Smslog'),
				method: 'POST',
				data: {},
				dataType: 'json',
				success: (res) => {
					console.log('Smslog/Index:', res.data);
					if (res.data.code == 0) {
						var raw = res.data.data;
						var arr = Array.isArray(raw) ? raw
							: (raw && Array.isArray(raw.list) ? raw.list : []);
						self.setData({ list: arr });
					} else {
						app.globalData.showToast(res.data.msg || '获取失败');
					}
					self.setData({ loading: false });
				},
				fail: () => {
					app.globalData.showToast('网络异常');
					self.setData({ loading: false });
				}
			});
		},
		open_detail(i) {
			var it = this.list[i];
			if (!it) return;
			// login_keys = 顶层3个字段的 key + login 里所有 key（数组/对象都展开）
			var keys = ['add_time', 'sign_name', 'template_value'];
			var lg = it.login;
			if (Array.isArray(lg)) {
				for (var a = 0; a < lg.length; a++) {
					if (lg[a] && typeof lg[a] === 'object') {
						for (var k in lg[a]) keys.push(k);
					}
				}
			} else if (lg && typeof lg === 'object') {
				for (var k2 in lg) keys.push(k2);
			}
			this.setData({
				popup_index: i,
				show_popup: true,
				login: lg,
				login_keys: keys
			});
		},
		close_detail() {
			this.setData({ show_popup: false });
			setTimeout(() => this.setData({ popup_index: -1, login: null, login_keys: [] }), 300);
		},
		login_label(k) {
			var map = {
				id: 'ID', user_id: '用户ID', uid: 'UID',
				mobile: '手机号', username: '用户名', nickname: '昵称',
				type: '类型', title: '标题', sign_name: '签名', template_value: '模板值',
				ip: 'IP地址', ip_location: 'IP归属',
				client: '客户端', device: '设备', platform: '平台',
				browser: '浏览器', os: '系统', time: '时间', add_time: '时间'
			};
			return map[k] || k;
		},
		// 从 popup_item（顶层）或 login 里按 key 取值
		login_val(key) {
			var it = this.popup_item;
			if (!it) return '-';
			// 顶层字段
			if (key === 'add_time') return this.fmt_time(it.add_time) || '-';
			if (key === 'sign_name') return it.sign_name || '-';
			if (key === 'template_value') return it.template_value || '-';
			// login 里取
			var lg = this.login;
			if (Array.isArray(lg)) {
				for (var i = 0; i < lg.length; i++) {
					if (lg[i] && typeof lg[i] === 'object' && key in lg[i]) {
						var v = lg[i][key];
						if ((key === 'add_time' || key === 'time') && typeof v === 'number') return this.fmt_time(v) || v;
						return v == null ? '-' : v;
					}
				}
				return '-';
			}
			if (lg && typeof lg === 'object' && key in lg) {
				var v2 = lg[key];
				if ((key === 'add_time' || key === 'time') && typeof v2 === 'number') return this.fmt_time(v2) || v2;
				return v2 == null ? '-' : v2;
			}
			return '-';
		},
		fmt_time(t) {
			if (!t) return '';
			var num = Number(t);
			if (!num) return '';
			if (num < 10000000000) num *= 1000;
			var d = new Date(num);
			if (isNaN(d.getTime())) return '';
			var m = d.getMonth() + 1, day = d.getDate();
			var hh = d.getHours(), mi = d.getMinutes();
			var p = function (n) { return n < 10 ? '0' + n : '' + n; };
			return  d.getFullYear() + '-' + p(m) + '-' + p(day) + ' ' + p(hh) + ':' + p(mi);
		}
	}
};
</script>

<style>
.ll-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 40rpx; }

/* 顶部 */
.ll-header {
	display: flex; flex-direction: column; align-items: center;
	background: linear-gradient(135deg, #ff9a3c, #ff6a00);
	padding: 60rpx 32rpx 44rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(255,106,0,0.25);
}
.ll-header-icon { font-size: 60rpx; }
.ll-header-title { color: #fff; font-size: 36rpx; font-weight: bold; margin-top: 8rpx; }
.ll-header-sub { color: rgba(255,255,255,0.85); font-size: 24rpx; margin-top: 6rpx; }

/* 加载/空 */
.ll-loading { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.ll-spinner {
	width: 56rpx; height: 56rpx; border-radius: 50%;
	border: 4rpx solid rgba(255,106,0,0.2); border-top-color: #ff6a00;
	animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
.ll-loading-text { font-size: 26rpx; color: #909399; margin-top: 20rpx; }
.ll-empty { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.ll-empty-icon { font-size: 100rpx; }
.ll-empty-text { font-size: 28rpx; color: #909399; margin-top: 24rpx; }

/* 列表 */
.ll-list { margin: 24rpx; }
.ll-item {
	display: flex; background: #fff; border-radius: 20rpx;
	padding: 28rpx; margin-bottom: 20rpx;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.ll-item-left {
	width: 6rpx; background: linear-gradient(180deg, #ff9a3c, #ff6a00);
	border-radius: 6rpx; margin-right: 20rpx; flex-shrink: 0;
}
.ll-item-body { flex: 1; min-width: 0; }
.ll-item-title {
	font-size: 30rpx; font-weight: bold; color: #303133;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.ll-item-sub {
	font-size: 26rpx; color: #606266; margin-top: 10rpx;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.ll-item-foot {
	display: flex; align-items: center; justify-content: space-between;
	margin-top: 14rpx; padding-top: 14rpx; border-top: 1rpx dashed #eee;
}
.ll-item-time { font-size: 22rpx; color: #b0b3bb; }
.ll-item-arrow { font-size: 36rpx; color: #ccc; }

/* 登录次数徽章：卡片最右侧，垂直居中 */
.ll-item-badge {
	align-self: center; flex-shrink: 0;
	margin-left: 16rpx;
	min-width: 56rpx; text-align: center;
	padding: 10rpx 16rpx; border-radius: 12rpx;
	font-size: 24rpx; font-weight: bold; color: #ff6a00;
	background: linear-gradient(135deg, rgba(255,154,60,0.14), rgba(255,106,0,0.07));
	border: 1rpx solid rgba(255,138,31,0.25);
}

/* ===== 右侧弹层 ===== */
.rp-mask {
	position: fixed; top: 0; left: 0; right: 0; bottom: 0;
	background: rgba(0,0,0,0); z-index: 99; pointer-events: none;
	transition: background 0.3s;
}
.rp-mask.show { background: rgba(0,0,0,0.4); pointer-events: auto; }
.rp-panel {
	position: fixed; top: 0; right: 0; bottom: 0;
	width: 80%; background: #fff;
	z-index: 100; transform: translateX(100%);
	transition: transform 0.3s ease-out;
	display: flex; flex-direction: column;
}
.rp-panel.show { transform: translateX(0); }

.rp-header {
	display: flex; align-items: center; justify-content: space-between;
	padding: 40rpx 32rpx 24rpx; border-bottom: 1rpx solid #f0f0f0; flex-shrink: 0;
}
.rp-title { font-size: 34rpx; font-weight: bold; color: #303133; }
.rp-close { font-size: 40rpx; color: #909399; padding: 10rpx 20rpx; }
.rp-body { flex: 1; padding: 24rpx 28rpx; }

.rp-section { margin-bottom: 32rpx; }
.rp-sec-title {
	font-size: 26rpx; font-weight: bold; color: #ff6a00; padding-bottom: 16rpx;
	display: flex; align-items: center;
}
.rp-sec-title::before {
	content: ''; display: inline-block; width: 6rpx; height: 26rpx;
	background: linear-gradient(180deg, #ff9a3c, #ff6a00);
	border-radius: 4rpx; margin-right: 12rpx;
}

.rp-row {
	display: flex; justify-content: space-between; align-items: flex-start;
	padding: 14rpx 0; border-bottom: 1rpx solid #f7f7f8;
}
.rp-label { font-size: 26rpx; color: #909399; flex-shrink: 0; margin-right: 16rpx; }
.rp-val { font-size: 26rpx; color: #303133; text-align: right; flex: 1; word-break: break-all; }

.rp-card {
	background: #fafbfc; border-radius: 16rpx; padding: 20rpx 24rpx;
	margin-bottom: 16rpx; border: 1rpx solid #f0f0f2;
}
.rp-card-head {
	display: flex; align-items: center; justify-content: space-between;
	padding-bottom: 12rpx; margin-bottom: 8rpx; border-bottom: 1rpx dashed #e8e8ea;
}
.rp-card-title { font-size: 26rpx; font-weight: bold; color: #303133; }
.rp-card-time { font-size: 22rpx; color: #b0b3bb; }

.rp-empty { text-align: center; padding: 40rpx 0; font-size: 26rpx; color: #c0c4cc; }
</style>
