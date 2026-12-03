# ContentOS Daily Briefing -- 2026-12-03

- generated_at: 2026-12-03T14:40:00Z（America/New_York 周四场）
- pass: thursday-9am-ET-no-BDC-post-researchy
- raw_material_count: 587（RSS 窗内去重 URL + 成功打开的官方/文章页；Typefully/Exa 跳过；Channel D 停用）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 11 · also: 12 · topics: 3 · drafts: 3

## 发布策略

今日是周四（America/New_York）。市场快照抓取于约 2026-12-03T14:12:24Z（约早上 9:12 ET），其时美股字段均为 marketState=closed；NVDA 151.72（-3.1595%）/ SHOP 142.56（+1.1925%）/ TSLA 424.59（+0.0306%）/ GOOG 288.49（-2.7343%）应视为周三（12/2）收盘，不是周四开盘价。BTC 约 53179.4（24h -10.74%），Crypto Fear & Greed=10（Extreme fear），CNN Fear & Greed=35（fear），btcScore=27.9（恐慌），ETF 每日净流入约 +1.902 亿（前几日为净流出）。VIX 20.31（+10.50%）。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。X search_news 四次调用成功但结果偏热搜噪音，未当作必看主源。中文卖家 RSS（雨果/亿邦/AMZ123/跨境眼）仍失败。PMax 落地页抽图默认将于明天 12/4 生效，仅作提醒、不复用 12/1 选题脊柱。未自动发帖，也未通知 xhs bot、x bot 或 wechat。

## 今日选题

### 1. Meta 给 Android 应用广告的价值优化加了 28 天窗口：先对照 7 天组，用同一套 MMP 的 28 天 ROAS 比，先不要切 iOS

- theme_slug: `meta-ads-android-28d-iap-value-optimization-1203`
- admission: a+b · heat: high · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- angle: 官方 Meta for Business 新闻 12/2：应用广告在做 in-app purchase 的价值优化（优化「最有价值的转化」而不是转化次数）时，现在可以按 28 天窗口来估购买价值，而不只是 7 天。面向所有符合条件的 Android 应用广告活动；7 天窗口仍保留；iOS 仍在测试，只写了 broader availability coming soon，没有日期。官方测试称 28 天窗口的 28-day ROAS 比 7 天窗口高逾 4.7%；文中还引 Playrix 称单次应用内购成本低 37.6%、应用内购次数多 60%，并写明结果不保证、会因广告主和设置而异。官方帖和 PPC Land 12/3 都没有给出 Ads Manager 菜单路径，帮助中心细则在官方帖的链出页，本轮未把字段标签写成已核对。30 分钟动作：1）只检查正在跑 Android 应用广告、且目标是价值优化的活动，不要把这条写成全店购物广告的更新。2）保留一条 7 天对照，不要一次切走全部预算。3）对照时用同一家 MMP 或内部报表的 28 天 ROAS，不要拿 7 天 ROAS 和 28 天 ROAS 直接比。4）若按官方「至少测四周」从今天起算，活动测试期到 12/30；PPC Land 另算：最后一天安装的 28 天回报要到 2027-01-27 才走完，官方没有说明这四周是否含等待期。5）iOS 先不要改。
- reasoning: 命中 Admission (a)(b)：30 分钟可在仍跑 Android 应用价值优化的活动上，把 28 天窗口当作可选项做对照，并用同一口径的 28 天 ROAS 看官方给出的 4.7% 测试差；这是优化窗口从 7 天扩到 28 天的可改设置。platform_family: Meta（今日 1/2）。未复用昨日 Auto-detected purchases / Messaging Purchase Source 脊柱。官方新闻页与 PPC Land 12/3 均已打开；不编造 Ads Manager 路径。宁缺毋滥。

### 2. Shopify marketUpdate 现在会执行 enabled: false：条件市场可能被改成 DRAFT，先把调用改成 status: DRAFT 并处理 userErrors

- theme_slug: `shopify-marketupdate-enabled-false-drafts-condition-markets-1203`
- admission: a+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- angle: Shopify 开发者 Changelog 12/2，标记为 Breaking API Change / Action required。Admin GraphQL 的 marketUpdate 对使用 conditions 的市场，在只传 enabled: false、不传 status 时，现在会把状态设为 DRAFT。以前这个输入会被静默忽略。enabled 仍被标为弃用，官方建议改用 status。这会作用在所有受支持的 Admin GraphQL 版本（含 unstable）。以前「成功但没改状态」的调用，现在可能把市场改成 DRAFT，或返回已有的校验错误：MUST_HAVE_AT_LEAST_ONE_ACTIVE_REGION_MARKET（商店会没有活跃的区域市场）、SUBDIVISION_MARKET_REQUIRES_COUNTRY_COVERAGE。校验失败时，这次调用里的其他字段也不会被保存。30 分钟动作：1）在自定义应用或脚本里搜索 marketUpdate 且带 enabled: false、没有 status 的调用，尤其是条件市场，或一次更新会把市场改成条件市场的调用。2）若本意是草稿化，把 input: { enabled: false } 改成 input: { status: DRAFT }。3）若本意不是草稿化，删掉 enabled: false，不要再指望它被忽略。4）先看 userErrors 再当成成功；草稿化成功后，核对返回的 market.status 是否为 DRAFT。只用 status、不用 enabled 的调用不受影响。这不是昨天的德法自提点开关。
- reasoning: 命中 Admission (a)(c)：30 分钟可审查 marketUpdate 调用并改用 status: DRAFT，否则可能把条件市场草稿化或触发校验；这是官方可改字段从被忽略变成会改状态。platform_family: Shopify（今日 1/2）。未复用昨日 DHL/Chronopost 自提点脊柱。官方 Changelog 已打开。宁缺毋滥。

### 3. 12/7 起 Storefront API 的 cart.deliveryGroups 会包含自提：先用同时有配送和自提的购物车测一遍，不要再假设只有一个配送组

- theme_slug: `shopify-storefront-cart-delivery-groups-pickup-dec7-1203`
- admission: a+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- angle: Shopify 开发者 Changelog 12/2，标记为 Action required。从 2026-12-07 起，所有 Storefront API 版本的购物车都可以返回不止一个 delivery group，并包含自提组。以前 cart.deliveryGroups 只返回配送组；买家在结算里选择自提、或同一订单里部分发货部分自提，回到购物车时看不到这次选择。官方说这是为了让结算里改过的配送选择能回到购物车。分批放量，预计 12 月中旬覆盖所有商店，不只 2027-01 版本。若应用会查询 cart.deliveryGroups、调用 cartSelectedDeliveryOptionsUpdate，或在折扣 Function / Cart and Checkout Validation Function 里读取 deliveryGroups，就需要测。只读 Cart.lines、不读 deliveryGroups 的店面不受影响。官方警告：若集成仍假设只有一个配送组，买家从结算返回时，可能把自提点显示成配送选项、地址变更失败，或丢掉已选的配送方式。30 分钟动作：1）先确认你的自定义店面或应用是否读取 deliveryGroups。不读就停，不必改。2）在同时提供配送和自提的商店里，用「部分发货、部分自提」的购物车走一遍结算再返回购物车。3）检查渲染和 cartSelectedDeliveryOptionsUpdate，不要把自提组当成配送组。4）12/7 前做完测试；放量会持续到 12 月中旬。这不是昨天 Settings 里德国 DHL / 法国 Chronopost 自提点的开关题。
- reasoning: 命中 Admission (a)(c)：12/7 前可在同时有配送和自提的购物车上检查 cart.deliveryGroups 是否按多组（含自提）处理，避免把自提渲染成配送。platform_family: Shopify（今日 2/2）。与昨日商户后台德法自提点是不同由头（Storefront API / 12/7 生效 vs Settings 开关），reasoning 写明区分。官方 Changelog 已打开。宁缺毋滥。

## 今日必看

### 1. [Meta：Android 应用广告的价值优化可改用 28 天窗口，官方测试称 28-day ROAS 高逾 4.7%；iOS 仍在测试](https://business.meta.com/news/28d-app-value-optimzation/)

- event_id: `meta-ads-android-28d-iap-value-optimization-1202` · Meta for Business · 2026-12-02T15:00:24Z · age_hours=24 · 🎨 创意广告
- Meta for Business 12/2：做应用内购买价值优化的广告主，现在可在 7 天之外选择 28 天窗口，让系统把第一周之后的花费也计入「最有价值的转化」。适用于所有符合条件的 Android 应用广告活动；7 天选项保留；iOS 仍在测试。官方 Android 测试称 28 天窗口的 28-day ROAS 比 7 天高逾 4.7%；并引 Playrix 称单次应用内购成本低 37.6%、购买次数多 60%。官方写明结果不保证。帖文本身没有 Ads Manager 路径。
- 补充：[PPC Land 12/3：帮助中心有资格与测试细则，但官方新闻未列出菜单名；并计算四周测试的 28 天回报可能要到 2027-01-27 才走完](https://ppc.land/meta-lets-android-app-ads-chase-four-weeks-of-in-app-spending-not-one/)

### 2. [Shopify：marketUpdate 对条件市场执行 enabled: false，可能把市场改成 DRAFT 或返回校验错误](https://shopify.dev/changelog/posts/marketupdate-now-honours-enabled-false-for-condition-backed-markets)

- event_id: `shopify-marketupdate-enabled-false-condition-markets-1202` · Shopify Dev Changelog · 2026-12-02T19:40:00Z · age_hours=19 · 🛒 AI 电商自动化
- Shopify 开发者 Changelog 12/2（Breaking / Action required）：对使用 conditions 的市场，marketUpdate 在只传 enabled: false、不传 status 时，会把状态设为 DRAFT；以前会被静默忽略。建议改用 status: DRAFT。可能返回 MUST_HAVE_AT_LEAST_ONE_ACTIVE_REGION_MARKET 或 SUBDIVISION_MARKET_REQUIRES_COUNTRY_COVERAGE；校验失败时该次调用的其他字段也不保存。适用于所有受支持的 Admin GraphQL 版本。

### 3. [Shopify：12/7 起 Storefront API 的 cart.deliveryGroups 可返回自提组及多个配送组](https://shopify.dev/changelog/posts/cart-delivery-groups-can-include-a-pickup-group)

- event_id: `shopify-storefront-cart-delivery-groups-pickup-dec7-1202` · Shopify Dev Changelog · 2026-12-02T17:00:00Z · age_hours=22 · 🛒 AI 电商自动化
- Shopify 开发者 Changelog 12/2（Action required）：从 12/7 起，所有 Storefront API 版本的 cart.deliveryGroups 都可以返回多个组，并包含自提，以便结算里的配送/自提选择回到购物车。分批放量，预计 12 月中旬覆盖所有商店。查询 deliveryGroups、调用 cartSelectedDeliveryOptionsUpdate，或在相关 Function 里读取该字段的应用需要测试；只读 Cart.lines 的不受影响。若不改仍假设单配送组，可能把自提显示成配送、地址变更失败或丢掉已选方式。

### 4. [Shopify：德国可用 DHL Paket / Kleinpaket 自提点，法国境内订单可用 Chronopost Relais Pickup](https://changelog.shopify.com/posts/offer-dhl-and-chronopost-pickup-points-in-germany-and-france)

- event_id: `shopify-dhl-chronopost-pickup-points-de-fr-1201` · Shopify Changelog · 2026-12-01T15:00:00Z · age_hours=48 · 🛒 AI 电商自动化
- Shopify Changelog 12/1：DHL 可作为德国全境自提点服务商，覆盖 DHL Paket 和 DHL Kleinpaket；Chronopost 可在法国境内把订单送到 Relais Pickup。需要在相应国家有 fulfillment location。打开路径仍是 Settings > Shipping and delivery > Pickup points。昨日已作选题，今日仍在 48 小时窗内，仅保留必看、不再作选题脊柱。

### 5. [Google Ads：12/16 起允许向巴西投放加密交易所与软件钱包广告，须有巴西央行授权并完成 Google 认证](https://ppc.land/google-opens-brazil-to-crypto-exchange-ads-on-december-16/)

- event_id: `google-ads-brazil-crypto-exchange-ads-dec16-1203` · PPC Land · 2026-12-03T07:56:33Z · age_hours=7 · 🎨 创意广告
- PPC Land 12/3 引 Google 广告政策帮助中心通知「Updates to Cryptocurrencies and related products policy (December 2026)」：2026-12-16 起，向巴西投放加密交易所和软件钱包广告，广告主须获巴西央行（Banco Central do Brasil）虚拟资产服务授权，并遵守其他当地法律，且须通过 Google 认证。同一通知允许硬件钱包广告进入巴西，PPC Land 写硬件钱包不要求点名牌照，但仍要 Google 认证。政策正文仍写：目标地点不在名单上则不能投这类产品。本轮打开了政策页，未在帮助中心单独解析到带钟点的通知页。
- 补充：[Google 广告政策：Cryptocurrencies and related products 现行页](https://support.google.com/adspolicy/answer/14009787?hl=en)

### 6. [PPC Land：称自 2027-02-01 起，已关联的 Analytics 会把欧洲经济区、英国和瑞士访客的加密 IP 传给 Google Ads](https://ppc.land/google-ads-gets-european-visitor-ip-addresses-from-analytics-in-2027/)

- event_id: `google-analytics-eea-uk-ch-ip-to-ads-feb2027-1203` · PPC Land · 2026-12-03T07:15:45Z · age_hours=7 · 🎨 创意广告
- PPC Land 12/3 根据Google发给站点所有者的邮件写道：从 2027-02-01 起，只要 Analytics 媒体资源已关联 Google Ads 账户，Ads 可以使用 Analytics 收集的欧洲经济区、英国和瑞士访客 IP（文中称加密 IP）。以前这些 IP 主要用于判断地理位置后丢弃。邮件指向《EU User Consent Policy》FAQ 和 Google 如何在广告中使用信息的说明页；PPC Land 写明这两个页面都没有点名 2 月 1 日，日期来自这封邮件。同意与披露责任仍在网站或应用所有者。本轮未打开原始邮件，把生效日视为二手转述。

### 7. [Search Engine Watch：Google 在赞助广告上测试 “Ad created and edited with AI” 标签](https://searchenginewatch.com/google-tests-ad-created-and-edited-with-ai-labels-on-sponsored-ads/)

- event_id: `google-ads-created-edited-with-ai-label-test-1202` · Search Engine Watch · 2026-12-02T13:44:25Z · age_hours=25 · 🎨 创意广告
- Search Engine Watch 12/2：有报告称 Google 在赞助广告上测试 “Ad created and edited with AI” 标签。这是测试观察，不是已对所有广告主开关的政策。不要写成今天必须改创意或必须加披露字段；先看自己账户里是否出现该标签，并对照官方广告披露要求，等待正式说明。

### 8. [Adweek：Instacart 在 AI 助手 Clementine 里开放广告](https://www.adweek.com/commerce/instacart-opens-up-ads-in-ai-assistant-clementine/)

- event_id: `instacart-clementine-ai-assistant-ads-1203` · Adweek · 2026-12-03T09:00:00Z · age_hours=6 · 🎨 创意广告
- Adweek 12/3：Instacart 开始在其 AI 助手 Clementine 中开放广告。这是零售媒体进入对话式购物界面的信号，不是 Google/Meta/Amazon 后台里可改的通用开关。适合作为「广告出现在 AI 助手里」的观察，不要写成所有卖家今天有新投放入口。
- 补充：[Search Engine Watch 12/2：另有观察称 Google AI Mode 出现带网站引用卡片的赞助广告（测试/报告，非官方开关说明）](https://searchenginewatch.com/google-ai-mode-shows-sponsored-ads-with-website-citation-cards/)

### 9. [PPC Land：Nest 客户黑五期间 Google 广告花费在点击量相当的情况下高出 55%](https://ppc.land/same-clicks-55-more-money-googles-black-friday-bill-at-nests-clients/)

- event_id: `nest-google-ads-black-friday-cpc-up-55pct-same-clicks-1201` · PPC Land · 2026-12-01T20:23:03Z · age_hours=42 · 🎨 创意广告
- PPC Land 12/1：代理商 Nest 称其客户在黑五期间的 Google 广告账单，在点击量大致相当的情况下高出 55%。这是单一代理商客户样本，不是平台官方价格指数，也不能外推到所有类目。可作为假日 CPC 成本结构的参考，应用自己账户的点击、花费和转化对账，而不是按这个比例改预算。

### 10. [Search Engine Watch：Bing 测试在搜索结果页为 Local Business Ads 安排新位置](https://searchenginewatch.com/bing-tests-new-placement-for-local-business-ads/)

- event_id: `bing-local-business-ads-serp-placement-test-1203` · Search Engine Watch · 2026-12-03T13:42:37Z · age_hours=1 · 🎨 创意广告
- Search Engine Watch 12/3：Bing 在搜索结果页测试 Local Business Ads 的新位置。这是测试观察，没有官方生效日或广告主必须改的字段。本地商家或走 Microsoft Advertising 的广告主可以留意自己查询里的展示位置，但还不必改出价或广告组结构。
- 补充：[同一来源：Bing 把 AI Mode 标签测放到搜索结果第一位（测试，非开关说明）](https://searchenginewatch.com/bing-moves-ai-mode-tab-to-the-first-position-in-search/)

### 11. [TechCrunch：Amazon 发布开源权重模型 Ergo，强调保护企业「exhaust」](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

- event_id: `amazon-ergo-open-weight-model-1201` · TechCrunch · 2026-12-01T17:45:00Z · age_hours=45 · 🤖 AI 前沿
- TechCrunch 12/1：Amazon 发布其首个开源权重模型 Ergo，报道强调为企业侧数据与「exhaust」提供可自托管/可在 Bedrock 使用的选项。昨日简报已用 AWS What’s New 作过必看（标价等细节以官方页为准）。今日仍在 48 小时窗内，仅保留一条，不升为选题。融资或模型发布本身不做选题脊柱。
- 补充：[AWS What’s New：Amazon Ergo 在 Bedrock 上线（昨日已引用）](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)

## 延伸阅读

### 1. [Google Search Central：How to be heard within the AI search conversation（官方 12/1，与昨日 GSC AI 点击报告为同一天配套文）](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation)

- Google Search Central Blog · 2026-12-01T00:00:00Z · age_hours=63 · 🤖 AI 前沿 · 延伸参考；官方日期 12/1，已出 must_reads 窗；与昨日 GSC 报告配套
- 官方博文日期为 Tuesday, December 1, 2026，按 00:00 UTC 计算已出 48 小时窗，故只放延伸阅读。Danny Sullivan 给出在 AI Overviews / AI Mode 里被听到的建议：用 Search Console 新报告找缺口并写有独特经验的内容；补高质量图视频以承接多模态搜索；把 TikTok / Instagram / X / YouTube 账号链到 Search Console 的 platform properties（文称即日起这些平台在生成式 AI 功能里也有报告）；参与论坛和真实讨论，并写明未披露的付费好评是 Not authentic；以及把 Preferred Sources 与 Discover Follows 合并为 Favorites。SEJ 与 PPC Land 12/3 对此做了报道。昨日选题脊柱是 GSC AI 点击与 CTR，今日不复用。

### 2. [SEJ：Google 更新了面向生成式 AI 搜索的可执行建议（报道上述 12/1 官方文）](https://www.searchenginejournal.com/google-updates-guidance-on-ai-seo-with-more-actionable-advice/600030/)

- Search Engine Journal · 2026-12-03T10:18:34Z · age_hours=4 · 🤖 AI 前沿 · 延伸参考
- Search Engine Journal 12/3 报道 Google 更新了生成式 AI 搜索的优化建议，并提到新鲜度和准确性等补充。主事件仍是 12/1 官方博文，本文只作当日报道入口。

### 3. [Grok Bot 1.6.0（12/1，含 1.5.0）：Gmail 触发读不到邮件时会要求重连或改成 watch/日程](https://grok.com/product/bot/changelog)

- Grok Bot changelog · 2026-12-01T00:00:00Z · age_hours=63 · 🤖 AI 前沿 · 延伸参考；已出 48h 窗
- 官方 changelog 现为 1.6.0（Dec 1，Includes 1.5.0）。昨日已作 must_reads。按 Dec 1 00:00 UTC 计算今日已出 48 小时窗，改放延伸阅读。页面标注 Updated Dec 2，但最新版本日期仍是 Dec 1，没有 12/2 或 12/3 的新版本，故今日 D4=0。

### 4. [PPC Land：Amazon 英国和德国「房地产」政策把年龄、性别、婚姻和亲子状态写进单套住房广告的人口定向条目（主要是措辞，11/15 已含限制）](https://ppc.land/amazon-names-4-traits-uk-and-german-home-listing-ads-cannot-target/)

- PPC Land · 2026-12-02T21:11:42Z · age_hours=17 · 🎨 创意广告 · 延伸参考；官方页本轮未打开
- PPC Land 12/2：英国和德国版 Real estate 政策页，把 age / gender / marital status / parental status 写进「单个住房机会」的人口信号条目，并指向定向要求与国家规则。PPC Land 认为覆盖范围与 11/15 版相比更像措辞调整：英国和欧盟（含德国）当时已关闭此类住房广告的人口定向和邮编定向。英国帮助页 ID 为 GYZ3NZ7PXJCZXSPT。本轮官方帮助页 404/未打开，细节以 PPC Land 摘录为准。不做选题（不是新的可改开关）。

### 5. [PMax 12/4 新建活动将默认抽取落地页图片：12/1 已作选题，现仅作截止提醒](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in)

- Google Ads Developer Blog · 2026-11-30T17:30:50Z · age_hours=69 · 🎨 创意广告 · 延伸参考；截止提醒，不复用 12/1 选题脊柱
- 官方说明是 12/4 起新建 Performance Max 活动将默认抽取落地页图片。12/1 已作选题，今日不复用脊柱，只提醒明天生效。

### 6. [本周起 Demand Gen 的 Display 控制改到广告组：昨日已作选题，现作延续参考](https://cmemedia.com/digital-marketing-changes-december-2026/)

- CMe Media · 2026-12-01T00:00:00Z · age_hours=63 · 🎨 创意广告 · 延伸参考；昨日选题，已出 must_reads 窗
- 官方开发者博客写于 11/9，CMe Media 记为 week of December 1 生效。昨日已作选题。按 12/1 00:00 UTC 计已出 must_reads 窗，今日只保留延伸。

### 7. [Shopify Dev：allowed_sources 现支持安全 WebSocket（wss）来源](https://shopify.dev/changelog/posts/allowed_sources-now-accepts-wss-origins-for-websockets)

- Shopify Dev Changelog · 2026-12-03T13:00:00Z · age_hours=2 · 🛒 AI 电商自动化 · 延伸参考
- 12/3 开发者 Changelog：allowed_sources 可接受 wss 来源。偏应用配置，缺少普通商家 30 分钟运营动作，不进选题。

### 8. [OpenAI：发布 The demand for frontier intelligence，并扩大与 Salesforce 的合作](https://openai.com/index/the-demand-for-frontier-intelligence)

- OpenAI News · 2026-12-02T20:00:00Z · age_hours=19 · 🤖 AI 前沿 · 延伸参考
- OpenAI 12/2 发布关于前沿模型需求的文章，并宣布扩大与 Salesforce 的合作，把 Salesforce 工作流带进 ChatGPT 和 dots。属行业动向，没有卖家后台可改字段，不进选题。

### 9. [Cloudflare：Project Quantum Leap，计划 2027 年完成全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/)

- Cloudflare Blog · 2026-12-03T12:13:29Z · age_hours=2 · 🤖 AI 前沿 · 延伸参考
- Cloudflare 12/3 宣布 Project Quantum Leap，目标在 2027 年全面转向后量子加密。与 OpenAI 等 12/2 后量子联合声明是同一大主题的不同主体，作趋势跟踪，不进选题。

### 10. [PPC Land：Apple iOS 27.3 beta 据称不再展示 Safari 拦截了哪家广告技术公司](https://ppc.land/apples-ios-27-3-beta-hides-which-ad-tech-firms-safari-blocks-report-says/)

- PPC Land · 2026-12-03T07:45:48Z · age_hours=7 · 🎨 创意广告 · 延伸参考
- PPC Land 12/3 报道 iOS 27.3 beta 隐藏 Safari 所拦截的广告技术公司名单。这是系统界面变化的转述，不是卖家今天可改的广告开关。

### 11. [PPC Land：Walmart 购物者数据经 TripleLift 用于直播体育广告](https://ppc.land/walmarts-shopper-data-gets-a-ticket-to-live-sports-via-triplelift/)

- PPC Land · 2026-12-03T07:42:33Z · age_hours=7 · 🎨 创意广告 · 延伸参考
- PPC Land 12/3：Walmart 购物者数据通过 TripleLift 进入直播体育广告。零售媒体动向，对大多数第三方卖家没有可改字段，仅作观察。

### 12. [Search Engine Journal：回顾所谓 Panda 风格更新，Google 称之为 November Core Update](https://www.searchenginejournal.com/the-panda-style-update-happened-google-called-it-the-november-core-update/599767/)

- Search Engine Journal · 2026-12-03T13:00:26Z · age_hours=2 · 🤖 AI 前沿 · 延伸参考
- SEJ 12/3 对 11 月核心更新做回顾性分析。不是新的生效公告，也没有 30 分钟可改字段，仅作背景。

## 推文草稿

### 草稿 1 · 工具分享 · hook: X 刚发布/更新了，对你意味着三件事

Meta just added a 28-day window for in-app purchase value optimization on eligible Android app campaigns.

Three things to do in the next 30 minutes:
1) Only check Android app campaigns that already optimize for value (most valuable conversions), not your regular shop ads.
2) Keep a 7-day campaign as the control. Meta is leaving that window in place.
3) Compare both with 28-day ROAS from the same MMP or internal report. Do not judge a 28-day campaign by 7-day ROAS.

Meta's own Android test said the 28-day window delivered over 4.7% higher 28-day ROAS than the 7-day window. Playrix is quoted with a 37.6% lower cost per in-app purchase and 60% more in-app purchases; Meta says results are not guaranteed.

iOS is still in testing, with no date. The official post does not list an Ads Manager menu path.

Source: https://business.meta.com/news/28d-app-value-optimzation/

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 用了本周有效 Hook「X 刚发布/更新了，对你意味着三件事」。只写官方已核对的窗口、平台和数字，不编造 Ads Manager 路径，并分开 iOS。与昨日私信 Auto-detected purchases 区分。

### 草稿 2 · 工具分享 · hook: X 刚发布/更新了，对你意味着三件事

Shopify flagged an action-required Storefront API change for December 7: cart.deliveryGroups can return more than one group, including pickup.

If your custom storefront or app reads deliveryGroups, calls cartSelectedDeliveryOptionsUpdate, or has a discount / checkout validation function on that field, test a cart that ships some items and picks up others before the 7th.

If you only read Cart.lines, you are not affected.

Shopify's warning is specific: integrations that still assume a single shipping group can show pickup locations as shipping options, fail address updates, or drop the buyer's delivery choice when they return from checkout. The rollout is gradual and expected to reach all stores by mid-December, on every Storefront API version, not only 2027-01.

This is not the Germany DHL / France Chronopost pickup-point switch in Settings.

Source: https://shopify.dev/changelog/posts/cart-delivery-groups-can-include-a-pickup-group

- tags: 🛒 AI 电商自动化
- reasoning: 把 12/7 截止日期和官方失败形态写成 30 分钟测试清单，并与昨日商户后台自提点题区分。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

This morning's market snapshot (about 9:12am ET, stocks still closed) is a Wednesday close, not a Thursday open: BTC around 53,179 (24h -10.74%), Crypto Fear & Greed 10, CNN Fear & Greed 35, VIX 20.31 (+10.5%), NVDA 151.72 (-3.16%). ETF daily flow flipped to about +$190.2M after several outflow days. btcScore 27.9, labeled 恐慌.

That is not a reason to skip the operational checks today, and it is not investment advice.

If you run Android app value campaigns, the new Meta 28-day window should be judged on 28-day ROAS from your own MMP, not on overnight BTC moves. If you have a custom Shopify cart that reads deliveryGroups, the December 7 pickup-group change still lands regardless of the tape.

Do not retarget budgets off a fear index. Compare the actual account numbers first.

- tags: 🛒 AI 电商自动化, 🎨 创意广告
- reasoning: 加密×美股草稿引用了 market_snapshot 的 BTC 价格与 24h 涨跌、Crypto/CNN F&G、ETF 当日净流入、VIX 与 NVDA 收盘（抓取时 marketState=closed，已标明是周三收盘）。把宏观情绪和今日两条可执行检查分开，不做投资建议。

## 跨领域机会

- **AI 助手里的广告位 × 独立站投放**：Instacart 在 Clementine 里开放广告，同时有报告称 Google AI Mode 出现带网站引用卡片的赞助广告。这是「广告进入对话式界面」的交叉信号，但今天都还不是普通卖家后台里可打开的通用开关，只进观察，不占选题。
- **Shopify 自提商户开关 × Storefront 购物车 API**：昨日是 Settings 里德国 DHL / 法国 Chronopost 自提点；今日是 12/7 起 cart.deliveryGroups 会返回自提组。用自定义购物车、又刚打开自提的商家，需要两边一起看，否则结算选择回到购物车时会对不上。

## 本周表现摘要

- period: 2026-11-27 ~ 2026-12-03
- insights: Typefully 不可用，本周没有曝光学习。昨日三条选题（Shopify 德法自提点、Demand Gen Display 广告组控制、Meta 私信 Auto-detected purchases）均不复用。今日硬题落在 Meta Android 应用广告 28 天价值优化窗口、Shopify marketUpdate 对 enabled: false 的破坏性修复，以及 12/7 生效的 Storefront cart.deliveryGroups 自提组。Shopify 家族 2/2，Meta 1/2。D4=0（Grok Bot 1.6.0 已出 48h 窗，且昨日已作 must_reads）。Google 12/1「如何出现在 AI 搜索对话里」与巴西加密广告、Analytics IP 2027 只作必看或延伸。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- covered_topics: 见 daily_data.json（含昨日德法自提点、Demand Gen Display 与 Meta 私信自动检测选题，今日均不复用）

- published_this_week: Typefully MCP 不可用，已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- Meta for Business（high）：12/2 官方 28 天价值优化窗口直接成为过 Admission 的选题，数字和平台边界写得清楚
- Shopify Dev Changelog（high）：今日两条 Shopify 硬题都来自带 Action required 的官方开发者条目，路径和失败形态完整
- PPC Land（medium）：巴西加密广告 12/16 与 Analytics IP 2027 都靠它回链官方政策或标明「邮件有、政策页无日期」

**demote**

- 中文卖家 RSS（雨果/亿邦/AMZ123/跨境眼）（medium）：连续多日 RSS 404，今日仍 0 条窗内中文卖家源
- xAI Blog RSS（medium）：changelog 页面可用，但 x.ai/blog/rss.xml 仍 404，不能当采集主源

**add**

- Grok Bot changelog（grok.com/product/bot/changelog）（high）：官方版本记录已迁到此页，RSS 仍无；应继续用页面抓取而不是失效的 x.ai/blog feed

### topic_library

**archive**: （无）

**add**

- 应用广告价值优化的 28 天窗口与 MMP 28 天 ROAS 对账（medium）：Meta 已在 Android 上给出官方窗口和测试差，卖家需要把平台优化窗和报表窗分开看
- 自定义购物车对配送组+自提组的兼容（medium）：Shopify 12/7 起 deliveryGroups 可返回自提，是头部门店的明确截止测试项


