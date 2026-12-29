# NichePilot

AI 跨境选品工作台公开分发仓库与版本更新清单（Windows 11 x64）。

## 最新版本：v2.0.0（2026-12-29 · SHA-256 已签名安装包）

- **安装包下载**：[GitHub Releases · v2.0.0](https://github.com/CnzOOOo/nichepilots/releases/tag/v2.0.0)
  - 推荐个人安装（NSIS）：`NichePilot_2.0.0_x64-setup.exe`（`13.70 MiB`）
    - SHA-256：`cfce5f9efd9329d8766bd0c0d21294d80ab240e658323ed1a98cbfdeae8a2b45`
  - 企业批量部署（MSI）：`NichePilot_2.0.0_x64_en-US.msi`（`15.36 MiB`）
    - SHA-256：`dd811147176c43246ce23dc1eb7eb9ab7ec9546539403b69fd266eccd1363687`

### v2.0.0 主要升级

- **轻量原生桌面端（~13.70 MiB）**：基于 Tauri 2 + Rust 原生壳，内置冻结后端，无需预先安装 Python 即可运行（当前携带 SHA-256 测试代码签名，指纹 `73AB736C79D7785002C44B2AF0AEBF6A18BE0445`）。
- **双主题工作台与智能体主入口**：提供 Porcelain Light / Obsidian Dark 双主题、双轨模块导航、总控主页、选品资产库 4 视图、4 标签单品尽调抽屉（5D 封顶 100 与统一净利率口径）与设置中心。
- **外部选品数据平台接入**：统一支持卖家精灵、Helium 10、Keepa 与 Jungle Scout 适配器及 MCP 清单校验，API 密钥统一存入 Windows 系统凭据库（`Windows Credential Manager`）并支持运行期热同步。
- **应用安全守卫**：高危执行操作支持独立于网页 DOM 的原生弹窗二次确认，支持数据分级脱敏与一键暂停外部通道。
