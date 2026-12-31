# Atrium Desktop 简体中文 / 玻璃任务栏修复分支

这是基于 [wynter-yaxley/atrium-desktop](https://github.com/wynter-yaxley/atrium-desktop) 独立维护的中文衍生版本，由 `xiaomiaowxm` 维护；仓库本身不是 GitHub Fork 关系。

- 上游仓库：<https://github.com/wynter-yaxley/atrium-desktop>
- 本仓库（独立仓库，非 fork）：<https://github.com/xiaomiaowxm/atrium-zh-glass>
- 基线提交：`f8e6c82`（Menu bar: Atrium's own glass with capsule ends, and a live network rate）
- 许可证：MIT（见 `LICENSE`，原始版权归 wynter-yaxley 和 Atrium Desktop contributors）
- 本仓库不是上游官方版本，也不代表上游作者认可这些改动。上游原仓库和原始提交历史仍完整保留，便于对照与合并。

## 为什么单独做一个分支

上游的 Atrium 功能完整，但作者更新很快，中文界面、玻璃菜单栏和托盘交互上还有一些我们在实际使用中碰到的问题。为了不把上游当作试验场，也避免本地实验改动影响日常使用，我把这些修复集中放在这个独立仓库里，单独记录、单独验证。

核心原因有四个：

1. **简体中文覆盖不完整**：菜单和部分命令仍是英文，需要长期补齐 `locales/zh-Hans.json`。
2. **玻璃菜单栏的网速显示可能恒为 0**：分钟级时钟与 `NetworkMonitor` 的 3 秒基线重置阈值冲突，导致 `dt=0`。本分支改为独立 1 秒采样定时器。
3. **托盘悬浮面板/图标的交互不稳定**：点击捕获、全局外部点击监视器和旧的双击状态机互相抢事件，表现为只能打开一次、双击打不开窗口、右键菜单失败等。本分支对开关注入、双击续发、右键直通和桌面代理启动做了修复。
4. **桌面应用启动与窗口管理的小问题**：例如在自动化/提权环境里 `desktop_agent` 启动失败、微信窗口层级异常、任务栏指针计时器不刷新等。

## 本分支相对基线的改动

### 简体中文

- 扩充 `locales/zh-Hans.json`，补齐常用菜单、托盘和设置文本。
- 后续中文翻译可继续在此文件追加，欢迎上游采用。

### 玻璃菜单栏

- 菜单栏加入 Atrium 自绘的玻璃外观、胶囊端点、Apple 图标风格入口和网速显示区域。
- 网速使用独立的 `kNetTimer`（1 秒）采样，而不是跟随分钟级时钟。
- 托盘入口改为在鼠标按下时直接切换菜单栏托盘面板，避免 `WM_CAPTURECHANGED` 清空 `pressed_` 导致点击丢失。
- 托盘面板外部点击监视器忽略托盘按钮自身区域的点击，由菜单栏统一完成开关。
- 托盘面板/菜单内图标的右键走原来的直通路径，不参与“选中/固定”点击状态机。

### 托盘面板与应用按钮

- 为菜单栏托盘/已固定应用增加选中与固定到菜单栏的能力（`selected_`、`onTogglePin`、`isPinned`）。
- 第二次点击托盘面板中的图标发送完整双击：补发第一击并发送 `DoubleClick / DoubleContinuation`。
- 当隐藏托盘图标无法通过 UIA 接收双击时，允许恢复程序已有的隐藏/最小化窗口。
- `desktop_agent` 的启动在 `RequireMedium` 失败时尝试同令牌回退，减少高权限或受限环境下 `tray host failed to start` 的问题。
- 解决部分窗口（如微信）被反复压到任务栏下面的层级问题。

### 其他

- 菜单标题行支持点击以启动另一个实例。
- 指针计时器在自动隐藏/覆盖状态下持续刷新，避免菜单栏鼠标离开状态失灵。

## 构建

构建方式与上游一致，详见 `native/`、`CMakePresets.json` 和 `docs/`。在 Windows 上使用 Visual Studio 2022 Build Tools：

```powershell
cmake --build native/build/win-x64 --target Atrium.exe -j 4
```

产物通常在：

```text
native\build\win-x64\Atrium.exe
```

注意：桌面代理、托盘宿主和 Windows UIA 的行为与运行权限、Explorer Shell 状态有关。建议在普通用户桌面会话中启动和测试；不要同时运行多个桌面 Shell 替代品。

## 上游来源与致谢

完整的原始代码、设计、提交历史和许可证来自：

- <https://github.com/wynter-yaxley/atrium-desktop>

本仓库仅在其上叠加了中文界面和上述实验性修复；如上游已经修复同类问题，优先使用上游版本。
