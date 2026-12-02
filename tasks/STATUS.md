# 当前状态 — 配置中，Issue #1 暂停执行

更新时间：2026-12-02
状态：CONFIGURING — 先配好流程，再开始任务。

## Issue #1
- Issue：https://github.com/lanyuan008-eng/qijia-ai-team/issues/1
- 标题：优化 qijiastone.com 谷歌搜索与 AI 搜索排名
- 状态：PAUSED — 配置完成前，不开始网站优化执行。
- 已完成：Phase 1 只读审计（聊天里），PLAN.md 已合并（PR #2）。
- 下一步：合并本流程 PR 后，Chen 完成 WORKFLOW.md “步骤 0” 的手动配置清单，然后在聊天里说“开始 Issue #1 Phase 0”，再开始 P0 公司确认。

## 配置清单（抄自 WORKFLOW.md 步骤 0）
- [x] GitHub 仓库已建：lanyuan008-eng/qijia-ai-team
- [x] AGENTS.md / PLAN.md 已有，Issue #1 已分配
- [x] Muse（Sunny）已接 GitHub
- [ ] Codex：Chen 在 Codex 里登录 Pro 账号，绑定 codex-workspace
- [ ] WorkBuddy：Chen 在 WorkBuddy 里登录，签到领积分，执行模型选便宜模型，绑定 workbuddy-workspace
- [x] 网站源码：已确认 — https://github.com/lanyuan008-eng/qijiastone-website
  - Muse 已验证可以读取该仓库（2026-12-02）。
  - 结构：site/ 是英文主站源码（Netlify 部署源，纯静态 HTML/CSS/JS + 图片）；cn-build/ 由 cn_transform.py 从 site/ 生成，勿手改；seo_build.py 生成 FAQ、结构化数据、llms.txt、robots.txt；deploy_prod.py 是 Netlify 增量部署；verify.py 是站点校验。
  - 两个域名：qijiastone.com（海外 Netlify，英文，WhatsApp）和 qijiastone.cn（国内阿里云 ECS，中文，微信 + ICP 闽ICP备2026044801号-1）。
  - 注意：图片总量约 600MB，克隆要完整拉取；服务器 IP、SSH 凭据不在仓库里。
- [ ] Search Console：接好，记下收录基线

## 说明
网站代码在 qijiastone-website，不在 qijia-ai-team。WorkBuddy 要改线上网站，必须在 qijiastone-website 里开分支 + PR，不要直接改 qijia-ai-team 里的计划文件来冒充网站改动。
