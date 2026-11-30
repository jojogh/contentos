# ContentOS Daily Briefing -- 2026-11-30

- generated_at: 2026-11-30T14:32:41Z（America/New_York 周一场 / Cyber Monday）
- pass: monday-9am-ET-cyber-monday-no-BDC-post-researchy
- raw_material_count: 447（RSS 窗内去重 URL + 成功打开的官方/文章页；Typefully/Exa 跳过；Channel D 停用）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 11 · also: 12 · topics: 3 · drafts: 3

## 发布策略

今日是周一（America/New_York），也是 Cyber Monday，黑五周 11/19–11/30 的最后一天。市场快照抓取于约 2026-11-30T14:19:13.044Z（约早上 9:19 ET），其时美股字段均为 marketState=closed；NVDA 150.49（+0.7971%）/ SHOP 141.78（+6.2819%）/ TSLA 400（+5.2244%）/ GOOG 272.44（+0.5388%）应视为周五（11/27）收盘，不是周一开盘价（美股 9:30 ET 才开盘；周四感恩节休市，周五有交易）。BTC 约 58978.4（24h -1.09%），Crypto F&G=9（Extreme fear），CNN F&G=29（fear），btcScore=24（恐慌），ETF 每日净流入约 -389000000，近 6 日均为净流出。今日选题 3 条：PMax 创建时的 Display 预算分配、供应商 CSV 分批改写、代码生成可编辑海报；不复用昨日三条脊柱（商品页退货/送达、AI 推荐增量、Agent 拦截），也不复用 11/28 的 Promotion Mode 与 404/410。Adobe 黑五 131 亿与 AI 来源转化高 68% 只进 must_reads，不把高转化写成新需求。Google 家族今日 1/2。D4=0（xAI changelog 仍为 11/24 v1.3.0）。Channel D 停用。Typefully/Exa 不可用，未改写 profile_recent.md。未自动发帖，也未通知 xhs / x / wechat。采集：109 个 RSS（57 ok / 52 err），窗内去重 URL 417 条，另成功打开约 30 个官方或文章页；X search_news 本轮可用，但 Cyber Monday 关键词检索噪音很大，未把优惠转推计入素材。PPC Times、Shopify 主站/changelog RSS、部分官方 RSS 和中文卖家源、Reddit RSS 仍失败或无新窗内帖，已改打开页面核对。

## 今日选题

### 1. 新建 PMax 时先在 Budget 步骤给 Display 设低优先级并加上日预算百分比上限，不要以为改一下 High/Low 就够了

- theme_slug: `google-ads-pmax-channel-prioritization-display-cap-setup-1130`
- admission: a+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段, 商家数字
- angle: 本轮已打开 PPC Land 11/29 长文和官方帮助页 answer/18385152。创建流程里出现渠道优先级，最早是 Search Engine Roundtable 11/18 的截图，不是 Google 今天发的公告，帮助页也没写「已出现在创建屏」。今天仍值得做，是因为官方规则会决定你在网一新建或复制 PMax 时钱会不会真的离开 Display。30 分钟动作：1）若今天要新建 PMax，走到 Budget 步骤，把 Google Display Network（以及需要时的 search partners）设为 Low，再按平均日预算的百分比加预算分配；官方举例，1000 美元日预算设 5%，则目标是该渠道每天不超过约 50 美元。2）先看该活动是不是已经受预算限制：官方写明，tCPA/tROAS 在预算未受限时，渠道优先级几乎不改变花费，真正还起作用的是 Low 渠道上的百分比。3）不要指望把 YouTube 从 Search 里拆开，PMax 里它们同属 Google channels；也不要把 0% 当成硬墙，官方说这是 best-effort，偶尔可能超。已在跑的活动则到活动设置或账户默认里改，不必为了找这个控件而重建活动。同一屏幕上的 Promotion Mode 昨日已经写过，今日只点一下位置，不再当脊柱。
- reasoning: 命中 Admission (a)(c)：30 分钟可在新建或已有 PMax 上改渠道优先级和 Display 预算分配，且对应官方可改字段。platform_family: Google Ads（今日 1/2；UCP 条款只进 must_reads，不占第二条 Google 席位）。未与昨日 theme_slug（商品页退货/送达、AI 推荐增量、Agent 拦截）冲突，也不复用 11/28 的 Promotion Mode 脊柱。帮助页与 PPC Land 长文均已打开。宁缺毋滥。

### 2. 供应商 CSV 不要原样导入：先按店铺语气分批改写标题和描述，再在真实商品页校对

- theme_slug: `ai-rewrite-supplier-product-copy-batch-qa-1130`
- admission: a · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 商家数字
- angle: 本轮已打开 Practical Ecommerce 11/30 的操作文。核心判断不是「AI 能写文案」，而是同一份供应商标题和描述会被多家店使用，直接导入会让你的 listing 没有差异。30 分钟动作：1）先备份原 CSV，不要第一批就覆盖全库。2）把最多约 50 个商品交给 ChatGPT 或 Claude，写明店名、受众和语气；明确保留规格、价格、SKU、选项和图片链接，禁止编造认证、功效或包装细节；标题用独特的 4–5 个词，避免 Premium 和堆砌。3）导入后（覆盖已有商品才勾选 Overwrite products with matching handles）在桌面和手机打开真实 PDP，核对标题、要点和规格，有问题在同一对话里改文件，再进行下一批。文中以 Shopify 为示例，同样适用于其他平台；这不是 Shopify 后台新开关。
- reasoning: 命中 Admission (a)：30 分钟可完成一批 listing 改写和商品页校对。platform_family: 自有站 listing（文中 Shopify CSV 仅为示例，不占 Shopify 后台功能配额，也不复用 11/24 checkout 开关）。与昨日 PDP 退货/送达日期不是同一 slug：今日改的是标题和描述差异化，不是确认信息字段。

### 3. 做海报和广告版式时，先让模型出可编辑的 SVG/HTML，再改文案和数字，而不是只在位图模型里反复重绘

- theme_slug: `code-driven-svg-ad-creative-not-bitmap-only-1130`
- admission: a · heat: medium · format: 方法论
- tracks: 🎨 创意广告, 🤖 AI 前沿
- tags: 创意工作流
- angle: 本轮已打开 Simon Willison 11/28 的文章。他的方法很具体：用 Gemini 4 Neon 这类能写代码的模型生成 SVG 海报，然后直接改文件里的文字、间距和图形；数字要自己核对。30 分钟动作：1）选一个今天还在推的主力 SKU 或一条网一卖点，只用已核实的价格和功能。2）让模型先输出 SVG 或 HTML 海报/主图文字层，而不是一张锁死的位图。3）在编辑器或代码里改标题、不实的形容词和排版，再导出。商品实拍、场景图仍可用位图模型；不要把这篇文章写成某个模型刚发布，也不要引用文中未核对的产品参数。
- reasoning: 命中 Admission (a)：30 分钟可产出并改好一张可编辑的广告/海报文字层。platform_family: 创意生产（非 Google/Shopify/Amazon 广告平台家族）。不是设计工具游行：有明确的「代码输出 → 人工改文案」闭环，且服务于广告或活动页。未与本周已有 slug 冲突。D4=0。

## 今日必看

### 1. [Adobe：美国黑五线上销售 131 亿美元（+11.1%），AI 来源访问转化高 68%；官方预计网一将超过 150 亿美元](https://business.adobe.com/resources/holiday-shopping-report.html)

- event_id: `adobe-analytics-bf-2026-13-1b-ai-conversion-1128` · Adobe Digital Insights / CMSWire · 2026-11-28T17:38:25Z · age_hours=44 · 🛒 AI 电商自动化
- 本轮打开了 Adobe 官方 Holiday Shopping Report 和 CMSWire 11/28 对 Adobe Analytics 黑五终值的转述。官方页写明：美国黑五线上销售 131 亿美元（同比 +11.1%），并预计 Cyber Monday 将超过 150 亿美元，可能成为首个突破该门槛的单日。CMSWire 引 Adobe 周六发布的终值：AI 聊天服务或 AI 浏览器点进来的访问，转化比非 AI 流量（社交、付费搜索等）高 68%（2025 年黑五为 38%），AI 来源访问同比 +100%（略高于 9 月预测的 95%），单次访问收入高 126%，加购意愿高 61%，停留时间高 84%，浏览页数高 43%，跳出低 51%；全美线上销售也高于 Adobe 先前 129 亿美元的预测。Adobe 的口径是「从外部 AI 服务点到零售站」，不含零售商自建助手。CMSWire 提醒 Adobe 未公布 AI 来源占总访问的份额，高转化的小渠道未必比搜索/社交的小幅提升带来更多收入。官方页另有一条洞察：69% 的人表示，在 AI 助手帮助下买到的商品更不愿意退货。不要把 68% 写成今日新规，也不要把它当成已证实的增量需求——这和昨日「先对照品牌搜索/直接访问/总销量」是同一提醒，今日不升为选题脊柱。CMSWire 还写 Adobe 预测网一 151 亿美元（同比 +6.2%），并称周一早上还会再更新；本轮以官方页「超过 150 亿美元」为主，151 亿仅作转述。
- 补充：[CMSWire 11/28 17:38 UTC：逐项列出 68%/126%/61% 等黑五终值，并提醒样本与口径限制](https://www.cmswire.com/digital-experience/who-won-black-friday-conversions-ai-in-a-landslide/)
- 补充：[TechTimes 11/30 06:04 ET 亦转述同一组 Adobe 黑五数字](https://www.techtimes.com/articles/331795/20261130/black-friday-online-sales-hit-131-billion-ai-referred-visits-turn-sales-68-more-often.htm)

### 2. [Google Ads：新建 Performance Max 的预算步骤现可设置渠道优先级，并用日预算百分比限制 Display 花费](https://ppc.land/google-ads-lets-new-performance-max-campaigns-limit-display-spend-at-setup/)

- event_id: `google-ads-pmax-channel-prioritization-display-cap-setup-1129` · PPC Land / Google Ads Help · 2026-11-29T17:27:27Z · age_hours=21 · 🛒 AI 电商自动化
- 本轮打开了 PPC Land 11/29 长文，并打开了官方帮助页《About channel prioritization and budget allocation》（answer/18385152）。PPC Land 写的是新建 PMax 的 Budget 步骤现在能直接设置两项本来多在活动已创建后才出现的控制：渠道优先级（channel prioritization）和 Promotion Mode。渠道优先级本身不是今天才有的功能（官方写明在 Search、Shopping、PMax、Demand Gen 上逐步放开；Search Engine Roundtable 11/18 已有创建流程截图），Google 也没有单独发公告说明「搬到了创建页」。对今天仍有用的是官方规则本身：默认所有渠道都是 High；PMax 里 Search/YouTube/Maps/Gmail/Discover 捆成 Google channels，只有 Search partners 和 Display Network 能单独分级；预算分配按活动「平均日预算」的百分比计算，不是按实际花费的百分比，而且是 best-effort，不保证不超；设为 0% 时官方写「Google won't spend on that channel」。更关键的一句：若活动使用 tCPA/tROAS 且不受预算限制，渠道优先级几乎不改变花费分配，真正还起作用的是 Low 渠道上的预算分配百分比。不要把这件事写成 Google 今天新发布，也不要和 11/28「标准 Shopping 可排 Promotion Mode」那条脊柱混成同一题。
- 补充：[官方帮助页：渠道优先级与预算分配的计算方式、软上限、以及 tROAS 在预算未受限时优先级几乎不起作用](https://support.google.com/google-ads/answer/18385152)
- 补充：[同一创建屏上的 Promotion Mode 帮助页（11/28 已作选题，今日只作对照，不复用脊柱）](https://support.google.com/google-ads/answer/18111661)

### 3. [Merchant Center：UCP 结账条款标题已覆盖美国、加拿大、澳大利亚和英国，但入驻说明仍写美国先滚、澳加要到明年](https://support.google.com/merchants/answer/17515932?hl=en)

- event_id: `google-ucp-checkout-terms-uk-ca-au-1129` · Google Merchant Center Help / PPC Land · 2026-11-29T08:37:19Z · age_hours=29 · 🛒 AI 电商自动化
- 本轮打开了官方帮助页《Universal Commerce Protocol Checkout Terms of Service (US, Canada, Australia, and United Kingdom)》（answer/17515932），标题已把四国写在一起。PPC Land 11/29 指出条款范围从仅美国扩到这四国，但没有给出 Buy 按钮在新市场的生效日。本轮同时打开入驻说明页（answer/16992327），正文仍写：Merchant Center 入驻「gradually rolling out in the U.S., with Australia and Canada to follow next year」，FAQ 同样没有把英国写入滚动时间表。也就是说，条款页和入驻页此刻并不一致。对卖家而言，这还不是「英国/加拿大/澳大利亚今天能开 Buy 按钮」；若在这些市场有货，可以先核对 Merchant Center 是否仍保持良好状态、免费商品信息是否获批、退货政策是否写了 return cost / return speed 和完整政策链接，并看 UCP 技术实现与兴趣表单，但不要把条款标题写成已经开售。
- 补充：[PPC Land 11/29：条款已列四国，但 Buy 按钮无日期，且部分帮助页仍未写入英国](https://ppc.land/google-adds-the-uk-canada-and-australia-to-its-ai-checkout-terms/)
- 补充：[官方入驻说明仍写美国先滚，澳加明年，未给英国时间表](https://support.google.com/merchants/answer/16992327?hl=en)

### 4. [Practical Ecommerce：不要把供应商 CSV 原样导入，先按店铺语气分批用 AI 改写标题和描述，再校对商品页](https://www.practicalecommerce.com/use-ai-to-rewrite-supplier-product-copy)

- event_id: `pec-ai-rewrite-supplier-product-copy-1130` · Practical Ecommerce · 2026-11-30T11:42:38Z · age_hours=2 · 🛒 AI 电商自动化
- Practical Ecommerce 11/30 的 Ani Nandi 写道：供应商往往会把同一份标题、描述和图片发给多家店铺，直接导入会让你的店和别人几乎一样。文中给出可执行循环（示例是 Shopify，也适用于 WooCommerce 等）：把 CSV 交给 ChatGPT 或 Claude，写明店名、受众和语气；保留功能、材料、规格、价格、SKU、选项和图片链接，不编造认证或功效；标题写成独特的 4–5 个词，并避免「Premium」；描述用 200–250 词的 HTML 结构（短标题、导语、要点、适用场景、仅核实过的规格、结尾），价格不要写进描述；每批约 50 个商品，先备份原 CSV，导入时若是覆盖已有商品再勾选 Overwrite products with matching handles；导入后在桌面和手机上打开真实商品页核对，有问题回到同一对话改文件，再进行下一批。这是 listing 方法论，不是平台新开关。

### 5. [Search Engine Watch：Bing AI Overviews 开始给自然产品结果加「Best overall」一类短标签，同日还观察到赞助商品轮播](https://searchenginewatch.com/bing-ai-overviews-add-usp-style-labels-to-organic-products/)

- event_id: `bing-ai-overviews-usp-labels-organic-products-1130` · Search Engine Watch · 2026-11-30T09:43:34Z · age_hours=4 · 🎨 创意广告
- Search Engine Watch 11/30 报道，作者搜索「headphones」时，Bing AI Overviews 里的自然产品结果带有「Best overall」「Excellent」「Best for comfort」这类短标签。同日另一篇观察写到，AI Overview 里也出现了带图片、名称、价格和零售商信息的赞助商品轮播。两篇都是搜索结果观察，不是 Microsoft Advertising 官方帮助页上的新开关，也没有写出卖家可以改的具体 feed 字段。不要把它写成「只要在标题里写 USP 就能换到标签」，也不要当成今天必须打开的广告产品。适合作为 Microsoft 购物/AI Overview 的窗内信号。
- 补充：[同日观察：Bing AI Overview 内出现赞助商品轮播广告](https://searchenginewatch.com/bing-ai-overview-gains-product-carousel-ads/)

### 6. [Simon Willison：用代码生成的插画（SVG/HTML）比纯位图模型更好改，并演示 Gemini 4 Neon 出海报](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

- event_id: `simonw-code-driven-ai-illustrations-1128` · Simon Willison · 2026-11-28T17:45:40Z · age_hours=44 · 🎨 创意广告
- Simon Willison 11/28 写道，2026 下半年的前沿文本模型在视觉推理和设计上明显更好；若让模型用代码生成 2D 图像（尤其是 SVG），随后可以直接改文字、间距和图形，而不必在位图模型里反复「再变一次」。他在 AI Studio 用 Gemini 4 Neon 迭代了一张 Kakapo 保护项目的 SVG 海报，并强调数字是模型检索后他核对过的。文章也提到编码代理还可以产出 HTML/CSS、Canvas、Blender 脚本等。对广告创意的含义是：锁文案和版式时，代码输出往往比纯生图更好改；商品实拍仍可用位图模型。这不是模型发布稿，而是可执行的制作方法。

### 7. [Import AI 483：Google 自愈数据中心、自主电气工程，以及 AI 与科学方法](https://importai.substack.com/p/import-ai-483-googles-self-healing)

- event_id: `import-ai-483-1130` · Import AI · 2026-11-30T13:31:36Z · age_hours=1 · 🤖 AI 前沿
- Jack Clark 的 Import AI 第 483 期于 11/30 发出，本期标题覆盖 Google 的自愈数据中心、自主电气工程，以及 AI 与科学方法。这是窗内可核的 AI 前沿通讯，没有卖家后台开关，进入必读作为基础设施与研究方向的背景，不升选题。

### 8. [The Information：DeepSeek 委托对其模型做 AI 安全评估](https://www.theinformation.com/briefings/deepseek-commissions-ai-safety-assessment-model)

- event_id: `deepseek-commissions-ai-safety-assessment-1130` · The Information · 2026-11-30T10:06:09Z · age_hours=4 · 🤖 AI 前沿
- The Information 11/30 简报称 DeepSeek 委托对其模型进行 AI 安全评估。本轮只核到标题与时间戳，未打开付费正文，细节以原文为准，不当作已核实的评估结论。属窗内前沿信号，不升选题。

### 9. [TechCrunch：Google 将用短信验证来解除自动锁定的账户](https://techcrunch.com/2026/11/30/google-to-roll-out-sms-verification-to-resolve-automated-account-locks/)

- event_id: `google-sms-verification-automated-account-locks-1130` · TechCrunch · 2026-11-30T14:07:49Z · age_hours=0 · 🤖 AI 前沿
- TechCrunch 11/30 报道 Google 将推出短信验证，用于解决自动触发的账户锁定。本轮未把它读成 Google Ads 后台的新开关，也可能只涉及消费者 Google 账户恢复。没有卖家字段级动作，只作成必读背景，避免误写成广告账户解封流程。

### 10. [PPC Land：全球隐私大会对 AI agent 厂商表示，现有隐私法已经适用](https://ppc.land/global-privacy-assembly-tells-ai-agent-makers-privacy-law-already-applies/)

- event_id: `gpa-privacy-law-already-applies-ai-agents-1128` · PPC Land · 2026-11-28T21:30:05Z · age_hours=41 · 🤖 AI 前沿
- PPC Land 11/28 报道 Global Privacy Assembly 对 AI agent 厂商的表态：现有隐私法已经适用，并不需要等一部全新的「agent 法」才开始合规。没有给出某个广告平台今天必须改的开关，但对购物代理、站内追踪和跨站身份是窗内政策信号，进入必读，不升选题。

### 11. [Stratechery：Agentic Commerce 与购物车如何被构造](https://stratechery.com/2026/agentic-commerce-and-cart-construction/)

- event_id: `stratechery-agentic-commerce-cart-construction-1130` · Stratechery · 2026-11-30T11:00:00Z · age_hours=3 · 🛒 AI 电商自动化
- Stratechery 11/30 刊出《Agentic Commerce and Cart Construction》。本轮成功抓到页面，但正文有会员墙，未能核对全部论证，只把标题和主题记为窗内交叉信号：购物代理真正改的是车里有什么、谁来组车，而不只是多一条推荐链接。不凭未打开的段落写数字或结论，不升选题。

## 延伸阅读

### 1. [PPC Land 写 Google Ads 禁止医疗活动使用 Book Appointment 转化目标——帮助页至少从 8 月就在，不是今天新禁令](https://ppc.land/google-ads-bans-healthcare-campaigns-from-its-appointment-booking-goal/)

- PPC Land · 2026-11-29T08:39:13Z · age_hours=29 · 🛒 AI 电商自动化 · 延伸参考：功能本身更早，不是今日新规
- PPC Land 11/29 长文讨论 Book Appointment 目标可汇总合作伙伴、网站和来电预约，但帮助页写明 healthcare campaigns 不能用。文中也说明该页至少在 2026-08-28 就已被记录，不是 48h 内新上的禁令。对跨境电商卖家通常不构成今日动作。

### 2. [PPC Land：有优化师称 Google 自动化广告活动自 8 月以来出问题的频率约高 10 倍](https://ppc.land/googles-automated-campaigns-break-10x-more-often-since-august-ppc-lead-says/)

- PPC Land · 2026-11-29T08:18:09Z · age_hours=30 · 🛒 AI 电商自动化 · 延伸参考
- 这是从业者观察，不是 Google 官方事故说明，也没有可核的平台字段变更。网一当天若自动化活动异常，仍应先查预算、转化追踪和渠道花费，而不是把 10 倍当成官方统计。

### 3. [Amazon 推出 AI 原生日志、表格和幻灯片应用，对标 Microsoft 与 Google](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/)

- TechCrunch · 2026-11-30T13:47:50Z · age_hours=0 · 🤖 AI 前沿 · 延伸参考
- TechCrunch / The Verge / CNBC 11/30 报道 AWS 推出 Quick 文档、表格和幻灯片类应用。这是办公套件竞争，不是 Seller Central 或 Amazon Ads 的新字段，不升选题。

### 4. [SEJ：有新的 Google 文档在讨论 AI 搜索如何给网页排序](https://www.searchenginejournal.com/googles-new-documentation-shows-how-ai-search-ranks-web-pages/599343/)

- Search Engine Journal · 2026-11-30T09:20:31Z · age_hours=5 · 🎨 创意广告 · 延伸参考：待逐句对照官方文档
- Search Engine Journal 11/30 报道 Google 新文档涉及 AI 搜索如何排序网页。本轮未把该文每一条官方措辞核对到帮助页原文，先作延伸，避免在未逐句对照前写成可改的排名开关。

### 5. [SEJ：购物 Agent 开始下单，网站为 2027 该准备什么](https://www.searchenginejournal.com/ai-shopping-agents-are-starting-to-buy-what-websites-need/598647/)

- Search Engine Journal · 2026-11-30T13:00:48Z · age_hours=1 · 🛒 AI 电商自动化 · 延伸参考：与 11/29 选题相邻，不复用脊柱
- 11/30 的前瞻稿，和本周已写过的商品页确认信息、站点访问策略、增量核对重叠较多。若要做动作，仍以昨日三条核对清单和今日 Adobe 口径限制为准，不把 2027 展望升成新脊柱。

### 6. [Shopify 后台 changelog 仍无 11/25 之后的新帖；开发者 changelog 窗内最新仍是 11/27 的 storeAvailability 参数](https://changelog.shopify.com/)

- Shopify Changelog · 2026-11-25T17:00:00Z · age_hours=117 · 🛒 AI 电商自动化 · 延伸参考：页面已打开，无新窗内条目；11/25 日期本身已出 48h 窗口
- 本轮打开 changelog.shopify.com，可见最近条目仍是 11/25 的拒付/Agentic 证据与员工通知（11/26 已作选题），以及 11/23 的 ChatGPT agentic checkout 管理（11/24 已作选题）。shopify.dev/changelog 窗内最新仍是 11/27 的 physicalStorefront 参数。今日没有新的 Shopify 官方开关可升题。

### 7. [x.ai Grok Bot changelog 仍为 11/24 的 v1.3.0，无新版本](https://x.ai/changelog/bot)

- x.ai changelog · 2026-11-24T00:00:00Z · age_hours=158 · 🤖 AI 前沿 · 延伸参考：版本未更新，已出 48h，仅作核验记录
- 本轮打开 x.ai/changelog/bot，最新仍是 November 24, 2026 的 v1.3.0（补货 Notify me、Slack 交接、组织域名限制等）。与 11/26 选题为同一版本，今日 D4=0，不复用脊柱。

### 8. [Search Engine Watch：Google 在向用户征求 AI Mode 通知的反馈](https://searchenginewatch.com/google-asks-users-for-feedback-on-ai-mode-notifications/)

- Search Engine Watch · 2026-11-30T12:14:05Z · age_hours=2 · 🎨 创意广告 · 延伸参考
- 11/30 的产品观察，属于搜索用户体验，没有 Merchant Center 或 Ads 的可改字段，作延伸。

### 9. [Lenny's Newsletter：用 Gemini 4 Neon 和 Claude Opus 5.5 的 5 个 AI 视频工作流](https://www.lennysnewsletter.com/p/my-ai-video-stack-5-workflows-with)

- Lenny's Newsletter · 2026-11-30T13:04:13Z · age_hours=1 · 🎨 创意广告 · 延伸参考：正文未完全打开
- 11/30 通讯标题指向视频工作流，与创意广告相关。本轮页面有订阅墙，未能核对步骤和模型能力表述，不引用具体流程，也不升选题。

### 10. [Adobe 官方假期报告另记：AI 流量假期同比预期约 130%，感恩节当天加速到 163%；BNPL 花费同比多 13 亿美元](https://business.adobe.com/resources/holiday-shopping-report.html)

- Adobe Digital Insights · 2026-11-28T17:38:25Z · age_hours=44 · 🛒 AI 电商自动化 · 延伸参考：与主条目同一报告的其他数字
- 同一官方报告页上的补充数字，主条目已写黑五 131 亿与网一展望。这里只保留其余可引用口径，避免和 68% 转化抢同一条 must_read 名额。感恩节 163% 是官方页对 AI-driven visit 增速的表述，不是今日新抽样。

### 11. [Anthropic 否认 Claude 被「训练去破坏工作」（11/28，昨日已读）](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)

- TechCrunch · 2026-11-28T20:45:00Z · age_hours=41 · 🤖 AI 前沿 · 延伸参考：昨日已写入 must_reads
- TechCrunch 11/28 报道仍在 48h 内，昨日已作必读。今日不重复占选题，仅作延伸以免重复叙述。

### 12. [OpenAI 就商业秘密纠纷反诉 Apple（11/28，昨日已读）](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/)

- TechCrunch · 2026-11-28T17:46:47Z · age_hours=44 · 🤖 AI 前沿 · 延伸参考：昨日已读
- 窗内仍有效的前沿司法信号，昨日已读，今日不重复展开。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

New Performance Max campaigns now show channel prioritization in the Budget step. Google has not blogged the new placement.

Three checks before you publish today:
1. Set Display (and search partners, if needed) to Low, then cap them as a % of average daily budget — not of actual spend.
2. If your tROAS campaign is not budget-limited, the High/Low ranking barely moves money. The % cap is the real lever.
3. YouTube stays bundled with Search. 0% is best-effort, not a hard wall.

Official help: About channel prioritization and budget allocation.

- tags: 🛒 AI 电商自动化
- reasoning: 用本周有效 Hook「新闻翻译型」把官方规则收成三条可执行检查，并写明这不是今日公告、0% 不是硬墙。与 11/28 Promotion Mode 草稿区分：今日只讲 Display/渠道花费杠杆。

### 草稿 2 · 方法论 · hook: 大部分人用 X 的方式是错的

Most stores still drop the supplier CSV straight into Shopify.

The supplier likely sent the same titles, descriptions, and images to every merchant on that line. Your store ends up looking like theirs.

A workable loop: back up the file, rewrite 50 products at a time in your voice, keep specs, prices, SKUs, and image links untouched, then QA the real PDPs on desktop and mobile before the next batch.

Do not assume the export is clean.

- tags: 🛒 AI 电商自动化, 🎨 创意广告
- reasoning: 用本周有效 Hook「反常识型」直接给 listing 操作循环，不吹工具，也不把 Shopify 写成新功能发布。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

I stopped iterating ad posters only inside image models.

If a code-capable model writes the layout as SVG or HTML, you can fix the headline, spacing, or a bad claim in the file — no 'vary this image' lottery.

For one hero SKU today: generate the typography layer in code, edit the text yourself, and keep every number you can source. Bitmap models are still useful for product photos. They are a worse place to lock copy.

- tags: 🎨 创意广告
- reasoning: 用本周有效 Hook「跨领域连接型」把 Willison 的代码生成方法和广告版式改稿连起来，遵守不编造、不震惊体。

## 跨领域机会

- **Adobe 黑五高转化 × 昨日增量核对**：Adobe 给出 AI 来源访问转化高 68%、单次访问收入高 126%，官方还写 69% 的人表示在 AI 助手帮助下购买的商品更不愿意退货。这可以解释为什么商品页确认信息和文案差异在今天更值钱，但不能单独用来加网一预算。昨日的对照（品牌搜索、直接访问、总销量）仍然成立；Adobe 自己也没公布 AI 来源占总访问的份额。
- **可编辑 SVG 海报 × 商品实拍**：代码生成的 SVG/HTML 适合锁文案、价格和版式，位图模型更适合商品实拍和场景。网一如果还要出一张主图或活动海报，不要把两件事交同一条「再变一次」的生图流程。

## 本周表现摘要

- period: 2026-11-24 ~ 2026-11-30
- insights: Typefully 不可用，本周没有曝光学习。昨日三条选题（商品页退货与送达、AI 推荐增量、Agent 拦截）均不复用。今日是 Cyber Monday，硬题落在 PMax 的 Display 预算杠杆、供应商 listing 差异化和可编辑创意版式。Google 家族 1/2。D4=0。Adobe 黑五数字只作 must_reads，避免把高转化写成新需求。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- covered_topics: 见 daily_data.json（含昨日三条选题与 11/28 Promotion Mode、404/410，今日均不复用）

- published_this_week: Typefully MCP 不可用，已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- PPC Land（长稿，非词条页）（high）：11/29 PMax 创建步骤和 UCP 条款两篇长文都引出了可打开的官方帮助页，是今日一条硬题的主燃料
- Adobe Digital Insights / CMSWire（high）：官方假期报告加 11/28 终值转述，提供可引用的黑五 131 亿和 AI 来源转化口径
- Practical Ecommerce（high）：11/30 listing 操作文给出可执行的分批改写和校对循环

**demote**

- PPC Land RSS 词条/Decoded 页（high）：本轮 feed 仍把大量 glossary 短页标成当天新发，需按正文类型过滤
- PPC Times RSS、Shopify Changelog RSS、部分官方 RSS、中文卖家源 RSS（high）：本轮失败或无新窗内帖，只能改打开页面；Reddit RSS 仍 0 条可核窗内帖
- X 关键词检索 Cyber Monday（medium）：本轮被优惠转推淹没，官方账号几乎无实质更新，不适合作为主采集通道

**add**

- Adobe Holiday Shopping Report（business.adobe.com/resources/holiday-shopping-report.html）（high）：假期数字的第一手页，建议固定监测，不要只靠转述
- Google Ads Help answer/18385152（channel prioritization）（high）：创建屏可能继续领先文档，值得每次 briefing 打开原文而不是只看二手稿
- Search Engine Watch（Bing AI Overviews）（medium）：连续观察到 USP 标签和赞助商品轮播，可补 Microsoft 家族的窗内形态变化

### topic_library

**archive**: （无）

**add**

- PMax 渠道优先级与 Display 日预算百分比（含创建步骤）（high）：官方规则已可执行，且与「是否受预算限制」强相关，会反复出现在旺季建活动场景
- UCP/AI checkout 条款覆盖国家 vs 入驻滚动时间表（high）：帮助页之间已出现不一致，需要单独跟踪，而不是写成「已在英加澳上线」
- 代码生成可编辑广告版式（SVG/HTML）与位图实拍分工（medium）：有 30 分钟动作，且能把前沿模型能力翻译成创意生产步骤


