# ContentOS Daily Briefing -- 2026-12-06

- generated_at: 2026-12-06T14:27:49Z（America/New_York 周日场）
- pass: sunday-9am-ET-no-BDC-post-researchy
- raw_material_count: 410（RSS 48h 窗内条目 314 + X 公开搜索/新闻读到的 54 条 + 成功打开的官方/文章页 42；Typefully/Exa 跳过；Channel D 停用）
- channel_d: disabled_by_alex_2026-11-03 · D4=1
- must_reads: 19 · also: 18 · topics: 5 · drafts: 3

## 发布策略

今日是周日（America/New_York），周末流量偏低，适合发方法论/清单类而非突发新闻。市场快照抓取于 2026-12-06T14:19:33.721Z（约早上 9:19 ET），美股字段 marketState=closed，仍为周五（12/4）收盘：NVDA 138.81（-7.81%）/ SHOP 141.67（+0.53%）/ GOOG 281.75（-2.08%）/ TSLA 410.65（-3.32%）；S&P 500 7297.07（-1.47%），VIX 21.67（+17.39%）。BTC 约 45943（24h +5.79%），Crypto Fear & Greed=2（Extreme fear，前值 3），CNN Fear & Greed=40（fear），btcScore=12.5（极度恐慌），ETF 每日净流入约 -5.357 亿美元。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。已按 event_id 去重：Exact/Phrase 进 AI 版位、EEA 比价轮播、AI Mode 购物广告描述测试等昨日及更早已收录事件今日不再进必看；TikTok 黑五 84% 与 12/1 事件相近，放延伸阅读。中文卖家 RSS（雨果/亿邦/AMZ123）仍无可用条目。Grok Bot changelog 最新仍为 1.7.0（12/3，昨日已用），D4=1（Shopify 连接器配置题）。未自动发帖，也未通知 xhs bot、x bot、wechat 或任何人。

## 今日选题

### 1. TikTok Shop 后台的“净收入”不含货品成本：用 Earnings Analytics 高级版 + 自家 COGS 表，30 分钟算出每个 SKU 的真利润

- theme_slug: `tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206`
- admission: b+a · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事 / 后台写着赚钱，不等于这个 SKU 真赚钱
- angle: 来源：TikTok Shop US Seller University 12/4 更新的《Earnings Analytics - Advance Version》《Shipping and warehousing expense reconciliation》（PPC Land 12/5 拆解）。高级版从销售额扣掉平台佣金、广告、达人佣金、活动成本、物流仓储和卡付费用，按店铺/商品/直播场次给出 net earnings，ROI 公式可自定义；但官方明说它不是会计利润表、不含 COGS，同一订单可能在多个渠道重复计入，直播视图不含 GMV Max 花费。30 分钟动作：1）Seller Center → Finance → Earnings Analytics，看右上角按钮；显示“Advance Version”说明你还在 Basic 版，切过去（可用性因店铺和市场而异）。2）导出商品维度的 net earnings，在旁边贴上自家每个 SKU 的到岸成本（货值+头程+包材），算出真实毛利，把“净收入高但毛利为负”的 SKU 标红。3）物流对账页只有 90 天窗口，Excel 导出 24 小时后失效：导出后立刻存到自己的表里。4）看直播场次 ROI 时手动加回 GMV Max 花费。5）多渠道都出现的订单按订单号去重后再汇总，不要直接相加。
- reasoning: 命中 Admission (b)：成本结构口径（net earnings 扣了哪些、不扣 COGS），数字来自官方指南；(a)：30 分钟可完成导出+贴 COGS 的利润核对。platform_family: TikTok（今日 1/2）。未与昨日 theme_slug 冲突（近 7 日无 TikTok Shop 利润口径题）。评分卡约 84（赛道 25 / 动作 22 / 新鲜 14 / 证据 13 / 渠道 5 / 差异 5）。来源为官方指南经 PPC Land 引述，本轮未登录 Seller Center 核对界面。Typefully 不可用，无 Phase 1 加权。

### 2. TikTok Shop 官方图文带货指南：5–7 张图、每周 8–12 帖，还能单独调高图文帖的达人佣金——先拿一款主推品做两周对照

- theme_slug: `tiktok-shop-shoppable-carousel-5-7-images-commission-1206`
- admission: a+c · heat: high · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 平台可改字段, 商家数字
- hooks: 大部分人用 X 的方式是错的 / 同一套素材，拆成 7 张图可能比剪成视频更划算
- angle: 来源：TikTok Shop 美国 Academy《Shoppable Carousel》创作者指南 12/2 更新（PPC Land 12/5）。官方称图文帖互动是同等播放量视频的 2 倍、头部图文帖 70% 以上销售来自非粉丝——都是 TikTok 内部数据（2025-11~2026-01），不要直接当成你的预期。至少 2 张图加商品链接即可挂车。30 分钟动作：1）选一款主推品，把现有主图和详情页素材拆成 5–7 张图文：首图放钩子，后面依次是核心卖点、尺寸/规格、使用场景、对比图、价格或促销。2）Seller Center → Affiliate → Go to Open Collaboration → 右上角 Carousel，查看图文帖佣金比例（示例为 0.6 倍基础佣金），决定是否拖动 Shop-wide commission 滑块上调后 Submit。3）复用旧视频截图或旧图时，按指南重写钩子，让它看起来是原生 TikTok 内容。4）按每周 8–12 帖的建议排两周，与同一商品的短视频对比点击率和成交，再决定是否加量。AI 角度：用图像模型批量出场景图时，注意 Meta/IG 12/2 起对逼真 AI 内容的披露要求同类风险，按平台规则标注。
- reasoning: 命中 Admission (a)：素材侧 30 分钟可执行（拆图文+排期）；(c)：Open Collaboration 中可单独设置的图文帖佣金滑块。platform_family: TikTok（今日 2/2，已到上限）。未与近 7 日 theme_slug 冲突。性能数字全部来自 TikTok 内部数据，已在 angle 提示。评分卡约 80（赛道 24 / 动作 22 / 新鲜 14 / 证据 11 / 渠道 5 / 差异 4）。

### 3. Google 改口：Shopping 爬虫 Storebot-Google 在 Merchant Center 商家站点可能无视 robots.txt，IP 段也不同——先查防火墙有没有把它当假爬虫拦掉

- theme_slug: `google-storebot-special-crawler-robots-waf-allowlist-1206`
- admission: c+a · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 大部分人用 X 的方式是错的 / 你的 robots.txt 挡不住这个 Google 爬虫
- angle: 来源：Google 爬虫文档 changelog 12/4（PPC Land 12/5 拆解）。Storebot-Google 被移到 special-case crawlers，Google 称原来列错了；它依据 Merchant Center 协议抓取商品页、购物车和结账流程，可能忽略 robots.txt（包括全局 *），来自特殊爬虫 IP 段，反查主机名形如 rate-limited-proxy-***.google.com，而不是 googlebot.com。30 分钟动作：1）问管 CDN/WAF 的人（或自己看 Cloudflare 等的 bot 规则）：验证 Google 爬虫用的是哪份 IP 列表或反查规则；如果只认 common-crawlers.json / googlebot.com，补上 special-crawlers.json。2）在服务器或 CDN 日志里搜 7 天内 UA 含 Storebot-Google 的请求，看有没有 403/429。3）不要再指望 robots.txt 挡住它进购物车/结账页；确认这些页面在爬虫访问时不会产生异常订单或库存锁定。4）如果 Merchant Center 有价格、库存或运费不一致的提示，把“爬虫被拦截”列为排查项之一。
- reasoning: 命中 Admission (c)：官方文档改动，影响 robots.txt/防火墙白名单字段；(a)：30 分钟可查日志与 WAF 规则。platform_family: Google（今日 1/2）。与 12/4 意大利 Shopping 暂停、12/5 Merchant Center 运费政策不同 slug、不同动作。评分卡约 78（赛道 22 / 动作 22 / 新鲜 14 / 证据 13 / 渠道 4 / 差异 3）。

### 4. Shopify Translate & Adapt 能每周自动重译了，语言名额从 2 个加到 8 个：先手改关键词再给主销语种开 Auto-sync

- theme_slug: `shopify-translate-adapt-auto-sync-8-languages-listing-1206`
- admission: a+c · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事 / 你改了英文详情页，外语页面还停在上个月
- angle: 来源：Shopify Changelog 12/4（GA，全球商家）。Auto-sync 默认关闭，按语言单独开；开启后每周自动翻译新增和修改的内容；手动写的译文不会被覆盖；Auto-translate 按钮改名 Translate now；某语言用了 Auto-sync 或 Translate now 就占 8 个名额中的 1 个。以前改了英文详情页、外语页面不会跟着更新，买家看到的是旧内容。30 分钟动作：1）列出已发布语言和各自销售占比，选定不超过 8 个。2）开 Auto-sync 前，先在主推 SKU 上手动改好关键译文（品牌名、尺码单位、材质、合规说明），因为手动译文受保护、不会被覆盖。3）对主销语种打开 Auto-sync 开关。4）第一次周同步后，抽查 10 个商品页的规格、单位和促销信息。5）当天就要生效的促销文案用 Translate now，不等每周同步。
- reasoning: 命中 Admission (a)：listing 侧 30 分钟可执行；(c)：新增 Auto-sync 开关与 8 个语言名额。platform_family: Shopify（今日 1/2）。与 12/5 Shopify Catalog 运费字段不同 slug、不同动作。评分卡约 77（赛道 24 / 动作 22 / 新鲜 12 / 证据 13 / 渠道 3 / 差异 3）。官方 changelog 一手来源；本轮未在后台实测翻译质量。

### 5. Grok Bot 接上 Shopify 后，先别让它改店铺：把“工厂发货 → 回填物流单号 → 自动通知客户”这一段交接做成固定流程（配置清单）

- theme_slug: `grok-bot-shopify-connector-supplier-tracking-handoff-1206`
- admission: a · heat: medium · format: 配置清单
- tracks: 🤖 AI 前沿, 🛒 AI 电商自动化
- tags: Grok Bot, 配置, ×电商运营
- hooks: 大部分人用 X 的方式是错的 / Bot 接上店铺后，第一件事不是自动化，是交接
- angle: 来源：Grok 官方《Introducing Grok Bot connectors for small businesses》（按 @kklopfenstein 12/4 Grok Bot Report，12/2 上线）。Shopify 连接器可查看销售、管理订单、更新店铺；官方案例：Ops Bot 把批发订单发到与工厂共享的 Slack 频道，工厂回复 UPS 单号后，Bot 把单号写进 Shopify 订单，客户自动收到通知。同批还有 Google Ads、Google Analytics、Search Console、TikTok Business 连接器。配置清单（30 分钟）：1）单独建一个“店铺运营”Bot，只连 Shopify 和交接用的 Slack，不和写内容的 Bot 混用。2）第一周只读：每天早上汇总新订单、待发货、超过 48 小时未发货的订单。3）照官方示例固定交接字段：订单号、SKU×数量、收货方、承运商、PO 号，并约定“打包后在线程里回复单号”。4）写回物流单号这一步先设为 Bot 起草、人确认后再写入，跑顺一周再放开。5）与 12/5 的“已保存登录 routine 只读巡检”分工：有官方连接器的系统（Shopify、Google Ads）用连接器，没有连接器的后台再用已保存登录做只读检查。
- reasoning: D4（配置 + Grok Bot × 电商运营），今日 Grok Bot 题 1/2。命中 Admission (a)：订单交接 30 分钟可配置。platform_family: Grok Bot / xAI（D4 计数 1；虽涉及 Shopify，主导为 Grok Bot，Shopify 家族仍按 1/2 计）。与昨日 grok-bot-1-7-routine-saved-logins 不同 slug、不同功能（连接器 vs 已保存登录）。非 BDC 来源（官方页 + X 公开帖）。官方页无精确日期，按 12/2 近似，因此官方页放延伸阅读，必看用 12/4 的 X 报告帖。评分卡约 76（赛道 23 / 动作 21 / 新鲜 10 / 证据 12 / 渠道 5 / 差异 5）。

## 今日必看

### 1. [TikTok Shop 更新美国卖家指南：Earnings Analytics 高级版按店铺/商品/直播场次算“净收入”，但明说不含货品成本](https://ppc.land/tiktok-shops-profit-view-counts-fees-and-ads-not-what-the-goods-cost/)

- event_id: `tiktok-shop-earnings-analytics-advance-net-earnings-1204` · PPC Land / TikTok Shop Seller University · 2026-12-05T21:37:00Z · age_hours=16 · 🛒 AI 电商自动化
- TikTok Shop 12/4 更新 US Seller University《Earnings Analytics - Advance Version》与《Shipping and warehousing expense reconciliation》两份指南（PPC Land 12/5 拆解）。高级版从销售额中扣除平台佣金、广告花费、达人佣金、活动成本、托管服务费、物流仓储和卡付费用，得到 net earnings，可按店铺、商品、直播场次查看，ROI 公式可由店铺自定义。官方原话：它“不是完整的会计利润表”，不替代 Transactions、Statements、回款、税务记录或货品成本（COGS）。PPC Land 还指出：同一订单可能在多个渠道重复计入，直播视图不含 GMV Max 广告花费；物流对账页只有 90 天窗口，Excel 导出 24 小时后失效。入口：Seller Center → Finance → Earnings Analytics，右上角按钮显示“Advance Version”说明你仍在 Basic 版。

### 2. [TikTok Shop 图文带货（Shoppable Carousel）创作者指南更新：建议 5–7 张图、每周 8–12 帖，卖家可单独调高图文帖佣金](https://ppc.land/tiktok-shop-says-photo-carousels-draw-2x-the-engagement-of-short-videos/)

- event_id: `tiktok-shop-shoppable-photo-carousel-guide-1202` · PPC Land / TikTok Shop Academy · 2026-12-05T21:38:00Z · age_hours=16 · 🎨 创意广告
- TikTok Shop 美国 Academy 的 Shoppable Carousel 创作者指南 12/2 更新（PPC Land 12/5）。官方称图文帖互动是“同等播放量视频”的 2 倍，头部图文帖 70% 以上销售来自非粉丝（均为 TikTok 内部数据，2025 年 11 月–2026 年 1 月）。至少 2 张图加商品链接即可挂车；建议 5–7 张图、每周 8–12 帖；复用旧素材时要“refresh the hook”。卖家调佣路径：Seller Center → Affiliate → Go to Open Collaboration → 右上角 Carousel → 点当前比例（示例“0.6 of base commission”）→ 拖动 Shop-wide commission 滑块 → Submit。

### 3. [Google 把 Shopping 爬虫 Storebot-Google 改列为“特殊爬虫”：在 Merchant Center 商家站点可能无视 robots.txt，IP 段与反查域名也不同](https://ppc.land/googles-shopping-crawler-may-ignore-robots-txt-on-merchant-center-sites/)

- event_id: `google-storebot-special-case-crawler-robots-1204` · PPC Land / Google Search Central changelog · 2026-12-05T21:21:00Z · age_hours=17 · 🛒 AI 电商自动化
- Google 爬虫文档 changelog 12/4：把 Storebot-Google 从 common crawlers 移到 special-case crawlers，称原来列错了、现在与生产环境一致。原文：Storebot-Google 依据 Merchant Center 协议抓取商家站点（含购物车和结账流程），可能忽略 robots.txt（包括全局 * 规则），且来自特殊爬虫 IP 段。按 IP 或反向 DNS 验证的站点，应改用 special-crawlers.json 和 rate-limited-proxy-***-***-***-***.google.com 主机名，而不是 common-crawlers.json / googlebot.com。PPC Land 提醒：照旧页面写的防火墙规则可能把真实 Storebot 访问当成伪造流量拦掉。

### 4. [Shopify Translate & Adapt 正式上线 Auto-sync：每周自动翻译新增和修改内容，可自动翻译的语言从 2 个增加到 8 个](https://changelog.shopify.com/posts/translate-adapt-auto-sync-translations-for-up-to-8-languages-1)

- event_id: `shopify-translate-adapt-auto-sync-8-languages-1204` · Shopify Changelog · 2026-12-04T17:00:00Z · age_hours=45 · 🛒 AI 电商自动化
- Shopify Changelog 12/4（GA，面向全球商家）：在 Translate & Adapt 里可对任一已发布语言打开 Auto-sync，Shopify 每周自动翻译新增和更新的内容；手动写的译文不会被覆盖。Auto-sync 默认关闭，按语言单独开关；原 Auto-translate 按钮改名 Translate now，用于立即翻译。某语言只要用了 Auto-sync 或 Translate now，就占用 8 个语言名额中的 1 个。

### 5. [Grok Bot Report（12/4）：12/2 上线小企业连接器——Shopify 管店、Google Ads / Analytics / Search Console 与 TikTok Business 管增长，另有 QuickBooks、HubSpot 等](https://x.com/kklopfenstein/status/2128971084368146544)

- event_id: `grok-bot-small-business-connectors-shopify-1202` · @kklopfenstein via X · 2026-12-04T21:53:55Z · age_hours=40 · 🤖 AI 前沿
- @kklopfenstein on X：Grok Bot Report Dec 4 汇总近期更新，其中“Dec 2 brought small-business connectors”：QuickBooks、Gusto（财务/薪资），GoHighLevel、HubSpot、Zoho、WhatsApp Business、Jobber（销售线索），Shopify（店铺运营），Google Search Console、Google Analytics、Google Ads、TikTok Business（增长）。官方页《Introducing Grok Bot connectors for small businesses》写明 Shopify 连接器可查看销售、管理订单、更新店铺，并给出案例：Ops Bot 把批发订单发到与工厂共享的 Slack 频道，工厂回复物流单号后，Bot 把单号写入 Shopify 订单并自动通知客户。同一帖还提到 iOS 可接 Apple Health、Bot 可用你自己的号码拨打电话。
- 补充：[官方页：Grok Bot 小企业连接器（Shopify 订单交接与物流单号回填案例）](https://grok.com/news/grok-bot-small-business-connectors)

### 6. [Microsoft Advertising：响应式搜索广告里没展示的标题，现在可以变成附加链接（sitelink）出现；固定位置（pinned）的标题除外](https://ppc.land/microsofts-spare-ad-headlines-find-a-second-job-as-sitelinks/)

- event_id: `microsoft-ads-rsa-unused-headlines-as-sitelinks-1203` · PPC Land / Microsoft Advertising Help · 2026-12-06T09:35:00Z · age_hours=4 · 🎨 创意广告
- 据 Microsoft 帮助页《About Responsive Search ads》和 PPC News Feed 12/3 报道（PPC Land 12/6 拆解）：RSA 中未在广告里展示的标题可作为 sitelink 出现，链接一律指向广告的最终到达网址；pinned 标题不参与。Asset Performance 报告新增 Serving Placement 维度，区分标题是在广告内还是作为 sitelink 展示。一条 RSA 可写 3–15 个标题，但每次最多展示 3 个。微软未发博客，未公布上线日期和市场。

### 7. [Google Ads 公布 featured actions（beta）：从 Google 搜索 App 点击搜索广告后，落地页顶部会出现 Google 自己的“致电 / WhatsApp / 预约演示”横幅，默认开启](https://ppc.land/googles-search-app-pins-its-own-contact-banner-over-advertisers-pages/)

- event_id: `google-ads-featured-actions-search-app-banner-beta-1201` · PPC Land / Google Ads Help · 2026-12-06T09:24:00Z · age_hours=5 · 🎨 创意广告
- Google Ads 帮助页《About featured actions (beta)》（SER 12/1 首报，Google 之后几天补了 beta 说明并收窄描述，PPC Land 12/6 拆解）：用户在 Google 搜索 App 里点击广告标题、sitelink 或 CTA 后，落地页在 App 内置浏览器打开，顶部出现带 Google G 标和 Sponsored 标签的横幅，每次自动选一个动作（Call、WhatsApp、Request demo 等）。以电话、消息或线索表单为目标的广告系列默认开启，需在账号设置中按动作类型逐个关闭；点横幅不另收费，只收首次点击费；线索由 Google 记录、无需在网站加代码，但帮助页没写这些线索在报告里怎么显示。

### 8. [YouTube Masthead 电视端新增 Content Shelf：主广告下方可再挂 2–5 支视频，不额外收费](https://ppc.land/youtubes-top-tv-ad-slot-now-fits-up-to-six-videos-for-the-price-of-one/)

- event_id: `youtube-masthead-content-shelf-tv-1205` · PPC Land / YouTube Masthead Help · 2026-12-06T09:32:00Z · age_hours=4 · 🎨 创意广告
- Google 的 YouTube Masthead 帮助页（PPC Land 12/6）：电视端 Masthead 主视频下方新增 Content Shelf 轮播，可放 2–5 支额外视频，不额外收费；只按主视频计费，货架视频各自累计展示、点击，播放满 10 秒计公开观看。新建 Masthead 不再支持频道横幅和自定义自动播放时长；完整的桌面沉浸式版式 2027 年上线。

### 9. [Shopify：顾客首次登录后可跳转到一张可选表单，收集姓名、生日、偏好等资料，不会阻断登录](https://changelog.shopify.com/posts/collect-additional-information-when-customers-first-sign-in)

- event_id: `shopify-first-sign-in-customer-info-form-1204` · Shopify Changelog · 2026-12-04T20:00:00Z · age_hours=42 · 🛒 AI 电商自动化
- Shopify Changelog 12/4：顾客首次登录店铺时，可被引导到一张收集额外资料（姓名、生日、偏好）的表单，填不填由顾客决定，不会阻断登录。设置路径：Settings → Customer accounts → Authentication，打开 Collect additional customer information，选择表单页面或粘贴链接；可用 Shopify Forms 或第三方表单应用。开发者 changelog 同日说明 Shopify 会在表单 URL 上加 return_to 参数。
- 补充：[开发者说明：首次登录表单跳转与 return_to 参数](https://shopify.dev/changelog/first-sign-in-form-redirect-and-return_to-parameter-for-customer-accounts)

### 10. [Shopify 结账：桌面端 Chrome、Firefox、Edge 等非 Safari 浏览器也能用 Apple Pay（扫码用 iPhone 付款）](https://changelog.shopify.com/posts/apple-pay-available-in-checkout-on-non-safari-browsers)

- event_id: `shopify-apple-pay-desktop-non-safari-1204` · Shopify Changelog · 2026-12-04T22:00:00Z · age_hours=40 · 🛒 AI 电商自动化
- Shopify Changelog 12/4：Apple Pay 现在可在 Safari 以外的桌面浏览器（如 Chrome、Firefox、Edge）结账时出现，符合条件的顾客扫二维码用 iPhone 完成支付。已在支付设置里开启 Apple Pay 的商家无需操作，会自动出现。

### 11. [Google 在 Search Central Live 苏黎世展示：AI Mode 不是在查询时直接读网页 JSON-LD，结构化数据先被清洗成索引实体再被 AI 功能使用](https://www.searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308/)

- event_id: `google-structured-data-ai-mode-indexed-entities-1204` · Search Engine Journal · 2026-12-04T17:08:08Z · age_hours=45 · 🛒 AI 电商自动化
- Search Engine Journal 12/4：Aleyda Solis 在 X 上发布了 Search Central Live 苏黎世的 Google 幻灯片，把“AI Mode 在查询时直接读取页面原始 JSON-LD”列为误区；流程图显示 schema.org 标记先被 Google 清洗过滤成索引实体，AI Overviews 和 AI Mode 再使用这些实体。Google 官方指南仍写结构化数据“不是生成式 AI 搜索的必需项”，但有助于获得富结果。帖子未注明演讲人。

### 12. [OpenAI 与 Anthropic 罕见发联合声明：测试未发布模型时各自发现部分互联网密码学存在数学层面弱点，不影响 NIST 后量子标准，“不是对公众的即时威胁”](https://openai.com/index/joint-statement-recent-advances-cryptography)

- event_id: `openai-anthropic-joint-cryptography-statement-1205` · OpenAI News · 2026-12-05T09:00:00Z · age_hours=29 · 🤖 AI 前沿
- OpenAI 官网 12/5 联合声明：近几个月两家研究人员在测试未发布模型时分别发现保护互联网的部分密码学存在弱点，弱点在底层数学中、一直存在；不影响 NIST 后量子标准，也不是对公众的即时威胁；已第一时间报告美国政府，政府 12/2 的公告提及了这些发现；两家支持政府加速迁移到后量子密码。TechCrunch 补充：本周 NSA 等安全机构曾发声明提到相关进展。CNBC 12/5 报道 BTC 一度跌破 41,000 美元、一个月内腰斩，市场把下跌归因于 AI 破解加密的担忧。
- 补充：[TechCrunch：两家称新发现的密码学漏洞“不是即时威胁”](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- 补充：[CNBC：BTC 跌破 41,000 美元，一个月内腰斩，市场担忧 AI 破解加密](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html)

### 13. [Nvidia 无法按时提交季度 10-Q，并调查前销售高管与 Super Micro 销售负责人的关系](https://www.cnbc.com/2026/12/04/nvidia-says-quarterly-earnings-filing-will-be-delayed.html)

- event_id: `nvidia-10q-delay-internal-review-1204` · CNBC · 2026-12-05T00:09:30Z · age_hours=38 · 🤖 AI 前沿
- CNBC 12/4：Nvidia 在文件中称无法按时向 SEC 提交季度财报，同时在调查前高管 Ajay Puri 与 Super Micro 一名销售负责人的关系；Nvidia 股价 11 月下跌 25%，为 2022 年以来最差月份。市场快照显示 NVDA 周五收于 138.81 美元（-7.81%）。

### 14. [WSJ：OpenAI 11 月底年化收入约 500 亿美元，与两个月前基本持平，季度增长不及预期](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/)

- event_id: `openai-annualized-revenue-50b-flat-wsj-1204` · TechCrunch · 2026-12-05T00:14:47Z · age_hours=38 · 🤖 AI 前沿
- TechCrunch 12/4 援引 WSJ：OpenAI 截至 11 月底年化收入约 500 亿美元，与两个月前大致持平，季度收入增长低于预期；RSS 摘要提到公司称两款新旗舰模型出现过计费问题，广告收入可能在改善。OpenAI 未立即回应。

### 15. [YouTube：“完全 AI 生成”的音乐将被排除在订阅收入分成之外，歌手可让 YouTube 扫描 AI 仿声并申请下架](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/)

- event_id: `youtube-fully-ai-music-excluded-subscription-payouts-1205` · TechCrunch · 2026-12-05T18:51:03Z · age_hours=19 · 🎨 创意广告
- TechCrunch 12/5：YouTube 宣布保护人类音乐人的措施，但没有下架 AI 音乐，而是在分配订阅收入时排除“fully AI”音乐。PPC Land 补充：唱片公司和发行商需给每首曲目标注完全 AI、部分 AI 或非 AI；签约歌手可让 YouTube 扫描 AI 仿声并申请下架；界线主要依赖行业数据标准和 YouTube 检测系统。
- 补充：[PPC Land：标注分三档（完全 AI / 部分 AI / 非 AI），AI 仿声可申请下架](https://ppc.land/fully-ai-songs-lose-their-cut-of-youtube-subscription-money/)

### 16. [StepFun Step 5 登陆 Together AI：100 万 token 上下文，输入 $1.00 / 输出 $2.70（每百万 token）](https://www.together.ai/blog/step-5-api)

- event_id: `stepfun-step-5-together-api-1205` · Together AI Blog · 2026-12-05T00:00:00Z · age_hours=38 · 🤖 AI 前沿
- Together AI 12/5 博客：StepFun 旗舰 Agent 模型 Step 5 可通过 Together Serverless Inference 调用（model string：stepfun-ai/Step-5），100 万 token 上下文；定价每百万输入 token 1.00 美元、输出 2.70 美元；文中给出聊天、工具调用和图像请求代码，并实测了缓存命中和一次 894,064 输入 token 请求的情况。

### 17. [Latent Space：2026 年度 Top 100 论文（NeurIPS 2026 前瞻，与 alphaXiv 合作），两位嘉宾都选了 Recursive Language Models](https://latent.space/p/top_100_papers_of_2026_neurips_2026_preview_with_alphaxiv/)

- event_id: `latent-space-top-100-papers-2026-1206` · Latent Space · 2026-12-06T05:37:01Z · age_hours=8 · 🤖 AI 前沿
- Latent Space 12/6 播客（90 分钟）：请五位嘉宾各推荐一篇 2026 年值得精读的论文，最终只有四篇——Daniel 和 swyx 都选了 Recursive Language Models；同时发布 2026 论文索引（lspapers.netlify.app），收录 100 篇。

### 18. [AdCP 3.3 发布：AI 代理可在同一笔交易里买电视、平面、户外和达人内容，与程序化广告一起投放](https://ppc.land/adcp-3-3-lets-ai-agents-buy-tv-spots-and-print-alongside-programmatic/)

- event_id: `adcp-3-3-agents-buy-tv-print-1203` · PPC Land · 2026-12-05T21:48:21Z · age_hours=16 · 🎨 创意广告
- PPC Land 12/5：AgenticAdvertising.org 12/3 发布基于 MCP 的广告协议 AdCP 3.3，新增让买卖双方 AI 代理处理电视档期、平面版面、户外和达人帖的能力，按传统媒体的排期、人工签批、预留和投放证明来描述。所有 3.3 字段均可选，3.2 继续可用；会改变已签合同条款的功能挪到 4.0。文档统计 269 条变更，3.3 是最后一个计划中的 3.x 小版本。

### 19. [本地搜索实测：两个月内 AI Overviews 出现率从 38% 升到 99%，最后一轮 80 次搜索中 79 次取代了三家地图结果](https://ppc.land/googles-ai-overviews-replaced-local-map-results-on-79-of-80-searches/)

- event_id: `google-aio-replaced-local-pack-79-of-80-1205` · PPC Land · 2026-12-05T21:43:41Z · age_hours=16 · 🎨 创意广告
- PPC Land 12/5：一家本地 SEO 机构负责人在美国 12 个城市手动搜索水管工、牙医、律师等本地服务共 480 次；AI Overviews 出现率开始为 38%、约两个月后为 99%；最后一轮 79/80 次搜索中 AI 答案取代了常规三家地图结果，改为约五家商家卡片，很多网站弱或评论少；约五分之一的 AI 答案没有提到地图里的任何商家。研究只统计屏幕展示，不含点击或来电。

## 延伸阅读

### 1. [TikTok Shop 称美国黑五网一大促销售同比 +84%，直播销售 +255%，但未给美元总额](https://ppc.land/tiktok-shop-says-us-black-friday-sales-rose-84-but-gives-no-total/)

- PPC Land · 2026-12-06T09:37:00Z · age_hours=4 · 🛒 AI 电商自动化 · 与 12/1 黑五事件相近，未进必看
- TikTok 新闻室 12/2：11/11–11/30 大促期间美国商家销售同比 +84%（仅标题，未说明口径），四天周末超 1000 万顾客下单，直播销售增长超 255%，250 万+ 拿佣金的达人带货超 10 亿美元；未公布美元总额（PPC Land 12/6 拆解）。12/1 已有同类黑五数据进必看，今日按事件相近放延伸阅读。

### 2. [Pinterest 委托 Wizaly 的研究：计入看过广告的转化后，归因转化是 last-click 的 13 倍](https://ppc.land/pinterest-paid-study-counts-13-times-more-conversions-than-last-click/)

- PPC Land · 2026-12-05T21:42:34Z · age_hours=16 · 🎨 创意广告
- 研究称 93% 的 Pinterest 转化发生在看过广告而非点击之后，ROAS 是 last-click 的 11 倍；仅 37% 来自 Pinterest 的访问带追踪同意；未公布时间、市场和样本。

### 3. [WPP Media：零售媒体不能只看 ROAS，应同时看商品页健康度、增量、新客和复购](https://ppc.land/wpp-media-wants-retail-media-judged-on-four-measures-not-roas-alone/)

- PPC Land · 2026-12-05T21:52:28Z · age_hours=16 · 🛒 AI 电商自动化
- WPP Media 12/1 文章认为 ROAS 只说明哪些销售跟在广告后面，不能说明广告是否带来了销售；建议与四项指标一起看，文章本身没有给数据。

### 4. [Meta 推出 299 美元口袋设备 Muse Charm：无应用、无通知，直接调用会购物和跑腿的 Muse 代理](https://ppc.land/meta-puts-its-muse-agent-in-a-299-pocket-device-with-no-apps/)

- PPC Land · 2026-12-05T21:28:39Z · age_hours=16 · 🤖 AI 前沿
- 仅限美国成年人首批发售，含 12 个月 Verizon 5G，之后的付费方案价格未公布；两颗摄像头可把看到的东西加入购物清单。

### 5. [澳大利亚广告道德准则改版：2027 年 5 月 1 日起公众可投诉“误导性广告”，深度伪造和 AI 假评价被点名](https://ppc.land/australias-ad-code-lets-the-public-challenge-misleading-ai-ads-from-may-2027/)

- PPC Land · 2026-12-04T21:01:36Z · age_hours=41 · 🎨 创意广告
- 新指南把 deepfake、AI 假推荐和假评价列为可能违规；对面向澳洲投放的品牌，误导性广告多了一条公众投诉途径。

### 6. [Google 标签代码里已带有访客国家/地区和 DMA 状态，可用 GTM 变量读取（未公开文档）](https://ppc.land/google-tag-already-knows-each-visitors-country-and-leaves-it-on-the-page/)

- PPC Land · 2026-12-05T21:12:14Z · age_hours=17 · 🎨 创意广告
- 分析开发者 David Vallejo 11/10 发布三个 Tag Manager 变量读取该对象；Google 未写文档，可能随时变化。

### 7. [按线索付费的 PMax（取代本地服务广告）不受“单日最多花 2 倍日预算”限制，只有月度上限](https://ppc.land/googles-2x-daily-spending-limit-does-not-apply-to-pay-per-lead-pmax/)

- PPC Land · 2026-12-06T09:28:57Z · age_hours=4 · 🎨 创意广告
- Google 消费上限帮助页：此类广告系列月度扣费上限为平均日预算的 30.4 倍，单日波动可更大；主要影响美国本地服务商家。

### 8. [Google 把 Insights Finder 改名重做为 YouTube Insights：加入 AI 趋势发现、达人与商品追踪](https://ppc.land/google-turns-insights-finder-into-youtube-insights-for-advertisers/)

- PPC Land · 2026-12-05T21:19:16Z · age_hours=17 · 🎨 创意广告
- 付费与自然曝光重叠视图为 beta，仅限“符合条件”的广告主和代理，未公布资格和国家。

### 9. [PPC Hero：Google Ads 在 Performance Max 里如何挑选和使用你的视频素材](https://ppchero.com/google-ads-is-sourcing-your-video-content/)

- PPC Hero · 2026-12-04T15:55:59Z · age_hours=46 · 🎨 创意广告
- 讲解 PMax 选取视频的方式和应对做法（本轮仅读 RSS 摘要与页面开头）。

### 10. [Google 删除 18 个月前的 AI 搜索帮助页，并入“生成式 AI 功能”指南](https://ppc.land/google-drops-its-18-month-old-ai-search-help-page-as-mostly-outdated/)

- PPC Land · 2026-12-04T21:05:42Z · age_hours=41 · 🛒 AI 电商自动化
- changelog 12/2：旧页面中“来自 AI Overview 的点击质量更高”等说法未保留；限制 AI 使用内容的操作在 11/24 发布的单独控制页。

### 11. [加州：2027 年起大公司须在 15 分钟内让顾客转接真人客服或预约回电](https://arstechnica.com/tech-policy/2026/12/california-to-chatbot-weary-customers-starting-in-2027-you-can-demand-a-human-agent/)

- Ars Technica · 2026-12-04T22:52:03Z · age_hours=39 · 🛒 AI 电商自动化 · 仅 RSS 摘要，待核实
- Ars Technica RSS 摘要：Large companies must offer a real person within 15 minutes or schedule a call。正文页抓取被拒（405），细节未核实，仅作客服合规线索。

### 12. [Practical Ecommerce：AI 代理让电商的“认证”与“授权”不再是一回事](https://www.practicalecommerce.com/ai-agents-blur-ecommerce-authorization)

- Practical Ecommerce · 2026-12-06T12:51:43Z · age_hours=1 · 🛒 AI 电商自动化 · 仅 RSS 摘要
- RSS 摘要：With agentic commerce, authentication is not the same as authorization（正文未解析出）。

### 13. [The Information：Amazon 赞助商品与品牌广告负责人 Muthu Muthukrishnan 离职，零售广告增长放缓](https://www.theinformation.com/briefings/amazon-retail-ads-leader-departs-amid-slower-growth)

- The Information · 2026-12-04T20:47:20Z · age_hours=41 · 🛒 AI 电商自动化 · 付费墙，仅 RSS 摘要
- Amazon 发言人确认其离职；他负责 Sponsored Products 和 Sponsored Brands 业务（RSS 摘要）。

### 14. [The Information：Anthropic 回应 OpenAI 的“节奏”提议，公布内部模型关键指标](https://www.theinformation.com/briefings/anthropic-reveals-key-metrics-answer-openai-pacing-proposal)

- The Information · 2026-12-04T22:14:57Z · age_hours=40 · 🤖 AI 前沿 · 付费墙，仅 RSS 摘要
- RSS 摘要：Anthropic 公布的数据显示过去一年模型能力大幅提升，内部模型强于已公开发布的模型。

### 15. [Stratechery 2026.49：Agent Questions](https://stratechery.com/2026/agent-questions/)

- Stratechery · 2026-12-04T18:00:00Z · age_hours=44 · 🤖 AI 前沿
- 本周合集：commerce and definitions、Amazon 全栈路线等。

### 16. [Shopify 开发者：代建的 custom app 可直接转给商家组织，保留 client ID、token、权限和 webhook](https://shopify.dev/changelog/transfer-custom-apps-to-merchant-organizations)

- Shopify Dev Changelog · 2026-12-05T20:00:00Z · age_hours=18 · 🛒 AI 电商自动化
- 适合代运营/外包开发交付：在 Dev Dashboard 的 Transfer app 操作，转移后无需重装。

### 17. [Grok Bot 官方：面向小企业的连接器（QuickBooks、Gusto、HubSpot、Shopify、Google Ads、TikTok Business 等）](https://grok.com/news/grok-bot-small-business-connectors)

- Grok (grok.com/news) · 2026-12-02T00:00:00Z · age_hours=110 · 🤖 AI 前沿 · 硬窗口外延伸参考（发布时间近似）
- 官方页无发布日期，按 @kklopfenstein 报告的 12/2 近似；含 Shopify 订单交接 + 物流单号回填案例。

### 18. [Lenny's Newsletter：为什么所有公司都在招 Forward Deployed Engineer](https://www.lennysnewsletter.com/p/inside-techs-fastest-growing-role)

- Lenny's Newsletter · 2026-12-06T13:31:28Z · age_hours=0 · 🤖 AI 前沿
- Jack Gaul 访谈（94 分钟）：FDE 成为科技行业增长最快的岗位。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

TikTok Shop 12/4 更新了卖家后台的利润页（Earnings Analytics 高级版），在美国卖货的可以看一眼。

对你意味着三件事。

第一，它会从销售额里扣掉平台佣金、广告、达人佣金、活动成本、物流仓储和卡付费用，按商品和直播场次给你一个“净收入”。
第二，它不扣货品成本。官方原话：这不是完整的会计利润表。净收入为正的 SKU，扣完货值和头程可能是亏的。
第三，直播视图不含 GMV Max 花费，同一订单还可能在多个渠道重复计入。直接拿来算 ROI 会偏乐观。

今天花 20 分钟：导出商品维度的净收入，旁边贴上你自己的到岸成本，看哪几个 SKU 其实在亏钱。

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。只引用官方指南与 PPC Land 拆解中的事实，没有编造比例或案例；无感叹号。

### 草稿 2 · 避坑指南 · hook: 大部分人用 X 的方式是错的

大部分人用 robots.txt 挡 Google 购物爬虫的方式，从 12/4 起可以确认是挡不住的。

Google 改了爬虫文档：Storebot-Google（检查价格、运费、结账页的那个）被改列为特殊爬虫。官方写明，它在 Merchant Center 商家的网站上可能无视 robots.txt，连全局 * 规则也不管；IP 段和反查域名也跟 Googlebot 不一样。

麻烦在防火墙这边。如果你的 WAF 是按旧文档认 Google 爬虫的，真的 Storebot 可能被当成冒充者拦掉。

检查两件事：
1. 日志里 Storebot-Google 有没有 403/429
2. 白名单里有没有 special-crawlers.json

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 3；套用近期有效 Hook「大部分人用 X 的方式是错的」，落在可验证的两项检查。未声称已造成商品下架等后果，没有夸大。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

把“出图”和“发帖”连起来看，TikTok Shop 刚给了一个具体配方。

官方图文带货指南 12/2 更新：一条图文帖 5–7 张图，每周 8–12 帖，至少 2 张图加商品链接就能挂车。卖家还能在 Affiliate → Open Collaboration → Carousel 里单独调高图文帖的达人佣金。

官方说图文互动是同等播放量视频的 2 倍，这是 TikTok 内部数据，别直接当成你的预期。

更实际的做法：用你已有的主图和详情页素材，拆一套 7 张图（钩子、卖点、规格、场景、对比、价格），跟同款短视频跑两周对照。素材成本几乎为零，验证的是渠道而不是创意。

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「把 X 和 Y 连起来看」，落在创意广告赛道（素材复用 → 图文渠道测试）。明确标注 2x 为平台内部数据；无感叹号。

## 跨领域机会

- **AI 前沿 × 电商后台：Bot 与爬虫都在直接进你的店**：Grok Bot 12/2 的 Shopify 连接器能读订单、写物流单号；Google 的 Storebot-Google 被确认可在 Merchant Center 商家站点无视 robots.txt；Meta 推出口袋设备 Muse Charm 让购物代理脱离手机。共同点：机器访问店铺的权限和身份在变。卖家这周可以做的是梳理“谁能读、谁能写”：Bot 先只读，WAF 白名单按最新 Google 文档更新。
- **创意广告 × 闲置素材再分发**：Microsoft 把 RSA 中没展示的标题拿去当 sitelink，YouTube Masthead 电视端多挂 2–5 支视频不加价，TikTok Shop 推图文带货并允许单独调佣金。平台都在把广告主已有的素材池拿去做二次分发。动作：检查素材池里每条文案和图片单独出现时是否成立（未 pin 的标题、旧视频截图），不成立的就 pin 住或改写。

## 本周表现摘要

- period: 2026-11-29 ~ 2026-12-06
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期的有效 Hook 作软指导。今日选题转向 TikTok Shop（利润口径、图文带货）和平台底层规则（Storebot 爬虫、Shopify 多语言自动同步），并保留 1 条 Grok Bot 连接器配置题；近 7 日 Google/Amazon/Meta 题较密，今日 Google 只占 1 条。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: pdp-returns-delivery-dates-ai-referred-confirm-1129, ai-referred-orders-incrementality-not-new-demand-1129, ai-shopping-agents-retailer-block-patchwork-1129, google-ads-pmax-channel-prioritization-display-cap-setup-1130, ai-rewrite-supplier-product-copy-batch-qa-1130, code-driven-svg-ad-creative-not-bitmap-only-1130, gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- PPC Land（ppc.land/feed）（high）：本轮 12 条 must_reads 来自或引用 PPC Land（TikTok Shop 两份指南、Storebot、Microsoft sitelink、featured actions、Masthead 等），常附官方文档修订日期；连续多日是主力源

**demote**

- 雨果跨境 / 亿邦动力 / AMZ123 RSS（high）：本轮依旧没有可用的窗内条目（解析失败或无响应），连续多日 0 条进入 must_reads
- Ars Technica（正文抓取）（low）：本轮正文页返回 405，只能用 RSS 摘要，加州真人客服条目无法核实细节

**add**

- PPC Land（ppc.land/feed）（high）：info_sources.json 中仍无此源（本轮检索 0 命中），建议正式收录
- TikTok Shop Seller University / US Academy 更新页（medium）：今日两条 TikTok 选题都来自其 12/2、12/4 指南更新；目前只能通过 PPC Land 二手获知，建议加一手源
- Shopify Changelog（changelog.shopify.com/feed）（high）：本轮 3 条 must_reads（Translate & Adapt、首次登录表单、Apple Pay）来自商家版 changelog，RSS 稳定

### topic_library

**archive**: （无）

**add**

- TikTok Shop 利润口径与图文带货（Earnings Analytics、Carousel 佣金）（medium）：今日两条 TikTok 选题 + 黑五 84% 数据，选题库缺少 TikTok Shop 运营专题
- 机器访问权限：爬虫、购物代理与 Bot 连接器的读写边界（medium）：Storebot 无视 robots.txt、Grok Bot Shopify 连接器、Practical Ecommerce 讲代理授权，指向同一类卖家检查清单
- 多语言 listing 自动化（Shopify Translate & Adapt 等）（low）：跨境卖家高频需求，今日有官方字段级更新


### positioning_drift

- 近 7 日 topics 中 Google 系与 Shopify 字段变更占比高，TikTok Shop 与小红书/国内电商相关选题少 → 可考虑在 profile_longterm 的读者画像中明确 TikTok Shop 卖家的权重，或补中文卖家一手源（low）

## 执行记录

- 已做：RSS/官方 changelog 采集、X 公开搜索（Grok Bot / 电商平台）与 X 新闻、文章页抓取、event_id 去重、Topic Scope 打分、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用）；content-engine ideas/ 与 Writer 交接未触发。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未通知任何 Bot 或人。

