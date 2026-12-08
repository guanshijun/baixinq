<template>
	<view class="dp-page">
		<!-- 顶部说明 -->
		<view class="dp-banner">
			<text class="dp-banner-icon">🌟</text>
			<view class="dp-banner-text">
				<view class="dp-banner-title">表扬门店</view>
				<view class="dp-banner-desc">选择表现优秀的门店，写下你的表扬</view>
			</view>
		</view>

		<!-- 表单 -->
		<view class="dp-form">
			<!-- 门店选择（二级联动 picker） -->
			<view class="dp-row">
				<text class="dp-label">表扬门店</text>
				<picker mode="multiSelector" :range="multi_store_range"
					:value="multi_store_index" @columnchange="column_change"
					@change="multi_store_change">
					<view class="dp-picker-value">
						<text v-if="store_list.length === 0" class="dp-placeholder">门店加载中...</text>
						<text v-else>{{ current_store_label }}</text>
						<text class="dp-picker-arrow">›</text>
					</view>
				</picker>
			</view>

			<!-- 所属区域（自动带出，只读） -->
			<view class="dp-row" v-if="current_area_name">
				<text class="dp-label">所属区域</text>
				<view class="dp-readonly">{{ current_area_name }}</view>
			</view>

			<!-- 表扬内容 -->
			<view class="dp-textarea-wrap">
				<view class="dp-textarea-head">
					<text class="dp-label">表扬内容</text>
					<text class="dp-word-count">{{ content.length }}/200</text>
				</view>
				<textarea class="dp-textarea" v-model="content" maxlength="200"
					placeholder="请描述该门店值得表扬的地方，如服务态度、商品陈列、团队协作等..."
					placeholder-class="dp-placeholder" />
			</view>

			<!-- 快捷标签 -->
			<view class="dp-tags">
				<view class="dp-tag" v-for="(tag, i) in tag_list" :key="i"
					:class="{ 'dp-tag-active': tag.active }" @tap="add_tag(tag.name)">
					{{ tag.name }}
				</view>
			</view>

			<!-- 5个星评价：默认 1 星（1分），点亮一颗加1分 -->
			<view class="dp-row dp-rating-row">
				<text class="dp-label">评价等级</text>
				<view class="dp-rating">
					<view class="dp-rating-item" v-for="n in star_list" :key="n" @tap="rating = n">
						<uni-icons type="star-filled" size="30"
							:color="n <= rating ? '#ffb400' : '#dcdfe6'"></uni-icons>
					</view>
					<text class="dp-rating-score" v-if="rating > 0">+{{ rating }}分</text>
				</view>
			</view>

		</view>

		<!-- 提交按钮 -->
		<view class="dp-footer">
			<button class="dp-submit" :disabled="submitting" @tap="submit">
				{{ submitting ? '提交中...' : '提交表扬' }}
			</button>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			store_list: [],           // 原始二级树 [{id, store, pid, children:[{id, store, pid}]}]
			multi_store_range: [[],[]], // multiSelector 需要的两列
			multi_store_index: [0, 0],  // 两列的当前索引
			selected_store: null,     // {store_id, store_name, area_id, area_name} 真正选中的
			content: '',
			rating: 1,                // 评价等级 1-5，默认 1 分（一颗星亮）
			star_list: [1, 2, 3, 4, 5], // 显式 1~5，小程序 v-for 数字是 0 基
			submitting: false,
			quick_tags: ['服务热情', '陈列整齐', '专业负责', '团队协作', '环境整洁', '响应迅速']
		};
	},
	computed: {
		tag_list() {
			var tokens = (this.content || '').split(/\s+/);
			var out = [];
			for (var i = 0; i < this.quick_tags.length; i++) {
				var name = this.quick_tags[i];
				out.push({ name: name, active: tokens.indexOf(name) > -1 });
			}
			return out;
		},
		current_store_label() {
			var s = this.selected_store;
			if (!s) return '请选择门店';
			return (s.area_name ? s.area_name + ' - ' : '') + s.store_name;
		},
		current_area_name() {
			return this.selected_store ? (this.selected_store.area_name || '') : '';
		}
	},
	onLoad() {
		this.member_store();
	},
	methods: {
		// 获取门店列表（二级树，直接用 DailyApi/index 返回的 children 结构）
		member_store() {
			uni.request({
				url: app.globalData.get_request_url('index', 'DailyApi'),
				method: 'POST',
				data: {},
				dataType: 'json',
				success: (res) => {
					console.log('DailyApi/index 原始返回:', res.data);
					if (res.data.code == 0) {
						var tree = res.data.data || [];
						if (!Array.isArray(tree)) {
							// 如果 ApiDataReturn 包了一层 list
							if (tree.list && Array.isArray(tree.list)) tree = tree.list;
							else tree = [];
						}
						var col1 = [];
						var col2 = [];
						if (tree.length > 0) {
							for (var i = 0; i < tree.length; i++) col1.push(tree[i].store || tree[i].name || tree[i].title || '');
							var first = tree[0];
							var children = Array.isArray(first.children) ? first.children : [];
							for (var j = 0; j < children.length; j++) {
								col2.push(children[j].store || children[j].name || children[j].title || '');
							}
						}
						this.setData({
							store_list: tree,
							multi_store_range: [col1, col2],
							multi_store_index: [0, 0]
						});
						console.log('门店二级树 col1/col2:', col1, col2);

						// 默认选中第一项
						this.apply_selection(0, 0);
					} else {
						app.globalData.showToast(res.data.msg || '门店列表获取失败');
					}
				},
				fail: (err) => {
					console.log('DailyApi 请求失败:', err);
					app.globalData.showToast('网络异常，请稍后重试');
				}
			});
		},

		// 滑动列时实时更新第二列选项（滚动到不同一级时子列联动）
		column_change(e) {
			var col = e.detail.column;
			var val = e.detail.value;
			var idx = this.multi_store_index.slice();
			idx[col] = val;
			// 如果动了第一列 → 第二列重置并替换成对应 children
			if (col === 0) {
				var parent = this.store_list[val];
				var children = parent && Array.isArray(parent.children) ? parent.children : [];
				var col2 = [];
				for (var k = 0; k < children.length; k++) {
					col2.push(children[k].store || children[k].name || children[k].title || '');
				}
				idx[1] = 0;
				this.setData({
					multi_store_range: [this.multi_store_range[0], col2],
					multi_store_index: idx
				});
			} else {
				this.setData({ multi_store_index: idx });
			}
		},

		// 点击"确定"时
		multi_store_change(e) {
			var idx = e.detail.value;
			this.apply_selection(idx[0], idx[1]);
		},

		// 把 [col0_idx, col1_idx] 映射成 selected_store 对象
		apply_selection(i, j) {
			var parent = this.store_list[i];
			if (!parent) { this.setData({ selected_store: null }); return; }
			var children = Array.isArray(parent.children) ? parent.children : [];
			var child = children[j];
			if (!child) {
				// 没有 children 的门店，直接用 parent
				this.setData({
					selected_store: {
						store_id: parent.id || parent.store_id || i,
						store_name: parent.store || parent.name || '',
						area_id: parent.id || '',
						area_name: parent.store || parent.name || ''
					}
				});
				return;
			}
			this.setData({
				selected_store: {
					store_id: child.id || child.store_id || j,
					store_name: child.store || child.name || '',
					area_id: parent.id || parent.pid || '',
					area_name: parent.store || parent.name || ''
				}
			});
		},

		add_tag(tag) {
			// 按空白拆成独立词，避免误删用户手动输入的连续文字
			var tokens = (this.content || '').split(/\s+/).filter(function (t) {
				return t !== '';
			});
			var idx = tokens.indexOf(tag);
			if (idx > -1) {
				// 已存在 → 再次点击删除
				tokens.splice(idx, 1);
			} else {
				// 不存在 → 追加
				var next_try = tokens.concat([tag]).join(' ');
				if (next_try.length > 200) {
					app.globalData.showToast('内容已达 200 字上限');
					return;
				}
				tokens.push(tag);
			}
			this.setData({ content: tokens.join(' ') });
		},

		submit() {
			if (this.submitting) return;

			var store = this.selected_store;
			if (!store) {
				app.globalData.showToast('请选择表扬门店');
				return;
			}
			var content = (this.content || '').trim();
			if (!content) {
				app.globalData.showToast('请填写表扬内容');
				return;
			}
			if (content.length < 5) {
				app.globalData.showToast('表扬内容至少 5 个字');
				return;
			}
			if (this.rating <= 0) {
				app.globalData.showToast('请点亮星星选择评价等级');
				return;
			}

			this.setData({ submitting: true });
			uni.request({
				// TODO: 后端方法名确认后只需改这一行（当前按项目惯例预留 Personal/PositiveSave）
				url: app.globalData.get_request_url('save', 'DailyApi'),
				method: 'POST',
				data: {
					store_id: store.store_id,
					store_name: store.store_name,
					area_id: store.area_id,
					area_name: store.area_name,
					content: content,
					score: this.rating
				},
				dataType: 'json',
				success: (res) => {
					console.log('PositiveSave 原始返回:', res.data);
					if (res.data.code == 0) {
						app.globalData.showToast('表扬提交成功', 'success');
						this.setData({ content: '', rating: 1, submitting: false });
						setTimeout(() => uni.navigateBack(), 1200);
					} else {
						app.globalData.showToast(res.data.msg || '提交失败');
						this.setData({ submitting: false });
					}
				},
				fail: (err) => {
					console.log('PositiveSave 请求失败:', err);
					app.globalData.showToast('网络异常，请稍后重试');
					this.setData({ submitting: false });
				}
			});
		}
	}
};
</script>

<style>
.dp-page { min-height: 100vh; background: #f4f5f7; padding-bottom: 160rpx; }

/* 顶部说明 */
.dp-banner {
	display: flex; align-items: center;
	background: linear-gradient(135deg, #ff9a3c, #ff6a00);
	padding: 36rpx 32rpx;
	border-radius: 0 0 32rpx 32rpx;
	box-shadow: 0 8rpx 24rpx rgba(255, 106, 0, 0.25);
}
.dp-banner-icon { font-size: 64rpx; margin-right: 20rpx; }
.dp-banner-title { color: #fff; font-size: 34rpx; font-weight: bold; }
.dp-banner-desc { color: rgba(255,255,255,0.9); font-size: 24rpx; margin-top: 6rpx; }

/* 表单 */
.dp-form { margin: 24rpx; background: #fff; border-radius: 20rpx; padding: 12rpx 28rpx; box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.05); }
.dp-row {
	display: flex; align-items: center; justify-content: space-between;
	padding: 28rpx 0; border-bottom: 1rpx solid #f0f0f0;
}
.dp-label { font-size: 28rpx; color: #303133; font-weight: bold; flex-shrink: 0; }
.dp-picker { flex: 1; }
.dp-picker-value {
	display: flex; align-items: center; justify-content: flex-end;
	font-size: 28rpx; color: #303133;
}
.dp-picker-arrow { font-size: 40rpx; color: #ccc; font-weight: 300; margin-left: 10rpx; }
.dp-readonly { font-size: 28rpx; color: #909399; text-align: right; }
.dp-placeholder { color: #c0c4cc; font-size: 28rpx; }

/* 文本域 */
.dp-textarea-wrap { padding: 28rpx 0; }
.dp-textarea-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20rpx; }
.dp-word-count { font-size: 24rpx; color: #c0c4cc; }
.dp-textarea {
	width: 100%; min-height: 220rpx; box-sizing: border-box;
	background: #f7f8fa; border-radius: 16rpx; padding: 24rpx;
	font-size: 28rpx; color: #303133; line-height: 1.6;
}

/* 快捷标签 */
.dp-tags { display: flex; flex-wrap: wrap; gap: 16rpx; padding-bottom: 28rpx; }
.dp-tag {
	padding: 12rpx 28rpx; border-radius: 32rpx;
	background: #f5f5f7; color: #606266; font-size: 26rpx;
	border: 1rpx solid #ebebef;
}
.dp-tag-active { background: rgba(255,106,0,0.1); color: #ff6a00; border-color: #ffb27a; }

/* 星级评价 */
.dp-rating-row { border-bottom: none; }
.dp-rating { display: flex; align-items: center; }
.dp-rating-item {
	padding: 0 8rpx; line-height: 1;
	display: flex; align-items: center;
}
.dp-rating-score {
	margin-left: 12rpx; font-size: 24rpx;
	color: #ff9a3c; font-weight: bold;
}

/* 提交 */
.dp-footer {
	position: fixed; left: 0; right: 0; bottom: 0;
	padding: 20rpx 32rpx calc(20rpx + env(safe-area-inset-bottom));
	background: #fff; box-shadow: 0 -4rpx 16rpx rgba(0,0,0,0.05);
}
.dp-submit {
	background: linear-gradient(135deg, #ff9a3c, #ff6a00);
	color: #fff; font-size: 32rpx; font-weight: bold;
	border-radius: 44rpx; height: 88rpx; line-height: 88rpx;
}
.dp-submit[disabled] { opacity: 0.6; color: #fff; }
</style>
