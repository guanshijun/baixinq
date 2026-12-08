<template>
	<view class="page">
		<view class="rule-wrap">
			<view class="rule-section" v-for="(section, s_index) in rule_sections" :key="s_index">
				<view class="section-title-bar">
					<view class="title-bar"></view>
					<text class="section-title">{{ section.title }}</text>
				</view>
				<view class="section-body">
					<view class="rule-item" v-for="(item, i_index) in section.items" :key="i_index">
						<view class="bullet-dot"></view>
						<text class="rule-text" space="nbsp">{{ item }}</text>
					</view>
				</view>
			</view>
		</view>
		<view class="footer-space"></view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				rule_sections: [
					{
						title: '目的',
						items: [
							'鼓励持续性参与学习的员工。'
						]
					},
					
					{
						title: '商品练习',
						items: [
							'按天为单位，根据商品练习题数核算。',
							'有成绩的答题，计为1题。',
							'每增加10题，积1分。0-9题，积1分；10-19题，积2分；以此类推。'
						]
					},
					{
						title: '拿药训练',
						items: [
							'按天为单位，根据拿药训练次数核算。',
							'完整的一次拿药训练记录计为1次（开始时间、提交时间、评分）。',
							'每训练1次，积1分；积分计入拿药训练的员工账号。'
						]
					},
					{
						title: '开口率检核',
						items: [
							'按天为单位，根据检核次数核算。',
							'每检核1次，积1分。积分计入检核者（店长）的账号。'
						]
					},
					{
						title: '说明',
						items: [
							'每天更新数据',
							'自然月度、自然年度'
						]
					}
				]
			}
		},
		methods: {

		}
	}
</script>

<style>
.page {
	min-height: 100vh;
	background: #f5f6f8;
}
.rule-wrap {
	padding: 24rpx 28rpx 0;
}
.rule-section {
	background: #fff;
	border-radius: 16rpx;
	padding: 28rpx 28rpx 30rpx;
	margin-bottom: 22rpx;
}
/* 标题：橙色竖条 + 黑色粗体 */
.section-title-bar {
	display: flex;
	flex-direction: row;
	align-items: center;
	margin-bottom: 18rpx;
}
.title-bar {
	width: 8rpx;
	height: 34rpx;
	background: #f56c2d;
	border-radius: 4rpx;
	margin-right: 16rpx;
}
.section-title {
	font-size: 34rpx;
	font-weight: bold;
	color: #1a1a1a;
	line-height: 1.4;
}
/* 规则条目：灰圆点 + 灰文字 */
.rule-item {
	display: flex;
	flex-direction: row;
	align-items: flex-start;
	padding: 10rpx 0;
}
.bullet-dot {
	width: 14rpx;
	height: 14rpx;
	border-radius: 50%;
	background: #9aa0a8;
	margin: 16rpx 18rpx 0 8rpx;
	flex-shrink: 0;
}
.rule-text {
	flex: 1;
	font-size: 29rpx;
	color: #666c75;
	line-height: 1.7;
}
.footer-space {
	height: 30rpx;
}
</style>
