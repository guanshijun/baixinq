<template>
    <view class="entry-page">
        <!-- 加载中 -->

        <view v-if="load_status == 0" class="loading-content">
            <text class="loading-text">加载中...</text>
        </view>

        <!-- 数据列表 -->
        <block v-else>
            <view v-if="answer_list.length > 0" class="question-list">

                <view v-if="member_name" class="member-list-title">  {{ sname }}  - {{ member_name }}
                    <!-- <view> {{ disease }}  </view> -->
					<!-- <text class="question-score"> {{ score }}分 </text> -->
				</view>

                <view v-for="(item, qIdx) in answer_list" :key="qIdx" class="question-item bg-white border-radius-main">
                    <view class="question-header">
						<text  v-if="item.question.numbers"  class="question-title"> {{ item.question.numbers }} {{ item.question.group_title }}  </text>
                        <text class="question-index"> 问题 {{ item.question.title }}</text>
                        <text class="question-score">({{ item._score || item.score || item.total_score || 0 }}分)</text>
                    </view>
					
                    <!-- 子问题列表 -->
                    <view class="sub-question-list">
                        <view v-for="(sub, sIdx) in item.details || item.items || item.children || item.sub_questions || []" :key="sIdx" class="sub-question">
                            <!-- 子问题标题 -->
                            <view class="sub-question-title">
                                <text class="sub-question-index"> 答案 {{ item.question.answer || '' }}</text>
                            </view>
                            
                            <!-- 单选按钮组 -->
                            <view class="radio-group" v-if="item.question.answer <  1">
                                <view class="radio-item"  :data-qidx="qIdx" :data-sidx="sIdx" :data-value="1">
                                    <view :class="['radio-circle', sub.value == 1 ? 'radio-checked' : '']"></view>
                                    <text class="radio-label">是</text>
                                </view>
                                <view class="radio-item"  :data-qidx="qIdx" :data-sidx="sIdx" :data-value="0">
                                    <view :class="['radio-circle', sub.value == 0 ? 'radio-checked' : '']"></view>
                                    <text class="radio-label">否</text>
                                </view>
                            </view>
                        </view>
                    </view>
                    
                    <!-- 评分 -->
                    <view class="qa-rating" v-if="item.question.answer != null" >
                        <view class="qa-rating-label">评分：</view>
                        <view class="qa-rating-stars">
                            <view v-for="n in 5" :key="n" class="qa-rating-item" @tap="rate_item" :data-qidx="qIdx" :data-value="n + 1">
                                <text :class="['qa-rating-thumb', (item._rating || 0) >= n + 1 ? 'active' : '']">👍</text>
                            </view>
                        </view>
                        <text class="qa-rating-score" v-if="item._rating">（{{ item._score }}分）</text>
                    </view>

                    <!-- 本项得分 -->
                    <view class="question-total">

                        <text class="total-text">本项得分: </text>
                        <text class="score-num">{{ item.score || 0 }}</text>
                    </view>
                </view>

				<!-- 评价表单 -->
				<view class="eval-form bg-white border-radius-main">
					<view class="eval-header">
						<text class="eval-title">综合评价</text>
					</view>
					<view class="eval-body">
						<!-- 评分 -->
						<!-- <view class="eval-row">
							<text class="eval-label">总体评分</text>
							<view class="eval-stars">
								<text v-for="n in 5" :key="n" class="star-item" @tap="set_star" :data-value="n"
									:class="{ 'star-active': eval_data.star >= n }">★</text>
							</view>
							<text class="star-text">{{ eval_data.star }}星</text>
						</view> -->

						<!-- 评价内容 -->
						<view class="eval-row">
							
							<textarea class="eval-textarea" :value="eval_data.content" placeholder="请输入评价内容..."
								maxlength="500" :auto-height="false" @input="on_eval_input"></textarea>
						</view>
						<!-- 评价人 -->
						<!-- <view class="eval-row">
							<text class="eval-label">评价人</text>
							<input class="eval-input" v-model="eval_data.user_name" placeholder="请输入评价人姓名" />
						</view> -->
					</view>
				</view>


            </view>

            <!-- 空数据 -->
            <view v-else class="no-data">
                <image class="no-data-img" :src="common_static_url + 'empty.png'" mode="widthFix"></image>
                <text class="no-data-text cr-grey">暂无数据</text>
            </view>
        </block>
    </view>
</template>

<script>
    const app = getApp();

    export default {
        data() {
            return {
                load_status: 0,
                data_list: [],
                answer_list: [], // answer 数据直接渲染
                common_static_url: '',
                params_id: '',
                answers: {}, // 存储答案: { "qIdx_sIdx": value }
                eval_data: {
                    star: 0,
                    content: '',
                    user_name: '',
                },
            };
        },

        onLoad(options) {
            this.setData({
                common_static_url: app.globalData.get_static_url('common'),
            });
            if (options && options.scene_id) {
                this.setData({ params_id: options.scene_id , id : options.id, sname: options.sname });
            }
            this.init();
        },

        methods: {
            // 评价内容输入（防抖处理）
            on_eval_input(e) {
                var value = e.detail.value;
                if (this._eval_timer) {
                    clearTimeout(this._eval_timer);
                }
                this._eval_timer = setTimeout(() => {
                    this.setData({
                        'eval_data.content': value
                    });
                }, 100);
            },

            init() {

				console.log(this.params_id, this.id);
                // 获取答题数据详情
                uni.request({
                    url: app.globalData.get_request_url('detail', 'MemberAnswer'),
                    method: 'POST',
                    data: {
                        id: this.id,
                    },
                    dataType: 'json',
                    success: (res2) => {
                        console.log('/memberanswer/detail 响应:', JSON.stringify(res2.data));
                        var answers = {};
                        var answerList = [];
                        var evalContent = '';
                        var memberName = '';
                        if (res2.data.code == 0 && res2.data.data) {
                            var detailData = res2.data.data;
                            console.log('detailData:', detailData);
                            // 评价内容
                            evalContent = detailData.content || detailData.remark || '';
                            // 会员名称
                            memberName = detailData.member_name || detailData.nickname || '';
                            // 总得分
                            var score = detailData.score || 0;

							//console.log('score:', score);

                            // 尝试多种字段获取 answer 数据
                            var answerData = detailData.answer || detailData.answers || detailData.results || detailData.list || detailData.data || null;

                            // 如果 detailData 本身就是数组
                            if (!answerData && Array.isArray(detailData)) {
                                answerData = detailData;
                            }

                            // answer 是 JSON 字符串时先解析
                            if (answerData && typeof answerData === 'string') {
                                try { answerData = JSON.parse(answerData); } catch(e) { console.log('answer JSON 解析失败:', e); }
                            }

                            console.log('answerData:', answerData);

                            // answer 是数组：直接作为渲染数据
                            if (answerData && Array.isArray(answerData)) {
                                answerList = answerData.map(function(qItem, qIdx) {
                                    // 兼容各种子问题字段名
                                    var details = qItem.details || qItem.items || qItem.children || qItem.sub_questions || qItem.questions || qItem.options || [];
                                    // 计算本题得分
                                    var totalScore = 0;
                                    for (var j = 0; j < details.length; j++) {
                                        var d = details[j];
                                        var sIdx = d.index != null ? d.index : j;
                                        var val = d.value != null ? d.value : 0;
                                        answers[qIdx + '_' + sIdx] = val;
                                        if (val === 1) {
                                            totalScore += parseFloat(d.score || 0);
                                        }
                                    }
                                    qItem._rating = Math.min(5, Math.max(1, Math.round((qItem.score || qItem.total_score || 20) / 20)));
                                    qItem._score = qItem._rating * 20;
                                    return qItem;
                                });
                            }
                            // answer 是对象：可能是 { questions: [...] } 或 { "0_0": 1 }
                            else if (answerData && typeof answerData === 'object') {
                                // 检查对象中是否有数组类型的题目字段
                                var nestedArray = answerData.questions || answerData.list || answerData.items || answerData.data || null;
                                if (nestedArray && Array.isArray(nestedArray)) {
                                    answerList = nestedArray.map(function(qItem, qIdx) {
                                        var details = qItem.details || qItem.items || qItem.children || qItem.sub_questions || qItem.questions || qItem.options || [];
                                        var totalScore = 0;
                                        for (var j = 0; j < details.length; j++) {
                                            var d = details[j];
                                            var sIdx = d.index != null ? d.index : j;
                                            var val = d.value != null ? d.value : 0;
                                            answers[qIdx + '_' + sIdx] = val;
                                            if (val === 1) {
                                                totalScore += parseFloat(d.score || 0);
                                            }
                                        }
                                        qItem._rating = Math.min(5, Math.max(1, Math.round((qItem.score || qItem.total_score || 20) / 20)));
                                        qItem._score = qItem._rating * 20;
                                        return qItem;
                                    });
                                } else {
                                    // 纯 key-value 对象
                                    for (var key in answerData) {
                                        if (answerData.hasOwnProperty(key)) {
                                            answers[key] = answerData[key];
                                        }
                                    }
                                }
                            }
                        }

                        console.log('answerList:', answerList);
                        console.log('answers:', answers);

                        this.setData({
                            answer_list: answerList,
                            answers: answers,
                            'eval_data.content': evalContent,
                            member_name: memberName,
                            score: score,
                            load_status: 1,
                            disease: detailData.disease ,
                        });
                    },
                    fail: (err) => {
                        console.log('/memberanswer/detail 请求失败:', err);
                        this.setData({ load_status: 1 });
                        app.globalData.showToast('网络请求失败');
                    },
                });
            },

            parse_list(payload) {
                var list = [];
                if (Array.isArray(payload)) {
                    list = payload;
                } else if (Array.isArray(payload.data)) {
                    list = payload.data;
                } else if (Array.isArray(payload.list)) {
                    list = payload.list;
                } else if (Array.isArray(payload.rows)) {
                    list = payload.rows;
                } else if (payload.data && Array.isArray(payload.data.data)) {
                    list = payload.data.data;
                }
                // 遍历每个题目，兼容不同的子问题字段名
                list = list.map(function(item, idx) {
                    // 查找子问题数组
                    var subQuestions = item.sub_questions || item.children || item.items || item.questions || item.options || item.subjects || item.answers || null;
                    // 如果没有子问题数组，但有内容字段，将自身作为子问题
                    if (!subQuestions || !Array.isArray(subQuestions) || subQuestions.length === 0) {
                        if (item.content || item.title || item.name || item.question) {
                            item.sub_questions = [{
                                content: item.content || item.question || '',
                                title: item.title || '',
                                score: item.score || item.value || 0,
                            }];
                        } else {
                            item.sub_questions = [];
                        }
                    } else {
                        item.sub_questions = subQuestions;
                    }
                    return item;
                });
                return list;
            },

            // 获取子问题序号
            get_sub_index(sIdx) {
                var indexes = ['(1)', '(2)', '(3)', '(4)', '(5)', '(6)', '(7)', '(8)', '(9)', '(10)'];
                return indexes[sIdx] || '(' + (sIdx + 1) + ')';
            },

            // 获取单选按钮样式
            get_radio_class(qIdx, sIdx, value) {
                var key = qIdx + '_' + sIdx;
                if (this.answers[key] === value) {
                    return 'radio-checked';
                }
                return '';
            },

            // 评分
            rate_item(e) {
                var qIdx = e.currentTarget.dataset.qidx;
                var value = e.currentTarget.dataset.value;
                var list = this.answer_list;
                var item = list[qIdx];
                if (!item) return;
                item._rating = item._rating === value ? 0 : value;
                item._score = item._rating * 20;
                var newList = [];
                for (var j = 0; j < list.length; j++) {
                    newList.push(list[j]);
                }
                this.setData({ answer_list: newList });
            },

            // 选择选项
            // 设置评分星级
            set_star(e) {
                var value = e.currentTarget.dataset.value;
                this.setData({
                    'eval_data.star': value,
                });
            },

            select_option(e) {
                var qIdx = e.currentTarget.dataset.qidx;
                var sIdx = e.currentTarget.dataset.sidx;
                var value = e.currentTarget.dataset.value;

                var list = this.answer_list;
                var item = list[qIdx];
                var subQuestions = item.details || item.items || item.children || item.sub_questions || [];

                // 直接修改 sub.value
                subQuestions[sIdx].value = value;

                // 重新计算本项得分
                var totalScore = 0;
                for (var i = 0; i < subQuestions.length; i++) {
                    if (subQuestions[i].value === 1) {
                        totalScore += parseFloat(subQuestions[i].score || 0);
                    }
                }
                item._score = totalScore;

                var newList = [];
                for (var j = 0; j < list.length; j++) {
                    newList.push(list[j]);
                }

                this.setData({
                    answer_list: newList,
                });
            },
        },
    };
</script>

<style>
    .entry-page {
        min-height: 100vh;
        background: linear-gradient(180deg, #e8f0fe 0%, #f0f2f5 30%, #f5f7fa 100%);
        padding-bottom: 160rpx;
    }

    /* 加载中 */
    .loading-content {
        display: flex;
        justify-content: center;
        align-items: center;
        padding-top: 200rpx;
    }
    .loading-text {
        font-size: 28rpx;
        color: #999;
    }

    /* 题目列表 */
    .question-list {
        padding: 24rpx;
    }
    .question-item {
        background: #fff;
        border-radius: 20rpx;
        margin-bottom: 28rpx;
        overflow: hidden;
        box-shadow: 0 8rpx 24rpx rgba(22, 119, 255, 0.08);
        position: relative;
    }
    .question-item::before {
        content: '';
        position: absolute;
        left: 0;
        top: 0;
        bottom: 0;
        width: 8rpx;
        background: linear-gradient(180deg, #1677ff, #4096ff);
    }

    /* 题目标题 */
    .question-header {
        padding: 32rpx 32rpx;
        border-bottom: 1rpx solid #f5f5f5;
        display: flex;
        align-items: baseline;
        flex-wrap: wrap;
        background: linear-gradient(90deg, #f8faff 0%, #fff 60%);
    }
    .question-title {
        font-size: 30rpx;
        font-weight: 600;
        color: #1a1a1a;
        line-height: 1.5;
    }
    .question-index {
        font-size: 28rpx;
        color: #333;
    }
    .question-score {
        font-size: 26rpx;
        color: #1677ff;
        margin-left: 8rpx;
        font-weight: 500;
    }

    /* 子问题列表 */
    .sub-question-list {
        padding: 8rpx 32rpx 16rpx;
    }
    .sub-question {
        padding: 28rpx 0;
        border-bottom: 1rpx dashed #e8e8e8;
        position: relative;
    }
    .sub-question:last-child {
        border-bottom: none;
    }
    .sub-question-text {
        display: flex;
        flex-wrap: wrap;
        margin-bottom: 24rpx;
        line-height: 1.7;
    }
    .sub-index {
        font-size: 28rpx;
        color: #1677ff;
        font-weight: 500;
        margin-right: 8rpx;
    }
    .sub-content {
        font-size: 28rpx;
        color: #333;
        line-height: 1.7;
    }
    .sub-score {
        font-size: 24rpx;
        color: #fa8c16;
        margin-left: 8rpx;
        font-weight: 500;
    }

    /* 单选按钮组 */
    .radio-group {
        display: flex;
        align-items: center;
        padding-left: 0;
        background: #f9fafb;
        border-radius: 12rpx;
        padding: 12rpx 16rpx;
    }
    .radio-item {
        display: flex;
        align-items: center;
        margin-right: 80rpx;
        padding: 8rpx 16rpx;
        border-radius: 8rpx;
        transition: all 0.2s;
    }
    .radio-item:active {
        background: #e8f0fe;
    }
    .radio-circle {
        width: 40rpx;
        height: 40rpx;
        border: 2rpx solid #d0d5dd;
        border-radius: 50%;
        margin-right: 12rpx;
        position: relative;
        background: #fff;
        transition: all 0.2s;
    }
    .radio-circle.radio-checked {
        border-color: #1677ff;
        box-shadow: 0 0 0 4rpx rgba(22, 119, 255, 0.1);
    }
    .radio-circle.radio-checked::after {
        content: '';
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 22rpx;
        height: 22rpx;
        background: linear-gradient(135deg, #1677ff, #4096ff);
        border-radius: 50%;
    }
    .radio-label {
        font-size: 30rpx;
        color: #333;
        font-weight: 500;
    }

    /* 评分 */
    .qa-rating {
        display: flex;
        align-items: center;
        padding: 20rpx 32rpx;
        background: linear-gradient(90deg, #fafbff 0%, #fff 60%);
        border-top: 1rpx dashed #e8e8e8;
    }
    .qa-rating-label {
        font-size: 26rpx;
        color: #666;
        margin-right: 8rpx;
    }
    .qa-rating-stars {
        display: flex;
        align-items: center;
    }
    .qa-rating-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 4rpx 8rpx;
        transition: all 0.2s;
    }
    .qa-rating-thumb {
        font-size: 40rpx;
        color: #d9d9d9;
        filter: grayscale(100%);
        opacity: 0.5;
        transition: all 0.2s;
    }
    .qa-rating-thumb.active {
        color: #faad14;
        filter: grayscale(0%);
        opacity: 1;
        transform: scale(1.1);
    }
    .qa-rating-text {
        font-size: 22rpx;
        color: #999;
        margin-top: 2rpx;
    }
    .qa-rating-score {
        font-size: 24rpx;
        color: #faad14;
        margin-left: 12rpx;
        font-weight: 500;
    }

    /* 本项得分 */
    .question-total {
        padding: 24rpx 32rpx;
        text-align: right;
        background: linear-gradient(90deg, #fff 0%, #f8faff 100%);
        border-top: 1rpx solid #f0f0f0;
    }
    .total-text {
        font-size: 28rpx;
        color: #666;
    }
    .score-num {
        color: #1677ff;
        font-weight: 600;
        font-size: 32rpx;
    }

    /* 评价表单 */
    .eval-form {
        margin-bottom: 24rpx;
        overflow: hidden;
        position: relative;
    }
    .eval-form::before {
        content: '';
        position: absolute;
        left: 0;
        top: 0;
        bottom: 0;
        width: 8rpx;
        background: linear-gradient(180deg, #fa8c16, #ffc53d);
    }
    .eval-header {
        padding: 28rpx 32rpx;
        border-bottom: 1rpx solid #f0f0f0;
        background: linear-gradient(90deg, #fffbe6 0%, #fff 60%);
    }
    .eval-title {
        font-size: 30rpx;
        font-weight: 600;
        color: #1a1a1a;
    }
    .eval-body {
        padding: 24rpx 32rpx;
    }
    .eval-row {
        display: flex;
        align-items: flex-start;
        padding: 16rpx 0;
    }
    .eval-label {
        font-size: 28rpx;
        color: #666;
        width: 160rpx;
        flex-shrink: 0;
        line-height: 1.8;
        padding-top: 8rpx;
    }
    .eval-stars {
        display: flex;
        align-items: center;
    }
    .star-item {
        font-size: 48rpx;
        color: #e8e8e8;
        margin-right: 12rpx;
        transition: transform 0.15s;
    }
    .star-active {
        color: #faad14;
        transform: scale(1.1);
    }
    .star-text {
        font-size: 26rpx;
        color: #fa8c16;
        margin-left: 16rpx;
        line-height: 1.8;
        font-weight: 500;
    }
    .eval-textarea {
        flex: 1;
        font-size: 28rpx;
        color: #333;
        height: 200rpx;
        padding: 20rpx;
        background: #f9fafb;
        border: 1rpx solid #e8e8e8;
        border-radius: 12rpx;
        line-height: 1.6;
        transition: border-color 0.2s;
    }
    .eval-input {
        flex: 1;
        font-size: 28rpx;
        color: #333;
        height: 80rpx;
        padding: 0 20rpx;
        background: #f9fafb;
        border: 1rpx solid #e8e8e8;
        border-radius: 12rpx;
        transition: border-color 0.2s;
    }

    /* 空数据 */
    .no-data {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding-top: 200rpx;
    }
    .no-data-img {
        width: 200rpx;
        margin-bottom: 24rpx;
    }
    .no-data-text {
        font-size: 28rpx;
    }
    .member-list-title {
        font-size: 30rpx;
        font-weight: 600;
        color: #1a1a1a;
        padding: 24rpx 32rpx;
    }
</style>
