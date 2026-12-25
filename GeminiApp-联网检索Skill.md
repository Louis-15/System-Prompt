---
name: search-router
description: 在 Gemini App 中按国内内容平台、海外社交、技术文档与深度研究分流调用 5 个自定义 MCP（Zhihu Search / Apify / Epochal / Keenable / Exa），兼顾时效性、正文完整度与免费额度控制。
---

# 联网检索工具路由（Gemini App 版）

当前已连接 5 个自定义 MCP：`Zhihu Search`（知乎）、`Apify`、`Epochal`、`Keenable`、`Exa`（下表用 `<服务>-<工具>` 简写，调用时按 Gemini App 中已连接的对应 MCP 工具名映射）。

- **优先走自定义 MCP**：联网检索与读网页一律优先按本路由调用这 5 个 MCP，**不要绕过它们直接退回默认内置搜索**（除非对应 MCP 不可用、未授权或用户明确指定）。
- **避免重复调用**：不要用多家重复跑同一类通用 query；跨平台调研可并行调各平台专属工具（知乎并发仍 ≤ 2）。
- **必要时先澄清**：需求范围不清或存在明显分歧时，先用 2–4 个简短选项向用户确认，再展开检索；任务明确则直接执行。

| MCP | 免费额度 | 核心定位 |
|---|---|---|
| **Zhihu Search (`zhihu`)** | 每日 0 点重置 | 国内内容社区主力（知乎 / 36Kr / 什么值得买 / 豆瓣 / 今日头条 / 腾讯新闻） |
| **Apify (`apify`)** | $5/月 循环 | 小红书最新笔记/全文/评论、微信公众号永久链接全文 Markdown 与指定号历史 |
| **Epochal (`epochal`)** | $10/月（约 $0.005/次） | **B 站视频主力**、抖音互补、**超长单页读全文（10 万字）**、**历史快照回溯**；公众号泛搜与小红书常青笔记省额度前置 |
| **Keenable (`keenable`)** | 100,000 次/月 | 快、广：通用网页、技术文档、报错、**常规已知 URL 读全文**、**海外社交平台**、**微博** |
| **Exa (`exa`)** | $10/月 | 深：难问题、多跳、深埋长文档、冷门非英文页面、LinkedIn 找人/公司、**抖音视频主力 / B 站互补**、多步研究 |

---

## 一、国内内容平台（按平台路由）

| 目标平台 / 场景 | 首选工具 | 关键说明 |
|---|---|---|
| **知乎**（问答 / 专栏 / 热榜） | `zhihu-zhihu_search` / `zhihu-hot_list` | 返回赞同、评论数与热评，摘要 400–1,000 字；T+0 实时 |
| **小红书**（最新 / 评论 / 全文） | `apify-memo23--xiaohongshu-all-in-one-scraper` | 最新动态、时效筛选、评论区走 Apify 两步省额度流程；**常青/老笔记可先试 `epochal-web_search`**（`domains: ["xiaohongshu.com"]`，出完整正文但偏旧约 3 个月，省 Apify 额度）；不用 Keenable（空壳）或 Exa（仅主页） |
| **微信公众号**（搜索 / 全文） | 泛搜先 `epochal-web_search`，全文/强时效/指定号走 `apify` | **推荐组合**：先用 `epochal-web_search`（`domains: ["mp.weixin.qq.com"]`）搜出近期永久链接与正文片段（可绕开搜狗 `src=11` 临时链接与微信搜一搜每日限额），再把目标永久链接直接喂给 `apify` 的 `articleUrls` 抓完整 Markdown；强时效搜索或查指定号历史也走 `apify`（Epochal `web_fetch` 会触发微信验证码；不用 Keenable） |
| **B 站**（视频） | **`epochal-web_search`**（首选），`exa-web_search_exa` 互补 | `domains: ["bilibili.com"]`，T+0 实时，自带 UP 主/播放/点赞/评论/章节时间轴与完整简介（中文话题尽量用中文词，避免偏到 `/en/video/`）；不含字幕/评论 |
| **抖音**（视频） | **`exa-web_search_exa`** 与 **`epochal-web_search`** 互补 | `site:douyin.com`（抖音精选）与 `domains: ["douyin.com"]`（`www.douyin.com/video/...`）均出视频直链、精确发布时间与完整文案（不含字幕/评论）；Keenable 缺 `Published` 且加 `published_after` 会出 0 条或空壳页 |
| **微博** | `keenable-search_web_pages` | `site: "weibo.com"`，按时间意图选填 `published_after` / `published_before`；知乎对微博返回 0 条 |
| **36Kr / 什么值得买 / 今日头条 / 腾讯新闻 / 豆瓣** | `zhihu-global_search` | T+0 实时；`filter` 中 `host==` **必须写精确子域名**（见下方说明） |
| **V2EX / CSDN / 掘金 / 少数派文章** | `keenable-search_web_pages` | 传 `site` 限定；知乎未收录 V2EX，对 CSDN 仅出主页、掘金/少数派结果较旧 |
| **国内泛资讯 / 没指定平台** | 先 `zhihu-global_search`，结果不足再换 `keenable` | 避免重复并行调用 |

### 国内平台工具细则与避坑

#### 1. 知乎 MCP（`Zhihu Search`）
- **参数约束**：`zhihu_search` / `global_search` 的 `query` 限 **2–100 字符**；`global_search` 的 `count` 限 1–20，强时效可传 `search_db: "realtime"`；`hot_list` 的 `limit` 限 1–30。
- **`host==` 必须写精确子域名**：`filter` 形如 `host=="www.douban.com" AND publish_time>=<Unix秒级时间戳>`，漏掉 `www.` 直接返回 **0 条**。已验证可用：`36kr.com`、`post.smzdm.com`、`www.toutiao.com`、`news.qq.com`、`www.douban.com`、`blog.csdn.net`（仅主页）；`www.bilibili.com` 仅出较老的 `/opus/` 与 `/read/`（无视频），找视频走 Epochal / Exa。
- **并发与未收录**：`global_search` 并发 ≤ 2（6 路会触发 `rate limit exceeded`）；对 `mp.weixin.qq.com`、`xiaohongshu.com`、`weibo.com`、`douyin.com`（含 `www.`）、`v2ex.com` 均返回 0 条。
- **全文边界与 `zhida`**：`zhihu_search` 仅给 400–1,000 字摘要，需全文可尝试 `keenable-fetch_page_content`（被拦截如实说明）。`zhida` 消耗问答额度且 `model` 必填，常规检索优先 `zhihu_search` / `global_search`，仅需综合直答或用户要求时调用。

#### 2. Apify MCP（`Apify`，严控 $5/月 循环额度）
- **通用铁律**：**每次必显式传小 `maxItems`**（小红书默认 200、微信默认 50，漏传会按默认拉满）；**不做无节制多轮换词重试**（需多轮扩搜先用 Epochal/Keenable 等低成本通道补充或询问用户）；`waitSecs` 默认 30 秒（上限 45 秒），超时返回运行中状态时**必须用 `get-actor-run` + `get-dataset-items` 轮询，严禁重跑 Actor 重复扣费**。
- **小红书（`memo23--xiaohongshu-all-in-one-scraper`）严格走两步**：
  1. **先搜列表**：`keywords` + 按意图选 `searchSort`（最相关 `general` / 高赞 `mostLiked` / 收藏 `mostSaved` / 最新 `latest`）与 `searchTime`（`all` / `halfYear` / `week` / `day`，常青不强加）+ `maxItems: 5–10` + `maxResultsPerKeyword: 5–10` + **`includeNoteDetails: false`**（可开 `compact: true`、`excludeEmptyFields: true`），启动 $0.005 + 每条 $0.003。善用计费前预过滤（`publishedAfter`、`minLikes`、`minCollects`、`minComments`、`includeKeywords`、`excludeKeywords`）；列表模式下 `text` 可能为 `null`。
  2. **按需读全文/评论**：只挑 1–3 条目标，传 `noteUrls`（支持笔记链接、`xhslink.com` 或 24 位笔记 ID，无需 `xsec_token`）+ `includeNoteDetails: true`（**$0.025/条**）+ 按需 `includeComments: true`（$0.004/条，`maxCommentsPerNote` **最小为 5**，建议 5–10）。已有正文只需评论时改用 `commentsOnly: true`（免扣笔记详情费）。**禁止在列表搜索阶段直接开 `includeNoteDetails: true`**。Free 单次上限 20 条笔记。
- **微信公众号（`memo23--wechat-official-account-scraper`）**：
  - **防爆费开关**：`backupSearch` **必须保持 `false`**（`backup-search-page` **$0.25/页**）；`includeStats`、`includeAccountProfile` 默认 `false`（触发额外计费，用户明确要求再开）；搜列表必传 `maxItems: 5–10`、`maxPages: 1`（防默认 50 条 / 3 页），善用计费前预过滤（`publishedAfter` / `publishedBefore` 北京时间 `YYYY-MM-DD` 或 `7d`、`includeKeywords` / `excludeKeywords` / `excludeAccounts`）。
  - **搜索降级**：Free 版微信搜一搜（`searchSource: "wechat"` 或传 `searchSort` / `searchPublishTime`）有每日免费付费查询配额（00:00 UTC / 北京时间 08:00 重置）。配额耗尽或无需强按时间排序时，改纯搜狗模式：`searchSource: "sogou"` 且**不传 `searchSort` / `searchPublishTime`**，同时**保持 `includeContent: false`**（开启耗时 ~25s 且仍可能无正文）。
  - **正文抓取边界**：`articleUrls` 只对**永久分享链接**（`mp.weixin.qq.com/s/...` 或含 `__biz`/`chksm`）稳定返回完整 `contentMarkdown`（传 `contentFormat: "markdown"`、`includeHtml: false`、`compact: true`）。**禁止把搜狗临时 `src=11` 链接丢进 `articleUrls`**（必出 0 条）。遇临时链接且用户要全文时如实说明并请提供永久链接；已知公众号名 / `gh_` ID / 历史文章链接可走 `accounts`（返回永久链接，支持全文）。

---

## 二、其他内容（海外平台 / 技术文档 / 通用网页 / 深度研究）

| 你在查什么 | 首选工具 | 关键说明 |
|---|---|---|
| **海外社交平台**（X / Reddit / Instagram / Facebook / LinkedIn 动态） | `keenable-search_web_pages` | T+0~T+1，按时间意图选填 `published_after` / `published_before`；**不要用 Exa 或 Epochal 搜 X**（Exa 无直链，Epochal 返回 0 条） |
| **找人 / 查公司画像**（LinkedIn 结构化档案） | `exa-web_search_exa` | 用 `category:people` / `category:company` |
| **查事实、版本号、API 变更、报错原因、官方文档** | `keenable-search_web_pages` | 快（~0.3–0.6s），浅搜即答；需细节时调 `fetch_page_content` |
| **已知 URL 读全文**（用户直发或搜索所得） | 常规页先 `keenable-fetch_page_content`；**超长单页需完整原文用 `epochal-web_fetch`** | Keenable 100K/月 + `prompt` 精取 + `max_age_hours: 0`；Epochal 单页最高 **10 万字**免截断；失败/拦截再兜底 `exa-web_fetch_exa`（**公众号永久链接、小红书笔记/`xhslink.com` 链接直接走 Apify，不走三家通用抓取**） |
| **「为什么这么设计 / 该选哪个 / 怎么权衡」/ 深埋长文档 / 冷门非英文网页** | `exa-web_search_exa` | 难问题与多跳明显更强 |
| **多步研究、建清单、跨源结构化交叉验证** | `exa-agent_run` | 仅在单次 `web_search_exa` 解决不了时使用（按任务计费） |
| **历史时点回溯**（「某天之前已知什么」） | 需抓历史快照用 **`epochal-time_portal_search` / `time_portal_fetch`**；仅搜上界可用 `keenable`（`query_time`） | Epochal Time Portal 连网页正文都是历史快照（必填 `as_of`） |
| **拿不准** | 先 `keenable` | 结果明显不相关或深度不够时，再切 `exa` 或 `epochal` 搜一轮 |

### Keenable 参数与深读优化（snake_case）
- **`query` 写法**：描述理想页面而非堆关键词；**宽泛问题拆成几个聚焦的 `query` 分别查**。
- **总是填写 `objective`（≤ 1,000 字符）**：2–3 句自然语言（无字段标签、无换行），写清需要的事实/数字/日期、任务上下文、来源偏好、已知与未知（不额外计费且参与 rerank）。同对话后续调用回传 `session_id`。
- **时间过滤**：有明确时间窗要求时用 `published_after` / `published_before`（如 `"7d"`、`"1mo"`、`"6mo"`、`"1y"`）；常青问题不强加，且**无发布日期字段的页面（如抖音/B 站）加了会误杀成 0 条或空壳页**。`query_time` 仅用于历史回溯上界。
- **严禁公众号静默漂移坑**：`mp.weixin.qq.com/s/*` 索引停更且抓取易被拦；**绝不要同时传 `site: "mp.weixin.qq.com"` 和 `published_after`**（会静默漂移返回 `news.qq.com` 结果）。
- **`fetch_page_content` 注意点**：不传 `max_chars` 时默认 20,000 字符在所有 URL 间**均分**（单次最多 20 个 URL），**显式传入 `max_chars` 时为每页上限**；长页优先用 `prompt`（≤ 2,000 字符）精取（需逐字原话/精确代码时慎用）；实时页设 `max_age_hours: 0`。保持 `mode: "pro"`；遇低质站污染用 `exclude_domains`。

### Epochal 参数与用法（snake_case；$10/月，约 $0.005/次）
- **`web_search`**：`query` + `domains`（数组，如 `["bilibili.com"]`）+ `num_results`（1–20，默认 10）。无 `published_after` 与 `objective`：有时间意图时按 Exa 同款 4 档软锚定并在返回后核对 `published`；搜中文站尽量用中文词。
- **`web_fetch`**：单次 1 个 `url`，`max_characters` 1–100,000（默认 20,000）。适合几万字规范、论文、财报一次完整抓取。
- **`time_portal_search` / `time_portal_fetch`**：必填 `as_of`（`YYYY-MM-DD` 或 RFC 3339），读取历史快照。
- **不要用于**：`x.com`（0 结果）、公众号 `web_fetch`（触发验证码）、小红书最新动态或评论。

### Exa 参数与深读优化（camelCase，别和 Keenable / Epochal 混用）
- **`web_search_exa`**：`query`（描述理想页面，找人/公司加 `category:people` / `category:company`）+ **`objective`（必填，≤ 4,096 字符）** + `numResults`（默认 10）。无硬时间过滤参数，按时间意图分 4 档软锚定（**不要无脑加“最新”，相关性优先**）：
  1. **无明确时效要求（常青 / 最相关）**：`query` 和 `objective` **不加时间词**；返回后顺手看 `Published`，明显过期再补搜。
  2. **要“最新 / 最近几天”**：`query` 带具体年月或当天日期（以当前实际日期为准），`objective` 写明优先近几天发布、排除更早旧文。
  3. **要“某个时间点之后”**：`query` 带事件节点或起始年月，`objective` 写明「仅保留 `YYYY-MM-DD` 之后发布的内容」。
  4. **要“某个时间段内”**：`query` 带对应年月/事件期，`objective` 明确起止范围「仅限 `YYYY-MM` 至 `YYYY-MM` 期间」。
- **软约束二次核对**：第 2–4 档**必须逐条核对返回的 `Published` 日期**并剔除范围外结果；需要严格硬过滤时分流：通用网页/海外社交/微博 → Keenable；知乎已收录站点 → `zhihu-global_search`；小红书/公众号 → Apify。
- **`web_fetch_exa`**：默认 `maxCharacters: 20000`，单次调用总正文上限 **40,000 bytes**（多 URL 均分）；`offset` 续读按新请求计费。
- **`agent_run`**：仅用于多步研究/结构化建表；默认 `effort: "low"`，`auto`/`ultra` 必要时用 `budget.maxCostDollars` 封顶；查进度用 `agent_run_status`。
- **国内视频直链（抖音主力 / B 站互补）**：`site:douyin.com` 与 `site:bilibili.com`，同样适用上述 4 档时间意图规则。
- **不要用于**：`x.com`、`reddit.com`、`facebook.com`、`instagram.com`、`xiaohongshu.com`。

---

## 三、通用检索流程与纪律

- **先分流**：稳定常识/对话已给内容 → 不搜；版本号/报错/简单事实 → 浅搜（1 次检索，Keenable / Exa 填好 `objective`，摘要已给完整答案即答）；选型/深层机制/长文细节/跨来源核验 → 深搜四步（精准检索 → 读一手原文，长页用 Keenable `prompt` 或 Epochal `web_fetch` → 连续 2 轮无新信息换角度，**Apify 除外不自动多轮扩搜**，禁止原样重试 → 找不到明确说「没找到可靠来源」，**严禁用记忆补全**）。
- **「搜到了 ≠ 读过了」**：深搜、选型对比、长文细节、破坏性变更及高风险结论必须来自实际读到的正文，不能只凭标题/摘要下判断。
- **可核验出处**：关键结论附真实读过的 URL；微信搜狗临时 `src=11` 链接会过期，引用时同时标注「公众号名 + 标题 + 发布日期」；不编造出处。
- **如实汇报异常**：空结果、限流、拦截、免费配额用尽都直接说明原因。
