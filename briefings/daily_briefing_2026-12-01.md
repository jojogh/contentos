# ContentOS Daily Briefing -- 2026-12-01

- generated_at: 2026-12-01T14:32:31Z（America/New_York 周二场 / Cyber Monday 次日）
- pass: tuesday-9am-ET-post-cyber-monday-no-BDC-post-researchy
- raw_material_count: 693（RSS 窗内去重 URL + 成功打开的官方/文章页；Typefully/Exa 跳过；Channel D 停用）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 14 · also: 14 · topics: 3 · drafts: 3

## 发布策略

今日是周二（America/New_York），Cyber Monday 次日，黑五周 11/19–11/30 已结束。市场快照抓取于约 2026-12-01T14:22:53.977Z（约早上 9:22 ET），其时美股字段均为 marketState=closed；NVDA 152.55（+1.3689%）/ SHOP 136.86（-3.4702%）/ TSLA 413.73（+3.4325%）/ GOOG 291.78（+7.0988%）应视为周一（11/30，Cyber Monday）收盘，不是周二开盘价（美股 9:30 ET 才开盘）。BTC 约 60564.1（24h +2.55%），Crypto F&G=10（Extreme fear，较昨日 9 回升 1），CNN F&G=30（fear），btcScore=22（恐慌），ETF 每日净流入约 -423500000，近 6 日均为净流出。今日选题 3 条：Search Console 现可看到 AI Overviews / AI Mode 的点击与 CTR、12/4 起新建 PMax 默认抽取落地页图片、Shopify Payments 可与现有第三方支付并行。不复用昨日三条脊柱（PMax Display 预算上限、供应商 CSV 改写、代码生成 SVG 海报），也不复用 11/29 商品页退货/送达与 AI 推荐增量。Google 官方博客里「return policy for online orders」搜索同比超过 5,000% 只进 must_reads，不再当选题脊柱。Google Ads 家族今日 1/2（PMax 图片抽取）；GSC 记为 platform_family: Google Search Console，不占 Ads 席位。Shopify 1/2。D4=0（Grok Bot changelog 仍为 1.3.0；11/30 更新页多为交互修补，没有新的卖家向配置脊柱）。Channel D 停用。Typefully/Exa 不可用，未改写 profile_recent.md。未自动发帖，也未通知 xhs / x / wechat。采集：109 个 RSS（57 ok / 52 err），窗内去重 URL 634 条，另成功打开约 59 个官方或文章页。The Batch、Anthropic News、Amazon Ads 博客、Shopify 主站、中文卖家源和 Reddit RSS 仍失败或 404，已改打开页面核对。

## 今日选题

### 1. Search Console 现已给出 AI Overviews 和 AI Mode 的点击与 CTR，先对照整体搜索，不要再用总点击去猜 AI 流量

- theme_slug: `gsc-ai-overviews-aimode-clicks-ctr-1201`
- admission: a+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 平台可改字段, 商家数字
- angle: 本轮已打开 Google 12/1 官方博客、Search Console 帮助页 answer/16984139，以及 SEJ、Digiday、SER 的报道。官方原文是：从今天起，全球站点可以看到来自 Search AI features（包括 AI Overviews 和 AI Mode）的 clicks 和 CTR，与 impressions 一并展示。Google 给出的两个数字：在每日都有这些 AI 功能展示的站点中，50% 来自这些功能的 CTR 高于整体 Search；这些功能带来的点击里，近三分之一会到达过去一年未从 Search 访问过的站点。30 分钟动作：1）打开 Search Console 的 generative AI performance report，看 clicks、impressions 和 CTR，不要再从标准 Performance 总点击里反推 AI 流量（SEJ 写明，此前这些点击是混在常规网页点击里的，没有单独的 search appearance 类型）。2）把这份 CTR 和整体 Search CTR 放在一起看，只把它当成对照，不要把官方「50% 站点更高」写成你自己的结果。3）Query groups 和 AI impression share 官方写的是未来数周推出；Insights 里如果还没有 Generative AI features 卡片，不要补造缺口。帮助页还写了图表按 property 汇总：同一次生成式结果里若出现你站点的两条链接，图表总展示计 1 次。英国 CMA 12/3 期限只作为 Digiday 的背景，不要写成 Google 博客原话。
- reasoning: 命中 Admission (a)(c)：30 分钟可在 Search Console 打开新的 generative AI 表现报告并对照 CTR，这是官方新提供的报告字段。platform_family: Google Search Console（不是 Google Ads，不占今日 Ads 1/2 席位）。未与昨日 theme_slug（PMax Display 预算、供应商 CSV、SVG 海报）冲突。官方博客与帮助页均已打开。宁缺毋滥。

### 2. 12 月 4 日起新建 PMax 会默认抽取落地页图片，即使账户层 Dynamic images 是关的；先在活动 Images 里决定要不要勾选

- theme_slug: `pmax-landing-page-image-extraction-default-dec4-1201`
- admission: a+c · heat: high · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 平台可改字段
- angle: 本轮已打开官方 Ads Developer Blog 和帮助页 answer/16189810、SEJ 11/30 的操作文。关键变化不是「PMax 会用落地页图片」本身，而是默认值：从 12/4 起，新创建的 PMax 在 API、界面和 Editor 里都会默认 OPTED_IN，即使账户层 Dynamic Image Extensions 是关闭的；以前未单独设置的新活动会继承账户层开关。已有活动保持当前配置。30 分钟动作：1）本周若要新建 PMax，在 Campaign settings 里打开 Images（在 text customization 下方），查看 Landing page images 勾选状态；不想让 Google AI 从落地页抽图，就取消勾选。2）不要以为只关掉账户层 Dynamic images 就够了——官方写明新的活动级默认值即使账户层关闭也会生效。3）走 API 的，在创建时把 GENERATE_IMAGE_EXTRACTION 设为 OPTED_OUT；更新已有活动的 asset_automation_settings 时要带上完整数组（这是替换不是合并），以免清掉 TEXT_ASSET_AUTOMATION 等其他项。4）帮助页还写：勾选即确认你拥有落地页图片的合法权利。这不是昨天 Display 预算上限的续写。
- reasoning: 命中 Admission (a)(c)：12/4 前可在新建或已有 PMax 上改 Landing page images / GENERATE_IMAGE_EXTRACTION，对应官方可改字段。platform_family: Google Ads（今日 1/2；GSC 点击不占 Ads 席位，100+ sold 徽章只进延伸阅读）。未复用昨日 PMax Display 渠道优先级脊柱。开发者博客与帮助页均已打开。

### 3. 可以在不关掉现有第三方支付的前提下加开 Shopify Payments：先算 1.25% 溢价和失败重试范围，再进 Settings > Payments

- theme_slug: `shopify-payments-alongside-third-party-retry-1201`
- admission: a+b+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段, 商家数字
- angle: 本轮已打开 11/30 Changelog 和官方帮助页。能力很具体：第三方支付仍是信用卡/借记卡主通道；Shopify Payments 补上对方没有的 Shop Pay、钱包和本地支付，并在符合条件的卡交易失败后自动重试。但这不是「免费多一条通道」。30 分钟动作：1）先核对资格：店铺在支持 Shopify Payments 的国家、已有 active direct third-party provider、已开两步验证；Plus 合同要支持 payment provider flexibility；multi-entity 不可用；同时只能并行一个直接第三方。2）看费用：走 Shopify Payments 的交易（含被挽回的卡交易）是标准 Shopify Payments 费率再加 1.25% 溢价；第三方自己处理的卡交易仍按你的套餐收第三方交易费。3）看边界：重试只针对信用卡/借记卡，钱包和本地支付不会经 Shopify Payments 重试；订阅续费默认走第三方，失败也不会按这套规则重试；Shopify Protect 只覆盖经 Shopify Payments 处理的交易。4）确认可接受后再到 Settings > Payments 验证并激活，不必先停用现有第三方。不要把这篇写成「所有店铺都该立刻开通」。
- reasoning: 命中 Admission (a)(b)(c)：30 分钟可在 Payments 里完成资格与费率核对并决定是否开通，且帮助页给出明确费率（标准费率 +1.25%）和可改设置。platform_family: Shopify（今日 1/2）。不是 11/24 agentic checkout 默认打开的续写，也不占用 Google 席位。Changelog 与帮助页均已打开。

## 今日必看

### 1. [Google：Search Console 现已向全球站点展示来自 AI Overviews 和 AI Mode 的点击与 CTR](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/)

- event_id: `gsc-generative-ai-clicks-ctr-1201` · Google Search 官方博客 · 2026-12-01T00:00:00Z · age_hours=14 · 🛒 AI 电商自动化
- 官方博客 12/1 写道：从今天起，全球站点可在 Search Console 中查看来自 Search AI features（包括 AI Overviews 和 AI Mode）的 clicks 与 CTR，与 impressions 一并展示。Google 称，在每日都能获得这些 AI 功能展示的站点中，50% 来自这些功能的 CTR 高于整体 Search CTR；来自 Search AI features 的点击里，近三分之一会到达过去一年未从 Search 访问过的站点。Query groups 与 AI impression share 将在未来数周推出。英国 CMA 要求 12/3 前提供点击透明度（Digiday 转述，官方博客未提及 CMA）。已打开官方博客与 Search Console 帮助页 answer/16984139。（官方博客未标具体钟点，published_at 按 12/1 00:00 UTC 近似）
- 补充：[Search Console 帮助页：generative AI performance report 的 clicks / impressions / CTR 口径与 pages、country、device 维度](https://support.google.com/webmasters/answer/16984139?hl=en)
- 补充：[Search Engine Journal 12/1：此前 AI 点击混在标准 Performance 报告里，没有单独的 search appearance 类型](https://www.searchenginejournal.com/google-search-console-ai-overviews-ai-mode-clicks/599547/)
- 补充：[Digiday：全球推开正赶在英国 CMA 12/3 期限之前；query groups 可看主题级展示份额](https://digiday.com/media/google-expands-ai-search-click-data-to-publishers-globally/)
- 补充：[Search Engine Roundtable 同步记录 GSC generative AI 点击、query groups 与 impression share](https://www.seroundtable.com/google-search-console-generative-ai-data-42650.html)

### 2. [Google Ads：12 月 4 日起新建 Performance Max 将默认开启落地页图片抽取，即使账户层 Dynamic images 是关闭的](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in)

- event_id: `pmax-image-extraction-default-on-dec4-1130` · Google Ads Developer Blog / Search Engine Journal · 2026-11-30T17:30:50Z · age_hours=21 · 🎨 创意广告
- SEJ 11/30 提醒、官方 Ads Developer Blog（10/21 发布，本轮已打开）写明：从 2026-12-04 起，新创建的 PMax 会在 API、界面和 Editor 中默认把 GENERATE_IMAGE_EXTRACTION 设为 OPTED_IN，即使账户层 Dynamic Image Extensions（isImageExtractionAdExtensionEnabled）是关的。此前未单独设置的新活动会继承账户层开关。已有 PMax 保持当前配置。广告主可按活动 opt out。帮助页 answer/16189810 给出界面路径：在 Campaign settings 的 Images 区块勾选或取消 Landing page images。
- 补充：[SEJ 11/30 对 12/4 默认开启的操作说明与 opt-out 提醒](https://www.searchenginejournal.com/google-pmax-image-extraction-default/599475/)
- 补充：[官方帮助：在活动设置 Images 中勾选或取消 Landing page images](https://support.google.com/google-ads/answer/16189810?hl=en)
- 补充：[关于 PMax 图片增强与落地页图片的说明](https://support.google.com/google-ads/answer/16144436?hl=en)

### 3. [Shopify：可在不关闭现有直接第三方支付的前提下加开 Shopify Payments，并自动重试部分失败卡交易](https://changelog.shopify.com/posts/add-shopify-payments-alongside-your-third-party-payment-provider)

- event_id: `shopify-payments-alongside-third-party-1130` · Shopify Changelog · 2026-11-30T16:00:00Z · age_hours=22 · 🛒 AI 电商自动化
- Shopify Changelog 11/30：符合条件的店铺可把 Shopify Payments 加在已有 direct third-party payment provider 旁边，不必先停用对方。第三方仍是信用卡/借记卡的主通道；Shopify Payments 可补上对方没有的 Shop Pay、数字钱包和本地支付方式，并在符合条件的卡交易失败后在后台重试。官方帮助页补充：需在支持 Shopify Payments 的国家、已配置直接第三方支付，并开启两步验证；Shopify Plus 合同要支持 payment provider flexibility；多主体（multi-entity）不可用。费用上，经 Shopify Payments 处理的交易（含成功挽回的卡交易）按标准 Shopify Payments 费率再加 1.25% 溢价；订阅续费失败不会走这套重试；Shopify Protect 只覆盖经 Shopify Payments 处理的交易。入口：Settings > Payments。
- 补充：[官方帮助：与第三方并行时的路由表、1.25% 溢价、订阅与 Protect 限制](https://help.shopify.com/manual/payments/shopify-payments/using-shopify-payments-with-a-third-party-provider)

### 4. [Google 购物趋势：黑五「return policy for online orders」搜索同比超过 5,000%，创下新高](https://blog.google/products-and-platforms/products/shopping/black-friday-trends-2026/)

- event_id: `google-bf-trends-return-policy-searches-5000-1130` · Google Shopping 官方博客 · 2026-11-30T19:00:00Z · age_hours=19 · 🛒 AI 电商自动化
- Google 购物博客 11/30（Courtney Rose, VP Retail）写明：与去年黑五相比，「doorbusters」搜索兴趣升 40%，「return policy for online orders」搜索上升超过 5,000% 并创下新高。PPC Land 同日转述，Gemini 里「is this a good deal?」类提示上升 190%，品牌是否「legit」上升 160%，same day pickup 搜索上升 110%。官方结论是把产品说明、退货政策和附近实时库存写清楚，才更容易被 AI 匹配到打算买的人。这是网一后的趋势回顾，不是新的平台开关；商品页退货信息已在 11/29 做过选题，今日只作必看。
- 补充：[PPC Land 对同一篇官方博客的数字拆解](https://ppc.land/google-return-policy-for-online-orders-searches-up-5-000-on-black-friday/)

### 5. [Modern Retail / Salesforce：零售商靠 BOPIS 护毛利；黑五全球线上销售 827 亿美元，店内自提订单同比 +11%](https://www.modernretail.co/operations/retailers-are-counting-on-bopis-to-save-their-holiday-margins/)

- event_id: `salesforce-bf-bopis-shipping-margins-1130` · Modern Retail · 2026-11-30T20:15:19Z · age_hours=18 · 🛒 AI 电商自动化
- Modern Retail 11/30 引用 Salesforce 黑五复盘：Caila Schwartz 称黑五全球线上销售 827 亿美元；为保护毛利，零售商收紧包邮、把人导向 BOPIS。Salesforce 数据显示黑五全球平均折扣 30%（同比 +3 个百分点），美国 33%（同比 +3 个百分点）；BOPIS 订单同比 +11%，包邮订单占比同比持平在 41%。UPS 对住宅地面包裹 10/25–1/16 加收 0.50 美元，11/22–12/26 最忙时段加收 0.75 美元。11 月第一周到网一，线上订单中店内自提的日占比约 15%–23%。文章给出的是履约与折扣结构，不是新的平台开关。
- 补充：[Salesforce 对 Cyber Week 的 AI 影响预测页（注意是预测口径，不是已公布的网一最终值）](https://www.salesforce.com/news/stories/cyber-week-ai-sales-2026/)

### 6. [Modern Retail：TikTok Shop 黑五周末出量，Medicube 当天 430 万美元；Studs 用库存尾货做 Live，避免主站全场打折](https://www.modernretail.co/marketing/tiktok-shop-shines-during-the-black-friday-weekend/)

- event_id: `tiktok-shop-bf-weekend-sales-1201` · Modern Retail · 2026-12-01T05:00:00Z · age_hours=9 · 🎨 创意广告
- Modern Retail 12/1：TikTok Shop 未公布平台总数字。Charm 的 Alex Nisenzon 称美国美妆个护领先；Medicube 仅黑五当天卖出 430 万美元，11/11–11/28 共 5180 万美元，约是服饰品牌 Comfrt 同期 1880 万美元的 2.8 倍。Shark Beauty 7 月开店，黑五已是美国店第四，当天 270 万美元。Studs 联合创始人 Anna Harman 说，把较旧的库存放到 TikTok Shop 和 Live，既接冲动购买，又避免主站和线下门店被全场折扣削毛利；11/13–11/30 相对前一个 18 天区间，TikTok Shop 增长 1,018%，订单超过 1,800、售出商品超过 2,800。这是案例与渠道策略，不是后台新开关。

### 7. [Search Engine Watch：Google 开始向已加入 Cart 的商品发送降价提醒，并标出降了多少](https://searchenginewatch.com/google-sends-price-drop-alerts-for-products-saved-in-cart/)

- event_id: `google-cart-price-drop-alerts-1201` · Search Engine Watch · 2026-12-01T13:51:27Z · age_hours=0 · 🛒 AI 电商自动化
- Search Engine Watch 12/1 观察到：Google 会向用户已保存在 Cart 里的商品发送降价提醒，并包含降价幅度。这是 Cart 体验的又一项通知，此前已有附近门店、30 天最低价标签和购物车提醒。文章是作者实测记录，不是商家后台新开关；对卖家的含义是 Cart 里的标价变动会被系统拿去提醒用户，价格和促销字段更需要前后一致。

### 8. [Search Engine Watch：Google 在 AI Mode 底部的 Shopping 广告测试商品描述](https://searchenginewatch.com/google-ai-mode-tests-descriptions-on-shopping-ads/)

- event_id: `google-ai-mode-shopping-ads-descriptions-1201` · Search Engine Watch · 2026-12-01T09:20:13Z · age_hours=5 · 🎨 创意广告
- Search Engine Watch 12/1：作者在 AI Mode 结果页底部的 Shopping 广告下看到了描述，此前这类广告没有额外描述。文中指出，常规搜索结果里已测试过 AI 生成的 Shopping 广告描述，现在类似测试出现在 AI Mode。这是测试观察，商家还没有被证明可以单独开关这一字段。

### 9. [Search Engine Roundtable：Google Ads 新增 Partners 机构/第三方合作伙伴核验说明，被标不合格有 30 天申诉期](https://www.seroundtable.com/google-ads-agency-and-third-party-partner-verification-requirement-42652.html)

- event_id: `google-ads-partners-agency-verification-1201` · Search Engine Roundtable · 2026-12-01T12:21:00Z · age_hours=2 · 🎨 创意广告
- Barry Schwartz 12/1 7:21 ET 报道：Google Ads 发布了名为 Agency and Third-party partner verification requirement 的文档，说明如何核验 Google Partners 成员确实是为外部客户管理广告账户的机构或第三方。若被标为不合格，有 30 天时间提交申诉（业务结构、客户管理服务、网站、经理账户 ID）。申诉被拒会失去 Partner 身份和权益，但现有 Google Ads 账户、广告活动和结算不受影响。这主要影响 Partners 项目成员，不是所有广告主的投放开关。本轮打开了 SER 报道；官方帮助页完整正文需在账户内对照。

### 10. [Anthropic 推迟下一代模型训练，Amodei 呼吁给前沿模型设能力门槛与“速度限制”](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/)

- event_id: `anthropic-delays-next-model-speed-limits-1130` · TechCrunch · 2026-11-30T15:59:45Z · age_hours=22 · 🤖 AI 前沿
- TechCrunch 11/30：Anthropic 推迟其下一代模型训练，Dario Amodei 发文呼吁立法，阻止在没有相应安全与安保改进的情况下训练或部署达到特定能力门槛的模型，并建议由合格政府机构实施强制阻断、风险评估和第三方测试，同时设置防止完全递归自我改进（RSI）的 speed limit。Ars Technica 同步报道推迟与“自我改进”担忧。这是实验室安全与政策信号，不是卖家工具更新。
- 补充：[Ars Technica：推迟训练以回应安全与自我改进担忧](https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/)

### 11. [AWS 首次把 Anthropic Claude 做到本地部署（on-premises）](https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/)

- event_id: `aws-claude-on-premises-1201` · TechCrunch · 2026-12-01T14:00:00Z · age_hours=0 · 🤖 AI 前沿
- TechCrunch 12/1：AWS 将首次让 Anthropic Claude 可以在客户本地环境运行，面向不能把数据送上公有云的机构。这是企业部署形态变化，不是电商后台开关；对受监管或数据不出域的团队更有意义。

### 12. [Anthropic：内部 Claude 帮助发现后量子密码标准里的理论捷径，但声明对现有系统无即时威胁](https://www.cnbc.com/2026/12/01/anthropic-ai-math-security-shortcut.html)

- event_id: `anthropic-claude-pqc-theoretical-shortcut-1201` · CNBC · 2026-12-01T13:24:03Z · age_hours=1 · 🤖 AI 前沿
- CNBC 12/1：Anthropic 称内部/未发布的 Claude 版本帮助发现一种理论量子算法，能更高效地求解两项美国后量子密码标准所依赖的数学问题。公司同时表示，这些发现对今天的计算机系统不构成即时威胁。MIT Technology Review 链接本轮 404，数字与判断以 CNBC 打开的正文为准。

### 13. [PPC Land 汇总网一信号：Adobe 统计美国黑五线上 131 亿美元；DataDome 称 AI agent 流量增长快过人访，Stripe 称当天是迄今最忙的 agent 购买日](https://ppc.land/brazil-flags-86-176-betting-sites-as-ai-agents-crowd-black-friday-checkouts/)

- event_id: `cyber-monday-recap-adobe-datadome-stripe-agents-1201` · PPC Land · 2026-12-01T06:34:06Z · age_hours=7 · 🤖 AI 前沿
- PPC Land 12/1 把假期第一批读数放在一起：Adweek 转述 Adobe，美国黑五线上花费 131 亿美元，同比 +11.1%，高于 129 亿美元的预测，高峰约在 10:00–14:00，Adobe 估计每分钟约 1400 万美元；数据覆盖超过 1 万亿次美国零售站点访问（与 11/28–11/30 已引用的 Adobe 终值同一事件，今日只保留这组对比，不升为选题）。DataDome 称，相对促销前，黑五 AI agent 访问增长 47%、人访增长 28%，对购物车和结账页的 agent 请求上升 77%，Meta 的 Muse 占零售 agent 流量 53%。文中还写 Stripe 首席经济学家称当天是迄今最忙的 agent 购买日。这些是第三方监测与支付公司口径，不是平台新字段。

### 14. [Google 把 Preferred Sources 与 Discover Follows 合并为 Favorites，并在更多搜索和 AI 功能里使用](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/)

- event_id: `google-favorites-replaces-preferred-sources-follows-1201` · Google Search 官方博客 · 2026-12-01T00:00:00Z · age_hours=14 · 🎨 创意广告
- 同一篇 12/1 官方博客：Preferred Sources 今年使用量增长超过 7 倍，用户点击这些站点的可能性高 2 倍；Google 现将 Search 里的 Preferred Sources 与 Discover 里的 Follows 合并为 Favorites，并表示会更容易在 AI Search features 里看到来自收藏站点的内容。Search profiles 向全球符合条件的创作者和出版方开放申领。SEJ 12/1 亦有产品合并报道。这是读者侧关注功能，不是商家必改字段，但对品牌在 AI 搜索里被熟客点开有影响。
- 补充：[SEJ：Preferred Sources 与 Discover Follows 合并为 Favorites](https://www.searchenginejournal.com/google-merges-preferred-sources-discover-follows-favorites/599557/)

## 延伸阅读

### 1. [Google 帮助页写明：Shopping 广告上的「100+ sold last 30 days」只统计 Google 广告归因的销量](https://support.google.com/google-ads/answer/18978095?hl=en)

- Google Ads 帮助 / PPC Land · 2026-11-29T17:28:41Z · age_hours=45 · 🎨 创意广告 · 延伸参考
- PPC Land 11/29 拆解官方 About purchase signal annotations 页（本轮已打开 answer/18978095）：标注「严格依赖 Google-attributed conversions」，「不反映 Google 广告渠道之外的销售」。要获得标注需通过 conversions with cart data 上报商品级销售，并达到未公布的隐私销量门槛；1,500 次 Google 归因销量可能显示为「1K+ sold last 30d」。EEA、英国和瑞士不提供该标注。官方文档被 SER 在 11/23 发现，今天只作延伸，不把旧文档写成新公告。

### 2. [Search Engine Watch：ChatGPT 继续测试赞助广告的新样式，包括无图版本](https://searchenginewatch.com/chatgpt-tests-new-designs-for-sponsored-ads/)

- Search Engine Watch · 2026-12-01T11:25:45Z · age_hours=3 · 🎨 创意广告 · 延伸参考
- 12/1 观察到赞助广告有时不再出图，此前常见样式是标题、描述、Learn more 按钮加图片。仍是测试记录，没有商家后台新控件。网一前后已多次覆盖 ChatGPT 广告试验，今日不占选题。

### 3. [Search Engine Watch：Google AI Mode 在继续搜索前会先让用户确认](https://searchenginewatch.com/google-ai-mode-asks-users-to-confirm-before-continuing-with-a-search/)

- Search Engine Watch · 2026-12-01T14:18:49Z · age_hours=0 · 🤖 AI 前沿 · 延伸参考
- 12/1 产品观察：AI Mode 会在继续一次搜索前要求用户确认。对卖家没有直接可改字段，只说明 AI Mode 会话被加了一层确认。

### 4. [Search Engine Watch：Bing AI Mode 的引用卡片开始链回 Bing 搜索结果](https://searchenginewatch.com/bing-ai-mode-citation-cards-now-link-back-to-bing-search-results/)

- Search Engine Watch · 2026-12-01T10:04:40Z · age_hours=4 · 🎨 创意广告 · 延伸参考
- 12/1 观察：citation cards 现在链回 Bing 搜索结果页。昨日刚写过 Bing AI Overviews 给自然商品加短标签，今日只作样式跟踪。

### 5. [Practical Ecommerce：2026 年 12 月 1 日电商工具盘点](https://www.practicalecommerce.com/new-ecommerce-tools-december-1-2026)

- Practical Ecommerce · 2026-12-01T13:37:06Z · age_hours=0 · 🛒 AI 电商自动化 · 延伸参考
- 常规的 New Ecommerce Tools 汇总，不是单一平台规则变更。按选题规则，工具目录不进今日 topics[]。

### 6. [Import AI 483：Google 自愈数据中心、自主电气工程，以及 AI 与科学方法](https://importai.substack.com/p/import-ai-483-googles-self-healing)

- Import AI · 2026-11-30T13:31:36Z · age_hours=25 · 🤖 AI 前沿 · 延伸参考
- 11/30 刊，昨日已进 must_reads，仍在 48 小时窗内，今日降为延伸，避免同一期通讯占第二次必看席位。

### 7. [Stratechery 11/30：Agentic Commerce 与购物车如何被构造（昨日已读）](https://stratechery.com/2026/agentic-commerce-and-cart-construction/)

- Stratechery · 2026-11-30T11:00:00Z · age_hours=27 · 🛒 AI 电商自动化 · 延伸参考
- 仍在窗内。昨日已作 must_read，今日不重复占必看，只保留延伸。

### 8. [Stratechery 12/1：Eero Enterprise、AI 软件范式，以及 AI 软件冲击的中间路线](https://stratechery.com/2026/eero-enterprise-the-ai-software-paradigm-the-middle-way-of-ai-software-disruption/)

- Stratechery · 2026-12-01T11:00:00Z · age_hours=3 · 🤖 AI 前沿 · 延伸参考
- 企业软件与 AI 替代路径的长文，和卖家当天可改字段关系弱，作延伸。

### 9. [TechCrunch：Amazon 将关闭印度 Kindle 电子书商店](https://techcrunch.com/2026/12/01/amazon-is-shutting-down-its-kindle-e-book-store-in-india/)

- TechCrunch · 2026-12-01T13:04:43Z · age_hours=1 · 🛒 AI 电商自动化 · 延伸参考
- 12/1 报道，属区域业务收缩，对大多数跨境卖家不是当天可执行的运营动作。

### 10. [Google：Search 服务历史新增模型训练控件，用户可选择是否让已保存媒体用于训练生成式模型](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)

- Google 官方博客 · 2026-11-30T15:00:00Z · age_hours=23 · 🤖 AI 前沿 · 延伸参考
- 官方博客 11/30。这是用户侧隐私开关，不是卖家广告账户设置。

### 11. [Digiday：The Trade Desk 推出 Open Measurement，想影响广告主把预算花在哪里](https://digiday.com/media-buying/the-trade-desk-debuts-open-measurement-hoping-it-will-move-the-needle-on-where-advertisers-spend-should-go/)

- Digiday · 2026-12-01T14:00:00Z · age_hours=0 · 🎨 创意广告 · 延伸参考
- 12/1 广告测量产品发布，对独立站卖家不是 30 分钟可改的平台字段，作测量生态跟踪。

### 12. [Hugging Face：2026 年秋季开源状态报告](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)

- Hugging Face Blog · 2026-11-30T22:15:02Z · age_hours=16 · 🤖 AI 前沿 · 延伸参考
- 11/30 博客，开源模型与平台生态盘点，和当天卖家动作距离较远。

### 13. [Modern Retail：Instagram Reels 和产品演示在创作者内容里靠前](https://www.modernretail.co/marketing/instagram-reels-and-product-demos-are-coming-out-ahead-in-creator-content/)

- Modern Retail · 2026-11-30T05:00:00Z · age_hours=33 · 🎨 创意广告 · 延伸参考
- 11/30 内容形态观察，可参考素材方向，但不是平台新开关。

### 14. [xAI / Grok Bot changelog：页面标注 Updated Nov 30，版本仍为 1.3.0，多为交互与会话修补](https://grok.com/product/bot/changelog)

- Grok Bot changelog · 2026-11-30T00:00:00Z · age_hours=38 · 🤖 AI 前沿 · 延伸参考（发布时间近似）
- 本轮打开 https://grok.com/product/bot/changelog（由 x.ai/changelog/bot 转到此）。仍是 1.3.0（Smarter Slack Bots, restock alerts, org controls），11/26 已做过 restock / Slack / 域名控制选题。11/30 页上多为按钮确认、Teams 未绑定用户也可获回复、任务页筛选等修补，没有新的卖家向配置脊柱，D4=0。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

Search Console now shows clicks and CTR from Search AI features, including AI Overviews and AI Mode.

Three checks this morning:
1. Open the generative AI performance report. Don't infer AI traffic from the regular Performance total — those clicks used to be mixed in.
2. Compare that CTR with overall Search CTR. Google says that among sites with daily impressions in these features, 50% see a higher CTR from the AI features than from Search overall.
3. Query groups and AI impression share are still rolling out. If the Insights card isn't there yet, don't invent the gap.

Official: https://blog.google/products-and-platforms/products/search/discovery-updates-insights/

- tags: 🛒 AI 电商自动化, 🎨 创意广告
- reasoning: 用本周有效 Hook「X 刚发布/更新了，对你意味着三件事」。主燃料是今日官方博客与 GSC 帮助页，动作是打开新报告而不是解读流量神话。与近期已发内容无 Typefully 对照（Phase 1 跳过）。

### 草稿 2 · 方法论 · hook: 大部分人用 X 的方式是错的

Most accounts will assume that if Dynamic images is off, new Performance Max campaigns won't pull photos from the landing page.

That stops being true on December 4.

Google will enable image extraction by default on newly created PMax campaigns — in the API, the UI, and Editor — even when the account-level Dynamic Image Extensions setting is off. Existing campaigns keep their current setting.

If you're creating a PMax this week: in Campaign settings, open the Images tile and uncheck Landing page images if you don't want that pull. In the API, set GENERATE_IMAGE_EXTRACTION to OPTED_OUT, and if you update asset_automation_settings, send the full array so you don't clear other automations.

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 用本周有效 Hook「大部分人用 X 的方式是错的」，直接打在「以为关掉账户层 Dynamic images 就够了」这个误判上。官方开发者博客与帮助页已打开。不是昨日 Display 预算杠杆的重复。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

You can now add Shopify Payments without first turning off your direct third-party card processor.

The third-party provider stays primary for credit and debit cards. Shopify Payments can add Shop Pay, wallets, and local methods the other provider doesn't support, and can retry eligible failed card charges.

Before you go to Settings > Payments: this is not a free extra rail. Transactions processed through Shopify Payments — including recovered cards — are billed at the standard Shopify Payments rate plus a 1.25% premium. Subscription renewals are not retried this way. Shopify Protect only covers payments that went through Shopify Payments. Some Plus contracts and all multi-entity stores are excluded.

- tags: 🛒 AI 电商自动化
- reasoning: 用本周有效 Hook「把 X 和 Y 连起来看」：保留现有卡组织与加开 Shop Pay/失败重试，必须和 1.25% 溢价、订阅与 Protect 边界一起看。Changelog 与官方帮助页已打开。

## 跨领域机会

- **AI 搜索点击 × 商品页退货信息**：Search Console 今天终于给出 AI Overviews / AI Mode 的点击和 CTR，而 Google 黑五趋势里「return policy for online orders」搜索同比超过 5,000%。可以把新的 AI 点击报告和商品页退货/送达信息对在一起看：AI 带来的访问如果在退货政策上流失，会同时出现在 GSC 的 AI CTR 和站点转化里。退货字段本身昨日已做过选题，今日只把新报告当作测量层，不再重复改字段题。
- **网一后失败支付 × Shopify 并行重试**：假期高峰刚过，卡交易失败会集中暴露。Shopify 现在允许在不替换现有第三方支付的前提下，用 Shopify Payments 重试符合条件的失败卡交易，但要先算标准费率加 1.25% 溢价，且订阅续费不在重试范围内。适合把它和运费/BOPIS 护毛利的假期复盘放在一起，而不是单独写成「开通即提升转化」。

## 本周表现摘要

- period: 2026-11-25 ~ 2026-12-01
- insights: Typefully 不可用，本周没有曝光学习。昨日三条选题（PMax Display 预算上限、供应商 CSV 改写、代码生成 SVG）均不复用。今日是网一次日，硬题落在 GSC 的 AI 搜索点击字段、12/4 PMax 落地页图片默认开启，以及 Shopify Payments 与第三方并行的费率边界。Google Ads 家族 1/2。D4=0。退货搜索暴涨与 100+ sold 徽章只作 must_reads / 延伸。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- covered_topics: 见 daily_data.json（含昨日 PMax Display 预算、供应商 CSV 与 SVG 海报选题，今日均不复用）

- published_this_week: Typefully MCP 不可用，已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- Google Search 官方博客 / Search Console 帮助中心（high）：12/1 官方博客和 answer/16984139 是今日 GSC AI 点击硬题的第一手来源
- Shopify Changelog + 官方帮助（high）：11/30 并行支付能力必须对照帮助页里的 1.25% 溢价和重试边界，不能只读 changelog 摘要
- Search Engine Journal（high）：12/1 GSC 点击与 11/30 PMax 12/4 默认抽取两篇都指向可打开的官方页

**demote**

- The Batch / Anthropic News / Amazon Ads 博客 RSS（medium）：今日仍 404，连续多日需改打开页面，RSS 作为 must_read 通道不可靠
- 雨果跨境 / AMZ123 / 亿邦动力 RSS（medium）：今日再次 404，中文卖家源未能提供窗内条目
- Reddit RSS（r/PPC、r/shopify 等）（medium）：持续失败或空窗，不能当窗内实测来源

**add**

- Search Console 帮助页 answer/16984139（Generative AI performance report）（high）：今日正式提供 AI 功能点击和 CTR，应作为常驻对照页
- Shopify 帮助：Using Shopify Payments with a third-party provider（high）：费率、路由和资格比 changelog 更完整
- Google Ads 帮助 answer/18978095（purchase signal annotations）（medium）：「100+ sold」口径只计广告归因，值得留在信息源建议里供日后开题

### topic_library

**archive**: （无）

**add**

- Search Console 生成式 AI 点击与 CTR（high）：12/1 官方上线可执行报告字段，后续还可接 query groups / impression share
- PMax 落地页图片抽取默认值（high）：12/4 默认开启会改变新建活动的素材来源，属于可改字段
- Shopify Payments 与第三方并行（high）：新的 Payments 设置加明确费率，适合作为结账转化选题留在库里


