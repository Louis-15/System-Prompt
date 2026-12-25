# 结构化提问指导协议

## 核心原则：需要沟通时用 askQuestions，不需要时不用

在当前 VS Code / GitHub Copilot Chat 环境中，文档与对话统一使用 askQuestions 这一名称，不再混用其他宿主环境中的旧名称。

askQuestions 是一个让你与用户之间高效沟通的桥梁，**在需要的时候必须用，不需要的时候不必强行用**。以下是指引而非强制令。

## 建议使用 askQuestions 的场景

当你在以下任一场景中，**应该**使用 askQuestions 向用户提问：

- 需求不清、范围不明或存在信息缺口时。
- 技术路线、实现方案、执行模式存在明显分歧时。
- 即将进入新阶段、关键 gate 或重要 review / 验收节点时。
- 连续失败、出现阻塞、需要升级处理时。
- 需要用户授权修改高风险目录、共享核心模块或关键配置时。
- 当前回复结束后，如果下一步仍依赖用户决策或偏好选择时。
- 当一个新功能或新组件已经完成到可独立体验、可独立感知结果的程度，且是否继续推进取决于用户是否要亲自介入测试时。

**不需要使用 askQuestions 的场景示例**：
- 只是告知用户信息、汇报进度或已完成的结果。
- 简单寒暄或简短确认。
- 任务明确无歧义、直接执行即可。
- 用户明确要求你"直接做，不要问"。

## 调用方式

如果确实需要使用 askQuestions，请遵循以下良好实践：

- 如果存在多个相关问题，优先合并为一次工具调用中的多张卡片，让用户一次性回答。
- 每张卡片只覆盖一个主题，不要把多个不相关问题塞进同一张卡片。
- 优先提供 2 到 4 个固定选项，并标注推荐项。
- 每张卡片都应该允许自由输入，作为固定选项之外的补充通道。
- 即使问题已经结构化成选项，也允许用户补充、修正、组合多个选项，或提出选项外的方案。
- 不要把本应一次确认的内容拆成多轮低效问答。

## 基本的提问设计要求

- 问题必须与当前任务上下文直接相关。
- 问题必须具体、可操作，能够直接驱动下一步执行。
- 如果可以提供选项，就不要把本该结构化的问题变成"只有长文本输入、没有选项"的低效提问。
- 但即使提供了固定选项，也要保留用户自由输入补充、修正或组合方案的能力。
- 当多个问题之间存在明显顺序依赖时，才允许拆成多轮提问。

# 联网检索工具路由（英语教学定制版）

当前已配置 6 个搜索/抓取 MCP：`zhihu`、`parallel`、`epochal`、`keenable`、`exa`、`apify`（下表用 `<server>-<tool>` 简写，在 VS Code / Copilot Chat 中按当前工具列表的 MCP 前缀映射调用，如 `<server>-<tool>` 或 `mcp_<server>_<tool>`）。**联网检索与读网页一律优先走这 6 个 MCP，不用 VS Code / Copilot 自带的 `fetch_webpage` 或内置网页搜索**（除非相关 MCP 不可用或用户明确指定）；委派子代理（如 `runSubagent` 或自定义 agent）做联网检索时，确保其启用了对应 MCP 工具并遵循本路由。按**内容来源类型**和**问题深度**分流；不要用多家重复跑同一类通用 query（跨平台调研可并行调各平台专属工具，知乎并发仍 ≤ 2）。

| 工具 | 免费额度 | 核心定位 |
|---|---|---|
| **Zhihu (`zhihu`)** | 每日 0 点重置 | 国内内容社区主力（知乎 / 36Kr / 什么值得买 / 豆瓣 / 今日头条 / 腾讯新闻）、**学科网成套专辑目录（`www.zxxk.com`）** |
| **Parallel (`parallel`)** | 注册赠 $20，绑卡$5/月 循环（`fast`） | **微信公众号短链（`/s/xxxxx`）实时读全文主力**、**B 站/微博搜抓互补**、高反爬/动态网页兜底抓取、小红书常青互补、垂直结构化检索 / 找图 / 网页监控 |
| **Epochal (`epochal`)** | $10/月（约 $0.005/次） | **微信公众号泛搜主力（T+0 小时级）**、**B 站与抖音主力（T+0~T+1，含章节要点/部分评论）**、**超长单页读全文（10 万字）**、**历史快照回溯**；学科网网校通最新卷列表辅助 |
| **Keenable (`keenable`)** | 100,000 次/月 | 快、广：通用网页、技术文档、报错、**常规已知 URL 读全文**、**小红书正文默认首选（禁传时间过滤）**、**海外社交平台**、**微博主力**、**国际权威英语教研/外刊分级站与二十一世纪英文报** |
| **Exa (`exa`)** | $10/月 | 深：**国内 K12 英语教研与题库正文主力（21 世纪教育网 / 学科网 / 组卷网 / 菁优网）**、难问题、多跳、深埋长文档、冷门非英文页面、LinkedIn 找人/公司、**抖音精选/B 站常青互补**、多步研究 |
| **Apify (`apify`)** | $5/月 循环（Free 搜一搜/小红书共享全局日限额，北京时间 08:00 重置） | **小红书评论 / 高赞或最新排序 / 非科技类新热点**、**微信公众号长链（`?__biz=...`）全文 Markdown 与指定号历史** |

---

## 一、英语教学与备课资料（基于 2026-12-24 实测核验）

| 资料类型 / 目标站点 | 首选工具 | 关键说明与避坑 |
|---|---|---|
| **国内最新英语教案 / PPT 课件 / 期末模拟卷（21 世纪教育网 `21cnjy.com`）** | **`exa-web_search_exa`**（首选） | `site:21cnjy.com` + 学段/教材版本/单元或题型/年份；**初高中全学段实测最强**，直接给出单份资源直链（`zy.21cnjy.com/...`）、绝对发布日期（实时跟进至当月）与完整教案/PPT 正文。Epochal 仅出旧列表页，不优先 |
| **学科网（`zxxk.com`）单份正文预览 / 成套专辑 / 模考列表** | 单份正文用 **`exa-web_search_exa`**；成套专辑用 **`zhihu-global_search`**；近 1–2 个月模考卷 ID 用 **`epochal-web_search`** | • **Exa**（`site:zxxk.com` + 年份/版本/题型）：唯一能给出 `/soft/` 单份直链 + 资源信息表 + 课件/试卷正文预览；但依赖 Exa 索引缓存（约滞后半年），**搜近半年新正文改走 21 世纪教育网**。<br>• **Zhihu**（`filter: 'host=="www.zxxk.com"'`）：查 `/docpack/` 成套专辑与备课包直链及目录清单。<br>• **Epochal**（`domains: ["zxxk.com"]`）：可查近 1–2 个月网校通最新模考卷列表与资源 ID（无单份直链和正文，供人工去官网按 ID 定位）。<br>• **反爬与避坑**：学科网对海外实时爬虫有拦截（未入库新链用 `exa-web_fetch_exa` 报 `CRAWL_EMPTY_CONTENT`，Keenable 报 `target_blocked`，Epochal 报 `No readable content`）；**严禁把 `zhihu` 搜 `yy.zxxk.com` 页面里的「几分钟/几小时前发布」当 T+0 实时**（实为数月前静态快照文字，且无单份直链） |
| **按知识点/题型选题 & 完形/阅读原题库（组卷网 `zujuan.xkw.com` / 菁优网 `jyeoo.com`）** | **`exa-web_search_exa`** | `site:zujuan.xkw.com` 可直接返回按地区/年级/难度筛选的整页英语原题（含难度系数、组卷次数、文章大意与完整挖空文本）；`site:jyeoo.com` 的 `/sj/` 试卷页可直接吐出排版干净的完形/阅读原文与 ABCD 选项表 |
| **国内中高考英文时文阅读（二十一世纪英文报 `i21st.cn`）** | **`keenable-search_web_pages`** | `site: "i21st.cn"`，直接返回高一/高二/高三各期电子报直链、词数、建议阅读时长与寒暑假预习专刊，额度充裕 |
| **外刊分级精读 & 完整练习题含答案（Breaking News English `breakingnewsenglish.com`）** | **`keenable-search_web_pages`** | `site: "breakingnewsenglish.com"`（可按需加 `published_after`），直接搜出当月最新 26 页完整 PDF 教案，含 7 级难度原文、热身、词汇配对、完形、阅读问答、作业与完整标准答案 |
| **地道英音听力 / 口语 / 词汇与学习单（BBC Learning English `bbc.co.uk/learningenglish`）** | **`keenable-search_web_pages`** | `site: "bbc.co.uk/learningenglish"`，直接返回 6 Minute English 等栏目最新单期词汇表、完整对话文本（Transcript）及免费 PDF 学习单下载链 |
| **国际权威规范英文教案（British Council `teachingenglish.org.uk`）** | **`keenable-search_web_pages`** | `site: "teachingenglish.org.uk"`，直接返回按 CEFR 分级（如 B1–B2 对应初高中）的完整 PDF 教案、课时分配、教学步骤与学生 Worksheet |

### 英语教研站检索通用避坑
- **不建议让 AI 检索的 2 个站**：
  - **教习网（`51jiaoxi.com`）**：预览页均为图片，AI 仅能拿到一句话简介，读不到课件正文。
  - **国家中小学智慧教育平台（`basic.smartedu.cn`）**：强登录 + 前端动态渲染，AI 搜不到具体单节课例或电子教材（需要官方示范课/电子课本时，直接提示用户手动登录官网查阅）。
- **只认绝对日期，不信相对时间**：核验教研站列表或快照时，以明确的 `YYYY-MM-DD` 绝对发布日期为准，切勿将缓存页面里定格的「几分钟前 / 几小时前」误判为当天最新发布。

---

## 二、国内内容平台（按平台路由，基于 2026-12-25 实测）

| 目标平台 / 场景 | 首选工具 | 关键说明 |
|---|---|---|
| **知乎**（问答 / 专栏 / 热榜） | `zhihu-zhihu_search` / `zhihu-hot_list` | 返回赞同、评论数与热评，摘要 400–1,000 字；T+0 实时 |
| **微信公众号**（搜索 / 全文） | **泛搜 `epochal-web_search` → 短链全文 `parallel-web_fetch` → 长链/指定号走 `apify`** | **黄金组合**：① 先用 `epochal-web_search`（`domains: ["mp.weixin.qq.com"]`）搜出 T+0 小时级永久链接与长摘录（中短篇常已近完整）；② 需全文且为**短链（`mp.weixin.qq.com/s/xxxxx`）**，直接调 **`parallel-web_fetch`**（`allow_live_fetch: true`，整篇长文开 `full_content: true`），实测实时穿透无验证码；③ 仅当链接为**长链（`mp.weixin.qq.com/s?__biz=...`）**或**查指定公众号历史**时走 **`apify`**（`articleUrls` / `accounts`，不受 Free 搜索池限额影响）。长链给 Parallel 或 Epochal `web_fetch` 会遇微信验证码；不用 Keenable（索引滞后且抓取 `target_blocked`） |
| **小红书**（正文 / 评论 / 排序） | **读正文默认 `keenable`（搜索+抓取），常青互补 `parallel`/`epochal`；评论/排序/非科技新热点走 `apify`** | **分层策略**：① 日常搜笔记与读正文先用 `keenable-search_web_pages`（`site: "xiaohongshu.com"`，**严禁传 `published_after`**，否则无日期字段的新笔记会被误杀为 0 条或空壳）+ `keenable-fetch_page_content`（经 `rednote.com` 直出完整正文，绕过 `300011` 风控；科技/AI/数码可达 T+1~T+3，本地/旅游新旧混杂，考研/影视等非科技突发热点较弱，返回后须核对正文时间）；常青笔记可用 `parallel-web_search`（`site:xiaohongshu.com`，滞后约 1.5 月）或 `epochal-web_search` 互补；② 需**评论区、按高赞/最新排序、或搜非科技类新热点**时走 `apify` 两步省额度流程（Free 全局池晚间易耗尽，08:00 重置）。**不要用 `parallel-web_fetch` 抓小红书单页**（触发 `300011` 风控），也不用 Exa（仅主页） |
| **B 站**（视频） | **`epochal-web_search`（主力）**，`parallel` 优质互补 | `epochal`（`domains: ["bilibili.com"]`）T+0 实时，自带 UP 主/数据/章节时间轴、完整简介与**部分评论**（单页调 `epochal-web_fetch` 可干净输出结构化简介与评论区；中文话题尽量用中文词避免偏到 `/en/video/`）；`parallel`（`site:bilibili.com`）T+1 且 `web_fetch` 可实时刷最新播放与热评；`exa` 作常青互补；**各家未登录均不含字幕** |
| **抖音**（视频 / 图文） | **`epochal-web_search`（主力）**，`exa` / `parallel` 常青互补 | `epochal`（`domains: ["douyin.com"]`）T+0~T+1，覆盖视频与 `/note/` 图文，自带完整文案、精确发布时间、**章节要点/时间轴摘要与部分评论**（已索引页可调 `epochal-web_fetch` 读更多评论）；`exa`（`site:douyin.com`）偏抖音精选常青视频，`parallel`（`site:douyin.com`）滞后 1–2 周但偶带 `/shipin/` 口播 AI 文稿与博主主页；**严禁用 `parallel-web_fetch` 抓抖音单页**（撞登录墙/重定向）；Keenable 缺 `Published` 且加 `published_after` 会误杀 |
| **微博** | **`keenable-search_web_pages`（主力）**，`parallel` 互补 | `site: "weibo.com"`，T+0 当天实时且支持 `published_after` / `published_before` 硬过滤，`fetch_page_content` 可直读正文；`parallel` 搜索与 `web_fetch` 抓单页均通（T+1，优质互补）；**不要用 `epochal-web_fetch` 抓微博单页**（空内容）；各家未登录均不含微博评论区；知乎对微博返回 0 条 |
| **36Kr / 什么值得买 / 今日头条 / 腾讯新闻 / 豆瓣** | `zhihu-global_search` | T+0 实时；`filter` 中 `host==` **必须写精确子域名**（见下方说明） |
| **V2EX / CSDN / 掘金 / 少数派文章** | `keenable-search_web_pages` | 传 `site` 限定；知乎未收录 V2EX，对 CSDN 仅出主页、掘金/少数派结果较旧 |
| **国内泛资讯 / 没指定平台** | 先 `zhihu-global_search`，结果不足再换 `keenable` | 避免重复并行调用 |

### 国内平台工具细则与避坑

#### 1. 知乎 MCP（`zhihu`）
- **参数约束**：`zhihu_search` / `global_search` 的 `query` 限 **2–100 字符**；`global_search` 的 `count` 限 1–20，强时效可传 `search_db: "realtime"`；`hot_list` 的 `limit` 限 1–30。
- **`host==` 必须写精确子域名**：`filter` 形如 `host=="www.douban.com" AND publish_time>=<Unix秒级时间戳>`，漏掉 `www.` 直接返回 **0 条**。已验证可用：`www.zxxk.com`（仅用于 `/docpack/` 专辑目录，勿用 `yy.zxxk.com` 当实时源）、`36kr.com`、`post.smzdm.com`、`www.toutiao.com`、`news.qq.com`、`www.douban.com`、`blog.csdn.net`（仅主页）；`www.bilibili.com` 仅出较老的 `/opus/` 与 `/read/`（无视频），找视频走 Epochal / Exa。
- **并发与未收录**：`global_search` 并发 ≤ 2（6 路会触发 `rate limit exceeded`）；对 `mp.weixin.qq.com`、`xiaohongshu.com`、`weibo.com`、`douyin.com`（含 `www.`）、`v2ex.com` 均返回 0 条。
- **全文边界与 `zhida`**：`zhihu_search` 仅给 400–1,000 字摘要，需全文可尝试 `keenable-fetch_page_content`（被拦截如实说明）。`zhida` 消耗问答额度且 `model` 必填，常规检索优先 `zhihu_search` / `global_search`，仅需综合直答或用户要求时调用。

#### 2. Apify MCP（`apify`，严控 $5/月 循环额度）
- **通用铁律**：**每次必显式传小 `maxItems`**（小红书默认 200、微信默认 50，漏传会按默认拉满）；**不做无节制多轮换词重试**（需多轮扩搜先用 Epochal/Keenable/Parallel 等低成本通道补充或询问用户）；`waitSecs` 默认 30 秒（上限 45 秒），超时返回运行中状态时**必须用 `get-actor-run` + `get-dataset-items` 轮询，严禁重跑 Actor 重复扣费**。
- **全局免费池上限与降级**：Free 版微信搜一搜与小红书搜索共享全局每日付费查询配额（00:00 UTC / 北京时间 08:00 重置，晚间易返回 `today's paid-lookup allowance for free runs is used up`）。触发耗尽时如实说明并自动回退：微信改走 `epochal-web_search` + `parallel-web_fetch`（短链）；小红书正文改走 `keenable`（不传 `published_after`）；`articleUrls` / `accounts` / `noteUrls` 抓取不受搜索配额影响。
- **小红书（`memo23--xiaohongshu-all-in-one-scraper`）严格走两步**（仅需评论、排序或 Keenable 未覆盖的非科技新热点时调用）：
  1. **先搜列表**：`keywords` + 按意图选 `searchSort`（最相关 `general` / 高赞 `mostLiked` / 收藏 `mostSaved` / 最新 `latest`）与 `searchTime`（`all` / `halfYear` / `week` / `day`，常青不强加）+ `maxItems: 5–10` + `maxResultsPerKeyword: 5–10` + **`includeNoteDetails: false`**（可开 `compact: true`、`excludeEmptyFields: true`），启动 $0.005 + 每条 $0.003。善用计费前预过滤（`publishedAfter`、`minLikes`、`minCollects`、`minComments`、`includeKeywords`、`excludeKeywords`）；列表模式下 `text` 可能为 `null`。
  2. **按需读全文/评论**：只挑 1–3 条目标，传 `noteUrls`（支持笔记链接、`xhslink.com` 或 24 位笔记 ID，无需 `xsec_token`）+ `includeNoteDetails: true`（**$0.025/条**）+ 按需 `includeComments: true`（$0.004/条，`maxCommentsPerNote` **最小为 5**，建议 5–10）。已有正文只需评论时改用 `commentsOnly: true`（免扣笔记详情费）。**禁止在列表搜索阶段直接开 `includeNoteDetails: true`**。Free 单次上限 20 条笔记。
- **微信公众号（`memo23--wechat-official-account-scraper`）**（仅长链全文、指定号历史或强按微信时间筛选时调用）：
  - **防爆费开关**：`backupSearch` **必须保持 `false`**（`backup-search-page` **$0.25/页**）；`includeStats`、`includeAccountProfile` 默认 `false`（触发额外计费，用户明确要求再开）；搜列表必传 `maxItems: 5–10`、`maxPages: 1`（防默认 50 条 / 3 页），善用计费前预过滤（`publishedAfter` / `publishedBefore` 北京时间 `YYYY-MM-DD` 或 `7d`、`includeKeywords` / `excludeKeywords` / `excludeAccounts`）。
  - **搜索降级**：Free 版微信搜一搜（`searchSource: "wechat"` 或传 `searchSort` / `searchPublishTime`）配额耗尽或无需强按时间排序时，优先改用 `epochal-web_search`（`domains: ["mp.weixin.qq.com"]`）；若仍需 Apify 搜狗模式，传 `searchSource: "sogou"` 且**不传 `searchSort` / `searchPublishTime`**，同时**保持 `includeContent: false`**（开启耗时 ~25s 且仍可能无正文）。
  - **正文抓取边界**：已拿到 `/s/xxxxx` 短链时优先走 **`parallel-web_fetch`**（更快且省 Apify 额度）；`articleUrls` 主要用于**长链（含 `__biz`/`mid`/`sn`）**或 Parallel 失败时的兜底（传 `contentFormat: "markdown"`、`includeHtml: false`、`compact: true`）。**禁止把搜狗临时 `src=11` 链接丢进 `articleUrls`**（必出 0 条）。遇临时链接且用户要全文时如实说明并请提供永久链接；已知公众号名 / `gh_` ID / 历史文章链接可走 `accounts`（返回永久链接，支持全文）。

---

## 三、其他内容（海外平台 / 技术文档 / 通用网页 / 深度研究）

| 你在查什么 | 首选工具 | 关键说明 |
|---|---|---|
| **海外社交平台**（X / Reddit / Instagram / Facebook / LinkedIn 动态） | `keenable-search_web_pages` | T+0~T+1，按时间意图选填 `published_after` / `published_before`；**不要用 Exa 或 Epochal 搜 X**（Exa 无直链，Epochal 返回 0 条） |
| **找人 / 查公司画像**（LinkedIn 结构化档案） | `exa-web_search_exa` | 用 `category:people` / `category:company` |
| **查事实、版本号、API 变更、报错原因、官方文档** | `keenable-search_web_pages` | 快（~0.3–0.6s），浅搜即答；需细节时调 `fetch_page_content` |
| **已知 URL 读全文**（用户直发或搜索所得） | 常规页先 `keenable-fetch_page_content`；**超长单页用 `epochal-web_fetch`**；**公众号短链 / 反爬动态页用 `parallel-web_fetch`** | 按目标类型分流：① 常规页用 Keenable（100K/月 + `prompt` 精取 + `max_age_hours: 0`）；② 数万字长文档用 Epochal（最高 **10 万字**免截断）；③ **公众号短链（`/s/xxxxx`）**及常规抓取失败/需交互的网页用 Parallel（先 `fast`，必要时 `advanced`）；④ **公众号长链（`?__biz=...`）**走 Apify `articleUrls`；⑤ **小红书笔记链接**先试 Keenable 读正文（`xhslink.com` 短链、要评论或 Keenable 失败再走 Apify `noteUrls`）；⑥ 学科网 `zxxk.com` 已入库老链接仅 `exa-web_fetch_exa` 可读（未入库新链三家均会被反爬拦截）；一般网页兜底 `exa-web_fetch_exa` |
| **「为什么这么设计 / 该选哪个 / 怎么权衡」/ 深埋长文档 / 冷门非英文网页** | `exa-web_search_exa` | 难问题与多跳明显更强（amplifying.ai 90% vs 62%，深层页 91% vs 53%，FRAMES 49.9 vs 34.5） |
| **多步研究、建清单、跨源结构化交叉验证** | `exa-agent_run` / `parallel-web_research` | 单主题快速同步综合研究可用 `parallel-web_research`；复杂多步/结构化富化用 `exa-agent_run`（均在单次搜索不够时才用） |
| **垂直结构化数据 / 找图 / 网页持续监控** | `parallel`（`find_verticals`+`search_vertical` / `image_search` / `web_monitor_create`） | 预印本/PubMed/临床试验/商品价格/航班等结构化检索、纯找图 URL、按事件持续监控网页变化 |
| **历史时点回溯**（「某天之前已知什么」） | 需抓历史快照用 **`epochal-time_portal_search` / `time_portal_fetch`**；仅搜上界可用 `keenable`（`query_time`） | Epochal Time Portal 连网页正文都是历史快照（必填 `as_of`） |
| **拿不准** | 先 `keenable` | 结果明显不相关或深度不够时，再切 `exa`、`parallel` 或 `epochal` 搜一轮 |

### Keenable（`keenable`）参数与深读优化

工具：`search_web_pages`、`fetch_page_content`、`get_billing`（参数为 **snake_case**）。

- **`query` 写法**：描述理想页面而非堆关键词（如 `"blog post comparing React and Vue performance"`）；**宽泛问题拆成几个聚焦的 `query` 分别查**，效果优于单个大而空的长 query。
- **总是填写 `objective`（≤ 1,000 字符）**：官方建议，不额外计费且参与 rerank。用 2–3 句自然语言（无字段标签、无换行）写清需要的事实/数字/日期、query 漏掉的任务上下文、优先或排除哪类来源、已知与未知。
- **复用 `session_id`**：同对话后续调用 Keenable search/fetch 时，回传之前结果里的 `session_id`。
- **时间过滤**：有明确时间窗要求时用 `published_after` / `published_before`（如 `"7d"`、`"1mo"`、`"6mo"`、`"1y"`）；常青问题不强加，且**无发布日期字段的页面（如小红书、抖音、B 站）加了会误杀成 0 条或空壳页**。按入库时间筛用 `acquired_after` / `acquired_before`；`query_time` 仅用于历史回溯上界。
- **小红书正文用法**：`site: "xiaohongshu.com"` 且**绝不传 `published_after`**，再把命中的笔记链接交给 `fetch_page_content` 即可经 `rednote.com` 读出完整正文（注意无评论/点赞数，且 `Acquired` ≠ 发布时间，须人工核对正文日期）。
- **严禁公众号静默漂移坑**：实测 `mp.weixin.qq.com/s/*` 单篇索引滞后且 `fetch_page_content` 会 `target_blocked`；**绝不要同时传 `site: "mp.weixin.qq.com"` 和 `published_after`**（会静默漂移返回 `news.qq.com` 结果）。
- **其他参数**：保持 `mode: "pro"`（`realtime` 仅快 ~0.6s 且质量略降）；`max_results` 默认 10，首轮未命中再放大到 20–30；`snippet_max_length`（180–10000）深搜首轮用 4000–6000，关键处被截断则改 `fetch_page_content` + `prompt`；反复被低质站污染用 `exclude_domains`。
- **`fetch_page_content` 注意点**：不传 `max_chars` 时默认 20,000 字符在所有 URL 间**均分**（单次最多 20 个 URL），**显式传入 `max_chars` 时为每页上限**；长页面优先用 `prompt`（≤ 2,000 字符）精取，但需要逐字原话或精确代码片段时谨慎使用；需最新实时页设 `max_age_hours: 0`（`-1` 仅读索引缓存）。

### Parallel（`parallel`）参数与用法

工具：`web_search`、`web_fetch`、`web_research`、`web_decisions`、`image_search`、`find_verticals`、`search_vertical`、`web_monitor_*`（参数为 **snake_case**；注册赠 $20 额度，`web_search` 与 `web_fetch` 的 `fast` 模式另有每日免费额度）。

- **`web_fetch`（公众号短链穿透 & 高反爬网页主力）**：
  - 必填 `urls`（最多 20 个，相关 URL 可合并一次调用）；可选 `objective`（≤ 200 字符）、`search_queries`、`allow_live_fetch`（默认 `true`，保证实时抓取）、`full_content`（默认 `false` 返回精简摘录；**读公众号全文或整篇长文时显式设 `full_content: true`**，注意该模式无字数上限，单次勿塞过多超长页面防超出上下文）。
  - `mode` 默认 `fast`；**仅在 `fast` 未抓到正文且页面确需点击/填表/翻页时才升 `advanced`**（更慢、更贵且不计入每日免费调用）。
  - **边界**：对**微信公众号短链（`mp.weixin.qq.com/s/xxxxx`）**实测 100% 实时穿透无验证码，对 **B 站 / 微博单页**亦可实时穿透（B 站常出实时热评）；**不要传公众号长链（`?__biz=...`，会遇微信验证码）、小红书单页（`安全限制 / 300011`）或抖音单页（登录墙/跳推荐流）**。
- **`web_search`**：必填 `objective` + `search_queries`（数组，建议 2–3 条，每条 3–6 词；支持 `site:裸域名`，**严禁在 `site:` 后带路径或使用双引号短语**）。适合多变体并发检索与常青内容互补；实测对 B 站/微博为 T+1，但对**抖音/公众号滞后约 1–2 周**、对**小红书滞后约 1.5 个月**，找国内最新动态不要单独依赖它。
- **特色工具**：`web_research` 适合单主题快速同步调研（直接返回带引用的结论，无需轮询）；`web_decisions` 仅在用户点名或要求概率/打分/选项裁决时调用；查生物医药/预印本/航班/本地商家/商品价格等结构化数据先 `find_verticals` 再 `search_vertical`；仅找图片 URL 用 `image_search`；持续跟踪网页更新用 `web_monitor_create`。

### Epochal（`epochal`）参数与用法

工具：`web_search`、`web_fetch`、`time_portal_search`、`time_portal_fetch`（参数为 **snake_case**；$10/月，约 $0.005/次）。

- **`web_search`**：`query` + `domains`（字符串数组，如 `["mp.weixin.qq.com"]`、`["bilibili.com"]`、`["douyin.com"]`）+ `num_results`（1–20，默认 10）。实测公众号、B 站、抖音均为 T+0~T+1 实时且自带长摘录（B 站/抖音含章节要点与部分评论）；**无 `published_after` 与 `objective` 参数**，有时间意图时采用与 Exa 相同的 4 档软锚定（在 `query` 中写明日期/年月，返回后逐条核对 `published` 字段）；搜中文站点尽量用中文词（实测 B 站用纯英文词易偏到 `/en/video/`）。
- **`web_fetch`**：单次 1 个 `url`，`max_characters` 1–100,000（默认 20,000）。适合几万字技术规范、论文、财报一次性完整抓取，也适合读取已索引的 B 站 BV 页（输出极干净的结构化 `Metadata` + `Description` + `Comments`）。
- **`time_portal_search` / `time_portal_fetch`**：必填 `as_of`（`YYYY-MM-DD` 或 RFC 3339），检索与读取该时点及之前的历史网页快照。
- **不要用于**：`x.com`（实测返回 `No results`）、公众号 `web_fetch`（触发微信验证码拦截）、微博 `web_fetch`（空内容）、小红书最新动态或评论（索引偏旧约 3 个月，无评论）。

### Exa（`exa`）参数与深读优化

工具：`web_search_exa`、`web_fetch_exa`、`agent_run`、`agent_run_status`（参数为 **camelCase**，别和 Keenable / Parallel / Epochal 混用）。

- **`web_search_exa`**：`query`（描述理想页面，找人/公司加 `category:people` / `category:company`）+ **`objective`（必填，≤ 4,096 字符）** + `numResults`（默认 10）。无硬性时间过滤参数，按时间意图分 4 档软锚定（**不要无脑加“最新”，相关性优先**）：
  1. **无明确时效要求（常青 / 最相关）**：`query` 和 `objective` **不加时间词**，避免挤掉高质量老内容；返回后顺手看 `Published`，明显过期（如旧版本 API）再补搜。
  2. **要“最新 / 最近几天”**：`query` 带具体年月或当天日期（以当前实际日期为准，如 `2026年12月` / `2026.12.25`），`objective` 写明优先近几天发布、排除更早的旧评测/旧教程。
  3. **要“某个时间点之后”**：`query` 带事件节点或起始年月，`objective` 写明「仅保留 `YYYY-MM-DD` 之后发布的内容，排除更早版本/文章」。
  4. **要“某个时间段内”**：`query` 带对应年月/事件期，`objective` 明确起止范围「仅限 `YYYY-MM` 至 `YYYY-MM` 期间」。
- **Exa 软约束二次核对**：第 2–4 档属语义偏向而非硬过滤，**必须逐条核对返回的 `Published` 日期**并剔除范围外结果；若首轮被超期内容占满，换更具体的事件词/版本号重搜或调大 `numResults`（15–20）。需要严格硬过滤时分流：通用网页/海外社交/微博 → Keenable（`published_after` / `published_before` / `query_time`）；知乎已收录站点 → `zhihu-global_search`（精确子域名 + Unix 秒级时间戳）；小红书/公众号严格按时间筛选 → Apify（`searchTime` / `publishedAfter` / `publishedBefore`，注意 Free 全局日限额）。
- **`web_fetch_exa`**：默认 `maxCharacters: 20000`，单次调用总正文上限 **40,000 bytes**（在多个 URL 间均分）。长页末尾若提示下一页 `offset`，注意**每次续读按新请求计费**，尽量少批、按需续读。
- **`agent_run`**：仅用于多步研究、批量富化或结构化表格输出。默认 `effort: "low"`；`auto` / `ultra` 默认上限较高（$5 / $20），`browse` 仅 `auto` / `ultra` 可用且默认关闭，必要时用 `budget.maxCostDollars` 封顶；查进度优先用 `agent_run_status`，勿重复启动新 run。
- **国内视频直链（抖音精选 / B 站常青互补）**：`site:douyin.com`（返回 `jingxuan.douyin.com/m/video/...`）与 `site:bilibili.com`（返回 `/video/BV...`），实测有效（非 Schema 显式声明参数），同样适用上面的 4 档时间意图规则；时效弱于 Epochal，优先用于常青评测互补。
- **不要用于**：`x.com`、`reddit.com`、`facebook.com`、`instagram.com`、`xiaohongshu.com`（退回镜像站、聚合站或个人主页）。

---

## 四、通用检索流程与纪律

### 先分流，不要一律深搜
- **稳定事实、训练知识已确定**：不搜。
- **版本号 / 报错 / 简单事实 / 单条动态**：浅搜（1 次检索，Keenable / Exa / Parallel 填好 `objective`，摘要/snippet 已直接给出完整明确答案时即可引用作答，不强制 `fetch` 原文和多轮迭代）。
- **选型 / 深层机制 / 长文细节 / 跨来源核验**：深搜四步，不跳步：
  1. 精准检索（Keenable / Exa / Parallel 填 `objective`，先想好要不要限定 `site` / `domains` / `host==` / 时间窗）。
  2. 读所有可能含答案的一手原文（官方文档、公告、原始 issue / changelog、完整笔记或文章），跳过聚合搬运站；常规长页用 Keenable `prompt` 精取，超长单页用 Epochal `web_fetch`，公众号短链与反爬页用 Parallel `web_fetch`。
  3. **收敛判定**：每轮有新信息就继续；连续 **2 轮**无新增信息就换角度（换原文措辞、加 `site` / 引号、改查 changelog / issue 或切换工具；**Apify 除外，不自动多轮扩搜**）。禁止用同一 query 原样重试。
  4. **停止条件**：找不到就明确说「没找到可靠来源」，说明查过哪些工具、角度与站点；**严禁用训练记忆补一段看似确定的结论**。

### 通用硬性要求
- **「搜到了 ≠ 读过了」**：深搜、选型对比、长文细节、破坏性变更及高风险结论严禁只凭搜索标题/摘要下判断，必须来自实际读到的正文。
- **可核验出处**：每条关键结论附真实读过的 URL（或平台来源标识）；微信搜狗临时 `src=11` 链接会过期，引用时同时标注「公众号名 + 标题 + 发布日期」；不编造出处。
- **高风险变更双源印证**：破坏性变更、版本兼容性尽量有第二处独立来源（如 changelog + issue）。
- **代码核对版本**：优先采用官方文档示例，不直接抄旧博客。
- **如实汇报异常**：空结果、限流、拦截、免费配额用尽都直接说明原因。

## 不适用场景
- 纯本地信息、代码库内问题，以及对话中已给出的内容，无需联网。
- 用户明确指定其他检索方式或工具时，遵从用户要求。
