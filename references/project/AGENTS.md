# 本目录规范接入（2026-10-26）
## Figma 连续断连恢复入口（2026-10-29）
遇到 `figma.use_figma` 的 `Transport closed` 时，先读 `.codex-qa/figma-transport-20261029/README.md` 和 `result.json`，按当前证据恢复，不盲目重放旧写入。该入口是持久化诊断与安全恢复协议，不代表底层通道已修复；不覆盖本文件的权限、唯一写者和验收规则。

本目录使用同一 OP Web 设计体系；不因规范同步而宣称本地业务代码或 Figma 已全部整改。
先读 E:/work/AGENTS.md、E:/work/DESIGN_SYSTEM.md，再读本文件及本目录 DESIGN_SYSTEM.md。
## 最新直接人类任务
先由既有对应任务修复目标 Figma 三个 OPH Page 的左侧导航布局，同时盘查全 file 表单，契合源 OP 系统 Web 的表头下拉图标、内容 Auto Layout 与表单结构，不保留额外“高级筛选”等入口。
详细合同：.design-system/op-web/contracts/contract-v11-human-oph-sidebar-web-forms-20261026.md。结果在对应既有任务发布，不在全局协调聊天输出具体结果。
## 优先级与保护
- 最新人类 v11 范围 + v10 字级 + v9 底卡/滚动结构优先于历史旧例外。Web 标签/辅助/空提示12px，业务正文/实际输入与选择值/导航/主操作>=16px。
- 全局顶栏无搜索，内容查询保留；侧栏 Brand / 独立滚动 Nav FILL / 底部固定身份卡，保实际身份与组织，不伪医生。
- 原项目 canonical 证据仍在 E:/work/慢病共管系统-OPG、OPH、OPD；本地 .design-system/op-web 是带 SHA 的规范/接口快照。旧接口14px等必须明确做新消费者适配，不视为新 v10 全族通过。
- 保原根ID/原文/数据/属性/图标/状态/完整原型及旧画板；不 resetOverrides，不复制伪造患者或成功结果。
- 只同步规范，不授权修改 HTML；需修改本地业务代码仍以该任务直接请求为准。共享主件/变量/样式原 DS 唯一写者，当前 Page 原唯一写者不变。
- 旧 OPG6396/社区copyP2失败分支与权限边界保留；不自动重放/换模型/网络或服务。
- 复用 opa-admin-frontend；复杂长任务 acceleration-pack。每次 use_figma 前读取 figma-use；组合视图 generate-design，组件样式 generate-library。
- 字体/布局改动须实际宽窄/长文/全深裁切与当前独立QA；仅已同步文件、脚本prepared或写成功不计交付。
