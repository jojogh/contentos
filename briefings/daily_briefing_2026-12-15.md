# ContentOS Daily Briefing -- 2026-12-15

- generated_at: 2026-12-15T15:00:00Z（America/New_York 周二场）
- pass: tuesday-9am-ET-no-BDC-post-researchy
- raw_material_count: 591（RSS/Atom 主列表 48h 窗内去重条目 246（24 个源成功；失败：SERoundtable 连接关闭、ShopifyBlog/MarketplacePulse/GoogleDevelopers/xAI/Lengow/BigCommerce 404、Emarketer 403、Helium10 500、EcomCrew 520）；补充 RSS（feeds2）：Shopify changelog 窗内 1、Google 博客 5、MarTech 8、Amazon Science 2、Microsoft Ads 0、ImportAI 0，其余失败；网页列表：AMZ123 快讯 /kx（207 条链接，其中 138 条为昨日列表未出现）、雨果跨境 /news（20 条）、360KJT 英文新闻（新增 Shopee 新加坡官方仓处理费一条）、SERoundtable 首页、Shopify changelog 网页（新增 12/14 Forms 一条）、Grok Bot changelog 网页（最新 1.11.3，Dec 14，新增 1.11.2/1.11.3）、Grok Bot 商家页（与昨日一致）；亿邦动力首页 403；本轮请求文章页 65 个（AMZ123 xRIMmlRj 404、SocialMediaToday 403、Amazon Science 博客 404，其余成功）；X 公开搜索 3 次（Grok Bot 25 条、@bot 原创 2 条、电商卖家 8 条）；Day1 Global 市场快照 2 个接口；含重叠，不是独立事件数。Typefully/Exa 跳过；Channel D 停用。）
- channel_d: disabled_by_alex_2026-11-03 · D4=1
- must_reads: 20 · also: 16 · topics: 5 · drafts: 3

## 发布策略

今日是周二（America/New_York），适合发带截止日的检查清单（如 12/18 亚马逊 FBM 退货预付面单、12/22 品牌供应链文件）。市场快照抓取于 2026-12-15T14:15:48.344Z（约早上 9:16 ET），美股字段 marketState=closed，视为昨日收盘：NVDA 123.62（-3.07%）/ TSLA 362.57（3.84%）/ SHOP 164.23（1.83%）/ GOOG 263.04（-0.66%）；S&P 500 6984.58（-1.15%），VIX 23.64（-3.94%）。BTC 约 45408（24h -3.14%），Crypto Fear & Greed=5（Extreme fear），CNN Fear & Greed=25（extreme fear），btcScore=16.9（恐慌）。快照仅作背景，不作投资建议。Typefully 不可用，已跳过 Step 1–3，未改写 profile_recent.md。Channel D / Bookmark Debt Collector 按 Alex 2026-11-03 停用，未唤醒、未合并收藏。昨日（12/14）选题（亚马逊 FBM 退货预付面单、Lazada 每周结款、TikTok Shop 东南亚差评率、亚马逊仓储费阶梯、Grok Bot 例行连接器预检）今日均未复用为脊柱。Grok Bot changelog 更新到 1.11.3（Dec 14），新增 Outlook 邮件触发例行、应用构建与发布、OneNote 连接等；@bot 12/14 发布应用构建与部署，属通用功能，进 must_reads；今日 Grok Bot 选题改为 Outlook 邮件触发例行配置，slug 不同。d4_count=1。亚马逊图片实时合规（12/11 已进 must_reads）、品牌供应链文件（12/11 已作选题）、海关 167 号公告（12/12 已进 must_reads）按往日 event 去重移入延伸阅读。pending/ 根目录均为 11 月初旧条目，未自动提升。未自动发帖，也未通知任何人。

## 今日选题

### 1. Shopee 新加坡官方海外仓处理费 12/14 起按渗透率分 4 档：30 分钟算出店铺上月官方仓订单占比，对照新尺寸定义给在售商品重新归档，找出处理费最高的商品

- theme_slug: `shopee-singapore-official-warehouse-penetration-fee-tier-check-1215`
- admission: b+c · heat: high · format: 方法论
- tracks: 🛒 AI 电商自动化
- tags: 商家数字, 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: 360KJT 12/15 引 Shopee 卖家学习中心 12/14 通知：新加坡站官方海外仓处理费按官方仓渗透率分 4 档（>90%、70%–90%、40%–70%、<40%），渗透率越低单价越高；当月档位看上月经官方海外仓履约的日均订单占比。尺寸定义同日更新，XXS 到 Super-bulky 同时按最长边和重量判定。示例：Standard M 档每件 0.71 / 1.44 / 2.17 / 2.9 新元（1→4 档），含增值税。30 分钟动作：①算出上月官方仓日均订单占店铺日均总订单的比例，确定档位；②按新尺寸定义（最长边 + 重量）给走官方仓的在售商品重新归档；③按 Standard/Premium 查对应单价，标出处理费最高的商品，核算单件毛利；④Standard 与 Premium 的区分公告未说明，向客户经理确认。仅限新加坡站官方海外仓。
- reasoning: 命中 Admission (b) 处理费单价可归因到价卡、(c) 费率档位与尺寸定义变更。platform_family: Shopee。配额：Shopee 今日第 1 条（≤2）。跨日去重：12/13 选题为 Shopee 新加坡自取尺寸，slug 不同且为不同事件。评分卡：赛道 25 + 动作 23 + 新鲜 15 + 证据 14 + 渠道 9 + 差异 9 = 95。

### 2. 亚马逊日本站 2027 年费用调整：1/15 起多数 FBA 配送费下调，4/1 起部分类目佣金上调 0.7 个百分点，低价 FBA 门槛升至 1500 日元——30 分钟按日本站在售商品重算单件费用和毛利

- theme_slug: `amazon-jp-2027-fee-changes-unit-margin-recalc-1215`
- admission: b+c · heat: high · format: 成本拆解
- tracks: 🛒 AI 电商自动化
- tags: 商家数字
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: AMZ123 快讯：日本站 2027/1/15 起多数 FBA 配送费下调，20–80 cm 标准尺寸平均每件降 27 日元，超 240 cm 超大件平均降 671 日元；售价 751–2500 日元的电子配件佣金由 10.4% 降至 8.4%；2027/4/1 起部分类目佣金上调 0.7 个百分点；2/1 起仓储费合并为统一费率；美妆、母婴、宠物、家居厨房、办公用品的低价 FBA 售价门槛由 1000 升至 1500 日元。30 分钟动作：①导出日本站在售商品的尺寸、售价、类目；②按尺寸段估算配送费变化；③标出售价在 1000–1500 日元且属于上述六类目的商品，确认是否仍符合低价 FBA；④把 4/1 佣金上调计入毛利，列出需要调价的商品。未实测。
- reasoning: 命中 Admission (b) 费用数字可归因到 AMZ123 报道、(c) 费率与门槛变更。platform_family: Amazon。配额：Amazon 今日第 1 条（≤2）。跨日去重：12/14 亚马逊选题为美国站仓储费阶梯与 FBM 退货，slug 不同，站点与事件不同。评分卡：赛道 25 + 动作 23 + 新鲜 15 + 证据 13 + 渠道 9 + 差异 9 = 94。

### 3. 亚马逊北美站便携式电源检测改由指定 TIC 机构审核：30 分钟找出在售移动电源和储能电源，核对检测报告的 ISO/IEC 17025 资质、适用标准，以及实物、包装、详情页的型号与警告信息是否一致

- theme_slug: `amazon-na-portable-power-tic-compliance-docs-check-1215`
- admission: c · heat: medium · format: 合规清单
- tracks: 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: 大部分人用 X 的方式是错的
- angle: AMZ123 快讯 12/15：北美站便携式电源相关检测文件须提交平台指定 TIC 机构审核，已有报告也要确认资质、出具时间及适用标准。核查点：产品归类为移动电源或便携式储能电源组；报告由 ISO/IEC 17025 实验室在有效期内出具，对应 UL、IEC、CSA、UN38.3、BTS 等标准；实物、包装、详情页的型号、品牌、警告信息一致；通过账户状况中的商品合规请求渠道提交。30 分钟动作：①列出北美站在售的移动电源、便携储能及相关套装 ASIN；②逐个核对已有报告的实验室资质、日期和标准；③对照实物、包装和详情页的型号、品牌、警告语；④把缺项列入待补清单，并确认提交入口。报道未给截止日期。与 12/11 日本站锂电池安全证明是不同站点、不同流程。
- reasoning: 命中 Admission (c) 合规审核渠道与文件要求变更。platform_family: Amazon。配额：Amazon 今日第 2 条（2/2 满额）。跨日去重：12/11 日本站锂电池安全证明为不同站点与事件。评分卡：赛道 25 + 动作 22 + 新鲜 15 + 证据 12 + 渠道 8 + 差异 8 = 90。

### 4. Google Merchant Center 2027/1/14 起为部分商家开启自动图片优化：30 分钟检查各账户的自动化设置，导出低于 500×500 像素的商品图，在 1/31 前手动更换无法自动优化的图片

- theme_slug: `google-merchant-center-auto-image-improvements-low-res-check-1215`
- admission: a+c · heat: medium · format: 方法论
- tracks: 🎨 创意广告, 🛒 AI 电商自动化
- tags: 平台可改字段
- hooks: X 刚发布/更新了，对你意味着三件事
- angle: Search Engine Roundtable 12/14：Google 通知部分 Merchant Center 商家，2027/1/14 起为符合条件的低分辨率图片开启自动图片优化；商家可现在开启或随时更改，多账户需逐个检查自动化设置。并非所有图片都能自动优化，其余不满足 500×500 像素要求的图片须在 2027/1/31 前手动更新。30 分钟动作：①打开 Merchant Center 自动化设置，确认自动图片优化当前状态，多账户逐个查看；②导出商品图片，筛出低于 500×500 像素的商品；③决定是否让 Google 自动优化，或自行准备高分辨率原图；④把无法自动优化的商品列入 1/31 前的替换清单，并抽查优化后的图片是否与实物一致。
- reasoning: 命中 Admission (a) 30 分钟可执行的图片检查、(c) 自动化设置与图片尺寸要求。platform_family: Google。配额：Google 今日第 1 条（≤2）。跨日去重：近三日无 Google 家族选题脊柱。补位 underserved_tracks 的创意广告/商品视觉。评分卡：赛道 23 + 动作 23 + 新鲜 15 + 证据 14 + 渠道 9 + 差异 9 = 93。

### 5. Grok Bot 1.11.3 起例行任务可由 Outlook 新邮件触发：30 分钟把店铺通知邮件（订单、退货、平台政策）的处理流程配成邮件触发例行，并确认审批卡片的处理方式和连接器状态（D4：配置 / 常规流程）

- theme_slug: `grok-bot-outlook-mail-triggered-routine-store-notifications-1215`
- admission: a · heat: medium · format: 方法论
- tracks: 🤖 AI 前沿, 🛒 AI 电商自动化
- tags: D4:配置, 常规流程, Grok Bot × 电商运营
- hooks: 终于搞清楚了 XX
- angle: Grok Bot changelog 1.11.3（Dec 14）：例行任务可在已连接的 Outlook 账户收到新邮件时启动，并在邮件到达后立即运行；网站拦截例行后，后续运行会延长重试间隔，然后暂停并告知可以恢复。1.11.2：在对话中说 yes 即可批准一张打开的审批卡片；连接器失去登录时会显示需要重新登录。30 分钟动作（配置清单）：①确认 Outlook 已连接；②挑一类店铺通知邮件（如退货申请或平台政策通知），新建由新邮件触发的例行，只做汇总和待办清单，不自动回复或提交；③触发一次测试，查看输出是否准确；④确认审批卡片如何处理，涉及付款或对外发送的保留人工确认；⑤检查相关连接器是否需要重新登录；⑥一周后复查。未实测。@bot 12/14 的应用构建与部署属通用功能，只进 must_reads。
- reasoning: 命中 Admission (a) 的 D4 例外：带 30 分钟可执行配置清单的 Grok Bot 配置/常规流程题，并落到店铺通知邮件处理。D4 方向：配置 + 常规流程 + ×电商运营。platform_family: Grok Bot/xAI。配额：Grok Bot 今日第 1 条（≤2）。跨日去重：12/13、12/14 的 Grok Bot 选题为例行盘点与连接器预检，今日基于 1.11.2/1.11.3 新功能（Outlook 邮件触发、yes 审批），slug 与角度不同。评分卡：赛道 23 + 动作 23 + 新鲜 15 + 证据 13 + 渠道 8 + 差异 7 = 89。

## 今日必看

### 1. [Shopee 新加坡 12/14 起官方海外仓处理费按“官方仓渗透率”分 4 档：渗透率低于 40% 的店铺单价最高；商品尺寸定义同步更新（XXS 到 Super-bulky 按最长边和重量双重判定）](https://www.360kjt.com/en/news/shopee-singapore-official-warehouse-penetration-handling-fees-20261214)

- event_id: `shopee-singapore-official-warehouse-penetration-handling-fees-1214` · 360KJT / Shopee Seller Learning Center · 2026-12-15T01:20:00Z · age_hours=13 · 🛒 AI 电商自动化
- 360KJT 12/15 引 Shopee 卖家学习中心 12/14 通知：新加坡站官方海外仓处理费自 12/14 起按官方仓渗透率分 4 档（>90%、70%–90%、40%–70%、<40%），适用于除 RVP/VIP 外的海外仓卖家，按件以新元计、含增值税，分 Standard 与 Premium 两列。当月档位取决于上月经官方海外仓履约的日均订单占店铺日均总订单的比例。价卡图中 Standard 每件费用（1→4 档）：M 档 0.71 / 1.44 / 2.17 / 2.9 新元，Super-bulky 3.24 / 4.3 / 5.35 / 6.4 新元；Premium 的 L、Bulky、Super-bulky 四档同价。尺寸定义同日更新，每个档位同时看最长边和重量。公告未给出调整前费率，也未说明 Standard 与 Premium 的区分方式。

### 2. [亚马逊日本站 2027 年费用调整：1/15 起多数 FBA 配送费下调（20–80 cm 标准尺寸平均每件降 27 日元），2/1 起仓储费合并为统一费率，4/1 起部分类目佣金上调 0.7 个百分点](https://www.amz123.com/kx/xrnomF1Q)

- event_id: `amazon-jp-2027-fees-fba-commission-storage-20270115` · AMZ123 快讯 · 2026-12-14T14:25:45Z · age_hours=24 · 🛒 AI 电商自动化
- AMZ123 快讯：亚马逊公布日本站 2027 年销售佣金及物流费用调整，2027/1/15 生效。多数商品 FBA 配送费下调，20–80 cm 标准尺寸包裹平均每件降 27 日元，超过 240 cm 的超大件平均每件降 671 日元。售价 751–2500 日元的电子产品配件佣金率由 10.4% 降至 8.4%，优惠延续至 2028/1/15；服装及配饰佣金由四档简化为三档。2027/2/1 起取消仓储利用率附加费，月度基本仓储费与超龄库存附加费合并为统一费率表；2027/4/1 起部分费用类目佣金率上调 0.7 个百分点；美妆、母婴、宠物、家居厨房、办公用品六个类目的低价 FBA 售价门槛由 1000 日元升至 1500 日元。

### 3. [亚马逊北美站收紧便携式电源合规：检测文件须提交平台指定的 TIC 机构审核；报告须由 ISO/IEC 17025 实验室出具，实物、包装与详情页的型号、品牌、警告信息须一致](https://www.amz123.com/kx/44qve00L)

- event_id: `amazon-na-portable-power-tic-review-compliance` · AMZ123 快讯 · 2026-12-15T01:17:56Z · age_hours=13 · 🛒 AI 电商自动化
- AMZ123 快讯 12/15：亚马逊北美站进一步收紧便携式电源合规要求，相关检测文件须提交至平台指定的 TIC 机构审核；已有实验室报告也需确认报告资质、出具时间及适用标准是否符合新流程。核查要点：产品须明确归类为移动电源或便携式储能电源组；报告须由具备 ISO/IEC 17025 资质的实验室在有效期内出具，并对应 UL、IEC、CSA、UN38.3 及 BTS 等适用标准；实物、包装及详情页上的型号、品牌和警告信息须保持一致。文件须通过账户状况中的商品合规请求渠道提交。报道未给出截止日期。

### 4. [Google Merchant Center 将于 2027/1/14 为部分商家开启自动图片优化；低于 500×500 像素且无法自动优化的商品图须在 1/31 前手动更换](https://www.seroundtable.com/google-merchant-center-automatic-image-improvements-42761.html)

- event_id: `google-merchant-center-automatic-image-improvements-20270114` · Search Engine Roundtable · 2026-12-15T00:20:00Z · age_hours=14 · 🎨 创意广告
- Search Engine Roundtable 12/14：Google 正在通知部分 Merchant Center 商家，自 2027/1/14 起为符合条件的低分辨率图片开启自动图片优化，邮件称会在不改变商品外观的前提下提升图片质量。商家可现在开启或随时更改设置；管理多个账户的需逐个检查自动化设置。并非所有图片都能自动优化，其余不满足尺寸要求的图片须在 2027/1/31 前手动更新，因为商品图须至少 500×500 像素才能在 Google 和 YouTube 展示。

### 5. [Grok Bot 官方 @bot 12/14：Grok Bot 现在可以构建并部署应用，内置托管、数据库和用户登录](https://x.com/bot/status/2132582066567123369)

- event_id: `grok-bot-build-deploy-apps-hosting-database-signin-1214` · @bot on X / Grok Bot changelog · 2026-12-14T21:02:06Z · age_hours=17 · 🤖 AI 前沿
- @bot on X 12/14 21:02Z：“Grok Bot can now build and deploy apps, with hosting, a database, and user sign-in built in.” changelog 1.11.3（Dec 14）补充：对话中可构建并发布网页应用，带 Publish 卡片、App secrets 卡片和资料库中的 Apps 分区；例行任务中的云端代理可更新并重新发布已有应用；Bot 会检查谁能打开已发布应用，受保护的公开应用会在 Secrets 卡片生成密码。
- 补充：[changelog 1.11.3（Dec 14）：Outlook 新邮件可触发例行任务；可连接 OneNote；个人 Bot 无需团队即可学习和保存自己的技能；网站拦截例行后，后续运行会延长重试间隔，然后暂停并告知可恢复](https://grok.com/product/bot/changelog)

### 6. [Grok Bot 1.11.2（Dec 14）：在对话中说“yes”即可批准一张待处理的审批卡片；可下载 Outlook 邮件和 Greenhouse 的附件；团队管理员可关闭邀请链接](https://grok.com/product/bot/changelog#v1.11.2)

- event_id: `grok-bot-1-11-2-say-yes-approve-email-attachments` · Grok Bot changelog · 2026-12-14T00:00:00Z · age_hours=39 · 🤖 AI 前沿
- Grok Bot changelog 1.11.2（Dec 14）：在对话中说 yes 即可批准一张打开的审批卡片，效果等同点击 Yes 或 Pay；Bot 可下载 Outlook 邮件和 Greenhouse 的附件；任务需要访问代码仓库时，Bot 会请你连接并在连接后继续任务。团队管理员可关闭邀请链接。达到团队支出上限时，提示会说明可开启按需用量或提高上限；组织屏蔽某连接器时，登录页会说明需管理员允许。（发布时间近似）（Dec 14）

### 7. [亚马逊 12/15 发布“开售即全球”2027 战略及 20 余项举措：源仓全球履约（FFO）首批在日本、澳大利亚、英国试运营；全球合规一测通（GTO）扩展至电子电器与母婴类目](https://www.amz123.com/kx/cD7aSZnF)

- event_id: `amazon-global-selling-2027-launch-global-strategy-summit-1215` · AMZ123 快讯 / 雨果跨境 · 2026-12-15T09:24:53Z · age_hours=5 · 🛒 AI 电商自动化
- AMZ123 快讯、雨果跨境 12/15：2026 亚马逊全球开店跨境峰会在厦门开幕，发布“开售即全球”战略，主张“一次规划、一次上架、一次入仓、一站智营”。FFO 卖家只需报备供货价并把货入东莞仓，即可在多站点上架，清关、税费、配送及售后由亚马逊处理；首批开放日本、澳大利亚、英国，计划 2027 年第一季度全面上线。GTO 一次测试可获得 17 个站点的安全认证报告，据早期卖家反馈合规成本最高可降低 60%。全球智能枢纽仓（GWD）年内扩展至法德意西英日，2027 年开放加拿大与澳大利亚；亚马逊计划 2027 年推出葡萄牙站。2026 年 1–10 月中国卖家新兴站点总销售额同比增长超 35%。
- 补充：[GTO 扩展至电子电器与母婴儿童类目，并将上线全球新品规划助手（GRA），在产品设计阶段提供各站点材料、化学指标与认证差异的合规指导](https://www.amz123.com/kx/GpADxCAE)
- 补充：[FFO 后续将拓展至欧盟及中东站点；雨果跨境同日报道同一战略](https://www.amz123.com/kx/fbskMDs5)
- 补充：[雨果跨境：全球共享库存池（GIP）同步上线](https://www.cifnews.com/news/de053e7771d2)

### 8. [亚马逊合并原广告平台与 DSP，推出 AI 广告平台 Amazon Ads Agent；同场发布卖家助手工作流与卖家 AI 插件，可自动监控库存、价格与账户健康并留存审计记录](https://www.amz123.com/kx/96cgB7IY)

- event_id: `amazon-ads-agent-platform-dsp-merge-summit-1215` · AMZ123 快讯 · 2026-12-15T09:14:36Z · age_hours=5 · 🎨 创意广告
- AMZ123 快讯 12/15：亚马逊在峰会上将原广告平台与亚马逊 DSP 合并，推出 Amazon Ads Agent，卖家可在同一入口管理搜索广告、展示视频与音频广告及全流域广告活动。全流域广告活动只需设定目标与预算，由 AI 组合搜索、展示与视频广告并分配预算；新品推广可从上线首日生成以转化为导向的创意素材；评论邀请广告支持邀请买家提交星级评分与文字评论，亚马逊研究称启用后每周获得的评分与评论约为原来的三倍。卖家助手工作流与卖家 AI 插件支持用自然语言设定条件，全天候监控库存、价格与账户健康并动态响应，每步操作留有审计记录。

### 9. [TikTok Shop 计划 2027 年上半年进入韩国、加拿大和澳大利亚，其中韩国站定于 2027 年 3 月上线](https://www.amz123.com/kx/lPat9i3J)

- event_id: `tiktok-shop-korea-canada-australia-2027-expansion` · AMZ123 快讯 / 雨果跨境 · 2026-12-15T10:45:46Z · age_hours=4 · 🛒 AI 电商自动化
- AMZ123 快讯、雨果跨境 12/15：TikTok Shop 公布新一轮扩张，拟于 2027 年上半年进入韩国、加拿大及澳大利亚；韩国站定于 2027 年 3 月上线，加拿大和澳大利亚计划同年上半年开启。TikTok Shop 目前已在全球 24 个市场开展业务。加拿大目前超过 1600 万人使用 TikTok，约 61.3 万家本地中小企业借助该平台拓展客户。
- 补充：[雨果跨境同日报道](https://www.cifnews.com/news/85a3793138e7)

### 10. [Wildberries 开放站外广告投放：卖家及代理可通过 RWB 媒体广告网络在站外投放横幅，按点击付费](https://www.amz123.com/kx/DoftQHjD)

- event_id: `wildberries-offsite-ads-rwb-media-cpc` · AMZ123 快讯 · 2026-12-15T08:33:18Z · age_hours=6 · 🎨 创意广告
- AMZ123 快讯 12/15：Wildberries 允许卖家及为其服务的广告代理通过 RWB 媒体广告网络在站外投放广告，此前投放范围仅限平台本身及合作伙伴站点。需先创建 WB 媒体个人账户；支持静态横幅、HTML5 横幅及图文横幅，按点击付费，后续将推出按展示付费。账户中可查看展示量、覆盖量、点击量、点击率、加购及下单数据。

### 11. [Wildberries 订阅“Джем”的卖家可在 AI 助手对话中修改商品标题、生成或优化商品图片、把照片做成短视频；修改须经卖家确认](https://www.amz123.com/kx/cn4r2xnc)

- event_id: `wildberries-ai-assistant-edit-title-images-video` · AMZ123 快讯 · 2026-12-15T08:33:12Z · age_hours=6 · 🛒 AI 电商自动化
- AMZ123 快讯 12/15：Wildberries 12/14 在卖家公告中表示，订阅“Джем”服务的卖家可直接在 WB Partners 的 AI 助手对话中修改商品标题、生成或优化商品图片，并可将照片制作成短视频。功能已面向俄罗斯、白俄罗斯、哈萨克斯坦、吉尔吉斯斯坦、亚美尼亚和乌兹别克斯坦的相关卖家开放。商品卡内容须经卖家确认后方可变更。

### 12. [调查：AI 购物助手的礼物推荐中，ChatGPT 和 Gemini 仅约三分之一的回答提及具体商家；四款助手之间品牌重合度仅 15%](https://www.amz123.com/kx/29PPAFjp)

- event_id: `ai-shopping-assistant-gift-recommendations-merchant-mention-third` · AMZ123 快讯 · 2026-12-15T07:02:04Z · age_hours=7 · 🎨 创意广告
- AMZ123 快讯 12/15：一项调查分析了 584000 条礼物建议，覆盖 ChatGPT、Claude、Perplexity 和 Gemini 及美国、英国市场。ChatGPT 和 Gemini 的回答中仅约三分之一提及具体商家，以沃尔玛和塔吉特为主；美英合并测试中只有 15% 的品牌被多款助手同时推荐。黑五前 AI 助手给出的乐高 Botanicals 盆景最低报价为 14.99 美元，黑五当天零售商最低报价为 39.98 美元。报道称 Google 已在 Merchant Center 支持相关商品属性，符合条件的商家可向 OpenAI 商业中心提交更详细的产品信息。

### 13. [Lovesac 称 AI 助手建议顾客等待以往那种 40% 折扣：第三季度网站内容为 AI 搜索改版后，线上转化率和客单价均两位数下降](https://www.searchenginejournal.com/ai-assistants-told-shoppers-to-wait-for-a-sale-lovesac-says/601613/)

- event_id: `lovesac-ai-assistants-told-shoppers-wait-for-sale` · Search Engine Journal · 2026-12-15T00:24:26Z · age_hours=14 · 🎨 创意广告
- SEJ 12/15：家具零售商 Lovesac 高管在 12/10 财报电话会上表示，AI 助手加深了顾客的等待，因为公司此前下调标价并减少全站折扣活动，助手会提示等待以往的 40% 折扣。CEO 称第三季度网站内容“大幅修改以强化生活方式并针对 AI 搜索优化”，线上转化率和订单价值均两位数下降。该季度线上净销售同比下降 22.2% 至 2900 万美元，总净销售下降 12.5%。公司未点名助手，也未说明如何得知助手对顾客说了什么。

### 14. [英国美甲品牌 GEL BY MEGAN 在美国起诉 74 家跨境电商店铺，涉及 18 款甲油胶色号上手图版权；裁切、换背景、调色、镜像后用作色卡也可能侵权](https://www.amz123.com/kx/Mbdd9OQC)

- event_id: `gel-by-megan-copyright-suit-74-crossborder-shops` · AMZ123 快讯 · 2026-12-15T06:41:56Z · age_hours=8 · 🛒 AI 电商自动化
- AMZ123 快讯 12/15：英国美甲品牌 GEL BY MEGAN 12/14 在宾夕法尼亚西区联邦地区法院对 74 家跨境电商店铺提起诉讼，案件编号 2026-cv-02670，涉及 18 款色号上手图。版权范围涵盖手指造型、指甲形状、底色与法式边或渐变配色、光泽质感及背景布景的整体组合；直接使用原图，或经裁切、替换背景、调色、镜像等处理后用作色卡，均可能构成侵权。

### 15. [Shopee 泰国本土站公布 2027 年新年假期发货安排：12/31–1/2 的普通快递订单最晚 1/4 发货；12/16 DHL 全项服务暂停](https://www.amz123.com/kx/WqJxoklE)

- event_id: `shopee-thailand-local-2027-new-year-shipping-schedule` · AMZ123 快讯 · 2026-12-15T09:24:51Z · age_hours=5 · 🛒 AI 电商自动化
- AMZ123 快讯 12/15：Shopee 泰国本土站发布 2027 年新年假期物流安排。2026/12/31 至 2027/1/2 生成的普通快递订单最晚须于 1/4 发货；1/3 至 4 日的订单最晚 1/5 发货；1/5 与 6 日的订单以当日 12 时为界。大件订单截止时间整体提前一天。12/16 DHL 全项服务暂停；当日达与极速达订单不适用延期规则。假期期间未点击发货的订单将于次日结束时自动取消。

### 16. [欧盟《欧洲产品法案》提案：线上平台须在商品上架前核查数字产品护照或产品责任记录，并另拟对欧盟境外网购商品收费](https://ppc.land/no-passport-no-listing-brussels-proposes-new-duties-for-marketplaces/)

- event_id: `eu-product-act-proposal-digital-product-passport-marketplaces` · PPC Land · 2026-12-15T04:15:29Z · age_hours=10 · 🛒 AI 电商自动化
- PPC Land 12/15：欧盟委员会 12/10 通过《欧洲产品法案》提案（COM(2026) 1184），要求线上平台在商品上架前核查其是否具备数字产品护照或更简单的产品责任记录，并在欧盟登记系统通知护照无效后下架、防止重新上架。方案还拟对从欧盟境外网购的商品收费，并赋予欧盟在重大跨境案件中的执法权。提案尚未成为法律，需欧洲议会和欧盟理事会通过。

### 17. [Similarweb：ChatGPT 广告累计广告主约 18.1 万，但每月约一半广告主次月不再投放；美国周活跃广告主自 9 月中旬起基本持平](https://ppc.land/chatgpts-advertisers-keep-arriving-half-of-them-dont-stay/)

- event_id: `similarweb-chatgpt-ads-advertisers-half-churn-monthly` · PPC Land / Similarweb · 2026-12-15T03:40:28Z · age_hours=11 · 🎨 创意广告
- PPC Land 12/15：Similarweb 12/14 发布完整数据（3/30–12/5），截至 11/30 ChatGPT 广告中有 181,040 个不同广告主名称。美国每周活跃广告主从约 690 增至 9 月中旬约 12,500 后基本持平；全球每周约 47,500（11/23 当周）。约一半当月活跃广告主次月未投放；美国点击率较 7 月峰值下降约 60%。

### 18. [Google 改版 Gemini agent：可代为购买、给商家打电话、比价，并主动整理日程和收件箱；首批在美国、加拿大、澳大利亚、韩国免费开放](https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html)

- event_id: `google-gemini-agent-redesign-shopping-calls-1214` · CNBC / Google blog · 2026-12-14T17:00:01Z · age_hours=21 · 🤖 AI 前沿
- CNBC、Google 官方博客 12/14：Google 发布改版 Gemini agent，可在一次连续对话中处理跨应用和网页的任务，包括网购、监控价格、登录网站、给商家打电话询问信息，以及主动提示邮件和日程。首批在美国、加拿大、澳大利亚和韩国免费推出，计划明年初扩展到更多国家。CNBC 称这是 Google 七个月内第三次调整消费者 AI agent 策略。
- 补充：[Google 官方博客：在 Gemini app 中选择 Agent 标签即可试用](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

### 19. [雨果跨境：圣诞图案 TRO 案件中已有 404 家店铺被告，涉及圣诞老人、雪人、麋鹿、圣诞树等图案](https://www.cifnews.com/news/7718e636a853)

- event_id: `christmas-pattern-tro-404-shops-copyright` · 雨果跨境 · 2026-12-15T12:24:39Z · age_hours=2 · 🛒 AI 电商自动化
- 雨果跨境 12/15：最新曝光的 TRO 案件中有多张圣诞图案被诉侵权，已有 404 家店铺被告。其中插画师 Marina Mikhailovich（Molesko Studio）案涉及 165 家店铺、21 幅装饰插画；Redkoala Design 案涉及 59 家店铺、9 张矢量无缝图案；另有 40 家店铺涉及 9 张图案。文章建议卖家排查圣诞元素图案，收到 TRO 邮件可先请律师分析。

### 20. [Shopify Forms 可安全更新已有客户信息：表单提交匹配已有客户并修改信息或营销同意时，客户可能需输入发送到已保存邮箱的六位验证码](https://changelog.shopify.com/posts/securely-update-existing-customers-with-shopify-forms)

- event_id: `shopify-forms-securely-update-existing-customers` · Shopify changelog · 2026-12-14T21:00:00Z · age_hours=18 · 🛒 AI 电商自动化
- Shopify changelog 12/14：Shopify Forms 现在可在表单提交匹配店铺已有客户时，安全更新该客户资料中符合条件的信息。当提交会更改已有信息、添加电话号码或营销同意时，客户可能需要输入发送到其资料中已保存邮箱的六位验证码；验证后 Shopify 应用更新并完成提交。客户邮箱不会通过此流程更新，需在后台直接编辑。（发布时间近似）

## 延伸阅读

### 1. [亚马逊 2027/1/19 起对创建或编辑商品时上传的图片实时合规校验：不合规图片无法展示；在售未编辑链接不自动重审，但编辑后仍会拦截](https://www.amz123.com/kx/qIBeqzIY)

- AMZ123 快讯 · 2026-12-15T07:52:25Z · age_hours=7 · 🛒 AI 电商自动化 · 12/11 已进 must_reads，延伸参考
- AMZ123 12/15 再次报道 12/10 公告：2027/1/19 起创建或编辑商品信息、上传图片时启动实时校验；系统可生成 AI 修正版本，但不强制替换，卖家仍需对照实物核验色差、变形或信息丢失。

### 2. [亚马逊要求部分美国站卖家 12/22 前提交指定品牌商品采购凭证及供应商信息](https://www.amz123.com/kx/E1UILF4v)

- AMZ123 快讯 · 2026-12-15T00:07:21Z · age_hours=14 · 🛒 AI 电商自动化 · 品牌供应链文件 12/11 已作选题，延伸参考
- AMZ123 12/15 再次报道：涉及大疆、联想、微软、牧田等品牌；需近 180 天供应商发票及供应商信息，部分通知设 100 件或 300 件最低采购量；部分品牌存在通知误发。

### 3. [中国海关总署第 167、168 号公告 2027/1/1 起实施，报关审查与信用管理收紧，买单出口空间收窄](https://www.amz123.com/kx/sOXsk8O0)

- AMZ123 快讯 / 雨果跨境 · 2026-12-15T09:55:23Z · age_hours=5 · 🛒 AI 电商自动化 · 第 167 号公告 12/12 已进 must_reads，延伸参考
- AMZ123、雨果跨境 12/15 报道 12/1 发布的两项公告：报关企业须审查代理关系真实性并核对申报信息与单证；已备案报关单位须在 2027/3/31 前完成负责人身份核验。
- 补充：[雨果跨境同日报道](https://www.cifnews.com/news/3e014e84f77a)

### 4. [泰国：三大平台本地商家第二轮降佣申请 12/16 截止；商务部研究要求平台涨费前 180 天通知](https://www.amz123.com/kx/UdL1skjr)

- AMZ123 快讯 · 2026-12-15T08:43:26Z · age_hours=6 · 🛒 AI 电商自动化 · 泰国平台佣金 12/14 已进 must_reads，延伸参考
- AMZ123 12/15：泰国总理等 12/15 接收网络卖家七项诉求；第二轮降佣申请 12/16 截止，通过者 2027/1/1–5/31 享受优惠。另报道商务部研究要求平台提高卖家费用前提前 180 天通知。
- 补充：[泰国拟要求平台涨费前 180 天提前通知](https://www.amz123.com/kx/VHIuWziC)

### 5. [Amazon Now 30 分钟配送覆盖美国 18 州 300 余个城镇](https://www.amz123.com/kx/fcXEMwh0)

- AMZ123 快讯 / 雨果跨境 · 2026-12-15T13:36:48Z · age_hours=1 · 🛒 AI 电商自动化
- AMZ123、雨果跨境 12/15：年底前多数服务区 Prime 会员满 25 美元免标准配送费，之后 Prime 每单 3.99 美元、非会员 13.99 美元。

### 6. [美国网售射频设备 FCC ID 展示要求分两批实施：修改既有链接的图片、描述等可能丧失豁免](https://www.amz123.com/kx/pd00jHap)

- AMZ123 快讯 · 2026-12-15T06:01:49Z · age_hours=8 · 🛒 AI 电商自动化
- AMZ123 12/15：平台自营情形截止 2027/3/1，第三方卖家情形截止 2027/6/1；仅调价或页面布局等非实质变动不在更新范畴。

### 7. [欧亚经济联盟跨境电商新规 2027/1/1 生效：所有跨境网购商品须单独申报，超过 200 欧元部分征 5% 关税](https://www.amz123.com/kx/wPlEnVIU)

- AMZ123 快讯 · 2026-12-14T23:27:04Z · age_hours=15 · 🛒 AI 电商自动化
- AMZ123 12/14：哈萨克斯坦此类交易还须额外缴纳 16% 增值税，综合税负约由 15% 升至 17%；引入电子商务运营商代理清关。

### 8. [Pacvue：2026 年黑五亚马逊 SB 广告 ROAS 6.03，高于 SP 的 4.64；SP 预算占比仍为 79%–86%](https://www.amz123.com/kx/KKrl35DM)

- AMZ123 快讯 / Pacvue · 2026-12-15T01:28:10Z · age_hours=13 · 🎨 创意广告
- AMZ123 12/15：亚马逊 12 个品类中 11 个 CPC 同比下降，10 个 CVR 下滑。

### 9. [越南启动 108 天税务稽查专项，电商列为重点；税务局已打通物流、支付与平台数据](https://www.amz123.com/kx/zPy2S5rR)

- AMZ123 快讯 · 2026-12-15T02:08:55Z · age_hours=12 · 🛒 AI 电商自动化
- AMZ123 12/15：专项从 12 月中旬至 2027 年 2 月底；已有本土电商卖家因长期未办执照和申报被立案。

### 10. [雨果跨境：TikTok Shop 美区毛毯店铺 JOOCAR 近 30 天成交 107.3 万美元，商品卡占 57.27%](https://www.cifnews.com/news/53d9ad19ba5b)

- 雨果跨境 · 2026-12-15T10:52:28Z · age_hours=4 · 🛒 AI 电商自动化
- 雨果跨境 12/15：近 30 天 1013 名联盟达人参与，5 千到 3 万粉达人贡献联盟成交 51.8%；销量前 150 条视频中 85% 带广告标记。

### 11. [Google Ads 将于 2027 年 1 月更新医疗健康广告政策，澄清非处方药与药房相关规定](https://www.seroundtable.com/google-ads-updates-healthcare-policy-42760.html)

- Search Engine Roundtable · 2026-12-14T23:15:00Z · age_hours=15 · 🎨 创意广告
- Search Engine Roundtable 12/14：Google 邮件通知广告主，2027 年 1 月将发布对医疗健康与药品政策的更新。

### 12. [Funnel：感恩节长周末广告花费同比降 5.9%，黑五当天仍增 5.7%；11 月前两周花费同比增 13.7%](https://ppc.land/thanksgiving-weekend-ad-spend-drops-5-9-as-budgets-spread-out-funnel-finds/)

- PPC Land · 2026-12-15T03:44:40Z · age_hours=11 · 🎨 创意广告
- PPC Land 12/15：覆盖 1,128 个 Funnel 客户；Funnel 认为广告主正把预算分散到整个旺季。

### 13. [MarTech：把零售媒体预算转向 AI 购物广告位前，先区分已确认销售与推断增量，并设计可验证的测试](https://martech.org/how-much-ad-budget-should-move-to-ai-shopping-in-2027/)

- MarTech · 2026-12-14T15:35:56Z · age_hours=23 · 🎨 创意广告
- MarTech 12/14：IAB 12/3 调查显示 78% 的品牌和代理称 AI 对话改变了购买路径追踪。

### 14. [MarTech：AI 引荐数据缺失时，用客户问卷、品牌搜索变化与 AI 回答可见度交叉判断 AI 营销影响](https://martech.org/proving-ais-marketing-impact-when-referral-data-disappears/)

- MarTech · 2026-12-15T13:18:00Z · age_hours=1 · 🎨 创意广告
- MarTech 12/15：建议在订单后问卷中加入开放式问题“你最初从哪里听说我们”。

### 15. [佛罗里达州总检察长就 Meta 的 AI agent Muse 发出传票，称有报道指其未经授权读取私人消息](https://ppc.land/florida-hands-meta-a-subpoena-over-what-its-muse-ai-agent-can-read/)

- PPC Land · 2026-12-15T03:43:27Z · age_hours=11 · 🤖 AI 前沿
- PPC Land 12/15：传票未说明依据法律、要求内容或回复期限。

### 16. [@shilpidudani on X：8/1–11/30 创建的国际 FBA 计划，亚马逊称会自动退还迟发货件的入库缺陷费，建议卖家核对是否已退](https://x.com/shilpidudani/status/2132509870217982020)

- @shilpidudani on X · 2026-12-14T16:15:00Z · age_hours=22 · 🛒 AI 电商自动化 · 未经证实，仅作线索
- @shilpidudani on X 12/14：引用论坛公告，提醒卖家检查退款是否到账。单一 X 帖子，未经其他来源核实。

## 推文草稿

### 草稿 1 · 新闻翻译型 · hook: 结论先行（longterm：第一句给结论）

Shopee 新加坡官方海外仓卖家，处理费的算法变了。

12 月 14 日起，官方海外仓处理费按“官方仓渗透率”分 4 档：>90%、70%–90%、40%–70%、<40%。渗透率越低，单件处理费越高。

以 Standard M 档为例，四档每件分别是 0.71、1.44、2.17、2.9 新元（含增值税）。商品尺寸定义也同日更新，每一档同时看最长边和重量。

30 分钟：算出上月官方仓订单占比，确定自己在哪一档；再按新尺寸定义给商品重新归档，找出处理费最高的几个。

（来源：360KJT 12/15 引 Shopee 卖家学习中心通知。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 1；第一句给结论，符合 longterm 声线；未使用失灵 Hook。

### 草稿 2 · 新闻翻译型 · hook: X 刚发布/更新了，对你意味着三件事

亚马逊日本站 2027 年费用调整，对你意味着三件事。

第一，2027 年 1 月 15 日起，多数 FBA 配送费下调，20–80 cm 标准尺寸平均每件降 27 日元。
第二，2027 年 4 月 1 日起，部分类目佣金上调 0.7 个百分点。
第三，美妆、母婴、宠物、家居厨房、办公用品的低价 FBA 售价门槛，从 1000 日元升到 1500 日元。

30 分钟：导出日本站在售商品的尺寸、售价和类目，标出售价在 1000–1500 日元的六类目商品，再把 4 月的佣金变化算进毛利。

（来源：AMZ123 快讯。）

- tags: 🛒 AI 电商自动化
- reasoning: 对应今日选题 2；套用近期有效 Hook「X 刚发布/更新了，对你意味着三件事」。

### 草稿 3 · 跨领域连接型 · hook: 把 X 和 Y 连起来看

把 AI 购物助手的礼物推荐调查和 Lovesac 的财报说法放在一起看，会发现 AI 渠道既影响“被谁看见”，也影响“什么时候买”。

一项覆盖 ChatGPT、Claude、Perplexity、Gemini 的调查分析了 58.4 万条礼物建议：ChatGPT 和 Gemini 的回答中，只有约三分之一提到具体商家。
Lovesac 高管则称，AI 助手会建议顾客等待以往那种 40% 折扣；公司第三季度线上转化率和客单价都两位数下降。公司没有说明如何得知助手对顾客说了什么。

30 分钟：用买家常问的礼物类问题分别问几款 AI 助手，记录是否出现你的品牌和商家名，以及是否提到折扣或等待促销。

（来源：AMZ123 快讯 12/15、SEJ 12/15。）

- tags: 🎨 创意广告, 🤖 AI 前沿
- reasoning: 对应今日 must_reads 中的 AI 礼物推荐调查与 Lovesac 案例；套用近期有效 Hook「把 X 和 Y 连起来看」；补位 underserved_tracks 的创意广告/AI 渠道。非投资建议。

（草稿只保存在 daily_data.json，未发布、未建 Typefully 草稿。）

## 跨领域机会

- **AI 购物助手 × 商品信息**：AMZ123 12/15：AI 购物助手礼物推荐中，ChatGPT 和 Gemini 仅约三分之一的回答提及具体商家，四款助手品牌重合度 15%；报道称 Google 已在 Merchant Center 支持相关商品属性。SEJ 12/15：Lovesac 称 AI 助手建议顾客等待折扣。卖家可先检查商品属性与价格信息是否完整，再评估 AI 渠道。
- **Grok Bot × 店铺通知流程**：Grok Bot 1.11.3（Dec 14）支持由 Outlook 新邮件触发例行任务，1.11.2 支持在对话中说 yes 批准审批卡片。可把订单、退货、平台政策通知邮件的汇总做成邮件触发例行，涉及付款或对外发送的步骤保留人工确认。

## 本周表现摘要

- period: 2026-12-08 ~ 2026-12-15
- insights: Typefully 不可用，无本周曝光数据，沿用 profile_recent 最近一期与昨日草稿使用的有效 Hook 作软指导；covered_topics 由近几日 daily topics 的 theme_slug 顺延（含 12/14 五条）。今日新事件集中在平台费用与合规（Shopee 新加坡官方仓处理费分档、亚马逊日本站 2027 费用、北美站便携电源 TIC 审核）、Google Merchant Center 图片优化、亚马逊 12/15 全球开店战略，以及 Grok Bot 1.11.2/1.11.3 更新。Grok Bot 选题为 Outlook 邮件触发例行配置，d4_count=1。
- winning_hooks: X 刚发布/更新了，对你意味着三件事, 大部分人用 X 的方式是错的, 把 X 和 Y 连起来看
- underserved_tracks: 🎨 创意广告（AI 生视频/生图素材）
- covered_topics（近 7 日 theme_slug，今日均未复用为脊柱）: gsc-ai-overviews-aimode-clicks-ctr-1201, pmax-landing-page-image-extraction-default-dec4-1201, shopify-payments-alongside-third-party-retry-1201, shopify-dhl-chronopost-pickup-points-de-fr-1202, google-ads-demand-gen-display-adgroup-controls-week-of-dec1-1202, meta-ads-auto-detected-purchases-messaging-source-1202, meta-ads-android-28d-iap-value-optimization-1203, shopify-marketupdate-enabled-false-drafts-condition-markets-1203, shopify-storefront-cart-delivery-groups-pickup-dec7-1203, google-shopping-ads-italy-interim-injunction-pause-dec16-1204, amazon-eu-uk-fba-referral-fees-2027-jan15-1204, amazon-seller-bundles-30-day-grace-jan11-1204, meta-ig-fb-unlabeled-realistic-ai-recommendations-1204, amazon-ads-invoice-recipient-agency-overdue-pause-1205, shopify-catalog-api-fulfillment-shipping-estimates-agents-1205, google-ads-exact-phrase-ai-overviews-commercial-intent-1205, google-mc-ai-generated-shipping-policy-review-1205, grok-bot-1-7-routine-saved-logins-readonly-backoffice-check-1205, tiktok-shop-earnings-analytics-net-earnings-cogs-gap-1206, tiktok-shop-shoppable-carousel-5-7-images-commission-1206, google-storebot-special-crawler-robots-waf-allowlist-1206, shopify-translate-adapt-auto-sync-8-languages-listing-1206, grok-bot-shopify-connector-supplier-tracking-handoff-1206, post-christmas-week-budget-by-buyer-type-1207, amazon-dva-plus-auto-tactics-conversion-floor-check-1207, chatgpt-ads-ga4-connection-data-scope-1207, google-trends-new-explore-product-research-migration-1207, grok-university-basics-store-bot-preflight-checklist-1207, merchant-center-unified-pricing-view-promotions-clicks-split-1208, tiktok-shop-us-direct-ship-deposit-1500-to-3000-cash-plan-1208, amazon-display-impression-counting-2027-cpm-baseline-1208, walmart-item-level-return-rate-enforcement-jan2027-1208, pomelli-photo-to-promo-video-social-ab-test-1208, tiktok-shop-singapore-commission-1228-category-margin-1209, shopify-analytics-session-browser-activity-conversion-rate-check-1209, amazon-asin-fee-category-audit-clawback-self-check-1209, grok-bot-1-9-0-in-chat-cart-checkout-confirm-purchases-1209, tiktok-shop-voc-negative-feedback-listing-fix-1209, tiktok-shop-japan-letter-mail-shipping-rate-packaging-check-1210, walmart-deals-page-one-click-auto-ads-budget-check-1210, shopify-flow-evaluate-data-ai-order-note-triage-1210, google-ads-asset-studio-human-faces-video-creative-test-1210, amazon-cpf-green-label-gtin-declaration-field-check-1210, tiktok-shop-sea-listing-info-consistency-spec-check-1211, amazon-jp-lithium-battery-safety-docs-third-party-1211, amazon-brand-supply-chain-docs-invoice-180d-100units-1211, google-ucp-youtube-ads-checkout-merchant-center-feed-check-1211, grok-bot-merchant-allowlist-web-bot-auth-catalog-1211, cbp-foreign-ior-buffer-broker-ctpat-check-1212, wildberries-main-image-ab-test-same-day-launch-1212, ups-fedex-2027-surcharge-self-fulfilled-shipping-cost-1212, wildberries-vat-22-price-margin-recalc-1212, grok-bot-1-11-1-point-and-chat-readonly-report-check-1212, aliexpress-russia-4pl-only-logistics-template-check-1213, shopee-singapore-sls-locker-80cm-sum-packaging-check-1213, etsy-terms-ai-training-seller-content-asset-audit-1213, amazon-ads-peak-budget-marginal-cost-step-increase-1213, grok-bot-routine-audit-usage-connector-check-1213, amazon-us-fbm-prepaid-return-label-settings-check-1214, lazada-crossborder-payout-account-weekly-settlement-check-1214, tiktok-shop-sea-negative-feedback-rate-threshold-listing-fix-1214, amazon-us-storage-fee-age-tier-inventory-age-grouping-1214, grok-bot-routine-connector-precheck-review-1214

- published_this_week: Typefully MCP 不可用（本会话无 Typefully 连接器），已跳过 Step 1–3；未改写 profile_recent.md

## 系统建议

### info_sources

**promote**

- AMZ123 快讯（网页列表 /kx）（medium）：今日亚马逊日本站费用、北美站便携电源 TIC、亚马逊 2027 战略、Ads Agent、Wildberries 站外广告等事件来自 AMZ123 快讯，其中 2 条成为选题
- 360KJT（英文新闻网页列表）（medium）：今日提供 Shopee 新加坡官方海外仓处理费分档的完整价卡与尺寸定义，成为选题
- Search Engine Roundtable（首页网页列表）（low）：RSS 仍连接失败，但首页可读，提供 Merchant Center 自动图片优化通知，成为选题

**demote**

- 雨果跨境 / AMZ123 / 亿邦 RSS（medium）：RSS 仍解析失败或 404；亿邦动力首页今日 403；AMZ123 与雨果网页列表可用
- SocialMediaToday（low）：RSS 可读，但文章页今日 403，正文无法核对

**add**

- （无）

### topic_library

**archive**

- （无）

**add**

- 海外仓处理费分档与渗透率规则（medium）：Shopee 新加坡 12/14 起官方海外仓处理费按渗透率分 4 档，今日成为选题
- 平台年度费用调整的单件毛利重算（low）：亚马逊日本站 2027 年配送费、佣金、仓储费与低价 FBA 门槛调整今日成为选题

### positioning_drift


（以上建议只写入 daily_data.json.suggestions，未修改 info_sources.json / topic_library.json / profile_longterm.md。）

## 执行记录

- 已做：RSS/Atom 采集（主列表 24 个源成功、10 个失败；补充 RSS 中 Shopify changelog、Google 博客、MarTech、Amazon Science、Microsoft Ads、ImportAI 成功）、AMZ123 快讯 / 雨果跨境 / 360KJT 网页列表抓取、AMZ123 / 雨果跨境 / 360KJT / SERoundtable / PPC Land / SEJ / MarTech / CNBC / Shopify changelog 等文章页抓取、Grok Bot changelog 核对（最新 1.11.3，Dec 14）与商家页核对、X 公开搜索 3 次、Day1 Global 市场快照、48h 与 event_id 去重（含与往日 must_reads 的 event_id 及 URL 比对）、Topic Scope 打分与跨日去重、HTML 注入。
- 跳过：Typefully（无连接器，Step 1–3 跳过，未改写 profile_recent.md）；Exa（用 RSS + 直接抓取替代）；Channel D / BDC（已停用，未读取收藏文件）；pending 根目录只有 11 月初旧条目，未自动升 topic；pending/archive 未提升；content-engine ideas/ 与 Writer 交接未触发。亿邦动力首页 403；SocialMediaToday 文章页 403；Amazon Science 博客页 404；AMZ123 “分期偿还挂靠佣金欠款”文章页 404，未采用。亚马逊图片实时合规（12/11 已进 must_reads）、品牌供应链文件（12/11 已作选题）、海关 167 号公告（12/12 已进 must_reads）、泰国平台佣金（12/14 已进 must_reads）按往日 event 去重移入延伸阅读。
- 需要 Alex：选题是否进入写稿；info_sources / topic_library 建议是否采纳。未发帖、未排程、未建 Typefully 草稿、未通知任何 Bot 或人。
