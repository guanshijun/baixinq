<template>
    <view class="manage-page">
        <!-- 加载中 -->
        <view v-if="load_status == 0" class="loading-content">
            <text class="loading-text">加载中...</text>
        </view>

        <!-- 数据列表 -->
        <block v-else>
            <view v-if="data_list.length > 0" class="section-list bg-white">

                <view v-for="(item, index) in data_list" :key="index" class="section-item" @tap="url_input(item)">
                    <!-- 行标题 -->
                    <view class="section-row flex-row jc-sb align-c" @tap="toggle_item" :data-index="index">
                        <text class="section-title">{{ item.name || item.title || '未命名' }}</text>
                        <text class="section-arrow">{{ item._expanded ? '∨' : '∧' }}</text>
                    </view>
                    
                    <!-- 展开内容 -->
                    <view v-if="item._expanded" class="section-body"  >
                        <!-- 描述等字段 -->
                        <!-- <view v-if="item_has_detail(item)" class="detail-wrap">
                            <view v-if="(item.describe || item.desc || item.description || null) != null" class="detail-desc">
                                {{ item.describe || item.desc || item.description }}
                            </view>
                            <view v-if="(item.code || item.sn || null) != null" class="detail-row">
                                <text class="detail-label">编号：</text>
                                <text class="detail-value">{{ item.code || item.sn }}</text>
                            </view>
                            <view v-if="(item.sort || item.order || null) != null" class="detail-row">
                                <text class="detail-label">排序：</text>
                                <text class="detail-value">{{ item.sort || item.order }}</text>
                            </view>
                            <view v-if="(item.status || null) != null" class="detail-row">
                                <text class="detail-label">状态：</text>
                                <text :class="'status-tag ' + (item.status == 1 ? 'status-active' : 'status-disabled')">
                                    {{ item.status == 1 ? '启用' : '禁用' }}
                                </text>
                            </view>
						 </view> -->
						
                        <!-- 操作按钮：每行2条 -->
                        <view class="action-bar">
                            <view v-for="(value, vIdx) in item.er_power" :key="vIdx" class="action-btn" :class="{ 'action-btn-left': vIdx % 2 === 0, 'action-btn-right': vIdx % 2 === 1 }" @tap="handle_input" :data-item="value">
                                <text class="action-text">{{ value.title }}</text>
                            </view>
                        </view>

                    </view>

                    <!-- 分隔线（除了最后一项） -->
                    <view v-if="index < data_list.length - 1" class="divider-line"></view>
                    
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
                common_static_url: '',
            };
        },

        onLoad() {
            this.setData({
                common_static_url: app.globalData.get_static_url('common'),
            });
            this.init();
            this.get_data();
        },

        onPullDownRefresh() {
            this.init();
        },

        methods: {
            init() {
                uni.request({
                    url: app.globalData.get_request_url('list', 'power'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        uni.stopPullDownRefresh();
                        // 打印返回数据便于调试
                        
                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            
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
                            list = list.map(function(item) {
                                item._expanded = false;
                                return item;
                            });
                            console.log('/power/list 解析后列表:', list);
                            this.setData({
                                data_list: list,
                                load_status: 1,
                            });
                        } else {
                            this.setData({ load_status: 1 });
                            app.globalData.showToast(res.data.msg || '获取数据失败');
                        }
                    },
                    fail: () => {
                        uni.stopPullDownRefresh();
                        this.setData({ load_status: 1 });
                        app.globalData.showToast('网络请求失败');
                    },
                });
            },

            get_data() {
                uni.request({
                    url: app.globalData.get_request_url('center', 'user'),
                    method: 'POST',
                    data: {},
                    dataType: 'json',
                    success: (res) => {
                        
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

            // 判断是否有详情内容
            item_has_detail(item) {
                return item && (
                    item.describe || item.desc || item.description ||
                    item.code || item.sn ||
                    item.sort || item.order ||
                    (item.status != null)
                );
            },

            toggle_item(e) {
                var index = e.currentTarget.dataset.index;
                var list = this.data_list.slice();
                list[index]._expanded = !list[index]._expanded;
                this.setData({ data_list: list });
            },
            url_input(item) {
                
                if(item.id == 659){
                    var url = '/pages/user-center/scene-cont/scene-cont?id=' + item.id;
                    uni.navigateTo({ url: url });    
                }

            },

            handle_input(e) {
                var item = e.currentTarget.dataset.item;
                app.globalData.showToast('跳转到录入页面');
                var url = '/pages/user-center/' + item.url + '/' + item.url + '?id=' + item.power_id;
                console.log(url);
                uni.navigateTo({ url: url });
            },

            handle_statistics(e) {
                var item = e.currentTarget.dataset.item;
                app.globalData.showToast('跳转到统计页面');
                // uni.navigateTo({ url: '/pages/...?id=' + item.id });
            },
        },
    };
</script>

<style>
    .manage-page {
        min-height: 100vh;
        background: #f5f5f5;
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

    /* 分组列表（整体白色背景） */
    .section-list {
        border-top: 1rpx solid #eee;
        border-bottom: 1rpx solid #eee;
    }
    .section-item {
        background: #fff;
    }

    /* 行标题 */
    .section-row {
        padding: 36rpx 32rpx;
    }
    .section-title {
        font-size: 32rpx;
        color: #333;
        flex: 1;
    }
    .section-arrow {
        font-size: 28rpx;
        color: #999;
        margin-left: 20rpx;
    }

    /* 分隔线 */
    .divider-line {
        height: 1rpx;
        background: #eee;
        margin-left: 32rpx;
    }

    /* 展开内容 */
    .section-body {
        background: #fff;
        border-top: 1rpx solid #eee;
    }

    /* 详情字段 */
    .detail-wrap {
        padding: 24rpx 32rpx;
        background: #fafafa;
    }
    .detail-desc {
        font-size: 26rpx;
        color: #666;
        line-height: 1.6;
        margin-bottom: 16rpx;
    }
    .detail-row {
        display: flex;
        padding: 8rpx 0;
        font-size: 24rpx;
    }
    .detail-label {
        color: #999;
        width: 120rpx;
        flex-shrink: 0;
    }
    .detail-value {
        color: #333;
        flex: 1;
    }
    .status-tag {
        display: inline-block;
        font-size: 22rpx;
        padding: 4rpx 16rpx;
        border-radius: 4rpx;
    }
    .status-active {
        background: rgba(26, 173, 25, 0.1);
        color: #1AAD19;
    }
    .status-disabled {
        background: rgba(153, 153, 153, 0.1);
        color: #999;
    }

    /* 操作按钮区 - 每行2条 */
    .action-bar {
        display: flex;
        flex-wrap: wrap;
        background: #fff;
    }
    .action-btn {
        width: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 28rpx 0;
        box-sizing: border-box;
        border-bottom: 1rpx solid #eee;
    }
    /* 偶数项（左列）右侧有分隔线 */
    .action-btn-left {
        border-right: 1rpx solid #eee;
    }
    .action-text {
        font-size: 28rpx;
        color: #333;
    }
    .action-btn-left .action-text {
        color: #1677ff;
    }
    .action-btn-right .action-text {
        color: #fa8c16;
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
</style>
