# Decisions

记录重要的架构/选型决策。格式：决策 + Why + 备选方案 + 日期。

---

## 2026-05-20 · 用 calcom/cal.diy（即原 cal.com 开源仓库）
- **决策**：用 `github.com/calcom/cal.diy`（GitHub 上 `calcom/cal.com` 自动重定向到这里），fork 到 `andyleimc-source/cal.diy`
- **背景澄清**：原以为 cal.com（AGPL，Open Core）和 cal.diy（社区 MIT fork）是两个仓库。实际上 cal.com Inc. 已经把整个开源仓库重命名为 cal.diy 并切到 MIT，cal.com 域名只是他们的闭源 SaaS。GitHub URL 互相重定向。
- **Why**：没有别的选择——这就是当前 cal.com 开源代码的官方所在
- **License**：纯 MIT，对自用和潜在的"塞进 nocoly"场景都最宽松
- **代价**：无

---

## 2026-05-20 · 不自己用明道云搭预约系统
- **决策**：直接用 cal.com，不在明道云工作表上搭
- **Why**：日历同步（Google/Outlook iCal）、自动发会议链接、邮件提醒、嵌入官网 widget——这些 cal.com 开箱即用，明道云要自己接 workflow + 第三方 API，工作量远大于直接部署 cal.com
- **备选**：明道云表单 + workflow + 公开链接
- **代价**：多一个独立服务要维护（域名、Postgres、备份、升级）

---

## 待决策

### 国内会议集成方案
- 选项 A：先只用 Jitsi（cal.com 内置）—— 零开发但用户体验对国内用户陌生
- 选项 B：接腾讯会议 API —— 体验最好，需 TS 开发量（参考 cal.com app 插件机制）
- 选项 C：飞书会议 —— 取决于明道是否飞书重度用户
- **触发条件**：M1 跑通后做决策

### 部署目标
- 腾讯云内地 vs 硅谷 vs 阿里云
- **倾向**：腾讯云内地（已有账号、用户在国内）
