<template>
    <view class="entry-page">
        <!-- 加载中 -->

		<!-- 搜索人名 -->
		<view class="search-wrap">
			<view class="search-box">
				<text class="search-icon">🔍</text>
				<input class="search-input" v-model="search_keyword" placeholder="请输入姓名搜索" confirm-type="search" @confirm="search_member" @input="on_input_search" />
				<view v-if="search_keyword" class="search-clear" @tap="clear_search">✕</view>
			</view>
			<view class="search-btn" @tap="search_member">搜索</view>

            
		</view>

		<!-- 场景类型选择 -->
		<view class="scene-type-wrap">
			<view :class="['scene-type-item', scene_type === 'real' ? 'active' : '']" @tap="select_scene_type" data-type="real">
				<text class="scene-type-text">真实场景</text>
			</view>
			<view :class="['scene-type-item', scene_type === 'mock' ? 'active' : '']" @tap="select_scene_type" data-type="mock">
				<text class="scene-type-text">模拟场景</text>
			</view>
		</view>

		<!-- 搜索结果 -->
		<view v-if="member_list.length > 0 && search_keyword" class="member-list">
            
			<view v-for="(member, idx) in member_list" :key="idx" class="member-item" @tap="select_member" :data-member="member">
				<!-- <view class="member-avatar">
					<text>{{ (member.name || member.user_name || '?').charAt(0) }} 1111</text>
				</view> -->
				<view class="member-info" style="display: flex;">
					<text class="member-name">{{ member.area }}</text>
					<text class="member-name">{{ member.store }}</text>
					<text class="member-name">{{ member.name || member.user_name || '--' }}</text>
					<text class="member-dept">{{ member.dept_name || member.department || member.phone || '' }}</text>
				</view>
				<view class="member-select">选择</view>
			</view>
		</view> 


        <view v-if="load_status == 0" class="loading-content">
            <text class="loading-text">加载中...</text>
        </view>

        <!-- 数据列表 -->
        <block v-else>
            <view v-if="data_list.length > 0" class="question-list">

                <view v-if="member_name" class="member-list-title">{{ sname }}-{{ member_name }}</view>
                <view v-for="(item, qIdx) in data_list" :key="qIdx" class="question-item bg-white border-radius-main">
                    <!-- 题目标题 -->
                    <view class="question-header">
						<text v-if="item.numbers" class="question-title">{{ item.numbers }} . {{ item.group_title }}  </text>
                        <text class="question-index"> {{ item.title || item.name || '未命名题目' }}</text>
                        <text class="question-score">({{ item.score || item.total_score || 0 }}分)</text>
                    </view>

                    <!-- 子问题列表 -->
                    <view class="sub-question-list">
                        <view v-for="(sub, sIdx) in item.sub_questions || []" :key="sIdx" class="sub-question">
                            <!-- <view class="sub-question-text">
                                <text class="sub-index">{{ get_sub_index(sIdx) }}</text>
                                <text class="sub-content">{{ sub.content || sub.title || sub.name || sub.question || sub.text || '' }}</text>
                                <text class="sub-score">({{ sub.score || sub.value || 0 }}分)</text>
                            </view> -->

                            <!-- 单选按钮组 -->
                            <view class="radio-group">
                                <view class="radio-item" @tap="select_option" :data-qidx="qIdx" :data-sidx="sIdx" :data-value="1">
                                    <view :class="['radio-circle', get_radio_class(qIdx, sIdx, 1)]"></view>
                                    <text class="radio-label">是</text>
                                </view>
                                <view class="radio-item" @tap="select_option" :data-qidx="qIdx" :data-sidx="sIdx" :data-value="0">
                                    <view :class="['radio-circle', get_radio_class(qIdx, sIdx, 0)]"></view>
                                    <text class="radio-label">否</text>
                                </view>
                            </view>
                        </view>
                    </view>

                    <!-- 本项得分 -->
                    <view class="question-total">
                        <text class="total-text">本项得分: </text>
                        <text class="score-num">{{ item._score || 0 }}</text>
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

            <!-- 提交按钮 -->
            <view v-if="data_list.length > 0" class="submit-bar">
                <view class="submit-btn" @tap="submit_answer">提交</view>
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
                common_static_url: '',
                params_id: '',
                answers: {}, // 存储答案: { "qIdx_sIdx": value }
                eval_data: {
                    star: 0,
                    content: '',
                    user_name: '',
                },
                search_keyword: '',
                member_list: [],
                selected_member: null,
                scene_type: 'real', // real=真实场景 mock=模拟场景
            };
        },

        onLoad(options) {
            this.setData({
                common_static_url: app.globalData.get_static_url('common'),
            });
            if (options && options.scene_id) {
                this.setData({ params_id: options.scene_id, sname: options.sname });
            }
            this.init();
            this.get_data();
        },

        methods: {
            // 切换场景类型
            select_scene_type(e) {
                var type = e.currentTarget.dataset.type;
                if (this.scene_type === type) return;
                this.setData({ scene_type: type });
            },

            // 键盘输入防抖搜索
            on_input_search(e) {
                if (this._search_timer) {
                    clearTimeout(this._search_timer);
                }
                this._search_timer = setTimeout(() => {
                    this.search_member();
                }, 500);
            },

            // 搜索会员
            search_member() {
                var keyword = this.search_keyword.trim();
                if (!keyword) {
                    this.setData({ member_list: [] });
                    return;
                }
                uni.showLoading({ title: '搜索中...' });
                uni.request({
                    url: app.globalData.get_request_url('list', 'member'),
                    method: 'POST',
                    data: {
                        name: keyword,
                    },
                    dataType: 'json',
                    success: (res) => {
                        console.log('/member/list 搜索响应:', JSON.stringify(res.data));
                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            var list = [];
                            if (Array.isArray(payload)) {
                                list = payload;
                            } else if (Array.isArray(payload.list)) {
                                list = payload.list;
                            } else if (Array.isArray(payload.rows)) {
                                list = payload.rows;
                            } else if (Array.isArray(payload.data)) {
                                list = payload.data;
                            }
                            this.setData({ member_list: list });
                        } else {
                            uni.showToast({ title: res.data.msg || '搜索失败', icon: 'none' });
                        }
                    },
                    fail: () => {
                        uni.showToast({ title: '网络错误', icon: 'none' });
                    },
                    complete: () => {
                        uni.hideLoading();
                    }
                });
            },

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

            // 清空搜索
            clear_search() {
                this.setData({
                    search_keyword: '',
                    member_list: [],
                    selected_member: null,
                });
            },

            // 选择成员
            select_member(e) {
                var member = e.currentTarget.dataset.member;

				console.log(member);


                this.setData({
                    member_address  : member.area + '_' + member.store,
                    uid             : member.uid,
                    member_id       : member.id,
                    mobile          : member.mobile,
                    member_type     : member.type,
                    member_name     : member.name,
                    'eval_data.user_name': member.name || member.user_name || '',
                    member_list : [],
                    search_keyword: '',
                });
                uni.showToast({ title: '已选择: ' + (member.name || member.user_name || ''), icon: 'success' });
				
            },

            init() {

				//console.log(this.params_id);
                uni.request({
                    url: app.globalData.get_request_url('questionAll', 'scenever'),
                    method: 'POST',
                    data: {
                        id: this.params_id,
                    },
                    dataType: 'json',
                    success: (res) => {
                        console.log('/scenever/questionAll 完整响应:', JSON.stringify(res.data));
                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            var list = this.parse_list(payload);
                            console.log('/scenever/questionAll 解析后列表:', list);
                            // 初始化得分
                            list = list.map(function(item) {
                                item._score = 0;
                                return item;
                            });
                            var newList = [];
                            for (var i = 0; i < list.length; i++) {
                                newList.push(list[i]);
                            }
                            this.setData({
                                data_list: newList,
                                load_status: 1,
                            });
                        } else {
                            this.setData({ load_status: 1 });
                            app.globalData.showToast(res.data.msg || '获取数据失败');
                        }
                    },
                    fail: (err) => {
                        console.log('/scenever/questionAll 请求失败:', err);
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

                var answers = this.answers;
                answers[qIdx + '_' + sIdx] = value;

                // 更新得分
                var list = this.data_list;
                var item = list[qIdx];
                var subQuestions = item.sub_questions || item.children || item.items || [];
                var subItem = subQuestions[sIdx];
                var subScore = parseFloat(subItem.score || 0);

                // 重新计算本项得分
                var totalScore = 0;
                for (var i = 0; i < subQuestions.length; i++) {
                    var key = qIdx + '_' + i;
                    if (answers[key] === 1) {
                        totalScore += parseFloat(subQuestions[i].score || 0);
                    }
                }
                item._score = totalScore;

                var newList = [];
                for (var j = 0; j < list.length; j++) {
                    newList.push(list[j]);
                }

                this.setData({
                    answers: answers,
                    data_list: newList,
                });
            },

            get_data() {
                uni.request({
                    url: app.globalData.get_request_url('center', 'user'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        console.log('get_data:', res.data.data.level);
                        var userinfo =res.data.data.level;

                        if(!userinfo.username){
                            uni.showToast({ title: '审核人姓名不能为空', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }
                        if(!userinfo.mobile){
                            uni.showToast({ title: '请先绑定手机号', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }
                        if(!userinfo.store){
                            uni.showToast({ title: '请先绑定店铺', icon: 'none' });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 1000);
                            return false;
                        }


                        this.setData({
                            userinfo: userinfo,
                        });


                    },
                });
            },

            // 提交答案
            submit_answer() {

                

				// 检查是否选择了成员
				if (!this.member_name) {
					uni.showToast({ title: '请搜索并选择店员', icon: 'none' });
					return;
				}
                

                
                var totalScore = 0;
                var resultList = [];
                var answers = this.answers;

                for (var i = 0; i < this.data_list.length; i++) {
                    var item = this.data_list[i];
                    var subQuestions = item.sub_questions || item.children || item.items || [];
                    var subResults = [];

                    for (var j = 0; j < subQuestions.length; j++) {
                        var key = i + '_' + j;
                        var value = answers[key] != null ? answers[key] : 0;
                        var subScore = value === 1 ? parseFloat(subQuestions[j].score || 0) : 0;
                        subResults.push({
                            index: j,
                            value: value,
                            score: subScore,
                        });
                    }

                    totalScore += item._score || 0;
                    resultList.push({
                        id: item.id,
                        score: item._score || 0,
                        details: subResults,
                    });
                }
                
				// 提交评价
				var eval_data = this.eval_data;
                // 获取当前登录用户的微信数据
                var user_info = app.globalData.get_user_cache_info() || {};
                
                
                
				
				
				
                
                var uid = user_info.id || user_info.uid || '';


                // 提交到 API MemberAnswer/Save
                var postData = {

                    score: totalScore,
                    answer: resultList,
                    content: eval_data.content,
                    member_name: this.member_name,
                    member_address: this.member_address,
                    uid      : this.uid,
                    member_id: this.member_id,
                    mobile   : this.mobile,
                    scene_id : this.params_id,
                    scene_type: this.scene_type === 'real' ? 1 : 0,
                    
                    audit: this.userinfo.area + '_'+ this.userinfo.store + '_' + this.userinfo.username,
                };

                
                



                uni.request({
                    url     : app.globalData.get_request_url('Save', 'MemberAnswer'),
                    method  : 'POST',
                    data    : postData,
                    dataType: 'json',
                    success : (res) => {

                        //console.log('MemberAnswer/Save 响应:', JSON.stringify(res.data));
                        if (res.data.code == 0) {
                            uni.showModal({
                                title  : '提交成功',
                                content: '总得分: ' + totalScore.toFixed(1) + ' 分',
                                showCancel: false,
                                success: () => {
                                    uni.navigateBack();
                                },
                            });
                        } else {
                            uni.showToast({ title: res.data.msg || '提交失败', icon: 'none' });
                        }
                    },
                    fail: () => {
                        uni.showToast({ title: '网络错误，提交失败', icon: 'none' });
                    }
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

    /* 搜索框 */
    .search-wrap {
        display: flex;
        align-items: center;
        padding: 20rpx 24rpx;
        background: #fff;
        box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.04);
    }
    .search-box {
        flex: 1;
        display: flex;
        align-items: center;
        background: #f5f7fa;
        border-radius: 36rpx;
        padding: 0 24rpx;
        height: 72rpx;
    }
    .search-icon {
        font-size: 30rpx;
        margin-right: 12rpx;
    }
    .search-input {
        flex: 1;
        font-size: 28rpx;
        color: #333;
        height: 72rpx;
        line-height: 72rpx;
    }
    .search-clear {
        font-size: 28rpx;
        color: #999;
        padding: 8rpx;
    }
    .search-btn {
        margin-left: 16rpx;
        padding: 0 28rpx;
        height: 72rpx;
        line-height: 72rpx;
        background: linear-gradient(135deg, #1677ff, #4096ff);
        color: #fff;
        font-size: 28rpx;
        border-radius: 36rpx;
        box-shadow: 0 4rpx 12rpx rgba(22, 119, 255, 0.25);
    }

    /* 场景类型选择 */
    .scene-type-wrap {
        display: flex;
        padding: 20rpx 24rpx;
        gap: 20rpx;
    }
    .scene-type-item {
        flex: 1;
        text-align: center;
        padding: 20rpx 0;
        border-radius: 16rpx;
        background: #fff;
        border: 2rpx solid #e8e8e8;
        transition: all 0.2s;
    }
    .scene-type-item.active {
        background: linear-gradient(135deg, #1677ff, #4096ff);
        border-color: #1677ff;
        box-shadow: 0 4rpx 12rpx rgba(22, 119, 255, 0.25);
    }
    .scene-type-text {
        font-size: 28rpx;
        font-weight: 500;
        color: #666;
    }
    .scene-type-item.active .scene-type-text {
        color: #fff;
    }

    /* 成员列表 */
    .member-list {
        
        background: #fff;
        border-bottom: 1rpx solid #f0f0f0;
    }
    .member-item {
        display: flex;
        align-items: center;
        padding: 20rpx 24rpx;
        border-bottom: 1rpx solid #f5f5f5;
    }
    .member-item:last-child {
        border-bottom: none;
    }
    .member-avatar {
        width: 72rpx;
        height: 72rpx;
        border-radius: 50%;
        background: linear-gradient(135deg, #1677ff, #4096ff);
        color: #fff;
        font-size: 32rpx;
        font-weight: 500;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 20rpx;
    }
    .member-info {
        flex: 1;
    }
    .member-name {
		margin-left: 12rpx;
        display: block;
        font-size: 30rpx;
        color: #333;
        font-weight: 500;
        margin-bottom: 6rpx;
    }
    .member-dept {
        display: block;
        font-size: 24rpx;
        color: #999;
    }
    .member-select {
        font-size: 26rpx;
        color: #1677ff;
        padding: 8rpx 20rpx;
        border: 1rpx solid #1677ff;
        border-radius: 24rpx;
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

    /* 提交按钮 */
    .submit-bar {
        position: fixed;
        left: 0;
        bottom: 0;
        width: 100%;
        padding: 20rpx 32rpx;
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-top: 1rpx solid #f0f0f0;
        padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
        box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.05);
    }
    .submit-btn {
        width: 60%;
        margin: 0 auto;
        display: flex;
        align-items: center;
        justify-content: center;
        height: 92rpx;
        line-height: 92rpx;
        text-align: center;
        color: #fff;
        font-size: 32rpx;
        font-weight: 500;
        border-radius: 46rpx;
        background: linear-gradient(135deg, #1677ff 0%, #4096ff 100%);
        box-shadow: 0 8rpx 24rpx rgba(22, 119, 255, 0.3);
        transition: all 0.2s;
    }
    .submit-btn:active {
        transform: scale(0.98);
        box-shadow: 0 4rpx 12rpx rgba(22, 119, 255, 0.3);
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
