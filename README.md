# NichePilot

AI 跨境选品工作台公开分发仓库与版本更新清单（Windows 11 x64）。

## 最新版本：v2.0.0（2026-12-29 · SHA-256 已签名安装包）

- **安装包下载**：[GitHub Releases · v2.0.0](https://github.com/CnzOOOo/nichepilots/releases/tag/v2.0.0)
  - 推荐个人安装（NSIS）：`NichePilot_2.0.0_x64-setup.exe`（`13.78 MiB`）
    - SHA-256：`5cf111298094c07b47a3ead716238bd976f081ce21b647d2e6d3df20e2d86d95`
  - 企业批量部署（MSI）：`NichePilot_2.0.0_x64_en-US.msi`（`15.43 MiB`）
    - SHA-256：`4311af419533c0212c4da5b7d461e03b82c210792940bdac4`

### v2.0.0 主要升级

- **轻量原生桌面端（~13.78 MiB）**：基于 Tauri 2 + Rust 原生壳，内置冻结后端，无需预先安装 Python 即可运行（当前携带 SHA-256 测试代码签名，指纹 `73AB736C79D7785002C44B2AF0AEBF6A18BE0445`）。
- **双主题工作台与智能体主入口**：提供 Porcelain Light / Obsidian Dark 双主题、双轨模块导航、v2.2 双层新建任务浮窗、选品资产库 4 视图、4 标签单品尽调抽屉（5D 封顶 100 与统一净利率口径）与设置中心。
- **4+1 外部选品平台与 Amazon 官方 MCP**：在卖家精灵、Helium 10、Keepa 与 Jungle Scout 基础上新增 Amazon 官方 SP-API / PA-API MCP（100 分权威校准与 NULL 零覆盖），配合全新「MCP 服务器」三栏卡片界面与控制系统清单校验。
- **Harness 运行时、官方模型服务商与本机用量**：支持官方品牌 Logo 的双栏 Harness 探测/更新弹窗、8 大内置官方模型服务商，以及打通 Claude Code / Codex / OpenCode + 工作台 SQLite 的真实用量统计。
- **应用安全守卫**：API 密钥统一托管于 Windows 系统凭据库（`Windows Credential Manager`），高危执行操作支持原生弹窗二次确认与一键应急熔断。
