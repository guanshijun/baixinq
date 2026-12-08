<template>
	<view class="dash-page">
		<!-- 顶部问候 + 时间 -->
		<view class="dash-header">
			<view class="dash-welcome">
				<view class="dash-welcome-hi">您好，{{ user_name || '管理员' }}</view>
				<view class="dash-welcome-sub">{{ today }}</view>
			</view>
		</view>

		<!-- KPI 卡片 -->
		<view class="kpi-grid">
			<view class="kpi-card kpi-sales">
				<view class="kpi-icon">¥</view>
				<view class="kpi-info">
					<view class="kpi-label">今日销售额</view>
					<view class="kpi-value">¥{{ kpi.today_sales || '0.00' }}</view>
					<view class="kpi-sub">
						<text class="kpi-up" v-if="kpi.sales_diff >= 0">▲ {{ Math.abs(kpi.sales_diff || 0) }}%</text>
						<text class="kpi-down" v-else>▼ {{ Math.abs(kpi.sales_diff || 0) }}%</text>
						<text class="kpi-tip">较昨日</text>
					</view>
				</view>
			</view>
			<view class="kpi-card kpi-orders">
				<view class="kpi-icon kpi-icon-alt">📋</view>
				<view class="kpi-info">
					<view class="kpi-label">今日订单</view>
					<view class="kpi-value">{{ kpi.today_orders || 0 }}</view>
					<view class="kpi-sub">
						<text class="kpi-up" v-if="kpi.orders_diff >= 0">▲ {{ Math.abs(kpi.orders_diff || 0) }}%</text>
						<text class="kpi-down" v-else>▼ {{ Math.abs(kpi.orders_diff || 0) }}%</text>
						<text class="kpi-tip">较昨日</text>
					</view>
				</view>
			</view>
			<view class="kpi-card kpi-members">
				<view class="kpi-icon">👥</view>
				<view class="kpi-info">
					<view class="kpi-label">会员总数</view>
					<view class="kpi-value">{{ kpi.members_count || 0 }}</view>
					<view class="kpi-sub">
						<text class="kpi-up">▲ {{ kpi.new_members || 0 }}</text>
						<text class="kpi-tip">今日新增</text>
					</view>
				</view>
			</view>
			<view class="kpi-card kpi-stock">
				<view class="kpi-icon">⚠️</view>
				<view class="kpi-info">
					<view class="kpi-label">库存预警</view>
					<view class="kpi-value kpi-value-warn">{{ kpi.stock_warn || 0 }}</view>
					<view class="kpi-sub">
						<text class="kpi-down">紧急 {{ kpi.stock_urgent || 0 }}</text>
					</view>
				</view>
			</view>
		</view>

		<!-- Gauge 仪表盘：完成率 / 达成率 -->
		<view class="panel">
			<view class="panel-title">
				<text class="panel-title-text">本月销售达成率</text>
				<text class="panel-title-sub">目标 ¥{{ gauge.target }}</text>
			</view>
			<view class="gauge-wrap">
				<canvas canvas-id="gaugeCanvas" id="gaugeCanvas" class="gauge-canvas"
					:style="{ width: '600rpx', height: '340rpx' }"></canvas>
				<view class="gauge-center">
					<view class="gauge-value">{{ gauge.percent }}%</view>
					<view class="gauge-label">已完成 ¥{{ gauge.current }}</view>
				</view>
			</view>
		</view>

		<!-- 近期销售条形图（近 7 天） -->
		<view class="panel">
			<view class="panel-title">
				<text class="panel-title-text">近 7 天销售</text>
				<text class="panel-title-sub">单位：元</text>
			</view>
			<view class="bar-chart">
				<view class="bar-col" v-for="(item, idx) in bar_data" :key="idx">
					<view class="bar" :style="{ height: item.height + 'rpx' }"></view>
					<view class="bar-val">¥{{ item.val }}</view>
					<view class="bar-day">{{ item.day }}</view>
				</view>
			</view>
		</view>

		<!-- 最新动态 -->
		<view class="panel">
			<view class="panel-title">
				<text class="panel-title-text">最新动态</text>
			</view>
			<view class="feed-list">
				<view class="feed-item" v-for="(f, idx) in feed" :key="idx">
					<view class="feed-dot" :class="f.type"></view>
					<view class="feed-info">
						<view class="feed-text">{{ f.text }}</view>
						<view class="feed-time">{{ f.time }}</view>
					</view>
				</view>
				<view v-if="!feed.length" class="feed-empty">暂无动态</view>
			</view>
		</view>

		<view class="dash-footer"></view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			user_name: '',
			today: '',
			// KPI
			kpi: {
				today_sales: '0.00',
				sales_diff: 0,
				today_orders: 0,
				orders_diff: 0,
				members_count: 0,
				new_members: 0,
				stock_warn: 0,
				stock_urgent: 0
			},
			// Gauge
			gauge: {
				target: '100,000',
				current: '68,520',
				percent: 68
			},
			// 条形图
			bar_data: [
				{ day: '周一', val: '8,200', height: 120 },
				{ day: '周二', val: '9,450', height: 140 },
				{ day: '周三', val: '7,800', height: 115 },
				{ day: '周四', val: '11,200', height: 165 },
				{ day: '周五', val: '13,500', height: 200 },
				{ day: '周六', val: '15,800', height: 235 },
				{ day: '周日', val: '12,100', height: 180 }
			],
			// 最新动态
			feed: [
				{ type: 'order', text: '新订单 #20260914001 已支付', time: '2 分钟前' },
				{ type: 'member', text: '会员「李小明」注册成功', time: '15 分钟前' },
				{ type: 'stock', text: '商品「阿莫西林胶囊」库存不足 10 盒', time: '1 小时前' },
				{ type: 'sale', text: '收银员「王红」完成一单 ¥268', time: '2 小时前' }
			]
		};
	},
	onLoad() {
		this.init_today();
		this.draw_gauge();
		this.fetch_data();
	},
	methods: {
		init_today() {
			var d = new Date();
			var wd = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'][d.getDay()];
			this.setData({
				today: d.getFullYear() + '年' + (d.getMonth() + 1) + '月' + d.getDate() + '日 ' + wd
			});
			try {
				var info = app.globalData.get_user_cache_info ? app.globalData.get_user_cache_info() : null;
				if (info && info.nickname) this.setData({ user_name: info.nickname });
			} catch (e) {}
		},

		// ============ 接后端数据（TODO：替换真实控制器） ============
		fetch_data() {
			// 后端控制器可能是 Manager / Dashboard / Statistic，你确认后改 Controller 名
			// uni.request({
			//     url: app.globalData.get_request_url('index', 'Manager'),
			//     method: 'POST',
			//     success: (res) => {
			//         var d = res.data.data;
			//         this.setData({
			//             kpi: d.kpi,
			//             gauge: d.gauge,
			//             bar_data: d.bar,
			//             feed: d.feed
			//         });
			//         this.$nextTick(() => this.draw_gauge());
			//     }
			// });
		},

		// ============ 手绘 Gauge 仪表盘 ============
		draw_gauge() {
			var ctx = uni.createCanvasContext('gaugeCanvas', this);
			var W = 300, H = 170;           // canvas 像素大小（rpx / 2）
			var cx = W / 2, cy = H - 20;   // 圆心
			var r = 110;                    // 半径
			var start = Math.PI;            // 起始角度 180°（左）
			var end = 0;                    // 终止角度 0°（右）
			var percent = Math.max(0, Math.min(100, Number(this.gauge.percent) || 0));
			var cur = start - (start - end) * (percent / 100);

			// 1. 背景灰色半圆
			ctx.beginPath();
			ctx.arc(cx, cy, r, start, end, true);
			ctx.setStrokeStyle('#e4e7ed');
			ctx.setLineWidth(18);
			ctx.setLineCap('round');
			ctx.stroke();

			// 2. 进度弧（三段渐变：绿→黄→红）
			var grd = ctx.createLinearGradient(0, 0, W, 0);
			grd.addColorStop(0, '#67c23a');
			grd.addColorStop(0.5, '#e6a23c');
			grd.addColorStop(1, '#f56c6c');
			ctx.beginPath();
			ctx.arc(cx, cy, r, start, cur, false);
			ctx.setStrokeStyle(grd);
			ctx.setLineWidth(18);
			ctx.setLineCap('round');
			ctx.stroke();

			// 3. 刻度短线（每 10% 一根，共 11 根）
			for (var i = 0; i <= 10; i++) {
				var a = start - (start - end) * (i / 10);
				var x1 = cx + Math.cos(a) * (r - 28);
				var y1 = cy + Math.sin(a) * (r - 28);
				var x2 = cx + Math.cos(a) * (r - 18);
				var y2 = cy + Math.sin(a) * (r - 18);
				ctx.beginPath();
				ctx.moveTo(x1, y1);
				ctx.lineTo(x2, y2);
				ctx.setStrokeStyle('#c0c4cc');
				ctx.setLineWidth(2);
				ctx.stroke();
			}

			// 4. 刻度数字（0,20,40,60,80,100）
			ctx.setFontSize(10);
			ctx.setFillStyle('#909399');
			ctx.setTextAlign('center');
			ctx.setTextBaseline('middle');
			var labels = [0, 20, 40, 60, 80, 100];
			labels.forEach(function (v) {
				var la = start - (start - end) * (v / 100);
				var lx = cx + Math.cos(la) * (r - 42);
				var ly = cy + Math.sin(la) * (r - 42);
				ctx.fillText(v, lx, ly);
			});

			// 5. 指针
			var pr = r - 30;
			var px = cx + Math.cos(cur) * pr;
			var py = cy + Math.sin(cur) * pr;
			ctx.beginPath();
			ctx.moveTo(cx, cy);
			ctx.lineTo(px, py);
			ctx.setStrokeStyle('#303133');
			ctx.setLineWidth(4);
			ctx.setLineCap('round');
			ctx.stroke();

			// 6. 中心圆
			ctx.beginPath();
			ctx.arc(cx, cy, 7, 0, Math.PI * 2);
			ctx.setFillStyle('#303133');
			ctx.fill();

			ctx.draw();
		}
	}
};
</script>

<style>
.dash-page { min-height: 100vh; background: #f4f5f7; padding: 24rpx 24rpx 40rpx; box-sizing: border-box; }

/* ---------- Header ---------- */
.dash-header { display: flex; align-items: center; margin-bottom: 28rpx; }
.dash-welcome-hi { font-size: 36rpx; font-weight: bold; color: #303133; }
.dash-welcome-sub { font-size: 24rpx; color: #909399; margin-top: 6rpx; }

/* ---------- KPI ---------- */
.kpi-grid { display: flex; flex-wrap: wrap; justify-content: space-between; }
.kpi-card {
	width: 48%; background: #fff; border-radius: 16rpx; padding: 28rpx 24rpx;
	margin-bottom: 20rpx; display: flex; align-items: center;
	box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05); position: relative; overflow: hidden;
}
.kpi-icon {
	width: 72rpx; height: 72rpx; border-radius: 16rpx; background: linear-gradient(135deg, #ff6b6b, #ff4757);
	color: #fff; font-size: 36rpx; font-weight: bold;
	display: flex; align-items: center; justify-content: center; margin-right: 20rpx;
	flex-shrink: 0;
}
.kpi-icon-alt { background: linear-gradient(135deg, #5dade2, #2e86c1); }
.kpi-info { flex: 1; min-width: 0; }
.kpi-label { font-size: 24rpx; color: #909399; }
.kpi-value { font-size: 34rpx; font-weight: bold; color: #303133; margin: 6rpx 0 4rpx; }
.kpi-value-warn { color: #f56c6c; }
.kpi-sub { display: flex; align-items: center; font-size: 22rpx; }
.kpi-up { color: #67c23a; margin-right: 8rpx; }
.kpi-down { color: #f56c6c; margin-right: 8rpx; }
.kpi-tip { color: #b0b3b8; }

.kpi-orders .kpi-icon { background: linear-gradient(135deg, #5dade2, #2e86c1); }
.kpi-members .kpi-icon { background: linear-gradient(135deg, #48c9b0, #17a589); }
.kpi-stock .kpi-icon   { background: linear-gradient(135deg, #f39c12, #d35400); }

/* ---------- Panel ---------- */
.panel {
	background: #fff; border-radius: 16rpx; padding: 28rpx 24rpx;
	margin-bottom: 20rpx; box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05);
}
.panel-title { display: flex; align-items: baseline; justify-content: space-between; margin-bottom: 20rpx; }
.panel-title-text { font-size: 30rpx; font-weight: bold; color: #303133; }
.panel-title-sub { font-size: 22rpx; color: #909399; }

/* ---------- Gauge ---------- */
.gauge-wrap { position: relative; display: flex; justify-content: center; }
.gauge-canvas { display: block; }
.gauge-center {
	position: absolute; bottom: 40rpx; left: 50%; transform: translateX(-50%);
	text-align: center; pointer-events: none;
}
.gauge-value { font-size: 48rpx; font-weight: bold; color: #303133; }
.gauge-label { font-size: 22rpx; color: #909399; margin-top: 4rpx; }

/* ---------- Bar Chart ---------- */
.bar-chart { display: flex; align-items: flex-end; justify-content: space-between; padding: 10rpx 4rpx 0; }
.bar-col { flex: 1; display: flex; flex-direction: column; align-items: center; margin: 0 4rpx; }
.bar {
	width: 40rpx; background: linear-gradient(180deg, #409eff, #79bbff);
	border-radius: 8rpx 8rpx 0 0; min-height: 20rpx;
}
.bar-val { font-size: 20rpx; color: #909399; margin-top: 8rpx; }
.bar-day { font-size: 22rpx; color: #606266; margin-top: 6rpx; }

/* ---------- Feed ---------- */
.feed-list {}
.feed-item { display: flex; align-items: flex-start; padding: 18rpx 0; border-bottom: 1rpx solid #f0f0f0; }
.feed-item:last-child { border-bottom: none; }
.feed-dot { width: 14rpx; height: 14rpx; border-radius: 50%; margin-top: 10rpx; margin-right: 18rpx; flex-shrink: 0; }
.feed-dot.order  { background: #409eff; }
.feed-dot.member { background: #67c23a; }
.feed-dot.stock  { background: #f56c6c; }
.feed-dot.sale   { background: #e6a23c; }
.feed-info { flex: 1; }
.feed-text { font-size: 26rpx; color: #303133; line-height: 1.5; }
.feed-time { font-size: 22rpx; color: #b0b3b8; margin-top: 4rpx; }
.feed-empty { text-align: center; padding: 40rpx 0; font-size: 26rpx; color: #c0c4cc; }

.dash-footer { height: 60rpx; }
</style>
