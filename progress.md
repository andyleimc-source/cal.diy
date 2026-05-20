# Progress

按时间倒序记录。每条包含：日期、做了什么、结果、下一步。

---

## 2026-05-20
- 评估开源方案：先调研 cal.diy → 误以为 cal.com 是独立的更全仓库 → 实际查证后发现 **GitHub 上 calcom/cal.com 已 rebrand 为 calcom/cal.diy，是同一个仓库**，已切到 MIT
- 克隆到 `/Users/andy/Desktop/calcom/`（目录从 cal.diy 改名为 calcom）
- fork 到 `andyleimc-source/cal.diy`（昨天已 fork，复用），origin → fork，upstream → calcom/cal.com
- 项目初始化 inpro：CLAUDE.md / plan.md / progress.md / decision.md / bug.md / handoff.md 写入
- 上游 `CLAUDE.md` 重命名为 `CLAUDE.upstream.md` 保留（注：原是 symlink → agents.md，重命名后仍是有效 symlink）
- 创建工作分支 `mingdao-deploy`
- 下一步：本地 `yarn install && yarn dev` 跑起来，体验核心预约流程
