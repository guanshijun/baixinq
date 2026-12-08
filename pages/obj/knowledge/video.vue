<template>
	<view class="video-page">
		<video
			id="fullVideo"
			:src="video"
			controls
			autoplay
			:show-fullscreen-btn="true"
			object-fit="contain"
			class="video-full"
			@tap="toggle_fullscreen"
			@fullscreenchange="on_fullscreen_change"
			@play="on_video_play"
			@pause="on_video_pause"
			@stop="on_video_pause"
			@ended="on_video_ended"
			@timeupdate="on_video_timeupdate"
		></video>
		<!-- 倍速选择器 -->
		<view class="speed-bar">
			<text class="speed-label">倍速</text>
			<view
				class="speed-option"
				v-for="item in speed_options"
				:key="item"
				:class="{ active: playback_rate === item }"
				@tap="set_playback_rate(item)"
			>
				<view class="radio-dot" :class="{ checked: playback_rate === item }">
					<view class="radio-inner" v-if="playback_rate === item"></view>
				</view>
				<text class="speed-text">{{ item }}x</text>
			</view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			video: '',
			title: '',
			is_fullscreen: false,
			// 倍速相关
			playback_rate: 1.0,           // 当前播放倍速
			speed_options: [1.0, 1.25, 1.5, 1.75, 2.0], // 可选倍速列表
			// 播放时长统计
			play_seconds: 0,       // 累计有效播放秒数
			is_playing: false,      // 当前是否在播放
			last_position: 0,       // 上一次 timeupdate 的 currentTime
			last_report_seconds: 0, // 上一次已上报的秒数（避免重复上报）
			has_reported: false,    // 是否已完成最终上报（防止多次触发）
			app_hide_handler: null  // uni.onAppHide 监听器引用（用于移除）
		}
	},
	onLoad(options) {
		this.setData({ video: options.v ||  '' , title: options.title || ''  });
		this.retry_pending_report();
		// 监听小程序切后台/被关闭：保证关小程序时也能上报
		this.app_hide_handler = () => { this.on_app_hide(); };
		uni.onAppHide && uni.onAppHide(this.app_hide_handler);
	},
	onHide() {
		// 页面隐藏时先暂停统计，避免后台继续累加
		this.setData({ is_playing: false });
		this.flush_report('onHide');
	},
	onUnload() {
		// 移除全局监听，避免泄漏
		if (this.app_hide_handler && uni.offAppHide) {
			uni.offAppHide(this.app_hide_handler);
		}
		this.app_hide_handler = null;
		this.flush_report('onUnload');
	},
	methods: {
		// ========== 播放器事件 ==========
		on_video_play() {
			this.setData({ is_playing: true });
		},
		on_video_pause() {
			this.setData({ is_playing: false });
		},
		on_video_ended() {
			this.setData({ is_playing: false });
			// 视频自然结束，上报一次
			this.flush_report('ended');
		},
		// timeupdate 事件：播放位置变化时累加有效秒数
		on_video_timeupdate(e) {
			if (!this.is_playing) return;
			var pos = Number(e.detail.currentTime) || 0;
			var last = this.last_position || 0;
			var diff = pos - last;
			// 正常前进时累加；用户拖动进度条时 diff 可能为负或很大，直接用 pos 覆盖
			if (diff > 0 && diff < 10) {
				this.play_seconds += diff;
			}
			this.last_position = pos;
		},

		// ========== 上报 ==========
		flush_report(from) {
			// 防止重复上报
			if (this.has_reported) return;

			var seconds = Math.floor(this.play_seconds);
			// 秒数没增长就跳过
			if (seconds <= this.last_report_seconds) return;

			this.last_report_seconds = seconds;
			var payload = { play_time: seconds, video_url: this.video, title: this.title, from: from };

			console.log('video flush_report [' + from + '] payload=', payload);

			// 页面卸载场景：先存本地兜底，再尝试发请求（onUnload 时 uni.request 可能来不及完成）
			if (from === 'onUnload' || from === 'ended') {
				this.save_pending_report(payload);
				this.has_reported = true;
			}

			uni.request({
				url: app.globalData.get_request_url('Save', 'Profession'),
				method: 'POST',
				data: payload,
				dataType: 'json',
				success: (res) => {
					console.log('Profession/Save 播放时长上报:', res.data);
					// 成功后清掉本地缓存
					if (from === 'onUnload' || from === 'ended') {
						uni.removeStorageSync('pending_video_report');
					}
				},
				fail: (err) => {
					console.log('Profession/Save 上报失败:', err);
					// 失败时存本地，下次 onLoad 补报
					this.save_pending_report(payload);
				}
			});
		},

		// 本地兜底存储：上报失败/页面卸载时把数据存下来
		save_pending_report(payload) {
			try {
				uni.setStorageSync('pending_video_report', payload);
				console.log('video save_pending_report:', payload);
			} catch (e) {
				console.log('video save_pending_report fail:', e);
			}
		},
		// 小程序切后台/被关闭时触发：先存本地兜底，再尝试上报
		on_app_hide() {
			this.setData({ is_playing: false });
			var seconds = Math.floor(this.play_seconds);
			if (seconds <= this.last_report_seconds) return;
			var payload = { play_time: seconds, video_url: this.video, title: this.title, from: 'appHide' };
			// 关小程序时网络请求可能来不及完成，先同步存本地，再尝试发请求
			this.save_pending_report(payload);
			this.last_report_seconds = seconds;
			this.has_reported = true;
			uni.request({
				url: app.globalData.get_request_url('Save', 'Profession'),
				method: 'POST',
				data: payload,
				dataType: 'json',
				success: (res) => {
					console.log('Profession/Save appHide 上报:', res.data);
					uni.removeStorageSync('pending_video_report');
				},
				fail: (err) => {
					console.log('Profession/Save appHide 上报失败（已存本地）:', err);
				}
			});
		},
		// 补报：onLoad 时检查有没有遗留的未上报数据
		retry_pending_report() {
			try {
				var pending = uni.getStorageSync('pending_video_report');
				if (!pending || !pending.play_time) return;
				console.log('video retry_pending_report:', pending);
				uni.request({
					url: app.globalData.get_request_url('Save', 'Profession'),
					method: 'POST',
					data: pending,
					dataType: 'json',
					success: (res) => {
						console.log('Profession/Save 补报成功:', res.data);
						uni.removeStorageSync('pending_video_report');
					},
					fail: (err) => {
						console.log('Profession/Save 补报失败（下次再试）:', err);
					}
				});
			} catch (e) {
				console.log('video retry_pending_report fail:', e);
			}
		},

		// ========== 倍速播放 ==========
		set_playback_rate(rate) {
			if (this.playback_rate === rate) return;
			var ctx = uni.createVideoContext('fullVideo', this);
			if (!ctx) return;
			// uni-app VideoContext 的 playbackRate 方法设置倍速
			if (ctx.playbackRate) {
				ctx.playbackRate(rate);
			} else {
				console.log('当前平台 videoContext.playbackRate 不可用');
			}
			this.setData({ playback_rate: rate });
			console.log('设置倍速:', rate + 'x');
		},

		// ========== 全屏切换 ==========
		toggle_fullscreen() {
			var ctx = uni.createVideoContext('fullVideo', this);
			if (!ctx) return;
			if (this.is_fullscreen) {
				if (ctx.exitFullScreen) ctx.exitFullScreen();
			} else {
				if (ctx.requestFullScreen) ctx.requestFullScreen({ direction: 90 });
			}
		},
		on_fullscreen_change(e) {
			var fs = (e.detail && e.detail.fullScreen !== undefined) ? e.detail.fullScreen : false;
			this.setData({ is_fullscreen: fs });
		}
	}
}
</script>

<style>
.video-page {
	width: 100%;
	background: #000;
	display: flex;
	flex-direction: column;
}
.video-full {
	width: 100%;
	/* 不设固定高度，让组件根据视频原始比例自适应 */
}
/* 倍速选择器 */
.speed-bar {
	display: flex;
	flex-direction: row;
	align-items: center;
	justify-content: flex-start;
	padding: 24rpx 30rpx;
	background: #fff;
	flex-wrap: wrap;
}
.speed-label {
	font-size: 28rpx;
	color: #333;
	margin-right: 20rpx;
}
.speed-option {
	display: flex;
	flex-direction: row;
	align-items: center;
	margin-right: 30rpx;
	padding: 8rpx 0;
}
.radio-dot {
	width: 28rpx;
	height: 28rpx;
	border-radius: 50%;
	border: 2rpx solid #ccc;
	margin-right: 10rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	box-sizing: border-box;
}
.radio-dot.checked {
	border-color: #007aff;
}
.radio-inner {
	width: 14rpx;
	height: 14rpx;
	border-radius: 50%;
	background: #007aff;
}
.speed-text {
	font-size: 26rpx;
	color: #333;
}
.speed-option.active .speed-text {
	color: #007aff;
	font-weight: bold;
}
</style>
