# Handoff

给下一轮 Claude 会话的交接备忘。每次会话结束前更新。

---

## 当前状态（2026-05-20）
- cal.diy（原 cal.com 开源仓库 rebrand 而来）已浅克隆到 `/Users/andy/Desktop/calcom/`
- 工作分支 `mingdao-deploy`，已 commit 协作骨架文件
- git remote：origin → `andyleimc-source/cal.diy`（fork），upstream → `calcom/cal.com`（自动跳 cal.diy）
- 上游 `CLAUDE.md` symlink → `agents.md`，已改名为 `CLAUDE.upstream.md`（仍是有效 symlink）
- **还没跑过 `yarn install` 或本地启动**

## 下一轮该做什么
1. 先读 `CLAUDE.md`，再扫一眼 `CLAUDE.upstream.md`（实际是 agents.md）了解 monorepo 结构
2. 看 `plan.md` 的 M1
3. 跑本地开发环境
   - 需要 PostgreSQL（本地装或 docker）
   - `yarn install` → `yarn dx` 或 `yarn dev`
4. 体验核心预约流程，再决策国内会议集成方案（见 decision.md 待决策区）

## 环境
- 路径：`/Users/andy/Desktop/calcom/`
- origin：`git@github.com:andyleimc-source/cal.diy.git`
- upstream：`https://github.com/calcom/cal.com.git`
- 分支：`mingdao-deploy`（main 是 upstream 同步用）
- 用户偏好：腾讯云内地部署、自用、不分发

## 注意事项
- **LICENSE 是 MIT**——对自用和潜在塞进 nocoly 都最宽松
- 国内会议集成是最大不确定性，见 `decision.md` 待决策区
- 全局规则：花钱动作（云资源、API 调用）执行前要用户确认
- push 时注意推到 origin（你的 fork），不要推 upstream
