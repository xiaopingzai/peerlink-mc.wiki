# 发布版本

## `1.2.2-26.3` — Fabric 26.3

- 地址：<https://github.com/xiaopingzai/peerlink-mc/releases/tag/1.2.2-26.3>
- 产物：`voxlink-1.2.2-26.3-fabric.jar` + `SHA256SUMS.txt`
- 对应源码：`voxlink-26.3/`
- 说明：jar 与源码已逐一核对（127 个自有外层类、语言文件与图标一致）；本环境无 Java 25 / Fabric Loom 工具链，未在本地重新编译。

## `legacy-1.1.8` — 旧版兼容包（1.8.9 / 1.11.2 / 1.12.2）

- 地址：<https://github.com/xiaopingzai/peerlink-mc/releases/tag/legacy-1.1.8>
- 产物：**21 个 jar** + `SHA256SUMS.txt`，下载回环后校验和全部通过。

### 普通版（Forge / Legacy Fabric，仅含自有包代码）

| 目标 | 版本 |
|---|---|
| 1.8.9 Forge | 1.1.5 / 1.1.6 / 1.1.7 / 1.1.8 |
| 1.11.2 Forge | 1.1.5 / 1.1.6 / 1.1.7 / 1.1.8 |
| 1.12.2 Forge | 1.1.0 / 1.1.4 / 1.1.5 / 1.1.6 / 1.1.7 / 1.1.8 |
| 1.12.2 Legacy Fabric | 1.1.5 / 1.1.6 / 1.1.7 / 1.1.8 |

### CV 跨版本版（本分支修补并经 JVM 核验）

- `voxlink-cv-1.12.2-forge-1.1.7-langfix.jar`
- `voxlink-cv-1.12.2-forge-1.1.8-langfix.jar`
- `voxlink-cv-1.1.8-1-1.12.2-final.jar`

### 注意事项

- 普通版为上游原始构建，本环境未重新编译或逐类核验；CV 三个修补版的修复点与验证记录见 `docs/FIXES.md`。
- 旧版普通版内置信令地址仍为旧域名 `p2p.wuhui.icu`；低于 1.2.1 的版本需迁移配置或升级后才能直连。
- CV 版捆绑 ViaVersion / ViaForge / fastutil 等第三方协议库字节码；源码仓库不收录这些捆绑字节码。
- 未纳入 Release：损坏的中间 `-new` 稿、1.20.1 Forge 构建、第三方 happylink 模组。

## 桌面应用端

应用端独立 Release 在另一个仓库：<https://github.com/xiaopingzai/peerlink-app/releases/tag/1.0.2>（UI / CLI 双版本，含 Windows 32 位目标）。

Windows 7 32 位旧版产物：<https://github.com/xiaopingzai/peerlink-app/releases/tag/legacy-win7-1.0.2>，由 `legacy/win7-cli` 分支用 Go 1.20.14（最后一个支持 Win7 的工具链大版本）编译，含 CLI 与旧栈 GUI（Wails v2.6.0 / go-webview2 v1.0.10）。GUI 必须预装 WebView2 Runtime 109（最后一个支持 Win7 的运行时，110 及以上已放弃 Win7），旧栈不支持文件拖放；两个旧版产物均未在真实 Win7 机器上实机运行。
