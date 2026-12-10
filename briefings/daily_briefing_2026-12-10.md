# ContentOS Daily Briefing -- 2026-12-10

- generated_at: 2026-12-10T14:50:00Z（America/New_York 周四场）
- pass: thursday-9am-ET-no-BDC-post-researchy
- raw_material_count: 613（RSS/Atom 24 个源 48h 窗内去重条目 273（SERoundtable、ShopifyBlog、Emarketer、MarketplacePulse、GoogleDevelopers、xAI、Helium10、EcomCrew、Lengow、BigCommerce 共 10 个源失败）；补充 RSS（feeds2）：Shopify changelog 4、Google 博客 20、MarTech 7（部分与主 RSS 重叠），SERoundtable / shopify_blog / amazon_seller_blog / amz123 / ebrun / cifnews / tt4b / google_ads_dev / mc_help_ann / sel / socialmediatoday / cjdropshipping / grokbot_changelog 失败；网页列表：雨果跨境 /news 20 条、AMZ123 快讯约 177 条、360KJT 英文新闻列表、亿邦首页 12/9–12/10 共 46 条、SERoundtable 首页；Shopify changelog 网页与 Grok Bot changelog 网页；本轮打开的文章/官方页约 27 个（含 RetailDive 403、SocialMediaToday 403、AMZ123 1 次超时）；X 公开搜索 2 次（Grok Bot 25 条、电商卖家 4 条）；Day1 Global 市场快照 2 个接口；含重叠，不是独立事件数。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 15 · also: 12 · topics: 5 · drafts: 3

## 发布策略

今日是周四（America/New_York），适合发成本账和可执行清单。市场快照抓取于 2026-12-10T14:14:14Z（约早上 9:14 ET），美股字段 marketState=closed，价格视为周三收盘/周四盘前：NVDA 132.82（+2.28%）/ TSLA 349.02（-4.30%）/ SHOP 154.08（+2.14%）/ GOOG 278.59（-0.52%）；S&P 500 7258.07（+0.01%），VIX 21.91（+5.69%）。BTC 约 48255（24h -2.75%），Crypto Fear & Greed=5（Extreme fear），CNN Fear & Greed=28（fear），btcScore=20.9（恐慌），ETF 每日净流入约 1.771 亿美元。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/9）选题（TikTok Shop 新加坡佣金、Shopify 会话筛选、Amazon ASIN 费用分类、Grok Bot 1.9.0 购物车、TikTok Shop VoC）今日均未复用；12/6–12/8 选题脊柱也未复用。Grok Bot changelog 最新为 1.10.0（Dec 9），涉及自动批准购买与只推荐有货选项，与昨日 1.9.0 购物车题相邻，今日只进必看，D4=0。未自动发帖，也未通知任何人。

## 今日选题

### 1. TikTok Shop 日本站 2027/1/1 起新增跨境直邮“投函件”优惠运费：≤1kg 每件 ¥390，比非投函件同重段每件 ¥545 / ¥560 低 ¥155–170，先按尺寸筛出能投函的商品重算运费

- theme_slug: `tiktok-shop-japan-letter-mail-shipping-rate-packaging-check-1210`
- admission: b+c · heat: high · format: 成本拆解
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事 / 大部分人用 X 的方式是错的
- angle: 来源：360KJT 12/10（引 TikTok Shop 跨境卖家大学《【日本】跨境直邮商家物流服务价卡更新（新增投函件优惠费率）》，页面更新 12/9）。生效：2027-01-01 00:00（UTC+8），按订单支付时间。投函件（0–1kg）：普货每件 ¥390 + ¥340/kg；特殊/敏感货每件 ¥390 + ¥420/kg。非投函件（本次未改）：普货 0–0.5kg 每件 ¥545 + ¥340/kg、0.5–1kg 每件 ¥560 + ¥340/kg。按公斤费率相同，差额主要在每件费用：投函件每件省 ¥155（对 0–0.5kg）或 ¥170（对 0.5–1kg）。投函件条件（自然平放）：厚度 ≤3cm、三边和 ≤60cm、最长边 ≤34cm、长 ≥23cm、宽 ≥11.5cm、重量 ≤1kg；仓库到仓初检 + 出库用模拟信箱口复检，任一环节不通过按非投函件计费。包装建议：适配尺寸的带孔珍珠棉气泡袋（单面气泡厚度 <2mm），装袋后不要折叠，封口前排出多余空气，尺寸重量不要贴近上限。30 分钟动作：1）导出日本站跨境直邮在售商品，筛出重量 ≤1kg 的。2）用尺子按上述 6 条尺寸条件量包装后的样子，标出“可投函 / 不可投函 / 换包装后可投函”。3）对可投函商品，分别按两张价卡算每单运费，记下每件差额。4）列出需要换包装袋的商品和要准备的珍珠棉气泡袋规格，1/1 前完成小批量试发，以仓库实际测量为准。
- reasoning: 命中 Admission (b)：成本结构主张 + 可归因数字（投函件每件 ¥390 vs 非投函件 ¥545 / ¥560，每件差 ¥155 / ¥170）；(c)：物流价卡新增投函件费率，生效日 2027/1/1，且附尺寸/重量判定条件。platform_family: TikTok（今日 1/2）。跨日去重：12/9 TikTok 题为新加坡佣金、VoC，12/8 为美区直邮保证金，12/6 为 earnings analytics 与 shoppable carousel；今日为日本站物流价卡，不同事件、不同市场，无 slug 复用。来源为卖家运营源 360KJT，软加权。每件差额为按两张价卡每件费用相减得出，最终计费以平台仓库测量为准。

### 2. Walmart 卖家中心在 Deals 促销页加了“创建广告活动”入口：促销商品不用再跳到广告后台，30 分钟给节庆 Deals 商品建一个自动广告并定好每日预算

- theme_slug: `walmart-deals-page-one-click-auto-ads-budget-check-1210`
- admission: a+c · heat: medium · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: 来源：雨果跨境 12/10 18:41（北京时间）、AMZ123 快讯 12/10。沃尔玛卖家中心推出新功能：卖家可在 Deals 促销活动页面内一键创建商品推广自动广告活动。此前完成促销管理后，须切换至沃尔玛广告管理中心后台，检索 Deals 商品并完成广告配置发布。新流程：在促销活动页选择季节性活动 → 点击顶部横幅的“创建广告活动” → 选择搜索广告或 SEM 广告 → 核对系统预填的符合条件商品与活动时间 → 填写每日预算后开启投放。后续广告管理与数据查看仍需返回广告管理中心。沃尔玛还在多个经营页面增加了商品推广快捷入口。30 分钟动作：1）打开 Deals 促销活动页，选一个正在参加的季节性活动，看顶部横幅是否有“创建广告活动”。2）选择搜索广告或 SEM 广告，核对系统预填的商品清单：去掉毛利低、库存不足或退货率高的商品。3）按活动剩余天数设每日预算，先用小预算开一个活动。4）回到广告管理中心记录这个活动的名称，之后在那里看花费和销售数据，避免同一批商品被重复投放。
- reasoning: 命中 Admission (a)：投放侧 30 分钟可执行（在促销页建自动广告、筛商品、定每日预算）；(c)：新增促销页内创建广告入口，改变建广告的路径。platform_family: Walmart（今日 1/2）。跨日去重：12/8 Walmart 题为单品退货率执行（walmart-item-level-return-rate-enforcement-jan2027-1208），不同事件、不同功能；今日为广告创建入口，无 slug 复用。来源为卖家运营源（雨果跨境、AMZ123），软加权；未见 Walmart 官方公告原文，以两家中文媒体报道为准。

### 3. Shopify Flow 新增 “Evaluate data”：让 AI 给订单备注、评论打标签再分支，30 分钟搭一个“负面备注 → 客服待办”的流程，并设好置信度阈值

- theme_slug: `shopify-flow-evaluate-data-ai-order-note-triage-1210`
- admission: a+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 实测了 X，结果… / X 刚发布/更新了，对你意味着三件事
- angle: 来源：Shopify Changelog 12/9《Flow: New "Evaluate data" task》。Flow 新增 Evaluate data action：对工作流数据提问，并用 Condition 步骤按答案分支。适合评估自由文本，如订单备注或评论的情绪、标记不合格的商品描述、找出缩写的街道地址。四种答案类型：Single answer（从自定义列表选一个，可选 None）、Multiple answers、Yes or no、Score（按自定义等级打分）。返回所选答案及概率/置信度，可设 Minimum confidence / Minimum probability 阈值，把不确定结果转人工复核。限制：不能放在 For each 循环里；有调用频率限制，要考虑调用频次、避免循环；会把数据发给第三方 AI 提供商，不想共享的敏感或个人信息要排除。30 分钟动作：1）在 Shopify Flow 新建工作流，触发器选“订单创建”，加 Evaluate data，问题写“What is the sentiment of this order note?”，答案类型选 Single answer，选项设为 positive / neutral / negative。2）设 Minimum confidence 阈值，低于阈值的走“人工复核”分支。3）negative 分支加一个动作：给订单加标签或通知客服。4）先用少量历史订单备注人工对照 AI 判断是否一致，再决定是否开启；备注里若有电话、地址等个人信息，先确认是否允许发给第三方 AI。
- reasoning: 命中 Admission (a)：客服侧 30 分钟可执行（搭订单备注情绪分流流程）；(c)：Flow 新增 action，新增可配置的答案类型与置信度阈值。platform_family: Shopify（今日 1/2）。跨日去重：12/9 Shopify 题为 Analytics 会话筛选，12/6 为 Translate & Adapt，12/3 为 marketUpdate 与 deliveryGroups；今日为 Flow AI 判断任务，不同事件，无 slug 复用。流程步骤按 changelog 描述的 action 能力设计，未实测，发布前建议实测。

### 4. Google Ads Asset Studio 现在能用带真人面孔的图片生成视频：拿一张模特/真人使用图，30 分钟做一条视频素材，和原有商品视频对比

- theme_slug: `google-ads-asset-studio-human-faces-video-creative-test-1210`
- admission: a · heat: medium · format: 工具分享
- tracks: 🎨 创意广告
- tags: 素材测试
- hooks: X 刚发布/更新了，对你意味着三件事 / 把 X 和 Y 连起来看
- angle: 来源：Search Engine Roundtable 12/10 07:11 ET。Google Ads 的 Asset Studio 在用 AI 根据图片生成视频时，现在支持包含真人面孔的图片；Asset Studio 内提示：“Human faces are now supported: You can now generate videos using images that contain human faces.”此前视频生成器会拒绝任何有人物的图片（Thomas Eccel 在 LinkedIn 发现并描述）。Eccel 认为带人脸的素材通常适合 Paid Visual 类广告，“People connect with people”。30 分钟动作：1）挑一个主推商品，准备 1–2 张有真人或模特使用场景的图片（确认已获肖像授权）。2）在 Google Ads Asset Studio 用这些图片生成视频，同时用纯商品图生成一条对照视频。3）检查生成结果：人脸是否变形、商品是否被改动、文字是否出错，不合格的不用。4）把两条视频放进同一广告系列的素材组，观察展示、点击等指标，样本量够了再判断是否保留真人版。
- reasoning: 命中 Admission (a)：素材侧 30 分钟可执行（生成真人图视频并与商品图视频对照）。platform_family: Google Ads（今日 1/2）。跨日去重：12/8 Google 相关题为 Merchant Center 定价视图，12/7 为 Google Trends 与 ChatGPT Ads GA4 连接，无 Asset Studio 题；无 slug 复用。补位：recent_performance.underserved_tracks 为“🎨 创意广告（AI 生视频/生图素材）”。SER 只报道功能开放，没有效果数据，草稿不写效果结论；肖像授权提醒是通用合规建议。

### 5. Amazon CPF 绿标申报 2027 年 2 月起只认 GTIN、不再受理 ASIN：木制品、纸制品、包装类卖家先把绿标商品的 GTIN 对一遍

- theme_slug: `amazon-cpf-green-label-gtin-declaration-field-check-1210`
- admission: c+a · heat: medium · format: 避坑指南
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: 来源：AMZ123 快讯 12/10。亚马逊气候承诺友好（CPF）绿标项目申报规则调整：自 2027 年 2 月起，FSC 认证产品申报门户仅接受全球贸易项目代码（GTIN），不再受理 ASIN 提交。GTIN 涵盖 EAN、UPC、JAN 等标准商品条码，一物一码、全球通用；ASIN 是平台内部编号，会随商品页面拆分、合并或站点迁移变化。规则调整后，新品申请绿标、存量产品续审与信息更新都须统一用 GTIN；木制品、纸制品及包装类卖家的新增申报与存量维护都受影响。过渡期截至 2027 年 2 月。30 分钟动作：1）列出已拿到 CPF 绿标或计划申请的商品（木制品、纸制品、包装类）。2）逐个核对是否有 GTIN（EAN/UPC/JAN），记录缺失的商品。3）缺失的先确认品牌备案或条码来源，准备好后再提交或续审。4）在表格里加一列“2027 年 2 月前需完成”，按续审时间排序。
- reasoning: 命中 Admission (c)：申报门户的产品识别字段从 ASIN 改为 GTIN，生效 2027 年 2 月；(a)：合规/listing 侧 30 分钟可执行（核对绿标商品 GTIN）。platform_family: Amazon（今日 1/2）。跨日去重：12/9 Amazon 题为 ASIN 费用分类审查追扣，12/8 为展示广告曝光计数；今日为 CPF 绿标申报字段，属于合规类新事件，无 slug 复用。适用面偏窄（仅 CPF 绿标相关卖家），排在第 5。

## 今日必看

### 1. [TikTok Shop 日本站跨境直邮新增“投函件”优惠运费：2027/1/1 00:00（UTC+8）起按订单支付时间生效，≤1kg 且符合尺寸的包裹每件 ¥390 + ¥340/kg（普货）](https://www.360kjt.com/en/news/tiktok-shop-japan-letter-mail-shipping-rates-20270101)

- event_id: `tiktok-shop-japan-letter-mail-shipping-rates-20270101` · 360KJT / TikTok Shop 跨境卖家大学 · 2026-12-10T00:50:00Z · age_hours=14 · 🛒 AI 电商自动化
- 360KJT 12/10 引 TikTok Shop 跨境卖家大学《【日本】跨境直邮商家物流服务价卡更新（新增投函件优惠费率）》（页面更新 12/9，北京时间 9 日 11:01 补上生效日期）：2027-01-01 00:00 UTC+8 起、按订单支付时间，日本站跨境直邮符合条件的投函件 0–1kg 普货每件 ¥390 + ¥340/kg，特殊/敏感货每件 ¥390 + ¥420/kg。同页非投函件普货：0–0.5kg 每件 ¥545 + ¥340/kg，0.5–1kg 每件 ¥560 + ¥340/kg（本次未改）。投函件条件（自然平放）：厚度 ≤3cm、三边和 ≤60cm、最长边 ≤34cm、长 ≥23cm、宽 ≥11.5cm、重量 ≤1kg；仓库到仓初检 + 出库用模拟信箱口（3cm 高）复检，任一环节不通过按非投函件计费。包装建议用适配尺寸的带孔珍珠棉气泡袋（单面气泡厚度 <2mm），装袋后不要折叠。日本站安排，不要套到其他市场。

### 2. [Walmart 卖家中心在 Deals 促销活动页加了“创建广告活动”入口：可直接建商品推广自动广告，选搜索广告或 SEM 广告，填每日预算即可投放](https://www.cifnews.com/news/404e56db0842)

- event_id: `walmart-seller-center-deals-one-click-ads-1210` · 雨果跨境 / AMZ123 快讯 · 2026-12-10T10:11:06Z · age_hours=4 · 🎨 创意广告
- 雨果跨境 12/10 18:41（北京时间）、AMZ123 快讯 12/10：沃尔玛卖家中心推出新功能，卖家可在 Deals 促销活动页面内一键创建商品推广自动广告活动。此前完成促销管理后，须切换到沃尔玛广告管理中心后台检索 Deals 商品再配置发布。新流程：在促销活动页选择季节性活动 → 点顶部横幅“创建广告活动” → 选搜索广告或 SEM 广告 → 核对系统预填的符合条件商品与活动时间 → 填每日预算后开启。后续广告管理与数据查看仍需回到广告管理中心。沃尔玛还在多个经营页面增加了商品推广快捷入口。
- 补充：[AMZ123 快讯 12/10：沃尔玛卖家中心新增一键广告入口](https://www.amz123.com/kx/DiygLKwy)

### 3. [Shopify Flow 新增 “Evaluate data” 任务：让 AI 判断订单备注、评论等自由文本（情绪、分类、打分、是否），结果可用于条件分支；可设最低置信度，低于阈值转人工](https://changelog.shopify.com/posts/flow-new-evaluate-data-task)

- event_id: `shopify-flow-evaluate-data-ai-task-1209` · Shopify Changelog · 2026-12-09T18:00:00Z · age_hours=20 · 🛒 AI 电商自动化
- Shopify Changelog 12/9：Flow 新增 Evaluate data action，可对工作流数据提问，并用 Condition 步骤按答案分支。适合评估自由文本，如订单备注或评论的情绪、标记不合格的商品描述、找出缩写的街道地址。支持四种答案：Single answer（从自定义列表选一个，可选 None）、Multiple answers、Yes or no、Score（按自定义等级打分）。返回所选答案及概率/置信度，可设 Minimum confidence 或 Minimum probability 阈值，把不确定结果转人工复核。注意：不能放在 For each 循环里；有调用频率限制；会把数据发给第三方 AI 提供商，不想共享的敏感或个人信息要排除。

### 4. [Google Ads Asset Studio 现在支持含真人面孔的图片生成视频：此前视频生成器会拒绝任何有人物的图片](https://www.seroundtable.com/google-ads-asset-studio-human-faces-42729.html)

- event_id: `google-ads-asset-studio-human-faces-video-1210` · Search Engine Roundtable · 2026-12-10T12:11:00Z · age_hours=2 · 🎨 创意广告
- Search Engine Roundtable 12/10 07:11 ET：Google Ads 的 Asset Studio 在用 AI 根据图片生成视频时，现在支持包含真人面孔的图片。Asset Studio 内提示原文：“Human faces are now supported: You can now generate videos using images that contain human faces.”由 Thomas Eccel 在 LinkedIn 发现，他写道此前视频生成器会拒绝任何有人物的图片，并认为带人脸的素材通常适合 Paid Visual 类广告，“People connect with people”。

### 5. [Amazon 气候承诺友好（CPF）绿标申报改用 GTIN：2027 年 2 月起 FSC 认证产品申报门户只接受 GTIN，不再受理 ASIN](https://www.amz123.com/kx/REP4plrL)

- event_id: `amazon-cpf-green-label-gtin-instead-of-asin-202702` · AMZ123 快讯 · 2026-12-10T04:56:18Z · age_hours=9 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：亚马逊气候承诺友好（CPF）绿标项目申报规则调整，自 2027 年 2 月起，FSC 认证产品申报门户仅接受全球贸易项目代码（GTIN），不再受理 ASIN 提交。GTIN 涵盖 EAN、UPC、JAN 等标准商品条码，一物一码、全球通用；ASIN 是平台内部编号，会随页面拆分、合并或站点迁移变化。新品申请绿标、存量产品续审与信息更新都须统一用 GTIN，木制品、纸制品及包装类卖家的新增申报与存量维护都受影响。过渡期截至 2027 年 2 月。

### 6. [Grok Bot 1.10.0（Dec 9）：设为自动批准的购买，可为用户要求的单件订单付款，即使用户没看到商品卡，仍受订单与单笔上限约束；商品搜索后只推荐有货选项](https://grok.com/product/bot/changelog)

- event_id: `grok-bot-1-10-0-auto-approve-one-item-purchase-1209` · Grok Bot changelog · 2026-12-09T00:00:00Z · age_hours=38 · 🛒 AI 电商自动化
- Grok Bot changelog：Latest 1.10.0，Dec 9, 2026。Improved：Purchases you set to approve automatically can pay for a one-item order you asked for even if you never saw its product card, within your order and per-order limits；不匹配的订单会等待 Pay。After a product search, the Bot offers to buy only options a source said are in stock，并可为售罄商品提供到货提醒。Fixed：从购物车结账或返回聊天都会回到聊天，已付款的购物车行在替换订单下单后清除；Pay 失败时订单卡提示重试 Pay 或 Check price again。其他：Hidden Bots 隐藏 Bot、团队管理员 Transfer ownership、Connect apps 标记被团队管理员屏蔽的连接器。官方只给日期 Dec 9，具体时刻未知（按当日 00:00 UTC 计，发布时间近似）。

### 7. [Claude 用浏览器访问 Amazon Seller Central 被提示“This site is not allowed due to safety restrictions”，经亚马逊官方 API 接入的通道仍可用](https://www.ebrun.com/20261210/728205.shtml)

- event_id: `claude-browser-amazon-seller-central-blocked-1210` · 亿邦动力 · 2026-12-10T02:41:37Z · age_hours=12 · 🛒 AI 电商自动化
- 亿邦动力 12/10 10:41（北京时间）：多位卖家反馈，Claude 在浏览器打开亚马逊卖家中心会收到“该网站因安全限制不被允许访问”的提示，经亚马逊官方 API 接入的通道仍可正常使用。卖家 Simon 案例：此前用 Claude 做编程、客服沟通、撰写申诉和开立工单，几天前所有亚马逊相关浏览器操作失效。替代路径：2026 年 9 月亚马逊宣布美国卖家可通过销售伙伴插件把账户连接到 Claude，读取目录、实时绩效指标和推荐，协助库存检查、改价、备货，每步仍需卖家审批；或第三方 MCP 连接器经 SP-API OAuth 接入。拦截来自亚马逊还是 Anthropic 尚无法确认，具体时间与覆盖范围未披露。

### 8. [TikTok Shop 东南亚跨境直邮履约指引：订单创建后 48 小时内完成备发并更新状态，3 个日历日内完成揽收或到仓扫描，延迟履约率须低于 4%](https://www.cifnews.com/news/d2d544342227)

- event_id: `tiktok-shop-sea-cross-border-direct-ship-fulfillment-48h-1210` · 雨果跨境 · 2026-12-10T10:24:27Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/10 18:24（北京时间）：TikTok Shop 发布东南亚跨境直邮履约操作指引，依据《跨境订单发货规则（东南亚）》及《跨境卖家处置规则（东南亚）》。跨境直邮商家需在订单创建后 48 小时内完成备发并更新为“待发货—等待揽收”，3 个日历日内完成揽收或到仓扫描；标准订单 3 个日历日内未备好发货、或 7 个日历日内未进入“已发货”会被自动取消（预售另有条件）。海外仓销售须在下单后 2 个工作日内完成打包揽收与状态更新。延迟履约率高于 4% 时，平台可警告、AHR 扣分、限单，并可能延长账期、冻结货款或扣罚资金；空包、少发、重复无效单号、虚假海外仓等被界定为虚假履约。

### 9. [Google Analytics 新增渠道分类 “unassigned imported”：从后台系统导入、无法关联到线上会话的转化，不再计入 Paid Search 等线上渠道](https://ppc.land/google-analytics-gives-offline-conversions-a-channel-of-their-own/)

- event_id: `ga4-unassigned-imported-channel-offline-conversions-1207` · PPC Land · 2026-12-09T15:16:05Z · age_hours=23 · 🎨 创意广告
- PPC Land 12/9 引 Google Analytics 12/7 发布说明 “New data ingestion classification”：非 tag/SDK 导入、且“cannot be associated with an active online user session”的事件，在 Acquisition 报表中归入新的 unassigned imported 分类。PPC Land 指出，关联帮助页（购买事件衡量 beta）补充：即使导入的交易带有广告点击标识或 user ID，在 Analytics 内也与线上渠道分开；这些点击标识仍用于 Google Ads 的匹配和出价，而不是 Analytics 里的渠道归因。发布说明日期为 12/7，PPC Land 报道为 12/9。

### 10. [Search Console 表现报告疑似被机器人点击抬高：Morningscore 称 10/31 起一组 28 个页面 GSC 记录 2,106 次点击，分析工具只记录 95 次访问](https://www.seroundtable.com/google-search-console-performance-reports-bots-42730.html)

- event_id: `gsc-performance-report-bot-click-spikes-1210` · Search Engine Roundtable / Morningscore · 2026-12-10T12:31:00Z · age_hours=2 · 🤖 AI 前沿
- Search Engine Roundtable 12/10 07:31 ET：Morningscore 的数据显示，约 10/31 起机器人流量更多被计入 Search Console。在一组 28 个页面上，GSC 报告 2,106 次点击，分析工具只记录 95 次访问；这些页面的查询此前十个月每天 0–4 次点击，10/31 变成 38 次，两天后 139 次，没有排名变化或投放。受影响的多是竞品替代、免费工具、课程类页面。SER 引用 Google 的 John Mueller 2021 年说法：Search Console 会尽量过滤机器人流量，但有时仍可见。

### 11. [Meta 的 AI 助手 Muse 进入 Messenger：Meta 称目前超过 1000 万用户使用 Muse，最热门的活动是购物](https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/)

- event_id: `meta-muse-messenger-ai-agent-shopping-1209` · TechCrunch / Latent Space · 2026-12-09T17:50:19Z · age_hours=20 · 🤖 AI 前沿
- TechCrunch 12/9：Meta 宣布 Muse 进入 Messenger（独立 app 和 Facebook 上的聊天），此前已在 Instagram 私信和 WhatsApp 可用。Meta 称目前超过 1000 万用户使用 Muse，迄今最热门的活动是购物（shopping）。Latent Space AINews 12/9 引 Deedy Das 援引 Sensor Tower 的数据：Muse app 约 2600 万月活，D14 留存两个月内从 22.5% 升到 32%。
- 补充：[Latent Space AINews 12/9：Muse app 约 26M MAU（Sensor Tower，Deedy Das 引），D14 留存 22.5%→32%](https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/)

### 12. [Shopify 订单页可只免除部分应付余额（Waive balance）：部分免除不改变付款状态，全额免除后订单显示 Paid](https://changelog.shopify.com/posts/waive-part-of-an-order-balance)

- event_id: `shopify-waive-part-of-order-balance-1209` · Shopify Changelog · 2026-12-09T17:00:00Z · age_hours=21 · 🛒 AI 电商自动化
- Shopify Changelog 12/9：在订单页的付款卡片选择 Waive balance，可输入不超过未付余额的任意金额（订单币种）；不填金额则免除全部余额。部分免除不改变订单付款状态（如 Payment pending 仍为 Payment pending）；免除全部剩余余额后显示 Paid。操作期间余额变化会中止并要求按新余额重试；部分免除金额会在订单编辑、退款、退货处理中自动调整；免除金额会出现在买家端、邮件和 write-off 报表中。

### 13. [Amazon：账户状况中收到侵权通知后 72 小时内未处理，相关链接将被下架；情节严重的违规会让账户状况评级（AHR）直接降至 0 分](https://www.amz123.com/kx/LVkcyzxW)

- event_id: `amazon-infringement-notice-72h-listing-removal-1210` · AMZ123 快讯 · 2026-12-10T12:12:01Z · age_hours=2 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：亚马逊全球开店多次提示，卖家在账户状况中收到侵权通知后，若未在 72 小时内完成处理，相关链接将被下架。情节严重的违规行为将导致 AHR 直接降至 0 分，卖家须在 72 小时内通过申诉或争议渠道解决，否则账户面临停用风险。严重违规中知识产权投诉位居首位，主要是被投诉销售仿冒商品及盗用他人版权内容。

### 14. [Amazon 详解 2027 年新卖家 SIV 资质审核：身份验证、法定代表人面部核验、银行账户验证三步依次完成，不可跳过](https://www.amz123.com/kx/35pXEG9q)

- event_id: `amazon-2027-new-seller-siv-three-step-verification-1210` · AMZ123 快讯 · 2026-12-10T05:56:56Z · age_hours=8 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：亚马逊全球开店发布 2027 年新卖家资质审核 SIV 流程说明。注册信息填写后须依次完成三步：上传公司商业文件及法定代表人身份证明；法定代表人拍摄面部照片或录制面部视频；上传银行对账单或添加新银行账户。所有文件须为彩色照片或扫描件；中国大陆企业提供营业执照，中国香港企业提供商业登记证；不接受缺角缺边、黑白复印件及截图，不得用修图工具处理；格式限 TIFF、PNG、JPG、PDF、JPEG，文件名不得含特殊字符。

### 15. [Amazon 泛欧计划：平台自动把货物调拨到其他欧盟国家，也会触发目的地国的 VAT 注册与申报义务，OSS 不覆盖这类货物流动](https://www.amz123.com/kx/02tx97oA)

- event_id: `amazon-pan-eu-stock-transfer-vat-registration-1210` · AMZ123 快讯 / 德国零售商协会 · 2026-12-10T07:18:19Z · age_hours=7 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10 引德国零售商协会提醒：使用亚马逊泛欧计划的商家，即便是平台出于运营效率自动将货物调拨至其他欧盟国家，也会在目的地国触发注册及申报义务。单一一站式服务（OSS）并不涵盖此类情形，相关货物流动被认定为欧盟内部货物转移或内部采购；商家可能还须提交当地增值税申报、汇总申报及 Intrastat 统计申报。平台提供的税务数据往往不完整，责任仍由商家承担。协会建议每月核对平台账单、库存及财务账目。

## 延伸阅读

### 1. [TikTok Shop 东南亚五国订单成本核算与定价指南：佣金计费基数为“商品价格 − 商家折扣”，运费和平台折扣不计入](https://www.cifnews.com/news/0bdbb186705a)

- 雨果跨境 · 2026-12-10T10:32:28Z · age_hours=4 · 🛒 AI 电商自动化 · 成本核算方法参考
- 雨果跨境 12/10 18:32（北京时间）引官方《东南亚跨境平台佣金与手续费相关规则》：各市场费率、类目划分及计费方式不同，应按“市场—店铺类型—商品类目—具体费率”逐级确认；例如越南默认非 Mall 与 Mall 费率分别为 14% 和 16%。佣金核心计费基数为商品价格 − 商家折扣；交易手续费是独立费用项，两项口径不完全相同。正文中的费率区间表格未能从页面提取，具体费率以官方规则为准。

### 2. [Practical Ecommerce：邮件营销面临 AI 中间层（Gmail AI Inbox、Meta Muse、Grok Bot、OpenAI Dots 等个人 AI 代理）](https://www.practicalecommerce.com/email-marketing-faces-an-ai-gatekeeper)

- Practical Ecommerce · 2026-12-10T13:31:45Z · age_hours=1 · 🎨 创意广告 · 观点文章
- Practical Ecommerce 12/10：Gmail 的 AI Inbox 可以提取邮件信息而不把原邮件展示给收件人，精心设计的邮件可能被压缩成“20% off socks”；个人 AI 代理也可能直接压掉邮件。文中提到截至 2026 年 12 月，AI Inbox 还会把 newsletter 和促销邮件分组以便批量归档。

### 3. [阿里国际站更新纽扣电池商品销澳合规须知：12/9 发布，12/16 生效，新增安全标准与信息标准并引入平台抽查](https://www.amz123.com/kx/X9Nzvk83)

- AMZ123 快讯 · 2026-12-10T06:57:55Z · age_hours=7 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：阿里巴巴国际站更新《关于纽扣电池和采用纽扣电池的商品销往澳大利亚合规须知》，依据澳大利亚相关法律法规及安全标准，新增纽扣电池、硬币电池及含此类电池消费品的安全标准与信息标准，引入平台抽查管控措施。2026 年 12 月 9 日发布，12 月 16 日正式生效。

### 4. [海关总署 167 号、168 号公告：2027 年 1 月 1 日起报关企业须对收发货人提供情况的真实性、有效性、完整性进行审查](https://www.cifnews.com/news/5c0728a25cb6)

- 雨果跨境 · 2026-12-10T10:36:29Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/10 18:36（北京时间）：审查范围覆盖品名数量规格型号、商品编号与监管类别、商品价格、许可证件及原产地，还需核对申报项目之间及与单证之间的逻辑关系；发现异常须向收发货人确认并留痕。168 号公告提出按信用等级差异化监管。

### 5. [越南 2027 年起多渠道收入合并申报：多门店、多渠道经营户可共用统一税码；错报漏报罚款 1000 万至 1 亿越南盾](https://www.cifnews.com/news/33e4ec5f8334)

- 雨果跨境 · 2026-12-10T09:57:53Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/10 17:57（北京时间）：Shopee、TikTok、Facebook 及线下门店等渠道收入须合并申报；自 2027/1/1 起可共用统一税码。年收入 10 亿越南盾及以下的家庭经营户免征增值税与个人所得税，但仍须申报。

### 6. [印尼 12 月 17 日起提交进口申报单（PIB）须同步上传配套证明文件，文件不完整系统不予登记申报日期](https://www.amz123.com/kx/DyH7WXgl)

- AMZ123 快讯 · 2026-12-10T09:30:26Z · age_hours=5 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：印尼财政部 2026 年第 81 号财政部长条例 12 月 17 日生效。必备基础文件包括发票、装箱单、提单或空运单，以及禁限商品类别的准入文件；按品类可能还需原产地证书、估价佐证材料及 MSDS 等产品识别资料。

### 7. [拼多多 12 月 10 日起分批移除不具备跨境运输能力或严重违规的物流服务商，整治海淘直邮虚假物流](https://www.amz123.com/kx/NtkCN6cG)

- AMZ123 快讯 · 2026-12-10T11:41:50Z · age_hours=3 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：重点整治物流轨迹缺失、清关信息不实、虚假发货、轨迹造假；对存在虚假轨迹等发货违规的商家，按情节采取商品降权、下架等处置。常用物流服务商被移出名单时，相关待发订单需及时更换运输线路。

### 8. [eBay 提醒卖家关注 2027 年中国大陆、香港、台湾法定假期：计算订单处理截止与承诺送达日期时计入非工作日](https://www.amz123.com/kx/Krn3GKRr)

- AMZ123 快讯 · 2026-12-10T06:47:43Z · age_hours=8 · 🛒 AI 电商自动化
- AMZ123 快讯 12/10：卖家可提前配置假期模式或合理设定订单处理时间；该假期计算规则不适用于使用海外仓且货物存放地在大中华区以外的交易。

### 9. [Google Ads 修复 Google 转发号码（GFN）的全球性 bug：此前这些来电不出现在通话报告中，相关转化也未上报、未用于广告排序](https://www.seroundtable.com/google-ads-forwarding-numbers-bug-42728.html)

- Search Engine Roundtable · 2026-12-10T12:51:00Z · age_hours=1 · 🎨 创意广告
- Search Engine Roundtable 12/10 07:51 ET：该 bug 持续了几个月；问题最早由用户 7 月在 X 上反映。

### 10. [亚马逊欧洲站 2027 年费用：2027 年 2 月起促销费由按次付费改为月度结算；4 月 1 日起月度仓储费与超龄库存附加费合并](https://www.amz123.com/kx/0XJiG48J)

- AMZ123 快讯 · 2026-12-09T05:55:40Z · age_hours=32 · 🛒 AI 电商自动化 · 延伸参考；昨日（12/9）已列欧洲站 2027 费用
- AMZ123 快讯 12/9：1 月 15 日起“买 X 赠 Y”类促销需预付费用并另收可变费用。与昨日延伸阅读中的欧洲站 2027 费用（家居亚麻、地毯低价商品佣金 15%→8%）为同一费用调整方案，只作延伸参考。

### 11. [Modern Retail：AI 让诈骗更像营销，Visa 称今年黑五按金额计拦截的支付类诈骗同比多 75%](https://www.modernretail.co/technology/the-rise-of-ai-scam-marketing/)

- Modern Retail / Visa · 2026-12-10T05:00:00Z · age_hours=9 · 🤖 AI 前沿
- Modern Retail 12/10：Visa 报告称今年黑五按金额计拦截的支付相关诈骗比去年多 75%，拦截的诈骗数量增加 15%；消费者上当后，正规零售商要承担争议交易和品牌信任受损。

### 12. [美国海关 IOR 新规 1 月 5 日生效：外国 IOR 未通过 CTPAT 验证且不使用经验证的报关行等情形可能被拒；报关行可在 1 月 5 日前申请延期至 2027/5/6](https://www.ebrun.com/20261209/728146.shtml)

- 亿邦动力 · 2026-12-09T03:25:46Z · age_hours=35 · 🛒 AI 电商自动化 · 延续参考
- 亿邦动力 12/9 11:25（北京时间）：申报须注明美国 IOR 或外国 IOR，误报美国 IOR 会触发 live entry、取消即时放行。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

TikTok Shop 日本站跨境直邮的物流价卡更新了，2027 年 1 月 1 日起新增“投函件”优惠费率。

对你意味着三件事。

第一，符合条件的投函件 0–1kg，普货每件 ¥390 + ¥340/kg。
第二，同页非投函件普货每件 ¥545（0–0.5kg）/ ¥560（0.5–1kg），每件费用差 ¥155–170。
第三，能不能投函看尺寸：自然平放厚度 ≤3cm、三边和 ≤60cm、最长边 ≤34cm、长 ≥23cm、宽 ≥11.5cm、重量 ≤1kg。仓库会到仓初检、出库再用模拟信箱口复检，不通过就按非投函件计费。

30 分钟：导出日本站 ≤1kg 的商品，量一下包装后的尺寸，标出可投函的，按两张价卡算每单运费差额。

（来源：360KJT 引 TikTok Shop 跨境卖家大学；日本站安排，不要套到其他市场。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。费率来自 360KJT 对官方价卡的转述；每件差额为按两张价卡每件费用相减；无感叹号。

### 草稿 2 · 避坑指南 · hook: 大部分人用 X 的方式是错的

大部分人做完 Walmart 的 Deals 促销，才想起来去广告后台给这些商品开广告。

沃尔玛卖家中心现在在 Deals 促销活动页加了“创建广告活动”入口：选季节性活动，点顶部横幅，选搜索广告或 SEM 广告，核对系统预填的商品和活动时间，填每日预算就能投放。

以前这一步要切到沃尔玛广告管理中心，再检索 Deals 商品。

入口近了，不等于每个促销商品都值得投。开之前先把毛利低、库存不足的商品从预填清单里去掉，后续数据回广告管理中心看。

（来源：雨果跨境、AMZ123 快讯 12/10。）

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「大部分人用 X 的方式是错的」。开头是对常见操作顺序的概括，不是数据；事实来自雨果跨境与 AMZ123 快讯 12/10；无感叹号。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

把 Shopify Flow 新增的 “Evaluate data” 和客服每天看订单备注这件事连起来看。

Shopify Changelog 12/9：Flow 新增 Evaluate data 任务，可以对订单备注、评论这类自由文本提问，比如判断情绪，再用 Condition 按答案分支。答案类型有单选、多选、是/否、打分四种，还会返回置信度，可以设最低置信度，把不确定的转人工。

要注意两点：它不能放在 For each 循环里，而且会把数据发给第三方 AI 提供商。

30 分钟：新建一个“订单创建”触发的工作流，让 AI 把订单备注分成 positive / neutral / negative，negative 的打标签给客服，先拿少量历史备注人工对照一下。

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 3；套用近期有效 Hook「把 X 和 Y 连起来看」。事实来自 Shopify Changelog 12/9；流程为按功能设计的建议，未实测；无感叹号。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **AI 助手购物 × 卖家后台接入：买家侧和卖家侧的 AI 都在换入口**：Grok Bot 1.10.0（Dec 9）允许设为自动批准的购买为用户要求的单件订单付款，商品搜索后只推荐有货选项；Meta 的 Muse 进入 Messenger，Meta 称超过 1000 万用户使用、最热门活动是购物；亿邦动力 12/10 报道 Claude 用浏览器访问 Amazon Seller Central 被安全限制拦截，官方 API 通道仍可用。对卖家：买家侧要看 AI 助手在商品页看到的库存和价格信息是否准确；卖家侧用 AI 操作后台，优先走官方授权接口，不依赖浏览器自动化。
- **物流价卡 × 包装设计：运费差在包装厚度上**：TikTok Shop 日本站投函件优惠费率的门槛主要是尺寸（厚度 ≤3cm 等 6 条），包装后超过就按非投函件计费。TikTok Shop 东南亚履约指引则要求 48 小时内备发。对跨境直邮卖家，包装规格既影响运费档位，也影响备货和打包速度；本周可以挑几个轻小件，同时核对包装尺寸和备发时效。

## 本周表现摘要

- period: 2026-12-03 ~ 2026-12-10
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导；covered_topics 由近几日 daily topics 的 theme_slug 顺延（含 12/9 五条）。今日新事件集中在平台物流/广告入口/工作流功能（TikTok Shop 日本站投函件运费、Walmart Deals 页一键广告、Shopify Flow Evaluate data）、AI 广告素材（Google Ads Asset Studio 支持真人面孔）和 AI 助手购物/卖家后台接入（Grok Bot 1.10.0、Meta Muse 进 Messenger、Claude 浏览器访问 Seller Central 被拦）。Grok Bot changelog 最新为 1.10.0（Dec 9），与昨日 1.9.0 购物车题相邻，今日不作为选题，D4=0。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207, merchant-center-unified-pricing-view-promotions-clicks-split-1208, tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208, amazon-display-impression-counting-2027-cpm-baseline-1208, walmart-item-level-return-rate-enforcement-jan2027-1208, pomelli-photo-to-promo-video-social-ab-test-1208, tiktok-shop-singapore-commission-1228-category-margin-1209, shopify-analytics-session-browser-activity-conversion-rate-check-1209, amazon-asin-fee-category-audit-clawback-self-check-1209, grok-bot-1-9-0-in-chat-cart-checkout-confirm-purchases-1209, tiktok-shop-voc-negative-feedback-listing-fix-1209

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- 360KJT（TikTok Shop 跨境卖家规则追踪）（medium）：连续多日提供带官方页面更新日期的 TikTok Shop 规则解读（12/9 新加坡佣金，12/10 日本站投函件运费），今日进入 must_reads 并成为选题 1
- Shopify Changelog（changelog.shopify.com）（medium）：今日网页与 feed 均可打开；12/9 Flow Evaluate data、Waive part of an order balance 为官方一手来源

**demote**

- 雨果跨境 / 亿邦动力 / AMZ123 RSS（medium）：RSS 仍解析失败或 404；网页列表（雨果跨境 /news、AMZ123 快讯 /kx、亿邦首页）可打开，建议按网页列表抓取

**add**

- Grok Bot changelog（grok.com/product/bot/changelog）（medium）：D4 方向一手来源；今日最新 1.10.0（Dec 9）

### topic_library

**archive**

- （无）

**add**

- 平台物流价卡与包装尺寸（TikTok Shop 日本站投函件）（medium）：运费档位由包装尺寸决定，可做成按尺寸筛选商品的成本账清单
- AI 工作流判断自由文本（Shopify Flow Evaluate data）（low）：客服/订单备注分流的 30 分钟自动化场景

### positioning_drift

- 今日 5 个选题中 1 个为创意素材（Google Ads Asset Studio 真人面孔视频），补上了近期偏少的创意广告方向 → 继续关注 Google Ads / Meta 的 AI 素材功能开放，作为创意广告补位来源（low）

（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（24 个源成功、10 个失败；补充 RSS 中 Shopify changelog、Google 博客、MarTech 成功）、雨果跨境 / AMZ123 快讯 / 360KJT / 亿邦网页列表抓取、SERoundtable / PPC Land / Practical Ecommerce / TechCrunch / Modern Retail 等文章页抓取、Shopify changelog 与 Grok Bot changelog 核对（最新 1.10.0，Dec 9）、X 公开搜索 2 次、Day1 Global 市场快照、48h 与 event_id 去重、Topic Scope 打分与跨日去重、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用，未读取收藏文件）；pending 根目录只有 11 月初旧条目，未自动升 topic；pending/archive 未提升；content-engine ideas/ 与 Writer 交接未触发。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未建 Typefully 草稿、未通知任何 Bot 或人。
