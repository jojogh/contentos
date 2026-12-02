# ContentOS Daily Briefing — 2026-12-02

生成时间：2026-12-02T14:27:30Z（America/New_York 当天上午例行）

## 发布策略提醒

今日是周三（America/New_York）。市场快照抓取于约 2026-12-02T14:20:01.389Z（约早上 9:20 ET），其时美股字段均为 marketState=closed；NVDA 156.67（+2.7008%）/ SHOP 140.88（+2.9373%）/ TSLA 424.46（+2.5935%）/ GOOG 296.6（+1.6519%）应视为周二（12/1）收盘，不是周三开盘价（美股 9:30 ET 才开盘）。BTC 约 59409.3（24h -1.83%），Crypto F&G=10（Extreme fear，较昨日 10 变化 0），CNN F&G=34（fear），btcScore=24.6（恐慌），ETF 每日净流入约 -314400000，近 6 日为 [-314400000, -423500000, -389000000, -453000000, -231400000, -569700000]。今日选题 3 条：Shopify 德国/法国自提点、Demand Gen Display 改到广告组、Meta Auto-detected purchases。不复用昨日三条脊柱（GSC AI 点击与 CTR、12/4 PMax 落地页抽图默认开启、Shopify Payments 与第三方并行）。Google Ads 家族今日 1/2（Demand Gen Display）；Shopify 1/2；Meta 1/2。GSC 10 站 CTR 对照只进 must_reads。D4=0（1.6.0 于 12/1 上线，但主要是例行/语音稳定性；11/30 的 1.4.0「事件触发 + Let this routine buy」按 00:00 UTC 超出 48h 硬窗，只进延伸阅读）。Channel D 停用，未唤醒或合并 Bookmark Debt Collector。Typefully/Exa 不可用，未改写 profile_recent.md。本轮 X 搜索在共享额度上遇到 429，未计入 X 账号逐条抓取。未自动发帖，也未通知 xhs / x / wechat。采集：109 个 RSS（57 ok / 52 err），窗内去重 URL 607 条，另成功打开约 20 个官方或文章页。The Batch、Anthropic News、Amazon Ads 博客、中文卖家源和部分 Reddit RSS 仍失败或 404；Shopify 帮助中心 pickup-points 返回 403，自提路径只引用 Changelog。

## 今日选题

### 1. 德国和法国现在可以在 checkout 提供 DHL / Chronopost 自提点：先确认当地履约仓，再到 Settings > Shipping and delivery 打开 Pickup points

- theme_slug: `shopify-dhl-chronopost-pickup-points-de-fr-1202`
- heat: high · format: 方法论 · admission: a+c
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- angle: 本轮已打开 Shopify Changelog 12/1 官方条目。原文很具体：德国全境可用 DHL 作为自提点服务商，覆盖 DHL Paket 和 DHL Kleinpaket；法国境内订单可用 Chronopost 送到 Relais Pickup。前提是你要有德国或法国的 fulfillment location。顾客在 checkout 可从地图或列表选点，并在下单前看到名称、地址、营业时间和价格。30 分钟动作：1）先核对 Settings 里是否已有德国或法国的履约地点，没有就先不要打开开关。2）进入 Settings > Shipping and delivery，在 Additional delivery methods 下找到 Pickup points。3）选中该地点，打开 Ship to pickup points from this location。4）编辑运费，把 DHL 或 Chronopost 加进去并设定你要收的价格。帮助中心本轮返回 403，路径以 Changelog 原文为准，不要补造字段。这不是昨天的 Shopify Payments 并行题。
- reasoning: 命中 Admission (a)(c)：30 分钟可在 Settings > Shipping and delivery > Pickup points 打开自提，并改运费里的 DHL / Chronopost，对应官方可改开关。platform_family: Shopify（今日 1/2）。未与昨日 theme_slug（GSC AI 点击、PMax 落地页抽图、Shopify Payments 并行）冲突。官方 Changelog 已打开。宁缺毋滥。

### 2. 本周起 Demand Gen 的 Display 开关改到广告组：先查有没有被暂停的纯 Display 广告组，API 不要再写活动层 target_content_network

- theme_slug: `google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202`
- heat: high · format: 方法论 · admission: a+c
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 平台可改字段
- angle: 官方 Ads Developer Blog 写于 11/9，本周（week of December 1, 2026）开始生效。CMe Media 12/1 的操作文已打开，用来满足 48 小时窗，不把 11/9 旧博客当 must_reads 主条目。关键变化：活动层 network_settings.target_content_network 在新建 Demand Gen 时默认改为 true，且不能再靠把它设为 false 来关闭 Display；再写这个字段会返回 OPERATION_NOT_PERMITTED_FOR_CONTEXT。Display 改由广告组 channel_controls.selected_channels.display 或 channel_strategy: ALL_OWNED_AND_OPERATED_CHANNELS 控制。官方说默认投放行为不变，因为广告组层默认仍不投 Display。回填时：只投 Display、同时又被活动层关掉的广告组会被暂停，否则会变成「零渠道」而无法保存。官方还写：在界面或 Editor 里管理的广告主，广告出现位置本身不应变化。30 分钟动作：1）在 Demand Gen 活动里检查本周是否出现被暂停的广告组，尤其是原先只勾 Display 的。2）走 API 或脚本的，把创建/更新逻辑改到广告组层，不要再写活动层 target_content_network。3）需要排除 Display 时，把 selected_channels.display 设为 false，或用 ALL_OWNED_AND_OPERATED_CHANNELS。4）官方给了 GAQL 审计查询，可一次核对活动层旧字段和广告组 channel controls。这不是昨天的 PMax 抽图题，也不是 11 月中旬那条假期 Demand Gen 素材提示。
- reasoning: 命中 Admission (a)(c)：本周可在广告组 Channels / API channel_controls 上检查或改 Display，并处理被暂停的广告组；这是官方可改字段从活动层迁到广告组层。platform_family: Google Ads（今日 1/2）。未复用昨日 PMax 落地页抽图脊柱。11/9 官方博文只作 supporting。CMe Media 12/1 与官方博客均已打开。宁缺毋滥。

### 3. Meta 给私信广告加了 Auto-detected purchases：先用 Messaging Purchase Source 拆开，不要按推断成交改预算

- theme_slug: `meta-ads-auto-detected-purchases-messaging-source-1202`
- heat: high · format: 方法论 · admission: a+b
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 商家数字, 平台可改字段
- angle: AdShift 记为 12/1，并引用 Meta Business Help Center 对 Auto-detected purchases 的定义：在消息对话里被自动检测、并归因到广告的购买。Meta 会在 Messenger、Instagram、WhatsApp 对话里寻找高购买意向信号，例如顾客说要买、商家发送付款链接、顾客确认订单，也会统计用来管理这些对话的第三方应用或网站里的自动检测购买。官方把该指标标为 estimated and in development；发往或来自欧洲和日本的私信广告不计入。Breakdown 里的 Messaging Purchase Source 用来把手动创建或应用回传的 purchases，和自动检测的拆开。AdShift 写明广告主大约在 11 月下旬就开始在 Ads Manager 里看到它，今天按 12/1 的说明文纳入，不要写成「今天才上线的新转化目标」。30 分钟动作：1）如果在跑 click-to-WhatsApp、Messenger 或 Instagram Direct 广告，在 Ads Manager 加开 Auto-detected purchases 列。2）用 Breakdown > By Action > Messaging Purchase Source，看报告里的 purchases 有多少是 Meta 的推断。3）不要只凭自动检测数字加减预算；按周和店铺/CRM 实收订单对账。4）能走 Conversions API 的，继续回传真实成交。欧洲和日本的私信广告不要用这个数字做对照。
- reasoning: 命中 Admission (a)(b)：30 分钟可在 Ads Manager 加列并用 Messaging Purchase Source 拆开推断成交与回传成交，避免按未核验数字改预算。platform_family: Meta（今日 1/2）。未与昨日 theme_slug 冲突。AdShift 12/1 与官方帮助页 URL 已核对；帮助页本身未给出精确钟点，主条目时间按 AdShift logged Dec 1，summary 标注近似。宁缺毋滥。

## 今日必看

### 1. [Shopify：德国可用 DHL Paket / Kleinpaket 自提点，法国境内订单可用 Chronopost Relais Pickup](https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france)

- event_id: `shopify-dhl-chronopost-pickup-points-de-fr-1201` · Shopify Changelog · 2026-12-01T15:00:00Z · age_hours=23 · 🛒 AI 电商自动化
- Shopify Changelog 12/1：DHL 现可作为德国全境自提点服务商，覆盖 DHL Paket 和 DHL Kleinpaket；Chronopost 可在法国境内把订单送到 Relais Pickup。需要在相应国家有 fulfillment location。Checkout 上顾客可从地图或列表选点，并在确认前看到名称、地址、营业时间和价格。打开路径：Settings > Shipping and delivery，在 Additional delivery methods 下的 Pickup points 中选择地点，打开 Ship to pickup points from this location，再编辑运费加入 DHL 或 Chronopost 并定价。

### 2. [本周起 Demand Gen 的 Display 控制改到广告组，活动层 target_content_network 不能再用来关闭 Display](https://cmemedia.com/digital-marketing-changes-december-2026/)

- event_id: `google-ads-demand-gen-display-adgroup-week-of-dec1-1201` · CMe Media / Google Ads Developer Blog · 2026-12-01T00:00:00Z · age_hours=38 · 🎨 创意广告
- CMe Media 12/1 提醒：Google Ads API 从 12/1 当周起，Demand Gen 的 Display 改为广告组层控制。官方 11/9 开发者博客（只作补充，不占 must_reads 时间窗）写明：新建活动时 target_content_network 默认改为 true，再把它设为 false 会报 OPERATION_NOT_PERMITTED_FOR_CONTEXT；应改用 demand_gen_ad_group_settings.channel_controls.selected_channels.display，或 channel_strategy: ALL_OWNED_AND_OPERATED_CHANNELS。回填时，只投 Display 且被活动层关闭的广告组会被暂停。官方称界面/Editor 用户的实际投放位置不应变化。CMe 建议本周检查是否有被暂停的广告组。（发布时间近似）
- 补充：[官方 Ads Developer Blog 11/9：变更说明、回填规则、广告组 JSON 示例与 GAQL 审计查询](https://developers.google.com/ads/blog/posts/2026/11/display-targeting-changes-in-demand-gen)
- 补充：[Google Ads 帮助：Demand Gen 的 Channel controls](https://support.google.com/google-ads/answer/15973205?hl=en)

### 3. [Meta Ads Manager 出现 Auto-detected purchases：从私信对话推断成交，官方标为估计值且不含欧洲和日本](https://adshift.co/changes/meta-auto-detected-purchases-messaging-ads/)

- event_id: `meta-ads-auto-detected-purchases-1201` · AdShift / Meta Business Help Center · 2026-12-01T00:00:00Z · age_hours=38 · 🛒 AI 电商自动化
- AdShift 12/1 记录并引用 Meta Business Help Center：Auto-detected purchases 是在消息对话中被自动检测、并归因到广告的购买。Meta 会在 Messenger、Instagram、WhatsApp 中寻找高购买意向信号，也会统计用于管理这些对话的第三方应用或网站。该指标为 estimated and in development；发往或来自欧洲和日本的私信广告不计入。可用 Breakdown > By Action > Messaging Purchase Source 把回传成交与自动检测拆开。AdShift 建议跑私信广告的人先加列对账，不要只凭推断数字改预算，并继续走 Conversions API。广告主大约 11 月下旬已能在 Ads Manager 看到此列，不要写成今天才上线的新转化目标。（发布时间近似）
- 补充：[官方帮助页：Auto-detected purchases 定义与口径](https://www.facebook.com/business/help/1501446790799654)

### 4. [Shopify 官方：BFCM 周末商家销售 181 亿美元，同比 +24%；AI 渠道订单为 2025 年的 6.6 倍，但未公布该渠道基数](https://www.shopify.com/news/bfcm-data-2026)

- event_id: `shopify-bfcm-2026-18-1bn-ai-channels-6-6x-1201` · Shopify Newsroom · 2026-12-01T00:00:00Z · age_hours=38 · 🛒 AI 电商自动化
- Shopify 12/1 新闻稿：本 BFCM 周末（黑五至网一）商家 GMV 为 181 亿美元，同比 +24%（固定汇率 +25%）。超过 9400 万购物者下单，超过 25,500 位商家完成首单，超过 127,600 个商家创下单日销售纪录；峰值出现在黑五 12:01 PM EST，每分钟 680 万美元；平均客单价 118.11 美元；跨境订单占全球订单 17%。Shop Pay 按更新后的口径用于 46% 的订单，销售同比 +44%。与 AI 相关的两个数字：AI 带来的店铺流量为 2025 年的 5.8 倍，来自 AI channels 的订单为 2025 年的 6.6 倍，且这些渠道的新客订单比例接近其他线上渠道的 2 倍。官方未给出 AI 渠道的绝对规模或精确定义，PPC Land 提醒不要把倍数读成份额。电子、家居园艺、运动户外在 AI 渠道上相对其他线上渠道表现更好。（官方稿未标具体钟点，published_at 按 12/1 00:00 UTC 近似）
- 补充：[PPC Land 对同一份新闻稿的拆解：强调 AI 渠道没有公布基数，倍数只说明方向](https://ppc.land/shopify-merchants-sell-18-1bn-over-black-friday-weekend-up-24/)

### 5. [SEJ：10 个站点的早期核对里，AI Overviews / AI Mode 合计 CTR 为 2.7%，比网页搜索 7.1% 低 61%，这与谷歌「50% 站点更高」不是同一个口径](https://www.searchenginejournal.com/google-ai-ctr-vs-web-search-10-site-check/599708/)

- event_id: `sej-gsc-ai-ctr-10-site-check-vs-google-50pct-1201` · Search Engine Journal · 2026-12-01T21:12:15Z · age_hours=17 · 🎨 创意广告
- Search Engine Journal 12/1（Matt G. Southern）转述 Nati Elimelech 对 10 个不同规模站点的核对：在 Web（text）搜索类型下，按展示加权，AI 功能合计 CTR 为 2.7%，网页搜索为 7.1%，低 61%。样本窗口为 10/30–11/28，含谷歌数据异常页提到的 11/9–11/11 generative AI 报告展示记录问题。Elimelech 自己列出限制：总体数字已包含新的 AI 点击，因此是和站点总 CTR 比，不是和非 AI 结果比；也无法拆开 AI Overviews 与 AI Mode。谷歌 12/1 官方数字是「每天都能在 Search AI features 获得展示的站点中，有 50% 来自这些功能的 CTR 高于整体 Search」，比的是站点数量占比，不是把点击和展示加总后的合并 CTR。不要用这份 10 站样本去否定或改写官方口径，先在自己的 generative AI performance report 里按同一搜索类型对照。Lily Ray 在 30+ 站点里观察到，需要用户在站内采取行动的页面（如抽奖常见 13–21%）AI CTR 往往更高。

### 6. [AWS：开源权重模型 Amazon Ergo 在 Bedrock 上线，1.1T MoE / 55B 激活，标价每百万 token 输入 1 美元、输出 3 美元](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)

- event_id: `aws-amazon-ergo-open-weight-bedrock-1201` · AWS What’s New · 2026-12-01T00:00:00Z · age_hours=38 · 🤖 AI 前沿
- AWS What’s New 写明 Posted on Dec 1, 2026：Amazon Ergo 作为开源权重基础模型在 Amazon Bedrock 上线，面向软件工程和 agent 工作流。产品页写明：总参数 1.1T 的 MoE，每 token 激活 55B，上下文 1M（最大输出 128K）；Bedrock 上生成速度约每秒 400 个 output token，有限预览的 Turbo 模式写的是每秒 2,200 个；定价为每百万 input token 1 美元、output 3 美元、cached input 0.03 美元。权重可从 Hugging Face 下载，也可在 SageMaker AI 上微调。Bedrock 侧写零数据留存、人员不可访问客户数据、提示和输出不用于训练；美国与 Global 跨区域推理可用，不在中国提供。这是模型发布，不是卖家后台新开关。
- 补充：[官方产品页：参数、速度、定价与 Hugging Face 权重](https://aws.amazon.com/products/ergo/)
- 补充：[TechCrunch 12/1 对同一发布的报道](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

### 7. [Gemini API：gemini-2.5-pro / gemini-2.5-flash 已于 12/1 弃用，请求分别自动转到 gemini-3.8-flash 与 gemini-3.5-flash-lite 并按新价格计费](https://ai.google.dev/gemini-api/docs/deprecations)

- event_id: `gemini-2-5-pro-flash-deprecated-autoroute-1201` · Gemini API deprecations · 2026-12-01T00:00:00Z · age_hours=38 · 🤖 AI 前沿
- 本轮已打开官方 Gemini deprecations 页。gemini-2.5-pro 的 shutdown date 为 December 1, 2026：Studio 中不可再选，API 请求自动路由到 gemini-3.8-flash，并按 Gemini 3.8 Flash 费率计费，官方建议改写模型字符串并查看迁移说明。gemini-2.5-flash 同样于 12/1 弃用，请求自动路由到 gemini-3.5-flash-lite 并按其费率计费；gemini-2.5-flash-lite 本身未被弃用。同一页的 Gemini 4 表里，gemini-4-argon、gemini-4-carbon、gemini-4-neon、gemini-4-hydrogen 均写 No shutdown date announced。因此不要把 Antigravity / 第三方讨论里的 Argon 下线日期，写成 Gemini API 已公布的关闭日。（官方页未标具体钟点，published_at 按 12/1 00:00 UTC 近似）

### 8. [Grok Bot 1.6.0 于 12/1 发布（含 1.5.0）：例行在 Gmail 读不到邮件时会要求重连或改成 watch/日程](https://grok.com/product/bot/changelog)

- event_id: `grok-bot-1-6-0-steadier-routines-gmail-trigger-1201` · Grok Bot changelog · 2026-12-01T00:00:00Z · age_hours=38 · 🤖 AI 前沿
- 官方 Grok Bot changelog 标注 Latest 1.6.0, Dec 1, 2026，标题为 Steadier routines and voice calls，并写 Includes 1.5.0。新能力里与配置最相关的一条：当某条 routine 的 Gmail trigger 读不到邮件时，Bot 会请你连接 Gmail，或把这条 routine 改成 watch，或改成按日程检查邮件。其余多为语音通话、例行暂停提示、安全表单标题和界面修复。11/30 的 1.4.0（事件触发例行、Let this routine buy）因按日期 00:00 UTC 计算会超出今日 48 小时窗，只放延伸阅读，不当成今天的选题脊柱。D4 今日为 0。（发布时间近似）

### 9. [Google：可为 Search Services History 单独关闭用于训练生成式模型，同时保留搜索历史](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)

- event_id: `google-search-services-history-ai-training-optout-1130` · Google blog · 2026-11-30T15:00:00Z · age_hours=47 · 🤖 AI 前沿
- Google 官方博客 11/30：新增一项更细的控制，允许在保持 Search Services History 开启的同时，选择不把你未来在 Search services（文中写明包括 Google Search、Maps 和 Shopping）中的活动用于训练生成式模型。官方写明这项设置将在未来数月向全球逐步推出，入口是 Search Services History 页面。这是账号隐私开关，不是 Merchant Center 或广告账户的新字段。
- 补充：[The Verge 12/1 对同一设置的报道：可在不关闭搜索历史的前提下退出 AI 训练](https://www.theverge.com/tech/1048416/google-ai-training-settings-search-history)

## 延伸阅读

1. [Grok Bot 1.4.0（11/30）：例行可按事件触发，并新增 Let this routine buy](https://grok.com/product/bot/changelog) · 2026-11-30T00:00:00Z · age_hours=62 · 🤖 AI 前沿
   - 官方 changelog 把 1.4.0 记在 Nov 30，标题为 Events, routines that buy, and broker opt-outs。例行可在 Slack、GitHub、Gmail、webhook 等事件到达时启动；也新增 Let this routine buy，可在你设定的额度内完成结账或留下待支付订单卡。按 11/30 00:00 UTC 计算已超过今日 must_reads 的 48 小时窗，只作延伸。不要和 12/1 的 1.6.0 混成同一条脊柱。（发布时间近似）
   - 注：超出 48h 硬窗，不作 must_reads

2. [Amazon 欧洲五站：12/10 起，使用预付退货标签的 FBM 退货若在途丢失或被拒收，将自动向买家退款](https://sellercentral.amazon.co.uk/seller-forums/discussions/t/5910415e-9e52-4296-bad4-d9f46fea07f9) · 2026-11-26T00:00:00Z · age_hours=158 · 🛒 AI 电商自动化
   - 360KJT 对 Amazon UK Seller Forums 官方帖的转述（文章标注 Published Nov 26）：从 2026-12-10 起，英、德、法、意、西的 FBM 订单，若退货使用 Amazon Pre-paid Return Label，在途丢失或被卖家拒收，平台将自动向顾客退款。丢失件若由 Amazon 或其交付伙伴承运，卖家可申请 SAFE-T；其他承运商需自行联系快递，不能把自动退款理解成平台同时赔付卖家。官方说卖家无需提前操作，可在 Seller-fulfilled return reports 查看退款。发布日在窗外，只因 12/10 临近而放入延伸阅读。
   - 注：窗外官方论坛帖，12/10 生效在即

3. [Amazon 美国站：12/18 起多数 FBM 退货需在 7 个自然日内上传预付退货标签，或直接做免退货退款](https://sellercentral.amazon.com/seller-forums/discussions/t/b765c206-6f84-4baf-9388-3f33a614454c) · 2026-11-26T00:00:00Z · age_hours=158 · 🛒 AI 电商自动化
   - Seller Central 论坛讨论与 SellerEssentials 等转述：自 2026-12-18 起，美国多数 seller-fulfilled 退货需要预付退货标签；重件/大件暂时排除。卖家须在退货请求后 7 个自然日内，在 Manage Seller-Fulfilled Returns 上传标签，或给出全额 returnless refund。经 Buyer-Seller Messaging 或该流程之外发送的标签不算。逾期后 Amazon 可能直接免退货退款并从账户扣款。本轮未在 48 小时窗内核对到新的官方公告日期，只作截止日提醒，不进 must_reads，也不做今日选题。
   - 注：生效日临近，发布时间未在窗内核验

4. [TikTok Shop 宣布 2027 上半年进入澳大利亚，将含 Shop Ads、LIVE Shopping 和联盟](https://newsroom.tiktok.com/tiktok-shop-announced-for-2027?lang=en-AU) · 2026-12-02T00:00:00Z · age_hours=14 · 🛒 AI 电商自动化
   - AdShift 12/2 转述 TikTok 澳大利亚新闻室：TikTok Shop 计划 2027 年上半年在澳大利亚上线，并提到 Shop Ads、LIVE Shopping 和联盟项目。目前尚未公布费率和准确上线日，不构成 30 分钟可执行的后台改动。
   - 注：延伸参考，无即时可改字段

5. [Search Engine Watch：有报告称 AI Mode 出现带网站引用卡片的赞助广告](https://searchenginewatch.com/google-ai-mode-shows-sponsored-ads-with-website-citation-cards/) · 2026-12-02T09:17:15Z · age_hours=5 · 🎨 创意广告
   - Search Engine Watch 12/2 记录 Google AI Mode 展示带 website citation cards 的 sponsored ads。本轮未打开 Google 官方广告博客作为主源，先作观察，不写成已全面铺开的新产品开关。
   - 注：第三方观察，待官方口径

6. [The Verge：Google 让用户在 Search、Discover 和 AI Mode 里更容易找到已收藏的网站](https://www.theverge.com/tech/1048580/google-favorites-search-news-discover-ai-summaries) · 2026-12-02T12:27:57Z · age_hours=1 · 🤖 AI 前沿
   - The Verge 12/2 报道 Google 改进在 Search、Discover 和 AI Mode 中找到收藏网站的方式。偏消费者功能，没有新的卖家后台字段。
   - 注：消费者功能

7. [Shopify 开发者 Changelog：displayName 不再暴露未经批准的邮箱或电话](https://shopify.dev/changelog/displayname-no-longer-exposes-unapproved-email-or-phone) · 2026-12-01T17:00:00Z · age_hours=21 · 🛒 AI 电商自动化
   - Shopify Dev Changelog 12/1 16:30 UTC：displayName 不再暴露未获批准的邮箱或电话。对应用开发者有意义，不是普通商家在后台要改的运费或支付开关。
   - 注：开发者向

8. [OpenAI 与 AWS 在 re:Invent 扩大合作](https://openai.com/index/openai-aws-reinvent-2026) · 2026-12-01T16:30:00Z · age_hours=21 · 🤖 AI 前沿
   - OpenAI News RSS 记为 12/1 16:30 UTC。这是云与模型合作新闻，不是卖家 30 分钟动作，也不作今日选题（融资/合作不作脊柱）。
   - 注：合作新闻

9. [PMax 12/4 新建活动将默认抽取落地页图片：昨日已作选题，现仅作截止提醒](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in) · 2026-11-30T17:30:50Z · age_hours=44 · 🎨 创意广告
   - 官方 Ads Developer Blog 与 SEJ 11/30 已说明：12/4 起新建 Performance Max 默认 OPTED_IN 抽取落地页图片，即使账户层 Dynamic images 关闭。已有活动保持原配置。昨日已作为选题脊柱，今日不复用，只提醒本周若要新建活动，先在 Campaign settings 的 Images 里决定是否保留 Landing page images。
   - 注：昨日选题，今日不复用脊柱

10. [Search Console 的 AI Overviews / AI Mode 点击与 CTR 已于 12/1 对全球站点开放，昨日已作选题](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights) · 2026-12-01T00:00:00Z · age_hours=38 · 🎨 创意广告
   - Google 12/1 官方博客与 Search Console 帮助页已说明 generative AI performance report 现含 clicks 和 CTR。昨日已作为选题，今日只把 SEJ 的 10 站 CTR 对照放进 must_reads，不再重复同一 event。
   - 注：昨日选题，今日不复用脊柱

## 推文草稿

### 草稿 1 · hook: X 刚发布/更新了，对你意味着三件事 · format: 工具分享

Shopify just added DHL pickup points across Germany (Paket and Kleinpaket) and Chronopost Relais Pickup for domestic orders in France.

Three things to do in the next 30 minutes:
1) Confirm you already have a fulfillment location in Germany or France. If not, do not flip the switch yet.
2) Go to Settings > Shipping and delivery, then Pickup points under Additional delivery methods, and turn on Ship to pickup points from this location.
3) Edit the rate, add DHL or Chronopost, and set the price you want to charge.

At checkout, customers pick a point from a map or list and see the name, address, hours, and price before they pay. Official note: https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france

_reasoning: 用了本周有效 Hook「X 刚发布/更新了，对你意味着三件事」。把 Changelog 里的开关路径写成 30 分钟动作，不把帮助中心 403 的内容补造进去。与昨日 Shopify Payments 并行题区分。_

### 草稿 2 · hook: 大部分人用 X 的方式是错的 · format: 方法论

Most people will treat Meta's new Auto-detected purchases column as extra sales. That is the wrong way to use it.

Meta says it infers purchases from Messenger, Instagram, and WhatsApp threads, including chats managed in third-party tools. It also labels the metric estimated and in development, and it excludes messaging ads delivered to or from Europe and Japan.

If you run click-to-message ads, add the column, then use Breakdown > By Action > Messaging Purchase Source to separate reported purchases from auto-detected ones. Reconcile the inferred number with paid orders in your store or CRM before you move budget, and keep sending real purchases through the Conversions API.

Source: https://www.facebook.com/business/help/1501446790799654

_reasoning: 用了本周有效 Hook「大部分人用 X 的方式是错的」。强调估计口径、地区排除和拆列，不把 11 月下旬出现的列写成今天新转化目标。_

### 草稿 3 · hook: 把 X 和 Y 连起来看 · format: 方法论

Put this week's Demand Gen change next to how you used to turn Display off.

Starting the week of December 1, campaign-level target_content_network can no longer disable Display. Google will return OPERATION_NOT_PERMITTED_FOR_CONTEXT if you still write that field. Display is now set on the ad group, via selected_channels.display or the ALL_OWNED_AND_OPERATED_CHANNELS strategy.

Google says serving should stay the same for people who work in the UI or Editor, and that the overall default remains opted out of Display at the ad group. The catch: ad groups that only targeted Display, while Display was off at the campaign, are being paused so they are not left with zero channels.

If you use the API or a script, update the payload this week and check for paused ad groups. Official post: https://developers.google.com/ads/blog/posts/2026/11/display-targeting-changes-in-demand-gen

_reasoning: 用了本周有效 Hook「把 X 和 Y 连起来看」，把「以前用活动层关掉 Display」和「本周改到广告组 / 可能被暂停」连在一起。补位广告自动化赛道，不复用昨日 PMax 抽图。_

## 跨领域机会

- **AI × 电商自动化**：Shopify 官方把 BFCM 来自 AI channels 的订单写成 2025 年的 6.6 倍、AI 流量 5.8 倍，且新客订单比例接近其他线上渠道的 2 倍，但没有公布该渠道的绝对规模。把它和昨日已作选题的 Search Console AI 点击/CTR、以及今日 SEJ 10 站对照放在一起看：渠道变大不等于你的站点 CTR 更高，先用自己的数据和商品页信息（退货、库存、送达）接住 agent 流量，不要把官方倍数写成份额。
- **广告自动化 × 创意生产**：Demand Gen 的 Display 开关改到广告组，和 12/4 起新建 PMax 默认抽取落地页图片是两件不同的事。前者要先检查被暂停的广告组和 API 字段，后者要在新建活动时决定落地页图片权利与勾选。都不要假设账户层旧开关还能盖住新的默认值。

## 本周表现摘要

- period: 2026-11-26 ~ 2026-12-02
- Typefully 不可用，total_posts=0
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- insights: Typefully 不可用，本周没有曝光学习。昨日三条选题（GSC AI 点击与 CTR、PMax 落地页抽图、Shopify Payments 并行）均不复用。今日硬题落在 Shopify 德法自提点、本周生效的 Demand Gen Display 广告组控制，以及 Meta 私信广告的 Auto-detected purchases。Google Ads 家族 1/2。D4=0。SEJ 10 站 AI CTR 对照与 Shopify BFCM 181 亿美元只作 must_reads。

## 系统建议

只写入 daily_data.json.suggestions，未改 info_sources.json / topic_library.json / profile_longterm.md。

### info_sources
- promote:
  - Shopify Changelog: 今日官方自提点条目直接成为过 Admission 的选题，路径完整 （high）
  - Google Ads Developer Blog: Demand Gen Display 迁到广告组的字段与回填规则以官方博客为准，CMe 12/1 只负责时间窗 （high）
  - AdShift: 12/1 把 Meta Auto-detected purchases 写成可执行的加列/拆列动作，并回链官方帮助页 （medium）
- demote:
  - 中文卖家 RSS（雨果/亿邦等）: 连续多日 RSS 失败或未进入窗内条目，今日欧洲/美国亚马逊退货截止只能从英文转述补进延伸阅读 （medium）
- add:
  - （无）

### topic_library
- archive:
  - （无）
- add:
  - 私信广告的自动检测成交与 Messaging Purchase Source 对账: Meta 已给出官方定义和拆列，卖家需要把推断成交和 CAPI/CRM 实收分开看 （medium）

### positioning_drift
- （无）

