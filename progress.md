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
- **本地环境跑通**：
  - Node 25 不带 corepack → `npm i -g corepack --force` → `corepack prepare yarn@4.12.0 --activate`
  - Postgres 走 brew（`brew install postgresql@16` + `brew services start`），创建 `postgres` 角色和 `calendso` 库；端口 5432（.env 默认 5450 已改）
  - `.env` 由 `.env.example` 复制，填入 NEXTAUTH_SECRET / CALENDSO_ENCRYPTION_KEY
  - `yarn install` 2min13s；`yarn workspace @calcom/prisma db-migrate` 一次过（zod-prisma generator 在 Node 25 报 `options.recursive` 警告，不影响 Prisma Client 生成）
  - `yarn dev` 起 Next.js 16.2.3 Turbopack，http://localhost:3000 响应 307
- 下一步：浏览器走一遍 onboarding + 创建 event type + 预约流程；之后启动 M2 国内会议集成调研
- 浏览器打开 onboarding，走到第 2/2 步「启用应用」时停住——这步是管理员决定 App Store 露出，本地评估阶段建议全关直接完成（详见 handoff.md）。本轮到此结束
