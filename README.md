<div align="center">
<h1>YogaDNS 汉化工具</h1>
<p>资源级简体中文本地化：从任意版本 YogaDNS.exe 提取菜单/对话框/字符串，翻译后生成独立汉化副本</p>
<img alt=".NET" src="https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white"> <img alt="WPF" src="https://img.shields.io/badge/UI-WPF-512BD4"> <img alt="Resource%20Hacker" src="https://img.shields.io/badge/Tool-Resource%20Hacker-8A2BE2"> <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white"> <img alt="License" src="https://img.shields.io/badge/License-Not%20Provided-lightgrey">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [API 参考](#api-参考)
- [汉化文件放置与还原](#汉化文件放置与还原)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

**YogaDNS 汉化工具**是面向 Windows 的 [YogaDNS](https://www.yogadns.com/) 社区本地化工具。它从 `YogaDNS.exe` 的 PE 资源中提取 `MENU`、`DIALOG`、`STRINGTABLE` 文本，复用内置或导入的翻译，编译出简体中文资源，并以语言 ID `2052` 写入一个**新的 EXE**。

关键点：

- **不覆盖原文件**，始终生成独立副本；
- **不做全局二进制字符串替换**，只处理资源文本；
- 保留原英文（`1033`）资源，新增简体中文（`2052`）资源；
- 汉化不保证 100% 完整，部分界面仍为英文。

> [!WARNING]
> 修改 PE 资源会使 YogaDNS 原厂 Authenticode 签名失效，Windows SmartScreen 或安全软件可能对未签名副本告警。请只处理可信来源的安装文件，并始终保留原始 EXE 备份。本项目与 YogaDNS 官方无隶属或合作关系。

## 特性

| 能力 | 说明 |
| --- | --- |
| 资源提取 | Resource Hacker 提取 `MENU` / `DIALOG` / `STRINGTABLE`（语言 `1033`） |
| 内置翻译 | 随应用附带 `YogaDNS-zh-CN.json` |
| 翻译导入/导出 | JSON 翻译文件可导出模板、导入复用、另存 |
| 表格编辑 | 直接编辑译文，按原文/译文/上下文搜索 |
| 未翻译筛选 | 只看未翻译条目，便于适配新版 |
| 智能匹配 | 资源类型 + ID + 控件 ID + 原文精确匹配，回退到同类型原文匹配 |
| 占位符校验 | `%1`、`%s` 等占位符必须保留 |
| 字体调整 | 对话框字体改为 `Microsoft YaHei UI` 9 |
| 安全输出 | 输出路径必须不存在，绝不覆盖输入 |
| 记录来源 | 记录源文件 SHA-256 |

## 环境要求

| 场景 | 要求 |
| --- | --- |
| 直接使用 | Windows 10/11 x64；官方 `YogaDNS.exe`；`ResourceHacker.exe` |
| 自包含发布包 | 无需另装 .NET 运行时 |
| 源码构建 | .NET 8 SDK；Windows 10/11；Resource Hacker |

## 安装

<details>
<summary>直接使用</summary>

1. 获取 `YogaDNS汉化工具.exe`（自包含发布包则直接运行）；
2. 确保 `tools\ResourceHacker\ResourceHacker.exe` 存在（发布包会带 `tools` 子目录）；
3. 双击启动。

</details>

<details>
<summary>源码构建与发布</summary>

把从 Resource Hacker 官方获取的 `ResourceHacker.exe` 放到：

```text
tools\ResourceHacker\ResourceHacker.exe
```

然后：

```powershell
dotnet restore .\YogaDnsLocalizer.slnx
dotnet test .\YogaDnsLocalizer.slnx -c Release
dotnet build .\YogaDnsLocalizer.slnx -c Release

dotnet publish .\src\YogaDnsLocalizer.App\YogaDnsLocalizer.App.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -o .\publish\YogaDNS汉化工具-win-x64
```

MSBuild 目标 `CopyResourceHacker` / `CopyResourceHackerToPublish` 会把 `ResourceHacker.exe` 复制到输出目录的 `tools` 子目录。

> [!WARNING]
> Resource Hacker 的许可限制未经许可的公开再分发。构建前必须自行准备该文件，但是否随你的发布包分发请自行确认许可。仓库中的 `tools/ResourceHacker/` 仅作为本地构建输入。

</details>

## 快速开始

1. 启动 `YogaDNS汉化工具.exe`；
2. 点击「选择 EXE」选择官方 `YogaDNS.exe`（也可直接拖入窗口）；
3. 点击「内置翻译」载入自带简体中文；
4. 在「译文（可编辑）」列检查/修改，必要时用搜索与「只看未翻译」；
5. 点击「保存」导出 JSON（可选）；
6. 点击「生成汉化 EXE」，输入一个**尚不存在**的新文件名；
7. 用生成的副本运行 YogaDNS，原文件保持不动。

## 使用说明

### 翻译来源

| 按钮 | 行为 |
| --- | --- |
| 内置翻译 | 载入 `Assets/YogaDNS-zh-CN.json` |
| 导入翻译 | 载入已有 JSON |
| 导出模板 | 从当前 EXE 提取完整模板（译文为空） |
| 保存 | 导出当前表格为 JSON |

### 匹配规则

1. 优先按 `ResourceType + ResourceId + ControlId + Original` 精确匹配；
2. 失败则按同资源类型的 `Original` 复用译文；
3. 仍无法匹配的新条目保留为空，等待人工补充；
4. `Status` 记录翻译/匹配状态。

### 占位符

译文中必须保留 `%1`、`%s`、`%d` 等占位符；工具会校验并在缺失时提示。占位符丢失会导致运行时显示异常。

### 对话框字体

`DIALOG` 资源中的 `FONT 8, "MS Shell Dlg"` / `"MS Shell Dlg 2"` 会被替换为 `FONT 9, "Microsoft YaHei UI"`，避免中文显示过小或乱码。

## 工作原理

```mermaid
graph TD
    A[选择 YogaDNS.exe] --> B[Resource Hacker -extract 1033]
    B --> C[menus.rc / dialogs.rc / strings.rc]
    C --> D[RcResourceParser 解析为翻译目录]
    D --> E[TranslationCatalog 匹配与编辑]
    E --> F[回写 RC + 替换 LANGUAGE 为 2052]
    F --> G[Resource Hacker -action compile 生成 .res]
    G --> H[脚本 -add ... ,2052]
    H --> I[SaveAs 新 EXE]
```

> 流程示意（experimental），以 `ResourceHackerLocalizer.cs` 为准。

**提取**

```text
-extract menus.rc, MENU,,1033
-extract dialogs.rc, DIALOG,,1033
-extract strings.rc, STRINGTABLE,,1033
```

**应用与写回**

1. 读取 RC（UTF-16 LE），按类型解析条目；
2. 用翻译目录替换原文；
3. `LANGUAGE LANG_ENGLISH, SUBLANG_ENGLISH_US` → `LANGUAGE LANG_CHINESE, SUBLANG_CHINESE_SIMPLIFIED`；
4. 对话框字体替换为 `Microsoft YaHei UI`；
5. `-open <rc> -save <res> -action compile`；
6. 生成脚本：

   ```text
   [FILENAMES]
   Exe=<原 EXE>
   SaveAs=<输出 EXE>
   Log=<日志>

   [COMMANDS]
   -add menus.zh-CN.res, MENU,,2052
   -add dialogs.zh-CN.res, DIALOG,,2052
   -add strings.zh-CN.res, STRINGTABLE,,2052
   ```

7. 输出文件已存在则直接报错，不覆盖。

## API 参考

本工具是 WPF GUI，**不提供 CLI 或公开类库**。对外契约是**翻译 JSON 文件**与 **Resource Hacker 脚本输入**：

| 契约 | 说明 |
| --- | --- |
| 翻译 JSON | 顶层包含格式版本、名称、来源文件信息与 `Items`；单条字段见下方「配置」 |
| RC 提取 | `-extract <file>, MENU\|DIALOG\|STRINGTABLE,,1033` |
| RC 写回 | `-add <res>, MENU\|DIALOG\|STRINGTABLE,,2052` |
| 输出约束 | `SaveAs` 目标必须不存在，输入文件不被覆盖 |

翻译 JSON 的 `ResourceType` / `ResourceId` / `ControlId` / `Original` / `Translation` / `Context` / `Status` 字段是唯一稳定的程序间接口。

## 汉化文件放置与还原

本工具**不是**把语言文件丢进 YogaDNS 安装目录的补丁式汉化，而是生成一个新的 EXE。因此：

### 放置

1. 生成时选择一个与官方 EXE **不同**的文件名，例如 `YogaDNS.zh-CN.exe`；
2. 建议把汉化副本放在独立目录，或与官方 EXE 目录但保留不同名称；
3. 官方 `YogaDNS.exe`、安装目录内的 DLL、驱动与服务保持原样，不要替换；
4. 如果 YogaDNS 以服务/驱动方式安装，汉化副本只影响你启动的那个界面进程；服务本体不受影响。

> [!WARNING]
> 不要用汉化副本覆盖 `C:\Program Files\YogaDNS\YogaDNS.exe` 或安装包内的原文件。覆盖会丢失原厂签名与原版回滚能力。

### 还原

- **直接运行官方 `YogaDNS.exe`** 即可回到英文原版；
- 删除或改名汉化副本即可移除汉化；
- 若你曾把汉化副本复制到其他位置，删除该副本；
- 不需要修改注册表或恢复备份文件；
- YogaDNS 升级后，请用新版本 EXE 重新生成汉化副本（旧翻译可按原文复用）。

## 配置

- 无配置文件；翻译保存在 JSON 中，由「保存」按钮导出；
- 翻译 JSON 顶层字段：格式版本、翻译名称、来源文件信息、翻译项列表；
- 单条翻译字段：

| 字段 | 说明 |
| --- | --- |
| `ResourceType` | `Menu` / `Dialog` / `String` |
| `ResourceId` | PE 资源 ID |
| `ControlId` | 对话框控件或菜单命令 ID，不适用为 `0` |
| `Original` | 英文原文 |
| `Translation` | 简体中文，空表示未翻译 |
| `Context` | 上下文 |
| `Status` | 翻译/匹配状态 |

- 工作目录由程序在运行时创建，包含 `menus.rc`、`dialogs.rc`、`strings.rc`、`.res` 与日志；
- 源文件 SHA-256 记录在翻译目录中，便于确认翻译对应的版本。

## 项目结构

```text
YogaDNS-Chinese/
├─ src/
│  ├─ YogaDnsLocalizer.App/       # WPF 界面、内置翻译、发布配置
│  └─ YogaDnsLocalizer.Core/      # 资源提取、RC 解析、匹配、写回
├─ tests/
│  └─ YogaDnsLocalizer.Tests/     # xUnit 测试
├─ tools/
│  └─ ResourceHacker/             # 本地 Resource Hacker 放置目录
├─ work/                          # 资源中间文件与脚本（开发用）
├─ YogaDNS.zh-CN_1.49.exe         # 已生成的汉化副本示例（工作区文件）
├─ YogaDnsLocalizer.slnx
└─ README.md
```

## 常见问题

**Q：生成的 EXE 被杀毒/SmartScreen 拦截？**
资源修改使原厂签名失效，这是预期行为。可校验来源后手动放行；不要关闭系统安全防护。

**Q：汉化后部分界面仍是英文？**
汉化不保证 100% 完整。用「只看未翻译」补齐条目后重新生成。

**Q：新版本 YogaDNS 资源 ID 变了？**
工具会回退到「同类型 + 英文原文」匹配；仍匹配不到的新条目留空，人工补充即可。

**Q：输出文件已存在？**
工具拒绝覆盖。换一个新文件名，或先删除旧副本。

**Q：可以只替换安装目录里的语言文件吗？**
本工具不生成独立语言文件，只生成新 EXE。YogaDNS 没有可外挂的 `.mui`/语言包机制时，只能使用独立副本。

**Q：需要管理员权限吗？**
生成副本不需要；写入 `Program Files` 需要管理员，但建议不要写系统目录。

## 贡献

1. 新增翻译请只改 JSON，不要改二进制；
2. 修改 RC 解析/匹配逻辑需补充 `tests/` 用例；
3. 提交前运行：

   ```powershell
   dotnet test .\YogaDnsLocalizer.slnx -c Release
   ```

4. 不要提交 YogaDNS 原版本体、生成的汉化 EXE 或 Resource Hacker 二进制（除非你确认许可允许）。

## 许可证

本仓库**未提供 LICENSE 文件**。Resource Hacker 为第三方组件，遵循其自身许可；YogaDNS 名称与商标归其权利人所有。
