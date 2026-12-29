# NichePilot

AI 跨境选品工作台公开分发仓库与版本更新清单（Windows 11 x64）。

## 最新版本：v2.0.0（2026-12-29）

- **安装包下载**：[GitHub Releases · v2.0.0](https://github.com/CnzOOOo/nichepilots/releases/tag/v2.0.0)
  - 推荐个人安装（NSIS）：`NichePilot_2.0.0_x64-setup.exe`（`13.68 MiB`）
    - SHA-256：`0fd183b1a879c63ae39de9267ee816832d6552a5eec6351f5f3eb48b35611700`
  - 企业批量部署（MSI）：`NichePilot_2.0.0_x64_en-US.msi`（`15.35 MiB`）
    - SHA-256：`2d7d1242c358dae059a33fdf1a3a7eb759987ba16872b261991b1dfe3421dbf1`

### v2.0.0 主要升级

- **轻量原生桌面端（~13.7 MB）**：基于 Tauri 2 + Rust 原生壳，内置冻结后端，无需预先安装 Python 即可运行。
- **双主题工作台与智能体主入口**：提供 Porcelain Light / Obsidian Dark 双主题、双轨模块导航、总控主页、选品资产库 4 视图、4 标签单品尽调抽屉与设置中心。
- **外部选品数据平台接入**：统一支持卖家精灵、Helium 10、Keepa 与 Jungle Scout 适配器及 MCP 清单校验，API 密钥统一存入 Windows 系统凭据库（`Windows Credential Manager`）并支持运行期热同步。
- **应用安全守卫**：高危执行操作支持独立于网页 DOM 的原生弹窗二次确认，支持数据分级脱敏与一键暂停外部通道。
