# 27 · 技术选型依据：从"消灭 WebView"到 Go + NSGo

> 本文记录 2.0.0 重写选型的完整推导链与备选方案的否决理由，作为后续讨论选型相关问题的共同事实基础。
> 事实依据：[`AGENTS.md`](../../AGENTS.md) §3.2（原生优先）、[`01-current-architecture.md`](./01-current-architecture.md)（旧栈快照）、[`08-performance-audit.md`](./08-performance-audit.md) 与 [`19-package-size-audit.md`](./19-package-size-audit.md)（选型动机的直接证据）、[`02-nsgo-mapping.md`](./02-nsgo-mapping.md)（NSGo 能力映射）。

## 1. 决策链

当前选型（Go + NSGo、每平台原生渲染、`CGO_ENABLED=0`）不是孤立决定，而是一条从前提出发的推导链：

1. **前提**：产品定位是"符合目标平台原生体验"的剪贴板管理工具，AGENTS.md §3.2 明确原生优先、禁用 WebView UI 与跨平台 UI 框架。
2. **前提成立时 WebView 出局**（见 §2），候选只剩原生 UI 方案。
3. **Go 生态的自绘框架（Fyne、Gio 等）出局**：不符合"用系统官方控件"的要求。
4. **三套纯原生代码库出局**（见 §4），于是结论收敛为：单一业务核心 + NSGo 指挥各平台官方控件渲染。

## 2. 消灭 WebView 的依据

WebView 的成本恰好压在剪贴板管理器这个产品形态最疼的位置，四个条件同时成立时去 WebView 才划算，而剪贴板管理器四条全中：

1. **常驻内存**：应用 7×24 驻留后台，为弹出一个列表窗口常年挂一个渲染进程；原生控件方案中列表只是普通视图层级，无独立进程开销。
2. **延迟敏感**：快捷键呼出面板是高频交互，容忍度远低于"打开网页"。
3. **"网页感"是细节总和**：字体渲染、文本选中行为、焦点管理（WebView 中窗口焦点/DOM 焦点/键盘事件三层嵌套，与"失焦即隐藏"的面板交互天然冲突）、IME、右键菜单与拖拽外出跨 WebView 桥接——单个都是小毛病，产品定位以原生体验为本体时就是核心缺陷。
4. **攻击面与数据敏感度**：剪贴板是全系统最敏感的数据源之一（复制的密码、token 都经过它）；WebView 意味着内置完整 JS 引擎与 DOM 实现，原生路径下剪贴板内容只经过 Go struct，路径短得多。

同样的取舍可对照同类产品：Raycast、Paste 等常驻剪贴板工具均采用原生 UI；VS Code、Slack 保留 WebView 是因为其交互本就是"文档/网页式"，不满足上述四条件。

## 3. 备选方案评估

### 3.1 维持 Tauri / 换 Wails（Go + WebView）

Wails 是"Tauri 但 Go"，若目标只是"Rust 换 Go"，它是默认答案。但在"消灭 WebView"的前提下二者同属一类方案：

- Wails 的核心交付物就是 WebView（macOS WKWebView / Windows WebView2 / Linux WebKitGTK），常驻内存、"网页感"、Linux 上 WebKitGTK 的发行版碎片化问题原样保留；
- 系统集成的核心难点——NSPanel 面板定位、全局快捷键、模拟粘贴（CGEvent / SendInput）、拖拽外出、托盘、来源应用识别——Wails 一概不提供，旧版在 Tauri 中也是手写绑定；换 Wails 后这些仍需自写 Go 绑定，省下的只有 WebView 渲染层。

### 3.2 三套纯原生代码库（Swift / WinUI / GTK）

三个平台各自用最正统的原生栈意味着三个几乎零共享的独立应用：业务逻辑（去重、`content_hash`、FTS、备份格式、1.x 导入）写三遍，修 bug、真机验收、发布链路均 ×3，三平台一致性漂移从"靠纪律防"变成物理必然。对单人/小团队维护的跨平台项目不可行；Raycast、Paste 选纯 Swift 的前提正是只做 macOS。

### 3.3 Go 自绘框架（Fyne、Gio）

跨平台一份代码，但自绘渲染不符合"用系统官方控件、原生体验"的产品前提，出局。

## 4. 实际落地的架构形状

"逻辑一份，皮各画各的"：

- **跨平台共享（Go）**：`internal/clipboard`、`internal/database`、`internal/settings`、`internal/backup` 等，业务逻辑只写一遍，一次修复三平台生效；
- **每平台薄层（原生）**：`internal/native/macos`（purego 运行时加载系统框架）、`internal/native/windows`、`internal/native/linux`（X11/dbus），只承载系统桥接与原生渲染；
- **零 CGO**：SQLite 用 `modernc.org/sqlite`（纯 Go，单点操作慢于 cgo 绑定，但剪贴板场景为低频小事务，够用），换来三平台免 C 工具链的交叉编译与简洁发布链路。

## 5. AI 辅助开发时代的补充权衡

曾讨论"AI 写代码足够快，三套纯原生也能养得起"。结论：

- AI 降低的是**生成**成本，不降低**真机验证**（剪贴板工具的核心 bug 集中在 NSPanel 焦点、Windows IME、X11 选区、权限弹窗等边角，必须真机排查）、**设计缺陷的 ×3 放大**（同一个错误决策被忠实实现三遍）与**跨栈一致性同步**这些人的判断成本；
- 反直觉结论：现有"共享逻辑 + 每平台薄 UI"分层在 AI 时代反而是更优形状——修复只发生在一处，薄桥接层薄到可按既有模式可靠移植，而不是在几万行平台惯例里自由发挥；
- 保留的让步：若从零新起项目且有充足真机验收精力，三套纯原生的可行性较五年前确实提高，但共享逻辑仍优于三套完整应用。

## 6. 关键风险与未验证假设

- **NSGo 成熟度是整条链成立与否的关键假设**：UI 全部手写原生使每个设置项、列表卡片的开发成本远高于 React + AntD，三平台一致性依赖 AGENTS.md §2.5 的纪律约束；见 [`05-risk-register.md`](./05-risk-register.md)。
- 本文中的内存量级（WebView 渲染进程 50–150MB）为经验概括，未做实测基准；WebKitGTK 的发行版现状为旧经验，未逐一核实当前各发行版状态。
