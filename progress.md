# Progress

按时间倒序记录。每条包含：日期、做了什么、结果、下一步。

---

## 2026-05-20
- 评估开源方案：先调研 cal.diy（社区 fork、MIT），最终决定换为 cal.com 主仓库（功能更全、社区更活跃，自用场景 AGPL 不构成约束）
- 克隆 cal.com 主仓库到 `/Users/andy/Desktop/cal.diy/`（目录名沿用，未改）
- 项目初始化 inpro：CLAUDE.md / plan.md / progress.md / decision.md / bug.md / handoff.md 写入
- 上游 `CLAUDE.md` 重命名为 `CLAUDE.upstream.md` 保留
- 下一步：核实根目录 LICENSE（显示 MIT，但 cal.com 历史是 Open Core 模型，需 grep packages/ 确认是否有 AGPL 子模块），然后本地跑起来
