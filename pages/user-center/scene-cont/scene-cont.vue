<template>
    <view class="scene-page">
        <!-- 加载中 -->
        <view v-if="load_status == 0" class="loading-content">
            <text class="loading-text">加载中...</text>
        </view>

        <!-- 数据列表 -->
        <block v-else>
            <view v-if="data_list.length > 0" class="section-list bg-white">
                <view v-for="(item, index) in data_list" :key="index" class="section-item">
                    <!-- 行标题 -->
                    <view class="section-row flex-row jc-sb align-c" @tap="toggle_item" :data-index="index">
                        <text class="section-title">{{ item.name || item.title || '未命名' }}</text>
                        <text class="section-arrow">{{ item._expanded ? '∨' : '∧' }}</text>
                    </view>

                    <!-- 展开内容 -->
                    <view v-if="item._expanded" class="section-body">
                        <!-- 详情字段 -->
                        <!-- <view class="detail-wrap">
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

                    <!-- 分隔线 -->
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
                params_id: '',
            };
        },

        onLoad(options) {
            this.setData({
                common_static_url: app.globalData.get_static_url('common'),
            });
            // 接收从 manage 页面传过来的 id
            if (options && options.id) {
                this.setData({ params_id: options.id });
            }
            this.init();
        },

        onPullDownRefresh() {
            this.init();
        },

        methods: {
            init() {

				console.log(this.params_id);

                uni.request({
                    url : app.globalData.get_request_url('list', 'scenever'),
                    method : 'POST',
                    data: {
                        power_id : this.params_id,
                    },
                    dataType: 'json',
                    success: (res) => {
                        uni.stopPullDownRefresh();
                        console.log('/scenever/list 完整响应:', JSON.stringify(res.data));
                        if (res.data.code == 0) {
                            var payload = res.data.data || {};
                            var list = this.parse_list(payload);
                            console.log('/scenever/list 解析后列表:', list);

                            // 创建新数组引用触发更新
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
                        uni.stopPullDownRefresh();
                        console.log('/scenever/list 请求失败:', err);
                        this.setData({ load_status: 1 });
                        app.globalData.showToast('网络请求失败');
                    },
                });
            },


			// 操作按钮点击事件
            handle_input(e) {
                var item = e.currentTarget.dataset.item;
                console.log('点击操作按钮:', item);
                // 这里可以添加实际的操作逻辑，例如跳转页面、发送请求等

				var url = '/pages/user-center/scene-cont/' + item.urler + '/' + item.urler + '?scene_id=' + item.scene_id + '&sname=' + item.sname;
                //console.log(url);
                uni.navigateTo({ url: url });
            },

            // 解析接口返回数据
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
                // 为每项添加展开状态
                list = list.map(function(item) {
                    item._expanded = false;
                    return item;
                });
                return list;
            },

            toggle_item(e) {
                var index = e.currentTarget.dataset.index;
                var list = this.data_list;
                list[index]._expanded = !list[index]._expanded;
                // 创建新数组引用触发视图更新
                var newList = [];
                for (var i = 0; i < list.length; i++) {
                    newList.push(list[i]);
                }
                this.setData({ data_list: newList });
            },
        },
    };
</script>

<style>
    .scene-page {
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

    /* 分组列表 */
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

</style>
