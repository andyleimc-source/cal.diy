# Cal.diy 自部署 for 明道（Mingdao）

明道国内业务的预约调度系统。基于 cal.diy（原 cal.com 开源版，已 rebrand）自部署到国内服务器，替代 Calendly。

> **命名说明**：本地目录 `calcom`，GitHub 上游 `calcom/cal.diy`，历史上叫 cal.com。Cal.com Inc. 已把开源仓库改名为 cal.diy 并切换到 MIT；cal.com 域名是他们的闭源 SaaS。三个名字指同一个东西。

## 目标
- 替代 Calendly，给 mingdao 国内业务用
- 触点：明道官网嵌入预约组件、邮件签名/营销邮件中的预约链接
- 自用，不二次分发、不对外卖

## 关键约束
- **国内访问稳定**：部署到国内云（腾讯云/阿里云）
- **会议集成本土化**：cal.com 默认无腾讯会议/飞书/钉钉/企微，需评估接入或先用 Jitsi/Daily 替代
- **Google Calendar 同步不可靠**（国内访问），优先 Outlook 365 / CalDAV / 内置无外部日历模式
- **不分发源码**：AGPL/MIT 都不构成义务，自用范围内自由改

## 当前栈
- Next.js + tRPC + Prisma + PostgreSQL
- monorepo（apps/ packages/）
- 详见 [`CLAUDE.upstream.md`](./CLAUDE.upstream.md)（cal.com 官方维护的开发文档，包括 monorepo 结构、脚本、约定）

## 关键文件
- `plan.md` — 当前迭代计划
- `progress.md` — 进度流水
- `decision.md` — 架构/选型决策记录
- `bug.md` — 已知问题 & 修复
- `handoff.md` — 会话交接
- `CLAUDE.upstream.md` — cal.com 官方开发指引（别动）

## 文档维护规则（无需用户提醒，主动执行）
这些文件是多轮 Claude 会话共享记忆的载体。触发即更，改完直接 commit 不要问：
- **修完一个 bug** → `bug.md`：OPEN → FIXED，补现象/根因/修复/日期
- **完成 plan.md 勾选项 / 阶段性进展** → `progress.md`：追加一条
- **架构/选型/工具链决策** → `decision.md`：追加一条（决策 + Why + 备选 + 代价 + 日期）
- **新任务 / scope 变化** → `plan.md`
- **会话结束 / 用户说"交接" / 讨论下一轮该干啥** → 刷新 `handoff.md`
- **新 bug 未当场修** → `bug.md` OPEN 区追加

日期用环境 currentDate（当前 2026-05-20）。不累积，触发即更。

## 协作偏好（来自全局）
- 中文沟通，结论在前
- 花钱动作（云资源、API 调用）执行前确认
- 代码/文档改完直接 commit
- `cp` = commit+push；`cps` = commit+push+部署
