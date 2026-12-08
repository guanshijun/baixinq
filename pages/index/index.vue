<template>
    <view :class="theme_view">
        <block v-if="page_load_status == 1">
            <view :class="(is_single_page == 1 ? ' single-page-top' : '')">
                <!-- 顶部内容 -->
                <view v-if="load_status == 1" class="home-top-nav-content pr" :style="(banner_list.length > 0 ? top_content_bg_color : top_content_search_bg_color) + top_content_style">
                        <!-- 顶部背景图片 -->
                        <view class="pa top-0 left-0 right-0">
                            <image class="bg-img wh-auto" mode="widthFix" :src="static_url + 'nav-top.png'"></image>
                        </view>

                        <!-- 搜索 -->
                        <view v-if="common_app_is_header_nav_fixed == 1" :class="'search-fixed-seat ' + (common_app_is_enable_search == 1 ? 'nav-enable-search' : '')"></view>
                        <view :class="'pr ' + (common_app_is_header_nav_fixed == 1 ? 'search-content-fixed' : '')" :style="common_app_is_header_nav_fixed == 1 ? top_content_search_bg_color : ''">
                            <view :class="'search-content-fixed-content ' + (common_app_is_enable_search == 1 ? 'nav-enable-search' : '')" :style="(common_app_is_header_nav_fixed == 1 ? top_content_style : '') + (common_app_is_header_nav_fixed == 1 ? top_content_search_content_style : '')">
                                <view class="home-top-nav margin-bottom-sm pr padding-right-main">
                                    <!-- logo/标题 -->
                                    <view class="home-top-nav-logo dis-inline-block va-m padding-left-main">
                                        <block v-if="is_home_logo_use_text == 0 && (application_logo || null) != null">
                                            <image :src="application_logo" mode="heightFix" class="home-top-nav-logo-image"></image>
                                        </block>
                                        <block v-else>
                                            <view v-if="(application_title || null) != null" class="home-top-nav-logo-title cr-white single-text">{{ application_title }}</view>
                                        </block>
                                    </view>

                                    <!-- #ifdef H5 || APP -->
                                    <!-- 右上角icon列表 -->
                                    <view v-if="(right_icon_list || null) != null && right_icon_list.length > 0" class="nav-top-right-icon fr">
                                        <block v-for="(item, index) in right_icon_list">
                                            <view class="item dis-inline-block cp pr" :data-value="item.url || ''" @tap="url_event">
                                                <iconfont :name="item.icon" size="38rpx" color="#fff"></iconfont>
                                                <view v-if="(item.badge || null) != null" class="badge-icon pa">
                                                    <component-badge :propNumber="item.badge"></component-badge>
                                                </view>
                                            </view>
                                        </block>
                                    </view>
                                    <!-- #endif -->
                                </view>
                                <view v-if="common_app_is_enable_search == 1" class="search-content-input padding-horizontal-main">
                                    <!-- 是否开启搜索框前面icon扫一扫 -->
                                    <block v-if="is_home_search_scan == 1">
                                        <component-search :propIsEnterSearchStart="true" :propIsBtn="true" propSize="sm" :propPlaceholder="$t('customview.customview.726k7y')" propPlaceholderClass="cr-grey-c" propIconColor="#999" propBgColor="#fff"
                                            <!-- #ifndef H5 -->
                                            @onicon="search_icon_event" propIcon="icon-scan" :propIsIconOnEvent="true"
                                            <!-- #endif -->
                                        ></component-search>
                                    </block>
                                    <block v-else>
                                        <component-search :propIsEnterSearchStart="true" :propIsBtn="true" propSize="sm" :propPlaceholder="$t('customview.customview.726k7y')" propPlaceholderClass="cr-grey-c" propIconColor="#999" propBgColor="#fff"></component-search>
                                    </block>
                                </view>
                            </view>
                        </view>

                        <!-- 轮播 -->
                        <view class="banner-content padding-horizontal-main margin-top-xs" v-if="banner_list.length > 0">
                            <component-banner :propData="banner_list" @changeBanner="change_banner"></component-banner>
                        </view>

                    </view>

                <!-- 提示信息 -->
                <block v-if="load_status == 0">
                    <component-no-data :propStatus="data_list_loding_status" :propMsg="data_list_loding_msg" propPage="home" :propIsHeader="true"></component-no-data>
                </block>
            </view>

            <view class="obj_list">
                <view class="obj_list_content" v-if="obj_list_data.length > 0">
                    <view v-for="(item, index) in obj_list_data" :key="index"  @tap="url_category(item)"  class="obj_list_item">
                        <view class="item_icon">
                            <image v-if="(item.icon || item.image || item.thumb || null) != null" class="icon_image" :src="item.icon || item.image || item.thumb" mode="aspectFit"></image>
                            <view v-else class="icon_placeholder">
                                <text class="icon_text">{{ (item.title || item.name || '').substring(0, 1) }}</text>
                            </view>
                        </view>
                        <view class="item_info">
                            <view class="item_title">{{ item.title || item.name || '' }}</view>
                            <view v-if="(item.description || item.desc || item.content || null) != null" class="item_desc">{{ item.description || item.desc || item.content }}</view>
                        </view>
                        <view class="item_arrow">
                            <text class="arrow_icon">›</text>
                        </view>
                    </view>
                </view>
                <view v-else class="obj_list_empty">暂无数据</view>
            </view>
            
            <!-- 页面已加载 -->
            <block v-if="load_status == 1">
                <!-- 结尾 -->
                <component-bottom-line :propStatus="data_bottom_line_status"></component-bottom-line>
            </block>

            <!-- 公共 -->
            <component-common ref="common"></component-common>

            <!-- AI 智能客服悬浮入口 -->
            <view v-if="hasAiModelPlugin" class="ai-float-btn" @tap="aiChatEnter">
                <iconfont name="icon-doctor" size="52rpx" color="#fff"></iconfont>
                <view class="ai-float-label">AI问诊</view>
            </view>

            <!-- Obj 详情弹出层 -->
            <uni-popup ref="obj_popup" type="bottom" background-color="#fff">
                <view v-if="obj_popup_item" class="obj-popup">
                    <view class="obj-popup-header">
                        <view class="obj-popup-icon">
                            <image v-if="(obj_popup_item.icon || obj_popup_item.image || obj_popup_item.thumb || null) != null" :src="obj_popup_item.icon || obj_popup_item.image || obj_popup_item.thumb" mode="aspectFit" class="obj-popup-icon-image"></image>
                            <text v-else class="obj-popup-icon-text">{{ (obj_popup_item.title || obj_popup_item.name || '').substring(0, 1) }}</text>
                        </view>
                        <view class="obj-popup-title">{{ obj_popup_item.title || obj_popup_item.name || '' }}</view>
                        <view class="obj-popup-close cp" @tap="obj_popup_close">✕</view>
                    </view>
                    <scroll-view scroll-y class="obj-popup-body">
                        <view v-if="(obj_popup_item.description || obj_popup_item.desc || obj_popup_item.content || null) != null" class="obj-popup-desc">
                            {{ obj_popup_item.description || obj_popup_item.desc || obj_popup_item.content }}
                        </view>
                        <!-- 分类列表（如：商品知识下的分类） -->
                        <view v-if="obj_popup_category.length > 0" class="obj-popup-category">
                            <view v-for="(cat, cIdx) in obj_popup_category" :key="cIdx" class="obj-popup-cat-item cp" @tap="obj_popup_cat_event" :data-cat="cat">
                                <text class="obj-popup-cat-name">{{ cat.title || cat.name || '' }}</text>
                                <text class="obj-popup-cat-arrow">›</text>
                            </view>
                        </view>
                    </scroll-view>
                    <view class="obj-popup-footer">
                        <button class="obj-popup-btn" @tap="obj_popup_action">进 入</button>
                    </view>
                </view>
            </uni-popup>
        </block>
        <block v-else>
            <component-no-data propStatus="1" propPage="home" :propIsHeader="true"></component-no-data>
        </block>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentSearch from '@/components/search/search';
    import componentBanner from '@/components/slider/slider';
    import componentBadge from '@/components/badge/badge';
    import componentNoData from '@/components/no-data/no-data';
    import componentBottomLine from '@/components/bottom-line/bottom-line';

    // 状态栏高度
    var bar_height = parseInt(app.globalData.get_system_info('statusBarHeight', 0, true));
    // #ifdef MP-TOUTIAO
    bar_height = 0;
    // #endif
    export default {
        data() {
            return {
                theme_view: '',
                theme_color: '',
                common_static_url: '',
                static_url: '',
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                data_bottom_line_status: false,
                page_load_status: 0,
                load_status: 0,
                currency_symbol: app.globalData.currency_symbol(),
                is_home_search_scan: app.globalData.data.is_home_search_scan,
                banner_list: [],
                cart_total: 0,
                message_total: 0,
                right_icon_list: [],
                hasAiModelPlugin: false,
                
                obj_list_data: [],
                // Obj 详情弹出层
                obj_popup_item: null,
                // 弹出层内的分类列表
                obj_popup_category: [],
                // 增加随机数，避免无法监听数据列表内部数据更新
                random_value: 0,
                // 基础配置
                common_app_is_enable_search: 0,
                common_app_is_header_nav_fixed: 0,
                // 顶部导航、名称、logo
                application_title: app.globalData.data.application_title,
                application_logo: app.globalData.data.application_logo,
                is_home_logo_use_text: app.globalData.data.is_home_logo_use_text,
                // 顶部+搜索样式配置
                top_content_bg_color: '',
                top_content_search_bg_color: '',
                top_content_search_content_style: '',
                // #ifdef MP
                top_content_style: 'padding-top:' + (bar_height + 10) + 'px;',
                // #endif
                // #ifdef H5 || MP-TOUTIAO
                top_content_style: 'padding-top:' + (bar_height + 14) + 'px;',
                // #endif
                // #ifdef APP
                top_content_style: 'padding-top:' + bar_height + 'px;',
                // #endif
                // 是否单页预览
                is_single_page: app.globalData.is_current_single_page() || 0,
                // 轮播滚动时，背景色替换
                slider_bg: null,
            };
        },

        components: {
            componentCommon,
            componentSearch,
            componentBanner,
            componentBadge,
            componentNoData,
            componentBottomLine,
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);
            // 用户数据（已移至公共组件，onShow 中调用）
          //  this.user_name();
        },

        onShow() {

           
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();

            // 数据加载、存在开屏广告则延迟加载
            if(this.load_status == 0 && app.globalData.is_init_config_success_pages_begin()) {
                let self = this;
                setTimeout(function() {
                    self.init();
                }, 500);
            } else {
                this.init();
            }

            // 初始化配置
            if(app.globalData.get_config('status') == 1) {
                app.globalData.init_config(0, this, 'init_config', true);
            } else {
                app.globalData.is_config(this, 'init_config');
            }

            // 公共onshow事件
            if ((this.$refs.common || null) != null) {
                this.$refs.common.on_show({object: this, method: 'init'});
            }
        },

        // 下拉刷新
        onPullDownRefresh() {
            if (this.data_list_loding_status === 1) {
                uni.stopPullDownRefresh();
            } else {
                this.init();
            }
        },

        methods: {
            // 初始化配置
            init_config(status) {
                
                if ((status || false) == true) {
                    this.setData({
                        page_load_status: 1,
                        currency_symbol: app.globalData.get_config('currency_symbol'),
                        common_app_is_enable_search: app.globalData.get_config('config.common_app_is_enable_search'),
                        common_app_is_header_nav_fixed: app.globalData.get_config('config.common_app_is_header_nav_fixed'),
                        application_title: app.globalData.get_application_title(),
                        application_logo: app.globalData.get_application_logo(),
                    });
                }
            },

            // 获取数据
            init(params = {}) {
                // 还没有数据则读取缓存
                var cache_key = app.globalData.data.cache_index_data_key;
                if (this.load_status == 0) {
                    // 本地缓存数据
                    var upd_data = uni.getStorageSync(cache_key) || null;

                    if (upd_data != null) {
                        // 先使用缓存数据展示
                        this.setData(upd_data);
                        
                        // 初始化返回公共处理
                        this.init_result_common_handle();

                        // 已有本地缓存则直接取远程有效数据（默认首次取的是远程缓存数据）
                        params['is_cache'] = 0;
                    }
                } else {
                    // 已有本地缓存则直接取远程有效数据（默认首次取的是远程缓存数据）
                    params['is_cache'] = 0;
                }

                // #ifdef APP
                // 网络检查
                if ((params || null) == null || (params.loading || 0) == 0) {
                    app.globalData.network_type_handle(this, 'init', params);
                    return false;
                }
                // #endif

                // 没有缓存数据则开启加载层
                if (upd_data == null) {
                    this.setData({
                        data_list_loding_status: 1,
                    });
                }

                // 独立请求 Obj 控制器的 List 方法数据
                uni.request({
                    url: app.globalData.get_request_url('list', 'obj'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        
                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            
                            // 兼容多种返回结构
                            var obj_data = [];
                            if (Array.isArray(payload)) {
                                obj_data = payload;
                            } else if (Array.isArray(payload.data)) {
                                obj_data = payload.data;
                            } else if (Array.isArray(payload.list)) {
                                obj_data = payload.list;
                            } else if (Array.isArray(payload.rows)) {
                                obj_data = payload.rows;
                            } else if (payload.data && Array.isArray(payload.data.data)) {
                                obj_data = payload.data.data;
                            }
                            
                            this.setData({
                                obj_list_data: obj_data
                            });
                        } else {
                            
                        }
                    },
                    fail: (err) => {
                        
                    }
                });

                // 请求远程数据
                uni.request({
                    url: app.globalData.get_request_url('index', 'index'),
                    method: 'POST',
                    data: params,
                    dataType: 'json',
                    success: (res) => {
                        uni.stopPullDownRefresh();
                        // 数据处理
                        var data = res.data.data;
                        if (res.data.code == 0) {
                            var upd_data = {
                                random_value    : Math.random(),
                                page_load_status: 1,
                                data_bottom_line_status: true,
                                banner_list: data.banner_list || [],
                                cart_total: data.cart_total.buy_number || 0,
                                message_total: parseInt(data.message_total || 0),
                                right_icon_list: data.right_icon_list || [],
                                data_list_loding_status: 3,
                            };

                            var plugins = data.plugins_sort_list || [];
                            var hasAi = false;
                            for (var i = 0; i < plugins.length; i++) {
                                if (plugins[i].plugins === 'aimodel') { hasAi = true; break; }
                            }
                            upd_data.hasAiModelPlugin = hasAi;
                            console.log('plugins_sort_list:', plugins, 'aimodel enabled:', hasAi);


                            this.setData(upd_data);

                            // 存储缓存
                            uni.setStorageSync(cache_key, upd_data);

                            // 是否需要重新加载数据
                            if (parseInt(data.is_result_data_cache || 0) == 1) {
                                this.init({ is_cache: 0 });
                            } else {
                                // 购物车导航角标
                                app.globalData.set_tab_bar_badge('cart', this.cart_total);
                            }
                        } else {
                            this.setData({
                                data_list_loding_status: 0,
                                data_list_loding_msg: res.data.msg,
                                data_bottom_line_status: true,
                            });
                        }

                        // 初始化返回公共处理
                        this.init_result_common_handle();
                    },
                    fail: () => {
                        // 轮播数据处理
                        if (this.load_status == 0 || (this.top_content_search_bg_color || null) == null) {
                            this.change_banner(app.globalData.get_theme_color());
                        }

                        uni.stopPullDownRefresh();
                        this.setData({
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips'),
                            data_bottom_line_status: true,
                            load_status: 1,
                        });
                    },
                });
            },

            // 点击 Obj 项、底部弹出详情层
            url_category(e) {
                var id = e.id;
                console.log('点击分类项:', id);
                
                this.setData({ obj_popup_category: [] });


                switch (id) {
                    case 1:
                        // 总经理
                        app.globalData.url_open('/pages/obj/manager/manager'); 
                        return;    
                        break;
                    case 2:
                        // 员工能力提升
                        app.globalData.url_open('/pages/obj/knowledge/knowledge?id=469'); 
                        return;
                        break;
                    
                    case 5:
                        // 商品分类
                        this.init_category(id);
                        break;
                    case 6:
                        // 专业知识
                        this.goods_category(id);
                        break;
                    case 7:
                        // 成长积分
                        uni.navigateTo({
                            url: '/pages/obj/points/points',
                        });
                        return;
                        
                        break;
                    case 8:    
                        // 自我测评
                        app.globalData.url_open('/pages/obj/goto-assess/goto-assess'); 
                        return;
                        
                        break;
                        
                    case 9:
                        // 问题数解-连锁
                        
                        this.goods_question(id);
                        //this.init_knowledge(id);
                        break;
                        
                    case 10:
                        // 疾病分类
                        this.init_disease(id);
                        break;
                    case 11:
                        // 疾病知识问答
                        this.knowledgeqa(id);
                        break;
                        
                    default:
                        // 非分类项清空弹出层分类
                        
                }

                this.setData({
                    obj_popup_item: e,
                });
                this.$refs.obj_popup.open();
            },

            // 弹出层内点击分类
            obj_popup_cat_event(e) {
                var cat = e.currentTarget.dataset.cat || {};
                //console.log('点击分类:', this.obj_id);
                this.$refs.obj_popup.close();

                switch (this.obj_id) {
                    case 5:
                        app.globalData.url_open('/pages/goods-search/goods-search?category_id=' + (cat.id || '') +'&category_name='+ (cat.title || cat.name || '') );
                        break;
                    case 6:
                        // 专业知识
                        app.globalData.url_open('/pages/obj/knowledge/knowledge?id=' + (cat.id || '')  ); 
                        break;
                    case 9:
                        // 问题数解-连锁 question
                        app.globalData.url_open('/pages/obj/question/question?id=' + (cat.id || '')  ); 
                        break;
                        
                    case 10:
                       app.globalData.url_open('/pages/obj/disease?pid=' + (cat.id || '')  ); 
                        break;
                    case 11:
                        // 疾病知识问答学习
                        app.globalData.url_open('/pages/obj/knowledgeqa/knowledgeqa?id=' + (cat.id || '')  ); 
                        break;

                    default:
                        // 非分类项清空弹出层分类
                        this.setData({ obj_popup_category: [] });
                        break;
                }

                
            },

            // 关闭弹出层
            obj_popup_close() {
                this.$refs.obj_popup.close();
            },

            // 弹出层「进入」按钮
            obj_popup_action() {
                var item = this.obj_popup_item || {};
                this.$refs.obj_popup.close();
                if ((item.url || null) != null) {
                    app.globalData.url_open(item.url);
                } else if ((item.controller || null) != null) {
                    var url = '/pages/' + item.controller + '/' + item.controller;
                    if (item.controller == 'goods-category') {
                        uni.switchTab({
                            url: url
                        });
                    } else {
                        app.globalData.url_open(url);
                    }
                }
            },

            goods_question(id){
               // console.log('问题数解-连锁:', id);
                // 问题数解-连锁
                uni.request({
                    url: app.globalData.get_request_url('GoodsUp', 'Goods'),
                    method: 'POST',
                    data: {id: 57},
                    dataType: 'json',
                    success: (res) => {

                        if (res.data.code == 0) {
                            var payload = res.data.data.category || {};
                            this.setData({
                                // 分类显示在弹出层内、不更新页面列表
                                obj_id : id,
                                obj_popup_category: payload
                            });
                        } else {

                        }
                    },
                    fail: (err) => {
                        console.log('分类 请求失败:', err);
                    }
                });
            },

            goods_category(id) //专业知识
            {
                uni.request({
                    url: app.globalData.get_request_url('datalist', 'search'),
                    method: 'POST',
                    data: {category_id: 922},
                    dataType: 'json',
                    success: (res) => {

                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                           
                            // 兼容多种返回结构
                            var obj_data = [];
                            if (Array.isArray(payload)) {
                                obj_data = payload;
                            } else if (Array.isArray(payload.category)) {
                                obj_data = payload.category;
                            } else if (Array.isArray(payload.data)) {
                                obj_data = payload.data;
                            } else if (Array.isArray(payload.list)) {
                                obj_data = payload.list;
                            }

                            //console.log('分类 请求成功:', obj_data);
                            
                            this.setData({
                                // 分类显示在弹出层内、不更新页面列表
                                obj_id : id,
                                obj_popup_category: obj_data
                            });
                        } else {

                        }
                    },
                    fail: (err) => {
                        console.log('分类 请求失败:', err);
                    }
                });


            },
            //商品分类
            init_category(id) {
                uni.request({
                    url: app.globalData.get_request_url('category', 'Goods'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {

                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                           
                            // 兼容多种返回结构
                            var obj_data = [];
                            if (Array.isArray(payload)) {
                                obj_data = payload;
                            } else if (Array.isArray(payload.category)) {
                                obj_data = payload.category;
                            } else if (Array.isArray(payload.data)) {
                                obj_data = payload.data;
                            } else if (Array.isArray(payload.list)) {
                                obj_data = payload.list;
                            }

                            console.log('分类 请求成功:', obj_data);
                            
                            this.setData({
                                // 分类显示在弹出层内、不更新页面列表
                                obj_id : id,
                                obj_popup_category: obj_data
                            });
                        } else {

                        }
                    },
                    fail: (err) => {
                        console.log('分类 请求失败:', err);
                    }
                });
            },
            
            init_disease(id){
                uni.request({
                    url: app.globalData.get_request_url('List', 'Disease'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        console.log('疾病分类 请求成功:', res.data.data );
                        this.setData({
                            obj_id : id,
                            obj_popup_category: res.data.data.data
                        });
                    }
                });

            },
            // 疾病知识问答学习
            knowledgeqa(id){
                uni.request({
                    url: app.globalData.get_request_url('Knowledge', 'Disease'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        console.log('疾病知识问答 请求成功:', res.data.data.data );
                        this.setData({
                            obj_id : id,
                            obj_popup_category: res.data.data.data
                        });
                    }
                });
            },
            
            // 初始化返回公共处理
            init_result_common_handle() {
                var theme_view = app.globalData.get_theme_value_view();
                var theme_color = app.globalData.get_theme_color();
                var common_static_url = app.globalData.get_static_url('common');
                var static_url = app.globalData.get_static_url('home');

                // 轮播数据处理
                if (this.load_status == 0 || (this.top_content_search_bg_color || null) == null) {
                    var color = this.banner_list && this.banner_list.length > 0 && (this.banner_list[0]['bg_color'] || null) != null ? this.banner_list[0]['bg_color'] : theme_color;
                    this.change_banner(color);
                }

                // 公共数据
                this.setData({
                    top_content_search_content_style: 'background-image: url("' + static_url + 'nav-top.png");',
                    theme_view: theme_view,
                    theme_color: theme_color,
                    common_static_url: common_static_url,
                    static_url: static_url,
                    load_status: 1,
                });

                // 分享菜单处理、延时执行，确保基础数据已加载完成
                setTimeout(function () {
                    app.globalData.page_share_handle();
                }, 3000);
            },

            // url事件
            aiChatEnter() {
                app.globalData.url_open('/pages/plugins/aimodel/chat/chat');
            },

            url_event(e) {
                app.globalData.url_event(e);
            },

            // 轮播改变、背景色处理
            change_banner(color) {
                if ((color || null) == null) {
                    color = this.theme_color;
                }
                this.setData({
                    top_content_bg_color: 'background: linear-gradient(180deg, ' + color + ' 0%, #f5f5f5 80%);',
                    top_content_search_bg_color: 'background: linear-gradient(180deg, ' + color + ' 0%, #f5f5f5 300%);',
                });
            },

            // 搜索icon扫码事件
            search_icon_event(e) {
                app.globalData.scan_handle();
            }
        },
    };
</script>
<style>
    @import './index.css';

    /* AI 智能客服悬浮按钮 */
    .ai-float-btn {
        position: fixed;
        right: 28rpx;
        bottom: calc(150rpx + env(safe-area-inset-bottom));
        width: 112rpx;
        height: 112rpx;
        border-radius: 50%;
        background: linear-gradient(135deg, #4fd1c5 0%, #0e9f8e 100%);
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        box-shadow: 0 10rpx 28rpx rgba(14, 159, 142, 0.4), inset 0 2rpx 6rpx rgba(255, 255, 255, 0.35);
        z-index: 999;
        transition: transform 0.2s;
    }
    .ai-float-btn::after {
        content: '';
        position: absolute;
        top: -6rpx;
        right: -6rpx;
        width: 24rpx;
        height: 24rpx;
        border-radius: 50%;
        background: #ff5a5f;
        border: 4rpx solid #fff;
    }
    .ai-float-btn:active { transform: scale(0.92); }
    .ai-float-label {
        font-size: 18rpx;
        color: #fff;
        line-height: 1;
        margin-top: 2rpx;
        letter-spacing: 1rpx;
    }
</style>
