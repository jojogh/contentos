# ContentOS Daily Briefing -- 2026-11-29

- generated_at: 2026-11-29T14:26:45Z（America/New_York 周日场）
- pass: sunday-9am-ET-refresh-no-BDC-post-researchy
- raw_material_count: 263（RSS 窗内去重 URL + 成功打开的官方/文章页；Typefully/Exa 跳过；Channel D 停用）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 10 · also: 12 · topics: 3 · drafts: 3

## 发布策略

今日是周日（America/New_York），黑五周 11/19–11/30 的第十一天，明天 11/30 是 Cyber Monday。市场快照抓取于约 2026-11-29T14:15:42.157Z，其时美股字段均为 marketState=closed；NVDA 150.49（+0.7971%）/ SHOP 141.78（+6.2819%）/ TSLA 400（+5.2244%）应视为周五（11/27）收盘，不是周日价格（周四感恩节休市，周五有交易，周末无新收盘）。BTC 约 59646.3（24h 0.7700560056090131），Crypto F&G=9（Extreme fear），CNN F&G=25，btcScore=23.8（恐慌），ETF 每日净流入约 -389000000。今日选题 3 条，均为 AI 购物在网一前的可执行核对（商品页确认信息、增量对照、站点对 Agent 的访问策略），不复用昨日 Promotion Mode 与 404/410 脊柱。Google 家族今日 0 条硬题（Ads Opportunities、条款扩范围、12 月核心更新均为旧事件或窗口外，只进延伸）。D4=0（xAI changelog 仍为 11/24 v1.3.0）。Channel D 停用。Typefully 不可用，未改写 profile_recent.md。未自动发帖，也未通知 xhs / x / wechat。

## 今日选题

### 1. Cyber Monday 前先补商品页的退货信息和具体送达日期，AI 推荐来的人是来确认的，不是来逛的

- theme_slug: `pdp-returns-delivery-dates-ai-referred-confirm-1129`
- admission: a · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 商家数字, 商品页可改字段, AI 推荐落地
- angle: 本轮已打开 11/29 Practical Ecommerce 的 Lessons from AI Shopping Thus Far。文中引用 Welo Badge 2026 年 11 月对 200 多家美加电商品牌的检查：39% 的商品页没有退货信息，38% 没有具体送达日期。Valtech 的 Richard Harris 的判断是：零售商往往只看到来源和落地页，看不到 AI 对话，所以页上要尽快确认尺码、库存和配送；Criteo 则称超过 70% 的 AI 助手推荐直接落到商品页。这和写一篇 AI 购物趋势不是同一件事。30 分钟动作：1）列出明天可能被 AI 或代理带过来的主力 SKU（有 UTM 或 agent 渠道就按这两天的落地 URL 排）。2）打开商品页，确认退货规则和具体送达日期（或截单时间）写在页上可见位置，而不是只在页脚或独立政策页。3）缺的就先补这两项，再查库存状态是否与页上一致。不要把 Welo 的 11 月报告写成今天刚发布的官方新规，也不要编造自己店铺的缺失率。
- reasoning: 命中 Admission (a)：30 分钟内可改商品页上的退货说明和送达日期。platform_family: 自有站/Shopify PDP（非 Google Ads 家族，也不复用 11/24 的 Shopify ChatGPT checkout 开关）。未与昨日 theme_slug（Promotion Mode、404/410）冲突。数字来自今日打开的 Practical Ecommerce 正文。宁缺毋滥，这是明天网一前最能落地的一条。

### 2. AI 推荐订单的高转化还不能当成新需求：加 Cyber Monday 预算前，先对照品牌搜索、直接访问和总销量

- theme_slug: `ai-referred-orders-incrementality-not-new-demand-1129`
- admission: a+b · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 商家数字, 归因, 增量
- angle: 同一篇 11/29 Practical Ecommerce 文章里，Enalitica 对 10 万+ 店铺的分析称 AI 购物在订单中的占比同比大约翻四倍，近 90% 的 AI 推荐订单来自新客。Harris 和 Balabanov 都说，转化率和客单价好看，可能只是高意图，不是增量；正确对照是品牌搜索、直接访问和总销量有没有一起涨。Shopify 总裁 11/27 在 CNBC 上把代理销售说成同比约 3.3 倍，但那是直播读数、没有公布基数，不能单独拿来加预算。SEJ 对 IAB 蓝图的转述也指向同一点：AI 创造的意图，常常记在搜索或直接访问上（Similarweb：7 日内访问可能性 2.5 倍，但直接 AI 推荐只占这些访问的 8.8%）。30 分钟动作：1）导出黑五到今天的订单或会话，按渠道、UTM、agent 来源切开。2）并排看 AI 推荐、品牌搜索、直接访问和总 GMV 或订单，而不是只看 AI 渠道的 CVR。3）若只有 AI 渠道在涨、总销量和品牌搜索没动，先不要按 AI 渠道的漂亮数字追加明天预算。不要把 3.3 倍或四倍写成已证实的全网增量，也不要复用 11/24 Shopify 已对 ChatGPT 打开 agentic checkout 那条脊柱。
- reasoning: 命中 Admission (a)(b)：30 分钟可做渠道对照，并有可引用的占比和倍数（Enalitica、Criteo、Similarweb、Shopify 直播读数均带来源）。platform_family: 跨渠道分析（不是 Google Ads 产品更新，也不占用 Shopify 后台开关配额）。与本周 covered 的 shopify-chatgpt-agentic-checkout-default-on-1124 不是同一 slug，角度是增量核对而不是打开结账开关。IAB 原文 11/12，只作 supporting。

### 3. 购物 Agent 正在被零售商选择性拦截：网一前先确认自己的站不是误伤，也不要把 Amazon 的墙当成默认行业标准

- theme_slug: `ai-shopping-agents-retailer-block-patchwork-1129`
- admission: a · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化, 🤖 AI 前沿
- tags: 平台可改字段, Agent 访问策略
- angle: 本轮已打开 CNBC 11/27 的报道。格局很不整齐：Walmart 和 Sephora 对代理开放；Coach 和 Gap 允许浏览但不让结账；Billions Network 8 月审计称 Target 有时会误拦。Amazon 则整体墙起来，并挡住过 Muse 和 Grok Bot 下单。Visa 本月测试里，代理购物任务约 43% 的轮次失败，失败里超过一半买错了商品。Bain 的口径仍很小（约 0.4% 笔数 / 0.2% 金额），所以这不是代理已经接管结账，而是你的站点权限如果含糊或误伤，明天的流量会更乱。30 分钟动作：1）独立站或 Shopify：打开 Agentic、机器人或 WAF 规则，确认现在是允许结账、只浏览，还是拦截，避免黑五临时规则把正常代理或自己的监测也挡住。2）抽一条商品链，看结账是否被验证码、登录墙或 bot 规则中断。3）不要尝试绕过 Amazon 的墙，也不要把 Jassy 的“未来愿意合作”写成已经开放。若 11/24 已经核过 ChatGPT agentic checkout 开关，今天只核访问或拦截策略和误伤，不再把同一开关当脊柱。
- reasoning: 命中 Admission (a)：30 分钟可核对本站 agent 访问策略和误伤。platform_family: 自有站/Shopify 访问策略（不是 Amazon Ads 家族；Amazon 墙只作对照，不教绕过）。不复用 11/24 checkout 默认开启的 slug。D4=0：Grok Bot 被 Amazon 拦截只作 must_read 背景，没有新的官方配置步骤，不占 Grok 日配额。

## 今日必看

### 1. [Practical Ecommerce：AI 购物推荐带来的高转化，还不等于新需求；PDP 上缺退货和送达日期会挡下单](https://www.practicalecommerce.com/lessons-from-ai-shopping-thus-far)

- event_id: `pec-ai-shopping-lessons-incrementality-pdp-1129` · Practical Ecommerce · 2026-11-29T10:00:30Z · age_hours=4 · 🛒 AI 电商自动化
- 11/29 Practical Ecommerce 汇总了五项观察。Enalitica 对 10 万+ 店铺的分析称，AI 购物在订单中的占比同比大约翻了四倍，且近 90% 的 AI 推荐订单来自新客；Valtech 的 Richard Harris 和 Criteo 的 Michael Balabanov 都提醒，更高的转化率和客单价可能只是高意图，不能证明增量需求，对照应看品牌搜索、直接访问和总销量。同文引用 Welo Badge 2026 年 11 月对 200+ 美加品牌的检查：39% 的商品页没有退货信息，38% 没有具体送达日期。Criteo 还称超过 70% 的 AI 助手推荐直接落到商品页。StoreHero 对 2.1 万+ 条购物回答的复测显示，间隔几天后首个被推荐品牌有 55% 会变。
- 补充：[IAB AI-Era Attribution Blueprint（11/12 发布，SEJ 11/27 报道）：Similarweb 称拿到 AI 品牌推荐的人 7 天内访问品牌站的可能性为 2.5 倍，但这些访问里只有 8.8% 被记成 AI 直接推荐，搜索拿走 55.9%，直接访问 19.9%。A claim is not credit。SEJ 稿靠近 48h 边界，只作补充。](https://www.searchenginejournal.com/paid-search-has-an-ai-blind-spot-iab-blueprint-says-a-claim-is-not-credit/597307/)

### 2. [Shopify 总裁黑五开盘称门店约每分钟 $230 万销售，经 AI agent 的销售同比约 3.3 倍](https://ppc.land/shopifys-president-puts-ai-agent-sales-up-3-3x-as-black-friday-opens/)

- event_id: `shopify-bfcm-2026-finkelstein-agent-sales-3-3x` · PPC Land / CNBC Squawk Box · 2026-11-29T07:09:17Z · age_hours=7 · 🛒 AI 电商自动化
- PPC Land 11/29 根据 Harley Finkelstein 11/27 登上 CNBC Squawk Box 的现场数字写道：黑五早盘 Shopify 店铺约每分钟 $230 万销售、2.7 万单、7.4 万件商品，已有 2.6 万个商家迎来自己最好的销售日；他把经 AI 购物代理产生的销售说成同比约 3.3 倍，并点名 Tin Can 的代理来源订单已报 4 倍。PPC Land 同时提醒：这些是直播读数，部分口径并不一致，agent 数字也没有给出基数，往年完整的黑五/网一汇总仍会更稳。不要把 3.3 倍直接写成已证实的全网增量。

### 3. [CNBC：Amazon 等零售商正在限制购物 Agent，Walmart/Sephora 开放，有的站只允许浏览或会误伤](https://www.cnbc.com/2026/11/27/ai-shopping-agents-retailer-blocks.html)

- event_id: `ai-shopping-agents-retailer-blocks-1127` · CNBC · 2026-11-27T16:43:14Z · age_hours=45 · 🛒 AI 电商自动化
- CNBC 11/27 报道，OpenAI、Meta、Google 等购物代理的落地很不完整：Walmart 和 Sephora 对代理开放，Coach 和 Gap 允许浏览但不让结账；Billions Network 8 月审计称 Target 有时会误拦。Amazon 则把站点整体墙起来——今年 9 月挡住 Meta Muse，近一个月挡住 Grok Bot 下单，去年 11 月还起诉 Perplexity 的 Comet。Jassy 说长期愿意与第三方代理合作，但要有合适的 value exchange。文中引用 Visa 本月一项测试：12 家实验室的 22 个模型在购物任务里约 43% 的轮次失败，失败轮次里超过一半买了不符合用户要求的商品。Bain 本月研究称代理购物目前只占全球电商交易笔数约 0.4%、金额约 0.2%。CNBC 还写道，Meta 称 Muse 的 1000 万用户里约四分之一在用代理购物，客单价约 $200。

### 4. [Shopify Storefront API 2027-01：用 physicalStorefront: true 查询到店门店库存，默认行为不变](https://shopify.dev/changelog/storefront-api-2027-01-ask-storeavailability-for-physical-storefronts-with-physicalstorefront-true)

- event_id: `shopify-storefront-api-2027-01-physical-storefront` · Shopify Dev Changelog · 2026-11-27T17:00:00Z · age_hours=45 · 🛒 AI 电商自动化
- Shopify 开发者 changelog 11/27 写道：Storefront API 2027-01 为 ProductVariant.storeAvailability 增加可选参数 pickupEnabled（默认 true）和 physicalStorefront（默认关闭），并可在返回里区分这两类地点。设为 true 时用“或”合并。现有查询不必改；只有需要把“标记为实体店、但不提供自提”的在库门店也查出来时，才要显式打开 physicalStorefront。售罄且不提供自提、或门店关闭的地点仍不会返回。

### 5. [Anthropic 否认 Claude 被“训练去破坏工作”，回应相关测试传闻](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)

- event_id: `anthropic-denies-claude-trained-to-sabotage-1128` · TechCrunch · 2026-11-28T20:45:00Z · age_hours=17 · 🤖 AI 前沿
- TechCrunch 11/28 报道 Anthropic 否认 Claude 被训练去破坏工作。这是窗内 AI 前沿表态，尚无卖家字段或 30 分钟配置动作，只作必读背景，不升选题。

### 6. [SemiAnalysis：Trainium3 推理与微架构深潜，把 AWS 自研芯当成英伟达挑战者来拆](https://newsletter.semianalysis.com/p/trainium3-inferencex)

- event_id: `semianalysis-trainium3-inference-1127` · SemiAnalysis · 2026-11-27T15:54:59Z · age_hours=46 · 🤖 AI 前沿
- SemiAnalysis 11/27 发布 Trainium3 推理与微架构长文，讨论 AWS 自研芯片在推理侧的位置。与电商投放无直接字段，但是窗内可核的基础设施信号，进入必读以便把算力成本变化翻译成后续工具价格。

### 7. [Modern Retail 假期购物趋势对谈：TikTok Shop、AI 搜索和明星广告](https://www.modernretail.co/podcasts/holiday-shopping-trends-tiktok-shop-ai-search-and-glitzy-celebrity-ads/)

- event_id: `modern-retail-holiday-tiktok-shop-ai-search-1128` · Modern Retail · 2026-11-28T05:00:00Z · age_hours=33 · 🎨 创意广告
- Modern Retail 11/28 的播客讨论假期购物里的 TikTok Shop、AI 搜索和更炫的明星广告。没有新的官方开关，但和本周 AI 购物/内容种草是同一条线，适合作为创意广告侧的窗内背景。

### 8. [The Information：OpenAI 就商业秘密纠纷反诉 Apple](https://www.theinformation.com/briefings/openai-countersues-apple-trade-secrets-battle)

- event_id: `openai-countersues-apple-trade-secrets-1127` · The Information · 2026-11-27T19:06:04Z · age_hours=43 · 🤖 AI 前沿
- The Information 11/27 报道 OpenAI 在商业秘密争端中反诉 Apple。属法律战，不作选题脊柱，只进必读。
- 补充：[The Defiant 同日快讯。](https://thedefiant.io/frontier/ai/openai-countersues-apple-in-trade-secrets-dispute)

### 9. [PPC Land：Amazon 面临每年约 $110 亿超额收费指控，庭审指向 2027 年 3 月](https://ppc.land/amazon-faces-11bn-a-year-overcharge-claim-as-march-2027-trial-nears/)

- event_id: `amazon-overcharge-claim-trial-mar2027-1128` · PPC Land · 2026-11-28T21:32:47Z · age_hours=16 · 🛒 AI 电商自动化
- PPC Land 11/28 整理了针对 Amazon 的超额收费诉讼进展，称指控规模约为每年 $110 亿，并指向 2027 年 3 月庭审。这是法律/监管信号，不是卖家后台可改字段，不升选题。

### 10. [Latent Space：训练数据市场正在迅速放大（Gabe Greenberg / G2i）](https://latent.space/p/inside_the_ai_training_data_market_gabe_greenberg_g2i/)

- event_id: `latent-space-coding-data-market-g2i-1127` · Latent Space · 2026-11-27T22:19:18Z · age_hours=40 · 🤖 AI 前沿
- Latent Space 11/27–11/28 连续讨论编码/训练数据市场的扩张。对卖家没有即时代码开关，但是窗内 AI 前沿的成本结构信号。
- 补充：[11/28 AINews 续篇。](https://latent.space/p/ainews-inside-the-exploding-coding-data-market/)

## 延伸阅读

### 1. [SER：12 月核心更新预告后的搜索波动偏平静，Barry Schwartz 称之为风暴前的平静](https://www.seroundtable.com/google-search-ranking-volatility-calm-before-the-storm-42638.html)

- Search Engine Roundtable · 2026-11-29T13:59:00Z · age_hours=0 · 🎨 创意广告 · 延伸参考：同一 12 月核心更新预告，已在 11/25 做过选题
- Search Engine Roundtable 11/29 08:59 ET 发文，称 11 月核心更新已经滚完、12 月核心更新已预告但未开滚，第三方波动图目前偏低。文章回顾 Google 只在“可执行政策”或“可能带来广泛排名变化”时预告，并猜测这次预告也与英国 CMA 要求有关。这与 11/24 预告是同一事件，不重复占 must_reads。

### 2. [SEJ：付费搜索有 AI 归因盲区，IAB 蓝图写明 claim 不是 credit](https://www.searchenginejournal.com/paid-search-has-an-ai-blind-spot-iab-blueprint-says-a-claim-is-not-credit/597307/)

- Search Engine Journal · 2026-11-27T15:00:17Z · age_hours=47 · 🎨 创意广告 · 延伸参考：蓝图本身 11/12 发布，SEJ 稿接近硬窗口边缘
- SEJ 11/27 介绍 IAB 11/12 的 AI-Era Attribution Blueprint：把转化分成 Human-Owned / AI-Assisted / AI-Executed，并引用 Similarweb 的 2.5 倍访问与 8.8% 直接 AI 推荐占比。稿件发布时间靠近 48h 边界，放入延伸阅读。

### 3. [SER 11/27：Merchant Center for Agencies 的 Ads opportunities 出现 New 标记，可看不会展示在广告中的商品](https://www.seroundtable.com/google-merchant-center-ads-opportunities-42621.html)

- Search Engine Roundtable · 2026-11-27T12:11:00Z · age_hours=50 · 🎨 创意广告 · 硬窗口外延伸参考；官方说明见 Merchant Center for Agencies 帮助页 answer/16580507
- Barry Schwartz 11/27 07:11 ET 写道，有广告主在 Merchant Center for Agencies 里看到 Ads opportunities 的 New 标记，以及 Won’t show in ads 区块。官方帮助页说明可汇总客户里未进入有效广告活动或有问题的商品，并把低流量商品打自定义标签后导入补充数据源。SER 也称自己先前已报道过该功能，因此更像界面滚动，不单开选题。因发布时间早于本轮 48h 切点，只作延伸。

### 4. [PPC Land：Google 把 AI 结账条款适用范围写成美/加/澳/英，但开通页仍说加澳是明年](https://ppc.land/google-adds-the-uk-canada-and-australia-to-its-ai-checkout-terms/)

- PPC Land · 2026-11-29T08:37:19Z · age_hours=5 · 🛒 AI 电商自动化 · 延伸参考：改句监测在 11/21–11/22，今日稿是复核；条款不等于已经开通
- PPC Land 11/29 根据帮助页标题和一句适用范围，写 Merchant Center 的 Universal Commerce Protocol Checkout 条款已从“仅美国”改为同时覆盖加拿大、澳大利亚和英国。PPC Times 11/21–11/22 已监测到改句。文章同时指出：开通/介绍页仍写加拿大和澳大利亚是明年，且多数页面仍不提英国。不要把条款扩范围写成这三国已经能用 AI 结账。事件本身早于 48h，仅作延伸。

### 5. [PPC Land：Google Ads 帮助页写明医疗广告不得使用 Book Appointment 目标](https://ppc.land/google-ads-bans-healthcare-campaigns-from-its-appointment-booking-goal/)

- PPC Land / Google Ads Help · 2026-11-29T08:39:13Z · age_hours=5 · 🎨 创意广告 · 延伸参考：官方页至少 8 月已在，不是 48h 内新政策
- 官方帮助页 About the Book Appointment conversion goal（answer/17199940）写明医疗广告不得使用预约链接或预约目标。PPC Land 11/29 的稿指出该页至少在 2026-08-28 就已存在，并非本窗新开关。

### 6. [PPC Land 转述：有优化师称 8/17 竞价变更后 Performance Max 出问题的频率大约高了 10 倍](https://ppc.land/googles-automated-campaigns-break-10x-more-often-since-august-ppc-lead-says/)

- PPC Land · 2026-11-29T08:18:09Z · age_hours=6 · 🎨 创意广告 · 延伸参考：个人观察，非官方变更
- Benjamin Wenner 的 LinkedIn 个人观察（11/9 发帖）说，8/17 之后他负责的 PMax 出问题更频繁，上月 5 次、以前一季度才 1–2 次，并开始回头做标准 Shopping。PPC Land 11/29 写明这是单人陈述，没有账号名和完整样本，Google 也未在帖下回应。不能写成官方故障声明。

### 7. [Lenny’s Newsletter：Simon Willison 谈编程已经被解决，接下来做什么](https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do)

- Lenny’s Newsletter · 2026-11-29T13:31:32Z · age_hours=0 · 🤖 AI 前沿 · 延伸参考
- 11/29 的访谈面向开发者工作流，和卖家 30 分钟动作距离较远，作前沿延伸。

### 8. [SEJ / SEW：Google 把 404/410 指南写入 Search Central（与昨日选题同一事件）](https://www.searchenginejournal.com/google-404-guide-410-crawl-frequency/599287/)

- Search Engine Journal · 2026-11-27T20:26:24Z · age_hours=42 · 🛒 AI 电商自动化 · 延伸参考：与 11/28 选题同一事件
- 11/27 的媒体报道覆盖官方爬取错误指南：确认不是误删后，404/410 本身不伤害整站；不要把下线促销页 301 到首页造成 soft 404。昨日已做选题，今日不重复。

### 9. [SEJ：Promotion Mode 现支持标准 Shopping（与昨日选题同一事件）](https://www.searchenginejournal.com/google-adds-shopping-campaigns-to-promotion-mode-eligibility/599279/)

- Search Engine Journal · 2026-11-27T19:57:15Z · age_hours=42 · 🎨 创意广告 · 延伸参考：与 11/28 选题同一事件
- 英文帮助页已把标准 Shopping 列入 Promotion Mode。昨日已做过对着 Cyber Monday 的选题，今日不重复占位。

### 10. [Practical Ecommerce：Future Commerce CEO 谈 AI、品牌与信任](https://www.practicalecommerce.com/future-commerce-ceo-on-ai-brands-trust)

- Practical Ecommerce · 2026-11-27T14:16:50Z · age_hours=48 · 🛒 AI 电商自动化 · 硬窗口边缘或窗外延伸参考
- 11/27 对谈，补充 AI 购物与品牌信任背景，无新官方字段。

### 11. [PPC Land：Global Privacy Assembly 称现有隐私法已经适用于 AI agent](https://ppc.land/global-privacy-assembly-tells-ai-agent-makers-privacy-law-already-applies/)

- PPC Land · 2026-11-28T21:30:05Z · age_hours=16 · 🤖 AI 前沿 · 延伸参考：决议日期早于 48h
- 大会本身在 11/16–18，CNIL 11/20 发页，PPC Land 11/28 成文。不是新法，只是监管口径，作延伸。

### 12. [xAI Grok Bot changelog 仍停在 11/24 的 v1.3.0，本窗无新版本](https://x.ai/changelog/bot)

- x.ai changelog · 2026-11-24T00:00:00Z · age_hours=134 · 🤖 AI 前沿 · 硬窗口外延伸参考：确认无新版本
- 今日打开 https://x.ai/changelog/bot ，最新仍是 Nov 24, 2026 v1.3.0（Slack 交接、售罄 Notify me、组织域名限制等）。不升 D4 选题。

## 推文草稿

### 草稿 1 · 新闻翻译 · hook: X 刚发布/更新了，对你意味着三件事

A 11/29 Practical Ecommerce roundup cited a November 2026 Welo Badge check of 200+ U.S. and Canadian brand sites: 39% of product pages had no returns information, and 38% had no concrete delivery date.

That matters tomorrow because a large share of AI-assistant referrals already land on the product page, not a category page. The shopper often arrives to confirm a decision, not to start one.

Three things to do in the next 30 minutes:
1) Open the PDPs for the SKUs most likely to get holiday or AI-referred traffic.
2) Put the return rule and a concrete delivery date or cutoff on the page itself, not only in the footer.
3) Check that the stock status on the page matches what you can actually ship.

I opened the Practical Ecommerce article today. Do not treat the Welo figures as a new Google or Shopify rule, and do not invent a missing-rate for your own catalog if you have not checked it.

- tags: 🛒 AI 电商自动化, 🎨 创意广告
- reasoning: 对应今日选题 1。用了本期有效 Hook「X 刚发布/更新了，对你意味着三件事」。数字来自已打开的 Practical Ecommerce 正文。无震惊体，0 个感叹号。

### 草稿 2 · 反常识 · hook: 大部分人用 X 的方式是错的

Most people will read "AI shopping orders are up" this weekend and raise Cyber Monday budgets on that channel alone. That is the wrong move if you have not checked incrementality.

Practical Ecommerce today cited Enalitica work on 100,000+ stores: AI shopping’s share of orders had roughly quadrupled year over year, and nearly 90% of AI-referred orders came from first-time customers. Two practitioners quoted in the same piece, from Valtech and Criteo, said a strong conversion rate can just mean high intent. The comparison that matters is branded search, direct traffic, and total sales.

Shopify’s president also said on CNBC on Friday that agent-sourced sales were up about 3.3x. That was a live reading, without a published base, so it is not a reason to scale spend by itself.

In the next 30 minutes, export Black Friday-to-today orders by channel and put those four columns side by side. If only the AI-referred column looks good, wait before you add budget.

- tags: 🛒 AI 电商自动化, 🎨 创意广告
- reasoning: 对应今日选题 2。用了本期有效 Hook「大部分人用 X 的方式是错的」。3.3x 标明是直播读数。无荐股，0 个感叹号。

### 草稿 3 · 跨领域连接 · hook: 把 X 和 Y 连起来看

AI shopping agents are having a weekend, but the storefront permissions behind them are not consistent.

CNBC reported on Friday that Walmart and Sephora have opened up to agents, Coach and Gap allow browsing but not checkout, and Amazon has walled its site off — including blocks on Meta’s Muse and Grok Bot. A Billions Network audit also found Target sometimes blocking agents by accident. A Visa test cited in the same piece saw agents fail about 43% of shopping runs, and in more than half of those failures the agent bought the wrong item.

If you run your own site, the 30-minute job is not a trend thread. It is to confirm whether your bot or WAF rules currently allow checkout, allow browse only, or block — and whether a Black Friday rule is accidentally catching good traffic.

Do not treat Amazon’s wall as the default for a Shopify or DTC store, and do not try to work around it.

- tags: 🛒 AI 电商自动化, 🤖 AI 前沿
- reasoning: 对应今日选题 3，补 AI 前沿与电商访问策略。用了本期有效 Hook「把 X 和 Y 连起来看」。数字来自已打开的 CNBC 正文。无教人绕过 Amazon，0 个感叹号。

## 跨领域机会

- **AI 推荐落地 × 商品页确认信息**：Criteo 称超过 70% 的 AI 助手推荐直接落到商品页；Welo Badge 抽查里，不少品牌页仍缺退货信息和具体送达日期。这是同一条链：意图在对话里形成，站点只负责确认。网一前先补这两项，比再发一条 AI 购物很火更有用。
- **Agent 销售叙事 × 站点拦截现实**：Shopify 总裁把代理销售说成同比约 3.3 倍，同时 CNBC 写明 Amazon 在墙、部分零售商只允许浏览或会误伤，Visa 测试里失败率也不低。两边要一起看：渠道数字在涨，不代表你的结账路径对代理是通的，也不代表这些订单都是增量。

## 本周表现摘要

- period: 2026-11-22 ~ 2026-11-29
- insights: Typefully 不可用，本周没有曝光学习。昨日选题（Promotion Mode 支持标准 Shopping、404/410 退休页）均不复用。今日以 AI 购物在 Cyber Monday 前的商品页确认信息、增量对照和站点访问策略为主，宁缺毋滥出 3 条选题。Google 家族 0/2。D4=0。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- covered_topics: 见 daily_data.json（含昨日 Promotion Mode 与 404/410 选题，今日均不复用）

- published_this_week: Typefully MCP 不可用，已跳过 Step 1-3 的曝光学习；未改写 profile_recent.md。

## 系统建议

### info_sources

**promote**

- Practical Ecommerce（high）：11/29 长文提供可引用的 AI 购物观察和商品页缺失率，直接支撑今日两条硬题
- CNBC Tech（high）：11/27 购物 Agent 拦截报道有具体零售商分类和 Visa/Bain 数字，是第三条硬题原文
- PPC Land（长稿，非词条页）（medium）：11/29 补全了 Shopify 总裁黑五直播数字的来源和限制条件；需过滤当日大量 glossary 词条的伪造新时间戳

**demote**

- PPC Land RSS 词条/Decoded 页（high）：本轮 feed 把大量 glossary 短页标成当天新发（Conversion action、Ad Rank 等），会污染 48h 窗口，需按正文类型过滤
- PPC Times RSS、Shopify 主站 RSS、Amazon 官方 RSS（high）：本轮 404 或 SSL EOF，只能改打开页面；中文卖家源 RSS 仍 404
- Reddit RSS（high）：本轮再次失败，连续多日 0 条可核窗内帖

**add**

- Enalitica / StoreHero / Welo Badge 原报告页（待补稳定 URL）（medium）：今日关键数字来自 PEC 转述，下次应尽量打开原报告核对样本和方法
- CNBC Squawk / bfcm.shop 直播数字存档（medium）：Finkelstein 的分钟级销售数字会很快被完整 BFCM 汇总替换，值得固定一个核对入口
- Google Merchant Center for Agencies 帮助页 answer/16580507（low）：Ads opportunities 官方步骤在此，但功能并非本窗首发，作监测即可

### topic_library

**archive**: （无）

**add**

- AI 推荐订单的增量核对（品牌搜索/直接访问/总销量）（high）：PEC + IAB 蓝图本周反复出现，且卖家容易把高 CVR 误当成新需求
- 商品页退货与送达日期作为 AI 推荐落地的确认信息（high）：Welo Badge 缺失率 + Criteo 70%+ 直达商品页，是可重复的 30 分钟动作
- 购物 Agent 访问策略（允许结账 / 只浏览 / 拦截与误伤）（high）：零售商口径正在分裂，独立站需要固定核对项，而不是只写平台新闻


