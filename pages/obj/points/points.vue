<template>
	<view class="page">
		<!-- 顶部信息栏 -->
		<view class="header">
			<view class="header-slot header-left">
				<text class="header-name">{{ my_info.name || '未登录' }}</text>
			</view>
			<view class="header-center">
				<text class="header-title">成长总积分</text>
				<text v-if="total_points !== '' && total_points !== null" class="header-total">{{ total_points }}分</text>
			</view>
			<view class="header-slot header-right" @tap="show_rule">
				<text class="header-rule">积分规则</text>
				<text class="header-arrow">〉</text>
			</view>
		</view>
		
		

		<!-- 月度 / 年度 切换 -->
		<view class="period-tabs">
			<view class="period-tab" :class="{ 'period-tab-active': active_type == 'month' }" @tap="switch_tab('month')">当月积分</view>
			<view class="period-tab" :class="{ 'period-tab-active': active_type == 'year', 'period-tab-disabled': true }" @tap="switch_tab('year')">年度积分</view>
		</view>

		<!-- 排名分类：商品积分 / 拿药积分 / 核验积分 -->
		<view class="category-tabs">
			<view
				v-for="cat in category_list"
				:key="cat.field"
				class="category-tab"
				:class="{ 'category-tab-active': active_field == cat.field }"
				@tap="switch_category(cat.field)"
			>{{ cat.name }}</view>
		</view>

		<!-- 加载中 -->
		<view v-if="loading" class="loading">
			<view class="spinner"></view>
			<text class="loading-text">加载中...</text>
		</view>

		<!-- 内容 -->
		<view v-else class="content">
			<!-- 我的排名卡片 -->
			

			<!-- 排行榜 -->
			<view v-if="rank_list.length > 0" class="rank-list">
				<view v-for="(item, index) in rank_list" :key="item.record_id || ('u_' + item.uid) || ('i_' + index)" class="rank-item" :class="card_class(item.rank)">
					<view class="rank-num" :class="num_class(item.rank)">{{ item.rank }}</view>
					<image class="avatar" :class="ring_class(item.rank)" :src="item.avatar || default_avatar" mode="aspectFill" @error="function(){ avatar_error(index) }"></image>
					<view class="user-info">
						<view class="user-name">{{ item.name || '' }}</view>
						<view v-if="item.company" class="user-dept">{{ item.company }}</view>
					</view>
					<view class="points-wrap">
						<text class="points-num">{{ item.points }}</text>
						<text class="points-unit">分</text>
					</view>
				</view>
			</view>

			<!-- 空状态 -->
			<view v-else class="empty">
				<text class="empty-icon">🏆</text>
				<text class="empty-text">暂无排行数据</text>
			</view>

			<view class="footer-space"></view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			// 排名分类：后端白名单 field 值
			category_list: [
				{ name: '商品积分', field: 'gtop' },
				{ name: '拿药积分', field: 'medicine_points' },
				{ name: '核验积分', field: 'check_points' }
			],
			active_field: 'points',
			active_type: 'month',
			loading: true,
			total_points: '',
			rule_content: '',
			my_info: {
				uid: '',
				mobile: '',
				rank: '',
				name: '',
				avatar: '',
				dept: '',
				points: ''
			},
			rank_list: [],
			default_avatar: (app.globalData.data && app.globalData.data.default_user_head_src) || ''
		};
	},
	onShow() {
		app.globalData.page_event_onshow_handle();
	},
	onLoad() {
		// 非响应式缓存：避免同一对象引用再次 setData 被 Vue2 判定无变化而跳过重渲染
		this._cache = {};
		this.init_user();
		this.switch_data(this.active_field, this.active_type);
	},
	methods: {
		cache_key(field, type) { return field + '|' + type; },

		init_user() {
			var u = app.globalData.get_user_cache_info() || {};
			this.setData({
				'my_info.uid': u.id || u.uid || '',
				'my_info.mobile': u.mobile || u.telephone || u.phone || '',
				'my_info.name': u.nickname || u.user_name_view || u.username || u.user_name || u.real_name || u.name || '',
				'my_info.avatar': u.avatar || this.default_avatar
			});
		},

		switch_category(field) {
			console.log('switch_category:', field);
			if (field == this.active_field) return;
			this.active_field = field;
			this.setData({ active_field: field });
			this.switch_data(field, this.active_type);
		},

		// 切换时间周期：月度 / 年度
		switch_tab(type) {
			//console.log('switch_tab:', type);

			//if (type == this.active_type) return;
			
			this.active_type = type;
			this.setData({ active_type: type });
			

			this.switch_data(this.active_field, type);
		},

		switch_data(field, type) {

			var key = this.cache_key(field, type);

			this.load_points(field, type);

			// if (this._cache[key]) {
			// 	console.log('switch_data 缓存命中:', key);
			// 	this.apply_data(this._cache[key]);
			// } else {
			// 	console.log('switch_data 缓存未命中:', key);
			// 	this.load_points(field, type);
			// }
		},

		// 请求接口：GoodsPoints/GetPoints，后端接收 field 参数，白名单 points/medicine_points/check_points
		load_points(field, type) {
			this.setData({ loading: true });
			uni.request({
				url: app.globalData.get_request_url('GetPoints', 'GoodsPoints'),
				method: 'POST',
				data: { field: field, type: type },
				dataType: 'json',
				success: (res) => {
					if (res.data.code == 0) {
						var payload = res.data.data;
						
						var mapped = this.map_payload(payload, field);
						this._cache[this.cache_key(field, type)] = mapped;
						this.apply_data(mapped);
					} else {
						app.globalData.showToast(res.data.msg || '积分数据获取失败');
					}
				},
				fail: (err) => {
					console.log('积分请求失败:', err);
					app.globalData.showToast('网络异常，请稍后重试');
				},
				complete: () => {
					this.setData({ loading: false });
				}
			});
		},

		// 后端已按 field desc, id desc 排序返回，前端不再重排
		map_payload(payload, field) {
			var raw = Array.isArray(payload) ? payload : [];
			if (raw.length > 0) console.log('GetPoints 首条记录:', JSON.stringify(raw[0]));
			var self = this;
			var list = raw.map(function(it) {
				var pts = Number(it[field] == null || it[field] === '' ? 0 : it[field]);
				return {
					record_id: it.id || '',
					uid: it.uid || it.user_id || '',
					mobile: it.mobile || it.telephone || it.phone || '',
					name: it.username || it.name || it.nickname || it.user_name || it.real_name || '',
					avatar: it.avatar || it.head_img || it.head_pic || it.head_image || self.default_avatar,
					company: it.company || it.company_name || it.store_name || it.shop_name || it.department || it.area || '',
					points: pts
				};
			});

			// 并列名次：积分相同同名次，之后跳号 1,1,3,4...
			var prev = null;
			list.forEach(function(item, i) {
				var p = item.points;
				item.rank = (i > 0 && p === prev) ? list[i - 1].rank : (i + 1);
				prev = p;
			});

			// 匹配我的排名
			var my = Object.assign({}, self.my_info, { rank: '', points: '', dept: '' });
			var my_uid = self.my_info.uid;
			var my_mobile = self.my_info.mobile;
			var mine = null;
			if (my_uid !== '' && Number(my_uid) > 0) {
				mine = list.find(function(x) { return Number(x.uid) === Number(my_uid); });
			}
			if (!mine && my_mobile) {
				mine = list.find(function(x) { return x.mobile && String(x.mobile) === String(my_mobile); });
			}
			if (mine) {
				my.rank = mine.rank;
				my.points = mine.points;
				my.uid = mine.uid;
				if (mine.name) my.name = mine.name;
				if (mine.avatar) my.avatar = mine.avatar;
				if (mine.company) my.dept = mine.company;
			}

			return { list: list, my: my };
		},

		apply_data(mapped) {
			// 强制新引用，避免 Vue2 跳过同值 setData
			this.setData({
				rank_list: (mapped.list || []).slice(),
				my_info: Object.assign({}, mapped.my)
			});
		},

		card_class(rank) {
			if (rank == 1) return 'card-gold';
			if (rank == 2) return 'card-silver';
			if (rank == 3) return 'card-bronze';
			return 'card-dark';
		},
		num_class(rank) {
			if (rank == 1) return 'num-gold';
			if (rank == 2) return 'num-silver';
			if (rank == 3) return 'num-bronze';
			return 'num-dark';
		},
		ring_class(rank) {
			if (rank == 1) return 'ring-gold';
			if (rank == 2) return 'ring-silver';
			if (rank == 3) return 'ring-bronze';
			return 'ring-dark';
		},

		my_avatar_error() { this.setData({ 'my_info.avatar': this.default_avatar }); },
		avatar_error(index) {
			var key = 'rank_list[' + index + '].avatar';
			this.setData([{ key: key, value: this.default_avatar }]);
		},

		show_rule() {
			uni.navigateTo({ url: '/pages/obj/points/points_notice' });
		}
	}
};
</script>

<style>
.page { min-height: 100vh; background: linear-gradient(180deg, #1c1c1f 0%, #121214 100%); }

/* 顶部信息栏 */
.header {
	display: flex; align-items: center; justify-content: space-between;
	padding: 36rpx 30rpx;
	background: linear-gradient(150deg, #4a1418 0%, #2a0d10 55%, #17090b 100%);
	border-bottom: 1rpx solid rgba(243, 207, 126, 0.22);
}
.header-slot { flex: 1; display: flex; align-items: center; }
.header-left { justify-content: flex-start; }
.header-right { justify-content: flex-end; }
.header-name { font-size: 32rpx; font-weight: bold; color: #f3e9d2; max-width: 200rpx; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.header-center { display: flex; flex-direction: column; align-items: center; }
.header-title { font-size: 42rpx; font-weight: bold; color: #f5d98e; letter-spacing: 4rpx; text-shadow: 0 2rpx 6rpx rgba(0,0,0,0.5); }
.header-total { margin-top: 8rpx; font-size: 24rpx; color: #d8b36a; }
.header-rule { font-size: 28rpx; color: #e8d9b0; }
.header-arrow { margin-left: 6rpx; font-size: 28rpx; color: #e8d9b0; }

/* 排名分类 tabs */
.category-tabs { display: flex; margin: 26rpx 24rpx 0; }
.category-tab {
	flex: 1; text-align: center; padding: 22rpx 0; margin-right: 18rpx;
	font-size: 28rpx; color: #b9bdc6; border-radius: 32rpx;
	background: rgba(255,255,255,0.06); border: 1rpx solid rgba(255,255,255,0.1);
}
.category-tab:last-child { margin-right: 0; }
.category-tab-active {
	color: #3a2a08; font-weight: bold;
	background: linear-gradient(135deg, #f8e3a4, #e4bd63);
	border-color: rgba(243,207,126,0.8);
	box-shadow: 0 4rpx 14rpx rgba(228,189,99,0.35);
}

/* 月度/年度 tabs */
.period-tabs { display: flex; margin: 22rpx 24rpx 20rpx; }
.period-tab {
	flex: 1; text-align: center; padding: 26rpx 0;
	font-size: 34rpx; font-weight: bold; letter-spacing: 4rpx;
	border-radius: 22rpx; color: #c9ccd2;
	background: linear-gradient(135deg, #45474e, #2f3136);
	border: 1rpx solid rgba(255,255,255,0.08);
	box-shadow: 0 6rpx 16rpx rgba(0,0,0,0.35);
}
.period-tab:first-child { margin-right: 20rpx; }
.period-tab-active {
	color: #fff;
	background: linear-gradient(135deg, #f3d2c0 0%, #dba089 55%, #c98a74 100%);
	border-color: rgba(255,255,255,0.25);
	box-shadow: 0 8rpx 20rpx rgba(201,138,116,0.35);
	text-shadow: 0 2rpx 4rpx rgba(120,50,30,0.45);
}
.period-tab-disabled { opacity: 0.55; }

/* 加载中 */
.loading { display: flex; flex-direction: column; align-items: center; padding: 160rpx 0; }
.spinner { width: 64rpx; height: 64rpx; border: 5rpx solid rgba(255,255,255,0.12); border-top-color: #e8c887; border-radius: 50%; animation: spin 0.8s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
.loading-text { margin-top: 24rpx; font-size: 26rpx; color: #8a8d94; }

/* 内容 */
.content { padding: 0 24rpx; }

/* 我的排名卡片 */
.my-card {
	position: relative; display: flex; align-items: center;
	border-radius: 24rpx; padding: 34rpx 26rpx; margin-bottom: 26rpx;
	border: 2rpx solid rgba(243,207,126,0.55);
	box-shadow: 0 0 24rpx rgba(243,207,126,0.18), 0 10rpx 24rpx rgba(0,0,0,0.45);
	background: linear-gradient(100deg, #54504a 0%, #3e3a34 30%, #2c2a27 65%, #232220 100%);
}
.my-tag {
	position: absolute; top: 0; left: 28rpx; transform: translateY(-50%);
	padding: 4rpx 20rpx; font-size: 20rpx; color: #3a2a08; font-weight: bold;
	background: linear-gradient(135deg, #f8e3a4, #e4bd63); border-radius: 16rpx;
}

/* 排行榜 */
.rank-list { margin-top: 4rpx; }
.rank-item {
	position: relative; display: flex; align-items: center;
	padding: 30rpx 26rpx; margin-bottom: 24rpx; border-radius: 24rpx;
	box-shadow: 0 10rpx 24rpx rgba(0,0,0,0.45);
}
.rank-item:last-child { margin-bottom: 0; }

/* 金属卡片底色 */
.card-gold { background: linear-gradient(100deg, #f7e3a8 0%, #d8bd7e 26%, #8a8370 52%, #3c3b38 78%, #26262a 100%); }
.card-silver { background: linear-gradient(100deg, #eceef1 0%, #c4c8ce 26%, #7c7f86 52%, #3a3b40 78%, #26262a 100%); }
.card-bronze { background: linear-gradient(100deg, #eec19a 0%, #cc9268 26%, #866753 52%, #3d332d 78%, #262322 100%); }
.card-dark  { background: linear-gradient(100deg, #585a61 0%, #44454b 26%, #323338 60%, #26262a 100%); }

/* 名次数字 */
.rank-num {
	width: 68rpx; flex-shrink: 0; text-align: center;
	font-size: 64rpx; font-weight: bold; font-style: italic; line-height: 1;
}
.num-gold   { color: #f8df8f; text-shadow: 0 3rpx 5rpx rgba(0,0,0,0.55), 0 0 3rpx rgba(255,255,255,0.4); }
.num-silver { color: #f2f4f7; text-shadow: 0 3rpx 5rpx rgba(0,0,0,0.55); }
.num-bronze { color: #eeae77; text-shadow: 0 3rpx 5rpx rgba(0,0,0,0.55); }
.num-dark   { color: #d3d6db; text-shadow: 0 3rpx 5rpx rgba(0,0,0,0.5); }

/* 头像 + 金属环 */
.avatar { width: 104rpx; height: 104rpx; border-radius: 50%; margin: 0 22rpx; flex-shrink: 0; background: #2e2f33; box-sizing: border-box; border: 5rpx solid #5b5e66; }
.ring-gold   { border-color: #f3cf7e; box-shadow: 0 0 0 5rpx rgba(243,207,126,0.22), inset 0 0 8rpx rgba(0,0,0,0.25); }
.ring-silver { border-color: #dfe3e8; box-shadow: 0 0 0 5rpx rgba(223,227,232,0.20), inset 0 0 8rpx rgba(0,0,0,0.25); }
.ring-bronze { border-color: #e0a06e; box-shadow: 0 0 0 5rpx rgba(224,160,110,0.22), inset 0 0 8rpx rgba(0,0,0,0.25); }
.ring-dark   { border-color: #666971; box-shadow: inset 0 0 8rpx rgba(0,0,0,0.3); }

/* 用户信息 */
.user-info { flex: 1; overflow: hidden; }
.user-name { font-size: 36rpx; font-weight: bold; color: #ffffff; line-height: 1.4; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; text-shadow: 0 2rpx 4rpx rgba(0,0,0,0.35); }
.user-dept { margin-top: 10rpx; font-size: 26rpx; color: rgba(235,237,241,0.78); line-height: 1.4; overflow: hidden; text-overflow: ellipsis; display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; }

/* 积分 */
.points-wrap { display: flex; align-items: baseline; flex-shrink: 0; padding-left: 16rpx; }
.points-num { font-size: 64rpx; font-weight: bold; font-style: italic; line-height: 1; color: #fff3d2; text-shadow: 0 3rpx 6rpx rgba(0,0,0,0.5), 0 0 14rpx rgba(247,221,142,0.3); }
.points-unit { margin-left: 6rpx; font-size: 28rpx; color: #e8c887; }

/* 空状态 */
.empty { display: flex; flex-direction: column; align-items: center; padding: 140rpx 0; }
.empty-icon { font-size: 88rpx; opacity: 0.7; }
.empty-text { margin-top: 24rpx; font-size: 28rpx; color: #8a8d94; }

.footer-space { height: 50rpx; }
</style>
