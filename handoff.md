# Handoff

给下一轮 Claude 会话的交接备忘。每次会话结束前更新。

---

## 当前状态（2026-05-20）
- 本地环境**已跑通**：http://localhost:3000 响应 307（redirect 到 onboarding）
- 工作分支 `mingdao-deploy`
- Postgres：brew postgresql@16，`brew services` 托管，库 `calendso`，连接串 `postgresql://postgres@localhost:5432/calendso`
- `.env` 已配置（NEXTAUTH_SECRET / CALENDSO_ENCRYPTION_KEY 已生成）
- Dev server 当前还在后台跑（task ID `bmuhmyaxc`），新会话开始时先 `lsof -i :3000` 检查是否还在；不在就 `yarn dev`

## 下一轮该做什么
1. **接着体验主流程**（onboarding 已走到「启用应用」第 2/2 步，已建议全关直接完成）：
   - 完成进主界面 → 建一个 event type → 自己预约自己 → 看邮件（dev 邮件大概率不发，看控制台日志）
2. 体验完后启动 **M2**：
   - 接腾讯会议 API 评估 vs Jitsi 自部署 vs 飞书会议（见 `decision.md` 待决策）
   - Outlook 365 / CalDAV 集成测试（Google Calendar 国内不可靠）
3. 品牌替换（M2 后期）

## 关于「启用应用」步骤的判断（2026-05-20）
- 这步是管理员决定 App Store 里露出哪些 app 给最终用户
- 本地评估阶段：**全关，直接完成**。没填 API key 开了也连不上；国内不可用的（GA、Google Calendar、Stripe）开了反而误导
- 真上线时按 M2 决策开：会议（Jitsi 或自接的腾讯会议）、日历（Outlook / CalDAV）、其他先不开

## 环境
- 路径：`/Users/andy/Desktop/calcom/`
- Node 25（Homebrew）+ corepack（手动装的）+ yarn 4.12.0
- Postgres 16（brew services start postgresql@16）
- origin：`git@github.com:andyleimc-source/cal.diy.git`
- upstream：`https://github.com/calcom/cal.com.git`
- 分支：`mingdao-deploy`

## 已知小坑
- Node 25 移除了 corepack，新机器要 `npm i -g corepack --force` 再 `corepack enable`
- `yarn workspace @calcom/prisma db-migrate` 时 zod-prisma generator 会报 `options.recursive` 警告（Node 25 fs.rm 行为变化），不影响 Prisma Client 生成
- `.env.example` 默认 Postgres 端口是 5450，brew 默认 5432，已在 `.env` 改过

## 注意事项
- LICENSE 是 MIT（已确认），自用范围无义务
- 国内会议集成是最大不确定性，见 `decision.md`
- 花钱动作（云资源、API 调用）执行前确认
- push 时推 origin（fork），不要推 upstream
