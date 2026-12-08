<template>
	<view class="map-page">
		<!-- 小程序自带地图组件（坐标系 GCJ02） -->
		<map
			id="myMap"
			class="map-view"
			:latitude="latitude"
			:longitude="longitude"
			:scale="scale"
			:markers="markers"
			:show-location="true"
			:enable-zoom="true"
			:enable-scroll="true"
			:enable-rotate="false"
			:enable-3D="false"
			show-compass
			show-scale
		></map>

		<!-- 顶部位置信息卡 -->
		<view class="info-card">
			<view class="info-title">
				<text class="info-dot"></text>
				<text>当前定位</text>
			</view>
			<view class="info-row">
				<text class="info-label">纬度</text>
				<text class="info-val">{{ latitude ? latitude.toFixed(6) : '定位中...' }}</text>
			</view>
			<view class="info-row">
				<text class="info-label">经度</text>
				<text class="info-val">{{ longitude ? longitude.toFixed(6) : '定位中...' }}</text>
			</view>
			<view class="info-row" v-if="accuracy > 0">
				<text class="info-label">精度</text>
				<text class="info-val">约 {{ Math.round(accuracy) }} 米</text>
			</view>
		</view>

		<!-- 右下角重新定位按钮 -->
		<view class="locate-btn" @tap="locate_again">
			<text class="locate-icon">🎯</text>
			<text class="locate-text">{{ locating ? '定位中' : '定位' }}</text>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			latitude: 39.909,       // 默认北京，拿到定位前地图可正常渲染
			longitude: 116.39742,
			scale: 16,
			accuracy: 0,
			markers: [],
			locating: false,
			has_location: false
		};
	},
	onLoad() {
		// 先走项目统一封装的定位权限校验，回调 location_back_handle
		try {
			app.globalData.get_location_check('scope.userLocation', this, 'location_back_handle');
		} catch (e) {
			this.get_my_location();
		}
	},
	methods: {
		// 权限校验回调：1 已授权 / 0 被拒绝
		location_back_handle(status) {
			if (status == 1) {
				this.get_my_location();
			} else {
				this.show_permission_modal();
			}
		},

		// 调用小程序自带定位（gcj02 与 map 组件坐标系一致，无需坐标转换）
		get_my_location() {
			if (this.locating) return;
			this.setData({ locating: true });
			uni.getLocation({
				type: 'gcj02',
				isHighAccuracy: true,
				highAccuracyExpireTime: 4000,
				success: (res) => {
					var lat = res.latitude;
					var lng = res.longitude;
					// 固定单个 marker（id=1）替换，避免 marker 堆积
					this.setData({
						latitude: lat,
						longitude: lng,
						accuracy: res.accuracy || 0,
						scale: 16,
						has_location: true,
						locating: false,
						markers: [{
							id: 1,
							latitude: lat,
							longitude: lng,
							width: 32,
							height: 32,
							callout: {
								content: '我的位置',
								color: '#ffffff',
								fontSize: 12,
								borderRadius: 8,
								bgColor: '#2b5cff',
								padding: 8,
								display: 'ALWAYS',
								textAlign: 'center'
							}
						}]
					});
					// 上报当前经纬度到后端 Map/save
					
				},
				fail: (err) => {
					console.log('uni.getLocation fail:', err);
					this.setData({ locating: false });
					// 用户在系统层拒绝过授权时，引导去设置页开启
					if (err && (err.errMsg || '').indexOf('auth deny') !== -1) {
						this.show_permission_modal();
					} else {
						app.globalData.showToast('定位失败，请检查手机GPS是否开启');
					}
				}
			});
		},

		// 手动点"回到我的位置"
		locate_again() {
			
			this.save_location( this.longitude, this.latitude);
			// 先查一次当前授权状态，已拒绝则直接引导设置
			uni.getSetting({
				success: (res) => {
					if (res.authSetting['scope.userLocation'] === false) {
						this.show_permission_modal();
					} else {
						this.get_my_location();
					}
				},
				fail: () => {
					this.get_my_location();
				}
			});
		},

		// 上报经纬度到后端 Map/save（后端自动取当前用户 store 更新 member_store）
		save_location(lng, lat) {
			uni.request({
				url: app.globalData.get_request_url('save', 'Map'),
				method: 'POST',
				data: { longitude: lng, latitude: lat },
				dataType: 'json',
				success: (res) => {
					
					if (res.data.code == -400) {
						app.globalData.showToast('登录失效，请重新登录');
					} 
				},
				fail: (err) => {
					console.log('Map/save 上报失败:', err);
				}
			});
		},

		// 授权被拒：弹窗引导到小程序设置页
		show_permission_modal() {
			uni.showModal({
				title: '需要位置权限',
				content: '定位功能需要获取您的地理位置，请在设置中允许"使用我的地理位置"',
				confirmText: '去设置',
				cancelText: '取消',
				success: (res) => {
					if (res.confirm) {
						uni.openSetting({
							success: (s) => {
								if (s.authSetting && s.authSetting['scope.userLocation']) {
									this.get_my_location();
								}
							}
						});
					}
				}
			});
		}
	}
};
</script>

<style>
.map-page {
	width: 100%; height: 100vh; position: relative;
}
.map-view {
	width: 100%; height: 100%;
}

/* 顶部信息卡 */
.info-card {
	position: absolute; top: 30rpx; left: 24rpx; right: 24rpx;
	background: rgba(255,255,255,0.96);
	border-radius: 20rpx;
	padding: 24rpx 28rpx;
	box-shadow: 0 8rpx 24rpx rgba(0,0,0,0.12);
	z-index: 10;
}
.info-title {
	display: flex; align-items: center;
	font-size: 30rpx; font-weight: bold; color: #303133;
	margin-bottom: 14rpx;
}
.info-dot {
	width: 16rpx; height: 16rpx; border-radius: 50%;
	background: #2b5cff; margin-right: 12rpx;
	box-shadow: 0 0 0 6rpx rgba(43,92,255,0.15);
}
.info-row {
	display: flex; justify-content: space-between; align-items: center;
	padding: 6rpx 0;
}
.info-label { font-size: 26rpx; color: #909399; }
.info-val { font-size: 26rpx; color: #303133; font-weight: bold; }

/* 重新定位按钮 */
.locate-btn {
	position: absolute; right: 28rpx; bottom: 80rpx;
	background: linear-gradient(135deg, #4a7dff, #2b5cff);
	border-radius: 44rpx;
	padding: 20rpx 32rpx;
	display: flex; align-items: center;
	box-shadow: 0 8rpx 20rpx rgba(43,92,255,0.4);
	z-index: 10;
}
.locate-btn:active { opacity: 0.85; }
.locate-icon { font-size: 32rpx; margin-right: 10rpx; }
.locate-text { color: #fff; font-size: 28rpx; font-weight: bold; }
</style>
