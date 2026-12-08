<template>
    <view :class="theme_view">
        <view v-if="goods != null" class="goods-detail-page">
            <!-- 顶部导航 -->
            <view v-if="is_single_page == 0" class="detail-nav" style="margin-top: 35px;">
                <uni-icons type="back" size="22" color="#333" class="cp" @tap="top_nav_left_back_event"></uni-icons>
            </view>

            <!-- 商品图片 -->
            <view class="detail-photo">
                <image v-if="goods_photo.length > 0" :src="goods_photo[0].images" mode="widthFix" class="detail-photo-img"></image>
            </view>
            
            <!-- 商品信息卡片 -->
            <view class="detail-card">
                <view class="detail-row">
                    <text class="detail-label">产品名称：</text>
                    <text class="detail-value">{{ goods.title || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">产品规格：</text>
                    <text class="detail-value">{{ goods.spec_desc || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">生产公司：</text>
                    <text class="detail-value">{{ goods.produce_company || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">审批编号：</text>
                    <text class="detail-value">{{ goods.approval_number || '' }}</text>
                </view>
            </view>

            <view class="detail-card">
                <view class="detail-row">
                    <text class="detail-label">适应症：</text>
                    <text class="detail-value">{{ goods.indication || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">用法：</text>
                    <text class="detail-value">{{ goods.usage_dosage || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">注意事项：</text>
                    <text class="detail-value">{{ goods.contraindication || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">关联话术：</text>
                    <text class="detail-value">{{ goods.relate_category || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">销售话术：</text>
                    <text class="detail-value">{{ goods.relate_talk || '' }}</text>
                </view>
                <view class="detail-row">
                    <text class="detail-label">疗程话术：</text>
                    <text class="detail-value">{{ goods.treatment_talk || '' }}</text>
                </view>

                
            </view>

            <!-- 商品详情参数 -->
            <!-- <view v-if="goods.parameters && goods.parameters.detail && goods.parameters.detail.length > 0" class="detail-card">
                <view v-for="(item, index) in goods.parameters.detail" :key="'detail-' + index" class="detail-row detail-row-block">
                    <text class="detail-label">{{ item.name }}：</text>
                    <text class="detail-value">{{ item.value }}</text>
                </view>
            </view> -->

            <!-- 商品详情图文 -->
            <view v-if="goods_content_app.length > 0 || (goods.content_web && goods.content_web.length > 0)" class="detail-content">
                <view v-for="(item, index) in goods_content_app" :key="'content-' + index" class="detail-content-item">
                    <image v-if="item.images" :src="item.images" mode="widthFix" class="detail-content-img"></image>
                    <view v-if="item.content && item.content.length > 0" class="detail-content-text">
                        <view v-for="(txt, tIdx) in item.content" :key="tIdx" class="detail-content-p">{{ txt }}</view>
                    </view>
                </view>
            </view>

            <!-- 空数据 -->
            <view v-if="goods == null" class="no-data">
                <text class="no-data-text">加载中...</text>
            </view>
        </view>

        

        <!-- 公共 -->
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentGoodsBuy from '@/components/goods-buy/goods-buy';
    import componentGoodsBatchBuy from '@/components/goods-batch-buy/goods-batch-buy';
    import componentPopup from '@/components/popup/popup';
    import componentBadge from '@/components/badge/badge';
    import componentTrnNav from '@/components/trn-nav/trn-nav';
    import componentCountdown from '@/components/countdown/countdown';
    import componentNoData from '@/components/no-data/no-data';
    import componentBottomLine from '@/components/bottom-line/bottom-line';
    import componentOnlineService from '@/components/online-service/online-service';
    import componentRealstoreList from '@/pages/plugins/realstore/components/realstore-list/realstore-list';
    import componentShopList from '@/pages/plugins/shop/components/shop-list/shop-list';
    import componentBindingDetailList from '@/pages/plugins/binding/components/binding-detail-list/binding-detail-list';
    import componentSharePopup from '@/components/share-popup/share-popup';
    import componentCategorylimitWarmTips from '@/pages/goods-detail/components/categorylimit-warm-tips/categorylimit-warm-tips';
    import componentRealstoreCart from '@/components/realstore-cart/realstore-cart';
    import componentGoodsList from '@/components/goods-list/goods-list';
    import componentWholesaleRules from '@/components/wholesale-rules/wholesale-rules';
    import componentCouponCard from '@/pages/plugins/coupon/components/coupon-card/coupon-card';
    import componentGoodsCompare from '@/pages/plugins/goodscompare/components/goods-compare/goods-compare';
    import componentFormInputBase from '@/pages/form-input/components/form-input/form-input-base';

    var common_static_url = app.globalData.get_static_url('common');
    var system_info = app.globalData.get_system_info() || {};
    var bar_height = parseInt(system_info.statusBarHeight || 0);
    var win_width = parseInt(system_info.windowWidth || system_info.screenWidth || 0);
    var win_height = parseInt(system_info.windowHeight || system_info.screenHeight || 0);
    var photo_height = (win_width <= 0) ? '55vh' : app.globalData.window_width_handle(win_width) + 'px';
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                theme_color: app.globalData.get_theme_color(),
                status_bar_height: bar_height,
                common_static_url: common_static_url,
                bottom_fixed_style: '',
                indicator_dots: false,
                indicator_color: 'rgba(0, 0, 0, .2)',
                indicator_active_color: '#666',
                autoplay: true,
                circular: true,
                data_bottom_line_status: false,
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                data_loading_status: 0,
                params: null,
                system_info: system_info,
                photo_height: photo_height,
                goods: null,
                guess_you_like: [],
                goods_photo: [],
                goods_specifications_choose: [],
                goods_content_app: [],
                popup_buy_status: false,
                buy_event_type: 'buy',
                buy_button: {},
                buy_left_nav: [],
                goods_spec_base_price: 0,
                goods_spec_base_original_price: 0,
                goods_spec_selected_text: this.$t('goods-detail.goods-detail.6brk57'),
                show_field_price_text: null,
                goods_show_price_unit: '',
                goods_show_original_price_unit: '',
                goods_video_is_autoplay: false,
                // 是否加载过购买弹窗
                is_loading_goods_buy_popup: 0,
                // 增加随机数，避免无法监听数据列表内部数据更新
                random_value: 0,
                // 是否显示底部购买导航
                goods_bottom_nav_status: true,
                // 底部导航展示状态、如果已开启多门店默认展示、则先展示加载
                goods_bottom_opt_nav_status: app.globalData.get_config('plugins_base.realstore', null) == null,
                // 更多导航
                nav_more_status: false,
                nav_more_timer: null,
                nav_more_list: [],
                // 默认首页地址
                default_home_url: app.globalData.app_tabbar_pages()[0],
                // 导航收藏按钮
                nav_favor_button_info: {
                    text: this.$t('goods-detail.goods-detail.dco1sc'),
                    status: 0,
                },
                // 购物车快捷导航
                quick_nav_cart_count: 0,
                // 基础配置
                currency_symbol: app.globalData.currency_symbol(),
                plugins_is_goods_detail_poster: 0,
                common_app_is_use_mobile_detail: 0,
                common_is_goods_detail_content_show_photo: 0,
                common_app_customer_service_tel: null,
                // 是否单页预览
                is_single_page: app.globalData.is_current_single_page() || 0,
                // 是否底部导航展示返回按钮
                is_opt_back: 0,
                // 是否开启购物车
                is_opt_cart: 1,
                // 滚动监听值
                scroll_value: 0,
                // 顶部导航信息
                // #ifdef MP || APP
                top_nav_icon_top_value: bar_height + 8,
                top_nav_more_top_value: bar_height + 48,
                // #endif
                // #ifdef H5
                top_nav_icon_top_value: 6,
                top_nav_more_top_value: 50,
                // #endif
                // #ifdef H5 || APP
                top_nav_right_icon_left_value: win_width <= 800 ? win_width - 40 : win_width - (win_width - 800) / 2 - 40,
                // #endif
                top_nav_height: 20,
                top_nav_title_index: 0,
                top_nav_title_scroll: true,
                top_nav_title_timer: null,
                top_nav_title_data: [],
                // 详情参数弹窗
                popup_params_status: false,
                popup_params_type_field: 'base',
                // 自定义分享信息
                share_info: {},
                // 倒计时数据(限时秒杀插件，预售插件)
                countdown_data: null,
                countdown_is_valid: false,
                // 聚合优惠数据
                popup_discount_status: false,
                // 优惠劵插件
                plugins_coupon_data: null,
                // 满减满折插件
                plugins_fullreduce_data: null,
                // 满送插件
                plugins_fullgive_data: null,
                // N件N优惠插件
                plugins_npiecendis_data: null,
                // 新人礼包插件
                plugins_newpersongift_data: null,
                // 购买记录插件
                plugins_salerecords_data: null,
                plugins_salerecords_timer: null,
                plugins_salerecords_tips_content: null,
                plugins_salerecords_tips_ent: '',
                // 多商户插件
                plugins_shop_data: null,
                // 标签插件
                plugins_label_data: null,
                // 智能工具插件
                plugins_intellectstools_data: null,
                // 门店插件
                plugins_realstore_data: null,
                plugins_realstore_cart_nav_status: false,
                popup_realstore_status: false,
                // 组合搭配插件
                plugins_binding_data: null,
                // 商品服务插件
                plugins_goodsservice_data: null,
                popup_goodsservice_status: false,
                // 商品批量下单插件
                plugins_batchbuy_data: null,
                // 问答插件
                plugins_ask_data: null,
                // 批发插件
                plugins_wholesale_data: null,
                // 品类限制插件
                plugins_categorylimit_data: null,
                // 订单商品表单插件
                plugins_ordergoodsform_data: null,
                // 超级会员开通提示
                plugins_vip_goods_detail_open_tips_data: null,
                // 分销推广返佣提示
                plugins_distribution_goods_detail_profit_tips_data: null,
            };
        },

        components: {
            componentCommon,
            componentGoodsBuy,
            componentGoodsBatchBuy,
            componentPopup,
            componentBadge,
            componentTrnNav,
            componentCountdown,
            componentNoData,
            componentBottomLine,
            componentOnlineService,
            componentRealstoreList,
            componentShopList,
            componentBindingDetailList,
            componentSharePopup,
            componentCategorylimitWarmTips,
            componentRealstoreCart,
            componentGoodsList,
            componentWholesaleRules,
            componentCouponCard,
            componentGoodsCompare,
            componentFormInputBase
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);

            // 设置参数
            params = app.globalData.launch_params_handle(params);
            this.setData({
                params: params,
                // 是否自定义购买事件
                buy_event_type: params.opt_buy_event_type || 'buy',
                // 是否指定开启购买弹窗、默认0否、1是
                popup_buy_status: parseInt(params.is_opt_buy_status || 0) == 1,
                // 是否底部导航展示返回按钮
                is_opt_back: parseInt(params.is_opt_back || 0) == 1 && (app.globalData.data.is_goods_bottom_opt_back || 0) == 1 ? 1 : 0,
                // 是否自定义购物车状态
                is_opt_cart: params.is_opt_cart === undefined ? app.globalData.data.is_goods_bottom_opt_cart || 0 : parseInt(params.is_opt_cart || 0),
            });
        },

        onShow() {
            // 监听数据
            var self = this;
            uni.$on('onDataEvent', function(e) {
                self.form_input_data_change_event(e);
            });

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
            this.init();
        },

        // 页面销毁时执行
        onUnload: function () {
            uni.$off('onDataEvent');
            clearInterval(this.plugins_salerecords_timer);
        },

        // 监听滚动
        onPageScroll(e) {
            // 位置记录
            var upd_data = { scroll_value: e.scrollTop };

            // 更多导航状态处理
            if (this.nav_more_status) {
                upd_data['nav_more_status'] = false;
                clearInterval(this.nav_more_timer);
            }
            this.setData(upd_data);

            // 顶部导航选中处理
            if (this.top_nav_title_scroll) {
                var self = this;
                var data = this.top_nav_title_data;
                var query = uni.createSelectorQuery();
                for (var i in data) {
                    query.select(data[i]['ent']).boundingClientRect();
                }
                query.exec(function (res) {
                    if((res || null) != null) {
                        var bar_h = parseInt(app.globalData.get_system_info('statusBarHeight', 0));
                        var nav_h = self.top_nav_height;
                        var length = res.length - 1;
                        for (var i = length; i >= 0; i--) {
                            if((res[i] || null) != null) {
                                var temp = res[i]['top'] - bar_h - nav_h;
                                if (temp <= 0) {
                                    if (self.top_nav_title_index != i) {
                                        self.top_nav_title_index = i;
                                    }
                                    break;
                                }
                            }
                        }
                    }
                });
            }
        },

        methods: {
            // 初始化配置
            init_config(status) {
                if ((status || false) == true) {
                    var upd_data = {
                        currency_symbol: app.globalData.get_config('currency_symbol'),
                        common_app_is_use_mobile_detail: app.globalData.get_config('config.common_app_is_use_mobile_detail'),
                        common_is_goods_detail_content_show_photo: app.globalData.get_config('config.common_is_goods_detail_content_show_photo'),
                        common_app_customer_service_tel: app.globalData.get_config('config.common_app_customer_service_tel'),
                        plugins_is_goods_detail_poster: app.globalData.get_config('plugins_base.distribution.data.is_goods_detail_poster'),
                    };
                    // 商品相册尺寸类型
                    var goods_cover_size_type = app.globalData.get_config('config.common_goods_cover_size_type', 0);
                    if(goods_cover_size_type == 1) {
                        upd_data['photo_height'] = parseInt(win_height*0.7)+'px';
                    }
                    this.setData(upd_data);
                } else {
                    app.globalData.is_config(this, 'init_config');
                }
            },

            // 获取数据
            init() {
                // 缓存数据
                if((this.goods || null) == null) {
                    var goods = app.globalData.goods_data_cache_handle(this.params.id);
                    if(goods != null) {
                        this.init_result_data_handle(goods);
                    }
                }

                // 获取数据
                uni.request({
                    url: app.globalData.get_request_url('detail', 'goods'),
                    method: 'POST',
                    data: this.params,
                    dataType: 'json',
                    success: (res) => {
                        uni.stopPullDownRefresh();
                        if (res.data.code == 0) {
                            var data = res.data.data;
                            var goods = data.goods;

                            // 商品数据
                            this.init_result_data_handle(goods);

                            // 秒杀数据,预售数据
                            var countdown_is_valid = false;
                            var countdown_data = data.plugins_seckill_data || data.plugins_presale_data || null;
                            if(countdown_data != null) {
                                countdown_is_valid = countdown_data != null && (countdown_data.time || null) != null && parseInt(countdown_data.time.status) == 1;
                            }

                            // 基础数据
                            var upd_data = {
                                random_value: Math.random(),
                                data_loading_status: 1,
                                goods_bottom_nav_status: true,
                                goods_bottom_opt_nav_status: true,
                                guess_you_like: data.guess_you_like || [],
                                nav_more_list: data.nav_more_list || [],
                                buy_button: data.buy_button || null,
                                buy_left_nav: data.buy_left_nav || [],
                                top_nav_title_data: data.middle_tabs_nav || [],
                                countdown_data: countdown_data,
                                countdown_is_valid: countdown_is_valid,
                                plugins_coupon_data: data.plugins_coupon_data || null,
                                plugins_fullreduce_data: data.plugins_fullreduce_data || null,
                                plugins_fullgive_data: data.plugins_fullgive_data || null,
                                plugins_npiecendis_data: data.plugins_npiecendis_data || null,
                                plugins_newpersongift_data: data.plugins_newpersongift_data || null,
                                quick_nav_cart_count: data.cart_total.buy_number || 0,
                                plugins_salerecords_data: data.plugins_salerecords_data || null,
                                plugins_shop_data: data.plugins_shop_data || null,
                                plugins_wholesale_data: (data.plugins_wholesale_data || null) == null ? null : data.plugins_wholesale_data,
                                plugins_label_data: (data.plugins_label_data || null) == null || (data.plugins_label_data.base || null) == null || (data.plugins_label_data.data || null) == null || data.plugins_label_data.data.length <= 0 ? null : data.plugins_label_data,
                                plugins_intellectstools_data: data.plugins_intellectstools_data || null,
                                plugins_realstore_data: data.plugins_realstore_data || null,
                                plugins_binding_data: data.plugins_binding_data || null,
                                plugins_goodsservice_data: data.plugins_goodsservice_data || null,
                                plugins_batchbuy_data: data.plugins_batchbuy_data || null,
                                plugins_ask_data: data.plugins_ask_data || null,
                                plugins_categorylimit_data: data.plugins_categorylimit_data || null,
                                plugins_ordergoodsform_data: data.plugins_ordergoodsform_data || null,
                                plugins_vip_goods_detail_open_tips_data: data.plugins_vip_goods_detail_open_tips_data || null,
                                plugins_distribution_goods_detail_profit_tips_data: data.plugins_distribution_goods_detail_profit_tips_data || null,
                            };
                            this.setData(upd_data);

                            // 如果已默认开启购买弹窗，库存为0则不开启
                            if (this.popup_buy_status && parseInt(goods.inventory) > 0) {
                                if ((this.$refs.goods_buy || null) != null) {
                                    this.$refs.goods_buy.init(this.goods, {...{buy_event_type: this.buy_event_type, buy_button: this.buy_button}, ...this.params});
                                    this.setData({is_loading_goods_buy_popup: 1});
                                }
                            }

                            // 是否展示门店购物车导航
                            if((this.plugins_realstore_data || null) != null && (this.$refs.realstore_cart || null) != null) {
                                // 当前门店信息
                                if((this.plugins_realstore_data.info || null) != null) {
                                    this.setData({
                                        plugins_realstore_cart_nav_status: true,
                                        goods_bottom_nav_status: false,
                                        goods_bottom_opt_nav_status: false,
                                    });
                                    this.$refs.realstore_cart.init({...{source: 'goods', base: this.plugins_realstore_data.base, info: this.plugins_realstore_data.info, realstore_goods_data: {...{buy_button: this.buy_button}, ...this.goods}}, ...this.params});
                                }

                                // 是否需要隐藏购物车
                                if(parseInt(this.plugins_realstore_data.is_hide_cart || 0) == 1) {
                                    this.setData({is_opt_cart: 0});
                                }
                            }

                            // 分享配置
                            var query = 'id=' + goods.id;
                            if((this.params.realstore_id || null) != null) {
                                query += '&realstore_id='+this.params.realstore_id;
                                if(this.params.buy_use_type_data_index !== undefined) {
                                    query += '&buy_use_type_data_index='+this.params.buy_use_type_data_index;
                                }
                            }
                            this.setData({
                                // 基础自定义分享
                                share_info: {
                                    title: goods.seo_title || goods.title,
                                    kds: goods.seo_keywords || goods.simple_desc,
                                    desc: goods.seo_desc || goods.simple_desc,
                                    path: '/pages/goods-detail/goods-detail',
                                    query: query,
                                    img: goods.share_images || goods.images,
                                    video: goods.video,
                                },
                            });

                            // 购买记录提示
                            this.plugins_salerecords_tips_handle();
                        } else {
                            this.setData({
                                data_bottom_line_status: false,
                                data_list_loding_status: 0,
                                data_list_loding_msg: res.data.msg,
                            });
                        }

                        // 分享菜单处理
                        app.globalData.page_share_handle(this.share_info);
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        this.setData({
                            data_bottom_line_status: false,
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips'),
                        });
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },

            // 初始化数据处理
            init_result_data_handle(goods) {
                // 价格字段
                var price_text_arr = [this.$t('goods-detail.goods-detail.bogx42'), this.$t('goods-category.goods-category.g2u3lf'), this.$t('goods-detail.goods-detail.3kdgjl')];
                // 相册处理
                var photo = goods.photo || [];
                if(photo.length == 0 && (goods.images || null) != null) {
                    photo.push({images: goods.images});
                }
                this.setData({
                    data_bottom_line_status: true,
                    data_list_loding_status: 3,
                    goods: goods,
                    indicator_dots: photo.length > 1,
                    autoplay: photo.length > 1,
                    goods_photo: photo,
                    goods_content_app: goods.content_app || [],
                    nav_favor_button_info: {
                        text: (goods.user_is_favor == 1 ? this.$t('goods-detail.goods-detail.by7052') : '') + this.$t('goods-detail.goods-detail.dco1sc'),
                        status: goods.user_is_favor,
                    },
                    goods_spec_base_price: goods.price,
                    goods_spec_base_original_price: goods.original_price || 0,
                    show_field_price_text: price_text_arr.indexOf(goods.show_field_price_text) != -1 ? null : goods.show_field_price_text.replace(/<[^>]+>/g, '') || null,
                    goods_show_price_unit: goods.show_price_unit,
                    goods_show_original_price_unit: goods.show_original_price_unit,
                });
            },

            // 返回事件
            top_nav_left_back_event(e) {
                app.globalData.page_back_prev_event();
            },

            // 更多事件
            top_nav_left_more_event(e) {
                if (this.nav_more_list.length <= 0) {
                    app.globalData.showToast(this.$t('common.not_more_list_data_tips'));
                    return false;
                }

                // 已开启则关闭并取消定时任务
                var data = {};
                clearInterval(this.nav_more_timer);
                if (this.nav_more_status) {
                    data['nav_more_status'] = false;
                } else {
                    var self = this;
                    data['nav_more_status'] = true;
                    data['nav_more_timer'] = setTimeout(function () {
                        self.setData({
                            nav_more_status: false,
                        });
                    }, 5000);
                }
                this.setData(data);
            },

            // 顶部导航事件
            top_nav_title_event(e) {
                var self = this;
                var index = e.currentTarget.dataset.index || 0;
                var value = e.currentTarget.dataset.value || null;

                // 清除定时任务并禁止滚动改变
                clearTimeout(self.top_nav_title_timer);
                self.top_nav_title_scroll = false;

                // 获取节点位置
                var query = uni.createSelectorQuery();
                query.select(value).boundingClientRect();
                query.selectViewport().scrollOffset();
                query.exec(function (res) {
                    // 选中
                    self.top_nav_title_index = index;

                    // 距离计算
                    var bar_h = parseInt(app.globalData.get_system_info('statusBarHeight', 0));
                    var nav_h = self.top_nav_height;
                    var top = res[0].top + res[1].scrollTop - nav_h - bar_h;
                    uni.pageScrollTo({
                        scrollTop: top,
                        duration: 300,
                    });
                });

                // 滚动完成后等待2秒解除滚动改变状态
                self.top_nav_title_timer = setTimeout(function () {
                    self.top_nav_title_scroll = true;
                }, 500);
            },

            // 导航左侧操作事件
            buy_left_nav_event(e) {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                var type = e.currentTarget.dataset.type || null;
                var value = e.currentTarget.dataset.value || null;
                app.globalData.url_open(value);
            },

            // 导航购买按钮事件
            nav_buy_submit_event(e) {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                var type = e.currentTarget.dataset.type || 'buy';
                var value = e.currentTarget.dataset.value || null;

                // 订单商品表单插件数据验证处理
                var form_input_check_arr = ['spec-show', 'buy', 'cart', 'plugins-batchbuy-button-buy', 'plugins-batchbuy-button-cart'];
                if (form_input_check_arr.indexOf(type) != -1 && (this.$refs.form_input_base || null) != null) {
                    var res = this.$refs.form_input_base.on_submit_event();
                    if(res.status == 'error') {
                        app.globalData.showToast(res.message);
                        return false;
                    }
                }

                // 根据类型处理
                switch (type) {
                    // 展示型、拨打电话
                    case 'show':
                    case 'tel':
                        app.globalData.call_tel(value || this.common_app_customer_service_tel);
                        break;
                    // 规格选择(展示模式)、购买、加入购物车
                    case 'spec-show':
                    case 'buy':
                    case 'cart':
                        this.setData({ buy_event_type: type });
                        if ((this.$refs.goods_buy || null) != null) {
                            this.$refs.goods_buy.init(this.goods, {...{buy_event_type: this.buy_event_type, buy_button: this.buy_button, is_init: this.is_loading_goods_buy_popup == 0 ? 1 : 0}, ...this.params});
                            this.setData({is_loading_goods_buy_popup: 1});
                        }
                        break;
                    // url事件
                    case 'url':
                    case 'link':
                        if (value == null) {
                            app.globalData.showToast(this.$t('goods-detail.goods-detail.tq1976'));
                            return false;
                        }
                        app.globalData.url_open(value);
                        break;
                    // 复制事件
                    case 'copy':
                        if (value == null) {
                            app.globalData.showToast(this.$t('goods-detail.goods-detail.uyghj2'));
                            return false;
                        }
                        app.globalData.text_copy_event(value);
                        break;
                    // 门店
                    case 'plugins-realstore':
                        if((this.plugins_realstore_data || null) == null || (this.plugins_realstore_data.data || null) == null) {
                            app.globalData.showToast(this.$t('goods-detail.goods-detail.98v424'));
                            return false;
                        }
                        var temp_data_list = this.plugins_realstore_data.data || [];
                        if (temp_data_list.length == 1) {
                            app.globalData.url_open(temp_data_list[0]['url']+'&source_goods_id='+this.goods.id);
                        } else {
                            this.setData({
                                popup_realstore_status: true,
                            });
                        }
                        break;
                    // 商品批量下单(购买,加入购物车)
                    case 'plugins-batchbuy-button-buy':
                    case 'plugins-batchbuy-button-cart':
                        if ((this.$refs.goods_batch_buy || null) != null) {
                            this.$refs.goods_batch_buy.init({goods: this.goods, batchbuy_data: this.plugins_batchbuy_data, buy_button: this.buy_button, plugins_wholesale_data: this.plugins_wholesale_data});
                        }
                        break;
                    // 默认
                    default:
                        app.globalData.showToast(this.$t('goods-detail.goods-detail.721e2h')+type+')');
                }
            },

            // 数量和规格回调-释放
            goods_buy_back_release_event(e) {
                this.setData({
                    goods_spec_base_price: this.goods.price,
                    goods_spec_base_original_price: this.goods.original_price || 0,
                    goods_show_price_unit: this.goods.show_price_unit,
                    goods_show_original_price_unit: this.goods.show_original_price_unit,
                });
            },

            // 数量和规格详情回调-成功
            goods_buy_back_success_event(e) {
                // 更新的数据
                var upd_data = {
                    goods_spec_base_price: e.back_data.spec_base.price,
                    goods_spec_base_original_price: e.back_data.spec_base.original_price || 0,
                    goods_show_price_unit: this.goods.show_price_unit,
                    goods_show_original_price_unit: this.goods.show_original_price_unit,
                }
                // 规格单位
                if((e.back_data.spec_base.inventory_unit || null) != null) {
                    upd_data['goods_show_price_unit'] = ' / '+e.back_data.spec_base.inventory_unit;
                    upd_data['goods_show_original_price_unit'] = ' / '+e.back_data.spec_base.inventory_unit;
                }
                // 批发数据
                if((e.back_data.plugins_wholesale_data || null) != null) {
                    upd_data['plugins_wholesale_data'] = e.back_data.plugins_wholesale_data;
                }
                this.setData(upd_data);
            },

            // 加入购物车成功回调
            goods_cart_back_event(e) {
                this.goods_spec_back_event(e);
                this.goods_cart_count_handle(e.cart_number);
            },

            // 规格选择回调
            goods_spec_back_event(e) {
                var temp_goods = this.goods;
                // 存在多规格则使用已选规格覆盖现有规格
                if ((temp_goods.specifications || null) != null) {
                    temp_goods['specifications']['choose'] = e.goods_spec_choose;
                }
                this.setData({
                    goods_spec_selected_text: (e.spec || null) == null ? '' : e.spec.map(function (v) {return v.value;}).join(' / '),
                    goods: temp_goods,
                });
            },

            // 购物车总数处理
            goods_cart_count_handle(cart_number) {
                this.setData({
                    quick_nav_cart_count: cart_number,
                });
            },

            // 收藏事件
            goods_favor_event(e) {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                var user = app.globalData.get_user_info(this, 'goods_favor_event', e);
                if (user != false) {
                    uni.showLoading({
                        title: this.$t('common.processing_in_text'),
                    });
                    uni.request({
                        url: app.globalData.get_request_url('favor', 'goods'),
                        method: 'POST',
                        data: {
                            id: this.goods.id,
                        },
                        dataType: 'json',
                        success: (res) => {
                            uni.hideLoading();
                            if (res.data.code == 0) {
                                this.setData({
                                    'goods.user_is_favor': res.data.data.status,
                                    nav_favor_button_info: {
                                        text: res.data.data.text,
                                        status: res.data.data.status,
                                    },
                                });
                                app.globalData.showToast(res.data.msg, 'success');
                            } else {
                                if (app.globalData.is_login_check(res.data, this, 'goods_favor_event')) {
                                    app.globalData.showToast(res.data.msg);
                                }
                            }
                        },
                        fail: () => {
                            uni.hideLoading();
                            app.globalData.showToast(this.$t('common.internet_error_tips'));
                        },
                    });
                }
            },

            // 详情图片查看
            goods_detail_images_view_event(e) {
                var value = e.currentTarget.dataset.value || null;
                if (value != null) {
                    uni.previewImage({
                        current: value,
                        urls: [value],
                    });
                }
            },

            // 商品相册图片查看
            goods_photo_view_event(e) {
                var index = e.currentTarget.dataset.index;
                var all = [];
                for (var i in this.goods_photo) {
                    all.push(this.goods_photo[i]['images']);
                }
                uni.previewImage({
                    current: all[index],
                    urls: all,
                });
            },

            // 视频播放
            goods_video_play_event(e) {
                this.setData({
                    goods_video_is_autoplay: true,
                });
            },

            // 视频关闭
            goods_video_close_event(e) {
                this.setData({
                    goods_video_is_autoplay: false,
                });
            },

            // 分享开启弹层
            popup_share_event(e) {
                if ((this.$refs.share || null) != null) {
                    this.$refs.share.init({
                        status: true,
                        is_goods_poster: this.plugins_is_goods_detail_poster,
                        goods_id: this.goods.id,
                        share_info: this.share_info
                    });
                }
            },

            // 聚合优惠数据开启弹层
            popup_discount_event(e) {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                this.setData({
                    popup_discount_status: true,
                });
            },

            // 聚合优惠数据弹层关闭
            popup_discount_close_event(e) {
                this.setData({
                    popup_discount_status: false,
                });
            },

            // 优惠券组件领取事件
            coupon_receive_back_event() {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                // 登录校验
                let user = app.globalData.get_user_info(this, 'coupon_receive_back_event');
                if (user != false) {
                    let res = uni.getStorageSync('cache_plugins_coupon_receive_key') || null;
                    if(res != null) {
                        this.coupon_receive_handle(res);
                    }
                }
            },

            // 优惠劵领取事件
            coupon_receive_event(e) {
                if (!app.globalData.is_single_page_check()) {
                    return false;
                }
                // 登录校验
                let user = app.globalData.get_user_info(this, 'coupon_receive_event', e);
                if (user != false) {
                    this.coupon_receive_handle(e.currentTarget.dataset);
                }
            },

            // 优惠券领取处理
            coupon_receive_handle(params) {
                let index = params.index;
                let value = params.value;
                let temp_list = this.plugins_coupon_data.data;
                uni.showLoading({
                    title: this.$t('common.processing_in_text'),
                });
                uni.request({
                    url: app.globalData.get_request_url('receive', 'coupon', 'coupon'),
                    method: 'POST',
                    data: {
                        coupon_id: value,
                    },
                    dataType: 'json',
                    success: (res) => {
                        uni.hideLoading();
                        if (res.data.code == 0) {
                            app.globalData.showToast(res.data.msg, 'success');
                            temp_list[index] = res.data.data.coupon;
                            this.setData({
                                'plugins_coupon_data.data': temp_list,
                            });
                        } else {
                            if (app.globalData.is_login_check(res.data, this, 'coupon_receive_handle', params)) {
                                app.globalData.showToast(res.data.msg);
                            }
                        }
                    },
                    fail: () => {
                        uni.hideLoading();
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },

            // 购买记录提示处理
            plugins_salerecords_tips_handle() {
                // 销毁之前的任务
                clearInterval(this.plugins_salerecords_timer);
                // 是否存在数据
                var data = this.plugins_salerecords_data || null;
                if (data != null && (data.data || null) != null && data.data.length > 0) {
                    var self = this;
                    var base = data.base || null;
                    var location = base == null || (base.goods_detail_tips_location || null) == null ? '' : '-' + base.goods_detail_tips_location;
                    var pause = (base == null ? 5 : base.goods_detail_time_pause || 5) * 1000;
                    var interval = (base == null ? 10 : base.goods_detail_time_interval || 10) * 1000;
                    var index = 0;
                    var list = data.data;
                    var count = list.length;
                    var timer = setInterval(function () {
                        self.setData({
                            plugins_salerecords_tips_content: list[index],
                        });
                        setTimeout(function () {
                            self.setData({
                                plugins_salerecords_tips_content: null,
                            });
                        }, pause);
                        index++;
                        if (index >= count) {
                            index = 0;
                        }
                    }, interval);
                    self.setData({
                        plugins_salerecords_timer: timer,
                        plugins_salerecords_tips_ent: location,
                    });
                }
            },

            // 门店弹层关闭
            popup_realstore_close_event(e) {
                this.setData({
                    popup_realstore_status: false,
                });
            },

            // 更多导航事件
            nav_more_event(e) {
                app.globalData.operation_event(e);
                this.setData({ nav_more_status: false });
            },

            // 商品参数开启弹层
            popup_params_event(e) {
                this.setData({
                    popup_params_status: true,
                    popup_params_type_field: e.currentTarget.dataset.value || 'base',
                });
            },

            // 商品参数关闭弹层
            popup_params_close_event(e) {
                this.setData({
                    popup_params_status: false,
                });
            },

            // 商品服务开启弹层
            popup_goodsservice_event(e) {
                this.setData({
                    popup_goodsservice_status: true,
                });
            },

            // 商品服务弹层关闭
            popup_goodsservice_close_event(e) {
                this.setData({
                    popup_goodsservice_status: false,
                });
            },

            // url事件
            url_event(e) {
                app.globalData.url_event(e);
            },

            // 底部导航操作返回事件
            bottom_nav_back_event(e) {
                var pages = getCurrentPages();
                if (pages.length > 1) {
                    uni.navigateBack();
                } else {
                    // 默认首页
                    var url = app.globalData.app_tabbar_pages()[0];

                    // 是否有参数定义
                    if (this.is_opt_back == 1) {
                        // 门店详情来源
                        if ((this.params.realstore_id || null) != null) {
                            url = '/pages/plugins/realstore/detail/detail?id=' + this.params.realstore_id;
                        }
                    }
                    app.globalData.url_open(url);
                }
            },

            // 商品批量下单加入购物车回调
            batch_goods_cart_back_event(e) {
                this.goods_cart_count_handle(e.cart_number);
            },

            // 下单类型切换事件、数据刷新事件
            refresh_loading_event(params) {
                this.setData({params: {...this.params, ...params}});
                this.init();
            },

            // 表单改变事件
            form_input_data_change_event(e) {
                uni.request({
                    url: app.globalData.get_request_url('save', 'goods', 'ordergoodsform'),
                    method: 'POST',
                    data: {
                        goods_id: e.back_data,
                        form_id: e.forminput_id,
                        data: e.submit_data
                    },
                    dataType: 'json'
                });
            }
        }
    };
</script>
<style>
    /* 页面容器 */
    .goods-detail-page {
        min-height: 100vh;
        background: #f5f5f5;
        padding-bottom: 40rpx;
    }

    /* 导航 */
    .detail-nav {
        padding: 20rpx 24rpx;
        display: flex;
        align-items: center;
    }

    /* 商品图片 */
    .detail-photo {
        background: #fff;
        padding: 24rpx;
        display: flex;
        justify-content: center;
    }
    .detail-photo-img {
        width: 100%;
        max-height: 500rpx;
    }

    /* 信息卡片 */
    .detail-card {
        background: #fff;
        margin: 20rpx 24rpx;
        border-radius: 16rpx;
        padding: 28rpx 32rpx;
        box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.04);
    }

    /* 行布局 */
    .detail-row {
        display: flex;
        align-items: flex-start;
        padding: 16rpx 0;
        border-bottom: 1rpx solid #f5f5f5;
        font-size: 28rpx;
        line-height: 1.8;
    }
    .detail-row:last-child {
        border-bottom: none;
    }
    .detail-row-block {
        flex-direction: column;
    }

    /* 标签 */
    .detail-label {
        color: #666;
        flex-shrink: 0;
        font-weight: 500;
    }

    /* 值 */
    .detail-value {
        color: #333;
        flex: 1;
    }

    /* 内容图文段 */
    .detail-content {
        background: #fff;
        margin: 20rpx 24rpx;
        border-radius: 16rpx;
        padding: 24rpx;
    }
    .detail-content-item {
        margin-bottom: 24rpx;
    }
    .detail-content-img {
        width: 100%;
        border-radius: 8rpx;
        margin-bottom: 16rpx;
    }
    .detail-content-text {
        font-size: 28rpx;
        color: #333;
        line-height: 1.8;
    }
    .detail-content-p {
        margin-bottom: 12rpx;
    }

    /* 空数据 */
    .no-data {
        padding: 200rpx 0;
        text-align: center;
    }
    .no-data-text {
        color: #999;
        font-size: 28rpx;
    }

    /* 兼容原有样式引用 */
    .bg-white { background: #fff; }
    .oh { overflow: hidden; }
    .fl { float: left; }
    .fr { float: right; }
    .pa { position: absolute; }
    .cp { cursor: pointer; }
    .tc { text-align: center; }
    .ta { text-align: auto; }
    .tx { text-align: center; }
    .cr-white { color: #fff; }
    .cr-grey { color: #999; }
    .cr-grey-9 { color: #666; }
    .cr-red { color: #f56c6c; }
    .cr-base { color: #333; }
    .fw-b { font-weight: bold; }
    .text-size-xs { font-size: 22rpx; }
    .text-size-sm { font-size: 26rpx; }
    .text-size-md { font-size: 30rpx; }
    .text-size-lg { font-size: 34rpx; }
    .text-size-xl { font-size: 38rpx; }
    .padding-main { padding: 20rpx; }
    .padding-top { padding-top: 20rpx; }
    .padding-bottom { padding-bottom: 20rpx; }
    .padding-left { padding-left: 20rpx; }
    .padding-right { padding-right: 20rpx; }
    .padding-horizontal-main { padding-left: 24rpx; padding-right: 24rpx; }
    .padding-vertical-main { padding-top: 24rpx; padding-bottom: 24rpx; }
    .margin-left-sm { margin-left: 8rpx; }
    .margin-left-xs { margin-left: 4rpx; }
    .margin-right-sm { margin-right: 8rpx; }
    .margin-top-sm { margin-top: 8rpx; }
    .margin-top-main { margin-top: 20rpx; }
    .margin-bottom-main { margin-bottom: 20rpx; }
    .spacing-mb { margin-bottom: 20rpx; }
    .spacing-mt { margin-top: 20rpx; }
    .border-radius-main { border-radius: 16rpx; }
    .br-b { border-bottom: 1rpx solid #eee; }
    .br-t { border-top: 1rpx solid #eee; }
    .br-t-e { border-top: 1rpx solid #f0f0f0; }
    .br-r { border-right: 1rpx solid #eee; }
    .br-f5 { background: #f5f5f5; }
    .flex-row { display: flex; flex-direction: row; }
    .flex-column { display: flex; flex-direction: column; }
    .align-c { align-items: center; }
    .jc-sb { justify-content: space-between; }
    .jc-c { justify-content: center; }
    .flex-1 { flex: 1; }
    .flex-width { width: 100%; }
    .oh { overflow: hidden; }
</style>
