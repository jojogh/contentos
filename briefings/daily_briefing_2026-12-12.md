# ContentOS Daily Briefing -- 2026-12-12

- generated_at: 2026-12-12T15:00:00Z（America/New_York 周六场）
- pass: saturday-9am-ET-no-BDC-post-researchy
- raw_material_count: 538（RSS/Atom 主列表 48h 窗内去重条目 235（25 个源成功；失败：SERoundtable 连接关闭、ShopifyBlog/MarketplacePulse/GoogleDevelopers/xAI/Lengow/BigCommerce 404、Emarketer 403、Helium10 500）；补充 RSS（feeds2）：Shopify changelog 窗内 2、Google 博客 15、MarTech 4、Amazon Science 2，其余失败；网页列表：雨果跨境 /news（20 条）、AMZ123 快讯（124 条 /kx）、360KJT 英文新闻（最新仍 12/11）、SERoundtable 首页、Shopify changelog 网页、Grok Bot changelog 网页（最新 1.11.1，Dec 11）、Grok Bot 商家页、亿邦动力首页；本轮请求文章/官方页 58 个（57 个成功取到正文；2 个 AMZ123 首次 SSL 失败后重试成功，SocialMediaToday 403）；X 公开搜索 4 次（Grok Bot 25 条、电商卖家 25 条、Grok Bot/Point and Chat 25 条、@bot 原创 2 条）；Day1 Global 市场快照 2 个接口；含重叠，不是独立事件数。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=1
- must_reads: 20 · also: 14 · topics: 5 · drafts: 3

## 发布策略

今日是周六（America/New_York），适合发合规清单、成本账和周末可完成的配置清单。市场快照抓取于 2026-12-12T14:14:25.577Z（约早上 9:14 ET），美股字段 marketState=closed：NVDA 127.53（1.56%）/ TSLA 349.17（0.37%）/ SHOP 161.28（10.31%）/ GOOG 264.80（-1.32%）；S&P 500 7066.17（0.28%），VIX 23.25（-11.36%）。BTC 约 48004（24h 3.24%），Crypto Fear & Greed=4（Extreme fear），CNN Fear & Greed=24（extreme fear），btcScore=16（恐慌）。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/11）选题（TikTok Shop 东南亚 listing 信息一致性、Amazon 日本站锂电池证明、Amazon 品牌供应链文件、Google UCP × YouTube 广告结账、Grok Bot 商家页）今日均未复用；12/7–12/10 选题脊柱也未复用。Grok Bot changelog 最新为 1.11.1（Dec 11，含 1.11.0；前一日还有 1.10.2），作为 D4 选题，d4_count=1。亚马逊欧洲站 2027 FBA 费用方案 12/4 已报道，今日只放延伸阅读。pending/ 根目录均为 11 月初旧条目，未自动提升。未自动发帖，也未通知任何人。

## 今日选题

### 1. 美国 IOR 新规有了 4 个月缓冲期：2027/1/5 生效不变，到 5/5 前不合规申报只警告不拒收——30 分钟问清货代三件事：谁是进口商、是不是美国 IOR、报关行有没有 CTPAT

- theme_slug: `cbp-foreign-ior-buffer-broker-ctpat-check-1212`
- admission: c · heat: high · format: 避坑指南
- tracks: 🛒 AI 电商自动化
- tags: 合规, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事 / 大部分人用 X 的方式是错的
- angle: AMZ123 / 亿邦动力 12/12：CBP 发布 CSMS #70652318，外国 IOR 新规 2027/1/5 生效日不变，但到 2027/5/5 前 ACE 对不合规申报只发警告、不直接拒收；过渡期 CTPAT-Certified 或 Validated 的持牌美国报关行都可临时代外国 IOR 申报。美国 IOR 须有真实办公地点和运营资产、至少 51% 股权由美国公民或永久居民持有。30 分钟动作：①问货代每条线路用谁作进口商（IOR）；②确认该 IOR 是美国 IOR 还是外国 IOR；③问报关行的 CTPAT 状态（Certified / Validated / 无）及是否会补申请；④把 1/5 和 5/5 两个日期写进备货计划。缓冲不等于取消，别把警告期当无风险期。
- reasoning: 命中 Admission (c)：海关规则的执行安排改变，涉及进口申报主体与报关行资质这两个申报字段/合作方选择；5/5 后不合规货物会被拒收。platform_family: 美国海关/跨境物流（非 Amazon 等平台家族）。配额：非 MCP。跨日去重：11/20 曾以原规则（境外 IOR 须 CTPAT）为选题，今日是 12/11 新发布的缓冲期安排，属 compliance 新进展；reasoning 记 reuse_ok: compliance。来源偏向：卖家运营源 AMZ123 / 亿邦 / 雨果跨境，加权。

### 2. Wildberries 主图 A/B 测试审核通过当天就能开：拿 2–3 张主图候选，给一款主推新品当天开测；开了视频自动播放的商品也能参加

- theme_slug: `wildberries-main-image-ab-test-same-day-launch-1212`
- admission: a · heat: high · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 素材, listing
- hooks: 实测了 X，结果… / X 刚发布/更新了，对你意味着三件事
- angle: AMZ123 / 雨果跨境 12/12：Wildberries 升级主图 A/B 测试，商品卡片审核通过后（通常 2 小时内）当天即可启动，此前要等一天；开启视频自动播放的商品卡片现在也能参加，开启时买家看到视频，未开启时做主图测试；系统默认设置测试日期并在审核通过后自动启动。30 分钟动作：挑一款主推或新品，准备 2–3 张只改一个变量（背景、卖点文字、使用场景）的主图；在卖家后台「A/B测试」板块确认测试日期和是否自动启动；记录当前点击/转化作基线，测试结束后再决定换哪张。
- reasoning: 命中 Admission (a)：30 分钟内可在素材/listing 上启动一次主图测试。platform_family: Wildberries。配额：Wildberries 家族第 1 条；非 MCP；补位本周覆盖不足的素材方向。跨日去重：近 7 日 topics 无 Wildberries 相关 slug。

### 3. UPS 12/21、FedEx 1/4 起调附加费：UPS 住宅配送附加费涨 9.2%，超尺寸最低计费重量 40→50 磅——30 分钟按订单邮编和包裹尺寸，重算自发货商品的单件运费

- theme_slug: `ups-fedex-2027-surcharge-self-fulfilled-shipping-cost-1212`
- admission: b · heat: medium · format: 成本账
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 成本账
- hooks: 把 X 和 Y 连起来看 / 大部分人用 X 的方式是错的
- angle: AMZ123 12/11：UPS 和联邦快递明年上调住宅配送及包裹处理附加费，部分企业包裹运输成本涨幅可能超过两家 5.9% 的基准费率。UPS 把超尺寸包裹最低计费重量从 40 磅上调到 50 磅，住宅配送附加费涨 9.2%；FedEx 把 2533 个邮编划入更高收费价区。新费率分别于 2026/12/21 和 2027/1/4 生效。30 分钟动作：导出近 30 天自发货订单，按承运商、收件邮编、包裹重量和尺寸分组；标出落在 FedEx 新价区邮编、以及重量在 40–50 磅之间的超尺寸包裹；用新附加费重算单件运费，再决定是否调价、换承运商或改包装尺寸。
- reasoning: 命中 Admission (b)：承运商附加费变化直接影响自发货单件履约成本，数字可指向 AMZ123 报道（9.2%、40→50 磅、2533 个邮编）。platform_family: 物流承运商（UPS/FedEx）。配额：非 MCP。跨日去重：近 7 日 topics 无此 slug；12/11 must_reads 的 Amazon Shipping 涨价是另一承运服务。

### 4. Wildberries 2027/1/1 起要把 22% 增值税算进售价：先把 WB 在售商品按 ≤200 欧元和 >200 欧元分组，逐个重算含税价和毛利

- theme_slug: `wildberries-vat-22-price-margin-recalc-1212`
- admission: b+c · heat: medium · format: 成本账
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 合规, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: AMZ123 12/11：Wildberries 目前作为税务代理从买家付款中扣缴增值税；2027/1/1 起卖家须自行把 22% 增值税计入商品价格，买家看到的是含税价。价格不超过 200 欧元的商品按 2027/1/1 起支付的订单适用，超过 200 欧元的以进口报关日期为准；财务报告明细新增“代理增值税扣缴”列。30 分钟动作：导出 WB 在售商品价格表，按 ≤200 欧元 / >200 欧元分组；给每个 SKU 算“含税价 = 目标到手价对应的新标价”和扣税后的毛利；对毛利转负的 SKU 决定调价或调整促销折扣，并在 1/1 前后核对财务报告新列。
- reasoning: 命中 Admission (b)：22% 增值税计入售价直接影响毛利；(c)：平台税务处理方式变化，卖家需改价格字段。platform_family: Wildberries。配额：Wildberries 家族第 2 条（已达上限 2）。跨日去重：近 7 日 topics 无此 slug。

### 5. Grok Bot 1.11.1 的 Point and Chat：在 Mac 上指向屏幕里的表格或消息直接问——30 分钟用一张店铺报表试一次“只读分析”，并顺手检查例行依赖的连接器（D4：配置 / 常规流程）

- theme_slug: `grok-bot-1-11-1-point-and-chat-readonly-report-check-1212`
- admission: a · heat: medium · format: 方法论
- tracks: 🤖 AI 前沿, 🛒 AI 电商自动化
- tags: D4:配置, 常规流程, Grok Bot × 电商运营
- hooks: 终于搞清楚了 XX
- angle: Grok Bot changelog 1.11.1（Dec 11）：macOS 上可从菜单栏或快捷键打开 Point and Chat，把 Bot 指向屏幕上的任意内容（官方示例：Slack 线程、表格、日历中的某一天）提问或开始工作；可在对话中开关购买 auto-approve；保存例行前 Bot 会检查所需连接器并提示连接缺失的。30 分钟动作（配置清单）：①更新桌面 App，确认 Point and Chat 的入口和快捷键；②打开一张只读的店铺报表（如广告或订单表），指向其中一个表格，要求“汇总每列、标出异常、不要修改”；③核对输出是否只做了分析；④打开已有例行，看保存时是否提示缺连接器并补上。未实测。
- reasoning: 命中 Admission (a) 的 D4 例外：带 30 分钟可执行配置清单的 Grok Bot 配置/常规流程题。D4 方向：配置 + 常规流程，结合店铺报表只读分析（× 电商运营）。platform_family: Grok Bot/xAI。配额：Grok Bot 今日第 1 条（≤2）。跨日去重：昨日 Grok Bot 选题为商家页放行与目录提交，slug 与角度不同；1.11.1 为今日新版本事件（昨日 changelog 最新仍为 1.10.0）。

## 今日必看

### 1. [美国 CBP 为外国 IOR 新规设缓冲期：2027/1/5 生效日不变，到 2027/5/5 前不合规申报在 ACE 只警告、不直接拒收；CTPAT-Certified 报关行可临时代外国 IOR 申报](https://www.amz123.com/kx/MSZjuSLS)

- event_id: `cbp-foreign-ior-buffer-warnings-until-20270505` · AMZ123 快讯 / 亿邦动力 / 雨果跨境 · 2026-12-12T03:16:42Z · age_hours=11 · 🛒 AI 电商自动化
- AMZ123 快讯 12/12 与亿邦动力 12/12：CBP 12/11（美东）发布 CSMS #70652318，对外国进口商记录（Foreign IOR）新规初期执行作灵活安排。新规 2027/1/5 生效，生效日不变、外国 IOR 申报义务不取消；截至 2027/5/5 的初期阶段，ACE 对不合规申报发警告而非直接拒绝，5/5 之后不合规货物将被拒收。过渡期外国进口商可暂借已获 CTPAT 认证（Certified）或通过验证（Validated）的持牌美国报关行申报；报关行临时豁免的 CTPAT 申请截止日尚未公布。AMZ123 另一条：CBP 未禁止 DDP，但要求美国 IOR 有真实办公地点和运营资产、至少 51% 股权由美国公民或永久居民持有；同时中国海关总署 167 号公告 2027/1/1 起要求报关企业审查卖家资料真实性。
- 补充：[AMZ123 12/12：4 个月缓冲期，1/5–5/5 警告放行，并列出美国 IOR 51% 股权等要求](https://www.amz123.com/kx/muZq8wCh)
- 补充：[AMZ123 12/12：灵活实施期延至 2027/5/5，报关行 Permitted 或 Validated 均可办理](https://www.amz123.com/kx/ehvPP9nL)
- 补充：[亿邦动力 12/12：原规则只认 CTPAT-Validated 报关行，新公告允许 Certified 临时代申报](https://www.ebrun.com/20261212/728411.shtml)
- 补充：[雨果跨境 12/12：进口商新规分阶段执法，初期系统警告暂不直接拒单](https://www.cifnews.com/news/931a6cad0c04)

### 2. [Grok Bot 1.11.1（Dec 11，含 1.11.0）：macOS 新增 Point and Chat，可指向屏幕上的 Slack 线程、表格或日历提问；可在对话里开关购买 auto-approve；例行保存前会检查所需连接器](https://grok.com/product/bot/changelog)

- event_id: `grok-bot-1-11-1-point-and-chat-auto-approve-routine-connectors` · Grok Bot changelog / @bot on X · 2026-12-11T00:00:00Z · age_hours=39 · 🤖 AI 前沿
- Grok Bot changelog：最新版本 1.11.1（Dec 11, 2026），共 73 个版本。新增：macOS 上可从菜单栏或快捷键打开 Point and Chat，把 Bot 指向屏幕上的任意内容并在上下文中提问或开始工作；Pages 可加入交互式街道地图；可在对话中让 Bot 打开或关闭购买 auto-approve，或说 “pay now, auto approve” 当场批准单件或多件订单；Bot 可原地编辑指定的 Google Slides、复制幻灯片。改进：保存例行（routine）前，Bot 会检查所需连接器并提示连接缺失的；需要 Mac 或手机 App 的例行会暂停并说明原因；团队审计日志会记录 guardrail 或 hook 拦截/暂停 agent 操作；单笔订单的 Pay 保留 24 小时。（changelog 只标日期 Dec 11，发布时间以官方 @bot 帖 12/11 17:11Z 为准）前一版 1.10.2（Dec 10，含 1.10.1）重做设置页、加入 check-ins，Team Bots 可共享给组织内其他团队，并可为 Bot 主动发出的消息设定固定指示。官方 @bot 12/11 17:11Z 发帖介绍 Point and Chat（8,135 likes）。
- 补充：[@bot on X 12/11：Point Grok Bot at anything on your screen](https://x.com/bot/status/2131436802481467495)

### 3. [Wildberries 升级商品主图 A/B 测试：商品卡片审核通过后（通常 2 小时内）当天即可启动，此前要等一天；开启视频自动播放的商品也可参与](https://www.amz123.com/kx/hxfxasC4)

- event_id: `wildberries-main-image-ab-test-same-day-video-1212` · AMZ123 快讯 / 雨果跨境 · 2026-12-12T04:16:57Z · age_hours=10 · 🎨 创意广告
- AMZ123 快讯 12/12 与雨果跨境 12/12：Wildberries 升级商品主图 A/B 测试。此前创建商品卡片后需等一天才能启动测试，现在审核通过后（通常 2 小时内）当天即可启动；此前开启视频自动播放的商品卡片不能参加主图 A/B 测试，现在取消限制——开启视频自动播放时买家看到商品视频，未开启时进行主图 A/B 测试。系统默认设置测试日期，并在审核通过后自动启动测试。
- 补充：[雨果跨境 12/12：Wildberries 主图 A/B 测试当天启动，视频商品纳入测试](https://www.cifnews.com/news/199ae15af0f3)

### 4. [Wildberries：2027/1/1 起在俄罗斯销售的商品须自行把 22% 增值税计入价格，买家看到的是含税价；财务报告新增“代理增值税扣缴”列](https://www.amz123.com/kx/fBT7Pv73)

- event_id: `wildberries-russia-vat-22-included-in-price-2027` · AMZ123 快讯 · 2026-12-11T09:11:18Z · age_hours=29 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：Wildberries 向卖家说明代理增值税变更。目前平台作为税务代理，从买家付款中计算、扣缴并上缴增值税，卖家无需在俄税务机关登记申报。2027/1/1 起，卖家须自行将 22% 增值税计入商品价格。价格不超过 200 欧元的商品，按 2027/1/1 起支付的订单适用；超过 200 欧元的商品以进口报关日期为准。扣款金额显示在财务报告明细新增的“代理增值税扣缴”列，涉及销售、退货及其冲销和调整。

### 5. [UPS 与 FedEx 2027 附加费调整：UPS 住宅配送附加费涨 9.2%，超尺寸包裹最低计费重量从 40 磅升到 50 磅；FedEx 把 2533 个邮编划入更高价区](https://www.amz123.com/kx/IIcWSmj4)

- event_id: `ups-fedex-2027-surcharges-residential-oversize` · AMZ123 快讯 · 2026-12-11T14:43:28Z · age_hours=24 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：UPS 和联邦快递明年上调住宅配送及包裹处理附加费，部分企业包裹运输成本涨幅可能超过两家 5.9% 的基准费率。UPS 将超尺寸包裹最低计费重量从 40 磅上调至 50 磅，住宅配送附加费涨 9.2%；联邦快递将 2533 个邮政编码划入更高收费价区。新费率分别于 2026/12/21（UPS）和 2027/1/4（FedEx）生效。

### 6. [Shopify 商店活动日志可导出 CSV：可按筛选条件导出，每份最多 100 万条，记录谁在何时改了什么以及改动前后的值](https://changelog.shopify.com/posts/export-your-store-activity-log-as-a-csv-file)

- event_id: `shopify-store-activity-log-csv-export-1211` · Shopify Changelog · 2026-12-11T17:00:00Z · age_hours=22 · 🛒 AI 电商自动化
- Shopify Changelog 12/11：Store activity log 可导出为 CSV，便于在表格中审阅、交给审计或自行留存。路径 Settings > General > Store activity log，先筛选，再点 Export；未设日期范围时默认覆盖最近 18 个月。Shopify 在文件就绪后邮件发送下载链接，链接 7 天过期，只有申请人和店主可打开。每行包含时间、操作人、动作、受影响资源和改动前后的值；登录与访问类记录还含 IP、user agent 和 session ID。能查看日志的人都能导出；日志新增 Surface 列和筛选，但 CSV 不包含该列。

### 7. [Google Analytics 支持按 transaction ID 做多来源事件去重：后台导入的购买与网站标签已记录的购买合并计数，避免同一笔销售算两次](https://ppc.land/google-analytics-drops-duplicate-purchases-across-tags-and-uploads/)

- event_id: `ga4-multi-source-event-deduplication-transaction-id-1211` · PPC Land · 2026-12-12T13:26:53Z · age_hours=1 · 🎨 创意广告
- PPC Land 12/12：Google Analytics 发布说明 12/11 列出 “Multi-source event deduplication”，通过 data import 或 server-to-server 上传的购买事件，可用唯一 transaction ID 与网站标签或 SDK 收集的事件对账，防止报表重复计数。发布说明写 “available”，但它链接的帮助页标题仍带 “(Beta)”，API 路径的开发者指南仍限 allowlist。12/7 的改动决定无法关联网站访问的导入转化出现在哪里，12/11 的改动决定上传的购买是否算新的一笔。

### 8. [OpenAI 发布 GPT-6.3 Astra：Plus/Pro/Business 用量比 GPT-6.2 Astra 提高 3 倍，API 标准与 fast 模式速度提高 25%；可直接理解音频和视频](https://openai.com/index/introducing-gpt-6-3-astra)

- event_id: `openai-gpt-6-3-astra-launch-1211` · OpenAI / Simon Willison · 2026-12-11T19:00:00Z · age_hours=20 · 🤖 AI 前沿
- OpenAI 12/11 发布 GPT-6.3 Astra。官方称在 Terminal-Bench 4.1 上高于 Gemini 4 Neon 和 Claude Fable 5.2，单任务成本为 Fable 的十分之一（官方自报）；ChatGPT Plus、Pro、Business 用户的用量比 GPT-6.2 Astra 提高 3 倍；API 标准与 fast 模式速度提高 25%。Astra 首次可直接感知动作和声音。官方称在 855 个网站提示词中，评审在近五分之四的比较里更偏好 GPT-6.3 Astra 生成的前端设计。
- 补充：[Simon Willison 12/11：Artificial Analysis 仍把 Fable 5.2 Max 排在前面，但指出其每个任务多耗约 23 万输出 token](https://simonwillison.net/2026/Dec/11/gpt-63-astra/)

### 9. [Amazon Ads 帮助中心改了 21 个页面：Streaming TV 定价透明度报告把 Ads Agent 技术费和 Amazon 受众费列入广告主支付的费用](https://ppc.land/amazons-fee-report-guides-now-spell-out-ads-agent-and-audience-fees/)

- event_id: `amazon-ads-help-pages-fee-reports-ads-agent-audience-fees-1211` · PPC Land · 2026-12-12T10:14:16Z · age_hours=4 · 🎨 创意广告
- PPC Land 12/12：截至 12/11，Amazon 修改了 Amazon Ads Support Center 的 21 个页面（12 个主题），涉及费用报告、账单、税务登记、受众定向、政策文本和 Brand Store 设计，Amazon 未公告。Streaming TV 定价透明度报告指南现在把 Ads Agent 技术费和 Amazon 受众费与第三方费用一起列为广告主支付的费用；Display 和 Sponsored Products 的报告指南说明未同意共享数据的发布商显示为 “Undisclosed”，并按天合并为一行；账单帮助页写明每个账户只有一个 billing profile。

### 10. [Microsoft：网站若选择不让页面用于 Bing AI 回答，应预期“在 AI 体验中的品牌可见度降低或为零”；2027/2/1 起按新偏好抓取，旧标签 2027/3/1 前须迁移](https://ppc.land/bings-ai-answer-opt-outs-take-effect-february-1-at-a-visibility-cost/)

- event_id: `bing-ai-answer-opt-out-visibility-warning-20270201` · PPC Land · 2026-12-12T10:23:27Z · age_hours=4 · 🎨 创意广告
- PPC Land 12/12：Microsoft 12/9 在 Microsoft Advertising 博客文章 “GEO in 2026: What's changed, what still works” 中表示，把页面排除在 Bing AI 生成回答之外的网站应预期 “reduced or no brand visibility in AI experiences”。时间表：2026/12/15 起 Bing Webmaster Tools 开放临时设置；2027/2/1 起按新偏好抓取；2027/3/1 是依赖旧 noarchive / nocache 标签的网站迁移的最后期限。文章引用 Adobe 数据：2026 黑五经 AI 到达美国零售网站的购物者转化率比其他访客高 68%，2025 年为 38%。

### 11. [拼多多 12/10 起分批移除不合规海淘物流服务商：不具备跨境运输能力或严重违规的服务商将从商家后台列表移除，虚假轨迹等按情节降权或下架商品](https://www.amz123.com/kx/YbPL7g7D)

- event_id: `pdd-haitao-logistics-provider-removal-1210` · AMZ123 快讯 · 2026-12-11T10:42:14Z · age_hours=28 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：拼多多 12/9 发布公告，规范海淘直邮订单物流发货、治理虚假物流，12/10 起分批把不具备跨境运输能力或存在严重违规的物流服务商从商家后台物流服务商列表中移除。平台排查发现部分海淘直邮订单所选服务商不具备跨境运输资质，存在物流轨迹缺失、清关信息不实，个别涉及虚假发货和轨迹造假。平台将核验物流轨迹并比对清关信息，按情节对商品降权或下架。

### 12. [美国商务部对进口电池、储能系统及相关零部件发起 232 国家安全调查，结论或成为进一步加征关税的依据](https://www.amz123.com/kx/bXbjRzEz)

- event_id: `us-commerce-section-232-battery-energy-storage-1211` · AMZ123 快讯 · 2026-12-12T04:57:06Z · age_hours=10 · 🛒 AI 电商自动化
- AMZ123 快讯 12/12：美国商务部 12/11 依据《1962 年贸易扩张法》第 232 条，对进口电池、高性能储能系统及相关零部件启动国家安全调查。范围包括正负极材料、电解液、电池芯，以及用于电网、电动汽车、国防系统和储能设备的逆变器等电力转换产品。商务部将评估外国供应链在满足美国电池需求中的作用并公开征求意见；文章称目前中国企业生产全球约 80% 的电池。

### 13. [Google 发布 2026 年 Nano Banana 热门玩法盘点：电影感调色、商品做成广告海报、复古图鉴与爆炸图等 14 种](https://blog.google/products-and-platforms/products/gemini/nano-banana-trends-2026/)

- event_id: `google-nano-banana-2026-trends-roundup-1211` · Google 官方博客 · 2026-12-11T17:00:00Z · age_hours=22 · 🎨 创意广告
- Google 官方博客 12/11：回顾 2026 年最受欢迎的 14 种 Nano Banana 玩法，如冷暖配色的电影感调色、把食品、球鞋、手袋等日常商品做成风格化广告海报、复古风图鉴，以及把产品内部零件拆开悬浮的爆炸图，并附部分提示词。文章同时概述本周发布的 Nano Banana 3：可选中单个物体或文字编辑、拆分图层、透明背景、多次编辑保持角色一致。

### 14. [Google SynthID Detector 现在同时检查 C2PA Content Credentials：上传图片、视频、音频时一并显示 Google 及 OpenAI、NVIDIA 等合作方的水印信息](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)

- event_id: `google-synthid-detector-c2pa-content-credentials-1210` · Google 官方博客 · 2026-12-10T17:00:00Z · age_hours=46 · 🎨 创意广告
- Google 官方博客 12/10：SynthID Detector 在检查 Google 及合作方（含 OpenAI、NVIDIA、Kakao、Apple 和新加入的 HeyGen）的 SynthID 水印之外，还会检查上传的图片、视频和音频中的 C2PA Content Credentials。Google Cloud 同日宣布面向图片的 Verify AI API 正式可用，把 C2PA 与更广泛的 AI 图片检测放在同一个 API 中。

### 15. [Getty 在英国上诉败诉：上诉法院认定通过互联网下载的 AI 模型不是实物，且模型不含 Getty 照片的复制件](https://ppc.land/getty-loses-uk-appeal-against-stability-ai-over-stable-diffusion-downloads/)

- event_id: `getty-stability-uk-appeal-loss-1210` · PPC Land · 2026-12-12T10:30:31Z · age_hours=4 · 🎨 创意广告
- PPC Land 12/12：伦敦上诉法院 12/10 裁定（[2026] EWCA Civ 1599），Getty Images 不能援引英国版权法中关于进口和交易“侵权复制品”的规则针对 Stability AI，因为通过互联网下载的模型不是实物，模型中也不含 Getty 照片的复制件。Getty 只保留 2025 年一审胜诉的少量商标认定。判决把在境外训练的问题留给外国法律，并指出本案未提出的“向英国公众在线提供模型”这一路径。

### 16. [德国网店撤销按钮检查：236 家网店中近三成未设置撤销功能，159 个可访问页面中只有 74 个使用法定措辞](https://www.amz123.com/kx/f6DfQJDV)

- event_id: `germany-online-shop-withdrawal-button-check-1211` · AMZ123 快讯 · 2026-12-11T06:49:29Z · age_hours=32 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：德国 BFSG-Radar 检测工具 12/7 自动检查 236 家网店首页，只有约七成（166 家）设置了撤销功能；159 个可访问目标页面中只有 74 个使用法定措辞 “Widerruf bestätigen”。德国自 6 月 19 日起要求网店撤销操作与下单一样便捷。按建站系统看，Shopware 6 受检 12 家全部达标，Shopify 达标率 65%，Magento 61%；仍有 23% 的店铺保留已停用的欧盟在线争议平台提示。

### 17. [微信内测打通小程序与微信小店：品牌可把小程序店铺和商品接入微信小店搜索、小店与卡包等公域场景；微信小店带货星级同时看有效支付 GMV、有效关注数和内容等级](https://www.ebrun.com/20261212/728413.shtml)

- event_id: `wechat-mini-program-wechat-store-public-traffic-1212` · 亿邦动力 · 2026-12-12T10:56:18Z · age_hours=4 · 🛒 AI 电商自动化
- 亿邦动力电商周报 12/12：微信内测打通小程序与微信小店，品牌可把小程序店铺和商品接入微信小店搜索、小店与卡包等公域场景，用户点击直接进入小程序购物。微信小店明确好内容标准，带货星级同时看有效支付 GMV、有效关注数和内容等级，内容从视觉质量、信息密度、讲解深度、互动体验评估。周报还提到：拼多多普通订单自动确认收货由 10 天缩至 8 天；抖音退货商品个人快递无法承运时，商家可自取后申请运费险理赔。

### 18. [中国海关总署 2026 年第 167 号公告 2027/1/1 起实施：报关企业须在申报前审查进出口货物信息的真实性、有效性和完整性](https://www.ecomcrew.com/china-tightens-export-paperwork-checks-from-january-1/)

- event_id: `china-customs-announcement-167-broker-document-review-20270101` · EcomCrew · 2026-12-11T02:30:36Z · age_hours=36 · 🛒 AI 电商自动化
- EcomCrew 12/10：中国海关总署 12/1 发布的 2026 年第 167 号公告 2027/1/1 生效。进出口人须向报关企业如实提供货物信息，报关企业申报前须审查信息的真实性、有效性和完整性，比对品名、数量或重量、规格；申报价格明显偏离时需补充材料或说明；归类不一致时须请发货人确认。该公告不设关税、不加费用；注意与 2024 年同为 167 号、涉及跨境电商出口的公告区分年份。

### 19. [Shopify 后台指标卡片改版：Analytics 概览和 Live View 里要点卡片上的 View report 图标才打开报告；≥10,000 的数值缩写显示](https://changelog.shopify.com/posts/metric-cards-have-a-new-look-and-a-new-way-to-open-reports)

- event_id: `shopify-metric-cards-redesign-view-report-icon-1211` · Shopify Changelog · 2026-12-11T22:00:00Z · age_hours=17 · 🛒 AI 电商自动化
- Shopify Changelog 12/11：Shopify 后台指标卡片改为更大的数字和更浅的标题，出现在 Analytics 概览、Live View、财务摘要以及订单、商品等页面，无需设置。在 Analytics 概览和 Live View 中，悬停卡片后点击标题栏的 View report 图标打开报告，点击卡片其他位置不再打开；触屏上图标始终显示。紧凑卡片把 10,000 及以上的数值缩写（如 13.1K）。

### 20. [Google 12 月 Demand Gen Drop 是年度回顾：列出创意、渠道控制、购物和衡量四类共 10 项工具，没有日期、市场或效果数字](https://ppc.land/googles-demand-gen-year-in-review-ten-tools-no-figures/)

- event_id: `google-demand-gen-december-2026-drop-year-review-1210` · PPC Land / Google Ads & Commerce 博客 · 2026-12-12T09:55:11Z · age_hours=5 · 🎨 创意广告
- PPC Land 12/12 评 Google Ads & Commerce 博客 12/10 的 12 月 Demand Gen 更新：这是 2026 年月度系列的收官，列出 10 项“今年推出”的工具，包括由 Gemini Omni 驱动的图片和视频增强、渠道表现报告与 channel prioritization 等，但没有上线日期、市场、客户结果或效果数字，多数项目在 5–10 月已发布。
- 补充：[Google Ads & Commerce 博客 12/10 原文](https://blog.google/products/ads-commerce/demand-gen-drop-december-2026/)

## 延伸阅读

### 1. [Wildberries 上线卖家 2026 年度回顾：汇总全年参与促销场次、加入促销的商品数、启动的广告活动数等](https://www.amz123.com/kx/Wc3FnHXg)

- AMZ123 快讯 · 2026-12-12T04:16:55Z · age_hours=10 · 🛒 AI 电商自动化
- AMZ123 快讯 12/12：卖家可从 WB Partners 首页入口查看，数据覆盖至 12/31（含），还包括商品描述最常用词汇和后台最常访问板块。

### 2. [亚马逊欧洲站 2027 年 FBA 费用调整方案再次被报道：1/15 生效，英国下调、欧洲大陆上调](https://www.amz123.com/kx/pCR1k3SM)

- AMZ123 快讯 · 2026-12-12T08:38:04Z · age_hours=6 · 🛒 AI 电商自动化 · 延伸参考（旧事件再报道）
- AMZ123 快讯 12/12 与雨果跨境 12/12 再次报道该方案。此方案 12/4 已进 must_reads，这里只作延伸参考。
- 补充：[雨果跨境 12/12 同题报道](https://www.cifnews.com/news/22fb97666860)

### 3. [雨果跨境问答：亚马逊断货后重投历史出单词，逐步修复自然排名与广告权重](https://www.cifnews.com/news/6c90d12aef6e)

- 雨果跨境 · 2026-12-12T08:17:56Z · age_hours=6 · 🛒 AI 电商自动化
- 雨果跨境 12/12 QA 第 235 期：主推子体断货后，建议挑出断货前出单最多的词，只给有库存的子体单独开组；断货 12–15 天后 CPC 上涨、ACoS 升高时，先别急着新做链接。属经验分享，非平台公告。

### 4. [Google Analytics 能显示 AI 搜索的点击，但不显示访客落地后做了什么](https://ppc.land/google-analytics-shows-ai-search-clicks-but-not-what-visitors-did-next/)

- PPC Land · 2026-12-12T13:28:56Z · age_hours=1 · 🎨 创意广告 · 延伸参考
- PPC Land 12/12：GA4 的 Generative AI 报告按页面列出 AI Overviews 和 AI Mode 的展示、点击和点击率，只在关联 Search Console 的媒体资源中出现；这些数字不与会话、关键事件等落地后指标合并。该报告 12/11 已进 must_reads。

### 5. [Google AI Mode 结果底部出现 “Where to learn more” 卡片轮播，链接到出版商网站、社交网络和其他文章](https://www.seroundtable.com/google-ai-mode-where-learn-more-42736.html)

- Search Engine Roundtable · 2026-12-11T12:41:00Z · age_hours=26 · 🎨 创意广告
- Search Engine Roundtable 12/11：Glenn Gabe 在 X 上发现该单元；SER 指出多数用户不会滚动到那么靠下。

### 6. [TikTok Shop 将于 2027 上半年进入加拿大：可购物视频、直播购物、Shop Tab 商城和达人联盟佣金](https://ppc.land/tiktok-shop-books-canada-for-2027-with-creators-on-commission/)

- PPC Land · 2026-12-12T09:59:40Z · age_hours=5 · 🛒 AI 电商自动化 · 延伸参考（旧事件再报道）
- PPC Land 12/12 引 TikTok 12/9 新闻稿：只给了半年窗口，未公布费用、卖家资格、配送方式和具体月份。此前已多次报道。

### 7. [CBP 截至 11/24 仍有 17,619 笔、共 6.4651 亿美元的 IEEPA 关税退款因缺少银行信息被暂扣](https://www.ecomcrew.com/646m-in-tariff-refunds-held-for-missing-bank-details/)

- EcomCrew · 2026-12-11T02:29:12Z · age_hours=36 · 🛒 AI 电商自动化
- EcomCrew 12/10：退款只针对 IEEPA 关税；已受理、转交财政部、到账是三个不同阶段。若以 DDP 价格采购、由供应商或其他公司作为进口商，退款归进口商而非买家。

### 8. [越南双十二三大平台促销，卖家反映大促订单增幅从平日约 10 倍收窄到 3–4 倍](https://www.amz123.com/kx/OfNwCPmY)

- AMZ123 快讯 · 2026-12-11T02:47:09Z · age_hours=36 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11 引越南媒体：促销频繁使消费分散；TikTok Shop 越南站年终促销为 12/3–15。卖家需提前核算佣金、广告和售后成本。

### 9. [荷兰监管机构结束对 Bol 平台的调查：未认定违规，但 Bol 承诺保障卖家公平竞争、共享更多数据并更清楚说明价格](https://www.amz123.com/kx/M14fq2pn)

- AMZ123 快讯 · 2026-12-11T05:49:04Z · age_hours=33 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：相关承诺 12/9 被宣布具有最终约束力。PPC Land 同日报道 Bol 须向 43,300 名卖家开放搜索和广告数据。
- 补充：[PPC Land 12/12：Bol must open search and ad data to 43,300 sellers](https://ppc.land/bol-must-open-search-and-ad-data-to-43-300-sellers-after-acm-probe/)

### 10. [美国召回逾 10 万件中国制造 HALO 口红型充电宝，涉及 8 款型号，此前经亚马逊等渠道销售](https://www.amz123.com/kx/Muj2xAnJ)

- AMZ123 快讯 · 2026-12-11T02:57:16Z · age_hours=36 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：CPSC 12/10 宣布召回约 10.13 万件，原因是锂离子电池过热和起火风险；进口商收到 10 起相关报告。

### 11. [美政府起诉 14 家中国厂商，请求强制召回逾 11.4 万件缺少防干烧保护的浸入式热水器](https://www.amz123.com/kx/iVGkJ0m9)

- AMZ123 快讯 · 2026-12-11T00:45:27Z · age_hours=38 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：司法部与 CPSC 12/9 起诉；CPSC 累计收到至少 224 起相关火灾报告；诉讼请求尚待审理。

### 12. [Google 高管称正在试点面向“只是看看”阶段搜索的 discovery ads，目前只有口头描述](https://ppc.land/google-pilots-search-ads-for-people-who-are-just-looking-nick-fox-says/)

- PPC Land · 2026-12-12T10:21:56Z · age_hours=4 · 🎨 创意广告
- PPC Land 12/12：Nick Fox 12/7 在 Fortune Brainstorm AI 上提到过去几周开始试点；Google 没有发布说明，未公布格式、国家或价格。

### 13. [Wildberries 帮助中心更新：卖家注册许可费降至 500 元，商品详情页须至少包含一张商品图片](https://www.amz123.com/kx/JxJ0YdTF)

- AMZ123 快讯 · 2026-12-11T09:11:20Z · age_hours=29 · 🛒 AI 电商自动化
- AMZ123 快讯 12/11：帮助中心 11 月完成更新，新增多个仓库与套餐指南。

### 14. [MarTech：营销人员正在削减其他投入来为 AI 付费](https://martech.org/marketers-are-cutting-other-investments-to-pay-for-ai/)

- MarTech · 2026-12-11T13:30:00Z · age_hours=25 · 🎨 创意广告 · 延伸参考
- MarTech 12/11：12/11 已列入延伸阅读，仍在参考窗口内。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

美国海关给外国 IOR 新规加了缓冲期，对你意味着三件事。

第一，生效日不变：外国 IOR 新规仍在 2027 年 1 月 5 日生效。
第二，1 月 5 日到 5 月 5 日之间，不合规申报在 ACE 里只收到警告，不会被直接拒收；5 月 5 日之后，不合规货物将被拒收。
第三，过渡期里，CTPAT-Certified 或 Validated 的持牌美国报关行都可临时代外国 IOR 申报。

30 分钟：问货代每条线路用谁作进口商，确认是美国 IOR 还是外国 IOR，再问报关行的 CTPAT 状态。

（来源：AMZ123 快讯、亿邦动力、雨果跨境 12/12，引 CBP CSMS #70652318。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。事实来自 AMZ123、亿邦动力、雨果跨境 12/12；无感叹号。

### 草稿 2 · 方法论 · hook: 大部分人用 X 的方式是错的

大部分人看到平台多了一个测试功能，会先放着，等新品上架再说。

Wildberries 这次把主图 A/B 测试提前了：商品卡片审核通过后（通常 2 小时内）当天就能启动，以前要等一天。开启视频自动播放的商品卡片现在也能参加。

30 分钟：挑一款主推，准备 2–3 张只改一个变量的主图，在后台「A/B测试」板块确认测试日期，并记下当前点击和转化作基线。

（来源：AMZ123 快讯、雨果跨境 12/12。）

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「大部分人用 X 的方式是错的」。开头是对常见做法的概括，不是数据；补位本周覆盖不足的素材方向；无感叹号。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

把 Grok Bot 1.11.1 的 Point and Chat 和今天的市场情绪连起来看。

changelog 写明：macOS 上可以从菜单栏或快捷键打开 Point and Chat，把 Bot 指向屏幕上的内容提问；保存例行前，Bot 会检查所需连接器并提示缺哪一个。

市场这边，Day1 Global 快照（12/12 约 9:14 ET）：BTC 约 48,004（24h +3.24%），Crypto Fear & Greed=4（Extreme fear），S&P 500 +0.28%。情绪仍然谨慎，日常运营更适合先让 Bot 做只读分析。

30 分钟：更新桌面 App，打开一张只读的店铺报表，指向其中一个表格，要求“汇总每列、标出异常、不要修改”，再核对输出。

（市场数据仅作背景，不构成投资建议；流程未实测。）

- tags: 🤖 AI 前沿, 💰 加密×美股
- reasoning: 对应今日选题 5（D4：配置 / 常规流程）；套用近期有效 Hook「把 X 和 Y 连起来看」。按草稿约束引用 market_snapshot 数据点（BTC 24h 变化、Crypto F&G、S&P 500）；无感叹号。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **进口合规 × 单证审查：中美两端同时收紧申报资料**：美国 CBP 给外国 IOR 新规设了到 2027/5/5 的缓冲期，但生效日 2027/1/5 不变；中国海关总署 167 号公告 2027/1/1 起要求报关企业审查进出口货物信息的真实性。对跨境卖家，两边都要求进口商身份和单证信息真实可核，本周可以先确认货代使用的进口商和报关行资质，并核对采购单、装箱与出口申报是否一致。
- **AI 助手购物 × 商品数据：助手读取的内容决定它怎么推荐**：Grok Bot 1.11.1 允许在对话里开关购买 auto-approve；Microsoft 表示把页面排除在 Bing AI 回答之外的网站，在 AI 体验中的品牌可见度可能降低或为零；GA4 新增按 transaction ID 的多来源购买去重。对卖家：一边确认商品页能被 AI 助手读取，一边把转化数据口径理清，再判断 AI 渠道带来的订单。

## 本周表现摘要

- period: 2026-12-05 ~ 2026-12-12
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导；covered_topics 由近几日 daily topics 的 theme_slug 顺延（含 12/11 五条）。今日新事件集中在跨境进口合规（CBP 外国 IOR 缓冲期、中国 167 号公告）、Wildberries 卖家功能与税务（主图 A/B 测试、22% 增值税）、物流附加费（UPS/FedEx 2027）和 Grok Bot 1.11.1（Point and Chat）。Grok Bot changelog 最新为 1.11.1（Dec 11），作为 D4 选题，d4_count=1。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207, merchant-center-unified-pricing-view-promotions-clicks-split-1208, tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208, amazon-display-impression-counting-2027-cpm-baseline-1208, walmart-item-level-return-rate-enforcement-jan2027-1208, pomelli-photo-to-promo-video-social-ab-test-1208, tiktok-shop-singapore-commission-1228-category-margin-1209, shopify-analytics-session-browser-activity-conversion-rate-check-1209, amazon-asin-fee-category-audit-clawback-self-check-1209, grok-bot-1-9-0-in-chat-cart-checkout-confirm-purchases-1209, tiktok-shop-voc-negative-feedback-listing-fix-1209, tiktok-shop-japan-letter-mail-shipping-rate-packaging-check-1210, walmart-deals-page-one-click-auto-ads-budget-check-1210, shopify-flow-evaluate-data-ai-order-note-triage-1210, google-ads-asset-studio-human-faces-video-creative-test-1210, amazon-cpf-green-label-gtin-declaration-field-check-1210, tiktok-shop-sea-listing-info-consistency-spec-check-1211, amazon-jp-lithium-battery-safety-docs-third-party-1211, amazon-brand-supply-chain-docs-invoice-180d-100units-1211, google-ucp-youtube-ads-checkout-merchant-center-feed-check-1211, grok-bot-merchant-allowlist-web-bot-auth-catalog-1211

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- AMZ123 快讯（网页列表 /kx）（medium）：今日 CBP IOR 缓冲期、Wildberries 主图 A/B 测试与 22% 增值税、UPS/FedEx 附加费等事件来自 AMZ123 快讯网页，其中 4 条成为选题
- Grok Bot changelog（网页）（medium）：今日显示新版本 1.11.1（Dec 11），进入 must_reads 并成为 D4 选题

**demote**

- 雨果跨境 / AMZ123 / 亿邦 RSS（medium）：RSS 仍解析失败或 404；网页列表可用
- 360KJT 英文新闻（low）：今日最新条目仍为 12/11，无 12/12 新增

**add**

- EcomCrew（跨境物流/关税解读）（low）：今日提供中国海关 167 号公告与 CBP 关税退款暂扣的卖家视角解读

### topic_library

**archive**

- （无）

**add**

- 美国进口商（IOR）资质与报关行 CTPAT 核对清单（medium）：CBP 外国 IOR 新规及缓冲期在 11 月与 12 月多次出现，直接影响 DDP 与货代进口的跨境卖家
- Wildberries 卖家功能与税务变化（low）：今日 Wildberries 主图 A/B 测试、22% 增值税计入售价、年度回顾等 4 条进入 must_reads / also

### positioning_drift


（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（主列表 25 个源成功、9 个失败；补充 RSS 中 Shopify changelog、Google 博客、MarTech、Amazon Science 成功）、雨果跨境 / AMZ123 快讯 / 360KJT / 亿邦动力网页列表抓取、PPC Land / SEJ / Google 官方博客 / Shopify changelog / EcomCrew 等文章页抓取、Grok Bot changelog 核对（最新 1.11.1，Dec 11）与商家页核对、X 公开搜索 4 次、Day1 Global 市场快照、48h 与 event_id 去重（含与往日 must_reads 的 event_id 比对）、Topic Scope 打分与跨日去重、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用，未读取收藏文件）；pending 根目录只有 11 月初旧条目，未自动升 topic；pending/archive 未提升；content-engine ideas/ 与 Writer 交接未触发。SocialMediaToday 文章页 403，未采用。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未建 Typefully 草稿、未通知任何 Bot 或人。
