<template>
	<view class="ht-page">
		<!-- 顶部头图 -->
		<view class="ht-header">
			<view class="ht-header-bg"></view>
			<view class="ht-header-main">
				<text class="ht-trophy">🏆</text>
				<view class="ht-header-title">表扬排行榜</view>
				<view class="ht-header-sub">{{ current_month_label }} 榜单</view>
				<view class="ht-header-stats">
					<view class="ht-stat">
						<view class="ht-stat-num">{{ view_list.length }}</view>
						<view class="ht-stat-label">表扬人次</view>
					</view>
					<view class="ht-stat-line"></view>
					<view class="ht-stat">
						<view class="ht-stat-num">{{ total_score }}</view>
						<view class="ht-stat-label">累计星值</view>
					</view>
					<view class="ht-stat-line"></view>
					<view class="ht-stat">
						<view class="ht-stat-num">{{ avg_score }}</view>
						<view class="ht-stat-label">平均星值</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 月份切换条 -->
		<view class="ht-month-bar">
			<view class="ht-month-arrow" :class="{ 'ht-month-arrow-disabled': can_prev === false }" @tap="change_month(-1)">‹</view>
			<picker mode="date" fields="month" :value="selected_month" :start="'2020-01'" :end="max_month" @change="pick_month">
				<view class="ht-month-picker">
					<text>{{ current_month_label }}</text>
					<text class="ht-month-arrow-down">▾</text>
				</view>
			</picker>
			<view class="ht-month-arrow" :class="{ 'ht-month-arrow-disabled': can_next === false }" @tap="change_month(1)">›</view>
			<view class="ht-month-now" :class="{ 'ht-month-now-active': is_current_month }" @tap="goto_current">本月</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="ht-loading">
			<view class="ht-spinner"></view>
			<text class="ht-loading-text">加载中...</text>
		</view>

		<template v-else>
			<!-- 前三名领奖台 -->
			<view v-if="top3.length > 0" class="ht-podium">
				<!-- 亚军 -->
				<view class="ht-podium-col" v-if="top3[1]" @tap="show_detail(top3[1])">
					<view class="ht-podium-avatar ht-avatar-silver">
						<image v-if="top3[1].avatar" class="ht-podium-img" :src="top3[1].avatar" mode="aspectFill" @error="img_err(top3[1])"></image>
						<text v-else class="ht-podium-initial">{{ top3[1].initial }}</text>
					</view>
					<view class="ht-podium-name">{{ top3[1].name }}</view>
					<view class="ht-podium-score">
						<uni-icons type="star-filled" size="13" color="#9aa5b1"></uni-icons>
						<text>{{ top3[1].score }}分</text>
					</view>
					<text v-if="top3[1].time_text" class="ht-podium-time">📅 {{ top3[1].time_text }}</text>
					<view class="ht-podium-base ht-base-silver">
						<text class="ht-podium-rank">2</text>
					</view>
				</view>
				<!-- 冠军 -->
				<view class="ht-podium-col ht-podium-first" @tap="show_detail(top3[0])">
					<text class="ht-crown">👑</text>
					<view class="ht-podium-avatar ht-avatar-gold">
						<image v-if="top3[0].avatar" class="ht-podium-img" :src="top3[0].avatar" mode="aspectFill" @error="img_err(top3[0])"></image>
						<text v-else class="ht-podium-initial">{{ top3[0].initial }}</text>
					</view>
					<view class="ht-podium-name">{{ top3[0].name }}</view>
					<view class="ht-podium-score">
						<uni-icons type="star-filled" size="13" color="#ff9a3c"></uni-icons>
						<text>{{ top3[0].score }}分</text>
					</view>
					<text v-if="top3[0].time_text" class="ht-podium-time">📅 {{ top3[0].time_text }}</text>
					<view class="ht-podium-base ht-base-gold">
						<text class="ht-podium-rank">1</text>
					</view>
				</view>
				<!-- 季军 -->
				<view class="ht-podium-col" v-if="top3[2]" @tap="show_detail(top3[2])">
					<view class="ht-podium-avatar ht-avatar-bronze">
						<image v-if="top3[2].avatar" class="ht-podium-img" :src="top3[2].avatar" mode="aspectFill" @error="img_err(top3[2])"></image>
						<text v-else class="ht-podium-initial">{{ top3[2].initial }}</text>
					</view>
					<view class="ht-podium-name">{{ top3[2].name }}</view>
					<view class="ht-podium-score">
						<uni-icons type="star-filled" size="13" color="#c58a5a"></uni-icons>
						<text>{{ top3[2].score }}分</text>
					</view>
					<text v-if="top3[2].time_text" class="ht-podium-time">📅 {{ top3[2].time_text }}</text>
					<view class="ht-podium-base ht-base-bronze">
						<text class="ht-podium-rank">3</text>
					</view>
				</view>
			</view>

			<!-- 第4名及以后列表 -->
			<view v-if="rest_list.length > 0" class="ht-list-card">
				<view class="ht-list-title">
					<view class="ht-title-bar"></view>
					<text>完整榜单</text>
				</view>
				<view class="ht-list">
					<view class="ht-item" v-for="it in rest_list" :key="it.key" @tap="show_detail(it)">
						<view class="ht-item-rank">{{ it.rank }}</view>
						<view class="ht-item-avatar">
							<image v-if="it.avatar" class="ht-item-img" :src="it.avatar" mode="aspectFill" @error="img_err(it)"></image>
							<text v-else class="ht-item-initial">{{ it.initial }}</text>
						</view>
						<view class="ht-item-info">
							<view class="ht-item-name">{{ it.name }}</view>
							<view class="ht-item-meta">
								<text v-if="it.meta">{{ it.meta }}</text>
								<text v-if="it.meta && it.time_text"> · </text>
								<text v-if="it.time_text">{{ it.time_text }}</text>
							</view>
						</view>
						<view class="ht-item-score">
							<uni-icons type="star-filled" size="15" color="#ff9a3c"></uni-icons>
							<text class="ht-item-score-num">{{ it.score }}</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 不足4人时提示 -->
			<view v-if="view_list.length > 0 && view_list.length < 4" class="ht-tip">
				上榜名额有限，期待更多表扬 ~
			</view>

			<!-- 空状态 -->
			<view v-if="view_list.length === 0" class="ht-empty">
				<text class="ht-empty-icon">🏆</text>
				<text class="ht-empty-text">{{ current_month_label }} 暂无排行数据</text>
			</view>
		</template>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		var now = new Date();
		var y = now.getFullYear();
		var m = now.getMonth() + 1;
		return {
			loading: true,
			view_list: [],
			default_avatar: (app.globalData.data && app.globalData.data.default_user_head_src) || '',
			selected_year: y,
			selected_month_num: m,
			max_year: y,
			max_month_num: m
		};
	},
	computed: {
		selected_month() {
			var m = this.selected_month_num;
			return this.selected_year + '-' + (m < 10 ? '0' + m : m);
		},
		current_month_label() {
			return this.selected_year + '年' + this.selected_month_num + '月';
		},
		max_month() {
			return this.max_year + '-' + (this.max_month_num < 10 ? '0' + this.max_month_num : this.max_month_num);
		},
		is_current_month() {
			var now = new Date();
			return this.selected_year === now.getFullYear() && this.selected_month_num === now.getMonth() + 1;
		},
		can_prev() {
			// 不限最早月份，只允许往前翻
			return true;
		},
		can_next() {
			return !this.is_current_month;
		},
		top3() { return this.view_list.slice(0, 3); },
		rest_list() { return this.view_list.slice(3); },
		total_score() {
			var t = 0;
			for (var i = 0; i < this.view_list.length; i++) t += Number(this.view_list[i].score) || 0;
			return t;
		},
		avg_score() {
			if (this.view_list.length === 0) return '0.0';
			return (this.total_score / this.view_list.length).toFixed(1);
		}
	},
	onLoad() {
		this.fetch_list();
	},
	methods: {
		change_month(delta) {
			var y = this.selected_year;
			var m = this.selected_month_num + delta;
			if (m < 1) { y--; m = 12; }
			if (m > 12) { y++; m = 1; }
			// 不能晚于当前月
			if (y > this.max_year || (y === this.max_year && m > this.max_month_num)) return;
			this.selected_year = y;
			this.selected_month_num = m;
			this.fetch_list();
		},
		pick_month(e) {
			// value 格式 '2026-09'
			var parts = String(e.detail.value).split('-');
			var y = Number(parts[0]);
			var m = Number(parts[1]);
			if (y > this.max_year || (y === this.max_year && m > this.max_month_num)) return;
			this.selected_year = y;
			this.selected_month_num = m;
			this.fetch_list();
		},
		goto_current() {
			if (this.is_current_month) return;
			var now = new Date();
			this.selected_year = now.getFullYear();
			this.selected_month_num = now.getMonth() + 1;
			this.fetch_list();
		},

		fetch_list() {
			this.setData({ loading: true });
			var self = this;
			uni.request({
				url: app.globalData.get_request_url('HotTop', 'DailyApi'),
				method: 'POST',
				data: {
					month: self.selected_month  // 后端 HotTop 已支持 month 参数
				},
				dataType: 'json',
				success: (res) => {
					console.log('HotTop [' + self.selected_month + '] 原始返回:', res.data);
					if (res.data.code == 0) {
						var raw = res.data.data;
						var list = Array.isArray(raw) ? raw
							: (raw && Array.isArray(raw.list) ? raw.list : []);
						self.build_view(list);
					} else {
						app.globalData.showToast(res.data.msg || '排行榜获取失败');
					}
					self.setData({ loading: false });
				},
				fail: (err) => {
					console.log('HotTop 请求失败:', err);
					app.globalData.showToast('网络异常，请稍后重试');
					self.setData({ loading: false });
				}
			});
		},

		build_view(list) {
			var out = [];
			for (var i = 0; i < list.length; i++) {
				var it = list[i] || {};
				var u = it.user || {};

				var person = u.username || u.nickname || u.user_name || u.user_name_view
					|| u.real_name || u.name || '';
				if (!person) person = this.parse_name_from_title(it.title);

				var store = u.store || u.store_name || it.store_name || '';
				var area = u.area || u.area_name || it.area_name || '';
				var name = store || person || ('用户' + (i + 1));

				var meta_parts = [];
				if (person && person !== name) meta_parts.push(person);
				if (area) meta_parts.push(area);

				out.push({
					key: it.id != null ? it.id : ('idx_' + i),
					id: it.id || '',
					uid: u.user_id || it.user_id || it.uid || '',
					name: name,
					person: person,
					initial: (name || '?').toString().charAt(0),
					avatar: this.fix_img(u.avatar || ''),
					score: Number(it.score) || 0,
					content: it.detail || it.content || '',
					meta: meta_parts.join(' / '),
					time_text: this.fmt_time(it.add_time),
					raw: it
				});
			}

			out.sort(function (a, b) { return b.score - a.score; });
			for (var j = 0; j < out.length; j++) {
				if (j === 0) out[j].rank = 1;
				else if (out[j].score === out[j - 1].score) out[j].rank = out[j - 1].rank;
				else out[j].rank = j + 1;
			}

			console.log('HotTop[' + this.selected_month + '] out:', out.length, '条');
			this.setData({ view_list: out });
		},

		// 后端 add_time 为秒级 int 时间戳（10位），兼容 13 位毫秒
		fmt_time(t) {
			if (t === '' || t === null || t === undefined) return '';
			var num = Number(t);
			if (isNaN(num) || !num) return '';
			// 10 位秒 (< 100亿) → ×1000 转毫秒；13 位毫秒 → 直接用
			if (num < 10000000000) num = num * 1000;
			var d = new Date(num);
			if (isNaN(d.getTime())) return '';
			var m = d.getMonth() + 1;
			var day = d.getDate();
			return (m < 10 ? '0' : '') + m + '-' + (day < 10 ? '0' : '') + day;
		},

		parse_name_from_title(title) {
			if (!title) return '';
			var m = String(title).match(/来自(.+?)的/);
			if (m && m[1]) return m[1].replace(/\*/g, '').trim();
			return '';
		},

		fix_img(src) {
			if (!src) return this.default_avatar || '';
			src = String(src);
			if (src.indexOf('http') === 0 || src.indexOf('wxfile://') === 0) return src;
			if (src.indexOf('/static/upload/') !== 0) return src;
			var base = ((app.globalData.data && app.globalData.data.request_url) || '').replace(/\/$/, '');
			return base + src;
		},
		
		img_err(it) {
			if (!it) return;
			var local = this.default_avatar || '/static/images/common/user.png';
			var next = this.view_list.map(function (v) {
				return v.key === it.key ? Object.assign({}, v, { avatar: local }) : v;
			});
			this.setData({ view_list: next });
		},

		show_detail(it) {
			if (!it) return;
			var txt = it.content ? it.content : '该用户未填写表扬内容';
			var title = it.name + '（' + it.score + '分）';
			if (it.person && it.person !== it.name) title = it.name + ' · ' + it.person + '（' + it.score + '分）';
			uni.showModal({
				title: title,
				content: txt,
				showCancel: false,
				confirmText: '知道了',
				confirmColor: '#ff6a00'
			});
		}
	}
};
</script>

<style>
.ht-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 60rpx; }

/* 顶部 */
.ht-header { position: relative; padding-bottom: 30rpx; }
.ht-header-bg {
	position: absolute; top: 0; left: 0; right: 0; height: 420rpx;
	background: linear-gradient(160deg, #ffb04c 0%, #ff8a1f 55%, #ff6a00 100%);
	border-radius: 0 0 44rpx 44rpx;
}
.ht-header-main { position: relative; padding: 40rpx 40rpx 0; display: flex; flex-direction: column; align-items: center; }
.ht-trophy { font-size: 80rpx; }
.ht-header-title { color: #fff; font-size: 40rpx; font-weight: bold; margin-top: 8rpx; letter-spacing: 4rpx; }
.ht-header-sub { color: rgba(255,255,255,0.85); font-size: 24rpx; margin-top: 10rpx; }
.ht-header-stats {
	display: flex; align-items: center; margin-top: 28rpx;
	background: rgba(255,255,255,0.18); border: 1rpx solid rgba(255,255,255,0.35);
	border-radius: 20rpx; padding: 20rpx 0; width: 100%;
}
.ht-stat { flex: 1; display: flex; flex-direction: column; align-items: center; }
.ht-stat-num { color: #fff; font-size: 38rpx; font-weight: bold; }
.ht-stat-label { color: rgba(255,255,255,0.85); font-size: 22rpx; margin-top: 6rpx; }
.ht-stat-line { width: 1rpx; height: 48rpx; background: rgba(255,255,255,0.35); }

/* 月份切换条 */
.ht-month-bar {
	display: flex; align-items: center; justify-content: center;
	background: #fff; margin: 20rpx 24rpx; padding: 18rpx 24rpx;
	border-radius: 44rpx; box-shadow: 0 4rpx 12rpx rgba(0,0,0,0.05);
}
.ht-month-arrow {
	font-size: 48rpx; color: #ff6a00; padding: 0 12rpx; line-height: 1;
}
.ht-month-arrow-disabled { color: #ddd; }
.ht-month-picker {
	flex: 1; text-align: center; font-size: 30rpx; font-weight: bold; color: #303133;
	display: flex; align-items: center; justify-content: center; gap: 6rpx;
}
.ht-month-arrow-down { font-size: 20rpx; color: #909399; }
.ht-month-now {
	font-size: 24rpx; color: #909399; padding: 6rpx 18rpx; border-radius: 24rpx;
	border: 1rpx solid #e4e4e8; margin-left: 8rpx;
}
.ht-month-now-active { color: #ff6a00; border-color: #ff9a3c; background: rgba(255,106,0,0.06); }

/* 加载/空 */
.ht-loading { display: flex; flex-direction: column; align-items: center; padding-top: 200rpx; }
.ht-spinner {
	width: 56rpx; height: 56rpx; border-radius: 50%;
	border: 4rpx solid rgba(255,106,0,0.2); border-top-color: #ff6a00;
	animation: ht-spin 0.8s linear infinite;
}
@keyframes ht-spin { to { transform: rotate(360deg); } }
.ht-loading-text { font-size: 26rpx; color: #909399; margin-top: 20rpx; }
.ht-empty { display: flex; flex-direction: column; align-items: center; padding-top: 180rpx; }
.ht-empty-icon { font-size: 100rpx; }
.ht-empty-text { font-size: 28rpx; color: #909399; margin-top: 24rpx; }

/* 领奖台 */
.ht-podium {
	display: flex; align-items: flex-end; justify-content: center;
	padding: 36rpx 24rpx 10rpx; margin-top: 10rpx;
}
.ht-podium-col {
	flex: 1; max-width: 230rpx;
	display: flex; flex-direction: column; align-items: center;
}
.ht-podium-first { margin: 0 14rpx; }
.ht-crown { font-size: 48rpx; margin-bottom: 6rpx; }
.ht-podium-avatar {
	width: 110rpx; height: 110rpx; border-radius: 50%;
	display: flex; align-items: center; justify-content: center;
	border: 5rpx solid #fff; box-shadow: 0 6rpx 18rpx rgba(0,0,0,0.12);
	overflow: hidden; background: #f0f2f5;
}
.ht-podium-first .ht-podium-avatar { width: 136rpx; height: 136rpx; }
.ht-avatar-gold { box-shadow: 0 0 0 5rpx #ffd34d, 0 8rpx 22rpx rgba(255,154,60,0.45); }
.ht-avatar-silver { box-shadow: 0 0 0 5rpx #cfd6de, 0 8rpx 22rpx rgba(150,160,175,0.35); }
.ht-avatar-bronze { box-shadow: 0 0 0 5rpx #e2a97f, 0 8rpx 22rpx rgba(197,138,90,0.35); }
.ht-podium-img { width: 100%; height: 100%; }
.ht-podium-initial { font-size: 44rpx; color: #909399; font-weight: bold; }
.ht-podium-first .ht-podium-initial { font-size: 52rpx; }
.ht-podium-name {
	font-size: 26rpx; color: #303133; font-weight: bold;
	margin-top: 14rpx; max-width: 200rpx;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.ht-podium-score {
	display: flex; align-items: center; font-size: 22rpx; color: #909399;
	margin-top: 6rpx; gap: 4rpx;
}
.ht-podium-time {
	display: block;
	font-size: 20rpx; color: #b8bcc4; margin-top: 4rpx;
}
.ht-podium-base {
	width: 100%; margin-top: 14rpx;
	border-radius: 18rpx 18rpx 0 0;
	display: flex; align-items: center; justify-content: center;
}
.ht-base-gold { height: 110rpx; background: linear-gradient(180deg, #ffd970, #f5b53c); }
.ht-base-silver { height: 80rpx; background: linear-gradient(180deg, #dde3ea, #bfc8d2); }
.ht-base-bronze { height: 64rpx; background: linear-gradient(180deg, #ecc09c, #d59a68); }
.ht-podium-rank { color: #fff; font-size: 36rpx; font-weight: bold; }
.ht-base-silver .ht-podium-rank, .ht-base-bronze .ht-podium-rank { font-size: 30rpx; }

/* 榜单列表 */
.ht-list-card {
	margin: 24rpx; background: #fff; border-radius: 20rpx;
	padding: 24rpx 24rpx 8rpx; box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.ht-list-title {
	display: flex; align-items: center; font-size: 30rpx;
	font-weight: bold; color: #303133; margin-bottom: 12rpx;
}
.ht-title-bar { width: 8rpx; height: 30rpx; background: linear-gradient(180deg, #ff9a3c, #ff6a00); border-radius: 4rpx; margin-right: 14rpx; }
.ht-list { padding-bottom: 8rpx; }
.ht-item {
	display: flex; align-items: center;
	padding: 22rpx 4rpx; border-bottom: 1rpx solid #f5f5f7;
}
.ht-item:last-child { border-bottom: none; }
.ht-item-rank {
	width: 56rpx; text-align: center;
	font-size: 28rpx; font-weight: bold; color: #b0b3bb; font-style: italic;
}
.ht-item-avatar {
	width: 76rpx; height: 76rpx; border-radius: 50%; margin: 0 18rpx;
	background: linear-gradient(135deg, #fff1e3, #ffe0c2);
	display: flex; align-items: center; justify-content: center; overflow: hidden;
}
.ht-item-img { width: 100%; height: 100%; }
.ht-item-initial { font-size: 32rpx; color: #ff8a1f; font-weight: bold; }
.ht-item-info { flex: 1; min-width: 0; }
.ht-item-name {
	font-size: 28rpx; color: #303133; font-weight: bold;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.ht-item-meta {
	font-size: 22rpx; color: #a0a3ab; margin-top: 8rpx;
	overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.ht-item-score { display: flex; align-items: center; gap: 4rpx; padding-left: 12rpx; }
.ht-item-score-num { font-size: 32rpx; color: #ff6a00; font-weight: bold; }

.ht-tip { text-align: center; font-size: 24rpx; color: #b0b3bb; padding: 30rpx 0; }
</style>
