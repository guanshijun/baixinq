<template>
	<view class="ad-page">
		<!-- 模板信息 -->
		<view class="ad-header">
			<view class="ad-header-name">{{ template_name || '审批模板' }}</view>
			<view class="ad-header-id">模板ID：{{ template_id || '——' }}</view>
			<view class="ad-header-stat">
				已扫描 {{ scanned }} / {{ total }} 条，匹配 {{ records.length }} 条
			</view>
		</view>

		<!-- 字段统计图表 -->
		<view v-if="records.length > 0" class="st-card">
			<view class="st-head">
				<view class="st-title-wrap">
					<text class="st-title">{{ stat_title }}</text>
					<text class="st-total">（共 {{ stat_total }} 项）</text>
				</view>
			</view>
			<view class="st-chart-wrap">
				<canvas canvas-id="statDonut" id="statDonut" class="st-canvas"></canvas>
				<view class="st-center">
					<view class="st-center-num">{{ stat_total }}</view>
					<view class="st-center-label">{{ stat_center_label }}</view>
				</view>
			</view>
			<view class="st-legend">
				<view v-for="(s, si) in stat_items" :key="si" class="st-legend-item">
					<view class="st-legend-dot" :style="'background:' + s.color"></view>
					<text class="st-legend-name">{{ s.label }}</text>
					<text class="st-legend-count">{{ s.count }} 项 · {{ s.percent }}%</text>
				</view>
			</view>
			<scroll-view scroll-x class="st-tabs">
				<view
					v-for="(t, ti) in stat_tabs"
					:key="ti"
					class="st-tab"
					:class="{ 'st-tab-active': stat_key === t.key }"
					@tap="switchStat(t.key)"
				>{{ t.label }}</view>
			</scroll-view>
		</view>

		<!-- 分页 -->
		<view class="pg-bar">
			<view class="pg-btn" :class="{ 'pg-btn-disabled': cur_page <= 1 }" @tap="prevPage">上一页</view>
			<view class="pg-center">
				<input class="pg-input" type="number" v-model="page_input" @confirm="jumpPage" />
				<text class="pg-text">/ {{ total_pages }} 页</text>
				<view class="pg-go" @tap="jumpPage">跳转</view>
			</view>
			<view class="pg-btn" :class="{ 'pg-btn-disabled': total_pages > 0 && cur_page >= total_pages }" @tap="nextPage">下一页</view>
		</view>

		<!-- 记录列表 -->
		<view v-if="records.length > 0" class="ad-list">
			<view v-for="(item, index) in records" :key="index" class="ad-item">
				<view class="ad-item-head">
					<view class="ad-item-status" :class="'ad-status-' + getStatusType(item)">
						{{ item.status_name || '审批中' }}
					</view>
					<view class="ad-item-view" @tap="openDetail(item)">查看 ›</view>
				</view>
				<view v-if="item.applyer_name" class="ad-item-extra">
					<text class="ad-extra-label">申请人：</text>
					<text class="ad-extra-value">{{ item.applyer_name }}</text>
				</view>
				<view v-if="item.department_name" class="ad-item-extra">
					<text class="ad-extra-label">部门：</text>
					<text class="ad-extra-value">{{ item.department_name }}</text>
				</view>
				<view v-if="item.item_name" class="ad-item-extra">
					<text class="ad-extra-label">采购物品名称：</text>
					<text class="ad-extra-value">{{ item.item_name }}</text>
				</view>
				<view v-if="item.asset_price" class="ad-item-extra">
					<text class="ad-extra-label">资产预计价格：</text>
					<text class="ad-extra-value">{{ item.asset_price }}</text>
				</view>
				<view class="ad-item-foot">
					<text class="ad-item-no">{{ item.sp_no || '' }}</text>
					<text class="ad-item-time">{{ item.apply_time_text || '' }}</text>
				</view>
			</view>
		</view>

		<!-- 空状态 -->
		<view v-if="!loading && records.length === 0" class="ad-empty">
			<view class="ad-empty-icon">📋</view>
			<view class="ad-empty-text">{{ error_msg || '已扫描的记录中暂无该模板的审批' }}</view>
			<view v-if="has_more" class="ad-empty-text">请用上方分页继续查找</view>
			<view v-if="error_msg" class="ad-retry" @tap="reload">重新加载</view>
		</view>

		<!-- 加载 / 底部提示 -->
		<view v-if="loading" class="ad-loading">{{ scan_total > 0 ? ('扫描中 ' + scan_done + '/' + scan_total + ' 页') : '加载中...' }}</view>
		<view v-else-if="records.length > 0" class="ad-more ad-more-disabled">已加载 {{ records.length }} 条 · 第 {{ cur_page }} / {{ total_pages }} 页</view>

		<!-- 审批详情弹层 -->
		<view v-if="detail_visible" class="ad-mask" @tap="closeDetail">
			<view class="ad-pop" @tap.stop>
				<view class="ad-pop-head">
					<text class="ad-pop-title">{{ detail.name || '审批详情' }}</text>
					<text class="ad-pop-close" @tap="closeDetail">✕</text>
				</view>
				<scroll-view scroll-y class="ad-pop-body">
					<view v-if="detail_loading" class="ad-pop-loading">加载中...</view>
					<view v-else-if="detail_error" class="ad-pop-loading">{{ detail_error }}</view>
					<block v-else>
						<view class="ad-pop-row">
							<text class="ad-pop-label">审批单号</text>
							<text class="ad-pop-value">{{ detail.sp_no || '——' }}</text>
						</view>
						<view class="ad-pop-row">
							<text class="ad-pop-label">审批状态</text>
							<text class="ad-pop-value">{{ detail.status_name || '——' }}</text>
						</view>
						<view class="ad-pop-row">
							<text class="ad-pop-label">申请人</text>
							<text class="ad-pop-value">{{ detail.applyer_name || '——' }}</text>
						</view>
						<view class="ad-pop-row">
							<text class="ad-pop-label">所属部门</text>
							<text class="ad-pop-value">{{ detail.department_name || '——' }}</text>
						</view>
						<view class="ad-pop-row">
							<text class="ad-pop-label">申请时间</text>
							<text class="ad-pop-value">{{ detail.apply_time_text || '——' }}</text>
						</view>
						<view v-if="form_fields.length > 0" class="ad-pop-divider"></view>
						<view v-for="(f, fi) in form_fields" :key="fi" class="ad-pop-field">
							<view class="ad-pop-field-label">{{ f.label }}</view>
							<view class="ad-pop-field-value">{{ f.value }}</view>
						</view>
					</block>
				</scroll-view>
			</view>
		</view>
	</view>
</template>

<script>
	var app = getApp();
	var PAGE_SIZE = 20;

	export default {
		data() {
			return {
				template_id: '',
				template_name: '',
				records: [],
				cur_page: 1,
				total_pages: 0,
				page_input: '',
				loaded_pages: {},
				scan_done: 0,
				scan_total: 0,
				total: 0,
				scanned: 0,
				has_more: true,
				loading: true,
				error_msg: '',
				detail_visible: false,
				detail_loading: false,
				detail_error: '',
				detail: {},
				form_fields: [],
				stat_key: 'item',
				stat_title: '',
				stat_total: 0,
				stat_center_label: '',
				stat_items: [],
				stat_tabs: [
					{ key: 'applyer', label: '申请人' },
					{ key: 'dept', label: '部门' },
					{ key: 'item', label: '采购物品' },
					{ key: 'price', label: '资产预计价格' }
				]
			};
		},

		onLoad(options) {
			this.template_id = (options && options.template_id) ? decodeURIComponent(options.template_id) : '';
			this.template_name = (options && options.name) ? decodeURIComponent(options.name) : '';
			if (this.template_name) {
				uni.setNavigationBarTitle({ title: this.template_name });
			}
			if (!this.template_id) {
				this.loading = false;
				this.error_msg = '缺少模板ID参数';
				return;
			}
			this.loading = false;
			this.loadPages(1);
		},

		onPullDownRefresh() {
			this.reload();
		},

		methods: {
			reload() {
				var self = this;
				self.records = [];
				self.scanned = 0;
				self.total = 0;
				self.total_pages = 0;
				self.cur_page = 1;
				self.page_input = '';
				self.loaded_pages = {};
				self.has_more = true;
				self.error_msg = '';
				self.loading = false;
				self.loadPages(1);
			},

			fetchPage(page_no, cb) {
				var self = this;
				var base = ((app.globalData.data && app.globalData.data.request_url) || '').replace(/\/$/, '');
				var api_url = base + '/api/plugins/index?pluginsname=qw&pluginscontrol=approval&pluginsaction=index&template_id=' + encodeURIComponent(self.template_id) + '&page=' + page_no + '&page_size=' + PAGE_SIZE;
				uni.request({
					url: api_url,
					method: 'GET',
					data: {},
					dataType: 'json',
					success: (res) => {
						var d = res.data || {};
						console.log('审批记录接口返回 page ' + page_no + ':', d);
						if (!d.list || !Array.isArray(d.list)) {
							cb(d.msg || '获取审批记录失败');
							return;
						}
						cb(null, d);
					},
					fail: (err) => {
						console.log('审批记录接口请求失败:', err);
						cb('网络异常，请稍后重试');
					}
				});
			},

			// 扫描 1~target 页中尚未加载的页，累加记录后统一重算统计
			loadPages(target) {
				var self = this;
				if (self.loading) return;
				uni.stopPullDownRefresh();
				self.loading = true;
				self.error_msg = '';
				var pages = [];
				for (var p = 1; p <= target; p++) {
					if (!self.loaded_pages[p]) pages.push(p);
				}
				self.scan_done = 0;
				self.scan_total = pages.length;
				var exist = {};
				self.records.forEach(function(r) {
					exist[r.id || r.sp_no] = true;
				});
				var new_matched = [];
				var index = 0;
				var running = 0;
				var finished = false;
				var next = function() {
					while (running < 3 && index < pages.length) {
						var pno = pages[index];
						index++;
						running++;
						self.fetchPage(pno, function(err, d) {
							running--;
							if (err) {
								if (!self.error_msg) self.error_msg = err;
							} else {
								self.loaded_pages[pno] = true;
								self.total = d.total || self.total;
								self.total_pages = PAGE_SIZE > 0 ? Math.ceil(self.total / PAGE_SIZE) : 0;
								self.scanned += d.list.length;
								var matched = d.list.filter(function(it) {
									return it && it.template_id === self.template_id;
								});
								matched.forEach(function(it) {
									var key = it.id || it.sp_no;
									if (exist[key]) return;
									exist[key] = true;
									self.records.push(it);
									new_matched.push(it);
								});
							}
							self.scan_done++;
							next();
						});
					}
					if (!finished && running === 0 && index >= pages.length) {
						finished = true;
						self.finishScan(target, new_matched);
					}
				};
				next();
			},

			finishScan(target, new_matched) {
				var self = this;
				self.cur_page = target;
				self.page_input = String(target);
				self.has_more = self.scanned < self.total;
				self.renderStat(self.stat_key || 'item');
				self.loadExtras(new_matched, function() {
					self.renderStat(self.stat_key || 'item');
					self.loading = false;
				});
			},

			goPage(target) {
				if (this.loading) return;
				if (target < 1) {
					app.globalData.showToast('已经是第一页');
					return;
				}
				if (this.total_pages > 0 && target > this.total_pages) {
					app.globalData.showToast('页码不能超过 ' + this.total_pages);
					return;
				}
				this.loadPages(target);
			},

			// 逐条补全表单字段（采购物品名称 / 资产预计价格），限流 5 并发
			loadExtras(records, onDone) {
				var self = this;
				var queue = records.slice();
				var running = 0;
				var finished = false;
				var next = function() {
					while (running < 5 && queue.length > 0) {
						var rec = queue.shift();
						running++;
						self.fetchExtra(rec, function() {
							running--;
							next();
						});
					}
					if (!finished && running === 0 && queue.length === 0) {
						finished = true;
						if (onDone) onDone();
					}
				};
				next();
			},

			fetchExtra(rec, done) {
				var self = this;
				if (!rec || rec._extra_loaded) {
					done();
					return;
				}
				rec._extra_loaded = true;
				var base = ((app.globalData.data && app.globalData.data.request_url) || '').replace(/\/$/, '');
				var api_url = base + '/api/plugins/index?pluginsname=qw&pluginscontrol=approval&pluginsaction=detail&id=' + encodeURIComponent(rec.id || '');
				uni.request({
					url: api_url,
					method: 'GET',
					data: {},
					dataType: 'json',
					success: (res) => {
						var d = res.data || {};
						var fields = Array.isArray(d.form_data_view) ? d.form_data_view : [];
						var item_name = '';
						var asset_price = '';
						fields.forEach(function(f) {
							var label = String(f.label || '');
							if (!item_name && (label.indexOf('物品') >= 0 || label.indexOf('品名') >= 0)) {
								item_name = self.formatValue(f.value);
							}
							if (!asset_price && (label.indexOf('价格') >= 0 || label.indexOf('金额') >= 0)) {
								asset_price = self.formatValue(f.value);
							}
						});
						if (item_name === '——') item_name = '';
						if (asset_price === '——') asset_price = '';
						self.$set(rec, 'item_name', item_name);
						self.$set(rec, 'asset_price', asset_price);
					},
					complete: () => {
						done();
					}
				});
			},

			getStatusType(item) {
				var status = item.sp_status;
				if (status === 2 || status === '2') return 'pass';
				if (status === 3 || status === '3') return 'reject';
				return 'doing';
			},

			openDetail(item) {
				var self = this;
				var id = item.id || '';
				var sp_no = item.sp_no || '';
				if (!id && !sp_no) {
					app.globalData.showToast('该记录缺少详情参数');
					return;
				}
				self.detail = {
					name: item.name || '审批详情',
					sp_no: sp_no,
					status_name: item.status_name || '',
					applyer_name: item.applyer_name || '',
					department_name: item.department_name || '',
					apply_time_text: item.apply_time_text || ''
				};
				self.form_fields = [];
				self.detail_error = '';
				self.detail_loading = true;
				self.detail_visible = true;

				var base = ((app.globalData.data && app.globalData.data.request_url) || '').replace(/\/$/, '');
				var api_url = base + '/api/plugins/index?pluginsname=qw&pluginscontrol=approval&pluginsaction=detail';
				api_url += id ? ('&id=' + encodeURIComponent(id)) : ('&sp_no=' + encodeURIComponent(sp_no));
				uni.request({
					url: api_url,
					method: 'GET',
					data: {},
					dataType: 'json',
					success: (res) => {
						var d = res.data || {};
						console.log('审批详情接口返回:', d);
						if (d.code && d.code != 0) {
							self.detail_error = d.msg || '获取审批详情失败';
							return;
						}
						self.detail = Object.assign({}, self.detail, {
							name: d.name || self.detail.name,
							sp_no: d.sp_no || self.detail.sp_no,
							status_name: d.status_name || self.detail.status_name,
							applyer_name: d.applyer_name || self.detail.applyer_name,
							department_name: d.department_name || self.detail.department_name,
							apply_time_text: d.apply_time_text || self.detail.apply_time_text
						});
						var fields = Array.isArray(d.form_data_view) ? d.form_data_view : [];
						self.form_fields = fields.map(function(f) {
							return {
								label: f.label || '',
								value: self.formatValue(f.value)
							};
						});
					},
					fail: (err) => {
						console.log('审批详情接口请求失败:', err);
						self.detail_error = '网络异常，请稍后重试';
					},
					complete: () => {
						self.detail_loading = false;
					}
				});
			},

			formatValue(value) {
				if (value === null || value === undefined || value === '') return '——';
				if (Array.isArray(value)) {
					return value.map(function(v) {
						return (v && typeof v === 'object') ? JSON.stringify(v) : v;
					}).join('、') || '——';
				}
				if (typeof value === 'object') {
					try {
						return JSON.stringify(value);
					} catch (e) {
						return '——';
					}
				}
				return String(value);
			},

			closeDetail() {
				this.detail_visible = false;
				this.form_fields = [];
				this.detail = {};
			},

			// 切换统计维度
			switchStat(key) {
				this.renderStat(key);
			},

			prevPage() {
				if (this.loading) return;
				if (this.cur_page <= 1) {
					app.globalData.showToast('已经是第一页');
					return;
				}
				this.goPage(this.cur_page - 1);
			},

			nextPage() {
				if (this.loading) return;
				if (this.total_pages > 0 && this.cur_page >= this.total_pages) {
					app.globalData.showToast('已经是最后一页');
					return;
				}
				this.goPage(this.cur_page + 1);
			},

			jumpPage() {
				if (this.loading) return;
				var n = parseInt(this.page_input, 10);
				if (isNaN(n) || n < 1) {
					app.globalData.showToast('请输入正确的页码');
					return;
				}
				this.goPage(n);
			},

			renderStat(key) {
				var self = this;
				var title_map = { applyer: '申请人', dept: '部门', item: '采购物品', price: '资产预计价格' };
				var center_map = { applyer: '申请人数', dept: '部门数', item: '采购物品数', price: '记录数' };
				var field_map = { applyer: 'applyer_name', dept: 'department_name', item: 'item_name', price: 'asset_price' };
				var palette = ['#5B8FF9', '#5AD8A6', '#F6BD16', '#E8684A', '#9270CA', '#FF9D4D', '#269A99', '#FF99C3', '#6DC8EC', '#FF6B6B'];
				var field = field_map[key];
				var counts = {};
				var total = 0;
				self.records.forEach(function(r) {
					var v = r[field];
					if (v === null || v === undefined) return;
					v = String(v).trim();
					if (!v) return;
					counts[v] = (counts[v] || 0) + 1;
					total++;
				});
				var keys = Object.keys(counts).sort(function(a, b) {
					return counts[b] - counts[a];
				});
				self.stat_key = key;
				self.stat_title = title_map[key];
				self.stat_center_label = center_map[key];
				self.stat_total = total;
				self.stat_items = keys.map(function(k, i) {
					var p = total > 0 ? Math.round(counts[k] / total * 1000) / 10 : 0;
					return {
						label: k,
						count: counts[k],
						percent: p,
						color: palette[i % palette.length]
					};
				});
				self.$nextTick(function() {
					setTimeout(function() {
						self.drawDonut();
					}, 80);
					setTimeout(function() {
						self.drawDonut();
					}, 300);
				});
			},

			// 绘制环形图
			drawDonut() {
				var items = this.stat_items;
				if (!items || items.length === 0) return;
				var total = this.stat_total;
				var size = 200;
				var cx = size / 2;
				var cy = size / 2;
				var radius = size / 2 - 4;
				var inner = radius * 0.62;
				var ctx = uni.createCanvasContext('statDonut', this);
				ctx.clearRect(0, 0, size, size);
				var start = -Math.PI / 2;
				items.forEach(function(it) {
					var angle = total > 0 ? (it.count / total) * Math.PI * 2 : 0;
					if (angle <= 0) return;
					ctx.beginPath();
					ctx.arc(cx, cy, radius, start, start + angle);
					ctx.arc(cx, cy, inner, start + angle, start, true);
					ctx.closePath();
					ctx.setFillStyle(it.color);
					ctx.fill();
					ctx.setLineWidth(2);
					ctx.setStrokeStyle('#ffffff');
					ctx.stroke();
					start += angle;
				});
				ctx.draw();
			}
		}
	};
</script>

<style>
	.ad-page {
		min-height: 100vh;
		background: #f4f5f7;
		padding: 30rpx;
		box-sizing: border-box;
	}

	/* 模板信息 */
	.ad-header {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-radius: 20rpx;
		padding: 32rpx 28rpx;
		margin-bottom: 24rpx;
	}
	.ad-header-name {
		font-size: 34rpx;
		font-weight: 600;
		color: #fff;
		line-height: 1.4;
	}
	.ad-header-id {
		margin-top: 12rpx;
		font-size: 22rpx;
		color: rgba(255, 255, 255, 0.75);
		word-break: break-all;
	}
	.ad-header-stat {
		margin-top: 18rpx;
		font-size: 22rpx;
		color: rgba(255, 255, 255, 0.85);
	}

	/* 记录列表 */
	.ad-list {
		display: flex;
		flex-direction: column;
		gap: 24rpx;
	}
	.ad-item {
		background: #fff;
		border-radius: 20rpx;
		padding: 28rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
	}
	.ad-item-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}
	.ad-item-view {
		flex-shrink: 0;
		font-size: 24rpx;
		color: #667eea;
		padding: 6rpx 0 6rpx 24rpx;
	}
	.ad-item-title {
		flex: 1;
		min-width: 0;
		font-size: 30rpx;
		font-weight: 600;
		color: #1f2937;
		line-height: 1.4;
		margin-right: 16rpx;
	}
	.ad-item-status {
		flex-shrink: 0;
		font-size: 22rpx;
		padding: 6rpx 18rpx;
		border-radius: 24rpx;
	}
	.ad-status-doing {
		background: rgba(230, 162, 60, 0.12);
		color: #e6a23c;
	}
	.ad-status-pass {
		background: rgba(103, 194, 58, 0.12);
		color: #67c23a;
	}
	.ad-status-reject {
		background: rgba(245, 87, 108, 0.12);
		color: #f5576c;
	}
	.ad-item-extra {
		display: flex;
		align-items: flex-start;
		margin-top: 10rpx;
	}
	.ad-extra-label {
		flex-shrink: 0;
		font-size: 25rpx;
		color: #9ca3af;
	}
	.ad-extra-value {
		flex: 1;
		min-width: 0;
		font-size: 25rpx;
		color: #4b5563;
		word-break: break-all;
	}
	.ad-item-foot {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-top: 12rpx;
	}
	.ad-item-no {
		font-size: 22rpx;
		color: #b0b3bb;
	}
	.ad-item-time {
		font-size: 22rpx;
		color: #b0b3bb;
	}

	/* 空状态 */
	.ad-empty {
		padding: 140rpx 40rpx;
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.ad-empty-icon {
		font-size: 96rpx;
		margin-bottom: 20rpx;
	}
	.ad-empty-text {
		font-size: 26rpx;
		color: #9ca3af;
		text-align: center;
		line-height: 1.6;
	}
	.ad-retry {
		margin-top: 30rpx;
		padding: 14rpx 44rpx;
		font-size: 26rpx;
		color: #fff;
		border-radius: 32rpx;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	}

	/* 加载 */
	.ad-loading {
		padding: 40rpx 0;
		text-align: center;
		font-size: 26rpx;
		color: #9ca3af;
	}
	.ad-more {
		margin: 30rpx 0 20rpx;
		text-align: center;
		font-size: 26rpx;
		color: #667eea;
		padding: 20rpx 0;
	}
	.ad-more-disabled {
		color: #b0b3bb;
	}

	/* 审批详情弹层 */
	.ad-mask {
		position: fixed;
		left: 0;
		top: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.45);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 99;
	}
	.ad-pop {
		width: 640rpx;
		max-height: 78vh;
		background: #fff;
		border-radius: 24rpx;
		overflow: hidden;
		display: flex;
		flex-direction: column;
	}
	.ad-pop-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 28rpx 28rpx 20rpx;
		border-bottom: 1rpx solid #f0f1f3;
	}
	.ad-pop-title {
		flex: 1;
		min-width: 0;
		font-size: 30rpx;
		font-weight: 600;
		color: #1f2937;
	}
	.ad-pop-close {
		flex-shrink: 0;
		font-size: 32rpx;
		color: #9ca3af;
		padding-left: 24rpx;
	}
	.ad-pop-body {
		height: 60vh;
		padding: 20rpx 28rpx 30rpx;
		box-sizing: border-box;
	}
	.ad-pop-loading {
		padding: 80rpx 0;
		text-align: center;
		font-size: 26rpx;
		color: #9ca3af;
	}
	.ad-pop-row {
		display: flex;
		align-items: flex-start;
		padding: 14rpx 0;
	}
	.ad-pop-label {
		width: 160rpx;
		flex-shrink: 0;
		font-size: 25rpx;
		color: #9ca3af;
	}
	.ad-pop-value {
		flex: 1;
		min-width: 0;
		font-size: 26rpx;
		color: #1f2937;
		word-break: break-all;
	}
	.ad-pop-divider {
		height: 1rpx;
		background: #f0f1f3;
		margin: 18rpx 0;
	}
	.ad-pop-field {
		padding: 14rpx 0;
		border-bottom: 1rpx solid #f7f8fa;
	}
	.ad-pop-field-label {
		font-size: 24rpx;
		color: #9ca3af;
		line-height: 1.5;
	}
	.ad-pop-field-value {
		margin-top: 8rpx;
		font-size: 27rpx;
		color: #1f2937;
		line-height: 1.6;
		word-break: break-all;
	}

	/* 统计图表 */
	.st-card {
		background: #fff;
		border-radius: 20rpx;
		padding: 24rpx 24rpx 12rpx;
		margin-bottom: 24rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
	}
	.st-head {
		display: flex;
		align-items: baseline;
	}
	.st-title-wrap {
		display: flex;
		align-items: baseline;
		min-width: 0;
	}
	.st-title {
		font-size: 34rpx;
		font-weight: 600;
		color: #1f2937;
	}
	.st-total {
		margin-left: 10rpx;
		font-size: 22rpx;
		color: #9ca3af;
	}
	.st-chart-wrap {
		position: relative;
		display: flex;
		justify-content: center;
		padding: 10rpx 0 6rpx;
	}
	.st-canvas {
		width: 200px;
		height: 200px;
	}
	.st-center {
		position: absolute;
		left: 0;
		right: 0;
		top: 50%;
		transform: translateY(-50%);
		text-align: center;
	}
	.st-center-num {
		font-size: 46rpx;
		font-weight: 700;
		color: #1f2937;
		line-height: 1.1;
	}
	.st-center-label {
		margin-top: 6rpx;
		font-size: 22rpx;
		color: #9ca3af;
	}
	.st-legend {
		display: flex;
		flex-wrap: wrap;
		margin-top: 14rpx;
	}
	.st-legend-item {
		width: 50%;
		box-sizing: border-box;
		display: flex;
		align-items: center;
		padding: 8rpx 6rpx 8rpx 0;
	}
	.st-legend-dot {
		width: 16rpx;
		height: 16rpx;
		border-radius: 4rpx;
		margin-right: 10rpx;
		flex-shrink: 0;
	}
	.st-legend-name {
		flex: 1;
		min-width: 0;
		overflow: hidden;
		white-space: nowrap;
		text-overflow: ellipsis;
		font-size: 22rpx;
		color: #4b5563;
	}
	.st-legend-count {
		flex-shrink: 0;
		margin-left: 8rpx;
		font-size: 20rpx;
		color: #9ca3af;
	}
	.st-tabs {
		white-space: nowrap;
		padding: 18rpx 0 12rpx;
		border-top: 1rpx solid #f0f1f3;
		margin-top: 10rpx;
	}
	.st-tab {
		display: inline-block;
		padding: 12rpx 30rpx;
		margin-right: 16rpx;
		border-radius: 999rpx;
		border: 1rpx solid #e5e7eb;
		background: #fff;
		font-size: 24rpx;
		color: #4b5563;
	}
	.st-tab-active {
		background: #2f7bff;
		border-color: #2f7bff;
		color: #fff;
	}

	/* 分页 */
	.pg-bar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 20rpx 24rpx;
		margin-bottom: 24rpx;
		background: #fff;
		border-radius: 20rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
	}
	.pg-btn {
		padding: 10rpx 24rpx;
		border-radius: 999rpx;
		border: 1rpx solid #e5e7eb;
		background: #fff;
		font-size: 24rpx;
		color: #4b5563;
	}
	.pg-btn-disabled {
		color: #c4c8d0;
		border-color: #eef0f3;
	}
	.pg-center {
		display: flex;
		align-items: center;
	}
	.pg-input {
		width: 80rpx;
		height: 52rpx;
		line-height: 52rpx;
		text-align: center;
		border: 1rpx solid #e5e7eb;
		border-radius: 10rpx;
		font-size: 24rpx;
		color: #1f2937;
		margin-right: 8rpx;
	}
	.pg-text {
		font-size: 22rpx;
		color: #9ca3af;
		margin-right: 12rpx;
	}
	.pg-go {
		font-size: 24rpx;
		color: #2f7bff;
		padding: 6rpx 0;
	}
</style>
