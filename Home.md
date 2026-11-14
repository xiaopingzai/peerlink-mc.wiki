# PeerLink

![PeerLink banner](peerlink-banner.png)

房间代码 P2P 多人联机模组的可公开审计源码存档与发布仓库。

- 源码仓库：<https://github.com/xiaopingzai/peerlink-mc>
- 桌面应用端：<https://github.com/xiaopingzai/peerlink-app>
- 官网：<https://xpz.fwh.is/peerlink-website/index.php>
- Modrinth 主页：<https://modrinth.com/user/xiaopingzai>

## 这个项目是什么

PeerLink 基于房间代码做 NAT 打洞 / 中继直连：建房后拿到一个 6 位房间码发给好友即可联机，无需端口转发、无需专用服务器，也不需要第三方 VPN。模组建的房与应用端建的房在同一大厅互通。

本仓库归档两套源码，并在 GitHub Release 提供对应的构建产物。

## 页面导航

- [源码存档](Source-Archive)：两套源码的目录布局、核对结果与编译局限
- [发布版本](Releases)：各 Release 的产物清单与注意事项
- [归属与许可](Attribution-and-License)：上游归属、LGPL-3.0 与第三方组件说明

## 状态速览

| 源码集 | 加载器 / 版本 | 来源性质 | 对应 Release |
|---|---|---|---|
| `src/` | Minecraft 1.12.2 Forge | 反编译恢复 + 已验证修复 | `legacy-1.1.8` |
| `voxlink-26.3/` | Minecraft 26.3 Fabric（`1.2.2-26.3`） | 上游对齐的干净 Gradle 工程 | `1.2.2-26.3` |

## 非官方声明

本仓库是原 VoxLink 作品的非官方重建 / 派生分支，与原作者、现有同名项目之间不存在关联、代言或背书关系。详见 [归属与许可](Attribution-and-License)。
