# Plan

## 当前目标
跑通 cal.com 本地开发环境 → 评估国内部署可行性 → 决策会议集成方案 → 生产部署。

## 里程碑

### M1 — 本地跑通 & 上游评估
- [ ] 阅读 `CLAUDE.upstream.md` 理清 monorepo 结构和启动脚本
- [ ] 准确确认 LICENSE 状况（根目录 LICENSE 是 MIT，但 cal.com 历史是 AGPL/Open Core，需查清现状）
- [ ] 本地 `yarn dev` 跑起来（Postgres + Next.js）
- [ ] 体验核心流程：创建 event type、预约、邮件通知

### M2 — 国内化关键改造评估
- [ ] 日历集成：测试 Outlook 365 / CalDAV / 仅本地三种模式
- [ ] 会议集成方案决策（见 decision.md 待写）：
  - 选项 A：先只用 Jitsi（cal.com 内置，自部署免费）
  - 选项 B：接腾讯会议 API（需要开发工作量评估）
  - 选项 C：飞书会议（需要明道是否已是飞书用户判断）
- [ ] 邮件 SMTP：用明道现有邮件服务还是新申请
- [ ] 品牌替换：logo、主色、域名

### M3 — 部署
- [ ] 选云：腾讯云 vs 阿里云（已有腾讯云内地账号，倾向腾讯云）
- [ ] 域名 + ICP 备案（如果用 mingdao 子域名应已备案）
- [ ] Docker Compose vs 直部署评估
- [ ] HTTPS / 反代 / 备份策略
- [ ] 生产上线

### M4 — 触点接入
- [ ] 官网嵌入 `<Cal>` 组件 / 跳转链接
- [ ] 邮件签名预约链接
- [ ] 营销邮件 CTA 替换

## 暂不做
- 团队功能 / round-robin（先单人预约跑通）
- SSO / SAML（自用规模不需要）
- 二次开发分发（不打算把源码塞进 nocoly 或其他对外产品）
- 自己写明道云表单实现预约（评估过，集成成本高于直接用 cal.com）
