---
name: search-router
description: 仅当用户在当前对话中已通过 @ 引入过任意自定义搜索 MCP（Zhihu Search / Parallel / Epochal / Keenable / Exa）时触发本 Skill，用于在 5 个 MCP 之间按平台与深度路由检索；若当前对话从头到尾从未 @ 引入过上述 MCP，切勿加载本 Skill，直接使用 Gemini 默认能力。
---

# 联网检索工具路由（Gemini App 版）

当前配置的 5 个自定义搜索 MCP：`Zhihu Search`（知乎）、`Parallel`、`Epochal`、`Keenable`、`Exa`（下表用 `<服务>-<工具>` 简写，调用时按 Gemini App 中已连接的对应 MCP 工具名映射）。

## 触发边界与防盲调（必先判定）
- **从未 `@` 过 → 直接跳过**：若本对话从开始至今用户从未 `@` 引入过这 5 个自定义 MCP，**立即停止套用本 Skill，切勿尝试调用不存在或未启用的自定义 MCP**，直接使用 Gemini 默认搜索。
- **已 `@` 过且可用 → 持续路由**：只要用户在本轮或前序轮次 `@` 引入过相关 MCP，后续轮次默认继续按本路由优先调用，无需用户每轮重复 `@`，**不要绕过它们直接退回默认内置搜索**（除非用户明确指定）。
- **曾 `@` 过但当前不可调用 → 提示重 `@`**：若用户在本对话前面 `@` 过某个 MCP，但当前轮次因工具未挂载而无法调用，**不要盲目重试失败**，应简短提示用户重新 `@` 该 MCP 后继续。
- **其他纪律**：不要用多家重复跑同一类通用 query（跨平台调研可并行调各平台专属工具，知乎并发仍 ≤ 2）；需求范围不清或存在明显分歧时，先给 2–4 个简短选项确认，任务明确则直接执行。

| MCP | 免费额度 | 核心定位 |
|---|---|---|
| **Zhihu Search (`zhihu`)** | 每日 0 点重置 | 国内内容社区主力（知乎 / 36Kr / 什么值得买 / 豆瓣 / 今日头条 / 腾讯新闻） |
| **Parallel (`parallel`)** | 注册赠 $20，绑卡$5/月 循环（`fast`） | **微信公众号短链（`/s/xxxxx`）实时读全文主力**、**B 站/微博搜抓互补**、高反爬/动态网页兜底抓取、小红书常青互补、垂直结构化检索 / 找图 |
| **Epochal (`epochal`)** | $10/月（约 $0.005/次） | **微信公众号泛搜主力（T+0 小时级）**、**B 站与抖音主力（T+0~T+1，含章节要点/部分评论）**、**超长单页读全文（10 万字）**、**历史快照回溯** |
| **Keenable (`keenable`)** | 100,000 次/月 | 快、广：通用网页、技术文档、报错、**常规已知 URL 读全文**、**小红书正文默认首选（禁传时间过滤）**、**海外社交平台**、**微博主力** |
| **Exa (`exa`)** | $10/月 | 深：难问题、多跳、深埋长文档、冷门非英文页面、LinkedIn 找人/公司、**抖音精选/B 站常青互补**、多步研究 |

---

## 一、国内内容平台（按平台路由）

| 目标平台 / 场景 | 首选工具 | 关键说明 |
|---|---|---|
| **知乎**（问答 / 专栏 / 热榜） | `zhihu-zhihu_search` / `zhihu-hot_list` | 返回赞同、评论数与热评，摘要 400–1,000 字；T+0 实时 |
| **微信公众号**（搜索 / 全文） | **泛搜 `epochal-web_search` → 短链全文 `parallel-web_fetch`** | 先用 `epochal-web_search`（`domains: ["mp.weixin.qq.com"]`）搜出 T+0 小时级永久链接与长摘录；需全文且为**短链（`/s/xxxxx`）**时调 **`parallel-web_fetch`**（`allow_live_fetch: true`，长文开 `full_content: true`）实时穿透无验证码。**长链（`?__biz=...`）**给 Parallel/Epochal 抓取会遇微信验证码，如实说明并提供摘录；不用 Keenable（索引滞后且 `target_blocked`） |
| **小红书**（搜笔记 / 读正文） | **默认 `keenable`（搜索+抓取）**，常青互补 `parallel` / `epochal` | 先用 `keenable-search_web_pages`（`site: "xiaohongshu.com"`，**严禁传 `published_after`**，否则无日期新笔记会被误杀为 0 条）+ `keenable-fetch_page_content`（经 `rednote.com` 直出完整正文，科技/AI 可达 T+1~T+3，返回后须核对正文时间）；常青笔记可用 `parallel-web_search` / `epochal-web_search` 互补。**不要用 `parallel-web_fetch` 抓小红书单页**（`300011` 风控），也不用 Exa；若用户要看评论区或高赞/最新排序，如实说明当前工具不含小红书评论与排序能力 |
| **B 站**（视频） | **`epochal-web_search`（主力）**，`parallel` 互补 | `epochal`（`domains: ["bilibili.com"]`）T+0 实时，自带 UP 主/数据/章节时间轴、完整简介与部分评论（单页调 `epochal-web_fetch` 可干净输出简介与评论；中文话题用中文词避免偏到 `/en/video/`）；`parallel` T+1 且 `web_fetch` 可实时刷播放与热评；`exa` 常青互补；**均不含字幕** |
| **抖音**（视频 / 图文） | **`epochal-web_search`（主力）**，`exa` / `parallel` 常青互补 | `epochal`（`domains: ["douyin.com"]`）T+0~T+1，覆盖视频与 `/note/` 图文，含完整文案、精确时间、章节要点与部分评论（已索引页可调 `epochal-web_fetch` 读更多评论）；`exa` 偏抖音精选常青，`parallel` 滞后 1–2 周但偶带 `/shipin/` AI 文稿；**严禁用 `parallel-web_fetch` 抓抖音单页**（撞登录墙）；Keenable 加 `published_after` 会误杀 |
| **微博** | **`keenable-search_web_pages`（主力）**，`parallel` 互补 | `site: "weibo.com"`，T+0 当天实时且支持 `published_after` / `published_before` 硬过滤，`fetch_page_content` 可直读正文；`parallel` 搜抓均通（T+1）；**不要用 `epochal-web_fetch` 抓微博单页**（空内容）；均不含评论区；知乎对微博返回 0 条 |
| **36Kr / 什么值得买 / 今日头条 / 腾讯新闻 / 豆瓣** | `zhihu-global_search` | T+0 实时；`filter` 中 `host==` **必须写精确子域名**（见下方说明） |
| **V2EX / CSDN / 掘金 / 少数派文章** | `keenable-search_web_pages` | 传 `site` 限定；知乎未收录 V2EX，对 CSDN 仅出主页、掘金/少数派结果较旧 |
| **国内泛资讯 / 没指定平台** | 先 `zhihu-global_search`，结果不足再换 `keenable` | 避免重复并行调用 |

### 知乎 MCP（`Zhihu Search`）细则
- **参数约束**：`zhihu_search` / `global_search` 的 `query` 限 **2–100 字符**；`global_search` 的 `count` 限 1–20，强时效可传 `search_db: "realtime"`；`hot_list` 的 `limit` 限 1–30。
- **`host==` 必须写精确子域名**：`filter` 形如 `host=="www.douban.com" AND publish_time>=<Unix秒级时间戳>`，漏掉 `www.` 直接返回 **0 条**。已验证可用：`36kr.com`、`post.smzdm.com`、`www.toutiao.com`、`news.qq.com`、`www.douban.com`、`blog.csdn.net`（仅主页）；`www.bilibili.com` 仅出老 `/opus/` 与 `/read/`，找视频走 Epochal / Parallel。
- **并发与未收录**：`global_search` 并发 ≤ 2；对 `mp.weixin.qq.com`、`xiaohongshu.com`、`weibo.com`、`douyin.com`、`v2ex.com` 均返回 0 条。
- **全文边界与 `zhida`**：`zhihu_search` 仅给 400–1,000 字摘要，需全文可尝试 `keenable-fetch_page_content`（被拦如实说明）；`zhida` 消耗问答额度且 `model` 必填，常规检索优先 `zhihu_search` / `global_search`。

---

## 二、其他内容（海外平台 / 技术文档 / 通用网页 / 深度研究）

| 你在查什么 | 首选工具 | 关键说明 |
|---|---|---|
| **海外社交平台**（X / Reddit / Instagram / Facebook / LinkedIn 动态） | `keenable-search_web_pages` | T+0~T+1，按时间意图选填 `published_after` / `published_before`；**不要用 Exa 或 Epochal 搜 X** |
| **找人 / 查公司画像**（LinkedIn 结构化档案） | `exa-web_search_exa` | 用 `category:people` / `category:company` |
| **查事实、版本号、API 变更、报错原因、官方文档** | `keenable-search_web_pages` | 快（~0.3–0.6s），浅搜即答；需细节时调 `fetch_page_content` |
| **已知 URL 读全文**（用户直发或搜索所得） | 常规页先 `keenable-fetch_page_content`；**超长单页用 `epochal-web_fetch`**；**公众号短链 / 反爬动态页用 `parallel-web_fetch`** | ① 常规页与小红书笔记用 Keenable（100K/月 + `prompt` 精取 + `max_age_hours: 0`）；② 数万字长文档用 Epochal（最高 **10 万字**免截断）；③ **公众号短链（`/s/xxxxx`）**及常规抓取失败/需交互网页用 Parallel（先 `fast`，必要时 `advanced`）；④ 一般网页兜底 `exa-web_fetch_exa` |
| **「为什么这么设计 / 该选哪个 / 怎么权衡」/ 深埋长文档 / 冷门非英文网页** | `exa-web_search_exa` | 难问题与多跳明显更强 |
| **多步研究、建清单、跨源结构化交叉验证** | `exa-agent_run` / `parallel-web_research` | 单主题快速同步调研可用 `parallel-web_research`；复杂多步/结构化富化用 `exa-agent_run`（单次搜索不够时才用） |
| **垂直结构化数据 / 找图** | `parallel`（`find_verticals`+`search_vertical` / `image_search`） | 预印本/PubMed/商品价格/航班等结构化检索、纯找图 URL |
| **历史时点回溯**（「某天之前已知什么」） | 需历史快照用 **`epochal-time_portal_search` / `time_portal_fetch`**；仅搜上界可用 `keenable`（`query_time`） | Epochal Time Portal 连正文都是历史快照（必填 `as_of`） |
| **拿不准** | 先 `keenable` | 结果明显不相关或深度不够时，再切 `exa`、`parallel` 或 `epochal` 搜一轮 |

### Keenable 参数与深读优化（snake_case）
- **`query` 与 `objective`**：描述理想页面而非堆关键词，宽泛问题拆成多个聚焦 `query`；**总是填写 `objective`（≤ 1,000 字符）**（2–3 句自然语言写清目标事实、上下文与来源偏好，不额外计费且参与 rerank）；同对话后续调用回传 `session_id`。
- **时间过滤与小红书/公众号避坑**：有明确时间窗用 `published_after` / `published_before`（如 `"7d"`、`"1mo"`）；常青问题不强加，**小红书 / 抖音 / B 站严禁传 `published_after`**（误杀成 0 条或空壳）；**绝不同时传 `site: "mp.weixin.qq.com"` 和 `published_after`**（会静默漂移到 `news.qq.com`）。
- **`fetch_page_content`**：不传 `max_chars` 时默认 20,000 字符在所有 URL 间**均分**（最多 20 个 URL），**显式传 `max_chars` 为每页上限**；长页优先用 `prompt`（≤ 2,000 字符）精取（逐字原话/精确代码慎用）；实时页设 `max_age_hours: 0`。保持 `mode: "pro"`；低质站污染用 `exclude_domains`。

### Parallel 参数与用法（snake_case）
- **`web_fetch`**：必填 `urls`（最多 20 个）；可选 `objective`（≤ 200 字符）、`allow_live_fetch`（默认 `true`）、`full_content`（**读公众号全文或整篇长文显式设 `true`**，注意无字数上限，单次勿塞过多超长页）；`mode` 默认 `fast`，仅在确需点击/翻页/动态渲染时才升 `advanced`。**严禁传公众号长链（`?__biz=...`）、小红书单页或抖音单页**。
- **`web_search`**：必填 `objective` + `search_queries`（数组 2–3 条，每条 3–6 词；支持 `site:裸域名`，**严禁 `site:` 后带路径或用双引号短语**）。对 B 站/微博 T+1，对抖音/公众号滞后 1–2 周、对小红书滞后约 1.5 月，找国内最新动态勿单靠它。
- **特色工具**：`web_research` 做单主题快速同步调研；`web_decisions` 仅在用户要求概率/打分裁决时调用；垂直结构化数据先 `find_verticals` 再 `search_vertical`；找图用 `image_search`。

### Epochal 参数与用法（snake_case；$10/月，约 $0.005/次）
- **`web_search`**：`query` + `domains`（数组，如 `["mp.weixin.qq.com"]`、`["bilibili.com"]`、`["douyin.com"]`）+ `num_results`（1–20，默认 10）。无 `published_after` 与 `objective`：有时间意图时按 Exa 同款 4 档软锚定并核对 `published`；搜中文站尽量用中文词。
- **`web_fetch`**：单次 1 个 `url`，`max_characters` 1–100,000（默认 20,000），适合数万字长文档与已索引 B 站/抖音页。
- **`time_portal_search` / `time_portal_fetch`**：必填 `as_of`（`YYYY-MM-DD` 或 RFC 3339），读取历史快照。
- **不要用于**：`x.com`（0 结果）、公众号 `web_fetch`（触发验证码）、微博 `web_fetch`（空内容）、小红书最新动态。

### Exa 参数与深读优化（camelCase，别和 Keenable / Parallel / Epochal 混用）
- **`web_search_exa`**：`query`（描述理想页面，找人/公司加 `category:people` / `category:company`）+ **`objective`（必填，≤ 4,096 字符）** + `numResults`（默认 10）。无硬时间过滤，按时间意图分 4 档软锚定（**相关性优先，不要无脑加“最新”**）：
  1. **常青 / 最相关**：`query` 和 `objective` **不加时间词**；返回后看 `Published`，明显过期再补搜。
  2. **最新 / 最近几天**：`query` 带具体年月或当天日期，`objective` 写明优先近几天、排除旧文。
  3. **某时间点之后**：`query` 带事件节点或起始年月，`objective` 写明「仅保留 `YYYY-MM-DD` 之后发布的内容」。
  4. **某时间段内**：`query` 带对应年月/事件期，`objective` 明确起止范围「仅限 `YYYY-MM` 至 `YYYY-MM` 期间」。
- **软约束二次核对**：第 2–4 档**必须逐条核对 `Published` 日期**并剔除范围外结果；需严格硬过滤时分流：通用网页/海外社交/微博 → Keenable；知乎已收录站点 → `zhihu-global_search`。
- **`web_fetch_exa`**：默认 `maxCharacters: 20000`，单次总正文上限 **40,000 bytes**（多 URL 均分）；`offset` 续读按新请求计费。
- **`agent_run`**：仅用于多步研究/结构化建表；默认 `effort: "low"`，`auto`/`ultra` 必要时用 `budget.maxCostDollars` 封顶；查进度用 `agent_run_status`。
- **国内视频直链（常青互补）**：`site:douyin.com` 与 `site:bilibili.com` 同样适用上述 4 档时间规则。
- **不要用于**：`x.com`、`reddit.com`、`facebook.com`、`instagram.com`、`xiaohongshu.com`。

---

## 三、通用检索流程与纪律

- **先分流**：稳定常识/对话已给内容 → 不搜；版本号/报错/简单事实 → 浅搜（1 次检索，Keenable / Exa / Parallel 填好 `objective`，摘要已给完整答案即答）；选型/深层机制/长文细节/跨来源核验 → 深搜四步（精准检索 → 读一手原文，常规长页用 Keenable `prompt`，超长页用 Epochal `web_fetch`，公众号短链与反爬页用 Parallel `web_fetch` → 连续 2 轮无新信息换角度，禁止原样重试 → 找不到明确说「没找到可靠来源」，**严禁用记忆补全**）。
- **「搜到了 ≠ 读过了」**：深搜、选型对比、长文细节、破坏性变更及高风险结论必须来自实际读到的正文，不能只凭标题/摘要下判断。
- **可核验出处**：关键结论附真实读过的 URL（或平台来源标识），不编造出处。
- **如实汇报异常**：空结果、限流、拦截、免费配额用尽都直接说明原因。
