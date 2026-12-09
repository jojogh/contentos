# ContentOS Daily Briefing -- 2026-12-09

- generated_at: 2026-12-09T14:40:00Z（America/New_York 周三场）
- pass: wednesday-9am-ET-no-BDC-post-researchy
- raw_material_count: 455（RSS/Atom 24 个源 48h 窗内去重条目 267 + 补充 RSS（Google 博客 15、MarTech 7）+ SERoundtable 网页列表 25 条链接 + 360KJT / AMZ123 快讯 / 雨果跨境 网页列表 + Shopify changelog feed + X 公开搜索 5 次成功共约 95 条（另有数次 HTTP 429 未返回数据）+ 本轮打开的文章/官方页/帮助页 46（含 Shopify changelog、Grok Bot changelog）+ Day1 Global 市场快照 2 个接口；含重叠，不是独立事件数。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=1
- must_reads: 16 · also: 14 · topics: 5 · drafts: 3

## 发布策略

今日是周三（America/New_York），适合发平台费率/规则解读和成本账。市场快照抓取于 2026-12-09T14:20:10.496Z（约早上 9:20 ET），美股字段 marketState=closed，价格视为周二收盘/周三盘前：NVDA 129.86（-0.77%）/ TSLA 364.7（-0.93%）/ SHOP 150.85（+2.61%）/ GOOG 280.06（-1.38%）；S&P 500 7257.08（+0.48%），VIX 21.91（+0.37%）。BTC 约 49543（24h +4.16%），Crypto Fear & Greed=3（Extreme fear），CNN Fear & Greed=30（fear），btcScore=19.8（恐慌），ETF 每日净流入约 4.18 亿美元。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/8）选题（Merchant Center 定价视图、TikTok Shop 美区直邮保证金、Amazon 展示广告曝光计数、Walmart 单品退货率、Pomelli 照片转视频）今日均未复用；TikTok Shop 美区直邮申请恢复、Amazon 欧洲站 2027 费用只放延伸阅读。Grok Bot changelog 最新为 1.9.0（12/8，含 1.8.0），新增对话内购物车，今日 D4=1。未自动发帖，也未通知任何人。

## 今日选题

### 1. TikTok Shop 新加坡 12/28 起调佣金：多数类目涨到 8.72%（BXP）/ 11.99%（非 BXP），宠物用品降到 4.36% / 7.63%，按三级类目重算毛利和售价

- theme_slug: `tiktok-shop-singapore-commission-1228-category-margin-1209`
- admission: b+c · heat: high · format: 成本拆解
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段, 商家数字
- hooks: X 刚发布/更新了，对你意味着三件事 / 大部分人用 X 的方式是错的
- angle: 来源：360KJT 12/9（引 TikTok Shop 跨境卖家大学《【新加坡】TikTok Shop平台佣金规则更新通知》，页面更新 12/7）；AMZ123 快讯 12/9 转述。生效时间：2026-12-28 00:00（GMT+8）。旧表多数可比三级类目统一为 7.085%（BXP）/ 9.810%（非 BXP）；新表多数类目（美妆个护、运动户外、汽车摩托、家居、服装、鞋包、珠宝配饰等）升到 8.72% / 11.99%。下降的：宠物用品全部三级类目 4.36% / 7.63%；部分母婴（婴儿护理与健康、奶粉与婴儿食品等）4.36% / 7.63%；部分生鲜冷冻、粮油调味 BXP 2.18%（非 BXP 7.63%）。上升更多的：二手与收藏类目下的收藏卡牌 10.90% / 14.17%。佣金封顶：旧表部分电子电脑类目 SGD 30；新表部分厨电、电子类目 SGD 50，家具 SGD 30，金饰类 SGD 60，二手手表 SGD 300。交易手续费不变，仍为 3.27%（含 GST），按买家实付总额（含平台券）计。BXP 暂停期按标准佣金收费。不要把新加坡费率套到马来、泰国、越南、菲律宾等站。30 分钟动作：1）导出新加坡站在售商品，标出每个商品的三级类目，以及店铺是否加入 BXP。2）对照官方附表（12/28 前后两张 PDF）填上新旧佣金率，按“售价 − 卖家折扣”算每单佣金差额。3）对涨佣类目，算 12/28 后的毛利率；需要的话列出调价或调整折扣的候选商品，先不动。4）对宠物、部分母婴和食品等降佣类目，看是否有空间做促销或多投广告。
- reasoning: 命中 Admission (b)：成本结构主张 + 可归因数字（7.085%/9.810% → 8.72%/11.99%，宠物 4.36%/7.63%，封顶 SGD 30/50/60/300）；(c)：平台佣金规则变更，生效日 12/28。platform_family: TikTok（今日 1/2）。跨日去重：昨日（12/8）TikTok 题为美区直邮保证金（tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208），12/6 为 earnings analytics 与 shoppable carousel，均为不同事件、不同市场；今日为新加坡佣金表，属于新事件，无 slug 复用。评分卡约 81（赛道 24 / 动作 21 / 新鲜 14 / 证据 13 / 渠道 5 / 差异 4）。费率为 360KJT 逐行比对官方附表的汇总，具体商品以官方三级类目为准。

### 2. Shopify Analytics 多了一个 “Session browser activity” 筛选：营销效果报表可能突然多了会话、转化率变低，周报前先把两边筛选对齐

- theme_slug: `shopify-analytics-session-browser-activity-conversion-rate-check-1209`
- admission: c+a · heat: high · format: 避坑指南
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 平台可改字段, 商家数字
- hooks: 你的转化率可能没降，只是分母变了 / X 刚发布/更新了，对你意味着三件事
- angle: 来源：Shopify Changelog 12/8 15:00 ET《Analytics can now count sessions that browser tracking misses》。从 2026-12-08 起，Shopify Analytics 新增筛选 “Session browser activity”：Detected = 浏览器追踪正常运行的会话（即今天看到的会话）；Not detected = Shopify 看到了访问、但浏览器追踪没运行（例如广告拦截、隐私设置、页面加载慢），不一定是机器人。Not detected 数据从 2026-09-21 起可查。Shopify reports、Analytics 概览、Live View、Sidekick 只显示 Detected，默认会话数不变；已保存的会话报表自动设为 Detected。订单、销售、客户数不受影响。但把会话和销售放在一起的营销效果报表（Performance by referring channel、Performance by UTM campaign）包含全部会话，12/8 起可能显示更多会话和更低转化率；新建报表默认含全部会话，除非加筛选。Shopify 建议比较报表或时间段时两边用同一筛选。30 分钟动作：1）打开 Performance by referring channel，看 12/8 前后会话数和转化率有没有跳变。2）在同一报表里把 “Session browser activity” 设为 Detected，记录旧口径；再切到全部会话，记录新口径。3）把周报里的渠道转化率统一成一种口径，并在备注写上 12/8 口径变化。4）如果 Not detected 占比高，检查广告拦截/隐私设置影响大的流量来源（如部分社媒内置浏览器），但不要直接把它当成机器人流量。
- reasoning: 命中 Admission (c)：新增报表筛选，营销效果报表的会话口径变化；(a)：投放/报表侧 30 分钟可对齐口径。platform_family: Shopify（今日 1/2）。跨日去重：近几日 Shopify 题为 12/2 DHL/Chronopost 自提点、12/3 marketUpdate、12/5 Catalog API、12/6 Translate & Adapt，无 Analytics 会话口径题。12/8 已做过 Merchant Center “报表口径变更”题，但平台和事件不同（Shopify 会话 vs Google 定价点击），可以作为“数字变了但流量没变”的系列延续，不算 slug 复用。评分卡约 79（赛道 22 / 动作 21 / 新鲜 15 / 证据 14 / 渠道 4 / 差异 3）。

### 3. Amazon 黑五网一后查 ASIN 费用分类：有卖家被追扣 20 余万美元历史佣金差额，先导出费用类别报告逐个核对，别等冻结

- theme_slug: `amazon-asin-fee-category-audit-clawback-self-check-1209`
- admission: b+a · heat: high · format: 避坑指南
- tracks: 🛒 AI 电商自动化
- tags: 平台合规, 商家数字
- hooks: 大部分人用 X 的方式是错的 / 省下的 7% 佣金，可能要连本带利还回去
- angle: 来源：AMZ123 12/8 03:38 UTC《亚马逊审查卖家费用分类》。黑五网一后，大批卖家收到通知，称部分 ASIN 费用分类存在异常，相关账户资金被全部冻结；一位卖家说被追扣的历史订单集中在 2025 年 1 月至 2026 年 11 月。审核期间亚马逊直接从卖家余额扣除历史少付的佣金差价再解冻；有卖家被直接扣除 20 余万美元，负余额会优先抵扣后续回款。机制：前端展示类目和后台计费类目是两套体系，家居、玩具、运动通常 15%，部分电子类目 8%，差 7 个百分点。文章描述的灰色做法：用低佣金类目的图片文案建 listing，开 Case 称“系统类目判定错误”，改完再换回真实信息；也有服务商宣称有“内部渠道”包改类目。申诉区分：确属系统归类错误，可提交参数表、实物图、说明书申诉；被认定为卖家主动挂靠低费率类目，申诉成功率极低。30 分钟动作：1）导出后台的费用类别更新报告，列出每个 ASIN 当前的费用类别。2）对照商品真实属性和官方费用类别指南，挑出“实物是家居/玩具、计费却是电子”这类不一致的 ASIN。3）对存疑 ASIN，按差额 × 历史订单量估算潜在追缴金额，放进近期现金流测算。4）检查主图、标题、五点和属性是否真实反映产品；如果收到冻结通知，不要改图或属性掩盖，准备参数表、实物图、说明书作为申诉材料。
- reasoning: 命中 Admission (b)：成本结构主张 + 可归因数字（15% vs 8% 佣金差、被扣 20 余万美元、部分负余额超 30 万美元的卖家圈说法）；(a)：30 分钟可导出报告并核对 ASIN 费用类别。platform_family: Amazon（今日 1/2）。跨日去重：近几日 Amazon 题为 12/4 欧洲 2027 费用、bundles 宽限期，12/5 广告发票，12/7 DVA+，12/8 展示广告曝光计数，均不同事件。本题为合规类（compliance），但不是旧 slug 复用。评分卡约 76（赛道 23 / 动作 20 / 新鲜 12 / 证据 10 / 渠道 6 / 差异 5）。来源为 AMZ123 汇总卖家圈爆料，非 Amazon 官方公告；金额为卖家说法，正文已注明。

### 4. Grok Bot 1.9.0 对话内购物车：加购和付款不是一步，从卖家视角看 AI 助手购物车怎么走结账、在哪里确认付款

- theme_slug: `grok-bot-1-9-0-in-chat-cart-checkout-confirm-purchases-1209`
- admission: a · heat: medium · format: 工具实测
- tracks: 🛒 AI 电商自动化, 🤖 AI 前沿
- tags: Grok Bot×电商运营, Agentic commerce
- hooks: X 刚发布/更新了，对你意味着三件事 / 加购和付款不是一步
- angle: 来源：Grok Bot 官方 changelog（Latest 1.9.0, Dec 8, 2026，Includes 1.8.0）；X 上 @juokaz（Marketplace Pulse 创始人）12/9 08:12 UTC、@alexmichael 12/9。New：商品提供 Add to cart；购物车有东西后对话顶部出现带件数的 Cart 按钮；Cart 按店铺列出商品，Checkout 让 Bot 去结账，Clear cart、Remove、Cancel checkout 在菜单里。Fixed：问 Bot 在哪里开启“不再询问、直接批准购买”时，Bot 指向 Settings 中 Vault > Payments 下的 Confirm purchases；失败订单收据会写出商店或银行给出的原因；Buy now 只在美元价格时询问是否以后自动批准购买。@juokaz 观察：目前不使用 agentic commerce 协议，点 Checkout 会在 Grok 的浏览器里打开商店网站、加入列出的商品并开始结账。30 分钟动作：1）用自己店铺的一个商品，在 Grok Bot 里让它查找并 Add to cart，看 Cart 是否按店铺分组显示。2）点 Checkout，观察它是否在浏览器里打开你的店铺页面、是否能选对规格和数量，截图记录卡在哪一步（规格选择、地址、运费、支付）。3）打开 Settings > Vault > Payments，看 Confirm purchases 的当前状态，确认付款前是否需要你确认。4）把卡住的步骤对照自己店铺的商品页和结账页，列出 1–2 个 AI 助手可能读不到或选错的字段（如变体名、运费说明），作为 listing 优化候选。
- reasoning: D4 方向：Grok Bot×电商运营（兼配置：Confirm purchases 设置位置）。命中 Admission (a)：30 分钟可用自家商品走一遍加购→Checkout，记录卡住的步骤。platform_family: Grok Bot/xAI（今日 1/2）。跨日去重：近几日 Grok Bot 题为 12/5 1.7 routine 保存登录、12/6 Shopify connector 供应商跟单、12/7 Grok University 基础；本题为 1.9.0 新功能（对话内购物车），新事件，无复用。不是纯 Bot 清单，也不是融资或无 SOP 的多 Bot 展示。评分卡约 73（赛道 20 / 动作 19 / 新鲜 15 / 证据 12 / 渠道 4 / 差异 3）。未实测结账流程；Checkout 打开商店网站的描述来自 @juokaz 个人观察。

### 5. TikTok Shop 上线“用户之声”（VoC）：差评和商品质量相关退货集中到一张表，30 分钟挑出负反馈最多的 3 个商品，按问题类别改 listing

- theme_slug: `tiktok-shop-voc-negative-feedback-listing-fix-1209`
- admission: a · heat: medium · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 客服, Listing 优化
- hooks: 把 X 和 Y 连起来看 / 差评分散在各处，现在平台替你归好类了
- angle: 来源：雨果跨境 12/9 北京时间 18:11《商家后台上线用户之声工具汇总负反馈数据指导商品优化》（转述平台说明）；配套指南 12/9 18:16《商家规范商品描述与完善发货质检可降低质量客诉风险》。VoC 是面向商家的分析工具，路径 商家中心 > 账户健康 > 用户之声；分阶段推出，需在商家中心确认店铺是否开放。整合多个渠道的负反馈，包括差评和商品质量相关退货，并显示每条反馈的来源。概览页展示过去 30 天收到负反馈的商品，默认按负反馈订单数降序，可改按 GMV 或订单量排序；负反馈率 = 收到负向反馈的买家确认送达订单占比，每笔订单只算一次。商品洞察页把负反馈按问题类别拆分，可下钻到订单明细。VoC 自身不发布或管理处罚；说明文字写明这些类别“并非 TikTok 对任何商品有缺陷、不安全、不合规或违反任何标准的判定”。使用限制：不得用 VoC 识别、联系、报复、激励或试图压制评价者。配套指南指出，大多数质量投诉发生在客户收到的商品与预期不符时，预期来自产品页面、SKU 选项、图片、视频、说明和包装。30 分钟动作：1）打开 商家中心 > 账户健康 > 用户之声，看店铺是否已开放；没开放就先记下路径。2）在概览页按默认的负反馈订单数降序，挑出前 3 个商品，记下各自的负反馈率和负反馈订单数。3）点进每个商品的洞察页，看占比最高的问题类别，下钻到 2–3 笔订单，读反馈原文。4）对照该商品的标题、SKU 选项、图片、说明，找出和反馈不一致的地方，列一个修改清单（例如尺寸、材质、颜色差异的描述），先改描述，不动价格。
- reasoning: 命中 Admission (a)：客服/listing 侧 30 分钟可执行（挑 3 个负反馈最多的商品→看问题类别→对照 listing 列修改清单）。platform_family: TikTok（今日 2/2，与选题 1 新加坡佣金合并到上限）。跨日去重：近几日 TikTok 题为 12/6 earnings analytics、shoppable carousel，12/8 美区直邮保证金；VoC 为新工具上线，无复用。评分卡约 74（赛道 22 / 动作 21 / 新鲜 14 / 证据 10 / 渠道 4 / 差异 3）。雨果跨境为转述平台说明，本轮未登录商家中心核实开放范围。

## 今日必看

### 1. [TikTok Shop 新加坡平台佣金 12/28 00:00（GMT+8）起调整：多数三级类目从 7.085%（BXP）/ 9.810%（非 BXP）升到 8.72% / 11.99%，宠物用品降到 4.36% / 7.63%](https://www.360kjt.com/en/news/tiktok-shop-singapore-commission-rates-20261228)

- event_id: `tiktok-shop-singapore-commission-rates-20261228` · 360KJT / TikTok Shop 跨境卖家大学 · 2026-12-09T00:51:00Z · age_hours=13 · 🛒 AI 电商自动化
- 360KJT 引 TikTok Shop 跨境卖家大学《【新加坡】TikTok Shop平台佣金规则更新通知》（页面更新 12/7）：2026-12-28 00:00 GMT+8 起调整新加坡站平台佣金，交易手续费仍为 3.27%（含 GST）。360KJT 逐行比对附表：美妆个护、运动户外、家居、服装鞋包等多数类目上调；宠物用品全部三级类目降到 4.36% / 7.63%；部分生鲜、粮油调味 BXP 降到 2.18%；收藏卡牌升到 10.90% / 14.17%。新表部分厨电、电子类目封顶 SGD 50，金饰类 SGD 60，二手手表 SGD 300。BXP 暂停期按标准佣金收费。提醒：不要把新加坡费率套到马来、泰国、越南、菲律宾等站。
- 补充：[AMZ123 快讯 12/9 转述新加坡站佣金调整](https://www.amz123.com/kx/wioslJwp)

### 2. [Shopify Analytics 新增 “Session browser activity” 筛选：可把浏览器追踪没记录到的会话也算进来，营销效果报表（按引荐渠道 / UTM 活动）会显示更多会话、更低转化率](https://changelog.shopify.com/posts/analytics-can-now-count-sessions-that-browser-tracking-misses)

- event_id: `shopify-analytics-session-browser-activity-filter-1208` · Shopify Changelog · 2026-12-08T20:00:00Z · age_hours=18 · 🛒 AI 电商自动化
- Shopify Changelog 12/8 15:00 ET：从 2026-12-08 起，Analytics 新增筛选 “Session browser activity”，选项 Detected（浏览器追踪正常运行，即今天看到的会话）和 Not detected（Shopify 看到了访问，但浏览器追踪没运行，例如被广告拦截或隐私设置拦截、页面加载慢；不一定是机器人）。Not detected 数据从 2026-09-21 起可查。Shopify reports、Analytics 概览、Live View、Sidekick 只显示 Detected，默认会话数不变；已保存的会话报表自动设为 Detected。订单、销售、客户数不受影响。但把会话和销售放在一起的营销效果报表（Performance by referring channel、Performance by UTM campaign）包含全部会话，12/8 起可能显示更多会话和更低转化率。新建报表默认含全部会话。比较报表或时间段时两边要用同一筛选。

### 3. [Amazon 黑五网一后审查 ASIN 费用分类：大批卖家收到通知、账户资金被冻结，历史少付佣金差额被追扣（有卖家被扣 20 余万美元）](https://www.amz123.com/t/uAg8Ptdy)

- event_id: `amazon-asin-fee-category-audit-clawback-1208` · AMZ123 · 2026-12-08T03:38:26Z · age_hours=35 · 🛒 AI 电商自动化
- AMZ123 12/8：黑五网一后，大批卖家收到通知，称部分 ASIN 费用分类异常，相关账户资金被全部冻结；审核期间亚马逊直接从余额扣除历史少付的佣金差价再解冻。有卖家被直接扣除 20 余万美元，负余额不会自动消失，会优先抵扣后续回款。前端展示类目与后台计费类目是两套体系：家居、玩具、运动通常 15%，部分电子类目 8%。申诉区分两种：确属系统归类错误，可提交参数表、实物图、说明书申诉；被认定为卖家主动挂靠低费率类目，申诉成功率极低。业内提醒：收到通知后不要改图或属性掩盖，恢复真实信息，并导出后台费用类别更新报告逐个核对 ASIN。

### 4. [Grok Bot 1.9.0 上线对话内购物车：商品可 Add to cart，顶部 Cart 显示件数并按店铺分组，Checkout 是让 Bot 去结账；设置里 Vault > Payments 的 Confirm purchases 控制是否免确认购买](https://grok.com/product/bot/changelog)

- event_id: `grok-bot-1-9-0-in-chat-cart-1208` · Grok Bot changelog / X · 2026-12-08T00:00:00Z · age_hours=38 · 🛒 AI 电商自动化
- Grok Bot changelog：Latest 1.9.0，Dec 8, 2026（Includes 1.8.0）。New：商品提供 Add to cart；购物车有东西后对话顶部出现带件数的 Cart 按钮；Cart 按店铺列出商品，Checkout 让 Bot 去结账，Clear cart、Remove、Cancel checkout 在菜单里。Fixed：问 Bot 在哪里开启“不再询问、直接批准购买”时，Bot 指向 Settings 中 Vault > Payments 下的 Confirm purchases；失败订单的收据会写出商店或银行给出的简短原因；Buy now 只在价格为美元时询问是否以后自动批准购买。Marketplace Pulse 创始人 @juokaz 12/9 观察：目前不使用 agentic commerce 协议，点 Checkout 会在 Grok 的浏览器里打开商店网站、加入列出的商品并开始结账。
- 补充：[@juokaz（Marketplace Pulse 创始人）12/9：Checkout 在 Grok 浏览器打开商店网站，未用 agentic commerce 协议](https://x.com/juokaz/status/2130576408443523190)
- 补充：[@alexmichael 12/9：Grok Bot now has a cart（约 1.8k 曝光）](https://x.com/alexmichael/status/2130489481799331949)

### 5. [TikTok Shop 上线“用户之声”（VoC）：集中展示差评和商品质量相关退货，按问题类别分组，可追到具体订单](https://www.cifnews.com/news/7ae3d68b5114)

- event_id: `tiktok-shop-voice-of-customer-voc-1209` · 雨果跨境 / TikTok Shop · 2026-12-09T10:11:08Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/9 北京时间 18:11 发布（转述平台说明）：VoC 是面向商家的分析工具，路径 商家中心 > 账户健康 > 用户之声；分阶段推出，需在商家中心确认店铺是否开放。概览页展示过去 30 天收到负反馈的商品，默认按负反馈订单数降序；负反馈率 = 有文字的差评或商品质量相关退货的买家确认送达订单占比，每笔订单只算一次。商品洞察页可从问题类别下钻到订单明细和反馈来源。VoC 本身不发布或管理处罚；说明文字明确这些类别“并非 TikTok 对任何商品有缺陷、不安全、不合规的判定”。
- 补充：[雨果跨境 12/9 北京时间 18:16：配套的产品质量投诉与最佳做法指南](https://www.cifnews.com/news/0f47f22f5284)

### 6. [Amazon Ads 12/6 起旧版 Sponsored Brands（version 1）在报表 API 和 Marketing Stream 里改用 18 位 campaign ID；Stream 会重写过去 70 天的数据](https://ppc.land/amazons-oldest-sponsored-brands-campaigns-lose-their-13-digit-report-ids/)

- event_id: `amazon-ads-legacy-sponsored-brands-18-digit-campaign-id-1206` · PPC Land / Amazon Ads API 发布说明 · 2026-12-09T11:10:36Z · age_hours=3 · 🎨 创意广告
- PPC Land 12/9 引 Amazon Ads API 发布说明（12/6）：旧版 Sponsored Brands 活动原来在报表里用 13 位 ID，从 12/6 起改为与活动管理一致的 18 位 ID。Sponsored Products、Sponsored Display、Sponsored TV、Amazon DSP 和较新的 Sponsored Brands 不变。Marketing Stream 订阅方会看到过去 70 天受影响的行被删除后以新 ID 重发；切换前保存的数据仍是旧 ID，新旧对齐需要自己做映射。

### 7. [Search Console API 开放生成式 AI 表现数据和平台属性：scope=generativeAi 可取 AI Overviews / AI Mode 等的点击、展示、CTR，数据回溯到 5/18](https://www.seroundtable.com/google-sc-ai-api-access-42726.html)

- event_id: `gsc-api-generative-ai-performance-platform-properties-1209` · SERoundtable · 2026-12-09T14:05:00Z · age_hours=0 · 🎨 创意广告
- SERoundtable 12/9 9:05am ET 引 Google 公告：Search Analytics API 新增可选参数 scope，设为 generativeAi 时返回生成式 AI 功能（AI Overviews、AI Mode、Discover 中的生成式 AI）的 clicks、impressions、CTR，不含平均排名和查询级拆分。平台属性（YouTube、Instagram、TikTok、X）可通过 Sites API 返回的 sc-creator-profile: 前缀 siteUrl 查询。

### 8. [Nano Banana 3 发布：可在图片里选中单个物体或一行文字移动、改色、改写，其余部分不变；企业用户可在 Google Ads 使用](https://www.searchenginejournal.com/google-ads-nano-banana-3/600633/)

- event_id: `google-nano-banana-3-object-level-image-editing-1208` · SEJ / Google · 2026-12-08T17:00:22Z · age_hours=21 · 🎨 创意广告
- SEJ 12/8 引 Google 公告：Nano Banana 3 支持用点选、涂鸦或文字提示选中图片里的对象并修改，其余不变；可把平面图拆成背景、物体、文字图层；按 hex 色值改色；生成透明背景素材；在 Gemini API 和 Google Flow 生成可编辑文字的 SVG。12/8 起全球推出，部分功能取决于产品；Google 推出列表写明企业用户通过 Google Ads 可用。
- 补充：[Google 官方博客：Nano Banana 3 brings precise creative control to your images](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

### 9. [Digiday：OpenAI 为 ChatGPT Ads 提供节日激励，最慷慨的一套每品牌最高 $300,000 广告额度，每项都需至少 $100,000 合格花费](https://digiday.com/media-buying/openai-is-paying-advertisers-to-help-chatgpt-ads-hit-its-first-year-numbers/)

- event_id: `openai-chatgpt-ads-holiday-incentives-digiday-1209` · Digiday · 2026-12-09T05:01:00Z · age_hours=9 · 🎨 创意广告
- Digiday 12/9：OpenAI 给新老广告主提供多种激励，主要节日项目 10/15 开始、12/31 结束，含三项。老广告主：超出约定基线至少 $100,000 的部分可拿 20% 额度，上限 $300,000。新广告主或离开至少 60 天后回来的：首个 $100,000 花费拿 10% 额度，上限 $10,000。第三项面向试用 Conversion Optimization 的广告主。

### 10. [AdRoll Q4 报告：10/1–11/29 面向新受众的展示广告 CPM 同比 -44.6%，再营销 -18%，ABM +17%](https://ppc.land/adroll-holiday-display-ads-for-new-shoppers-cost-44-6-less-than-in-2025/)

- event_id: `adroll-q4-2026-holiday-display-cpm-1209` · PPC Land / AdRoll · 2026-12-09T10:00:51Z · age_hours=4 · 🎨 创意广告
- PPC Land 12/9：AdRoll 发布 2026 Q4 State of Digital Advertising Report。10/1–11/29 对新访客的展示广告平均 CPM 同比低 44.6%（Q3 为 -45.0%）；展示再营销 -18%；ABM +17%（Q3 +4.4%）。报告只给百分比，没有美元价格和国别拆分，窗口截止于网一前一天。

### 11. [Google December 2026 spam update 已完成：12/8 约 3:00am ET 开始，12/9 7:43am ET 完成，只花了一天](https://www.seroundtable.com/google-december-2026-spam-update-done-42721.html)

- event_id: `google-december-2026-spam-update-done-1209` · SERoundtable · 2026-12-09T12:45:00Z · age_hours=1 · 🎨 创意广告
- SERoundtable 12/9 7:45am ET：Google 写 “The rollout was complete as of December 9, 2026.” 更新于 12/9 7:43am ET 完成（SERoundtable 正文与首页列表对开始日期写法不一致，这里只写完成时间）。作者预计 12 月核心更新可能很快开始。站长反馈有流量波动，也有人建议先别急着改。

### 12. [Meta 败诉：欧盟普通法院驳回 Meta 对 2023 年 EDPB 行为广告禁令的全部诉求](https://ppc.land/meta-loses-eu-court-fight-over-2023-ban-on-behavioural-advertising-data/)

- event_id: `meta-eu-general-court-behavioural-ads-data-1209` · PPC Land · 2026-12-09T13:57:40Z · age_hours=0 · 🎨 创意广告
- PPC Land 12/9：欧盟普通法院（T-8/24，五名法官）驳回 Meta Platforms Ireland 的全部诉讼理由，EDPB 2023 年 10 月 27 日的紧急约束性决定继续完全有效，即不能基于用户合同或自身商业利益处理 Facebook / Instagram 用户个人数据用于行为广告；Meta 承担诉讼费。

### 13. [Botify 推出 Agent Journeys：回放 Meta Muse、Grok Bot 等 AI 购物助手在零售网站上的访问，看在哪一步没买成（开放候补名单）](https://ppc.land/botify-will-replay-ai-agents-shopping-trips-to-show-where-sales-stall/)

- event_id: `botify-agent-journeys-ai-shopping-agents-1208` · PPC Land / Botify · 2026-12-08T21:20:53Z · age_hours=17 · 🛒 AI 电商自动化
- PPC Land 12/8：Botify 发布 Agent Journeys，可回放受支持 agent 的会话，看它们在哪里被拦下，再用 Botify 自动化处理问题。首批支持 Meta Muse 和 Grok Bot。尚未全面开放，今天开候补名单，先面向部分零售客户。Botify 称普通网店来自 AI 助手的访问同比增长 275%。

### 14. [Shopee 马来西亚、泰国 PSP 计划：2027/1/1 起用虚拟账户收款的卖家，需确认收款服务商在六家获批名单内](https://www.360kjt.com/en/news/shopee-malaysia-thailand-psp-whitelist-20270101)

- event_id: `shopee-malaysia-thailand-psp-program-20270101` · 360KJT / Shopee Seller Education Hub · 2026-12-08T00:50:00Z · age_hours=37 · 🛒 AI 电商自动化
- 360KJT 12/8 引 Shopee 马来西亚（页面日期 12/3）和泰国（12/2）卖家教育中心：2027-01-01 起对使用虚拟账户接收销售款的卖家实施 PSP 计划。首批获批六家：Airwallex、Ksher、LianLian、PingPong、Sunrate、WorldFirst。官方没说是否适用于跨境店，也不涉及其它站点。

### 15. [Amazon 线上视频真人审核：审核员要求法人现场操作后台（演示移仓、创建移除订单、新建 FBA 发货计划、设置优惠券），当天通过](https://www.amz123.com/kx/3dsw7XfO)

- event_id: `amazon-video-verification-legal-rep-operate-backend-1209` · AMZ123 快讯 · 2026-12-09T10:20:16Z · age_hours=4 · 🛒 AI 电商自动化
- AMZ123 快讯 12/9：一场亚马逊线上视频真人审核中，审核员要求法人现场操作店铺后台，包括演示移仓、创建移除订单、新建 FBA 发货计划和设置优惠券；该店铺已无有效库存、商品链接已被移除，法人如实说明页面功能限制。视频审核当天通过，卖家随后收到账户重新激活邮件。

### 16. [Google Tag Manager 网页容器新增地理位置变量：Visitor Country、Visitor Region 和 Geographic Match](https://ppc.land/google-tag-manager-hands-tags-the-visitors-country-and-region/)

- event_id: `gtm-geographic-variables-web-containers-1208` · PPC Land · 2026-12-08T19:24:54Z · age_hours=19 · 🎨 创意广告
- PPC Land 12/8：GTM 发布说明 “Geographic variables for web containers”：两个内置变量返回访客国家和区域代码；用户自定义的 Geographic Match 判断访客是否在指定国家、区域或预设组（如 Europe）内，返回 true/false。Simo Ahava 称位置来自 Google 加载标记库时的 IP 反查，属于估计值。

## 延伸阅读

### 1. [TikTok Shop 美区跨境店铺恢复直邮模式申请通道：申请前需完成 SPM 认证，直邮店铺保证金已调整为 3000 美元](https://www.amz123.com/kx/u7FBLuva)

- AMZ123 快讯 · 2026-12-09T07:17:44Z · age_hours=7 · 🛒 AI 电商自动化
- AMZ123 快讯 12/9：TikTok Shop 美区跨境店铺开始恢复直邮模式申请；申请前需完成 SPM（新锐商家）认证，直邮店铺保证金已调整为 3000 美元。与昨日选题“美区直邮保证金 $1,500→$3,000”同一事件，只作延伸参考。

### 2. [亚马逊欧洲站 2027 年费用调整：家居亚麻、地毯中售价 ≤£20/€20 的商品佣金从 15% 降至 8%](https://www.cifnews.com/news/51f309c4731a)

- 雨果跨境 · 2026-12-09T10:32:44Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/9 北京时间 18:32：大部分调整自 2027-01-15 生效；家居亚麻制品和地毯品类低价商品佣金 15%→8%；另有 7 个品类新增低价 FBA 优惠资格。与 12/4 选题 amazon-eu-uk-fba-referral-fees-2027-jan15 同一事件，不复用为选题。

### 3. [OpenAI：ChatGPT hero 广告单元（16:9）仍在 Ads Manager 推送中，未开放前先用 1:1 方形图](https://www.seroundtable.com/openai-chatgpt-hero-ad-units-42712.html)

- SERoundtable · 2026-12-09T12:51:00Z · age_hours=1 · 🎨 创意广告
- SERoundtable 12/9 7:51am ET 引 OpenAI 帮助文档：“Hero image ads (16:9) are still rolling out in Ads Manager and may not yet be available for your account.”；可用前用 square (1:1) images。

### 4. [Google Shopping 广告轮播上出现 AI 披露标签（圆环 i + AI 字样）](https://www.seroundtable.com/google-shopping-ads-ai-label-42711.html)

- SERoundtable · 2026-12-09T12:31:00Z · age_hours=2 · 🎨 创意广告
- SERoundtable 12/9 7:31am ET：LinkedIn 用户分享截图，Search 中 Shopping 广告轮播出现 AI 文字和圆圈 i 的披露标签；SERoundtable 此前多次报道过 Google Ads 的 AI 标签版本。

### 5. [Google 搜索与广告负责人 Nick Fox：过去几周开始试点针对早期研究类问题的搜索广告](https://www.searchenginejournal.com/google-nick-fox-discovery-ads-pilot/600671/)

- SEJ · 2026-12-08T23:05:08Z · age_hours=15 · 🎨 创意广告
- SEJ 12/8：Fox 在 12/7 Fortune Brainstorm AI 表示试点处于 “early stages”，Google 此前 “never really had an ad product in search at the discovery level”；他把这放在 Google 转向 AI 搜索的第二阶段（变现阶段）。

### 6. [Amazon Ads Data Manager 新增 17 个 v1 API 操作（公开测试），旧 /adm/ 接口继续可用，未定关闭日期](https://ppc.land/amazon-builds-a-second-front-door-for-advertiser-data/)

- PPC Land · 2026-12-09T11:05:11Z · age_hours=3 · 🎨 创意广告
- PPC Land 12/9：发布说明日期 11/30，新接口在 /adsApi/v1/ 路径下；可上传内容没有新增，国家覆盖仍为 18 个。

### 7. [可口可乐 AI 生成的圣诞广告 “Holidays Are Coming” 在 System1 2026 圣诞榜获第一（同分靠 Spike Rating 胜出）](https://ppc.land/coca-colas-ai-made-ad-wins-system1s-christmas-ranking-on-a-tiebreak/)

- PPC Land / System1 · 2026-12-09T13:02:31Z · age_hours=1 · 🎨 创意广告
- PPC Land 12/9：60 秒版本得满分 5.9 Stars，与第二名 Morrisons 同分，Spike Rating 1.70 对 1.68；它是前十里唯一用生成式 AI 制作的广告，System1 把胜出归因于沿用多年的卡车和音乐。分数是预测，不是销售结果。

### 8. [Practical Ecommerce 本周新电商工具：Videowise 与 Meta 合作直播购物广告、Google Favorites、Search Console AI 指标等](https://www.practicalecommerce.com/new-ecommerce-tools-december-8-2026)

- Practical Ecommerce · 2026-12-08T14:56:48Z · age_hours=23 · 🛒 AI 电商自动化
- Practical Ecommerce 12/8：品牌可排期直播购物节目，并在直播时作为 Facebook 直播视频广告推广，同时在自家网店直播；Instagram 集成即将推出。

### 9. [ChatGPT Ads 的 Sponsored Business Agents：广告带 “Start chat” 按钮，广告主看不到对话内容](https://ppc.land/chatgpt-ads-get-a-start-chat-button-but-advertisers-dont-see-the-chats/)

- PPC Land · 2026-12-08T20:50:47Z · age_hours=17 · 🎨 创意广告
- PPC Land 12/8：OpenAI 12/7 更新设置指南；该格式只在优化转化的活动中运行，仍在向符合条件的账户推送，达到 25 次对话后有更深入的洞察。

### 10. [OpenAI 计划 12/11 停止运行 custom GPTs，迁移到 plugins：指令和已连接应用可迁移，自定义 actions 和所选模型不迁移](https://ppc.land/custom-gpts-face-a-december-11-shutdown-as-openai-moves-them-to-plugins/)

- PPC Land · 2026-12-08T20:45:38Z · age_hours=17 · 🤖 AI 前沿
- PPC Land 12/8 引 OpenAI 帮助中心 FAQ：页面上的详细日期写给 Enterprise 工作区，其它计划“可能”同一时间线。

### 11. [AMZ123：TikTok 计划 2027 年 4 月在韩国推出 TikTok Shop，投入约 1 万亿韩元](https://www.amz123.com/t/mjlaQUbz)

- AMZ123 · 2026-12-09T02:01:30Z · age_hours=12 · 🛒 AI 电商自动化
- AMZ123 12/9 引外媒：重点用于培养创作者和建设配送基础设施；Mobile Index 数据显示 2026 年 10 月 TikTok 韩国月活 759 万。

### 12. [Amazon Ads 给英国高脂糖盐（HFSS）食品广告规则单独开了一个帮助页](https://ppc.land/amazon-gives-its-uk-junk-food-ad-rules-a-page-of-their-own/)

- PPC Land · 2026-12-08T19:11:39Z · age_hours=19 · 🎨 创意广告
- PPC Land 12/8：美国版“禁止产品和服务”页不再包含英国 HFSS 部分；英国法律本身没有变化，相关限制自 2026-01-05 起适用。

### 13. [Shopee 新加坡海外仓更新入库规范：未预约或在预约时段外送货将被拒收](https://www.cifnews.com/news/a9c28c452f4a)

- 雨果跨境 · 2026-12-09T10:25:12Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/9 北京时间 18:25 引 Shopee 卖家学习中心（更新日志 11/26 新增文章）：送货须在预约时段内，仓库按先到先服务安排入库。

### 14. [Google 个性化广告政策近一年改了六次：两次放宽、一次收回权限、两次补充限制性措辞、一次重组页面](https://ppc.land/google-edited-its-ad-targeting-rulebook-six-times-in-under-a-year/)

- PPC Land · 2026-12-09T07:55:29Z · age_hours=6 · 🎨 创意广告
- PPC Land 12/9：截至 12/7，Google 2026 变更日志没有该政策的新通知；规则现在还取决于活动类型和展示位置。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

TikTok Shop 新加坡站 12 月 28 日起调整平台佣金，做东南亚的卖家可以对照一下。

对你意味着三件事。

第一，多数三级类目佣金上调：从 7.085%（BXP）/ 9.810%（非 BXP）升到 8.72% / 11.99%，包括美妆个护、家居、服装鞋包等。
第二，不是所有类目都涨。宠物用品全部三级类目降到 4.36% / 7.63%，部分生鲜、粮油调味 BXP 降到 2.18%。
第三，交易手续费不变，仍为 3.27%。

30 分钟：导出新加坡站在售商品，标上三级类目和是否加入 BXP，对照官方附表算每单佣金差额。涨佣的看毛利，降佣的看有没有促销空间。

（来源：360KJT 引 TikTok Shop 跨境卖家大学通知；新加坡费率不要套到其他站点。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。费率来自 360KJT 对官方附表的逐行比对；无感叹号。

### 草稿 2 · 避坑指南 · hook: 大部分人用 X 的方式是错的

大部分人看到 Shopify 转化率下降，第一反应是流量变差了。

Shopify 12/8 在 Analytics 新增筛选 “Session browser activity”。Detected 是浏览器追踪正常运行的会话，也就是你今天看到的会话；Not detected 是 Shopify 看到了访问、但浏览器追踪没运行，比如被广告拦截或隐私设置拦下。

默认的 Shopify reports、Analytics 概览、Live View 只显示 Detected，数字不变。

但 Performance by referring channel、Performance by UTM campaign 这类营销效果报表会包含全部会话，可能显示更多会话、更低转化率。

比较两个时间段之前，先确认两边用的是同一个筛选。

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「大部分人用 X 的方式是错的」。事实来自 Shopify Changelog 12/8；开头是对常见反应的概括，不是数据；无感叹号。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

把 Grok Bot 1.9.0 的购物车和你店铺的结账页连起来看。

官方 changelog（Dec 8）：商品可以 Add to cart，对话顶部出现带件数的 Cart，按店铺分组；Checkout 是让 Bot 去结账。问 Bot 在哪里开启“不再询问、直接批准购买”时，它指向 Settings 里 Vault > Payments 下的 Confirm purchases。

Marketplace Pulse 创始人 @juokaz 观察到：点 Checkout 后，会在 Grok 的浏览器里打开商店网站，加入列出的商品并开始结账。

也就是说，AI 助手最后看到的，还是你的商品页和结账页。

30 分钟：用自家一个商品走一遍加购和 Checkout，截图记录它卡在规格、地址、运费还是支付，把卡住的字段列成 listing 优化候选。

- tags: 🛒 AI 电商自动化, 🤖 AI 前沿
- reasoning: 对应今日选题 4（D4：Grok Bot×电商运营）。市场快照今日 BTC 为背景，未写入本条，避免投资相关联想；Checkout 流程来自 @juokaz 个人观察，已注明“观察到”；无感叹号。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **平台费率/分类 × 卖家自查：同一周里两笔“事后算账”**：TikTok Shop 新加坡 12/28 起调整平台佣金，多数类目上涨、宠物等下降；Amazon 黑五网一后审查 ASIN 费用分类，对历史少付佣金差额追扣。两件事都和“商品被归到哪个费率/类目”有关。本周动作：把店铺商品按平台计费类目列一张表，标出 12/28 前后的费率和存疑的分类，先算差额，再决定调价或补证据。
- **报表口径 × AI 助手购物：数字和结账路径都在变**：Shopify 新增 “Session browser activity” 筛选，营销效果报表可能多了会话、转化率变低；Grok Bot 1.9.0 在对话里加了购物车，Botify 推出回放 AI 购物助手访问的 Agent Journeys。对独立站卖家，一边要确认报表口径，一边要看 AI 助手在自己店铺的结账页卡在哪里。

## 本周表现摘要

- period: 2026-12-01 ~ 2026-12-09
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导。今日新事件集中在平台费率与费用分类（TikTok Shop 新加坡佣金、Amazon ASIN 费用分类审查）、报表口径（Shopify 会话筛选）和 AI 助手购物（Grok Bot 1.9.0 对话内购物车、Botify Agent Journeys）。Grok Bot changelog 最新为 1.9.0（12/8，含 1.8.0），新增对话内购物车，属于 D4 的 Grok Bot×电商运营方向，今日 D4=1。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207, merchant-center-unified-pricing-view-promotions-clicks-split-1208, tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208, amazon-display-impression-counting-2027-cpm-baseline-1208, walmart-item-level-return-rate-enforcement-jan2027-1208, pomelli-photo-to-promo-video-social-ab-test-1208

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- 360KJT（TikTok Shop 跨境卖家规则追踪）（medium）：连续两天提供带官方页面日期和附表比对的 TikTok Shop 规则解读（12/8 欧盟 GPSR，12/9 新加坡佣金），适合作为东南亚/跨境规则源
- Shopify Changelog（changelog.shopify.com）（medium）：RSS 本轮 SSL 超时，但网页 feed（shopify_feed.xml）可打开；12/8 Analytics 会话筛选为官方一手来源

**demote**

- 雨果跨境 / 亿邦动力 / AMZ123 RSS（medium）：RSS 仍 404 或解析失败；网页列表（雨果跨境跨境快讯、AMZ123 快讯 /kx）可打开，建议按网页列表抓取

**add**

- Grok Bot changelog（grok.com/product/bot/changelog）（medium）：D4 方向的一手来源；x.ai/changelog/bot 会跳转到该地址

### topic_library

**archive**

- （无）

**add**

- 平台费用分类与佣金审查（Amazon ASIN 费用分类、TikTok Shop 佣金表）（medium）：直接影响卖家毛利和现金流，可做成按类目核对的自查清单
- AI 助手购物车与结账路径（Grok Bot 对话内购物车、Botify Agent Journeys）（low）：Grok Bot×电商运营 D4 方向，适合从卖家视角检查商品页和结账页

### positioning_drift

- 今日 5 个选题里 4 个是平台费率/报表/工具规则，AI 生图/生视频素材题为 0（Nano Banana 3 只进必看） → 若本周素材方向继续缺席，可在 Nano Banana 3 等官方更新上补一个素材小测试题（low）

（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（24 个源成功；SERoundtable、Shopify changelog 等部分源 RSS 失败或超时，改用网页列表和网页 feed 抓取）、SERoundtable / PPC Land / SEJ / Digiday / 雨果跨境 / AMZ123 / 360KJT / Practical Ecommerce / Google 博客等文章页抓取（46 个）、Shopify changelog 与 Grok Bot changelog 核对（最新 1.9.0，12/8）、X 公开搜索（Grok Bot 1.9.0 购物车等，5 次成功；另有数次 HTTP 429 共享限流未返回数据）、Day1 Global 市场快照、48h 与 event_id 去重、Topic Scope 打分与跨日去重、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用，未读取收藏文件）；pending 根目录只有 11 月初旧条目，无新排期长文，未自动升 topic；pending/archive 冷邮件条目未提升；content-engine ideas/ 与 Writer 交接未触发。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未建 Typefully 草稿、未通知任何 Bot 或人。
