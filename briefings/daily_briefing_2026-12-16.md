# ContentOS Daily Briefing -- 2026-12-16

- generated_at: 2026-12-16T15:00:00Z（America/New_York 周三场）
- pass: wednesday-9am-ET-no-BDC-post-researchy
- raw_material_count: 514（RSS/Atom 主列表 48h 窗内去重条目 253（24 个源成功；失败：DeepMind 解析失败、SERoundtable 连接关闭、ShopifyBlog/MarketplacePulse/GoogleDevelopers/xAI/Lengow/BigCommerce 404、Emarketer 403、Helium10 500）；补充 RSS（feeds2）：Shopify changelog 窗内 2、Google 博客 13、MarTech 7、Amazon Science 2、Microsoft Ads 0、ImportAI 0，其余失败；网页列表：AMZ123 快讯 /kx（154 条链接，其中 80 条为昨日列表未出现）、雨果跨境 /news（20 条，新增 21 条链接）、360KJT 英文新闻（新增 Shopee 越南站增值税与费率、TikTok Shop 韩加澳两条）、SERoundtable 首页（新增 13 条链接）、Shopify changelog 网页（Buy again 一条）、Grok Bot changelog 网页（最新仍为 1.11.3，Dec 14，与昨日一致）、亿邦动力首页；Grok Bot 商家页 404；本轮请求文章页 65 个（SocialMediaToday 文章页 403、RetailDive 文章页 403、雨果跨境 dbd69e0328c5 404（链接抄录有误，未采用）、SEJ 一条猜测 URL 404，其余成功）；X 公开搜索 3 次（Grok Bot 25 条、@bot 原创 2 条、电商卖家 25 条）；Day1 Global 市场快照 2 个接口；含重叠，不是独立事件数。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=1
- must_reads: 20 · also: 16 · topics: 5 · drafts: 3

## 发布策略

今日是周三（America/New_York），适合发带生效日的费用与流程检查清单（如 2027/1/1 Shopee 越南站费率、12/22 TikTok Shop 与 Tokopedia 费用调整、2027/3/1 亚马逊 SB 成本控制弃用）。市场快照抓取于 2026-12-16T14:22:10.782Z（约早上 9:22 ET），美股字段 marketState=closed，视为昨日收盘：NVDA 119.22（-3.56%）/ TSLA 366.18（1.00%）/ SHOP 168.52（2.61%）/ GOOG 258.92（-1.57%）；S&P 500 6893.46（-1.30%），VIX 24.34（-4.17%）。BTC 约 43352（24h -4.24%），Crypto Fear & Greed=5（Extreme fear），CNN Fear & Greed=24（extreme fear），btcScore=42.4（偏恐慌）。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/15）选题（Shopee 新加坡官方海外仓处理费分档、亚马逊日本站 2027 费用、北美站便携电源 TIC、Merchant Center 自动图片优化、Grok Bot Outlook 邮件触发例行）今日均未复用为脊柱。Grok Bot changelog 仍为 1.11.3（Dec 14）；@bot 12/15 发布 code mode 例行提速与省 token，今日 Grok Bot 选题据此做例行用量前后对比，slug 不同。d4_count=1。亚马逊捆绑包装规则（12/4 已作选题）、TikTok Shop 欧盟责任人合同（12/8 已进 must_reads）、YouTube 广告结账（12/11 已作选题）、亚马逊视频验证（12/11 已进 must_reads）、Lazada 每周结款（12/14 已作选题）按往日 event 去重移入延伸阅读。pending/ 根目录均为 11 月初旧条目，未自动提升。未自动发帖，也未通知任何人。

## 今日选题

### 1. Shopee 越南站 2027/1/1 起平台服务费增值税由 8% 恢复为 10%：30 分钟导出越南站在售商品，按新含税费率重算佣金、交易手续费和基础设施费，标出毛利变薄需要调价的商品

- theme_slug: `shopee-vietnam-vat-restore-10pct-fee-margin-recalc-1216`
- admission: b+c · heat: high · format: 成本拆解
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: 360KJT 12/16 与 AMZ123 快讯引 Shopee 卖家学习中心 12/15 通知：越南站平台服务费的优惠增值税 8% 到 2026 年底到期，暂无延期信息；2027/1/1（当地时间）起恢复 10%。跨境直邮店含增值税的佣金由 18% 升至 18.33%，交易手续费由 6% 升至 6.11%，平台基础设施费由每单 3000 越南盾升至 3056 越南盾，VCX 活动服务费由 5.5% 调至 5.6%。新费率只适用于生效日起已完成的订单。30 分钟动作：①导出越南站在售商品的售价、成本与当前费用；②按新费率逐项替换佣金、交易手续费、基础设施费和活动服务费；③算出单件毛利变化，标出接近盈亏线的商品；④决定调价或调整促销力度，并确认三方仓店铺适用的费率表。仅适用于越南站，未实测。
- reasoning: 命中 Admission (b) 费率数字可归因到 Shopee 通知、(c) 费率变更。platform_family: Shopee。配额：Shopee 今日第 1 条（≤2）。跨日去重：12/15 选题为 Shopee 新加坡官方海外仓处理费，slug 不同，站点与事件不同。评分卡：赛道 25 + 动作 23 + 新鲜 15 + 证据 14 + 渠道 9 + 差异 9 = 95。

### 2. Amazon Ads 2027/3/1 起弃用 Sponsored Brands 成本控制：30 分钟找出仍开启成本控制的 SB 活动，记录当前实际 CPC 与各目标保存的出价，提前决定接手后的出价

- theme_slug: `amazon-sb-cost-controls-deprecation-bid-review-1216`
- admission: b+c · heat: medium · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- hooks: 大部分人用 X 的方式是错的
- angle: PPC Land 12/15：Amazon Ads 帮助页修订版写明 2027/3/1 弃用 Sponsored Brands 成本控制；此后未退出成本控制的目标改用各自设定的出价。成本控制自 2024/8/8 推出，由系统按目标平均 CPC 或每千次可见展示成本自动调价。PPC Land 提醒，长期交给系统调价的目标，其保存出价可能数月未调整。30 分钟动作：①在广告后台筛出 Sponsored Brands 活动，找出仍启用成本控制的活动；②导出近 30 天各关键词或商品投放的实际 CPC、花费和销售；③对比各目标当前保存的出价，标出差距较大的目标；④在 3/1 前决定每个目标接手后的出价，并在切换后观察几天的 CPC 与 ACOS。Amazon 未单独公告，以帮助页为准；未实测。
- reasoning: 命中 Admission (b) 出价与 CPC 可对照账户数据、(c) 成本控制开关/出价方式变更。platform_family: Amazon。配额：Amazon 今日第 1 条（≤2）。跨日去重：近几日 Amazon 选题为日本站费用、便携电源 TIC、仓储费阶梯等，slug 不同。评分卡：赛道 24 + 动作 22 + 新鲜 15 + 证据 13 + 渠道 8 + 差异 9 = 91。

### 3. TikTok Shop 异常退货异议：无 Speedy refund 标签 2 个工作日内点 Reject，有标签 15 个自然日内点 Appeal——30 分钟把打包与拆退货录像固定成仓库 SOP，并按时限处理待异议的退货

- theme_slug: `tiktok-shop-return-dispute-evidence-sop-reject-appeal-1216`
- admission: a · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 大部分人用 X 的方式是错的
- angle: AMZ123 快讯与雨果跨境 12/16：拆收退货时发现空箱、错货或破损件，持有证据且尚未接受包裹，可以提出异议。无 Speedy refund 标签的退货须在 2 个工作日内点 Reject，有标签的须在 15 个自然日内点 Appeal，时限从退货送达当日起算；一旦接受包裹就不能再提出异议。平台核实证据有效后，货款仍归卖家。30 分钟动作：①把打包录像定为两步：先拍商品入箱，再拍封箱包裹与面单；②把拆退货录像定为：先拍未拆封包裹与面单，再边拆边拍内部物件；③导出近期退货，找出空箱、错货、破损的退货，看是否有 Speedy refund 标签并算出截止时间；④在时限内提交 Reject 或 Appeal 并上传视频和照片。雨果跨境相关页面附注英文说明面向墨西哥与巴西，其他站点以当地卖家中心规则为准；未实测。
- reasoning: 命中 Admission (a) 30 分钟可执行的客服/售后动作（退货异议与举证 SOP）。platform_family: TikTok。配额：TikTok 今日第 1 条（≤2）。跨日去重：12/14 选题为 TikTok Shop 东南亚差评率，slug 不同，事件不同。评分卡：赛道 24 + 动作 23 + 新鲜 15 + 证据 12 + 渠道 8 + 差异 8 = 90。

### 4. Shopify 客户账户“Buy again”现在会带入刻字、礼品留言等定制信息：30 分钟用一笔旧的个性化订单下测试复购单，确认客户能看到并修改旧内容，且进入生产或打包环节的是正确版本

- theme_slug: `shopify-buy-again-personalization-carryover-test-1216`
- admission: a+c · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 实测了 X，结果…
- angle: Shopify changelog 12/15：客户点击 Buy again 后，订阅商品保留销售方案与订阅价（方案不可用时不加入），刻字、姓名缩写、礼品留言等行项目属性带入新购物车，附加商品跟随主商品；已启用 Buy again 按钮的店铺自动生效。EcomCrew 12/15 指出，个性化商品复购时可能把旧的刻字、日期或收礼人信息原样带入新订单。30 分钟动作：①确认结账设置中 Buy again 是否启用；②找一笔带刻字或礼品留言的旧订单，从客户账户点 Buy again；③在手机上查看带入的定制信息是否清楚、结账前能否修改；④跟到订单、打包单或制作文件，确认最终使用的是哪一版内容；⑤如有问题，在商品页或订单确认邮件中提示复购买家核对定制信息。changelog 未说明是否会带入外部设计应用中保存的文件；未实测。
- reasoning: 命中 Admission (a) 30 分钟可执行的订单/客服检查、(c) 复购流程行为变更。platform_family: Shopify。配额：Shopify 今日第 1 条（≤2）。跨日去重：近几日无 Shopify 家族选题脊柱。评分卡：赛道 23 + 动作 22 + 新鲜 15 + 证据 14 + 渠道 8 + 差异 9 = 91。

### 5. Grok Bot 例行任务改用 code mode 转成可重复脚本：官方称例行运行速度提升一倍、复杂任务 token 减少 30%——30 分钟挑一个每天运行的店铺数据汇总例行，记录一周运行时长与用量作前后对比（D4：常规流程）

- theme_slug: `grok-bot-code-mode-routine-scripts-usage-before-after-1216`
- admission: a · heat: medium · format: 方法论
- tracks: 🤖 AI 前沿, 🛒 AI 电商自动化
- tags: D4:常规流程, Grok Bot × 电商运营
- hooks: 终于搞清楚了 XX
- angle: Grok Bot 官方 @bot 12/15 21:06Z：Using code mode, we transform routines into repeatable scripts. Routines now run twice as fast and uses 30% fewer tokens on complex tasks. Grok Bot changelog 网页今日仍为 1.11.3（Dec 14），未记录此项；官方帖未说明是否需要手动开启。30 分钟动作（常规流程清单）：①列出当前所有例行，挑一个每天运行、只读的店铺数据汇总例行（如订单、退货或广告花费汇总）；②记录它过去几次运行的时长与用量，作为基线；③确认该例行只做汇总，不自动改价、回复或付款；④连续一周记录运行时长、用量和输出是否完整；⑤一周后对比基线，再决定是否推广到其他例行。官方数字为平台口径，个人账户的实际变化需自行记录；未实测。
- reasoning: 命中 Admission (a) 的 D4 例外：带 30 分钟可执行清单的 Grok Bot 常规流程题，并落到店铺数据汇总例行。D4 方向：常规流程 + ×电商运营。platform_family: Grok Bot/xAI。配额：Grok Bot 今日第 1 条（≤2）。跨日去重：12/13、12/14 为 Grok Bot 例行盘点与连接器预检，12/15 为 Outlook 邮件触发例行配置；今日基于 12/15 官方 code mode 公告，slug 与角度不同。评分卡：赛道 22 + 动作 21 + 新鲜 15 + 证据 12 + 渠道 8 + 差异 7 = 85。

## 今日必看

### 1. [Shopee 越南站 2027/1/1 起平台服务费增值税由 8% 恢复为 10%：跨境直邮店含税佣金 18%→18.33%，交易手续费 6%→6.11%，基础设施费每单 3000→3056 越南盾](https://www.360kjt.com/en/news/shopee-vietnam-vat-incentive-expiry-fee-update-20270101)

- event_id: `shopee-vietnam-vat-incentive-expiry-fee-update-20270101` · 360KJT / Shopee Seller Learning Center · 2026-12-16T01:10:00Z · age_hours=13 · 🛒 AI 电商自动化
- 360KJT 12/16 引 Shopee 卖家学习中心 12/15 通知：按越南国会第 204/2025/QH15 号决议，2025/7/1–2026/12/31 平台服务费适用 8% 优惠增值税，暂无延期信息；2027/1/1（当地时间）起恢复 10%。跨境直邮店及三方仓店铺的佣金、交易手续费与服务费率同步调整；跨境直邮店 VCX 活动服务费由 5.5% 调至 5.6%。新费率仅适用于生效日起订单状态为已完成的订单，佣金在订单结算拨款时扣除。仅适用于越南站。
- 补充：[AMZ123 快讯同日报道同一通知](https://www.amz123.com/kx/LaOWrnXE)

### 2. [Amazon Ads 帮助页：2027/3/1 起弃用 Sponsored Brands 成本控制；此后未退出成本控制的投放目标改用各自设定的出价](https://ppc.land/amazon-will-drop-its-sponsored-brands-cost-controls-on-march-1-2027/)

- event_id: `amazon-sponsored-brands-cost-controls-deprecation-20270301` · PPC Land · 2026-12-15T22:04:37Z · age_hours=16 · 🎨 创意广告
- PPC Land 12/15：Amazon Ads 帮助页“Understand Cost controls for sponsored ads”的修订版在美、英、德三站上线，写明 2027/3/1 弃用 Sponsored Brands 成本控制。成本控制自 2024/8/8 推出，由系统按目标平均 CPC 或每千次可见展示成本自动调整出价；停用后各目标按自身保存的出价运行，关键词或商品投放仍可单独设价。PPC Land 提醒，自功能上线以来交给系统调价的目标，其保存出价可能数月未调整。Amazon 未单独公告，帮助页无变更日志。

### 3. [TikTok Shop 异常退货异议规则：拆收退货发现空箱、错货或破损且尚未接受包裹时，无 Speedy refund 标签须在 2 个工作日内点 Reject，有标签须在 15 个自然日内点 Appeal](https://www.amz123.com/kx/xnBsCsnU)

- event_id: `tiktok-shop-return-dispute-reject-appeal-windows` · AMZ123 快讯 / 雨果跨境 · 2026-12-16T08:15:11Z · age_hours=6 · 🛒 AI 电商自动化
- AMZ123 快讯与雨果跨境 12/16：卖家拆收退货时若发现空箱、错货或破损件，持有证据且尚未接受包裹，可提出异议。无 Speedy refund 标签（买家尚未获退款）须在 2 个工作日内点 Reject；有该标签（买家已提前获退款）须在 15 个自然日内点 Appeal；时限自退货送达当日起算。平台核实证据有效后货款仍归卖家。建议打包时先拍商品入箱、再拍封箱包裹与面单；拆退货时先拍未拆封包裹与面单、再边拆边拍内部物件。雨果跨境同日另发部分退款、退货运费责任、在途及退货丢失责任、低价商品免退货退款等说明，附注英文页面面向墨西哥与巴西。
- 补充：[雨果跨境：异常退货先录像、不接受包裹，再按时限点 Reject 或 Appeal](https://www.cifnews.com/news/713beba9007d)
- 补充：[雨果跨境：微小瑕疵订单可先在 Chat 商定金额，在 Manage returns 点 Offer partial refund；买家接受的部分退款不影响卖家责任退货退款率](https://www.cifnews.com/news/3c1c555fa5e8)
- 补充：[雨果跨境：退货运费按买家所选退货原因划分，买家改主意由平台出、商品有问题由商家出；原因不符可申诉](https://www.cifnews.com/news/bc2809a62db2)
- 补充：[雨果跨境：退货寄回途中丢失，可在买家寄出后第 14 天至第 29 天之间申诉索赔](https://www.cifnews.com/news/69c6d0c05daf)
- 补充：[雨果跨境：低价商品（墨西哥不超过 75 比索、巴西不超过 25 雷亚尔）可能直接退款免退货；商品有问题时退款从商家货款扣除](https://www.cifnews.com/news/89b949c6b9f1)

### 4. [Shopify 客户账户“Buy again”支持订阅、定制信息和附加商品：刻字、姓名缩写、礼品留言会带入新购物车；订阅方案已不可用时该商品不会被加入](https://changelog.shopify.com/posts/buy-again-in-customer-accounts-now-supports-subscriptions-customizations-and-add-ons)

- event_id: `shopify-buy-again-subscriptions-customizations-addons-1215` · Shopify changelog / EcomCrew · 2026-12-15T21:00:00Z · age_hours=18 · 🛒 AI 电商自动化
- Shopify changelog 12/15：客户点击 Buy again 后，购物车会带入更多原订单信息。订阅商品保留销售方案与订阅价，方案不可用时该商品不加入，也不会改为一次性购买；刻字、姓名缩写、礼品留言等行项目属性带入新购物车；礼品包装、保修等附加商品跟随主商品，主商品缺货时一并略去；商品售罄、库存低或不再可售时，客户在进入购物车前会看到变化摘要；超过 100 个行项目的订单也可再次购买。已在结账设置中启用 Buy again 按钮的店铺自动生效，无需设置。EcomCrew 指出，个性化商品再次购买时可能带上旧的刻字内容，建议下测试单确认客户能否在结账前修改。
- 补充：[EcomCrew 12/15：个性化商品复购可能复制旧刻字，建议测试从旧订单到生产队列的完整路径](https://www.ecomcrew.com/shopify-buy-again-now-copies-engravings-into-new-orders/)

### 5. [Grok Bot 官方 @bot 12/15：用 code mode 把例行任务转成可重复脚本，例行运行速度提升一倍，复杂任务 token 用量减少 30%](https://x.com/bot/status/2132945446033133958)

- event_id: `grok-bot-code-mode-routines-scripts-faster-fewer-tokens-1215` · @bot on X · 2026-12-15T21:06:37Z · age_hours=17 · 🤖 AI 前沿
- @bot on X 12/15 21:06Z：“Your Grok Bot usage now goes much further. Using code mode, we transform routines into repeatable scripts. Routines now run twice as fast and uses 30% fewer tokens on complex tasks.” 该帖截至本轮读取约 252 万次展示。Grok Bot changelog 网页今日仍为最新 1.11.3（Dec 14），未记录此项；帖文未说明是否需要卖家手动开启或配置。

### 6. [Google Merchant Center 新增 AI 生成的“短标题”：为 YouTube、Discover 等视觉版位自动生成较短的商品标题；Google 称短标题平均带来 5.5% 的点击提升](https://www.seroundtable.com/google-merchant-center-auto-short-titles-feature-42771.html)

- event_id: `google-merchant-center-ai-generated-short-titles` · Search Engine Roundtable · 2026-12-16T12:31:00Z · age_hours=2 · 🎨 创意广告
- Search Engine Roundtable 12/16：Merchant Center 新增 Short titles 功能，用 AI 把商家提供的标题改写成适合其他版位的短标题。Google 称较长标题在 YouTube、Discover 等视觉版位常被截断；这些短标题只用于视觉版位，不影响 Search 或商品广告（Product Listing Ads）中的标题。Google 称“Short titles increase clicks by 5.5% on average”。报道未说明是否可以关闭或编辑自动生成的短标题。

### 7. [Google Ads 帮助文档：响应式搜索广告最多可用 1 条宣传信息（callout）、网站名称或域名网址充当标题；要阻止，须把标题固定在标题位置 1、2、3](https://www.seroundtable.com/google-ads-callouts-site-names-urls-42775.html)

- event_id: `google-ads-rsa-callouts-site-names-urls-as-headlines` · Search Engine Roundtable · 2026-12-16T12:41:00Z · age_hours=2 · 🎨 创意广告
- Search Engine Roundtable 12/16：Google 更新响应式搜索广告帮助文档，在“Enhanced Flexibility”部分新增：最多一条 callout、网站名称或域名网址可作为标题展示；当 Google AI 预测效果更好时，可能把该素材从标题位置移到描述开头。要阻止这些素材充当标题，可以把想要的标题固定到 Headline 1、2、3，但文档提示这样做可能影响广告整体效果。作者表示不确定这是功能变化还是仅文档更新。

### 8. [Google 帮助文档：Google Shopping 用户可能可以下载商品图的原始文件及内嵌元数据，包括 EXIF、版权信息和 C2PA/IPTC 等 AI 来源标记；适用于新提交和已有图片](https://www.seroundtable.com/google-download-original-images-metadata-42769.html)

- event_id: `google-shopping-original-image-download-embedded-metadata` · Search Engine Roundtable · 2026-12-16T12:11:00Z · age_hours=2 · 🎨 创意广告
- Search Engine Roundtable 12/16：Google 在帮助文档新增“Original image downloads and embedded metadata”一节，称出于内容透明度考虑，Google 购物体验中的用户可能可以下载所展示商品图的原始文件。文件按提交时的样子提供，无论来自商品 feed、Merchant Center 上传还是网站抓取，可能包含内嵌元数据。Google 提示不要移除 AI 生成图片的来源或披露元数据；如果不希望其他内嵌元数据被用户获取，应在上传前从图片文件中移除。

### 9. [TikTok Shop 与 Tokopedia 12/22 起调整动态佣金、平台佣金及平台佣金折扣三项卖家费用；完整新费率表未公开，需在 Seller Center 按子类目核实](https://www.amz123.com/kx/nXKsVfOR)

- event_id: `tiktok-shop-tokopedia-three-seller-fees-adjustment-1222` · AMZ123 快讯 · 2026-12-16T05:53:12Z · age_hours=9 · 🛒 AI 电商自动化
- AMZ123 12/16：TikTok Shop 与 Tokopedia 通过邮件通知卖家，12/22 起调整动态佣金、平台佣金及平台佣金折扣三项费用。公开渠道尚未披露完整新费率表，卖家需按所属店铺及商品子类在 Seller Center 自行核实。报道称调整并不意味着所有卖家费率都会上调；若动态佣金与平台佣金叠加计算，利润模型需重新测算。

### 10. [Shopee 中国台湾本土店：2027/1/1 新光银行并入台新银行、京城银行并入永丰银行，仍绑定新光、京城账户收款的卖家须在 12 月底前更换；旧账号 12 月底将被标记为验证失败](https://www.amz123.com/kx/Nz3xaxYC)

- event_id: `shopee-taiwan-local-bank-merger-payout-account-change` · AMZ123 快讯 · 2026-12-16T09:46:45Z · age_hours=5 · 🛒 AI 电商自动化
- AMZ123 12/16：Shopee 中国台湾本土店发布回款通知，逾期未更新将导致自动提款失败。平台重申提款账户须与实名认证信息一致，账户信息有误将被清理，情节严重者店铺可能被隐藏。报道建议提前一周操作，避免跨年期间提款受阻。仅针对中国台湾站本土店卖家。

### 11. [欧委会 12/16 宣布接受速卖通 10 月提交的整改方案：速卖通承诺核查商品所需证书、加强品牌授权核验（含卖家未填品牌信息的商品），并加强人工审核与处罚；2027/9/4 前完成落实](https://www.amz123.com/kx/u5jxcWPF)

- event_id: `aliexpress-eu-commission-accepts-dsa-remediation-plan` · AMZ123 快讯 · 2026-12-16T13:38:13Z · age_hours=1 · 🛒 AI 电商自动化
- AMZ123 12/16：针对平台上违规商品传播的风险，速卖通承诺强化商品类目管控，核验范围涵盖标注品牌的商品以及卖家未明确填写品牌信息的商品，并防止商家反复上传违规商品。按欧盟《数字服务法》整改安排，平台须于 2027/9/4 前完成落实，并在措施落地后 6 个月内提交外部独立审计报告。公告未对所有卖家统一补交材料设定期限。

### 12. [Google 计划 2027 年 1 月起调整欧洲经济区购物广告形式：比价服务商不再竞争单个广告位，而是竞夺整个广告轮播；英国和瑞士不在范围内](https://www.amz123.com/kx/ZEzqIgzO)

- event_id: `google-eea-shopping-ads-comparison-carousel-redesign-202701` · AMZ123 快讯 · 2026-12-16T07:24:36Z · age_hours=7 · 🎨 创意广告
- AMZ123 12/16：胜出的比价服务商可获得带 Logo 和名称的页头首位展示资格，并成为唯一可将广告链接导向其自有页面的服务商。调整源于 Google 12/3 向比较购物服务商发出的通知，12/7 当周启动小规模测试。报道提到此前欧盟委员会依据《数字市场法》对 Google 处以 8.9 亿欧元罚款。

### 13. [Google Ads 本周推出四项 AI Max 更新：新增查找 AI Max 或文字定制活动的筛选器；开启 Final URL expansion 或页面 feed 时提示改用 Final URL suffix；报告链接可直接打开落地页](https://www.searchenginejournal.com/google-ads-adds-ai-max-filters-a-final-url-suffix-banner/601690/)

- event_id: `google-ads-four-ai-max-workflow-updates` · Search Engine Journal / Search Engine Roundtable · 2026-12-15T19:14:43Z · age_hours=19 · 🎨 创意广告
- SEJ 与 Search Engine Roundtable 12/15 引 Google Ads 联络人 Ginny Marvin：四项更新包括查找使用 AI Max 或文字定制的活动的筛选器、Final URL suffix 提示横幅、Search terms 与 Asset 报告中的链接直接打开落地页，以及文字规范更快生效。SEJ 引 Google 帮助页：Final URL expansion 产生的动态网址与追踪模板组合时，若模板未正确设置，可能导致展开后的落地页出现 404；帮助页建议使用 {lpurl} 格式。Final URL expansion 筛选器即将推出。
- 补充：[Search Engine Roundtable 12/15 同题报道](https://www.seroundtable.com/google-ads-rolls-out-four-ai-max-updates-42773.html)

### 14. [ChatGPT Business Hub 设置指南：若开启“Publish automatically”，符合条件的 agent 会在准备好三天后按计划上线；不想自动发布须在设置时关闭](https://www.searchenginejournal.com/chatgpt-business-hub-agents-publish-automatically/601707/)

- event_id: `chatgpt-business-hub-agents-publish-automatically` · Search Engine Journal · 2026-12-16T01:40:40Z · age_hours=13 · 🤖 AI 前沿
- SEJ 12/16：认领符合条件的商家后，Business Hub 会根据商家网站和已连接的商品 feed 创建 agent。12/3 的存档版本要求商家审核 agent 后自行选择 Publish。已排期的上线可选择 Cancel launch 取消。agent 可能在所有者完成 Persona 身份验证前自行上线，此时所有者有 30 天完成验证，逾期后商家列表中该 agent 的新对话可能不可用。

### 15. [Allegro 官方仓 One Fulfillment 取消含电池设备的限制并扩大 Adamów 仓库空间；1 月起不符合包装指南的产品将被退回，运费由卖家承担](https://www.amz123.com/kx/meLsMADs)

- event_id: `allegro-one-fulfillment-battery-devices-packaging-returns` · AMZ123 快讯 · 2026-12-16T02:40:54Z · age_hours=12 · 🛒 AI 电商自动化
- AMZ123 12/16：卖家不再受产品数量限制，也无需为此额外操作。自 1 月起，不符合其包装指南的产品将被退回，由此产生的运费由卖家自行承担。

### 16. [俄罗斯零售商 Lenta 接入官方 MCP 服务器，向外部 AI 助手开放商品目录：可查库存和价格、生成最多 100 项商品的购物车链接，付款仍须在 lenta.com 完成](https://www.amz123.com/kx/5YhPKrUz)

- event_id: `lenta-mcp-server-ai-shopping-agents` · AMZ123 快讯 · 2026-12-16T09:16:13Z · age_hours=5 · 🤖 AI 前沿
- AMZ123 12/16：用户可在 AI 对话中搜索商品，查询库存与常规价、促销价及会员卡价格，比较成分和营养价值，并按收货地址选择门店。首批上线 6 个工具。Lenta 成为继 VkusVill 和 Samokat 之后第三家开放 MCP 接口的俄罗斯零售商。2026 年前 9 个月其自有在线服务收入增长 28.4%，达 443.4 亿卢布。

### 17. [Adobe 允许在 Photoshop 与 Lightroom 的设置中关闭生成式 AI 功能：Generative Fill、Remove、Expand 会变灰；1 月扩展到 Illustrator 和 InDesign](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/)

- event_id: `adobe-disable-generative-ai-features-photoshop-lightroom` · TechCrunch · 2026-12-16T14:00:00Z · age_hours=1 · 🎨 创意广告
- TechCrunch 12/16：在设置的 Generative AI 菜单中取消勾选“Enable generative AI features”即可关闭，需更新到 Photoshop 28.1、Lightroom Classic 16.1、Lightroom 10.1。不使用生成式 AI 的 Subject Select、Masking 等功能仍可用。Adobe 称此前的标注和元数据只能显示图片用过这些功能，无法指出哪些部分被修改。Adobe 称三分之一 Lightroom 用户使用生成式 AI 功能，Generative Fill 是 Photoshop 使用最多的五个功能之一。

### 18. [Google Flow 改版创意 agent：在一个对话线程中规划、生成、配音、配乐并剪辑最长 60 秒的多镜头视频；面向符合条件的 Google AI Ultra 桌面网页用户开放早期访问](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/)

- event_id: `google-flow-creative-agent-multishot-60s-video` · Google blog · 2026-12-15T18:00:00Z · age_hours=21 · 🎨 创意广告
- Google 官方博客 12/15：新版 Flow agent 可协助列出分镜、同步音频与旁白，并对单个画面或旁白时间做局部修改，无需从头重做。可生成配音、添加动态图形，并让背景音乐与剪辑点同步。

### 19. [Google DeepMind 发布音乐模型 Lyria 4：可围绕自己的录音构建歌曲、改写特定段落、替换乐器分轨；在 Flow Music、AI Studio、Gemini API 和 Gemini app 推出](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

- event_id: `google-lyria-4-music-generation-coproduction` · Google blog · 2026-12-15T18:00:00Z · age_hours=21 · 🎨 创意广告
- Google 官方博客 12/15：Lyria 4 会先规划歌曲再生成，可保留已满意的部分，只修改某一段或某件乐器。面向符合条件的 Google AI Ultra 订阅者推出，更广泛的访问与功能后续开放；也在 Gemini for business 通过 API 进行私有预览。

### 20. [The Verge：AI 购物代理仍“故障多、混乱”，但可能对商家有利；报道讨论代理式购物的阻碍](https://www.theverge.com/report/1054844/agentic-shopping-bots-blockers-capitalism)

- event_id: `verge-agentic-shopping-glitchy-messy-report` · The Verge · 2026-12-16T12:00:00Z · age_hours=3 · 🤖 AI 前沿
- The Verge 12/16 报道《AI shopping is glitchy, messy, and maybe great for business》，回顾从自助购物到由 AI 代理代为购物的变化，讨论零售商、支付机构与 AI 公司推动的代理式购物现状。

## 延伸阅读

### 1. [亚马逊：2027/1/11 起实体捆绑包装要求扩展至大多数商品类别，非原厂包装的组合套装单个 ASIN 禁售；持品牌方书面授权（LoA）者可继续，无授权者可转为虚拟捆绑](https://www.amz123.com/kx/pAnSTpmv)

- AMZ123 快讯 · 2026-12-16T07:44:47Z · age_hours=7 · 🛒 AI 电商自动化 · 亚马逊捆绑包装规则 12/4 已进 must_reads 并作选题，延伸参考
- AMZ123 12/16 再次报道：同一商品多件装不受影响；不合规 ASIN 会收到违规通知并有 30 天处理窗口，逾期链接停用并记一条商品信息政策违规，FBA 库存须自行创建移除订单；30 天自通知发出日起算。另一篇同日报道列出豁免：品牌方书面授权卖家、礼品浏览节点相关商品及相机类商品。
- 补充：[AMZ123 12/16：美国站捆绑商品须由品牌方完成组配](https://www.amz123.com/kx/FWPdPBZW)

### 2. [TikTok Shop 欧盟商品合规：2026/12/21 起新增欧盟责任人（RP）须同时提交授权文件或合同，合同须含 RP 信息、适用类目、涵盖 TikTok Shop 的合作范围、签字及有效期等要素](https://www.amz123.com/kx/VVgaAqkt)

- AMZ123 快讯 · 2026-12-16T00:39:11Z · age_hours=14 · 🛒 AI 电商自动化 · 12/8 已进 must_reads，延伸参考
- AMZ123 12/16 再次报道：平台也会核验已有 RP 信息，RP 无效时向相关商品发送合规待办通知；修改已有 RP 信息同样须提交合同证明。

### 3. [Google 已开始在美国 YouTube 广告中推出结账：手机和电视上的观众可用 Google Pay 直接付款，基于 UCP；适用于 Demand Gen 与 Performance Max](https://ppc.land/google-puts-checkout-inside-us-youtube-ads-on-phones-and-tvs/)

- PPC Land / Practical Ecommerce · 2026-12-15T21:54:13Z · age_hours=17 · 🎨 创意广告 · 12/11 已进 must_reads 并作选题，延伸参考
- PPC Land 12/15 回顾 Google 12/10 发布的内容：商家可经 Merchant Center 接入；Google 未公布费用、效果数据，也未说明这些销售如何出现在广告报告中。Practical Ecommerce 12/16 工具汇总亦提到 UCP 新增 BigCommerce、Salesforce、Stripe 集成。

### 4. [亚马逊视频验证升级：部分卖家反映法人须共享屏幕独立操作后台，逾期或操作不符合要求可能被暂停销售权限并冻结资金](https://www.amz123.com/kx/urkgJTQ2)

- AMZ123 快讯 · 2026-12-16T01:19:42Z · age_hours=13 · 🛒 AI 电商自动化 · 12/11 已进 must_reads，延伸参考
- AMZ123 12/16 再次报道卖家反映：操作涵盖新建 FBA 发货计划、库存移仓、创建移除订单及新建优惠券；卖家须在收到验证邮件后 7 天或 14 天内完成。报道称以官方邮件及验证页面提示为准。

### 5. [Lazada 跨境财务板块升级：12/21 起上线“我的余额”，12/28 起每周一自动打款至默认直连收款账户](https://www.amz123.com/kx/48O4a736)

- AMZ123 快讯 · 2026-12-16T01:29:48Z · age_hours=13 · 🛒 AI 电商自动化 · Lazada 每周结款 12/14 已作选题，延伸参考
- AMZ123 12/16 再次报道：未绑定或账户无效将无法打款；支持派安盈、支付宝、万里汇、连连及 Ksher 等收款渠道。

### 6. [TikTok Shop 计划 2027 年上半年在韩国、加拿大和澳大利亚推出电商业务，韩国站定于 2027 年 3 月](https://www.360kjt.com/en/news/tiktok-shop-korea-canada-australia-launch-h1-2027)

- 360KJT · 2026-12-16T01:11:00Z · age_hours=13 · 🛒 AI 电商自动化 · 12/15 已进 must_reads，延伸参考
- 360KJT 12/16 转发 TikTok Shop 12/10 公告：新市场的卖家入驻方式和规则将在上线前后通过官方渠道公布。

### 7. [亚马逊要求卖家 12/22 前补交供应链材料，逾期相关商品停售；涉及牧田、微软、联想和大疆](https://www.amz123.com/kx/zfEoG6Va)

- AMZ123 快讯 · 2026-12-16T01:19:37Z · age_hours=13 · 🛒 AI 电商自动化 · 品牌供应链文件 12/11 已作选题，延伸参考
- AMZ123 12/16 再次报道：需供应商近 180 天内开具、数量不少于 100 件的发票副本及供应商完整联系信息。

### 8. [美国报关行协会（NCBFAA）起诉 CBP，要求撤销外国 IOR 临时规则；约 3100 家活跃清关行中仅 643 家完成 CTPAT 验证](https://www.amz123.com/kx/uZvBZRjw)

- AMZ123 快讯 · 2026-12-16T09:46:48Z · age_hours=5 · 🛒 AI 电商自动化 · IOR 新规 12/12 已作选题，延伸参考
- AMZ123 12/16 报道 12/11 诉讼：同日 CBP 通知设过渡安排；逾 70 家行业协会呼吁延至 2027/7/31。

### 9. [TikTok Shop 东南亚跨境已全面采用商家自运营（POP）模式：雨果跨境梳理商家与平台在资质、上架、内容、营销、履约、售后结算六大模块的分工](https://www.cifnews.com/news/df8bc49b8cb3)

- 雨果跨境 · 2026-12-16T10:38:48Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/16：证照或联系方式过期须在收到通知后 7 个日历日内更新；跨境直邮上门取件或集货点投放的订单须在下单后 48 小时内完成打包并送交揽收；自寄转运仓的订单须在 3 个自然日内到仓扫描。

### 10. [GA4 中的 Search Console“Generative AI”报告已对多数用户上线：显示 AI Mode、AI Overviews 等体验中的页面展示、点击与 CTR](https://www.seroundtable.com/google-analytics-search-console-generative-ai-report-live-42777.html)

- Search Engine Roundtable · 2026-12-16T12:08:00Z · age_hours=2 · 🎨 创意广告
- Search Engine Roundtable 12/16：报告位于 GA4 报告侧栏的 Search Console 分区下。

### 11. [Bing Webmaster Tools 推出 Temporary AI preferences：12/15 被检测到 NoArchive 或 NoCache 的站点可在 Bing 重新抓取期间保留原有 AI Grounding 处理方式](https://www.seroundtable.com/bing-webmaster-tools-temporary-ai-preferences-42774.html)

- Search Engine Roundtable · 2026-12-15T20:48:00Z · age_hours=18 · 🤖 AI 前沿
- Search Engine Roundtable 12/15：微软建议至少到 2027/3/1 前不要移除旧指令，并在此前发布永久的 AI Training 与 AI Grounding 偏好；2027/2/1 起新旧控制同时存在时自动采用新偏好。

### 12. [Cloudflare 将向 AI 服务共享站点页面的存在、加载、变更与关注度信息：2027/1/15 起对所有套餐默认开启，可在后台关闭](https://www.searchenginejournal.com/cloudflare-will-tell-ai-services-which-pages-you-have-on-by-default-from-jan-15/600864/)

- Search Engine Journal · 2026-12-15T18:00:35Z · age_hours=20 · 🤖 AI 前沿
- SEJ 12/15：不共享页面内容或访客信息；关闭只停止共享这些信息，不会阻止访问。

### 13. [欧盟《欧洲产品法案》草案拟设“统一市场监管费”，按商品海关申报项逐项收取；跨境直邮适用标准费率，远程销售专用保税仓适用较低费率](https://www.amz123.com/kx/pUmo3Oyg)

- AMZ123 快讯 · 2026-12-16T01:19:45Z · age_hours=13 · 🛒 AI 电商自动化 · 《欧洲产品法案》提案 12/15 已进 must_reads，延伸参考
- AMZ123 12/16：草案于 12/10 提交，具体金额待实施法案公布；草案称进入欧盟的包裹从 2022 年不足 20 亿件增至 2025 年 59 亿件。
- 补充：[AMZ123 12/15：欧盟拟征第三项在线进口费，直邮代发卖家承压](https://www.amz123.com/kx/gt5gbcnR)

### 14. [Kochava 在 TikTok for Business Agentic Hub 上线 MCP 服务器：可读取归因与 LTV 数据，在团队允许后也可修改广告活动、追踪器、回传与归因设置](https://ppc.land/kochavas-mcp-in-tiktoks-agentic-hub-has-19-tools-that-let-ai-change-data/)

- PPC Land · 2026-12-15T21:45:00Z · age_hours=17 · 🎨 创意广告
- PPC Land 12/15 引 Kochava 12/11 博客：GitHub 文档列出 50 个工具，其中 19 个会写入或删除数据；Kochava 建议先从提问开始，并按需添加审批步骤。

### 15. [越南工贸部：2027 年 B2C 电商增长目标 15%–17%；卖家与直播主播电子身份认证自 2027/1/1 起实施](https://www.amz123.com/kx/c4phRAFc)

- AMZ123 快讯 · 2026-12-16T09:36:35Z · age_hours=5 · 🛒 AI 电商自动化
- AMZ123 12/16：监管将采用风险导向式稽查，重点打击假货、走私及侵权商品。

### 16. [亚马逊 2027 年上线葡萄牙站 Amazon.pt：在西班牙站开店的卖家可通过现有账号提前准备商品上架](https://www.amz123.com/kx/LmB1XU3J)

- AMZ123 快讯 · 2026-12-16T02:30:38Z · age_hours=12 · 🛒 AI 电商自动化 · 延伸参考
- AMZ123 12/16：亚马逊已在葡萄牙部署超过 180 台自提柜及 3000 余个取件点。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: 结论先行（longterm：第一句给结论）

Shopee 越南站卖家，2027 年 1 月 1 日起平台费用要重新算。

平台服务费的增值税优惠 8% 到今年底到期，之后恢复 10%。

跨境直邮店含税佣金从 18% 升到 18.33%，交易手续费从 6% 升到 6.11%，平台基础设施费从每单 3000 越南盾升到 3056 越南盾。

30 分钟：导出越南站在售商品，按新费率重算单件毛利，标出接近盈亏线、需要调价的商品。

（来源：360KJT、AMZ123 12/16 引 Shopee 卖家学习中心通知。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；第一句给结论，符合 longterm 声线；未使用失灵 Hook。

### 草稿 2 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

Amazon Ads 帮助页更新，对 Sponsored Brands 广告主意味着三件事。

第一，2027 年 3 月 1 日起，Sponsored Brands 成本控制将被弃用。
第二，此后未退出成本控制的投放目标，改用各自设定的出价。
第三，长期交给系统调价的目标，保存的出价可能已经几个月没调整过。

30 分钟：找出仍开启成本控制的 SB 活动，对比近 30 天实际 CPC 与保存出价，提前定好接手后的出价。

（来源：PPC Land 12/15。）

- tags: 🎨 创意广告
- reasoning: 对应今日选题 2；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。

### 草稿 3 · 跨领域连接型 · hook: 把 X 和 Y 连起来看

把 Merchant Center 新增的 AI 短标题，和 Google Shopping 可能开放的原图下载放在一起看：商品标题和商品图都在被平台重新加工或重新展示。

短标题只用于 YouTube、Discover 等视觉版位，Google 称短标题平均带来 5.5% 的点击提升。
原图下载方面，Google 帮助文档写明，购物体验中的用户可能可以下载商品图原始文件及内嵌元数据，包括版权信息和 C2PA/IPTC 等 AI 来源标记。

30 分钟：挑几个主推商品，看看标题前半段是否说清品类和关键卖点；再检查商品图文件里是否留有不想公开的元数据。

（来源：Search Engine Roundtable 12/16。）

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 对应今日 must_reads 中的 Merchant Center 短标题与 Shopping 原图下载；套用近期有效 Hook「把 X 和 Y 连起来看」；补位 underserved_tracks 的创意广告/商品视觉。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **商品信息 × 平台自动改写**：Search Engine Roundtable 12/16：Merchant Center 新增 AI 生成短标题，只用于 YouTube、Discover 等视觉版位；同日 Google 帮助文档称购物体验用户可能可以下载商品图原文件及内嵌元数据。卖家可检查标题前半段的信息密度，并清理商品图中不想公开的元数据。
- **Grok Bot × 例行用量**：@bot 12/15 称用 code mode 把例行任务转成可重复脚本，例行运行速度提升一倍、复杂任务 token 减少 30%。对每天运行店铺数据汇总例行的卖家，可先记录一周运行时长与用量，再判断是否调整例行安排；涉及改价、回复或付款的步骤仍保留人工确认。

## 本周表现摘要

- period: 2026-12-09 ~ 2026-12-16
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导；covered_topics 由近几日 daily topics 的 theme_slug 顺延（含 12/15 五条）。今日新事件集中在平台费率与售后流程（Shopee 越南站增值税恢复、TikTok Shop 异常退货异议、TikTok Shop 与 Tokopedia 12/22 费用调整）、Amazon SB 成本控制弃用、Shopify Buy again 定制信息带入、Google Merchant Center 短标题与 Shopping 原图下载，以及 Grok Bot code mode 例行更新。Grok Bot 选题为 code mode 例行用量前后对比，d4_count=1。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207, merchant-center-unified-pricing-view-promotions-clicks-split-1208, tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208, amazon-display-impression-counting-2027-cpm-baseline-1208, walmart-item-level-return-rate-enforcement-jan2027-1208, pomelli-photo-to-promo-video-social-ab-test-1208, tiktok-shop-singapore-commission-1228-category-margin-1209, shopify-analytics-session-browser-activity-conversion-rate-check-1209, amazon-asin-fee-category-audit-clawback-self-check-1209, grok-bot-1-9-0-in-chat-cart-checkout-confirm-purchases-1209, tiktok-shop-voc-negative-feedback-listing-fix-1209, tiktok-shop-japan-letter-mail-shipping-rate-packaging-check-1210, walmart-deals-page-one-click-auto-ads-budget-check-1210, shopify-flow-evaluate-data-ai-order-note-triage-1210, google-ads-asset-studio-human-faces-video-creative-test-1210, amazon-cpf-green-label-gtin-declaration-field-check-1210, tiktok-shop-sea-listing-info-consistency-spec-check-1211, amazon-jp-lithium-battery-safety-docs-third-party-1211, amazon-brand-supply-chain-docs-invoice-180d-100units-1211, google-ucp-youtube-ads-checkout-merchant-center-feed-check-1211, grok-bot-merchant-allowlist-web-bot-auth-catalog-1211, cbp-foreign-ior-buffer-broker-ctpat-check-1212, wildberries-main-image-ab-test-same-day-launch-1212, ups-fedex-2027-surcharge-self-fulfilled-shipping-cost-1212, wildberries-vat-22-price-margin-recalc-1212, grok-bot-1-11-1-point-and-chat-readonly-report-check-1212, aliexpress-russia-4pl-only-logistics-template-check-1213, shopee-singapore-sls-locker-80cm-sum-packaging-check-1213, etsy-terms-ai-training-seller-content-asset-audit-1213, amazon-ads-peak-budget-marginal-cost-step-increase-1213, grok-bot-routine-audit-usage-connector-check-1213, amazon-us-fbm-prepaid-return-label-settings-check-1214, lazada-crossborder-payout-account-weekly-settlement-check-1214, tiktok-shop-sea-negative-feedback-rate-threshold-listing-fix-1214, amazon-us-storage-fee-age-tier-inventory-age-grouping-1214, grok-bot-routine-connector-precheck-review-1214, shopee-singapore-official-warehouse-penetration-fee-tier-check-1215, amazon-jp-2027-fee-changes-unit-margin-recalc-1215, amazon-na-portable-power-tic-compliance-docs-check-1215, google-merchant-center-auto-image-improvements-low-res-check-1215, grok-bot-outlook-mail-triggered-routine-store-notifications-1215

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- AMZ123 快讯（网页列表 /kx）（medium）：今日 TikTok Shop 退货异议、TikTok Shop 与 Tokopedia 费用、Shopee 台湾回款账户、速卖通欧盟整改等事件来自 AMZ123 快讯，其中 1 条成为选题
- 360KJT（英文新闻网页列表）（medium）：今日提供 Shopee 越南站增值税与费率更新的完整费率，成为选题
- PPC Land（medium）：今日提供 Amazon SB 成本控制 2027/3/1 弃用的帮助页修订细节，成为选题
- 雨果跨境（网页列表 /news）（low）：今日提供 TikTok Shop 退货异议、部分退款、退货运费责任等售后说明，补充选题 3

**demote**

- 雨果跨境 / AMZ123 / 亿邦 RSS（medium）：RSS 仍解析失败或 404；AMZ123 与雨果网页列表可用
- SocialMediaToday / RetailDive 文章页（low）：今日文章页 403，正文无法核对

**add**

- （无）

### topic_library

**archive**

- （无）

**add**

- 平台售后异议时限与举证 SOP（medium）：TikTok Shop 异常退货的 Reject/Appeal 时限与录像要求今日成为选题
- 广告自动出价功能下线前的出价盘点（low）：Amazon SB 成本控制 2027/3/1 弃用，今日成为选题

### positioning_drift


（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（主列表 24 个源成功、10 个失败；补充 RSS 中 Shopify changelog、Google 博客、MarTech、Amazon Science、Microsoft Ads、ImportAI 成功）、AMZ123 快讯 / 雨果跨境 / 360KJT / SERoundtable 首页 / Shopify changelog / 亿邦动力网页列表抓取、AMZ123 / 雨果跨境 / 360KJT / SERoundtable / PPC Land / SEJ / EcomCrew / Shopify changelog / Google 博客等文章页抓取、Grok Bot changelog 核对（最新仍为 1.11.3，Dec 14）、X 公开搜索 3 次、Day1 Global 市场快照、48h 与 event_id 去重（含与往日 must_reads 的事件比对）、Topic Scope 打分与跨日去重、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用，未读取收藏文件）；pending 根目录只有 11 月初旧条目，未自动升 topic；pending/archive 未提升；content-engine ideas/ 与 Writer 交接未触发。Grok Bot 商家页 404；SocialMediaToday 与 RetailDive 文章页 403；雨果跨境 dbd69e0328c5 页面 404（链接抄录有误），未采用。亚马逊捆绑包装规则（12/4 已作选题）、TikTok Shop 欧盟责任人合同（12/8 已进 must_reads）、YouTube 广告结账（12/11 已作选题）、亚马逊视频验证（12/11 已进 must_reads）、Lazada 每周结款（12/14 已作选题）、TikTok Shop 韩加澳扩张（12/15 已进 must_reads）、品牌供应链文件（12/11 已作选题）、IOR 新规（12/12 已作选题）按往日事件去重移入延伸阅读。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未建 Typefully 草稿、未通知任何 Bot 或人。
