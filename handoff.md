# Handoff

给下一轮 Claude 会话的交接备忘。每次会话结束前更新。

---

## 当前状态（2026-05-20）
- cal.com 主仓库已浅克隆到 `/Users/andy/Desktop/cal.diy/`（目录名沿用 cal.diy，未改）
- 项目协作骨架（plan/progress/decision/bug/handoff）已建好
- 上游 `CLAUDE.md` 改名为 `CLAUDE.upstream.md` 保留
- **还没跑过 `yarn install` 或本地启动**

## 下一轮该做什么
1. 先读 `CLAUDE.md`，再扫一眼 `CLAUDE.upstream.md` 了解 monorepo 结构
2. 看 `plan.md` 的 M1
3. 核实 LICENSE：根目录是 MIT，但 cal.com 历史是 Open Core，需要确认 `packages/` 下有没有 AGPL/EE 子模块
   - `find . -name "LICENSE*" -not -path "*/node_modules/*"` 看一遍
   - 看 README、CONTRIBUTING 是否提到 ee/enterprise 目录
4. 跑本地开发环境（参考 `CLAUDE.upstream.md` 或 README）

## 环境
- 路径：`/Users/andy/Desktop/cal.diy/`
- git origin：`https://github.com/calcom/cal.com.git`（depth=1 浅克隆）
- 当前不是手动 init 的 git 仓库——是 clone 来的，已带 .git
- 用户偏好：腾讯云内地部署、自用、不分发

## 注意事项
- **目录名是 cal.diy，但实际是 cal.com**——这个 mismatch 不影响功能，先放着，部署时再决定
- **AGPL/MIT 法律边界**：自用员工/官网访客场景两者都 OK；只有要把源码塞 nocoly 等对外产品才必须 MIT
- 国内会议集成是后续最大不确定性，见 `decision.md` 待决策区
- 全局规则：花钱动作（云资源、API 调用）执行前要用户确认
