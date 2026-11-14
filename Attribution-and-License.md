# 归属与许可

## 上游来源

本仓库衍生自原作者公开的 VoxLink 项目：

- 上游模组仓库：<https://github.com/AUGUHDAR/VoxLink>
- 上游应用端仓库：<https://github.com/AUGUHDAR/VoxLink-app>

源代码与资源均来自上游，未逐行重写；本派生仓库保留上游版权声明、语言文件、图标与资源，未删除原始归属信息。

## 许可证

- 上游模组项目以 **GNU LGPL-3.0** 发布；本仓库根目录 `LICENSE` 即该 LGPL-3.0 全文。
- 基于 LGPL-3.0 的再分发须保留许可声明、标注修改并提供对应源码。
- 上游应用端仓库未随附独立 LICENSE 文件；如上游后续补充或变更许可声明，以上游为准。

## 非官方声明

本仓库是**非官方重建 / 派生分支**，不由原作者维护，与原作者无隶属、代言或背书关系。在 Modrinth 或其他场合描述本项目时，引用原作品不得暗示官方关联或认可。

## 第三方组件（未收录进源码树）

原始发布 jar 曾捆绑以下库；其字节码不包含在本源码仓库中，各组件保留其上游许可。恢复可构建工程时，应从各自官方仓库引入，而不是从 jar 中复制字节码：

| 组件 | 上游 | 许可（以上游当前条款为准） |
|---|---|---|
| ViaVersion / ViaLegacy / ViaRewind | RaphiMC / ViaVersion | GPL-3.0 / 上游条款 |
| ViaForge | ViaVersion 团队 | 上游条款 |
| SpongePowered Mixin | SpongePowered | MIT |
| fastutil | FastUtil | Apache-2.0 |
| Gson | Google | Apache-2.0 |
| SLF4J | QOS.ch | MIT-style BSD |

## 品牌注意

- 对外显示名使用 **PeerLink**，仓库 slug 为 `peerlink-mc`。
- 仓库内代码包名 / 类名仍沿用 `icu.wuhui.voxlink`；项目图标已替换为 PeerLink 自有 WiFi 信号标记（含 PeerLink 文字版），不再使用原始 jar 图标。
