<template>
    <view :class="theme_view" class="chat-page">
        <!-- 顶部导航 -->
        <view class="chat-nav" :style="'padding-top:' + status_bar_height + 'px;'">
            <view class="chat-nav-inner">
                <view class="chat-nav-back" @tap="goBack">
                    <iconfont name="icon-arrow-left" size="40rpx" color="#1f2937"></iconfont>
                </view>
                <view class="chat-nav-title">AI 智能客服</view>
            </view>
        </view>

        <view class="chat-body" :style="'padding-top:' + nav_px + 'px;'">
            <scroll-view
                :scroll-y="true"
                :scroll-top="scrollTop"
                :scroll-with-animation="true"
                class="chat-scroll"
                :style="'height:' + scroll_height + 'px;'"
            >
                <view class="chat-list">
                    <view v-if="message_list.length === 0" class="chat-welcome">
                        <view class="chat-welcome-avatar">
                            <iconfont name="icon-doctor" size="64rpx" color="#fff"></iconfont>
                        </view>
                        <view class="chat-welcome-title">AI 智能客服</view>
                        <view class="chat-welcome-desc">您好，我是 AI 助手，可以帮您解答问题</view>
                        <view v-if="quick_questions.length > 0" class="chat-quick">
                            <view
                                v-for="(q, i) in quick_questions"
                                :key="i"
                                class="chat-quick-item"
                                @tap="sendQuick(q)"
                            >{{ q }}</view>
                        </view>
                    </view>
                    
                    <block v-for="(msg, index) in message_list" :key="index">
                        <view v-if="msg.role === 'user'" class="chat-msg chat-msg-user">
                            <view class="chat-msg-bubble user">{{ msg.content }}</view>
                        </view>
                        <view v-else class="chat-msg chat-msg-ai">
                            <view class="chat-msg-avatar">
                                <iconfont name="icon-doctor" size="36rpx" color="#fff"></iconfont>
                            </view>
                            <view class="chat-msg-bubble ai">
                                <view v-if="msg.loading" class="chat-loading">
                                    <view class="dot dot1"></view>
                                    <view class="dot dot2"></view>
                                    <view class="dot dot3"></view>
                                </view>
                                <text v-else>{{ msg.content }}</text>
                                <view v-if="msg.error" class="chat-msg-error">{{ msg.error }}</view>
                            </view>
                        </view>
                    </block>
                </view>
            </scroll-view>

            <view class="chat-input-bar">
                <input
                    v-model="inputValue"
                    class="chat-input"
                    placeholder="请输入您的问题..."
                    confirm-type="send"
                    :adjust-position="true"
                    @confirm="sendMessage"
                />
                <view class="chat-send-btn" :class="{ disabled: sending || !inputValue.trim() }" @tap="sendMessage">发送</view>
            </view>
        </view>
    </view>
</template>

<script>
    var app = getApp();

    export default {
        data() {
            return {
                theme_view: '',
                theme_color: '',
                status_bar_height: parseInt(app.globalData.get_system_info('statusBarHeight', 0, true)),
                nav_px: 0,
                scroll_height: 0,
                message_list: [],
                inputValue: '',
                sending: false,
                scrollTop: 0,
                session_id: '',
                quick_questions: ['你好', '有什么可以帮助我', '介绍一下你们产品'],
            };
        },

        onLoad(params) {
            this.session_id = 's_' + Date.now() + '_' + Math.floor(Math.random() * 10000);
        },

        onReady() {
            var sys = app.globalData.get_system_info('windowHeight', 667, true);
            var navPx = this.status_bar_height + 44;
            // 输入栏高度（含内边距与底部安全区）
            var inputPx = uni.upx2px(112);
            this.nav_px = navPx;
            // 预留 24px 供键盘弹起时的缓冲
            this.scroll_height = sys - navPx - inputPx - 24;
        },

        methods: {
            goBack() {
                app.globalData.page_back_prev_event();
            },

            sendQuick(q) {
                this.inputValue = q;
                this.sendMessage();
            },

            sendMessage() {
                var text = (this.inputValue || '').trim();
                if (!text || this.sending) return;

                this.message_list.push({ role: 'user', content: text });
                var aiLoading = { role: 'ai', content: '', loading: true };
                this.message_list.push(aiLoading);
                this.inputValue = '';
                this.sending = true;
                this.scrollToBottom();

                var self = this;
                console.log('AIModel chat request:', { message: text, session_id: this.session_id });
                uni.request({
                    url: app.globalData.get_request_url('chat', 'index', 'aimodel'),
                    method: 'POST',
                    timeout: 60000,
                    data: {
                        message: text,
                        session_id: this.session_id,
                    },
                    dataType: 'json',
                    success: function(res) {
                        console.log('AIModel chat response:', res.data);
                        var d = res.data || {};
                        var reply = self.extractReply(d);
                        aiLoading.loading = false;
                        aiLoading.content = reply;

                        if (d.data && d.data.session_id) {
                            self.session_id = d.data.session_id;
                        }
                    },
                    fail: function(err) {
                        console.log('AIModel chat fail:', err);
                        aiLoading.loading = false;
                        aiLoading.error = '请求失败：' + (err.errMsg || '网络异常');
                    },
                    complete: function() {
                        self.sending = false;
                        self.scrollToBottom();
                    }
                });
            },

            extractReply(d) {
                if (!d) return '';
                if (d.code == 0 || d.code === undefined) {
                    var data = d.data;
                    if (data === null || data === undefined) {
                        if (typeof d.msg === 'string') return d.msg;
                        return '';
                    }
                    if (typeof data === 'string') return data;
                    if (typeof data === 'object') {
                        return data.reply
                            || data.content
                            || data.answer
                            || data.message
                            || data.text
                            || JSON.stringify(data);
                    }
                    return String(data);
                }
                return d.msg || '抱歉，暂时无法回答您的问题';
            },

            scrollToBottom() {
                var self = this;
                uni.nextTick(function() {
                    self.scrollTop = self.scrollTop + 9999;
                });
            },
        }
    };
</script>

<style>
    /* 页面骨架 */
    .chat-page {
        height: 100vh;
        overflow: hidden;
        background: #f5f6f8;
    }

    /* 顶部导航 */
    .chat-nav {
        position: fixed;
        left: 0;
        right: 0;
        top: 0;
        z-index: 10;
        background: #fff;
        border-bottom: 1rpx solid #f0f1f3;
    }
    .chat-nav-inner {
        position: relative;
        height: 88rpx;
        display: flex;
        align-items: center;
        padding: 0 24rpx;
    }
    .chat-nav-back {
        width: 60rpx;
        height: 60rpx;
        display: flex;
        align-items: center;
        justify-content: flex-start;
        z-index: 2;
    }
    .chat-nav-title {
        position: absolute;
        left: 0;
        right: 0;
        text-align: center;
        font-size: 32rpx;
        font-weight: 600;
        color: #1f2937;
        letter-spacing: 1rpx;
    }

    /* 聊天区域 */
    .chat-body {
        height: 100%;
        display: flex;
        flex-direction: column;
        box-sizing: border-box;
    }
    .chat-scroll {
        background: #f5f6f8;
    }
    .chat-list {
        padding: 28rpx 28rpx 20rpx;
        box-sizing: border-box;
    }

    /* 欢迎态 */
    .chat-welcome {
        padding: 30rpx 0 20rpx;
        display: flex;
        flex-direction: column;
        align-items: center;
    }
    .chat-welcome-avatar {
        width: 132rpx;
        height: 132rpx;
        border-radius: 50%;
        background: linear-gradient(135deg, #4fd1c5 0%, #0e9f8e 100%);
        display: flex;
        align-items: center;
        justify-content: center;
        box-shadow: 0 10rpx 26rpx rgba(14, 159, 142, 0.28);
    }
    .chat-welcome-title {
        font-size: 34rpx;
        font-weight: 600;
        color: #1f2937;
        margin-top: 26rpx;
    }
    .chat-welcome-desc {
        font-size: 25rpx;
        color: #9aa0a6;
        margin-top: 12rpx;
        text-align: center;
        line-height: 1.6;
    }
    .chat-quick {
        margin-top: 40rpx;
        width: 100%;
        display: flex;
        flex-wrap: wrap;
        gap: 18rpx;
        justify-content: center;
    }
    .chat-quick-item {
        padding: 16rpx 30rpx;
        background: #fff;
        border-radius: 40rpx;
        font-size: 25rpx;
        color: #0e9f8e;
        border: 1rpx solid #d9f2ee;
        box-shadow: 0 2rpx 8rpx rgba(14, 159, 142, 0.06);
    }

    /* 消息 */
    .chat-msg {
        margin-bottom: 32rpx;
        display: flex;
    }
    .chat-msg-user { justify-content: flex-end; }
    .chat-msg-ai { justify-content: flex-start; align-items: flex-start; }

    .chat-msg-avatar {
        width: 68rpx;
        height: 68rpx;
        border-radius: 50%;
        background: linear-gradient(135deg, #4fd1c5 0%, #0e9f8e 100%);
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 18rpx;
        flex-shrink: 0;
    }
    .chat-msg-bubble {
        max-width: 68%;
        padding: 22rpx 28rpx;
        border-radius: 20rpx;
        font-size: 28rpx;
        line-height: 1.65;
        word-break: break-all;
        white-space: pre-wrap;
    }
    .chat-msg-bubble.user {
        background: linear-gradient(135deg, #4fd1c5 0%, #0e9f8e 100%);
        color: #fff;
        border-top-right-radius: 6rpx;
        box-shadow: 0 6rpx 16rpx rgba(14, 159, 142, 0.25);
    }
    .chat-msg-bubble.ai {
        background: #fff;
        color: #2b2f33;
        border-top-left-radius: 6rpx;
        box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.05);
    }

    .chat-loading { display: flex; align-items: center; gap: 10rpx; padding: 6rpx 0; }
    .chat-loading .dot {
        width: 12rpx; height: 12rpx; border-radius: 50%;
        background: #b6bcc4; animation: blink 1.2s infinite;
    }
    .chat-loading .dot2 { animation-delay: 0.2s; }
    .chat-loading .dot3 { animation-delay: 0.4s; }
    @keyframes blink { 0%, 80%, 100% { opacity: 0.2; } 40% { opacity: 1; } }

    .chat-msg-error { font-size: 22rpx; color: #f55; margin-top: 8rpx; }

    /* 输入栏 */
    .chat-input-bar {
        display: flex;
        align-items: center;
        padding: 16rpx 24rpx;
        padding-bottom: calc(16rpx + env(safe-area-inset-bottom));
        background: #fff;
        border-top: 1rpx solid #eef0f2;
        gap: 16rpx;
    }
    .chat-input {
        flex: 1;
        height: 72rpx;
        background: #f2f4f6;
        border-radius: 36rpx;
        padding: 0 30rpx;
        font-size: 28rpx;
        color: #2b2f33;
    }
    .chat-send-btn {
        padding: 0 38rpx;
        height: 72rpx;
        line-height: 72rpx;
        text-align: center;
        background: linear-gradient(135deg, #4fd1c5 0%, #0e9f8e 100%);
        color: #fff;
        font-size: 28rpx;
        font-weight: 500;
        border-radius: 36rpx;
        flex-shrink: 0;
        box-shadow: 0 4rpx 12rpx rgba(14, 159, 142, 0.28);
    }
    .chat-send-btn.disabled {
        background: #dfe3e8;
        color: #fff;
        box-shadow: none;
    }
</style>
