# AI Team Workflow

## Roles
- Antigravity: scope requests, write acceptance checks, review changes, and report results.
- WorkBuddy: implement assigned tasks on a branch and open a pull request. Do not push directly to `main`.
- Muse: when GitHub access is available and authorized, monitor task status and provide a first-pass review. Do not merge or change code.

## Handoff
1. Record each task's goal, non-goals, acceptance checks, and owner in a GitHub issue or the project board.
2. The executor works on one assigned task and opens a pull request with a summary and verification notes.
3. The monitor flags progress and blockers; its review is advisory.
4. Antigravity reviews the diff and evidence. A human decides whether to merge or release.

## Safety
- Work only in this repository and within the task's stated scope.
- Do not put credentials, customer data, or private files in this public repository.
- Do not merge, deploy, publish, spend money, or contact third parties without an explicit request.
- If the task, acceptance criteria, or required access is unclear, stop and report the missing detail.
