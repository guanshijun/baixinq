<template>
    <view :class="theme_view">
        <view class="page-bottom-fixed">
            <!-- 主体内容 -->
            <block v-if="data_list_loding_status == 3">
                <form @submit="form_submit" class="form-container">
                    <view class="padding-main page-bottom-fixed">
                        <view class="bg-white border-radius-main oh">
                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view>{{$t('personal.personal.cw1d8p')}}</view>
                                <view class="flex-row align-c">
                                    <button class="bg-white br-0 lh-0 padding-horizontal-sm" hover-class="none" open-type="chooseAvatar" @chooseavatar="choose_avatar_event" @tap="choose_avatar_event">
                                        <image :src="user_data.avatar || default_avatar" mode="widthFix" class="circle br user-avatar flex-1 flex-width"></image>
                                    </button>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>

                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">{{$t('personal.personal.gw8br3')}}<text class="form-group-tips-must">*</text></view>
                                <view class="flex-row align-c flex-1 flex-width">
                                    <input :type="application_client_type == 'weixin' ? 'nickname' : 'text'" name="nickname" :value="user_data.nickname || ''" maxlength="16" placeholder-class="cr-grey-9 tr" class="cr-base tr margin-right-sm" :placeholder="$t('personal.personal.44112i')" />
                                </view>
                            </view>

                            

                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">姓名 </view>
                                <input type="text" name="username" :value="user_data.username || ''" maxlength="20" placeholder-class="cr-grey-9" class="cr-base flex-1 flex-width tr" placeholder="请输入姓名" />
                            </view>

                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">手机 </view>
                                <input type="text" name="mobile" :value="user_data.mobile || ''" maxlength="20" placeholder-class="cr-grey-9" class="cr-base flex-1 flex-width tr" placeholder="请输入手机" />
                            </view>


                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">{{$t('personal.personal.jibx42')}}</view>
                                <view class="flex-1 flex-width flex-row jc-e align-c">
                                    <picker class="margin-right-sm wh-auto tr" name="birthday" mode="date" :value="user_data.birthday || ''" data-field="birthday" @change="select_change_event">
                                        <view :class="'picker ' + ((user_data.birthday || null) == null ? 'cr-grey' : '')">{{ user_data.birthday || $t('personal.personal.85404s') }}</view>
                                    </picker>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>

                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">{{$t('personal.personal.x2fofv')}}</view>
                                <view class="flex-row jc-e align-c flex-1 flex-width">
                                    <picker @change="select_change_event" :value="user_data.gender || ''" :range="gender_list" range-key="name" name="gender" data-field="gender" class="margin-right-sm wh-auto tr">
                                        <view class="uni-input cr-base picker">{{ gender_list[user_data.gender].name || '' }}</view>
                                    </picker>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>


                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">门店</view>
                                <view class="flex-row jc-e align-c flex-1 flex-width">
                                    <picker mode="multiSelector" :range="multi_store_range"
                                        :value="multi_store_index" range-key="label"
                                        @columnchange="store_column_change"
                                        @change="store_change_event"
                                        class="margin-right-sm wh-auto tr">
                                        <view class="uni-input cr-base picker">{{ current_store_label }}</view>
                                    </picker>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>


                            <view class="form-gorup oh flex-row jc-sb align-c">
                                <view class="form-gorup-title">岗位</view>
                                <view class="flex-row jc-e align-c flex-1 flex-width">
                                    <picker @change="job_change_event" :value="job_picker_index" :range="job_list" range-key="label" class="margin-right-sm wh-auto tr">
                                        <view class="uni-input cr-base picker">{{ (job_list.length > 0) ? job_list[job_picker_index].label : '请选择岗位' }}</view>
                                    </picker>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>


                            <view class="form-gorup oh flex-row jc-sb align-c" @click="handleApply">
                                <view class="form-gorup-title">新用户订阅</view>
                                <view class="flex-row jc-e align-c flex-1 flex-width">
                                    <text class="cr-grey margin-right-sm text-size-sm">开启后审核结果将通过微信通知您</text>
                                    <iconfont name="icon-arrow-right" size="34rpx" color="#ccc"></iconfont>
                                </view>
                            </view>
                            
                        </view>

                        <view class="bottom-fixed" :style="bottom_fixed_style">
                            <view class="bottom-line-exclude">
                                <button class="item bg-main br-main cr-white round text-size" type="default" form-type="submit" hover-class="none" :disabled="form_submit_disabled_status">{{$t('common.save')}}</button>
                            </view>
                        </view>
                    </view>
                </form>
            </block>

            <!-- 错误提示 -->
            <component-no-data :propStatus="data_list_loding_status" :propMsg="data_list_loding_msg"></component-no-data>
        </view>

        <!-- 公共 -->
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentNoData from '@/components/no-data/no-data';
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                application_client_type: app.globalData.application_client_type(),
                data_list_loding_status: 1,
                data_list_loding_msg: '',
                bottom_fixed_style: '',
                form_submit_disabled_status: false,
                default_avatar: app.globalData.data.default_user_head_src,
                user_data: {
                    username: '',
                    mobile: '',
                },
                gender_list: [],
                store_list: [],
                multi_store_range: [[], []],
                multi_store_index: [0, 0],
                job_list: [],
                tmpl_id : 'TvyPy0DLHma1UENDYIDj2YxjBwEtrdA2ivFD76Km2u4',
                job_picker_index: 0
            };
        },

        components: {
            componentCommon,
            componentNoData
        },

        computed: {
            current_store_label() {
                if (this.store_list.length === 0) return '请选择门店';
                var i = this.multi_store_index[0] || 0;
                var j = this.multi_store_index[1] || 0;
                var parent = this.store_list[i];
                var children = parent && Array.isArray(parent.children) ? parent.children : [];
                var child = children[j];
                if (parent && !child) return parent.store || parent.name || '';
                if (parent && child) return (parent.store || '') + ' - ' + (child.store || child.name || '');
                return '请选择门店';
            }
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);
        },

        onShow() {
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();

            // 数据加载
            this.init();

            // 公共onshow事件
            if ((this.$refs.common || null) != null) {
                this.$refs.common.on_show();
            }
        },

        methods: {

            handleApply(){
                uni.requestSubscribeMessage({
                    tmplIds: [this.tmpl_id],
                    success: (subRes) => {
                        console.log('订阅消息授权结果:', subRes);
                        // 通知后端给所有已授权用户发送订阅消息
                    },
                    fail: (err) => {
                        console.log('订阅消息授权失败:', err);
                        // 即使当前用户拒绝，也通知后端发给其他已授权用户
                    }
                });
            },
            // 获取数据
            init() {

                // 获取岗位列表

                
                

                var user = app.globalData.get_user_info(this, 'init');
                if (user != false) {
                    this.get_data();
                } else {
                    this.setData({
                        data_list_loding_status: 0,
                        data_list_loding_msg: this.$t('setup.setup.nwt4o1'),
                    });
                }
            },

            // 获取数据
            get_data() {
                uni.request({
                    url: app.globalData.get_request_url('index', 'personal'),
                    method: 'POST',
                    data: {lang_can_key: 'gender_list'},
                    dataType: 'json',
                    success: (res) => {
                        if (res.data.code == 0) {
                            this.setData({
                                data_list_loding_status: 3,
                                user_data: res.data.data.data || {},
                                gender_list: res.data.data.gender_list || [],
                            });
                            // 获取门店列表
                            this.member_store();
                            // 获取岗位列表
                            this.member_job();
                        } else {
                            this.setData({
                                data_list_loding_status: 0,
                                data_list_loding_msg: res.data.msg,
                            });
                        }
                    },
                    fail: () => {
                        this.setData({
                            data_list_loding_status: 2,
                            data_list_loding_msg: this.$t('common.internet_error_tips'),
                        });
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },

            // url事件
            url_event(e) {
                app.globalData.url_event(e);
            },

            // 生日、性别选择事件
            select_change_event(e) {
                var field = e.currentTarget.dataset.field;
                var key = 'user_data.' + field;
                var obj = {};
                obj[key] = e.detail.value;
                this.setData(obj);
            },

            // 门店二级联动 - 滑动列时更新第二列
            store_column_change(e) {
                var col = e.detail.column;
                var val = e.detail.value;
                var idx = this.multi_store_index.slice();
                idx[col] = val;
                if (col === 0) {
                    var parent = this.store_list[val];
                    var children = parent && Array.isArray(parent.children) ? parent.children : [];
                    var col2 = [];
                    for (var k = 0; k < children.length; k++) {
                        col2.push({ label: children[k].store || children[k].name || '' });
                    }
                    idx[1] = 0;
                    this.setData({
                        'multi_store_range[1]': col2,
                        multi_store_index: idx
                    });
                } else {
                    this.setData({ multi_store_index: idx });
                }
            },

            // 门店选择确定 - 存门店名和区域名
            store_change_event(e) {
                var idx = e.detail.value;
                var i = idx[0] || 0;
                var j = idx[1] || 0;
                var parent = this.store_list[i];

                console.log(parent.id);
                

                if (!parent) return;
                var children = Array.isArray(parent.children) ? parent.children : [];
                var child = children[j];
                var store_name = '';
                var store_id = '';
                var area_name = '';
                if (child) {
                    store_name = child.store || child.name || '';
                    store_id = child.id || child.store_id || '';
                    area_name = parent.store || parent.name || '';
                } else {
                    store_name = parent.store || parent.name || '';
                    store_id = parent.id || parent.store_id || '';
                    area_name = parent.store || parent.name || '';
                }
                this.setData({
                    multi_store_index: [i, j],
                    'user_data.store'   : store_name,
                    'user_data.area'    : area_name,
                    'user_data.store_id': store_id,
                    'user_data.area_id'   : parent.id,
                });
            },

            // 岗位选择事件 - 存岗位名
            job_change_event(e) {
                var idx = e.detail.value;
                var selected = this.job_list[idx];
                this.setData({
                    job_picker_index: idx,
                    'user_data.job': selected.job_name,
                });
            },

            // 头像事件
            choose_avatar_event(e = null) {
                let self = this;

                // #ifndef APP
                // 如果是微信/支付宝小程序，直接使用其API（不需要权限弹窗）
                let arr = ['weixin', 'alipay'];
                if (arr.indexOf(this.application_client_type) != -1) {
                    if(e !== null) {
                        let temp_url = e.detail.avatarUrl;
                        if(this.application_client_type == 'alipay') {
                            // 支付宝如果是临时文件走文件上传，普通图片地址走表单
                            if(temp_url.substr(-6) == '.image') {
                                self.upload_handle(temp_url, self);
                            } else {
                                self.upload_url_handle(temp_url, self);
                            }
                        } else {
                            self.upload_handle(temp_url, self);
                        }
                    }
                } else {
                    uni.chooseImage({
                        count: 1,
                        success(res) {
                            if (res.tempFilePaths.length > 0) {
                                self.upload_handle(res.tempFilePaths[0], self);
                            }
                        },
                    });
                }
                // #endif

                // App端先显示权限选择弹窗
                // #ifdef APP
                uni.showActionSheet({
                    title: self.$t('common.choice_image_source_text'),
                    itemList: [self.$t('common.camera_text'), self.$t('common.album_choice_text')],
                    success: (res) => {
                        if(res.tapIndex == 0) {
                            var type = 'camera';
                            var title = self.$t('common.need_camera_power_text');
                            var msg = self.$t('common.camera_get_access_text');
                        } else {
                            var type = 'album';
                            var title = self.$t('common.need_album_power_text');
                            var msg = self.$t('common.album_get_access_text');
                        }
                        uni.showModal({
                        	title: title,
                        	content: msg,
                            cancelText: self.$t('common.cancel'),
                            confirmText: self.$t('common.confirm'),
                        	success: function (res) {
                        		if (res.confirm) {
                                    self.choose_image_handle(type, self);
                        		}
                        	}
                        });
                    }
                });
                // #endif
            },

            // 打开图片选择
            choose_image_handle(type, self) {
                uni.chooseImage({
                    sourceType: [type],
                    count: 1,
                    success(res) {
                        if (res.tempFilePaths.length > 0) {
                            self.upload_handle(res.tempFilePaths[0], self);
                        }
                    },
                    fail(err) {
                        // 用户拒绝权限或取消操作
                        if (err.errMsg && err.errMsg.indexOf('cancel') === -1) {
                            uni.showModal({
                                title: self.$t('common.power_refuse_text'),
                                content: (type == 'camera') ? self.$t('common.camera_error_text') : self.$t('common.album_error_text'),
                                showCancel: false
                            });
                        }
                    }
                });
            },

            // 上传处理
            upload_handle(image, self) {
                uni.uploadFile({
                    url: app.globalData.get_request_url('useravatarupload', 'personal'),
                    filePath: image,
                    name: 'file',
                    formData: {},
                    success: function (res) {
                        if (res.statusCode == 200) {
                            var data = typeof res.data == 'object' ? res.data : JSON.parse(res.data);
                            if (data.code == 0) {
                                self.setData({ 'user_data.avatar': data.data });
                            } else {
                                app.globalData.showToast(data.msg);
                            }
                        }
                    },
                });
            },
            
            // form上传url
            upload_url_handle(image, self) {
                uni.showLoading({
                    title: this.$t('common.upload_in_text'),
                });
                uni.request({
                    url: app.globalData.get_request_url('useravatarupload', 'personal'),
                    method: 'POST',
                    data: {file: image},
                    dataType: 'json',
                    success: (res) => {
                        uni.hideLoading();
                        if (res.data.code == 0) {
                            self.setData({ 'user_data.avatar': res.data.data });
                        } else {
                            app.globalData.showToast(res.data.msg);
                        }
                    },
                    fail: () => {
                        uni.hideLoading();
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },

            // 数据提交
            form_submit(e) {
                // 表单数据（form submit 会自动带回 name 属性的 input 值）
                var form_data = e.detail.value || {};
                // 头像
                form_data['avatar'] = this.user_data.avatar || '';
                // 生日
                form_data['birthday'] = this.user_data.birthday || '';
                // 性别
                form_data['gender'] = this.user_data.gender || 0;
                // 姓名：优先使用表单回传的值，如果为空再用 user_data
                // 门店 + 区域：user_data 里已经是实际 ID，直接用
                form_data['store'] = this.user_data.store || '';
                form_data['area']  = this.user_data.area || '';
				
				
                // 岗位：存岗位名
                form_data['job'] = this.user_data.job || '';
				
				form_data['store_id'] = this.user_data.store_id || '';
				form_data['area_id'] = this.user_data.area_id || '';
                
                
                //console.log('form_data:', form_data);



                if ((form_data['username'] || '') == '') {
                    form_data['username'] = this.user_data.username || '';
                }
                // 手机号：优先使用表单回传的值，如果为空再用 user_data
                if ((form_data['mobile'] || '') == '') {
                    form_data['mobile'] = this.user_data.mobile || '';
                }

                if(form_data['username'].length < 1 ){
                    app.globalData.showToast('姓名不能为空');
                    return;
                }
                
                

                if(form_data['mobile'].length < 11){
                    app.globalData.showToast('手机号格式错误 请输入11位手机号');
                    return;
                }

                
             //console.log('form_data:', this.user_data.store_id );
                 //return;

                // 数据保存
                this.setData({
                    form_submit_disabled_status: true,
                });
                uni.showLoading({
                    title: this.$t('common.processing_in_text'),
                });
                uni.request({
                    url: app.globalData.get_request_url('save', 'personal'),
                    method: 'POST',
                    data: form_data,
                    dataType: 'json',
                    success: (res) => {

                        

                        uni.hideLoading();
                        this.setData({
                            form_submit_disabled_status: false,
                        });
                        if (res.data.code == 0) {
                            uni.setStorageSync(app.globalData.data.cache_user_info_key, res.data.data);
                            app.globalData.showToast(res.data.msg, 'success');
                            setTimeout(function () {
                                uni.navigateBack();
                            }, 1000);
                        }else if(res.data.code == 1){
                            // 请求用户订阅"审核通过通知"消息模板，并通知后端群发给所有已授权用户
                            
                            var applicant = form_data['username'] || '申请人';
                            this.send_subscribe_msg(this.tmpl_id, applicant);
                            app.globalData.showToast('请等待申请通过!');
                            
                            setTimeout(function () {
                                uni.navigateBack();
                            }, 2000);
                            
                            
                            return;
                        }
                        else {
                            if (app.globalData.is_login_check(res.data)) {
                                app.globalData.showToast(res.data.msg);
                            } else {
                                app.globalData.showToast(this.$t('common.sub_error_retry_tips'));
                            }
                        }
                    },
                    fail: () => {
                        uni.hideLoading();
                        this.setData({
                            form_submit_disabled_status: false,
                        });
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },

            // 通知后端给所有已授权微信用户发送订阅消息
            send_subscribe_msg(tmpl_id, applicant) {
                uni.request({
                    url: app.globalData.get_request_url('sendSubscribeMsg', 'Profession'),
                    method: 'POST',
                    data: {
                        tmpl_id: tmpl_id,
                        thing5: applicant,                          // 申请人
                        thing3: '有新的申请待审核，请及时处理',          // 温馨提示
                    },
                    dataType: 'json',
                    success: (res) => {
                        console.log('群发订阅消息结果:', res.data);
                    },
                    fail: (err) => {
                        console.log('群发订阅消息失败:', err);
                    }
                });
            },

            member_store(){
                uni.request({
                    url: app.globalData.get_request_url('index', 'DailyApi'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        if (res.data.code == 0) {
                            var tree = res.data.data || [];
                            if (!Array.isArray(tree)) {
                                if (tree && tree.list && Array.isArray(tree.list)) tree = tree.list;
                                else tree = [];
                            }
                            // 构建两列：第一列区域，第二列该区域下门店
                            var col1 = [];
                            var col2 = [];
                            if (tree.length > 0) {
                                for (var i = 0; i < tree.length; i++) {
                                    col1.push({ label: tree[i].store || tree[i].name || tree[i].title || '' });
                                }
                                var first = tree[0];
                                var children = Array.isArray(first.children) ? first.children : [];
                                for (var j = 0; j < children.length; j++) {
                                    col2.push({ label: children[j].store || children[j].name || children[j].title || '' });
                                }
                            }

                            // 根据 user_data.store 找到默认选中项
                            var sel_i = 0;
                            var sel_j = 0;
                            var user_store = this.user_data.store || null;
                            if (user_store != null && tree.length > 0) {
                                for (var a = 0; a < tree.length; a++) {
                                    var ch = Array.isArray(tree[a].children) ? tree[a].children : [];
                                    for (var b = 0; b < ch.length; b++) {
                                        if (ch[b].store == user_store || ch[b].name == user_store ||
                                            ch[b].store_name == user_store) {
                                            sel_i = a;
                                            sel_j = b;
                                            // 重置 col2 为对应区域的子列
                                            col2 = [];
                                            for (var c = 0; c < ch.length; c++) {
                                                col2.push({ label: ch[c].store || ch[c].name || '' });
                                            }
                                            break;
                                        }
                                    }
                                    if (sel_j > 0) break;
                                }
                            }

                            this.setData({
                                store_list: tree,
                                multi_store_range: [col1, col2],
                                multi_store_index: [sel_i, sel_j]
                            });
                        } else {
                            app.globalData.showToast(res.data.msg);
                        }
                    },
                    fail: () => {
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            },
            member_job(){
                uni.request({
                    url: app.globalData.get_request_url('Member_job', 'personal'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        console.log('member_job res:', res.data);
                        if (res.data.code == 0) {
                            var raw_list = res.data.data || [];
                            console.log('raw_job_list:', raw_list);
                            // 兼容多种字段名，统一映射为 {job_name, label}
                            var job_list = [];
                            for (var j = 0; j < raw_list.length; j++) {
                                var item = raw_list[j];
                                var job_name = item.name || item.title || item.job_name || item.position || item.label || item.text || item.job || '';
                                job_list.push({
                                    job_name: job_name,
                                    label: job_name
                                });
                            }
                            console.log('job_list mapped:', job_list);
                            console.log('user_data 完整对象:', JSON.stringify(this.user_data));
                            console.log('user_data 所有 keys:', Object.keys(this.user_data));
                            // 找到 user_data.job 对应的索引
                            var job_index = 0;
                            // 先暴力扫描 user_data 所有字段，找出值包含 "中药抓药员" 或有岗位特征的
                            var user_job = null;
                            var ud = this.user_data;
                            // 常见岗位字段名，按优先级排列
                            var possible_keys = ['job', 'job_name', 'position', 'job_title', 'job_name_text', 'job_id', 'position_id', 'job_text', 'staff_job', 'staff_position', 'role', 'role_name', 'duty', 'post', 'post_name', 'zhigang'];
                            for (var k = 0; k < possible_keys.length; k++) {
                                if (ud[possible_keys[k]] !== undefined && ud[possible_keys[k]] !== null && ud[possible_keys[k]] !== '') {
                                    user_job = ud[possible_keys[k]];
                                    console.log('命中岗位字段:', possible_keys[k], '=', user_job);
                                    break;
                                }
                            }
                            // 如果还没找到，遍历所有 key 看哪个 value 包含 "药" 或 "员"
                            if (user_job == null) {
                                for (var all_key in ud) {
                                    var val = ud[all_key];
                                    if (typeof val === 'string' && (val.indexOf('药') > -1 || val.indexOf('员') > -1 || val.indexOf('岗') > -1 || val.indexOf('抓') > -1)) {
                                        user_job = val;
                                        console.log('遍历猜中岗位字段:', all_key, '=', val);
                                        break;
                                    }
                                }
                            }
                            console.log('实际匹配的 user_job 值:', user_job);
                            if (user_job != null && job_list.length > 0) {
                                var user_job_clean = String(user_job).trim();
                                for (var i = 0; i < job_list.length; i++) {
                                    var list_name = String(job_list[i].job_name || job_list[i].label).trim();
                                    if (list_name == user_job_clean) {
                                        job_index = i;
                                        break;
                                    }
                                }
                                if (job_index == 0 && user_job_clean) {
                                    for (var j = 0; j < job_list.length; j++) {
                                        var j_name = String(job_list[j].job_name || job_list[j].label).trim();
                                        if (j_name.indexOf(user_job_clean) > -1 || user_job_clean.indexOf(j_name) > -1) {
                                            job_index = j;
                                            break;
                                        }
                                    }
                                }
                            }
                            console.log('最终 job_index =', job_index, '选中的岗位:', job_list[job_index] ? job_list[job_index].label : 'none');
                            if (job_list.length > 0) {
                                // 用路径更新，避免替换整个 user_data 导致输入框被重置
                                this.setData({
                                    'user_data.job': job_list[job_index].job_name,
                                    job_list: job_list,
                                    job_picker_index: job_index,
                                });
                            } else {
                                this.setData({
                                    job_list: job_list,
                                    job_picker_index: 0,
                                });
                            }
                        } else {
                            app.globalData.showToast(res.data.msg);
                        }
                    },
                    fail: () => {
                        app.globalData.showToast(this.$t('common.internet_error_tips'));
                    },
                });
            }
        },
    };
</script>
<style>
    @import './personal.css';
    
    /* 权限说明弹窗样式 */
    .permission-modal-mask {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background-color: rgba(0, 0, 0, 0.5);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 9999;
    }
    
    .permission-modal {
        width: 80%;
        max-width: 600rpx;
        background-color: #fff;
        border-radius: 16rpx;
        overflow: hidden;
        animation: fadeIn 0.3s ease;
    }
    
    .permission-modal-title {
        padding: 40rpx 30rpx 20rpx;
        font-size: 36rpx;
        font-weight: bold;
        text-align: center;
        color: #333;
    }
    
    .permission-modal-content {
        padding: 20rpx 30rpx 40rpx;
        font-size: 28rpx;
        line-height: 1.5;
        color: #666;
        text-align: center;
    }
    
    .permission-modal-buttons {
        display: flex;
        border-top: 1rpx solid #eee;
    }
    
    .permission-btn {
        flex: 1;
        height: 88rpx;
        line-height: 88rpx;
        font-size: 32rpx;
        background: none;
        border-radius: 0;
        margin: 0;
        position: relative;
    }
    
    .permission-btn::after {
        border: none;
    }
    
    .permission-btn.cancel {
        color: #666;
        border-right: 1rpx solid #eee;
    }
    
    .permission-btn.confirm {
        color: #007aff;
    }
    
    @keyframes fadeIn {
        from {
            opacity: 0;
            transform: scale(0.9);
        }
        to {
            opacity: 1;
            transform: scale(1);
        }
    }
</style>