# 源码存档

仓库根目录同时保存两套互不混用的源码。

## 1. `src/` — 1.12.2 Forge（反编译存档）

- 由一份已发布的 1.12.2 构建用 CFR 0.152 反编译恢复，再补入已验证的崩溃 / 字段引用 / 语言命名空间修复。
- **不是从零编写的干净工程**：
  - 仍保留 1.12.2 的 SRG 混淆名（如 `func_71410_x()`、`field_146294_l`），并带少量 CFR 反编译痕迹。
  - 直接套用全新 ForgeGradle MDK 不一定开箱编译，通常需要先对齐 MCP 映射名、人工整理个别反编译不完整的方法。
  - 原始 jar 捆绑的第三方协议库字节码未收录进源码树，恢复构建时需从各官方仓库以依赖形式引入。
- 恢复步骤与已知遗留见仓库 `docs/BUILD.md`。

## 2. `voxlink-26.3/` — 26.3 Fabric（上游对齐源码）

对应已发布构建 `voxlink-1.2.2-26.3-fabric`，按上游多模块布局镜像：

```
voxlink-26.3/
├── LICENSE                         # LGPL-3.0 全文（取自上游）
├── core/src/main/java/...          # 共享引擎、平台抽象、陶瓦、中继
├── core/src/main/resources/...     # 13 种语言文件、图标
├── core/src/stubs/java/android/...  # Android 编译桩（不打包进 jar）
└── fabric/26.3/                    # Fabric 26.3 模块：入口、mixin、界面、构建脚本
```

### 与 jar 的核对结果

- 自有外层类 **127 个**，与对应 jar 一一对应（双向无差异）。
- 13 个语言文件与图标 md5 一致；`voxlink.mixins.json` 内容一致（仅缩进差异）。
- `e4mc/**` 按上游 `build.gradle` 配置在打包时排除，jar 中不含这些类。

### 编译要求与局限

- 该模块是上游干净 Java 工程，构建需要 Java 25、Fabric Loom 与 Fabric API 依赖。
- 本仓库环境未做完整 Gradle 编译验证；Release 中的 jar 是与该源码对应的已发布构建，未在本地重新编译。

## 目录其他内容

- `docs/BUILD.md`、`docs/BUILD.en.md`：构建恢复说明、反编译局限、上线自检清单
- `docs/FIXES.md`、`docs/FIXES.en.md`：1.12.2 修复记录
- `NOTICE.md`：归属声明与第三方组件清单
- `LICENSE`：LGPL-3.0 全文
