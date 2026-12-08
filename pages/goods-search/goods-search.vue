<template>
    <view :class="theme_view">
        <view class="bg-white">
            <!-- 顶部红色背景区域：标题 + 搜索 + Tab -->
            <view class="goods-search-header">
                <!-- 标题行 -->
                <view class="search-header-title">
                    <text class="title-text">{{ category_name }}</text>
                    <view class="back-btn cp" @tap="page_back_event">
                        <text>返回</text>
                        <uni-icons type="right" size="14" color="#fff"></uni-icons>
                    </view>
                </view>
                <!-- 搜索框（移植自 entry.vue，搜索店员） -->
                <view class="search-header-bar padding-bottom-sm">
                    <view class="search-wrap">
                        <view class="search-box">
                            <text class="search-icon">🔍</text>
                            <input class="search-input" :value="member_keyword"
                                placeholder="请输入姓名搜索店员"
                                confirm-type="search"
                                @input="member_search_input_event"
                                @confirm="member_search_confirm_event" />
                            <view v-if="member_keyword" class="search-clear" @tap="member_search_clear_event">✕</view>
                        </view>
                        <!-- <view class="search-btn" @tap="member_search_confirm_event">搜索</view> -->
                    </view>
                </view>
                <!-- 店员搜索结果 -->
                <view v-if="member_list.length > 0" class="member-list">
                    <view v-for="(member, mIdx) in member_list" :key="mIdx" class="member-item" @tap="member_select_event" :data-member="member">
                        <view class="member-info"   >
                            <text class="member-name">{{ member.name || member.user_name || '--' }}</text>
                            <text class="member-dept">{{ member.area }} {{ member.store }}</text>
                        </view>
                        <view class="member-select">选择</view>
                    </view>
                </view>

                <view v-if="selected_member.name"  class="search-header-tabs" style='color: #fff;'>   {{ selected_member.name  ||  '' }}</view>
                <!-- 学习/练习/拿药训练 Tab -->
                <view class="search-header-tabs">
                    <view class="tab-item-wrap flex-row">
                        <view v-for="(tab, tabIndex) in practice_tab_list" :key="tabIndex"
                            :class="'tab-item tc ' + (practice_tab == tabIndex ? 'tab-active' : '')"
                            :data-index="tabIndex" @tap="practice_tab_event">
                            {{ tab.name }}
                        </view>
                    </view>
                </view>
            </view>

            <!-- 筛选/视图切换按钮行 -->
            <view class="nav-sort oh pr padding-sm" v-if="practice_tab == 0">
                <image class="screening-submit pa cp" :src="common_static_url+'search-submit-icon.png'" mode="aspectFill" @tap="popup_form_event_show"></image>
                <image class="show-type-submit pa cp" :src="common_static_url+'show-'+(data_show_type_value == 0 ? 'list' : 'grid')+'-icon.png'" mode="aspectFill" @tap="data_show_type_event"></image>
            </view>
            
        </view>

        <!-- 商品练习界面 -->
        <block v-if="practice_tab == 1">
            <view class="practice-page">
                <!-- 积分卡片 -->
                <view class="practice-score-card">
                    <view class="practice-score-title">我的积分</view>
                    <view class="practice-score-row">
                        <view class="practice-score-item">
                            <text class="practice-score-label">累计</text>
                            <text class="practice-score-value">{{ points || '' }}分</text>
                            
                        </view>
                        <view class="practice-score-divider"></view>
                        <view class="practice-score-item">
                            <text class="practice-score-value">{{ month }}</text>
                            <text class="practice-score-label">月</text>
                        </view>
                    </view>
                    <view class="practice-score-tip">提示：答对+5分 答错-2分</view>
                </view>

                <!-- 题目卡片 -->
                <view class="practice-question-card" v-if="practice_question">
                    <view class="practice-question-title">{{ practice_question.title }}</view>
                    <view class="practice-options">
                        <view v-for="(opt, optIndex) in practice_question.options" :key="optIndex"
                            :class="'practice-option-item ' + (practice_selected_option == optIndex ? 'practice-option-selected' : '') + (practice_answered && opt.is_correct ? ' practice-option-correct' : '') + (practice_answered && practice_selected_option == optIndex && !opt.is_correct ? ' practice-option-wrong' : '')"
                            :data-index="optIndex" @tap="practice_select_option">
                            <view class="practice-option-label">{{ opt.label }}</view>
                            <view class="practice-option-text">{{ opt.text }}</view>
                        </view>
                    </view>
                    <view class="practice-next-row">
                        <!-- 未确认时显示"确认选择"，确认后显示"下一题" -->
                        <button v-if="!practice_confirmed" class="practice-next-btn practice-confirm-btn" :disabled="practice_selected_option == -1" @tap="practice_confirm_select">确认选择</button>
                        <button v-else class="practice-next-btn" @tap="practice_next_question">下一题</button>
                    </view>
                </view>

                <!-- 加载中 -->
                <view v-else class="practice-loading tc padding-top-lg">
                    <text>加载中...</text>
                </view>
            </view>
        </block>

        <!-- 拿药训练界面 -->
        <block v-else-if="practice_tab == 2">
            <view class="training-page">
                <!-- 未开始训练时：平均分卡片 + 开始按钮 -->
                <block v-if="!training_started">
                    <view class="training-score-card">
                        <view class="training-card-header">
                            <text class="training-card-title">我的历史平均分</text>
                            <text class="training-rank-link cp">排行榜</text>
                        </view>
                        <view class="training-score-circle">
                            <text class="training-score-num">{{ training_avg_score }}</text>
                        </view>
                        <view class="training-rank-info">
                            <view class="training-rank-item">在门店排名: 第 <text class="training-rank-num">{{ training_store_rank }}</text> 名</view>
                            <view class="training-rank-item">在企业排名: 第 <text class="training-rank-num">{{ training_enterprise_rank }}</text> 名</view>
                        </view>
                    </view>
                    <view class="training-tip-text">拿药训练题目数量为 <text class="training-tip-num">{{ training_list.length }}</text> 题，点击按钮开始拿药训练</view>
                    <view class="training-start-btn cp" @tap="training_start">
                        <text class="training-start-text">开始训练</text>
                    </view>
                </block>

                <!-- 已开始训练：计时 + 药品列表 + 提交 -->
                <block v-else>
                    <!-- 计时条 -->
                    <view class="training-timer-bar">
                        <view class="training-timer-num">{{ training_seconds_formatted }}</view>
                        <view class="training-timer-btns">
                            <view v-if="!training_submitted" class="training-timer-btn cp" @tap="training_toggle_pause({ training })">{{ training_paused ? '继续' : '暂停' }}</view>
                            <view v-if="!training_submitted" class="training-timer-btn cp" @tap="training_stop">停止</view>
                        </view>
                    </view>

                    <!-- 已提交：成绩结果 -->
                    <view v-if="training_submitted" class="training-result-card">
                        <view class="training-result-title">训练完成</view>
                        <view class="training-result-score">得分 <text class="training-result-num">{{ count }}分</text></view>
                        <view class="training-result-btn cp" @tap="training_restart">再练一次</view>
                    </view>

                    <!-- 药品列表 -->
                    <block v-else>
                        <scroll-view :scroll-y="true" class="training-scroll" scroll-with-animation>
                            <view class="training-drug-list">
                                <view v-for="(item, index) in training_list" :key="index" @tap="training_training(item)"
                                    :class="'training-drug-item ' + (training_picked[item.id] ? 'training-drug-picked' : '')">
                                    <view class="training-drug-info">
                                        <view class="training-drug-name">药品名称：{{ item.title }}</view>
                                        <view class="training-drug-factory">厂家名称：{{ item.produce_company }}</view>
                                        <view class="training-drug-spec">规格：{{ item.spec_desc }} </view>
                                        <view v-if="item.training" class="training-drug-score">成绩：{{ item.training.like_count  || 0 }}分</view>
                                    </view>
                                    <view :class="'training-drug-cart cp ' + (training_picked[item.id] ? 'training-drug-cart-active' : '')"
                                        :data-index="index" @tap="training_pick_item">
                                        <text class="training-drug-cart-icon">+</text>
                                    </view>
                                </view>
                            </view>
                            <view style="height: 160rpx;"></view>
                        </scroll-view>
                        <!-- 提交成绩 -->
                        <view class="training-submit-bar">
                            <view class="training-picked-tip">已选 <text class="training-picked-num">{{ count }}</text> 题</view>
                            <view class="training-submit-btn cp" @tap="training_submit">提交成绩</view>
                        </view>
                    </block>
                </block>
            </view>
        </block>

        <!-- 列表 -->
        <block v-else>
        <scroll-view :scroll-y="true" class="scroll-box" @scrolltolower="scroll_lower" lower-threshold="60">
            <view v-if="data_list.length > 0" class="padding-horizontal-main padding-top-main oh">
                <component-goods-list :propData="{style_type: (data_show_type_value) == 0 ? 1 : 0, goods_list: data_list, random: random_value}" :propLabel="plugins_label_data" :propCurrencySymbol="currency_symbol"
                    :propIsCartParaCurve="true" :propPriceField="''" :propOpenCart="false"></component-goods-list>
            </view>
            <view v-else>
                <!-- 提示信息 -->
                <component-no-data :propStatus="data_list_loding_status" :propMsg="data_list_loding_msg"></component-no-data>
            </view>

            <!-- 结尾 -->
            <component-bottom-line :propStatus="data_bottom_line_status"></component-bottom-line>
        </scroll-view>
        </block>

        <!-- 筛选条件 popup -->
        <component-popup :propShow="is_show_popup_form" propPosition="left" @onclose="popup_form_event_close">
            <form @submit="form_submit_event" class="popup-form oh">
                <view class="search-map padding-main bg-base">
                    <view class="padding-main border-radius-main bg-white">
                        <view class="map-item map-base br-b">
                            <text>{{$t('goods-search.goods-search.j8o278')}}</text>
                            <text class="cr-main"> {{data_total}} </text>
                            <text>{{$t('goods-search.goods-search.t9nikq')}}</text>
                            <text class="fr cr-red cp" @tap="map_remove_event">{{$t('common.clear')}}</text>
                        </view>
                        <!-- 搜索关键字 -->
                        <input type="text" confirm-type="search" :placeholder="$t('customview.customview.726k7y')" name="wd" :value="(post_data.wd || '')" class="map-keywords wh-auto round bg-base margin-top-lg"
                            placeholder-class="cr-grey">
                    </view>

                    <!-- 品牌 -->
                    <view v-if="((search_map_list.brand_list || null) != null && search_map_list.brand_list.length > 0) || ((search_map_info.brand || null) != null)"
                        class="map-item padding-horizontal-main padding-top-main border-radius-main bg-white spacing-mt">
                        <view class="map-nav br-b pr">
                            <text>{{$t('goods-search.goods-search.6n8316')}}</text>
                            <text class="arrow-bottom pa cr-grey cp" v-if="search_map_list.brand_list.length > 3" @tap="more_event" data-value="brand_list">{{$t('common.more')}}</text>
                        </view>
                        <view v-if="(search_map_info.brand || null) != null && (params.brand || null) != null" class="map-content brand-info oh margin-top-lg">
                            <image v-if="(search_map_info.brand.logo || null) != null" :src="search_map_info.brand.logo" mode="aspectFit" class="fl"></image>
                            <view v-else class="info-logo-empty tc fl">{{search_map_info.brand.name}}</view>
                            <view class="info-right fr">
                                <view v-if="(search_map_info.brand.logo || null) != null" class="info-name">{{search_map_info.brand.name}}</view>
                                <view v-if="(search_map_info.brand.describe || null) != null" class="info-desc multi-text cr-grey">{{search_map_info.brand.describe}}</view>
                            </view>
                        </view>
                        <view v-else class="map-content map-images-text-item map-brand-container oh margin-top-lg" :style="'height:' + map_fields_list.brand_list.height + ';'">
                            <block v-for="(item, index) in search_map_list.brand_list" :key="index">
                                <view :class="'item fl cr-base radius cp single-text tc '+  (index > 0 ? 'margin-left-sm ' : '') + (item.active == 1 ? 'cr-main br-main' : '')" @tap="map_item_event" :data-index="index"
                                    data-field="brand_list">
                                    <image v-if="(item.logo || null) != null" :src="item.logo" mode="aspectFit"></image>
                                    <text v-else>{{item.name}}</text>
                                </view>
                            </block>
                        </view>
                    </view>

                    <!-- 分类 -->
                    <view v-if="(search_map_list.category_list || null) != null && search_map_list.category_list.length > 0"
                        class="map-item padding-horizontal-main padding-top-main border-radius-main bg-white spacing-mt">
                        <view class="map-nav pr br-b">
                            <text>{{$t('common.category')}}</text>
                            <text class="arrow-bottom pa cr-grey cp" v-if="search_map_list.category_list.length > 3" @tap="more_event" data-value="category_list">{{$t('common.more')}}</text>
                        </view>
                        <view class="map-content map-text-item map-category-container oh margin-top-lg" :style="'height:' + map_fields_list.category_list.height + ';'">
                            <block v-for="(item, index) in search_map_list.category_list" :key="index">
                                <view :class="'item fl cr-base radius cp margin-right-sm ' + (item.active == 1 ? 'cr-main br-main' : '')" @tap="map_item_event" :data-index="index" data-field="category_list">
                                    {{item.name}}</view>
                            </block>
                        </view>
                    </view>

                    <!-- 价格 -->
                    <view v-if="(search_map_list.screening_price_list || null) != null && search_map_list.screening_price_list.length > 0"
                        class="map-item padding-horizontal-main padding-top-main border-radius-main bg-white spacing-mt">
                        <view class="map-nav br-b pr">
                            <text>{{$t('goods-category.goods-category.g2u3lf')}}</text>
                            <text class="arrow-bottom pa cr-grey cp" v-if="search_map_list.screening_price_list.length > 3" @tap="more_event" data-value="screening_price_list">{{$t('common.more')}}</text>
                        </view>
                        <view class="map-content map-text-item screening-price-container oh margin-top-lg" :style="'height:' + map_fields_list.screening_price_list.height + ';'">
                            <block v-for="(item, index) in search_map_list.screening_price_list" :key="index">
                                <view :class="'item fl cr-base radius cp margin-right-sm ' + (item.active == 1 ? 'cr-main br-main' : '')" @tap="map_item_event" :data-index="index" data-field="screening_price_list">
                                    {{item.name}}</view>
                            </block>
                        </view>
                    </view>

                    <!-- 属性 -->
                    <view v-if="(search_map_list.goods_params_list || null) != null && search_map_list.goods_params_list.length > 0"
                        class="map-item padding-horizontal-main padding-top-main border-radius-main bg-white spacing-mt">
                        <view class="map-nav br-b pr">
                            <text>{{$t('goods-search.goods-search.v6e5b7')}}</text>
                            <text class="arrow-bottom pa cr-grey cp" v-if="search_map_list.goods_params_list.length > 3" @tap="more_event" data-value="goods_params_list">{{$t('common.more')}}</text>
                        </view>
                        <view class="map-content map-text-item goods-params-container oh margin-top-lg" :style="'height:' + map_fields_list.goods_params_list.height + ';'">
                            <block v-for="(item, index) in search_map_list.goods_params_list" :key="index">
                                <view :class="'item fl cr-base radius cp margin-right-sm ' + (item.active == 1 ? 'cr-main br-main' : '')" @tap="map_item_event" :data-index="index" data-field="goods_params_list">
                                    {{item.value}}</view>
                            </block>
                        </view>
                    </view>

                    <!-- 规格 -->
                    <view v-if="(search_map_list.goods_spec_list || null) != null && search_map_list.goods_spec_list.length > 0"
                        class="map-item padding-horizontal-main padding-top-main border-radius-main bg-white spacing-mt">
                        <view class="map-nav br-b pr">
                            <text>{{$t('goods-detail.goods-detail.u401fi')}}</text>
                            <text class="arrow-bottom pa cr-grey cp" v-if="search_map_list.goods_spec_list.length > 3" @tap="more_event" data-value="goods_spec_list">{{$t('common.more')}}</text>
                        </view>
                        <view class="map-content map-text-item goods-spec-container oh margin-top-lg" :style="'height:' + map_fields_list.goods_spec_list.height + ';'">
                            <block v-for="(item, index) in search_map_list.goods_spec_list" :key="index">
                                <view :class="'item fl cr-base radius cp margin-right-sm ' + (item.active == 1 ? 'cr-main br-main' : '')" @tap="map_item_event" :data-index="index" data-field="goods_spec_list">
                                    {{item.value}}</view>
                            </block>
                        </view>
                    </view>

                    <view class="search-submit padding-main pa">
                        <button form-type="submit" class="bg-main cr-white text-size wh-auto round" :disabled="popup_form_loading_status" hover-class="none">{{$t('common.confirm')}}</button>
                    </view>
                </view>
            </form>
        </component-popup>

        <!-- 快捷导航 -->
        <component-quick-nav></component-quick-nav>

        <!-- 公共 -->
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentQuickNav from "@/components/quick-nav/quick-nav";
    import componentPopup from "@/components/popup/popup";
    import componentNoData from "@/components/no-data/no-data";
    import componentBottomLine from "@/components/bottom-line/bottom-line";
    import componentGoodsList from "@/components/goods-list/goods-list";
    import componentSearch from "@/components/search/search";
    import componentBadge from "@/components/badge/badge";

    var common_static_url = app.globalData.get_static_url('common');
    export default {
        data() {
            return {
                training : true,
                theme_view: app.globalData.get_theme_value_view(),
                common_static_url: common_static_url,
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                data_bottom_line_status: false,
                data_is_loading: 0,
                data_list: [],
                data_total: 0,
                data_page_total: 0,
                data_page: 1,
                params: null,
                category_name: '',
                post_data: {},
                is_show_popup_form: false,
                popup_form_loading_status: false,
                top_search_right_type_status: false,
                load_status: 0,
                // 增加随机数，避免无法监听数据列表内部数据更新
                random_value: 0,
                // 自定义分享信息
                share_info: {},
                // 学习/练习/拿药训练 切换
                practice_tab: 0,
                practice_tab_list: [
                    { name: '商品学习' },
                    { name: '商品练习' },
                    { name: '拿药训练' },
                ],
                // 练习相关
                practice_total_score: 5,
                practice_month_score: 5,
                practice_question: null,
                practice_question_index: 0,
                practice_selected_option: -1,
                practice_answered: false,
                practice_questions: [],
                practice_loaded: false,
                practice_confirmed: false,
                goods_pra_list: [],
                goods_pra_one: null,
                // 拿药训练相关
                training_avg_score: 90,
                training_store_rank: 1,
                training_enterprise_rank: 9,
                training_list: [],
                training_started: false,
                training_submitted: false,
                training_seconds: 0,
                training_total_seconds: 120,
                training_timer: null,
                training_paused: false,
                training_picked: {},
                training_picked_count: 0,
                training_result_score: 0,
                // getList 接口返回的训练记录（按 goods_id 合并到列表）
                trainingList: [],
                // 数据展示样式（0九方格、1图文）
                data_show_type_value: 0,
                // 基础配置
                currency_symbol: app.globalData.currency_symbol(),
                // 搜素条件
                search_map_list: {
                    brand_list: [],
                    category_list: [],
                    screening_price_list: [],
                    goods_params_list: [],
                    goods_spec_list: []
                },
                search_map_info: [],
                map_fields_list: {
                    brand_list: {
                        height: "96rpx",
                        default: "96rpx",
                        form_key: "brand_ids"
                    },
                    category_list: {
                        height: "82rpx",
                        default: "82rpx",
                        form_key: "category_ids"
                    },
                    screening_price_list: {
                        height: "82rpx",
                        default: "82rpx",
                        form_key: "screening_price_values"
                    },
                    goods_params_list: {
                        height: "82rpx",
                        default: "82rpx",
                        form_key: "goods_params_values"
                    },
                    goods_spec_list: {
                        height: "82rpx",
                        default: "82rpx",
                        form_key: "goods_spec_values"
                    }
                },
                // 标签插件
                plugins_label_data: null,
                // 店员搜索（移植自 entry.vue）
                member_keyword: '',
                member_list: [],
                selected_member: null,
                member_searching: false
            };
        },

        components: {
            componentCommon,
            componentQuickNav,
            componentPopup,
            componentNoData,
            componentBottomLine,
            componentGoodsList,
            componentSearch,
            componentBadge
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);

            // 参数处理
            params = app.globalData.launch_params_handle(params);

            
            

            // 设置参数
            this.setData({
                
                params: params,
                post_data: {
                    wd: params.keywords || ''
                },
                category_name: params.category_name || '重点商品',
            });
        },

        onShow() {
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();

            // 初始化配置
            this.init_config();

            // 数据加载
            this.init();

            // 公共onshow事件
            if ((this.$refs.common || null) != null) {
                this.$refs.common.on_show();
            }
        },

        // 下拉刷新
        onPullDownRefresh() {
            this.setData({
                data_page: 1
            });
            this.get_data_list(1);
        },

        computed: {
            training_seconds_formatted() {
                var s = this.training_seconds || 0;
                var m = Math.floor(s / 60);
                var sec = s % 60;
                return (m < 10 ? '0' + m : m) + ':' + (sec < 10 ? '0' + sec : sec);
            }
        },

        methods: {
            // 初始化配置
            init_config(status) {
                if ((status || false) == true) {
                    this.setData({
                        currency_symbol: app.globalData.get_config('currency_symbol'),
                        data_show_type_value: parseInt(app.globalData.get_config('config.home_search_goods_show_type', 0))
                    });
                } else {
                    app.globalData.is_config(this, 'init_config');
                }
            },

            // 获取数据
            init() {
                // 获取数据
                this.get_data();

                // 已开始训练
                if(this.training_started) {
                    console.log('已开始训练');
                    this.start_training();
                }

            },

            // 初始化数据
            get_data() {

                
                var post_data = this.request_map_handle();
                uni.request({
                    url: app.globalData.get_request_url("index", "search"),
                    method: 'POST',
                    data: post_data,
                    dataType: 'json',
                    success: res => {
                        uni.stopPullDownRefresh();
                        if (res.data.code == 0) {
                            var temp_load_status = this.load_status;
                            var data = res.data.data;
                            
                            this.setData({
                                goods_pra_one: data.goods_pra_one,
                                search_map_info: data.search_map_info || [],
                                search_map_list: {
                                    brand_list: data.brand_list || [],
                                    category_list: data.category_list || [],
                                    screening_price_list: data.screening_price_list || [],
                                    goods_params_list: data.goods_params_list || [],
                                    goods_spec_list: data.goods_spec_list || []
                                },
                                load_status: 1,
                                plugins_label_data: (data.plugins_label_data || null) == null || (data.plugins_label_data.base || null) == null || (data.plugins_label_data.data ||
                                    null) == null || data.plugins_label_data.data.length <= 0 ? null : data.plugins_label_data
                            });
                            this.load_practice_questions();

                            // 获取数据列表
                            if (temp_load_status == 0) {
                                this.get_data_list(1);
                            }
                        } else {
                            this.setData({
                                data_list_loding_status: 0,
                                data_list_loding_msg: res.data.msg
                            });
                            app.globalData.is_login_check(res.data, this, 'get_data');
                        }
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        this.setData({
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips'),
                        });
                    }
                });
            },

            training_training(item) {
                
                if(this.selected_member == null ) {
                    uni.showToast({
                        title: '请选择店员',
                        icon: 'none'
                    });
                    return false;
                }

                if(this.training) {
                    uni.showToast({
                        title: '请先停止时间!',
                        icon: 'none'
                    });
                    return false;
                }


                if(this.count >= 10) {
                    uni.showToast({
                        title: '已选择10题，不能继续选择，请提交成绩？',
                        icon: 'none'
                    });
                    return false;
                }


                uni.navigateTo({
                    url: '/pages/goods-search/goods-training?id=' + item.id + '&seconds=' + this.training_seconds + '&member=' + JSON.stringify(this.selected_member),
                });
            },

            // 获取数据列表
            get_data_list(is_mandatory) {
                // 分页是否还有数据
                if ((is_mandatory || 0) == 0) {
                    if (this.data_bottom_line_status == true) {
                        uni.stopPullDownRefresh();
                        return false;
                    }
                }

                // 基础自定义分享
                this.share_info_handle();

                // 是否加载中
                if (this.data_is_loading == 1) {
                    return false;
                }
                this.setData({
                    data_is_loading: 1
                });

                // 获取数据
                if(this.data_page > 1) {
                    uni.showLoading({
                        title: this.$t('common.loading_in_text'),
                    });
                }
                var post_data = this.request_map_handle();
                uni.request({
                    url: app.globalData.get_request_url("datalist", "search"),
                    method: 'POST',
                    data: post_data,
                    dataType: 'json',
                    success: res => {
                        if(this.data_page > 1) {
                            uni.hideLoading();
                        }
                        uni.stopPullDownRefresh();
                        if (res.data.code == 0) {
                            var data = res.data.data;
                            if (data.data.length > 0) {
                                if (this.data_page <= 1) {
                                    var temp_data_list = data.data;
                                } else {
                                    var temp_data_list = this.data_list || [];
                                    var temp_data = data.data;
                                    for (var i in temp_data) {
                                        temp_data_list.push(temp_data[i]);
                                    }
                                }
                                this.setData({
                                    data_list: temp_data_list,
                                    random_value: Math.random(),
                                    data_total: data.total,
                                    data_page_total: data.page_total,
                                    data_list_loding_status: 3,
                                    data_list_loding_msg: '',
                                    data_page: this.data_page + 1,
                                    data_is_loading: 0
                                });

                                // 是否还有数据
                                this.setData({
                                    data_bottom_line_status: this.data_list.length > 0 && this.data_page > 1 && this.data_page > this.data_page_total,
                                });
                            } else {
                                this.setData({
                                    data_list_loding_status: 0,
                                    data_is_loading: 0,
                                });
                                if (this.data_page <= 1) {
                                    this.setData({
                                        data_list: [],
                                        data_bottom_line_status: false,
                                    });
                                }
                            }
                        } else {
                            this.setData({
                                data_list_loding_status: 0,
                                data_list_loding_msg: res.data.msg,
                                data_is_loading: 0
                            });
                            app.globalData.is_login_check(res.data, this, 'get_data_list', is_mandatory);
                        }
                    },
                    fail: () => {
                        if(this.data_page > 1) {
                            uni.hideLoading();
                        }
                        uni.stopPullDownRefresh();
                        this.setData({
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips'),
                            data_is_loading: 0
                        });
                    }
                });
            },

            // 搜索条件处理
            request_map_handle() {
                var params = this.params;
                var post_data = this.post_data;
                post_data['page'] = this.data_page;

                // 指定分类、品牌
                post_data['category_id'] = params['category_id'] || 0;
                post_data['brand'] = params['brand'] || 0;

                // 搜索条件
                var temp_field = this.map_fields_list;
                var temp_list = this.search_map_list;
                for (var i in temp_field) {
                    if (temp_list[i] != null != null && temp_list[i].length > 0) {
                        var temp = {};
                        var index = 0;
                        for (var k in temp_list[i]) {
                            if ((temp_list[i][k]['active'] || 0) == 1) {
                                switch (i) {
                                    // 价格
                                    case 'screening_price_list':
                                        temp[index] = temp_list[i][k]['min_price'] + '-' + temp_list[i][k]['max_price'];
                                        break;
                                        // 属性、规格
                                    case 'goods_params_list':
                                    case 'goods_spec_list':
                                        temp[index] = temp_list[i][k]['value'];
                                        break;
                                        // 默认取值id
                                    default:
                                        temp[index] = temp_list[i][k]['id'];
                                }
                                index++;
                            }
                        }
                        post_data[temp_field[i]['form_key']] = app.globalData.get_length(temp) > 0 ? JSON.stringify(temp) : '';
                    }
                }

                return post_data;
            },

            // 分享设置处理
            share_info_handle() {
                var category_id = this.params.category_id || 0;
                var brand = this.params.brand || 0;
                var keywords = this.post_data.wd || '';
                this.setData({
                    share_info: {
                        path: '/pages/goods-search/goods-search',
                        query: 'category_id=' + category_id + '&brand=' + brand + '&keywords=' + keywords
                    }
                });

                // 分享菜单处理
                app.globalData.page_share_handle(this.share_info);
            },

            // 滚动加载
            scroll_lower(e) {
                this.get_data_list();
            },

            // 搜索条件
            form_submit_event(e) {
                this.setData({
                    post_data: e.detail.value,
                    data_page: 1,
                    data_list: [],
                    data_list_loding_status: 1,
                    data_bottom_line_status: false
                });
                this.get_data_list(1);
                this.popup_form_event_close();
            },

            // 筛选条件关闭
            popup_form_event_close(e) {
                this.setData({
                    is_show_popup_form: false
                });
            },

            // 筛选条件开启
            popup_form_event_show(e) {
                this.setData({
                    is_show_popup_form: true
                });
            },

            // 返回事件
            page_back_event() {
                app.globalData.page_back_prev_event();
            },

            // 练习Tab切换
            practice_tab_event(e) {
                var index = e.currentTarget.dataset.index || 0;
                
                this.setData({
                    practice_tab: index,
                });
                if (index == 1) {
                    this.load_practice_questions();
                } else if (index == 2) {
                    //this.load_training_questions();
                }
            },
            // 加载练习题
            load_practice_questions() {
                var obj = this.goods_pra_one || null;
                // 没有题目数据则跳过
                if ((obj || null) == null) {
                    this.setData({
                        practice_questions: [],
                        practice_question_index: 0,
                        practice_selected_option: -1,
                        practice_answered: false,
                        practice_question: null,
                    });
                    return;
                }
                var questions = [
                    {
                        title: obj['topic'] || '',
                        options: [
                            { label: 'A', text: obj['a'] || '', is_correct: obj['answer'] == 'A' ? true : false },
                            { label: 'B', text: obj['b'] || '', is_correct: obj['answer'] == 'B' ? true : false },
                            { label: 'C', text: obj['c'] || '', is_correct: obj['answer'] == 'C' ? true : false },
                            { label: 'D', text: obj['d'] || '', is_correct: obj['answer'] == 'D' ? true : false },
                        ]
                    }
                ];
                this.setData({
                    practice_questions: questions,
                    practice_question_index: 0,
                    practice_selected_option: -1,
                    practice_answered: false,
                    practice_question: questions[0] || null,
                });
            },

            // 选择选项（仅高亮，不判分）
            practice_select_option(e) {
                
                if (this.practice_confirmed) return;
                var index = e.currentTarget.dataset.index;
                
                this.setData({
                    practice_selected_option: index,
                });
            },

            // 确认选择（判分 + 显示答案）
            practice_confirm_select() {
                if (this.practice_confirmed) return;
                if (this.practice_selected_option == -1) return;
                var question = this.practice_question;
                if (!question) return;
                var selected = question.options[this.practice_selected_option];

                //console.log(question);
                 

                var is_correct = selected.is_correct;

                // 更新积分
                var total = this.practice_total_score;
                var month = this.practice_month_score;
                
                var add_score = 0;

                if (is_correct) {
                    add_score = 5;
                    total += 5;
                    month += 5;
                } else {
                    add_score = -2;
                    total -= 2;
                    month -= 2;
                }
                
                
                // 更新数据

                this.setData({
                    practice_confirmed: true,
                    practice_answered: true,
                    practice_total_score: total,
                    practice_month_score: month,
                });

                // 积分提交到后端 GoodsPoints/Add
                var user_info = app.globalData.get_user_cache_info() || {};
                var uid = user_info.id || user_info.uid || 0;
                var date = new Date();
                var month_str =   (date.getMonth() + 1 < 10 ? '0' + (date.getMonth() + 1) : date.getMonth() + 1);
                uni.request({
                    url: app.globalData.get_request_url("Add", "GoodsPoints"),
                    method: 'POST',
                    data: {
                        uid      : uid,
                        month    : month_str,
                        points   : add_score,
                        gid      : this.goods_pra_one.gid || 0,
                        question : question || '',
                        selected : selected || '',
                    },
                    dataType: 'json',
                    success: res => {
                        
                        if (res.data.code == 0) {
                            // 以服务端返回为准同步积分
                            if ((res.data.data || null) != null) {
                                this.setData({
                                    practice_total_score: res.data.data.total_score || total,
                                    practice_month_score: res.data.data.month_score || month,
                                    points: res.data.data.points || 0,
                                    month: res.data.data.month || 0,
                                });
                            }
                        } else {
                            
                            // 提示框：提交失败
                            //app.globalData.showToast(res.data.msg || '提交失败');
                            uni.showModal({
                                title: '提示',
                                content: res.data.msg,
                                confirmText: '确定',
                                success(res) {
                                    
                                        uni.navigateTo({ url: '/pages/personal/personal' });
                                    
                                }
                            });


                        }
                    },
                    fail: () => {
                        console.log('GoodsPoints/Add 请求失败');
                    }
                });
            },

            // 下一题
            practice_next_question() {

                this.get_data();
                if (!this.practice_answered) return;
                var next_index = this.practice_question_index + 1;
                var questions = this.practice_questions;
                if (next_index < questions.length) {
                    this.setData({
                        practice_question_index: next_index,
                        practice_selected_option: -1,
                        practice_answered: false,
                        practice_confirmed: false,
                        practice_question: questions[next_index],
                    });
                } else {
                    // 答完所有题目，重新开始
                    this.setData({
                        practice_question_index: 0,
                        practice_selected_option: -1,
                        practice_answered: false,
                        practice_confirmed: false,
                        practice_question: questions[0] || null,
                    });
                }
            },

            // 拿药训练-从后端 search/Training 加载随机药品列表
            load_training_questions(callback) {
                uni.showLoading({ title: '加载中...', mask: true });
                uni.request({
                    url: app.globalData.get_request_url("Training", "search"),
                    method: 'POST',
                    data: {
                        count: 10
                    },
                    dataType: 'json',
                    success: res => {
                        uni.hideLoading();
                        
                        // 兼容多层级返回：res.data.data / res.data.result / res.data.list / res.data
                        var raw_list = [];
                        if (res.data && res.data.code == 0) {
                            raw_list = res.data.data || res.data.result || res.data.list || [];
                        } else if (Array.isArray(res.data)) {
                            raw_list = res.data;
                        }
                        if (raw_list.length > 0) {
                            
                        }
                        
                        var list = (raw_list || []).map(function(item, idx) {
                            // 厂家：兼容 factory / manufacturer / manufacturer_name / factory_name / simple_desc 中的厂家信息
                            var factory_val = item.factory || item.manufacturer || item.manufacturer_name || item.factory_name || item.supplier || '';
                            if (!factory_val && item.simple_desc) factory_val = item.simple_desc;
                            // 规格：兼容 spec / specifications / spec_desc / goods_spec
                            var spec_val = item.spec || item.specifications || item.spec_desc || item.goods_spec || item.goods_specification || '';
                            // 价格：兼容 price / retail_price / shop_price / sale_price / goods_price / show_price
                            var price_val = 0;
                            var price_keys = ['price', 'retail_price', 'shop_price', 'sale_price', 'goods_price', 'show_price', 'member_price'];
                            for (var k = 0; k < price_keys.length; k++) {
                                if (item[price_keys[k]] != undefined && item[price_keys[k]] !== null && item[price_keys[k]] !== '') {
                                    price_val = parseFloat(item[price_keys[k]]) || 0;
                                    if (price_val > 0) break;
                                }
                            }
                            return {
                                id: item.id || item.goods_id || ('drug_' + idx),
                                name: item.name || item.title || item.goods_name || '',
                                produce_company: item.produce_company || '',
                                factory: factory_val,
                                spec: spec_val,
                                price: price_val.toFixed(2),
                            };
                        });
                        
                        
                        this.setData({
                            training_list: res.data,
                            training_submitted: false,
                            training_picked: {},
                            training_picked_count: 0,
                            training_seconds: 0,
                        });
                        // 列表加载后按 goods_id 合并已有训练记录
                        this.training_merge_list();
                        // 数据加载完成后的回调（用于启动计时）
                        if (typeof callback === 'function') {
                            callback(true);
                        }
                    },
                    fail: () => {
                        uni.hideLoading();
                        uni.showToast({ title: '网络异常', icon: 'none' });
                        if (typeof callback === 'function') {
                            callback(false);
                        }
                    }
                });
            },

            get_user() {
                uni.request({
                    url: app.globalData.get_request_url('center', 'user'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        var level = res.data.data.level.level || 0;
                        if(level < 1) {
                            uni.showToast({
                                title: '只有店长才能训练，请先升级店长！或退出账号重新登录！ ',
                                icon: 'none',
                                duration: 3000,
                                
                            });
                            setTimeout(() => {
                                uni.navigateTo({
                                    url: '/pages/personal/personal',
                                });
                            }, 2000);
                            return false;
                        }

                        
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        
                    },
                });
            },


            // 拿药训练-开始训练
            training_start() {
                //uni.showToast({ title: '请先选择店员！', icon: 'none' });
                this.get_user();
                if(this.selected_member == null ) {
                    uni.showToast({
                        title: '请选择店员',
                        icon: 'none'
                    });
                    return false;
                }

                this.count = 0;


                this.setData({
                    training_started: true,
                    training_submitted: false,
                    training_paused: false,
                });
                this.load_training_questions((ok) => {
                    // 数据加载成功后才启动倒计时
                    if (ok) {
                        this.training_start_timer();
                    }
                });
            },

            // 拿药训练-启动正计时（从0开始递增 0→1→2→…→60→…）
            training_start_timer() {
                if (this.training_timer) {
                    clearInterval(this.training_timer);
                }
                this.training_timer = setInterval(() => {
                    var sec = this.training_seconds + 1;
                    // 可选：超过总时长自动提交；否则保持纯正计时
                    if (this.training_total_seconds > 0 && sec >= this.training_total_seconds) {
                        this.setData({ training_seconds: sec });
                        this.training_submit(true);
                    } else {
                        this.setData({ training_seconds: sec });
                    }
                }, 1000);
            },

            // 拿药训练-返回的积分
            start_training(){
                uni.request({
                    url: app.globalData.get_request_url("getList", "Training"),
                    method: 'POST',
                    data: {
                         "member_id": this.selected_member.id,
                    },
                    dataType: 'json',
                    success: res => {
                        console.log('GoodsPoints/Add', res.data.data.data);
                        if (res.data.data.code == 0) {
                            this.setData({
                                trainingList : res.data.data.data || [],
                                count: res.data.data.count || 0,
                            });
                            // 将记录按 goods_id 合并到训练列表
                            this.training_merge_list();
                        }else{
                            this.setData({
                                code: res.data.data.code,
                                training_submitted: false,
                            });
                        }

                    },
                    fail: () => {
                        console.log('GoodsPoints/Add training submit 请求失败');
                    }
                });


            },

            // 将 trainingList 记录按 goods_id == 列表项 id 合并到列表
            training_merge_list() {
                var list = this.training_list || [];
                var records = this.trainingList || [];
                if (list.length == 0 || records.length == 0) return;
                var new_list = list.map(function(item) {
                    var rec = null;
                    for (var i = 0; i < records.length; i++) {
                        if (String(records[i].goods_id) == String(item.id)) {
                            rec = records[i];
                            break;
                        }
                    }
                    var new_item = Object.assign({}, item);
                    new_item.training = rec || null;
                    return new_item;
                });

                console.log(new_list);

                this.setData({ training_list: new_list });
            },

            // 拿药训练-暂停/继续
            training_toggle_pause(e) {
                //console.log('training_toggle_pause', e.training);
                if (this.training_paused  && e.training) {
                    // 继续
                    this.setData({ training_paused: false });
                    this.training_start_timer();
                } else {
                    // 暂停
                    this.setData({ training_paused: true });
                    if (this.training_timer) {
                        clearInterval(this.training_timer);
                        this.training_timer = null;
                    }
                }
            },

            // 拿药训练-停止
            training_stop() {
                if (this.training_timer) {
                    clearInterval(this.training_timer);
                    this.training_timer = null;
                }
                this.training = false;
                //提示用户停止训练
                uni.showToast({
                    title: '请检查商品信息并评分！',
                    icon: 'none'
                });
            },

            // 拿药训练-选择药品
            training_pick_item(e) {
                var index = e.currentTarget.dataset.index;
                var list = this.training_list;
                var item = list[index];
                if (!item) return;
                var picked = this.training_picked;
                if (picked[item.id]) {
                    delete picked[item.id];
                } else {
                    picked[item.id] = true;
                }
                var count = 0;
                for (var k in picked) {
                    count++;
                }
                this.setData({
                    training_picked: picked,
                    training_picked_count: count,
                });
            },

            // 拿药训练-提交成绩
            training_submit(auto) {


                

                 uni.request({
                    url: app.globalData.get_request_url("subSave", "Training"),
                    method: 'POST',
                    data: {
                         "member_id": this.selected_member.id,
                         "mobile"   : this.selected_member.mobile,
                    },
                    dataType: 'json',
                    success: res => {
                        //console.log('GoodsPoints/Add', res.data.data.code);
                        
                        if (res.data.data.code == 0) { 
                            this.setData({
                                training_submitted: true,
                                count: res.data.data.count,
                            });
                        }else{
                            // 提示失败
                            uni.showToast({
                                title: '请检查商品信息并评分！',
                                icon: 'none'
                            });
                            this.setData({
                                code: res.data.data.code,
                                training_submitted: false,
                            });
                        }
                        
                    },
                    fail: () => {
                        console.log('GoodsPoints/Add training submit 请求失败');
                    }
                });
            },

            // 拿药训练-再练一次
            training_restart() {
                this.setData({
                    training_started: false,
                    training_submitted: false,
                    training_paused: false,
                    training_picked: {},
                    training_picked_count: 0,
                    training_result_score: 0,
                });
            },

            // 条件-更多数据展示事件
            more_event(e) {
                var value = e.currentTarget.dataset.value || null;
                var temp_more = this.map_fields_list;
                if (value != null && (temp_more[value] || null) != null) {
                    temp_more[value]['height'] = temp_more[value]['height'] == 'auto' ? temp_more[value]['default'] : 'auto';
                    this.setData({
                        map_fields_list: temp_more
                    });
                }
            },

            // 条件-选择事件
            map_item_event(e) {
                var index = e.currentTarget.dataset.index;
                var field = e.currentTarget.dataset.field;
                var temp_list = this.search_map_list;
                if ((temp_list[field] || null) != null && (temp_list[field][index] || null) != null) {
                    temp_list[field][index]['active'] = (temp_list[field][index]['active'] || 0) == 0 ? 1 : 0;
                    this.setData({
                        search_map_list: temp_list
                    });
                }
            },

            // 条件-清空
            map_remove_event(e) {
                var temp_list = this.search_map_list;
                var temp_post = this.post_data;

                // 关键字
                temp_post['wd'] = '';

                // 品牌、分类、价格、属性、规格
                for (var i in temp_list) {
                    if ((temp_list[i] || null) != null && temp_list[i].length > 0) {
                        for (var k in temp_list[i]) {
                            temp_list[i][k]['active'] = 0;
                        }
                    }
                }

                // 关闭弹窗、分页恢复1页、重新获取数据
                this.setData({
                    search_map_list: temp_list,
                    post_data: temp_post,
                    is_show_popup_form: false,
                    data_page: 1,
                    data_list: [],
                    data_list_loding_status: 1,
                    data_bottom_line_status: false
                });
                this.get_data_list(1);
            },

            // 数据展示类型
            data_show_type_event(e) {
                this.setData({
                    data_show_type_value: this.data_show_type_value == 0 ? 1 : 0
                });
            },

            // url事件
            url_event(e) {
                app.globalData.url_event(e);
            },

            // 搜索输入事件
            search_input_value_event(value) {
                var temp_post = this.post_data;
                temp_post['wd'] = value;
                this.setData({
                    post_data: temp_post
                });
            },

            // 搜索输入框输入失去焦点事件
            search_input_blur_event(value) {
                if (value == '') {
                    this.setData({
                        top_search_right_type_status: false
                    });
                }
            },

            // 搜索输入框输入获取焦点事件
            search_input_focus_event() {
                this.setData({
                    top_search_right_type_status: true
                });
            },

            // 搜索输入确认事件
            search_input_confirm_event(value) {
                var temp_post = this.post_data;
                temp_post['wd'] = value;
                this.setData({
                    top_search_right_type_status: false,
                    post_data: temp_post,
                    data_page: 1,
                    data_list: [],
                    data_list_loding_status: 1,
                    data_bottom_line_status: false
                });
                this.get_data_list(1);
            },

            // 原生 input 事件适配（移植自 entry.vue 的搜索框）
            search_input_value_event_handle(e) {
                this.search_input_value_event(e.detail.value);
            },
            search_input_confirm_event_handle(e) {
                var value = (e && e.detail && e.detail.value != null) ? e.detail.value : (this.post_data.wd || '');
                this.search_input_confirm_event(value);
            },
            search_input_confirm_event_tap() {
                this.search_input_confirm_event(this.post_data.wd || '');
            },
            clear_search_keyword() {
                var temp_post = this.post_data;
                temp_post['wd'] = '';
                this.setData({
                    post_data: temp_post,
                    top_search_right_type_status: false,
                    data_page: 1,
                    data_list: [],
                    data_list_loding_status: 1,
                    data_bottom_line_status: false
                });
                this.get_data_list(1);
            },

            // ===== 店员搜索（移植自 entry.vue）=====
            // 输入防抖搜索
            member_search_input_event(e) {
                var value = e.detail.value;
                this.setData({ member_keyword: value });
                if (this._member_search_timer) {
                    clearTimeout(this._member_search_timer);
                }
                if (!value || !value.trim()) {
                    this.setData({ member_list: [] });
                    return;
                }
                this._member_search_timer = setTimeout(() => {
                    this.member_search_request();
                }, 500);
            },
            // 确认搜索（键盘回车 / 搜索按钮）
            member_search_confirm_event(e) {
                var value = this.member_keyword;
                if (e && e.detail && e.detail.value != null) {
                    value = e.detail.value;
                    this.setData({ member_keyword: value });
                }
                if (!value || !value.trim()) {
                    this.setData({ member_list: [] });
                    return;
                }
                this.member_search_request();
            },
            // 调用 member/list 接口搜索店员
            member_search_request() {
                var keyword = (this.member_keyword || '').trim();
                if (!keyword) {
                    this.setData({ member_list: [] });
                    return;
                }
                this.setData({ member_searching: true });
                uni.showLoading({ title: '搜索中...' });
                uni.request({
                    url: app.globalData.get_request_url('list', 'member'),
                    method: 'POST',
                    data: { name: keyword },
                    dataType: 'json',
                    success: (res) => {
                        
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
                            if (list.length == 0) {
                                uni.showToast({ title: '未搜索到店员', icon: 'none' });
                            }
                        } else {
                            uni.showToast({ title: res.data.msg || '搜索失败', icon: 'none' });
                        }
                    },
                    fail: () => {
                        uni.showToast({ title: '网络错误', icon: 'none' });
                    },
                    complete: () => {
                        this.setData({ member_searching: false });
                        uni.hideLoading();
                    }
                });
            },
            // 清空搜索
            member_search_clear_event() {
                this.setData({
                    member_keyword: '',
                    member_list: [],
                    selected_member: null
                });
            },
            // 选择店员
            member_select_event(e) {
                var member = e.currentTarget.dataset.member;
                

                this.setData({
                    selected_member: member,
                    member_list: [],
                    member_keyword: ''
                });
                uni.showToast({ title: '已选择: ' + (member.name || member.user_name || ''), icon: 'success' });
            },

            // 搜索确认事件
            search_submit_confirm_event() {
                this.setData({
                    top_search_right_type_status: false,
                    data_page: 1,
                    data_list: [],
                    data_list_loding_status: 1,
                    data_bottom_line_status: false
                });
                this.get_data_list(1);
            },
        }
    };
</script>
<style>
    @import './goods-search.css';
</style>