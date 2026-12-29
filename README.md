# 多智能体工作台桥接 · Orca 插件

把本机 **多智能体工作台**（DeepSeek Harness + WorkBuddy + 本地工作群）接进 Orca ADE：

> 当前版本 0.1.1（v1.4.326 实测）。面板按钮通过 `orca.shell.openExternal` 打开本地工作群/仓库地址；启动本地服务请双击桌面「多智能体工作台」或运行 `bin\start-workgroup.cmd`。

- 右侧栏新增 **「多智能体工作台」面板**：一键打开本地工作群、查看成员分工与在 Orca 里的使用步骤；
- 通过 `contributes.mcpServers` 向 Orca 启动的代理提供 **`workbench-capability-hub`** MCP 服务（工作台 Capability Hub：能力发现 + `dsh-worker` / `workbuddy-dispatcher` 调用）。

> 适用环境：Windows x64，本机多智能体工作台位于 `E:\deepseek -工作区\多智能体集群工作台`，Orca ≥ 1.4.245（已在 1.4.326 上验证）。

## 安装

### 方式 A：Orca 界面（推荐）

1. 打开 Orca → **Settings → Plugins**，确保插件开关已开启。
2. **Add plugin → From a Git URL…**
3. 填入：`https://github.com/li513279388/orca-workbench-plugin`
4. 确认解析出的版本与提交，点击 **Install**，按提示批准 `sandboxed-ui` 权限。
5. 右侧栏出现 **「多智能体工作台」** 面板；在 **Settings → MCP servers → From plugins** 里确认 `workbench-capability-hub` 已启用。

### 方式 B：Orca CLI

```powershell
$orca = "$env:LOCALAPPDATA\Programs\Orca\resources\bin\orca.exe"
& $orca plugin validate "E:\deepseek -工作区\orca-workbench-plugin"
& $orca plugin install li513279388/orca-workbench-plugin
```

> 本地开发调试：`& $orca plugin dev watch "E:\deepseek -工作区\orca-workbench-plugin" --approve <指纹>`（按 CLI 提示操作）。

## 在 Orca 里配合本机工作台使用

1. **DSH 作为主力代理**：Orca 官方已支持 DeepSeek Harness，使用 `dsh --profile acp`（本机 `C:\Users\Administrator\.dsh\npm-global\dsh.cmd`，0.3.0-rc.1 自带 acp profile）。在 Orca 的 Agent 选择器里选 **DeepSeek Harness** 即可；如未识别，把命令设为 `C:\Users\Administrator\.dsh\npm-global\dsh.cmd`。
2. **本地工作群**：先在桌面启动 `多智能体工作台.exe`（会自动拉起 `http://127.0.0.1:8787`），或在终端执行 `bin\start-workgroup.cmd`。插件面板的「打开本地工作群」会通过 `orca.shell.openExternal` 打开工作群页面。
3. **Capability Hub MCP**：插件声明的 `workbench-capability-hub` 运行 `bin\cap-mcp.mjs`（Node 路径 `D:\deepseek\resources\runtime\primary-runtime\dependencies\node\bin\node.exe`）。在 `Settings → MCP servers → From plugins` 中为需要的代理/工作区启用后，代理可调用 `cap_list / cap_search / cap_health / cap_refresh / cap_invoke`。

## 插件权限说明

- `execution: sandboxed-ui`：面板是隔离 HTML 页面，无 Node 权限，不能读文件或访问网络；按钮通过 `orca.shell.openExternal` 打开链接（首次会询问是否允许该地址）。
- `capabilities: []`：面板不调用任何 Orca 宿主 API（除稳定的 `shell.openExternal` / 主题事件）。
- `contributes.mcpServers` 只是向 Orca 提供 MCP 服务地址与启动命令；是否启用由你在 Orca 设置里决定。

## 文件

- `orca-plugin.json` — Orca 插件清单（manifest v2）
- `panel/index.html` — 侧栏面板（自包含 HTML/CSS/JS）
- `assets/icon.png` — 128×128 插件图标

## 许可证

MIT
