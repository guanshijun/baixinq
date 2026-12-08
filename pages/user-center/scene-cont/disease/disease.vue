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
        
		<!-- 疾病选择 -->
		<view class="disease-wrap">
			<text class="disease-label">疾病：</text>
			<picker class="disease-picker" mode="selector" :range="disease_list" range-key="name" :value="disease_index" @change="on_disease_change">
				<view class="disease-display">
					<text :class="['disease-text', disease_id ? '' : 'ph']">{{ disease_id ? disease_list[disease_index].name : '请选择疾病' }}</text>
					<text class="disease-arrow">▾</text>
				</view>
			</picker>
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
            <view v-if="data_list.length > 0" class="qa-list">

                <view v-if="member_name" class="member-list-title">{{ sname }}-{{ member_name }}</view>
                <view v-for="(item, qIdx) in data_list" :key="qIdx" class="qa-card">
                    <!-- 问题 -->
                    <view class="qa-section">
                        <view class="qa-label qa-label-q">问题</view>
                        <view class="qa-content">
                            <text class="qa-q-title">{{ item.title || item.name || '未命名题目' }}</text>
                            <text v-if="item.score || item.total_score" class="qa-q-score">（{{ item.score || item.total_score }}分）</text>
                        </view>
                    </view>

                    <!-- 答案 -->
                    <view class="qa-section qa-section-a">
                        <view class="qa-label qa-label-a">答案</view>
                        <view class="qa-content">
                            <view v-for="(sub, sIdx) in item.sub_questions || []" :key="sIdx" class="qa-sub-item">
                                <text class="qa-sub-text">{{ item.answer || sub.content || sub.title || '' }}</text>
                            </view>

                            <!-- 评分 -->
                            <view class="qa-rating">
                                <view class="qa-rating-label">评分：</view>
                                <view class="qa-rating-stars">
                                    <view v-for="n in 5" :key="n" class="qa-rating-item" @tap="rate_item" :data-qidx="qIdx" :data-value="n + 1">
                                        <text :class="['qa-rating-thumb', (item._rating || 0) >= n + 1 ? 'active' : '']">👍</text>
                                    </view>
                                </view>
                                <text class="qa-rating-score" v-if="item._rating">（{{ item._rating * 20 }}分）</text>
                            </view>
                        </view>
                    </view>

                    <!-- 得分 -->
                    <view class="qa-footer">
                        <text class="qa-footer-label">本项得分</text>
                        <text class="qa-footer-score">{{ item._score || 0 }}</text>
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
                sname: '',
                answers: {},
                eval_data: {
                    star: 0,
                    content: '',
                    user_name: '',
                },
                search_keyword: '',
                member_list: [],
                selected_member: null,
                disease_list: [],
                disease_index: 0,
                disease_id: '',
                disease_name: '',
                member_name: '',
                member_address: '',
                uid: '',
                member_id: '',
                mobile: '',
                member_type: '',
                userinfo: {},
            };
        },

        onLoad(options) {
            this.setData({
                common_static_url: app.globalData.get_static_url('common'),
            });
            if (options && options.scene_id) {
                this.setData({ params_id: options.scene_id, sname: options.sname });
            }
            this.load_disease_list();
            this.get_data();
        },

        methods: {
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
            // 加载疾病列表
            //pages/user-center/scene-cont/disease/disease?scene_id=9&sname=疾病知识树问答
            //pages/user-center/scene-cont/disease/disease?scene_id=100156&sname=4.疾病知识树问答

            load_disease_list() {
                uni.request({
                    url: app.globalData.get_request_url('list', 'Disease'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {

                        console.log('load_disease_list:', res.data);

                        if (res.data.data.code == 0) {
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
                            // 自动选择第一个疾病
                            var firstItem = list[0];
                            var initData = { disease_list: list };
                            if (firstItem) {
                                initData.disease_index = 0;
                                initData.disease_id = firstItem.id;
                                initData.disease_name = firstItem.name;
                            }
                            this.setData(initData);
                            // 不依赖 setData 回调，直接调用（setData 设值是同步的）
                            this.init();
                        } else {
                            uni.showToast({ title: res.data.msg || '疾病列表加载失败', icon: 'none' });
                        }
                    },
                    fail: () => {
                        uni.showToast({ title: '网络错误', icon: 'none' });
                    }
                });
            },

            // 选择疾病
            on_disease_change(e) {
                var idx = e.detail.value;
                var item = this.disease_list[idx];

                if (!item) return;
                // 先清空旧数据，再加载新分类
                this.setData({
                    disease_index: idx,
                    disease_id: item.id,
                    disease_name: item.name,
                    data_list: [],
                    load_status: 0,
                });
                this.init();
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
                console.log('=== init() 调用 ===');
                console.log('params_id:', this.params_id);
                console.log('disease_id:', this.disease_id);
                if (!this.disease_id) {
                    uni.showToast({ title: '请选择疾病', icon: 'none' });
                    return;
                }

                uni.request({
                    url: app.globalData.get_request_url('questionAll', 'scenever'),
                    method: 'POST',
                    data: { id: this.params_id ,disease_id: this.disease_id},
                    dataType: 'json',
                    success: (res) => {
                        console.log('=== questionAll 返回 ===');
                        console.log('code:', res.data.code);
                        console.log('msg:', res.data.msg);
                        console.log('data:', JSON.stringify(res.data.data).substring(0, 200));

                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            var list = this.parse_list(payload);
                            
                            // 深拷贝 + 初始化得分，确保 Vue 2 能正确追踪响应式
                            var newList = list.map(function(item) {
                                var copy = JSON.parse(JSON.stringify(item));
                                copy._rating = 1;
                                copy._score = 20;
                                return copy;
                            });
                            console.log('=== setData 前 newList.length:', newList.length, '===');
                            this.setData({
                                data_list: newList,
                                load_status: 1,
                            });
                            console.log('=== setData 后 data_list:', this.data_list.length, 'load_status:', this.load_status, '===');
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

            // 评分
            rate_item(e) {
                var qIdx = e.currentTarget.dataset.qidx;
                var value = e.currentTarget.dataset.value;
                var list = this.data_list;
                var item = list[qIdx];
                if (!item) return;
                // 如果点击当前已评分相同的值，则取消评分
                item._rating = item._rating === value ? 0 : value;
                item._score = item._rating * 20;
                var newList = [];
                for (var j = 0; j < list.length; j++) {
                    newList.push(list[j]);
                }
                this.setData({ data_list: newList });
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
                        rating: item._rating || 0,
                        details: subResults,
                    });
                }

                totalScore /= this.data_list.length;
                
				// 提交评价
				var eval_data = this.eval_data;
                // 获取当前登录用户的微信数据
                var user_info = app.globalData.get_user_cache_info() || {};
                
                
                
                
                var uid = user_info.id || user_info.uid || '';


                console.log('userinfo:', this.userinfo);

                // 提交到 API MemberAnswer/Save
                var postData = {
                    score          : totalScore,
                    answer         : resultList,
                    content        : eval_data.content,
                    member_name    : this.member_name,
                    member_address : this.member_address,
                    uid            : this.uid,
                    member_id      : this.member_id,
                    mobile         : this.mobile,
                    scene_id       : this.params_id,
                    disease_id     : this.disease_id,
                    disease        : this.disease_name,
                    scene_type     : 2,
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

    /* 疾病选择 */
    .disease-wrap {
        display: flex;
        align-items: center;
        padding: 16rpx 24rpx;
        background: #fff;
        border-bottom: 1rpx solid #f0f0f0;
    }
    .disease-label {
        font-size: 28rpx;
        color: #333;
        margin-right: 16rpx;
        flex-shrink: 0;
    }
    .disease-picker {
        flex: 1;
    }
    .disease-display {
        display: flex;
        align-items: center;
        justify-content: space-between;
        height: 72rpx;
        padding: 0 24rpx;
        background: #f5f7fa;
        border-radius: 36rpx;
    }
    .disease-text {
        font-size: 28rpx;
        color: #333;
    }
    .disease-text.ph {
        color: #999;
    }
    .disease-arrow {
        font-size: 24rpx;
        color: #999;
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

    /* Q&A 卡片列表 */
    .qa-list {
        padding: 24rpx;
    }
    .qa-card {
        background: #fff;
        border-radius: 20rpx;
        margin-bottom: 28rpx;
        overflow: hidden;
        box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.06);
        border: 1rpx solid #f0f0f0;
    }

    /* Q&A section */
    .qa-section {
        display: flex;
        padding: 28rpx 28rpx 20rpx;
    }
    .qa-section-a {
        border-top: 1rpx dashed #e8e8e8;
        padding-top: 24rpx;
    }
    .qa-label {
        flex-shrink: 0;
        width: 80rpx;
        font-size: 26rpx;
        font-weight: 600;
        line-height: 1.6;
        padding: 4rpx 12rpx;
        border-radius: 8rpx;
        text-align: center;
        height: fit-content;
    }
    .qa-label-q {
        background: #fff1f0;
        color: #cf1322;
        border: 1rpx solid #ffa39e;
    }
    .qa-label-a {
        background: #e6f7ff;
        color: #0958d9;
        border: 1rpx solid #91d5ff;
    }
    .qa-content {
        flex: 1;
        min-width: 0;
    }

    /* 问题内容 */
    .qa-q-title {
        font-size: 30rpx;
        font-weight: 600;
        color: #1a1a1a;
        line-height: 1.6;
        display: block;
    }
    .qa-q-score {
        font-size: 24rpx;
        color: #fa8c16;
        margin-left: 8rpx;
        font-weight: 500;
    }

    /* 答案子项 */
    .qa-sub-item {
        padding: 16rpx 0;
    }
    .qa-sub-text {
        font-size: 28rpx;
        color: #333;
        line-height: 1.6;
        display: block;
        margin-bottom: 12rpx;
    }

    /* 评分 */
    .qa-rating {
        display: flex;
        align-items: center;
        padding: 16rpx 0 8rpx;
        border-top: 1rpx dashed #f0f0f0;
        margin-top: 8rpx;
    }
    .qa-rating-label {
        font-size: 26rpx;
        color: #666;
        margin-right: 12rpx;
        flex-shrink: 0;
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

    /* 得分栏 */
    .qa-footer {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        padding: 20rpx 28rpx;
        background: #fafafa;
        border-top: 1rpx solid #f0f0f0;
    }
    .qa-footer-label {
        font-size: 26rpx;
        color: #666;
        margin-right: 12rpx;
    }
    .qa-footer-score {
        font-size: 34rpx;
        font-weight: 600;
        color: #1677ff;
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
