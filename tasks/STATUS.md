# 当前状态 — 配置完成，Issue #1 待开始 Phase 0

更新时间：2026-12-04
状态：CONFIGURED — 流程已配好，等 Chen 说“开始 Issue #1 Phase 0”再开始任务。

## Issue #1
- Issue：https://github.com/lanyuan008-eng/qijia-ai-team/issues/1
- 标题：优化 qijiastone.com 谷歌搜索与 AI 搜索排名
- 状态：READY — 配置已完成，待 Chen 确认开始 Phase 0（P0 公司确认）；在此之前不开始网站优化执行。
- 已完成：Phase 1 只读审计（聊天里），PLAN.md 已合并（PR #2）；流程 PR #3 已合并（4e20962f）；PR #4 已合并（5b508dd2，Codex -> Gemini CLI）；PR #5 已合并（08d2b980，Gemini CLI -> Antigravity）；PR #6 已合并（a0a7553f，Antigravity 和 WorkBuddy 已验证）。
- 2026-12-04 变更：规划/终审从 Codex 改成 Gemini CLI（PR #4），同一天再从 Gemini CLI 改成 Antigravity（Chen 决定）。原因：Gemini CLI 个人免费接入已于 2026-06-18 停止，个人账号的免费路在 Antigravity。PR #4 里的 Gemini CLI 免费额度已过时，不要再按它装。
- 2026-12-04 验证：Antigravity、WorkBuddy、Search Console 全部已验证（见配置清单），网站 ZIP 也已解压。配置清单已全部完成。
- 下一步：Chen 在聊天里说“开始 Issue #1 Phase 0”，再开始 P0 公司确认；收录基线等 1-2 天数据出来后由 Sunny 按 prep pack 第 1 部分填写。

## 配置清单（抄自 WORKFLOW.md 步骤 0）
- [x] GitHub 仓库已建：lanyuan008-eng/qijia-ai-team
- [x] AGENTS.md / PLAN.md 已有，Issue #1 已分配
- [x] Muse（Sunny）已接 GitHub
- [x] Antigravity：已验证 2026-12-04 — 桌面 App 已登录（Google 账号，陈佳时），Antigravity 显示 “Select project, current: antigravity-workspace”，即已打开 Downloads/qijia-ai-team-main/antigravity-workspace
  - 注意：`agy` CLI 在 Mac 的 PATH 里还没找到，`node` 也没找到；目前用桌面 App 做规划和终审已够，CLI 不是必须马上装。想装时再跑：`curl -fsSL https://antigravity.google/cli/install.sh | bash`，装完跑 `agy --version` 验证
  - 个人版 Individual $0，每周额度刷新，默认 Gemini 4 Hydrogen
- [x] WorkBuddy：已验证 2026-12-04 — 已登录（陈佳时），WorkBuddy 19:27 在新任务里用 GitHub 连接器列出 2 个可访问公开仓库：lanyuan008-eng/qijia-ai-team（main，1 个未关闭 issue）和 lanyuan008-eng/qijiastone-website（main，0 个未关闭 issue），均非 fork、未归档、无告警；19:40 添加上下文工作区，已通读 qijia-ai-team 仓库（antigravity-workspace + README/WORKFLOW/AGENTS/PLAN/tasks），并正确复述三 Agent 流程与分支规则
  - 执行模型：当前是 Kimi-K3，不是视频里的 DeepSeek V4.1 Flash；能用，如需更便宜可再换
  - GitHub 连接器：已接通，见上；本地 workbuddy-workspace 在 Downloads/qijia-ai-team-main/workbuddy-workspace
- [x] 网站源码：已确认 — https://github.com/lanyuan008-eng/qijiastone-website
  - Muse 已验证可以读取该仓库（2026-12-02）。
  - 结构：site/ 是英文主站源码（Netlify 部署源，纯静态 HTML/CSS/JS + 图片）；cn-build/ 由 cn_transform.py 从 site/ 生成，勿手改；seo_build.py 生成 FAQ、结构化数据、llms.txt、robots.txt；deploy_prod.py 是 Netlify 增量部署；verify.py 是站点校验。
  - 两个域名：qijiastone.com（海外 Netlify，英文，WhatsApp）和 qijiastone.cn（国内阿里云 ECS，中文，微信 + ICP 闽ICP备2026044801号-1）。
  - 注意：图片总量约 600MB，克隆要完整拉取；服务器 IP、SSH 凭据不在仓库里。
  - 2026-12-04 备注：网站 ZIP（1.25GB）已下载到 Mac 的 Downloads，Chen 于 20:08 确认已解压完成（文件夹时间戳是 GitHub 压缩包的条目时间，不是解压时间，不能用来判断是否解压）。
- [x] Search Console：已验证 2026-12-04 — qijiastone.com 所有权验证通过，sitemap 已提交 https://qijiastone.com/sitemap.xml
  - 验证过程：阿里云 DNS 里原有一条旧的 google-site-verification TXT，Search Console 20:26 验证失败（找不到它要的令牌）；Chen 提供了 Search Console 当前的令牌，20:29 在阿里云更新了 TXT 记录，公开 DNS 随即返回新旧两条 TXT，20:30 验证通过。
  - 待办（1-2 天后）：等 Search Console 出数据，Chen 发已收录数 / 截图，Sunny 按 prep pack 第 1 部分记下 36 个 sitemap URL 的收录基线。

## 说明
网站代码在 qijiastone-website，不在 qijia-ai-team。WorkBuddy 要改线上网站，必须在 qijiastone-website 里开分支 + PR，不要直接改 qijia-ai-team 里的计划文件来冒充网站改动。
Antigravity 没有 Codex 的云端 GitHub 集成，规划和终审结果必须写进 GitHub 文件再提交，Muse 才能在 GitHub 上读到。
