# ContentOS Daily Briefing -- 2026-12-08

- generated_at: 2026-12-08T14:35:00Z（America/New_York 周二场）
- pass: tuesday-9am-ET-no-BDC-post-researchy
- raw_material_count: 371（RSS/Atom 25 个源 48h 窗内去重条目 230 + 补充 RSS（Google 博客 4、MarTech 8）+ X 公开搜索 3 次共 75 条 + 本轮打开的文章/官方页/帮助页约 51（含 Shopify changelog、Grok Bot changelog）+ WebSearch 3 次；含重叠，不是 371 个独立事件。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=0
- must_reads: 20 · also: 16 · topics: 5 · drafts: 3

## 发布策略

今日是周二（America/New_York），适合发平台口径/规则解读和成本账。市场快照抓取于 2026-12-08T14:15:44.793Z（约早上 9:15 ET），美股字段 marketState=closed，价格视为周一收盘/周二盘前：NVDA 130.87（-5.72%）/ TSLA 368.12（-10.36%）/ SHOP 147.02（+3.78%）/ GOOG 283.98（+0.79%）；S&P 500 7222.54（-1.02%），VIX 22.68（-2.49%）。BTC 约 47571（24h +1.99%），Crypto Fear & Greed=3（Extreme fear），CNN Fear & Greed=32（fear），btcScore=19.8（恐慌），ETF 每日净流入约 2.14 亿美元。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/7）必看事件（Amazon DVA+、ChatGPT Ads GA4、圣诞后一周预算、Google Trends、Grok University、Metricool TikTok 报告等）今日不再进必看；Metricool 报告的 PPC Land 版本、Google 意大利 Shopping 暂停提醒只作背景。Grok Bot changelog 最新仍为 1.7.0（12/3）；近 24h X 上 Grok Bot 讨论以 Grok University 课程清单和多 Bot 玩法为主，缺少新的配置/常规流程/×电商运营增量，D4=0。未自动发帖，也未通知任何人。

## 今日选题

### 1. Merchant Center 的 Promotions 报告不再包含降价徽章带来的点击：节前对账先把“促销点击”和“价格点击”拆开看

- theme_slug: `merchant-center-unified-pricing-view-promotions-clicks-split-1208`
- admission: c+a · heat: high · format: 避坑指南
- tracks: 🛒 AI 电商自动化, 🎨 创意广告
- tags: 平台可改字段, 商家数字
- hooks: X 刚发布/更新了，对你意味着三件事 / 你的促销点击可能没少，只是被搬走了
- angle: 来源：Merchant Center 公告《Introducing the Unified Pricing View in Merchant Center》（PPC Land 12/7、SERoundtable 12/7 引原文）。Analytics > Pricing 顶部新增记分卡 “How prices affect clicks to your online store”，五行：Clicks、Sale prices、Promotions、Price changes、Automated discounts；前四行合并免费 listing 和 Shopping ads，Automated discounts 只算广告；没开通的功能对应行不显示。Promotions 报告只剩促销本身，Google 说 sale prices、price drops 这类非促销徽章的点击已移走，“你可能会注意到 Promotions 标签页的总点击有变化”，没说旧周期是否重算。30 分钟动作：1）打开 Analytics > Pricing 看新记分卡，截图五行数字。2）打开 Analytics > Products > Promotions，对比本周和上周的总点击；如果下降，先别当成促销失效。3）把周报里的“促销点击”拆成两列：Promotions（促销）+ Pricing 里的 Sale prices / Price changes。4）在报表备注里写上 12/7 口径变更，跨 12/7 的同比加注。
- reasoning: 命中 Admission (c)：Merchant Center 报表口径变化，Promotions 报告范围缩小、新增 Pricing 记分卡；(a)：投放/报表侧 30 分钟可做拆分对账。platform_family: Google（今日 1/2）。近 7 日无 Merchant Center 定价报表题（12/5 google-mc-ai-generated-shipping-policy-review 为配送政策，不同主题）。评分卡约 80（赛道 23 / 动作 21 / 新鲜 15 / 证据 13 / 渠道 4 / 差异 4）。

### 2. TikTok Shop 美区直邮跨境卖家：基础保证金 12/23 从 $1,500 涨到 $3,000，12/28 前没补足会被撤销直邮权限，先算清要多压多少钱

- theme_slug: `tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208`
- admission: b+c · heat: high · format: 避坑指南
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段, 商家数字
- hooks: X 刚发布/更新了，对你意味着三件事 / 直邮权限和 $1,500，你要保哪个
- angle: 来源：雨果跨境 12/8 北京时间 18:03 发布的《店铺保证金规则（美国跨境非全托管商家）》。保证金分基础、类目、风险场景三类；自 2026-12-23 起，已开通美国跨境直邮的商家基础保证金由 $1,500 调为 $3,000，未开通直邮的维持 $1,500。12/23 前已入驻且开通直邮的需补缴至 $3,000；12/28 前未足额缴纳的，平台撤销直邮权限，撤销后基础保证金标准恢复 $1,500。风险场景保证金 $500–$10,000 浮动。30 分钟动作：1）在商家中心 > 财务 > 保证金查看当前总额和分项，确认店铺是否属于“已开通直邮”。2）直邮店铺：把需补缴的 $1,500 列进 12/28 前的现金流计划，和 12 月备货、广告充值排优先级。3）比较直邮和海外仓的履约成本与时效：如果不想多压 $1,500，评估是否改走非直邮模式（撤销直邮后标准回到 $1,500）。4）顺手看有没有风险场景保证金，避免只算基础保证金。
- reasoning: 命中 Admission (b)：成本结构主张 + 可归因数字（$1,500→$3,000，补缴 $1,500，12/23、12/28 两个日期）；(c)：平台规则变更，影响保证金缴纳和直邮权限。platform_family: TikTok（今日 1/2）。近 7 日 TikTok 题为 12/6 earnings analytics、shoppable carousel，12/7 TikTok Shop 澳洲只进必看，无保证金 slug。评分卡约 81（赛道 24 / 动作 20 / 新鲜 15 / 证据 12 / 渠道 5 / 差异 5）；来源为雨果跨境转述的规则文本，本轮未登录卖家中心核对。

### 3. Amazon 1/1 起改展示广告曝光计数：报告曝光预计平均少 63%，年底前给 CPM 和 CTR 存一份旧口径基线

- theme_slug: `amazon-display-impression-counting-2027-cpm-baseline-1208`
- admission: b+a · heat: medium · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 商家数字
- hooks: 把 X 和 Y 连起来看 / CPM 涨了，不一定是竞价变贵了
- angle: 来源：Digiday Ad Tech Briefing 12/8。Amazon Ads 从 1/1 起，把 Amazon Store 上数字视频和音频展示广告的曝光从“开始下载”改为“出现在买家屏幕上”才计数，预计受影响库存报告曝光平均减少 63%；MRC 认证的可见曝光指标不变。Google 2/17 在 Google Ad Manager 和 AdSense 从 count-on-download 改为 begin-to-render。代理商 January Digital：报告曝光变少、CPM 变高、可见度和 CTR 变强，但按 ROAS/CPA 评估则花费计划不变。30 分钟动作：1）导出 12 月 Amazon 展示类广告（视频/音频展示）的 impressions、spend、clicks、orders。2）算 CPM = spend ÷ impressions × 1000 和 CTR，标注“旧口径基线”。3）1 月用同一公式重算，把 CPM 上升拆成“口径变化”和“真实竞价变化”两部分；用订单和 ROAS 判断效果，不看 CPM。4）如果给客户或老板出月报，提前写一句口径说明。
- reasoning: 命中 Admission (b)：成本结构主张 + 可归因数字（报告曝光平均 -63%，1/1、2/17 日期）；(a)：投放侧 30 分钟可存基线。platform_family: Amazon（今日 1/2；Google 部分仅作补充）。近 7 日无曝光计数题。评分卡约 76（赛道 22 / 动作 19 / 新鲜 14 / 证据 12 / 渠道 4 / 差异 5）。63% 为 Amazon 对受影响库存的预计平均值，不是所有广告。

### 4. Walmart 2027 年 1 月起按单品查退货率：账户整体达标也护不住问题商品，节前先导出单品退货表

- theme_slug: `walmart-item-level-return-rate-enforcement-jan2027-1208`
- admission: c+a · heat: medium · format: 避坑指南
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 大部分人用 X 的方式是错的 / 整体退货率达标，不代表每个商品安全
- angle: 来源：PPC Land 12/7 拆解 Walmart 11/6 发布说明《Prepare for item-level Return Rate enforcement》。Walmart 将在账户整体 Return Rate 外提供单品级 Return Rate；2027 年 1 月起，卖家责任退货率高的商品可能收到警告或被暂时下架（unpublished / deactivated，两份文件用词不同），即使账户整体达标。账户标准：新品 ≤6%、Resold ≤9%，过去 60 天；卖家责任原因四类：缺陷、损坏、发错货、迟到。单品“高”的阈值未公布。30 分钟动作：1）Seller Center > Orders > Returns > View returns insight，导出 item-level Return Rate、退货件数和主要退货原因。2）按退货率从高到低排，挑出高于账户标准（6%）的商品。3）按原因对症：缺陷找工厂、损坏改包装、发错货核对 listing 图片/描述和 UPC、迟到改物流和时效设置。4）这些商品如果在投 Walmart Connect Sponsored Products，记下活动；官方没说商品被下架后广告怎么处理，先准备暂停方案。
- reasoning: 命中 Admission (c)：平台新增单品级绩效执行，可能导致单品下架；(a)：listing/客服侧 30 分钟可导出单品退货表并按原因整改。platform_family: Walmart（不在列明家族中，单独计）。近 7 日无 Walmart 题。评分卡约 74（赛道 22 / 动作 20 / 新鲜 11 / 证据 12 / 渠道 4 / 差异 5）；发布说明本身是 11/6，PPC Land 12/7 才系统拆解，新鲜度扣分。发布说明早于 48h，但报道在窗内。

### 5. 素材：用 Google Labs 免费的 Pomelli 把 3–5 张产品照片做成竖版促销视频，和原图放在同一条社媒位做一次小测试

- theme_slug: `pomelli-photo-to-promo-video-social-ab-test-1208`
- admission: a · heat: medium · format: 工具实测
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: AI 生视频
- hooks: X 刚发布/更新了，对你意味着三件事 / 几张产品图，能不能变成一条能投的竖版视频
- angle: 来源：Google 博客 12/7《Pomelli can now turn your photos and video clips into short promo videos》（PPC Land 12/7 拆解）。三种格式：几张店铺/产品照片 → 带音乐、品牌色和字体文字的竖版多场景促销视频；手机原始片段 → 自动挑精彩片段剪集锦（可选字幕和音乐）；静图 → 短循环动图。生成后下载，自己发社媒；英文、免费、18+，限 Pomelli 已开放国家（PPC Land 数了 202 个国家和地区）。未说明模型和时长。30 分钟动作：1）挑一个主推 SKU，准备 3–5 张不同角度的产品/场景照片。2）在 Pomelli 生成一条竖版促销视频，检查文字有没有写包装上没有的卖点。3）同一产品导出一张静图，两条分别发在同一社媒账号相近时段，或放进同一广告组做对照。4）3 天后比 CTR / 完播 / 互动，决定下一批素材用哪种。
- reasoning: 命中 Admission (a)：素材侧 30 分钟可执行（照片→视频→小测试）。platform_family: Google（今日 2/2，与选题 1 合并到上限）。近 7 日无 Pomelli 或照片转视频题；补位 profile_longterm 重点方向“AI 生视频”。评分卡约 72（赛道 21 / 动作 20 / 新鲜 14 / 证据 10 / 渠道 4 / 差异 3）。未实测生成效果，官方写 “Results may vary”。

## 今日必看

### 1. [Merchant Center 上线 Unified Pricing View：sale price、price drop 带来的点击从 Promotions 报告移到 Pricing 页新记分卡](https://ppc.land/merchant-centers-promotions-report-loses-sale-price-clicks-to-new-scorecard/)

- event_id: `google-mc-unified-pricing-view-promotions-clicks-1207` · PPC Land / Merchant Center 公告 · 2026-12-07T20:56:09Z · age_hours=17 · 🛒 AI 电商自动化
- PPC Land 12/7 + SERoundtable：Merchant Center 公告《Introducing the Unified Pricing View in Merchant Center》。Analytics > Pricing 顶部新增记分卡 “How prices affect clicks to your online store”，五行：Clicks、Sale prices、Promotions、Price changes、Automated discounts（前四行合并免费 listing 与 Shopping ads，只有 Automated discounts 仅算广告）；没开通的功能对应行不显示。Promotions 报告（Analytics > Products > Promotions）只看促销，Google 原话：sale prices、price drops 等非促销徽章的点击已移到 Pricing，Promotions 标签页的总点击可能出现变化；未说明旧周期是否重算。
- 补充：[SERoundtable 12/7 引公告原文：五行定义与 Promotions 报告变化](https://www.seroundtable.com/google-merchant-center-unified-pricing-view-42706.html)

### 2. [Digiday：Amazon 1/1 起改 Amazon Store 展示/视频/音频广告的曝光计数（开始下载→出现在屏幕上），预计受影响库存报告曝光平均 -63%；Google 2/17 改 GAM/AdSense](https://digiday.com/media-buying/ad-tech-briefing-how-amazon-and-google-will-rewrite-the-rules-of-ad-impression-counting-in-2027/)

- event_id: `amazon-google-ad-impression-counting-2027-1208` · Digiday · 2026-12-08T05:01:00Z · age_hours=9 · 🎨 创意广告
- Digiday Ad Tech Briefing 12/8：Amazon Ads 从 1/1 起，把 Amazon Store（首页、商品页、搜索结果）上的数字视频和音频展示广告曝光，从“广告开始下载”改为“广告出现在买家屏幕上”才计数，预计受影响库存的报告曝光平均减少 63%。Amazon 称 MRC 认证的可见曝光指标不变，早期测试 ROAS 提升。Google 2/17 在 Google Ad Manager 和 AdSense 从 count-on-download 改为 begin-to-render。代理商 January Digital：报告曝光变少、CPM 变高、可见度和 CTR 变强，但按 ROAS/CPA 评估的话花费计划不变。

### 3. [TikTok Shop 美区跨境自运营：已开通直邮的商家基础保证金 12/23 起从 $1,500 调到 $3,000，12/28 前未补足将撤销直邮权限](https://www.cifnews.com/news/9f8bef035f18)

- event_id: `tiktok-shop-us-crossborder-direct-ship-deposit-3000-1208` · 雨果跨境 cifnews（转述 TikTok Shop 规则） · 2026-12-08T10:03:00Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境（cifnews）12/8 北京时间 18:03 发布《店铺保证金规则（美国跨境非全托管商家）》：保证金分基础、类目、风险场景三类；基础保证金原为 $1,500，自 2026-12-23 起已开通美国跨境直邮的商家调为 $3,000，未开通直邮的仍为 $1,500、无需补缴。12/23 前已入驻且开通直邮的需补缴至 $3,000；12/28 前未足额缴纳的，平台撤销其直邮权限，撤销后基础保证金标准恢复 $1,500。风险场景保证金 $500–$10,000 浮动。

### 4. [Walmart Marketplace：2027 年 1 月起按单个商品执行退货率，账户整体达标的卖家，问题商品也可能被警告或暂时下架](https://ppc.land/from-2027-a-clean-walmart-account-wont-cover-for-a-problem-product/)

- event_id: `walmart-item-level-return-rate-enforcement-jan2027-1207` · PPC Land / Walmart Marketplace Learn · 2026-12-07T20:23:11Z · age_hours=18 · 🛒 AI 电商自动化
- PPC Land 12/7 拆解 Walmart 11/6 发布说明《Prepare for item-level Return Rate enforcement》：Walmart 将在账户整体 Return Rate 之外提供单品级 Return Rate；2027 年 1 月起，卖家责任退货率高的商品可能收到警告或被暂时下架（unpublished），即使账户整体达标。账户标准：新品 ≤6%、Resold ≤9%，过去 60 天；卖家责任原因有四类：缺陷、损坏、发错货、迟到。单品“高”的阈值未公布。入口：Seller Center > Orders > Returns > View returns insight。WFS 卖家多数指标由 WFS 代为满足。

### 5. [Google 发布 December 2026 spam update：全球、所有语言，官方称最多一周完成（LinkedIn 写两周）](https://www.searchenginejournal.com/google-announces-december-2026-spam-update/600601/)

- event_id: `google-december-2026-spam-update-1208` · Search Engine Journal · 2026-12-08T11:28:11Z · age_hours=3 · 🤖 AI 前沿
- SEJ / SERoundtable 12/8：Google Search Status 公告 12 月 spam update，全球、所有语言，最多一周完成；SERoundtable 指出 Google 在 LinkedIn 上写的是两周。同步发布 spam update 说明文档：内容类 spam 修复后可能恢复排名；链接 spam 被去除影响后，原本的排名收益无法恢复。SEJ 提醒这与 Google 近期对“蹭 GEO 技巧”（如为 AI 切碎内容）的提醒一致。
- 补充：[SERoundtable 12/8：Google Unleashed The December 2026 Spam Update](https://www.seroundtable.com/google-december-2026-spam-update-42709.html)

### 6. [Search Console 从 12/5 起把更少的搜索算作品牌词：品牌/非品牌报表前后口径不同](https://ppc.land/googles-search-console-counts-fewer-searches-as-branded-from-december-5/)

- event_id: `gsc-branded-query-classification-precision-1205` · PPC Land / Google Search Console 帮助页 · 2026-12-07T21:10:29Z · age_hours=17 · 🎨 创意广告
- PPC Land 12/7：Google《Data anomalies in Search Console》新增 12/5 条目：由于“precision improvements in branded query classification”，筛选品牌查询时点击和展示可能下降；该变化只在 Search Console 内部，不影响搜索。品牌分类由 Google 内部 AI 辅助系统判定，站长无法修改品牌词列表。12/6 21:55 UTC 时页面还没有这条。
- 补充：[SERoundtable 12/7：Google Search Console Precision Improvements In Branded Query Classification](https://www.seroundtable.com/google-search-console-improvements-in-branded-query-classification-42704.html)

### 7. [ChatGPT Ads 可在转化目标活动中开启 Enable agent chats：广告上出现 “Chat with us” 等聊天按钮](https://www.seroundtable.com/openai-chatgpt-ads-enable-agent-chats-42703.html)

- event_id: `chatgpt-ads-enable-agent-chats-1208` · Search Engine Roundtable / OpenAI 文档 · 2026-12-08T12:51:00Z · age_hours=1 · 🎨 创意广告
- SERoundtable 12/8（Thomas Eccel 在 LinkedIn 发现）：OpenAI 几个月前宣布 sponsored agent chats，现在广告主可在广告上启用 agent chats，广告会出现聊天按钮。OpenAI 文档：只发布 agent 不会开始投放；需在广告账户确认已发布的 agent 可用，选择 Conversion optimization 目标的活动，在活动设置里打开 Enable agent chats 并确认选中该 agent。

### 8. [Google Ads 关闭建议（dismiss recommendations）可设定时长：7/30/60 天、6 个月或自定义](https://www.seroundtable.com/google-ads-dismiss-recommendations-time-period-42708.html)

- event_id: `google-ads-dismiss-recommendations-time-period-1208` · Search Engine Roundtable · 2026-12-08T12:41:00Z · age_hours=1 · 🎨 创意广告
- SERoundtable 12/8（Jordan Fry、Jason Duke 截图）：Google Ads 更新了关闭建议的功能，可选“This recommendation”或“All current and future recommendations for this account”，并可设定期限：7 天、30 天、60 天、6 个月、Custom。不是按建议类型一次性关闭所有类型。

### 9. [Google Labs 的 Pomelli 新增三种视频：几张店铺/产品照片生成竖版促销视频、手机片段剪集锦、静图变循环动图](https://blog.google/innovation-and-ai/models-and-research/google-labs/pomelli-features-update/)

- event_id: `google-pomelli-promo-video-from-photos-1207` · Google Blog (Google Labs) · 2026-12-07T18:00:00Z · age_hours=20 · 🎨 创意广告
- Google 博客 12/7《Pomelli can now turn your photos and video clips into short promo videos》：三种格式——用几张店铺、工作或产品照片生成带音乐、品牌色和字体文字的竖版多场景视频；从手机原始片段中挑选并拼接精彩片段（可选字幕和音乐）；把静图变成短循环动图。生成后下载自行发到社媒，没有直接发布或进广告账户的路径。英文、免费、18+，限 Pomelli 已开放的国家；未说明模型和时长。
- 补充：[PPC Land 12/7 拆解：202 个国家和地区可用，仅英文；帮助页称可用“several hundred”次图像和视频生成](https://ppc.land/googles-pomelli-turns-a-few-shop-photos-into-a-free-promo-video/)

### 10. [SEJ 汇总黑五 AI 购物数据：53%–57% 购物者说用了 AI 辅助购物，但 AI agent 下单约 6,150 单中 1 单](https://www.searchenginejournal.com/more-than-half-of-shoppers-used-ai-on-black-friday-but-ai-agents-only-placed-1-order-in-6150/)

- event_id: `sej-bf-ai-shoppers-agents-1-in-6150-1207` · Search Engine Journal · 2026-12-07T18:00:44Z · age_hours=20 · 🛒 AI 电商自动化
- SEJ 12/7（Slobodan Manic）：NRF 53%、ICSC 57%、PYMNTS 57% 的购物者称用 AI 辅助购物，但多是问“这算好价吗”；计划让 AI 完成购买的只有 9%（ICSC）。Triple Whale：AI 带来的点击下单 94,553 单 / 总 35,114,181 单 = 0.27%；AI agent 下单 5,708 单（2,323 个 Shopify 品牌），约 6,150 单中 1 单，金额 $845,000 / $38 亿 = 0.02%，agent 订单均价约 $148 vs 全部 $108。Microsoft Clarity：agent 访问约 1,100 次人类访问中 1 次。

### 11. [Salesforce × OpenAI（ChatGPTforce）：Data 360 可把线上和线下购买等转化信号发给 ChatGPT 广告](https://ppc.land/salesforce-lets-marketers-feed-offline-purchase-data-to-chatgpt-ads/)

- event_id: `salesforce-data360-offline-conversions-chatgpt-ads-1207` · PPC Land / Salesforce · 2026-12-07T19:01:40Z · age_hours=19 · 🛒 AI 电商自动化
- PPC Land 12/7 回顾 12/2 发布的 ChatGPTforce：Data 360 “Available today” 让营销人员把线上和线下转化信号（含购买）共享给 OpenAI，用于 ChatGPT 广告定向和优化；用 Salesforce 客户数据建 ChatGPT 受众列为“Coming next”，无日期。CAPI 集成已上线。PPC Land 称截至 12/7 未找到双方的技术文档；OpenAI 计量合作伙伴里只有 LiveRamp 提到线下转化，且为邀请制。

### 12. [Meta Customer Lifecycle Strategy：获取新客时的自动排除老客不再固定开启，可作为受众移除](https://www.jonloomer.com/qvt/customer-lifecycle-strategy-updates/)

- event_id: `meta-customer-lifecycle-strategy-exclusion-removable-1207` · Jon Loomer Digital · 2026-12-07T14:30:46Z · age_hours=24 · 🎨 创意广告
- Jon Loomer 12/7：Sales 活动选择“获取新客”时，此前锁定开启的自动排除老客（基于购买事件）现在可以关掉，Meta 会把它建成一个受众便于移除；受众标签（Customer label）的影响变大，Meta 会建议检查自动识别的老客受众再加标签，但 Loomer 认为自动识别常给出过时受众。Loomer 说明不确定这是官方变更还是部分广告主看到的版本。

### 13. [TikTok Shop 更新欧盟 GPSR 合规指南：12/21 起特定场景还需提交欧盟责任人的授权或合同证明](https://www.360kjt.com/en/news/tiktok-shop-eu-gpsr-responsible-person-proof-20261221)

- event_id: `tiktok-shop-eu-gpsr-responsible-person-proof-dec21-1208` · 360KJT / TikTok Shop Cross-border Seller University · 2026-12-08T00:51:00Z · age_hours=13 · 🛒 AI 电商自动化
- 360KJT 12/8：TikTok Shop 跨境卖家大学《GPSR Compliance Guide (EU)》12/7 更新：自 2026-12-21 起，在平台指定场景下，卖家还需提交与欧盟责任人（EU Responsible Person）相关的授权文件或合同等证明，平台会核验完整性、有效性和一致性。路径：Seller Center → Compliance Center → Compliance Qualifications → Responsible Person。合同至少需包含责任人名称和联系方式、签约方、覆盖类目、TikTok Shop 平台名、双方签章、签署日期和有效期。官方措辞是“指定场景”，并非所有欧盟店铺。

### 14. [《纽约时报》起诉 SpaceX 侵犯版权：称 Grok 用其文章训练并逐字输出内容](https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright)

- event_id: `nyt-sues-spacex-grok-copyright-1208` · The Verge · 2026-12-08T11:35:34Z · age_hours=2 · 🤖 AI 前沿
- The Verge 12/8：纽约时报周一在旧金山联邦法院起诉 SpaceX，称其未经许可用时报文章训练和运行 Grok，并举例 Grok 逐字输出时报文章片段；此前时报已起诉 OpenAI、Microsoft 和 Perplexity。

### 15. [Practical Ecommerce：Search Console 的 Generative AI 报告已加入点击数据，教你怎么用](https://practicalecommerce.com/track-google-ai-traffic-to-your-store)

- event_id: `practicalecommerce-gsc-generative-ai-click-metrics-1207` · Practical Ecommerce · 2026-12-07T14:38:53Z · age_hours=23 · 🛒 AI 电商自动化
- Practical Ecommerce 12/7：Search Console > Performance > Search results > Generative AI 报告现在包含点击（此前只有 URL 和展示），AI Overviews 与 AI Mode 合并统计。建议找 Generative AI 标签里 CTR 高于平均且展示较高的 URL，再到 Search results 里找对应查询，观察链接是出现在 AI 摘要正文里还是右侧引用；正文内的上下文链接更可能被点击。另提到多模态筛选可看 Google Lens 等图片搜索的商品展示。

### 16. [Google 通过 Search Console 给屏蔽 Googlebot（HTTP 403）的网站发提醒](https://www.seroundtable.com/google-notification-blocking-googlebot-http-403-42705.html)

- event_id: `google-search-console-403-blocking-googlebot-notice-1207` · Search Engine Roundtable · 2026-12-07T20:05:00Z · age_hours=18 · 🤖 AI 前沿
- SERoundtable 12/7：John Mueller 在 LinkedIn 展示一条 Search Console 消息样例：网站多个关键页面以 HTTP 403 阻止 Google 抓取，这些页面会随时间从搜索结果中消失，可能是误开了 bot 屏蔽。消息给出排查法：效果报告用对比模式，选 Pages，按展示差值排序，再用网址检查看是否“Blocked due to access forbidden (403)”。
- 补充：[PPC Land 12/7：Mueller 提醒一刀切屏蔽所有 bot 也会挡住消费者的 AI agent](https://ppc.land/blocking-every-bot-also-blocks-consumers-ai-agents-googles-mueller-warns/)

### 17. [Digiday 播客：品牌和出版商把 ChatGPT Business Hub 看作第一方数据机会，但对测量和控制仍有疑虑](https://digiday.com/podcasts/brands-publishers-see-chatgpts-business-hub-as-a-first-party-data-win-shrouded-in-uncertainty/)

- event_id: `digiday-chatgpt-business-hub-first-party-data-1208` · Digiday · 2026-12-08T05:01:00Z · age_hours=9 · 🤖 AI 前沿
- Digiday 12/8 播客：OpenAI 11 月推出 Business Hub，供企业认领和验证账户，可追踪提及、补充产品和公司信息；电商可解锁回答客户问题的 business agent。受访者称它像早期的 Search Console，但目前主要统计企业网站被提及，而非品牌名被提及；没有 share of voice；部分条款曾可能限制对 OpenAI 的法律主张，后已修订。

### 18. [Amazon 的 FBA 入库时长预估只覆盖“大部分”货物：货件按时到仓，主推变体可能还在接收中](https://ecomcrew.com/amazons-new-fba-estimates-can-hide-a-missing-bestseller/)

- event_id: `amazon-fba-lead-time-estimates-partial-shipment-1206` · EcomCrew · 2026-12-06T23:51:02Z · age_hours=38 · 🛒 AI 电商自动化
- EcomCrew 12/6：Amazon 11/10 邮件向美国卖家推出 FBA 货件接收/Prime 可售时长预估，分阶段开放。预估写的是“most of your units”，未定义比例。论坛案例：868 件中 866 件可售，但只有 690 件 Prime 可售。建议按子 ASIN 记录变为 Prime 可售的日期，用它决定促销是否开始，而不是看货件整体日期。

### 19. [Google Ads 测试在报表列里标注 “suggested”，与活动所用出价策略相关](https://www.seroundtable.com/google-ads-suggested-columns-42693.html)

- event_id: `google-ads-suggested-reporting-columns-1208` · Search Engine Roundtable · 2026-12-08T12:11:00Z · age_hours=2 · 🎨 创意广告
- SERoundtable 12/8（Thomas Eccel 在 LinkedIn 发现）：Google Ads 在账户、活动、广告组、广告层级的报表指标里，给部分列标注 “suggested”，似乎与活动选择的出价策略相关。仍是测试，未说明范围。

### 20. [Prebid LLM 工作组：Sony 出现在 95% 的相机类 AI 回答中，但 sony.com 只为其中 4% 提供了来源](https://ppc.land/sony-is-named-in-95-of-ai-camera-answers-but-sony-com-backs-only-4/)

- event_id: `prebid-toldby-brand-named-vs-site-cited-1207` · PPC Land / Prebid.org · 2026-12-07T21:16:27Z · age_hours=17 · 🤖 AI 前沿
- PPC Land 12/7：Prebid LLM Taskforce 文章（Sigma Software 的 Anton Nashkerskyi，基于 ToldBy Index）指出，品牌在 AI 回答中被点名的频率远高于自家网站被用作来源的频率；整个数据集中出版商占来源贡献约 49%，品牌官网 14%。

## 延伸阅读

### 1. [TikTok Shop 美区 12 月 GMV Sprint：开始日推迟到 12/8，Startup 档获奖名额从 130 降到 100（最高 $1,500 广告额度）](https://easytiktok.com/us/news/november-2026-gmv-sprint)

- EasyTikTok · 2026-12-08T00:00:00Z · age_hours=14 · 🛒 AI 电商自动化 · 官方页面更新日期 12/08/2026，具体时刻未知（按当日 00:00 UTC 计）
- EasyTikTok 跟踪官方 US Academy 页面：冲刺与报名期 12/8–12/31（UTC-0），增量 GMV = 12/8–12/31 GMV 减 10/19–11/11 GMV；需受邀、报名、增量 GMV ≥$100、SPS ≥3.5。

### 2. [YouTube 把 likeness detection（人脸深度伪造检测）放进手机 App，所有登录用户可用，不需要频道](https://ppc.land/youtube-opens-its-deepfake-face-scan-to-anyone-signed-in-channel-or-not/)

- PPC Land · 2026-12-07T21:20:18Z · age_hours=17 · 🎨 创意广告
- PPC Land 12/7：此前需在电脑端 YouTube Studio 由频道主设置；现在报名、收匹配提醒、申请移除都可在 App 内完成。

### 3. [Dentsu 把 2026 年全球广告增长预测上调到 6.5%，2027 年预计再增 6.3% 至 1.16 万亿美元](https://ppc.land/dentsu-raises-its-2026-ad-growth-forecast-to-6-5-after-a-year-of-spectacle/)

- PPC Land · 2026-12-07T22:44:37Z · age_hours=15 · 🎨 创意广告
- PPC Land 12/7：Dentsu 12/2 发布 12 月预测，5 月时为 5.0%。

### 4. [Modern Retail：KraveBeauty 与 Amika 的纽约节日快闪店处理库存浪费，但未达到 100 万美元销售目标](https://www.modernretail.co/operations/kravebeauty-amika-holiday-pop-up-inventory-waste/)

- Modern Retail · 2026-12-08T05:00:00Z · age_hours=9 · 🛒 AI 电商自动化
- Modern Retail 12/8：周末 2,000 多人到访；包装瑕疵但产品完好的洁面以折扣出售。

### 5. [Nielsen 拆分为四家公司，广告主工具交给 DV（原 DoubleVerify）；Google 招聘信息显示在为 Gemini app 组建广告团队](https://ppc.land/nielsen-splits-in-four-as-google-hires-to-bring-ads-into-the-gemini-app/)

- PPC Land · 2026-12-08T06:20:29Z · age_hours=8 · 🎨 创意广告
- PPC Land 12/8 每日汇总：Nielsen 收购 DoubleVerify 11/30 完成，约 21.5 亿美元。
- 补充：[SERoundtable 12/7：Google Ads Are Coming To Gemini Suggests Google Job Posting](https://www.seroundtable.com/google-ads-to-gemini-42692.html)

### 6. [Google AI Mode 在非品牌菜谱查询中也开始显示菜谱轮播卡片](https://www.seroundtable.com/google-ai-mode-recipe-carousels-unbranded-queries-42694.html)

- Search Engine Roundtable · 2026-12-08T12:31:00Z · age_hours=2 · 🤖 AI 前沿
- SERoundtable 12/8：此前据称只在品牌查询出现；观察者认为 Google 在优先展示可信菜谱。

### 7. [SEJ：Forget Google Zero, The Real Threat Is Discover Zero](https://www.searchenginejournal.com/forget-google-zero-the-real-threat-is-discover-zero/600114/)

- Search Engine Journal · 2026-12-07T20:00:00Z · age_hours=18 · 🤖 AI 前沿
- SEJ 12/7 观点文：讨论 Discover 流量下滑对出版商的影响。

### 8. [Gemini API 预览：system_input 步骤可在对话中途改系统指令和工具，不破坏提示缓存](https://ppc.land/google-lets-gemini-agents-change-the-rules-mid-chat-without-starting-over/)

- PPC Land · 2026-12-07T20:58:48Z · age_hours=17 · 🤖 AI 前沿
- PPC Land 12/7：12/3 开放预览，仅 v1beta、三个 Gemini 4 模型；MCP 连接器暂不能这样切换。

### 9. [GTM 将把 bfcache 恢复的页面计为 page view（发布说明 11/9）](https://ppc.land/google-tag-manager-starts-counting-back-button-visits-it-used-to-miss/)

- PPC Land · 2026-12-07T20:21:40Z · age_hours=18 · 🎨 创意广告
- PPC Land 12/7 解读：依赖 history change 的网页衡量代码会把返回键恢复的页面计入；跨 11 月的 page view 趋势不可直接对比。

### 10. [Grok Bot 用户教程：如何把 Grok Bot 连接到 Grok Imagine（登录凭据对 Bot 隐藏）](https://x.com/dvorahfr/status/2129984823083311326)

- @dvorahfr via X · 2026-12-07T17:02:09Z · age_hours=21 · 🤖 AI 前沿
- @dvorahfr on X（169 赞）：用户经验帖，非官方说明。

### 11. [Grok Bot v1.7 playbook：Probation Ladder、Operating Contract、webhooks 与可复制提示词](https://x.com/watchmedropship/status/2129993701963534508)

- @watchmedropship via X · 2026-12-07T17:37:26Z · age_hours=20 · 🤖 AI 前沿
- @watchmedropship on X：作者称多数指南在 v1.7 后已过时；属用户整理，D4 常规流程方向可参考。

### 12. [X 上关于 Grok Bot 用量的疑问：X Premium+ 与新的 Premium 捆绑包（宣称 4x 用量）是否相同](https://x.com/defidojo_/status/2130277234824863864)

- @defidojo_ via X · 2026-12-08T12:24:06Z · age_hours=2 · 🤖 AI 前沿
- @defidojo_ on X：用户提问，未见官方回复；额度口径待官方说明。

### 13. [Amazon 美国自发货退货 12/18 起需预付退货标签：7 天内上传标签或直接退款](https://sellercentral.amazon.com/seller-forums/discussions/t/b765c206-6f84-4baf-9388-3f33a614454c)

- Amazon Seller Forums · 2026-10-19T18:31:15Z · age_hours=1196 · 🛒 AI 电商自动化 · 硬窗口外延伸参考
- Seller Forums 转述 Amazon 邮件（10/19 发布）：逾期 Amazon 可能代发免退货退款并从账户扣款；通过买家消息发送的标签不算。

### 14. [Amazon 欧洲五国：12/10 起 APRL 退货丢失或被拒收时自动退款给买家](https://sellercentral.amazon.co.uk/seller-forums/discussions/t/5910415e-9e52-4296-bad4-d9f46fea07f9)

- Amazon Seller Forums UK · 2026-11-25T06:09:31Z · age_hours=320 · 🛒 AI 电商自动化 · 硬窗口外延伸参考
- Amazon 英国 Seller Forums（11/25）：适用英国、德国、法国、意大利、西班牙自发货订单；Amazon 承运的可提 SAFE-T 索赔。

### 15. [MarTech：AI agent 会让 2027 年的客户体验更难证明效果](https://martech.org/ai-agents-will-make-cx-tougher-in-2027/)

- MarTech · 2026-12-08T13:52:00Z · age_hours=0 · 🤖 AI 前沿
- MarTech 12/7（页面标注 12/7）：CallMiner 报告 99% CX 组织用自动化，但只有 23% 认为互动高度自动化且持续优化；Forethought：能执行动作的 AI 中 73.9% 报告解决率提升，只做辅助的为 43.2%。

### 16. [SEJ 播客：Ahrefs CMO Tim Soulo 谈 AI 改变搜索后品牌被发现的方式](https://www.searchenginejournal.com/what-still-works-for-brand-discovery-as-ai-changes-search/599143/)

- Search Engine Journal · 2026-12-08T13:00:32Z · age_hours=1 · 🤖 AI 前沿
- SEJ 12/8：三种被发现路径——搜索解决方案、看到广告或内容、信任的人推荐。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

Google Merchant Center 上线了 Unified Pricing View，做 Shopping 的可以看一眼。

对你意味着三件事。

第一，Analytics > Pricing 顶部多了一张记分卡 “How prices affect clicks to your online store”，把 Clicks、Sale prices、Promotions、Price changes、Automated discounts 放在一起。
第二，Promotions 报告只看促销本身。sale prices、price drops 这类非促销徽章带来的点击，已经移到 Pricing。
第三，Google 说 Promotions 标签页的总点击可能会变，但没说旧周期有没有重算。

节前对账时，如果促销点击下降，先别当成促销失效。把“促销点击”和“价格点击”拆成两列，再比较。

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。事实来自 Merchant Center 公告，经 PPC Land 与 SERoundtable 12/7 引述；未编造变化幅度；无感叹号。

### 草稿 2 · 避坑指南 · hook: 大部分人用 X 的方式是错的

大部分人算 TikTok Shop 成本，只算佣金和物流。

雨果跨境 12/8 发布的美区跨境自运营保证金规则：已开通直邮的商家，基础保证金 12/23 起从 $1,500 调到 $3,000。

12/28 前没补足的，平台会撤销直邮权限；撤销后，基础保证金标准回到 $1,500。

没开通直邮的商家，维持 $1,500，不用补。

今天 10 分钟：去商家中心 > 财务 > 保证金，看你是不是直邮店铺、要不要补 $1,500，再和 12 月备货、广告充值排个先后。

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「大部分人用 X 的方式是错的」。数字与日期来自雨果跨境 12/8 发布的规则文本；“只算佣金和物流”是对常见做法的概括，不是数据；无感叹号。

### 草稿 3 · 方法论 · hook: 把 X 和 Y 连起来看

把 Amazon 的曝光计数和你的月报连起来看，1 月可能会出现一个假象。

Digiday 12/8：Amazon Ads 从 1/1 起，把 Amazon Store 上数字视频和音频展示广告的曝光，从“开始下载”改为“出现在买家屏幕上”才计数，预计受影响库存的报告曝光平均减少 63%。

曝光变少，CPM 就会显得变高。但 Amazon 说 MRC 认证的可见曝光指标不变。

年底前，导出 12 月的 impressions、spend、clicks，算一份旧口径的 CPM 和 CTR 基线。1 月 CPM 上升时，先分清是口径变了，还是竞价真的变贵了。

- tags: 🎨 创意广告, 🛒 AI 电商自动化
- reasoning: 对应今日选题 3；套用近期有效 Hook「把 X 和 Y 连起来看」。63% 为 Amazon 对受影响库存的预计平均值（Digiday 转述），已写明“受影响库存”；无感叹号。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **平台口径变更 × 卖家对账：同一周里三个“尺子”变了**：Merchant Center 把 sale price / price drop 点击移出 Promotions 报告；Search Console 从 12/5 起把更少的搜索算作品牌词；Amazon 1/1 起改展示广告曝光计数。三件事都不改变真实流量或成交，只改变报表怎么归类。本周动作：给每个常用报表记一行“口径变更日期”，跨这个日期的同比先加注再下结论。
- **AI 生视频 × 广告素材：免费工具降低了做竖版视频的门槛**：Google Labs 的 Pomelli 现在能用几张产品照片生成竖版促销视频、把手机片段剪成集锦、把静图变成循环动图。SEJ 汇总的黑五数据同时显示：53%–57% 购物者说用 AI 辅助购物，但 AI agent 实际下单约 6,150 单中 1 单。素材生产变便宜后，瓶颈转到测试：同一产品的静图和视频放在同一位置对照，看 CTR 和完播。

## 本周表现摘要

- period: 2026-12-01 ~ 2026-12-08
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导。今日新事件集中在“报表口径变更”（Merchant Center 定价视图、Search Console 品牌词分类、Amazon 曝光计数）和平台成本/绩效规则（TikTok Shop 直邮保证金、Walmart 单品退货率）；AI 素材方向用 Pomelli 照片转视频补 1 条。Grok Bot 近 24h 公开讨论仍以 Grok University 课程清单为主（昨日已作选题），changelog 仍为 1.7.0，今日 D4=0。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- Search Engine Roundtable（seroundtable.com）（medium）：本轮 RSS 返回 500，但网页可打开；12/8 当天首发 ChatGPT Ads Enable agent chats、Google Ads 关闭建议设时长、suggested columns、12 月 spam update 等后台变化，适合作为 Google/OpenAI 广告后台变化的补充源
- PPC Land（ppc.land/feed）（high）：本轮 Merchant Center 定价视图、Walmart 单品退货率、GSC 品牌词分类、Pomelli、Salesforce×ChatGPT 广告等多条必看来自 PPC Land，且常引官方公告原文

**demote**

- 雨果跨境 / 亿邦动力 / AMZ123 RSS（medium）：RSS 仍 404 或解析失败；但雨果跨境网页文章（TikTok Shop 保证金规则）本轮可打开并进入必看，建议改为网页列表抓取而非 RSS

**add**

- 360KJT（TikTok Shop 跨境卖家规则追踪）（low）：本轮 TikTok Shop 欧盟 GPSR 责任人证明更新来自 360KJT，引用跨境卖家大学指南更新日期
- Jon Loomer Digital（low）：Meta 广告后台细节（Customer Lifecycle Strategy 排除开关）一手截图来源

### topic_library

**archive**

- （无）

**add**

- 平台报表口径变更与对账（Merchant Center 定价视图、GSC 品牌词、Amazon 曝光计数）（medium）：本周多次出现“数字变了但流量没变”的口径调整，适合做卖家对账清单
- 跨境保证金与资金占用（TikTok Shop 直邮保证金）（low）：直接影响跨境卖家现金流，选题库暂无保证金方向

### positioning_drift

- 今日用 Pomelli 照片转视频补了 1 条 AI 生视频素材题，但近一周 AI 素材生产题仍少 → 每周固定留 1 个素材生产/测试题席位，优先选有官方更新且能做小测试的工具（low）

（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（25 个源成功，SERoundtable/Shopify changelog 等部分源 RSS 失败，改用网页抓取）、SERoundtable / PPC Land / SEJ / Digiday / 雨果跨境 / 360KJT / Jon Loomer / EcomCrew 等文章页抓取、Shopify changelog 与 Grok Bot changelog 核对（仍为 1.7.0）、X 公开搜索（Grok Bot / 电商广告平台 / 平台账号）、WebSearch（Amazon 退货、TikTok Shop、Meta）、Day1 Global 市场快照、event_id 去重、Topic Scope 打分、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用）；pending 根目录旧条目未自动升 topic；content-engine ideas/ 与 Writer 交接未触发。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未通知任何 Bot 或人。
