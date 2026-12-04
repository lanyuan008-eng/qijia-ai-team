# 三 Agent 工作流 — Antigravity / WorkBuddy / Muse

来源：抖音【旗哥AI超级个体】2026-11-28 视频“让AI控制AI”，4分15秒。
https://www.douyin.com/video/7713185071917714751

2026-12-04 变更（两次）：
1. 视频里用 Codex 做规划 + 终审，Chen 决定改成 Gemini CLI（PR #4，已合并 5b508dd2）。Codex 不再用于本流程。
2. 同一天再改：Gemini CLI 改成 Antigravity（本次 PR）。原因：Google 在 2026-06-18 停止了 Gemini CLI 的个人免费接入，Gemini CLI 现在只留给企业 Code Assist / 付费 API 用户；个人 Google 账号的免费路在 Antigravity 这边（Individual $0，每周额度）。PR #4 里的 Gemini CLI 免费额度（60 次/分钟、每天 1,000 次）已过时，不要再按它装。

分工不变，只是规划/终审这个角色换了工具。

原则：人是总指挥，GitHub 是唯一交接中枢。
Antigravity 只做规划 + 终审，WorkBuddy 只做执行，Muse 只做监工 + 一审。
任何一步都不要让一个 AI 自己审自己。

## 分工

| 角色 | 只做什么 | 不做什么 |
|---|---|---|
| Antigravity（项目经理） | 写任务大纲 PLAN、写验收标准、终审 PR 的 diff 和证据 | 不做执行、不直接改网站、不合并 |
| WorkBuddy（执行） | 按 PLAN 在分支上做改动、开 PR、写验证记录 | 不直接推 main、不部署、不花钱 |
| Muse（监工） | 读 PLAN、给 WorkBuddy 下指令、任务进行中每 10 分钟巡检一次、做第一轮交叉审查、向 Chen 汇报进度和 blocker | 不合并、不部署、不替 WorkBuddy 做执行 |
| Chen（总指挥） | 下指令、做验收、决定是否合并 / 上线 | — |

## 流程图

```
Chen 下指令
  → Antigravity 出 PLAN（PLAN.md / tasks/<任务>-plan.md，提交到 GitHub）
  → Muse 读 PLAN，给 WorkBuddy 派活
  → WorkBuddy 在分支上执行，开 PR
  → Muse 一审（每 10 分钟巡检，见下）
  → Antigravity 二审（对抗式交叉审查）
  → Chen 验收，决定合并 / 上线
  → 不合格 → 打回 WorkBuddy，重新走一轮
```

## 步骤 0 — 先配置，再开始任务（当前阶段）

Issue #1 的网站优化执行先暂停，等配置完成后再开始。
配置清单，全部打勾后才算配置完成：

- [x] GitHub 仓库已建：lanyuan008-eng/qijia-ai-team
- [x] AGENTS.md / PLAN.md 已有，Issue #1 已分配（PR #2 已合并）
- [x] Muse（Sunny）已接 GitHub，可以读 Issue/PR、开分支和 PR
- [ ] Antigravity：Chen 在本地装 Antigravity CLI（`agy`），用 Google 账号登录，绑定 antigravity-workspace 文件夹到本仓库。个人版 Individual $0，每周额度刷新，默认 Gemini 4 Hydrogen；Pro / Ultra 提额度。只装 CLI 就够做规划和终审，不用非装桌面 App
- [ ] WorkBuddy：Chen 在 WorkBuddy 里登录，签到领积分，执行模型选便宜模型（视频里用 DeepSeek V4.1 Flash），绑定 workbuddy-workspace 文件夹到本仓库；再按 WorkBuddy 连接器步骤接 GitHub，GitHub App 里至少选上 qijia-ai-team 和 qijiastone-website
- [x] 网站源码：已确认 — https://github.com/lanyuan008-eng/qijiastone-website
- [ ] Search Console：接好，记下收录基线（Issue #1 需要，没有基线不开始排名复盘）

注意：Muse 无法替 Chen 创建 Antigravity / WorkBuddy 账号，也无法替 Chen 登录。这两项必须 Chen 在各自工具里手动完成，完成后在 tasks/STATUS.md 里打勾。

Antigravity 和 Gemini CLI / Codex 的区别，事先说清楚：
- Antigravity 是 agent-first 平台：桌面 App（Agent Manager，可并行管多个 agent、看计划和 diff）+ 终端 Antigravity CLI（`agy`，Go 写的，更快，支持异步子 agent）+ SDK / IDE 扩展。Gemini CLI 只是单个终端 agent，同步跑。
- 对本流程，只用 Antigravity CLI 就够了，不用把整个桌面 IDE 也装上。想可视化看多 agent 时再装桌面 App。
- Antigravity 和 Gemini CLI 一样，没有 Codex 的云端 GitHub 集成，只在本地文件夹里工作，GitHub 的拉取、提交、推分支、开 PR 要靠本地 git 命令完成。
- 所以 Antigravity 的规划和终审结果，必须写进 GitHub 文件（PLAN.md / tasks/<任务>-plan.md / 审查记录）再提交，Muse 才能在 GitHub 上读到并监督。不要只留在本地聊天记录里。

## 步骤 1 — Antigravity 规划

1. Antigravity 只读 Issue + 相关文件，写任务大纲。
2. 输出必须包括：目标、非目标、验收标准、负责人、相关文件、时间 / 额度上限。
3. 写到 tasks/<任务>-plan.md，提交到 GitHub，通知 Muse。
4. 规划不写实现细节的每一行代码，只写“做什么、做到什么算过、怎么验证”。

## 步骤 2 — Muse 派活 + 巡检

1. Muse 读 PLAN，按验收标准把任务拆成一次只做一件事的小任务，交给 WorkBuddy。
2. 任务进行中，Muse 每 10 分钟巡检一次：PR 有没有更新、CI / 冲突有没有、WorkBuddy 有没有卡住、证据齐不齐。
3. 巡检只记录事实，不替 WorkBuddy 改代码。发现 blocker，立刻汇报给 Chen，不要自己绕过去。

## 步骤 3 — WorkBuddy 执行

1. 从 main 拉一个新分支，分支名：`work/<任务>-<简短描述>`。
2. 一次只做一个已分配的小任务，做完就开 PR，PR 里写：改了什么、怎么验证的、验收标准哪几条过了。
3. 执行模型优先用便宜模型；Antigravity 的免费额度只留给规划和终审。
4. WorkBuddy 可并行多个窗口，但同一任务不要两个人 / 两个窗口同时改同一文件。
5. 不直接推 main，不部署，不花钱，不联系第三方。

## 步骤 4 — 两轮交叉审查

因为 AI 幻觉都很大，自己审自己会放水，所以必须交叉审：

- 一审（Muse）：对照 PLAN 的验收标准逐条核对，检查证据是否真实、范围有没有超、文件里有没有凭证 / 客户数据 / 编造的数据。
- 二审（Antigravity）：看 diff + 证据，做对抗式审查，重点看逻辑、边界和回滚办法。
- 合格 → 交给 Chen；不合格 → 打回 WorkBuddy，写清楚哪条验收没过、要补什么证据。

## 步骤 5 — 人验收上线

只有 Chen 能决定合并 / 上线。合并后，任务只有在验收标准全部有证据时才能关闭。
记录未解决的问题和后续工作到 Issue 里，不要靠“感觉完成了”关任务。

## 额度省钱规则

- Antigravity Individual $0，每周额度刷新，默认 Gemini 4 Hydrogen。规划 + 终审的用量很小，一般够用；撞上限就等恢复，不要自己切到付费订阅或 API Key。
- 执行用便宜模型，任务指令写准，只给相关文件，不塞无关背景。
- 不要为了赶进度去买额度或开付费订阅，先向 Chen 汇报，由 Chen 决定。

## 禁止事项

- 不把凭证、客户数据、私有文件放进这个公开仓库。
- 不编造 Search Console / GA4 数据，没有权限就写“缺数据”。
- 不把“文本抓取没显示”当成“技术项不存在”。H1、title、meta、canonical、JSON-LD、sitemap、alt 这类项，必须看原始 HTML / 原始 XML 才能下结论。
- 不保证排名、AI 引用、流量或询盘增长。
