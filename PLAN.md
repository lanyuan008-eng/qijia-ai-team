# Work Plan

## Current state
- First assigned task: GitHub Issue #1 — 优化 qijiastone.com 谷歌搜索与 AI 搜索排名
  - https://github.com/lanyuan008-eng/qijia-ai-team/issues/1
- Phase 1 read-only audit completed 2026-12-02. Results were reported in chat only; no live-site or GitHub changes were made in that phase.
- Audit corrections (Chen, direct raw-HTML check, 2026-12-02):
  - Homepage has a unique H1: "Granite supply and fabrication."
  - Homepage title, meta description and self-referential canonical exist; /zh also has Chinese title/description and self canonical.
  - Homepage has 4 JSON-LD scripts: FAQPage, LocalBusiness, Organization, WebSite.
  - robots.txt and sitemap.xml both return 200; sitemap contains EN/ZH hreflang.
  - All 21 homepage images have alt text, but Popular/Illustrative alts are too generic.
  - Rule going forward: distinguish "exists but quality needs optimization" from "missing/unverified". Do not assert a technical item is missing only because text extraction did not show it.
  - Duplicate FAQ ranking impact is to-be-assessed, not asserted as necessarily diluting weight.
- This repository is collaboration scaffolding only (README, AGENTS.md, PLAN.md). It does not contain qijiastone.com website source code.
- 2026-12-04: planner/reviewer changed from Codex to Gemini CLI at Chen's instruction (PR #4, merged 5b508dd2). Codex is no longer used in this workflow.
- 2026-12-04 (same day, correction): planner/reviewer changed again from Gemini CLI to Antigravity at Chen's instruction. Reason: Google ended Gemini CLI free individual access on 2026-06-18; Gemini CLI now serves enterprise Code Assist / paid API users only, while Antigravity (Individual $0, weekly quota) is the free route for a personal Google account. See WORKFLOW.md and antigravity-workspace/README.md. Do not use the Gemini CLI instructions from PR #4.

## Roles (per AGENTS.md)
- Antigravity: scope requests, write acceptance checks, review changes, report results. Planning + final review only, to save quota.
- WorkBuddy: implement assigned tasks on a branch and open a pull request. Do not push directly to `main`.
- Muse: monitor task status and provide a first-pass review when GitHub access is available and authorized. Do not merge or deploy.
- Human (Chen): final acceptance, merge and release decisions. Only Chen decides whether to deploy/publish.

## Task: Issue #1 — first run

### Goal
Improve qijiastone.com's visibility in Google search and AI search (ChatGPT, Perplexity, Gemini, etc.), measured by verifiable technical and content fixes, not by a guaranteed ranking.

### Non-goals
- No guaranteed ranking: no promise of "top 3 pages", AI citation, traffic or enquiry growth.
- No live-site edits from this repository until website source access is confirmed.
- No credentials, customer data, or private files in this public repository.
- No merge, deploy, publish, spend, or third-party contact without an explicit request from Chen.

### Acceptance checks
- [ ] P0 company confirmation sheet completed: every number and photo in About/FAQ is confirmed or changed to "per quotation".
- [ ] Editorial-notice removal is per-page and traceable: a page loses its "pending formal confirmation" notice only after its facts/photos are confirmed.
- [ ] FAQ vs guide conflict resolved: MOQ/lead-time wording is consistent, and FAQPage (if used) appears only on the canonical FAQ page.
- [ ] P1 quality checks completed by raw HTML (not text extraction): H1 uniqueness per page, meta description uniqueness/length, canonical self-reference per page, JSON-LD validity (FAQPage matches visible FAQ; LocalBusiness address/phone/hours match footer).
- [ ] Alt-text quality fixed: no "Popular" / "Illustrative ..." generic alts remain on homepage; every image has a specific alt or an empty alt for decoration.
- [ ] Sitemap/robots verified by raw XML/HTTP: both return 200, sitemap hreflang is present, lastmod matches actual updates.
- [ ] Search Console connected and baseline recorded: index coverage for the ~36 sitemap URLs, no invented GSC/GA4 data.
- [ ] No ranking claim is recorded as completed unless GSC/AI-check evidence supports it.

### Owner
- Planner/reviewer: Antigravity (Antigravity CLI, `agy`)
- Executor: WorkBuddy (when assigned; needs website source access for live-site fixes)
- Monitor/first-pass review: Muse
- Approver: Chen

### Relevant files / areas
- qijiastone.com: /, /products, /capabilities, /projects, /about, /contact, /privacy, /products/*, /materials/g603-sesame-white, /materials/g654-sesame-black, /materials/g664-luoyuan-red, /materials/g682-yellow-rust, /guides/*, /zh and /zh/*, /robots.txt, /sitemap.xml
- This repo: tasks/issue-1-plan.md (detailed checklist)

### Time / usage limit
- Antigravity use is limited to planning + final review. Execution work goes to WorkBuddy / cheaper models where possible.
- Antigravity Individual is $0 with a weekly quota (free tier, refreshed weekly; default model Gemini 4 Hydrogen). Higher limits come with Google AI Pro / Ultra. If the free quota is hit repeatedly, stop and report to Chen instead of switching to a paid plan or API key on your own.
- Stop and report if the task, acceptance criteria, or required access is unclear.

## Execution
1. Phase 0 — Company confirmation (P0): Chen confirms numbers, photos, factory capability. No content is treated as verified before this.
2. Phase 1 — Technical quality check (P1, raw HTML only): H1, title/meta/canonical, JSON-LD, hreflang, sitemap/robots, alt text.
3. Phase 2 — Content fixes (P1/P2): FAQ deduplication decision, material pages (only 4 of 20 have detail pages), internal links to /materials/*, naming consistency (G636, G682, Bala White), finishes 7 vs 16.
4. Phase 3 — Monitoring: GSC baseline, weekly ranking/AI-mention notes, monthly review. Record evidence, not promises.
5. Antigravity reviews the diff and evidence; Muse gives a first-pass review; Chen approves any merge or release.

## Completion
Close the task only after every acceptance check above has evidence. Record unresolved issues and follow-up work in the issue. Do not close on a ranking promise.
