<template>
	<view class="assess-page">
		<!-- 加载中 -->
		<view v-if="loading" class="state-box">
			<view class="spinner"></view>
			<text class="state-text">加载中...</text>
		</view>

		<!-- 条件选择页 -->
		<view v-else-if="category_id === 0 && years === 0" class="select-page">
			<!-- 从业年限 -->
			<view class="sel-section">
				<text class="sel-section-title">从业年限</text>
				<view class="sel-chips">
					<view
						class="sel-chip"
						v-for="item in years_categories"
						:key="item.id"
						:class="{ 'sel-chip-active': selected_years === item.id }"
						@tap="toggle_years(item.id)"
					>{{ item.title }}</view>
				</view>
			</view>

			<!-- 擅长课程 -->
			<view class="sel-section">
				<text class="sel-section-title">擅长课程</text>
				<view class="sel-chips">
					<view
						class="sel-chip"
						v-for="item in course_categories"
						:key="item.id"
						:class="{ 'sel-chip-active': selected_category === item.id }"
						@tap="toggle_category(item.id)"
					>{{ item.title }}</view>
				</view>
			</view>

			<view class="sel-footer">
				<view class="sel-start-btn" :class="{ 'sel-start-btn-disabled': !can_start }" @tap="start_assess">开始测评</view>
			</view>
		</view>

		<!-- 空状态 / 异常 -->
		<view v-else-if="list.length === 0" class="state-box">
			<text class="state-icon">📭</text>
			<text class="state-text">{{ empty_text || '暂无测评题目' }}</text>
			<view class="state-btn" @tap="back_to_select">重新选择条件</view>
		</view>

		<!-- 测评主体 -->
		<view v-else class="assess-body">
			<!-- 条件头部 -->
			<view class="head-card">
				<view class="head-row">
					<text class="head-title">{{ head_title }}</text>
					<text class="head-switch" @tap="back_to_select">重新选择</text>
				</view>
				<text class="head-sub">共 {{ total_count }} 题 · 每题 10 分 · 满分 {{ full_score }} 分</text>
			</view>

		<!-- 题目卡片（全部为勾选式，可多选） -->
		<view class="q-card" v-for="(item, index) in list" :key="item.id || index">
			<view class="q-head">
				<view class="q-index">{{ index + 1 }}</view>
				<view class="q-title-wrap">
					<text class="q-title">{{ item.title || '' }}</text>
				</view>
				<text v-if="all_submitted" class="q-flag" :class="result_map[item.id] && result_map[item.id].correct ? 'q-flag-right' : 'q-flag-wrong'">
					{{ result_map[item.id] && result_map[item.id].correct ? '✓' : '✕' }}
				</text>
			</view>

			<!-- 选项 a-e，空选项不渲染；选项文本自带的 A-E 前缀统一去掉，避免与角标重复 -->
			<view class="opt-list">
				<view
					class="opt-item"
					v-for="opt in get_options(item)"
					:key="opt.key"
					:class="get_option_class(item, opt.key)"
					@tap="pick_option(item, opt.key)"
				>
					<view class="opt-badge">{{ opt.label }}</view>
					<text class="opt-text">{{ opt.value }}</text>
				</view>
			</view>

			<!-- 提交判分后，答错展示正确答案 -->
			<view v-if="all_submitted && !(result_map[item.id] && result_map[item.id].correct)" class="q-answer">
				<text class="q-answer-label">正确答案：{{ get_correct_label(item) }}</text>
			</view>
		</view>

		<!-- 底部统计栏 -->
		<view class="stat-bar">
			<!-- 作答中：进度 + 提交 -->
			<template v-if="!all_submitted">
				<view class="stat-info">
					<text class="stat-line">已答 {{ answered_count }}/{{ total_count }} 题</text>
					<text class="stat-line">每题 10 分 · 满分 {{ full_score }} 分</text>
				</view>
				<view class="stat-submit" @tap="submit_all">提交</view>
			</template>
			<!-- 已提交：得分 + 状态操作 -->
			<template v-else>
				<view class="stat-info">
					<text class="stat-line stat-score">得分 {{ total_score }}/{{ full_score }} 分</text>
					<text class="stat-line">答对 {{ correct_count }}/{{ total_count }} 题 · 正确率 {{ accuracy }}%</text>
				</view>
				<view v-if="submitting" class="stat-reset stat-btn-gray">上报中...</view>
				<view v-else-if="!reported" class="stat-reset" @tap="report_result">重新上报</view>
				<view v-else class="stat-reset" @tap="reset_all">重新测评</view>
			</template>
		</view>
		</view>
	</view>
</template>

<script>
var app = getApp();

export default {
	data() {
		return {
			loading: true,
			// 实际查询条件（0 表示不限）；两者同时为 0 时停留在选择页
			category_id: 0,  // 擅长课程/科室，goto_category id
			years: 0,        // 从业年限，goto_category id（整数）
			// 选择页上用户勾选的值（回到选择页时保留）
			selected_category: 0,
			selected_years: 0,
			// 从业年限（固定 4 项）
			years_categories: [
				{ id: 1, title: '0-1年' },
				{ id: 2, title: '1-2年' },
				{ id: 3, title: '2-5年' },
				{ id: 4, title: '5年以上' }
			],
			// 擅长课程/科室（goto_category id 11501+）
			course_categories: [
				{ id: 11501, title: '呼吸科' },
				{ id: 11502, title: '耳鼻喉科' },
				{ id: 11503, title: '消化内科' },
				{ id: 11504, title: '肛肠外科' },
				{ id: 11505, title: '皮肤病' },
				{ id: 11506, title: '儿科' },
				{ id: 11507, title: '妇科疾病' },
				{ id: 11508, title: '心血管内科' },
				{ id: 11509, title: '老年病内科' },
				{ id: 11510, title: '内分泌科' },
				{ id: 11511, title: '骨科' },
				{ id: 11512, title: '口腔科' },
				{ id: 11513, title: '五官科' },
				{ id: 11514, title: '泌尿外科' },
				{ id: 11515, title: '神经内科' },
				{ id: 11516, title: '中医科' },
				{ id: 11517, title: '外科' },
				{ id: 11518, title: '保健品' },
				{ id: 11519, title: '减肥' },
				{ id: 11520, title: '防暑' },
				{ id: 11521, title: '常见病非处方' },
				{ id: 11522, title: '销售八步曲' }
			],
			years_title: '',    // 后端返回的年限标题
			category_title: '', // 后端返回的课程标题
			list: [],           // [{id, category_id, years, title, a, b, c, d, e, answer, add_time}]
			total_count: 0,
			all_submitted: false, // 全卷是否已统一提交判分
			submitting: false,    // 成绩上报中（防重复提交）
			reported: false,      // 成绩是否已成功上报到 GotoAssess/Save
			result_map: {},     // { [题目id]: {picks:['a','b'], correct:false} }
			empty_text: ''
		};
	},
	computed: {
		can_start() {
			return this.selected_years > 0 && this.selected_category > 0;
		},
		head_title() {
			var parts = [];
			if (this.years_title) parts.push(this.sanitize_text(this.years_title));
			if (this.category_title) parts.push(this.sanitize_text(this.category_title));
			return parts.length ? parts.join(' · ') : '自我测评';
		},
		// 已作答（至少勾选 1 项）的题数
		answered_count() {
			var n = 0;
			for (var k in this.result_map) {
				if ((this.result_map[k].picks || []).length > 0) n++;
			}
			return n;
		},
		// 提交后答对的题数
		correct_count() {
			if (!this.all_submitted) return 0;
			var n = 0;
			for (var k in this.result_map) {
				if (this.result_map[k].correct) n++;
			}
			return n;
		},
		// 每题 10 分
		full_score() {
			return this.total_count * 10;
		},
		total_score() {
			return this.correct_count * 10;
		},
		accuracy() {
			if (this.total_count === 0) return 0;
			return Math.round(this.correct_count * 100 / this.total_count);
		}
	},
	onShow() {
		app.globalData.page_event_onshow_handle();
	},
	onLoad(options) {
		
		options = options || {};
		var cid = parseInt(options.category_id || '0', 10) || 0;
		var yr = parseInt(options.years || '0', 10) || 0;
		this.setData({ loading: false });
		// 支持 URL 带参直开（至少一个有效条件）
		if (cid > 0 || yr > 0) {
			this.setData({
				category_id: cid,
				years: yr,
				selected_category: cid,
				selected_years: yr
			});
			this.fetch_list();
		}
	},
	methods: {
		sanitize_text(s) {
			return String(s == null ? '' : s).replace(/[\r\n\t]+/g, '').trim();
		},

		// 单选切换：再次点击已选项 = 取消
		toggle_years(id) {
			this.setData({ selected_years: this.selected_years === id ? 0 : id });
		},
		toggle_category(id) {
			this.setData({ selected_category: this.selected_category === id ? 0 : id });
		},

		// 应用选择条件并请求
		start_assess() {
			if (!this.can_start) {
				app.globalData.showToast('请选择从业年限和擅长课程');
				return;
			}
			this.setData({
				years: this.selected_years,
				category_id: this.selected_category,
				list: [],
				total_count: 0,
				all_submitted: false,
				submitting: false,
				reported: false,
				result_map: {},
				empty_text: '',
				loading: true
			});
			this.fetch_list();
		},

		// 回到条件选择页（保留已勾选条件）
		back_to_select() {
			this.setData({
				category_id: 0,
				years: 0,
				list: [],
				total_count: 0,
				all_submitted: false,
				submitting: false,
				reported: false,
				result_map: {},
				empty_text: '',
				loading: false
			});
		},

		// GotoAssess/Index：category_id（擅长课程）、years（从业年限，整数），至少传一个
		fetch_list() {
			this.setData({ loading: true });
			var post_data = {};
			if (this.category_id > 0) post_data.category_id = this.category_id;
			if (this.years > 0) post_data.years = this.years;
			uni.request({
				url: app.globalData.get_request_url('Index', 'GotoAssess'),
				method: 'POST',
				data: post_data,
				dataType: 'json',
				success: (res) => {
					console.log('GotoAssess/Index 原始返回:', res.data);
					if (res.data.code == 0) {
						// {category_title, years_title, count, list}
						var dd = res.data.data;
						var result = dd && typeof dd === 'object' && dd.data !== undefined ? dd.data : dd;
						result = result || {};
						var arr = Array.isArray(result.list) ? result.list : [];
						this.setData({
							years_title: result.years_title || '',
							category_title: result.category_title || '',
							list: arr.slice(),
							total_count: Number(result.count != null ? result.count : arr.length) || arr.length,
							all_submitted: false,
							submitting: false,
							reported: false,
							result_map: {},
							loading: false,
							empty_text: arr.length === 0 ? '该条件下暂无测评题目' : ''
						});
						console.log('GotoAssess/Index 解析: count=' + this.total_count + ', 首条=', arr.length ? arr[0] : '(空)');
					} else {
						this.setData({ loading: false, empty_text: res.data.msg || '获取测评数据失败' });
						app.globalData.showToast(res.data.msg || '获取测评数据失败');
					}
				},
				fail: (err) => {
					console.log('GotoAssess/Index 请求失败:', err);
					this.setData({ loading: false, empty_text: '网络异常，请稍后重试' });
					app.globalData.showToast('网络异常，请稍后重试');
				}
			});
		},

		// 去掉选项文本开头自带的 "A "/"A. " 等前缀
		strip_option_prefix(text) {
			return String(text == null ? '' : text).replace(/^\s*[A-Ea-e][\s\.、:：)]+\s*/, '').trim();
		},

		// 组装非空选项：后端字段 a/b/c/d/e
		get_options(item) {
			var rows = [
				{ key: 'a', label: 'A' },
				{ key: 'b', label: 'B' },
				{ key: 'c', label: 'C' },
				{ key: 'd', label: 'D' },
				{ key: 'e', label: 'E' }
			];
			var out = [];
			for (var i = 0; i < rows.length; i++) {
				var v = item[rows[i].key];
				if (v !== '' && v !== null && v !== undefined) {
					out.push({ key: rows[i].key, label: rows[i].label, value: this.strip_option_prefix(v) });
				}
			}
			return out;
		},

		// 解析后端 answer 为选项 key 数组：兼容 "D"、"A,B,C,D,E"、"A、B"、"ABC"
		// 返回去重后的小写 key 数组，如 ['a','b']
		get_correct_keys(item) {
			var raw = String(item.answer == null ? '' : item.answer).trim();
			if (!raw) return [];
			var matches = raw.match(/[A-Ea-e]/g);
			if (matches && matches.length > 0) {
				var seen = {};
				var out = [];
				for (var i = 0; i < matches.length; i++) {
					var k = matches[i].toLowerCase();
					if (!seen[k]) { seen[k] = true; out.push(k); }
				}
				return out.sort();
			}
			// answer 可能是单个选项全文
			var opts = this.get_options(item);
			for (var j = 0; j < opts.length; j++) {
				if (String(opts[j].value).trim() === raw) return [opts[j].key];
			}
			return [];
		},
		get_correct_label(item) {
			var keys = this.get_correct_keys(item);
			if (keys.length > 0) return keys.map(function(k) { return k.toUpperCase(); }).join('、');
			return String(item.answer == null ? '' : item.answer);
		},

		// 所有题统一为勾选式：作答中可反复勾选/取消，提交后锁定
		pick_option(item, key) {
			if (this.all_submitted) return;
			var next = Object.assign({}, this.result_map);
			var cur = next[item.id] ? (next[item.id].picks || []).slice() : [];
			var idx = cur.indexOf(key);
			if (idx >= 0) {
				cur.splice(idx, 1);
			} else {
				cur.push(key);
			}
			cur.sort();
			next[item.id] = { picks: cur, correct: false };
			this.setData({ result_map: next });
		},

		// 单题判分：所选集合与答案集合完全一致才算正确
		grade_item(item) {
			var rec = this.result_map[item.id];
			var picks = rec && rec.picks ? rec.picks.slice().sort() : [];
			var keys = this.get_correct_keys(item).slice().sort();
			return picks.length === keys.length && keys.every(function(k) { return picks.indexOf(k) >= 0; });
		},

		// 统一提交：全部题目判分（每题 10 分），随后上报 GotoAssess/Save
		submit_all() {
			if (this.submitting) return;
			if (this.answered_count < this.total_count) {
				app.globalData.showToast('还有 ' + (this.total_count - this.answered_count) + ' 题未作答');
				return;
			}
			var next = Object.assign({}, this.result_map);
			for (var i = 0; i < this.list.length; i++) {
				var item = this.list[i];
				var rec = next[item.id] || { picks: [] };
				next[item.id] = { picks: (rec.picks || []).slice(), correct: this.grade_item(item) };
			}
			this.setData({ result_map: next, all_submitted: true });
			this.report_result();
		},

		// 组装逐题作答明细：answer 带上所选选项的完整内容
		build_answer_list() {
			var out = [];
			for (var i = 0; i < this.list.length; i++) {
				var item = this.list[i];
				var rec = this.result_map[item.id] || { picks: [], correct: false };
				var picks = rec.picks || [];
				// 从该题全部选项中筛出被勾选的，保留完整信息 {key,label,value}
				var all_options = this.get_options(item);
				var picked_options = all_options.filter(function(o) {
					return picks.indexOf(o.key) >= 0;
				});
				// 正确选项的完整信息 {key,label,value}
				var correct_keys = this.get_correct_keys(item);
				var correct_options = all_options.filter(function(o) {
					return correct_keys.indexOf(o.key) >= 0;
				});
				// 所选字母串，如 "A,D"
				var answer_keys = picks.map(function(k) { return k.toUpperCase(); }).sort().join(',');
				// 正确答案字母串，如 "A,B,D"
				var correct_answer_keys = correct_keys.map(function(k) { return k.toUpperCase(); }).join(',');
				out.push({
					id: item.id,                          // 题目 id（goto_assess.id）
					title: item.title,                    // 题干
					answer: picked_options,               // 所选选项完整内容 [{key,label,value}]
					answer_keys: answer_keys,             // 所选字母串，如 "A,D"
					correct_answer: correct_options,      // 正确选项完整内容 [{key,label,value}]
					correct_answer_keys: correct_answer_keys, // 正确答案字母串，如 "A,B,D"
					is_correct: rec.correct ? 1 : 0
				});
			}
			return out;
		},

		// 成绩上报：GotoAssess/Save
		report_result() {
			if (this.submitting) return;
			var user_info = app.globalData.get_user_cache_info() || {};
			var uid = user_info.id || user_info.uid || '';
			var username =  user_info.username  ;
			var payload = {
				uid: uid,
				username: username,                 // 提交人用户名/昵称
				category_id: this.category_id,      // 擅长课程条件（0=不限）
				years: this.years,                  // 从业年限条件（0=不限）
				score: this.total_score,            // 得分（每题10分）
				full_score: this.full_score,        // 满分
				correct_count: this.correct_count,  // 答对题数
				total_count: this.total_count,      // 总题数
				answer: this.build_answer_list()    // 逐题作答明细
			};
			console.log('GotoAssess/Save 提交 payload:', payload);
			this.setData({ submitting: true });
			uni.request({
				url: app.globalData.get_request_url('Save', 'GotoAssess'),
				method: 'POST',
				data: payload,
				dataType: 'json',
				success: (res) => {
					console.log('GotoAssess/Save 响应:', res.data);
					if (res.data && res.data.code == 0) {
						this.setData({ submitting: false, reported: true });
						uni.showModal({
							title: '提交成功',
							content: '本次得分：' + this.total_score + '/' + this.full_score + ' 分',
							showCancel: false,
							confirmText: '我知道了'
						});
					} else {
						this.setData({ submitting: false });
						app.globalData.showToast((res.data && res.data.msg) || '成绩上报失败，请重试');
					}
				},
				fail: (err) => {
					console.log('GotoAssess/Save 请求失败:', err);
					this.setData({ submitting: false });
					app.globalData.showToast('网络异常，成绩上报失败，请重试');
				}
			});
		},

		get_option_class(item, key) {
			var rec = this.result_map[item.id];
			// 作答中：已勾选项为待提交选中态（蓝）
			if (!this.all_submitted) {
				return rec && (rec.picks || []).indexOf(key) >= 0 ? 'opt-picked' : '';
			}
			// 提交后：正确项绿，错选红，其余灰
			var correct_keys = this.get_correct_keys(item);
			if (correct_keys.indexOf(key) >= 0) return 'opt-correct';
			if (rec && (rec.picks || []).indexOf(key) >= 0) return 'opt-wrong';
			return 'opt-disabled';
		},

		// 清空全部作答，重新测评
		reset_all() {
			this.setData({ result_map: {}, all_submitted: false, submitting: false, reported: false });
		}
	}
};
</script>

<style>
.assess-page {
	min-height: 100vh;
	background: #f3f5f8;
}

/* 状态页（加载/空） */
.state-box {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 160rpx 40rpx;
}
.spinner {
	width: 60rpx;
	height: 60rpx;
	border: 5rpx solid #e6e8ec;
	border-top-color: #3478f6;
	border-radius: 50%;
	animation: assess-spin 0.8s linear infinite;
}
@keyframes assess-spin {
	to { transform: rotate(360deg); }
}
.state-icon {
	font-size: 84rpx;
}
.state-text {
	margin-top: 22rpx;
	font-size: 28rpx;
	color: #97a0ac;
}
.state-btn {
	margin-top: 36rpx;
	font-size: 28rpx;
	color: #3478f6;
	border: 2rpx solid #3478f6;
	border-radius: 40rpx;
	padding: 14rpx 50rpx;
}

/* 条件选择页 */
.select-page {
	padding: 36rpx 28rpx 180rpx;
}
.sel-section {
	background: #fff;
	border-radius: 18rpx;
	padding: 30rpx 26rpx 12rpx;
	margin-bottom: 24rpx;
}
.sel-section-title {
	display: block;
	font-size: 30rpx;
	font-weight: 600;
	color: #1d232b;
	margin-bottom: 22rpx;
}
.sel-chips {
	display: flex;
	flex-direction: row;
	flex-wrap: wrap;
}
.sel-chip {
	font-size: 27rpx;
	color: #3a424e;
	background: #f2f4f7;
	border: 2rpx solid #e7ebf0;
	border-radius: 36rpx;
	padding: 14rpx 34rpx;
	margin: 0 20rpx 20rpx 0;
}
.sel-chip-active {
	color: #fff;
	background: #3478f6;
	border-color: #3478f6;
}
.sel-footer {
	position: fixed;
	left: 0;
	right: 0;
	bottom: 0;
	padding: 20rpx 40rpx;
	padding-bottom: calc(28rpx + env(safe-area-inset-bottom));
	background: #fff;
	box-shadow: 0 -4rpx 18rpx rgba(0, 0, 0, 0.06);
}
.sel-start-btn {
	text-align: center;
	font-size: 32rpx;
	font-weight: 600;
	color: #fff;
	background: linear-gradient(135deg, #3b7df6 0%, #2f66d6 100%);
	border-radius: 44rpx;
	padding: 24rpx 0;
}
.sel-start-btn-disabled {
	opacity: 0.45;
}

/* 主体 */
.assess-body {
	padding: 24rpx 24rpx 150rpx;
}

/* 头部卡片 */
.head-card {
	background: linear-gradient(135deg, #3b7df6 0%, #2f66d6 100%);
	border-radius: 20rpx;
	padding: 32rpx 30rpx;
	margin-bottom: 24rpx;
	box-shadow: 0 8rpx 24rpx rgba(47, 102, 214, 0.25);
}
.head-row {
	display: flex;
	flex-direction: row;
	align-items: center;
}
.head-title {
	font-size: 36rpx;
	font-weight: bold;
	color: #fff;
	line-height: 1.4;
	flex: 1;
}
.head-switch {
	flex-shrink: 0;
	margin-left: 18rpx;
	font-size: 23rpx;
	color: #fff;
	border: 1rpx solid rgba(255, 255, 255, 0.75);
	border-radius: 20rpx;
	padding: 6rpx 20rpx;
}
.head-sub {
	margin-top: 12rpx;
	font-size: 25rpx;
	color: rgba(255, 255, 255, 0.85);
}

/* 题目卡片 */
.q-card {
	background: #fff;
	border-radius: 20rpx;
	padding: 30rpx 26rpx;
	margin-bottom: 22rpx;
	box-shadow: 0 4rpx 18rpx rgba(0, 0, 0, 0.04);
}
.q-head {
	display: flex;
	flex-direction: row;
	align-items: flex-start;
}
.q-index {
	width: 44rpx;
	height: 44rpx;
	border-radius: 50%;
	background: #3478f6;
	color: #fff;
	font-size: 26rpx;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
	margin-right: 18rpx;
	margin-top: 2rpx;
}
.q-title-wrap {
	flex: 1;
}
.q-title {
	font-size: 31rpx;
	font-weight: 600;
	color: #1d232b;
	line-height: 1.6;
}
.q-flag {
	flex-shrink: 0;
	margin-left: 14rpx;
	width: 44rpx;
	height: 44rpx;
	border-radius: 50%;
	font-size: 30rpx;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
}
.q-flag-right {
	color: #fff;
	background: #2fbf71;
}
.q-flag-wrong {
	color: #fff;
	background: #f25353;
}

/* 选项 */
.opt-list {
	margin-top: 22rpx;
}
.opt-item {
	display: flex;
	flex-direction: row;
	align-items: flex-start;
	border: 2rpx solid #e7ebf0;
	border-radius: 14rpx;
	padding: 20rpx 22rpx;
	margin-bottom: 16rpx;
}
.opt-item:last-child {
	margin-bottom: 0;
}
.opt-badge {
	width: 42rpx;
	height: 42rpx;
	border-radius: 50%;
	border: 2rpx solid #c4ccd6;
	color: #5b6572;
	font-size: 25rpx;
	font-weight: bold;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
	margin-right: 18rpx;
	box-sizing: border-box;
}
.opt-text {
	flex: 1;
	font-size: 28rpx;
	color: #3a424e;
	line-height: 1.55;
	padding-top: 4rpx;
}
/* 作答后状态 */
.opt-correct {
	border-color: #2fbf71;
	background: #eefaf3;
}
.opt-correct .opt-badge {
	border-color: #2fbf71;
	background: #2fbf71;
	color: #fff;
}
.opt-correct .opt-text {
	color: #1f9d5b;
	font-weight: 600;
}
.opt-wrong {
	border-color: #f25353;
	background: #fdeeee;
}
.opt-wrong .opt-badge {
	border-color: #f25353;
	background: #f25353;
	color: #fff;
}
.opt-wrong .opt-text {
	color: #d83e3e;
	font-weight: 600;
}
/* 多选题作答中：待提交的勾选态（蓝） */
.opt-picked {
	border-color: #3478f6;
	background: #eef4ff;
}
.opt-picked .opt-badge {
	border-color: #3478f6;
	background: #3478f6;
	color: #fff;
}
.opt-picked .opt-text {
	color: #2f66d6;
	font-weight: 600;
}
.opt-disabled {
	opacity: 0.55;
}

/* 正确答案提示 */
.q-answer {
	margin-top: 18rpx;
	padding: 14rpx 20rpx;
	background: #eefaf3;
	border-radius: 10rpx;
}
.q-answer-label {
	font-size: 25rpx;
	color: #1f9d5b;
}

/* 底部统计栏 */
.stat-bar {
	position: fixed;
	left: 0;
	right: 0;
	bottom: 0;
	display: flex;
	flex-direction: row;
	align-items: center;
	justify-content: space-between;
	padding: 20rpx 30rpx;
	padding-bottom: calc(20rpx + env(safe-area-inset-bottom));
	background: #fff;
	box-shadow: 0 -4rpx 18rpx rgba(0, 0, 0, 0.06);
}
.stat-info {
	display: flex;
	flex-direction: column;
}
.stat-line {
	font-size: 26rpx;
	color: #3a424e;
	line-height: 1.6;
}
.stat-score {
	font-size: 32rpx;
	font-weight: bold;
	color: #e8801e;
}
.stat-submit {
	flex-shrink: 0;
	margin-left: 24rpx;
	font-size: 30rpx;
	font-weight: 600;
	color: #fff;
	background: linear-gradient(135deg, #3b7df6 0%, #2f66d6 100%);
	border-radius: 40rpx;
	padding: 18rpx 70rpx;
}
.stat-reset {
	flex-shrink: 0;
	margin-left: 24rpx;
	font-size: 28rpx;
	color: #3478f6;
	border: 2rpx solid #3478f6;
	border-radius: 36rpx;
	padding: 12rpx 44rpx;
}
.stat-btn-gray {
	color: #97a0ac;
	border-color: #d3d9e0;
}
</style>
