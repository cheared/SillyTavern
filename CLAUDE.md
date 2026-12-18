# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目定位

SillyTavern Launcher（STL）是一个纯 Shell / Batch 编写的终端交互式安装与管理器，用于安装、启动、更新、卸载和配置 SillyTavern 及其周边应用（文本生成、图像生成、语音生成、核心工具链）。仓库本身不含 Node/Python 应用代码，没有构建、lint 或自动化测试套件。

`SillyTavern/` 目录是本机安装时克隆的上游仓库（`release` 分支），被根仓库 `.gitignore` 忽略，不属于 Launcher 源码；修改 Launcher 时不要改动该目录。安装产物目录 `SillyTavern-extras/`、`text-completion/`、`image-generation/`、`voice-generation/`、`SillyTavern-backups/` 同样被忽略。

## 常用命令

```bash
# Linux / macOS：安装依赖并首次安装 SillyTavern
chmod +x install.sh && ./install.sh
# Linux / macOS：启动启动器
chmod +x launcher.sh && ./launcher.sh

# Windows（cmd）：运行安装向导，随后运行 launcher.bat
installer.bat
Launcher.bat

# 唯一的静态检查：Bash 语法校验（无其他自动化检查）
bash -n launcher.sh install.sh
find bin/functions_linux -name '*.sh' -exec bash -n {} \;
```

Batch 脚本没有本地静态检查工具，改动后需在 Windows cmd 中以实际菜单验证；注意部分脚本内部会 `chcp 65001` 切换代码页，输出含 ANSI 颜色转义序列。

## 双平台镜像架构

Windows 与 Linux/macOS 是两套独立实现，**没有共享源码生成**，新增/修复功能通常需要在两边同步维护：

- **Windows**：`installer.bat` 负责首次安装，`Launcher.bat` 是主菜单与启动后逻辑的巨型单文件（数千行，`goto :label` 风格）；具体应用操作用 `call "%functions_dir%\...\xxx.bat"` 调用 `bin/functions/` 下的独立脚本。
- **Linux/macOS**：`install.sh`、`launcher.sh` 几乎把所有功能都内联为函数（`home()`、`toolbox()`、`app_installer()` 等，`case` 分发）；只有少量功能外置到 `bin/functions_linux/`，由 launcher 通过 `bash "$path/xxx.sh"` 启动，脚本自行推导 `stl_root`。

### 变量与环境契约

两个主脚本在顶部集中定义全部路径和颜色变量，被调用的子脚本直接继承使用：

- 路径：`stl_root`、`st_install_path`、`extras_install_path`、`st_backup_path`、`bin_dir`、`log_dir`、`functions_dir`、`image_generation_dir`、`text_completion_dir`、`voice_generation_dir` 及各类应用安装路径（如 `comfyui_install_path`、`tabbyapi_install_path`）。
- Toolbox 目录变量：`app_installer_*_dir`、`app_uninstaller_*_dir`、`app_launcher_*_dir`、`editor_*_dir`、`troubleshooting_dir`、`backup_dir`。
- 颜色与日志：`reset`、`blue_bg`、`red_bg`、`blue_fg_strong` 等，`logs_stl_console_path`（`bin/logs/stl.log`）、`logs_st_console_path`（`bin/logs/st_console_output.log`）。
- 版本号：`stl_version` 分别在 `Launcher.bat` 与 `launcher.sh` 硬编码，发布更新时两边都要改。

主脚本启动时会检查工作路径：Windows 禁止空格及 `[!#$%&()*+,;<=>?@\[\]^`{|}~]` 等特殊字符和云同步目录（OneDrive/Google Drive/Dropbox）；Linux 也有对应的路径校验与包管理器探测（apt/dnf/pacman/apk/zypper/emerge/nix/guix/brew）。Bash 5.3 兼容性对路径正则敏感，改 `check_path_spaces` / `check_path_special_chars` 时注意回归。

### 模块开关（settings）机制

应用的可选启动参数持久化在 `bin/settings/modules-<app>.txt`（如 `modules-comfyui.txt`、`modules-sdwebui.txt`、`modules-tabbyapi.txt`、`modules-extras.txt`）：

- 格式为 `key=value`（如 `comfyui_port_trigger=true`），由 `Toolbox/Editor/` 下的编辑脚本按菜单选择翻转并整文件重写。
- 主脚本启动时先把所有 `*_trigger` 变量默认设为 `false`，再用 `for /f "tokens=1,* delims=="`（Windows）或 `while IFS='=' read -r`（Linux）读入覆盖。
- `Toolbox/App_Launcher/` 下的启动脚本读取这些变量拼装应用命令行（例如 Python 启动参数），同时把 `--port`、`--listen` 等选项一次性传递给应用。

新增一个可配置项时，需要同时修改：主脚本默认值、对应 Editor 脚本（展示、切换、写回文件）、对应 App_Launcher 脚本（命令拼装）；若涉及启动器通用逻辑还需同步 Linux 端。

### SillyTavern 启动链路（Windows 代表）

`start_st.bat` 先在 `SillyTavern/` 执行 `npm install --no-save --no-audit --no-fund --omit=dev`，再调用 `bin/functions/Home/log_wrapper.bat` 启动 `node server.js`（存在 `certs/SillyTavernSSLInfo.txt` 时加 `--ssl`），输出经 PowerShell `Tee-Object` 写入 `bin/logs/st_console_output.log`，启动器轮询该日志扫描错误；`bin/logs/autorepair-setting.txt` 控制是否启用自动修复路径。Linux 端 `start_st` 逻辑内联在 `launcher.sh`。

### 菜单与新增应用流程

菜单层级统一为 Home → Update Manager / Toolbox（App Launcher、App Installer、App Uninstaller、Backup、Editor、Troubleshooting、SSL）/ Troubleshooting & Support。为一个新应用接入支持时：

1. 在主脚本变量区加入安装路径与模块默认值。
2. 在 `bin/functions/Toolbox/` 对应类别下新增 `install_*` / `start_*` / `uninstall_*`（及需要时的 `edit_*`）脚本，并遵守现有风格：标题与面包屑、`echo %blue_bg%[%time%]%reset%` 日志、`git clone` 失败重试（`max_retries=3`）、Miniconda/Conda 环境激活、结束 `pause` 后返回上一级菜单。
3. 在主脚本对应菜单分支中增加选项与 `call`；Linux 端在 `launcher.sh` 的对应函数/菜单中实现或调用 `bin/functions_linux/` 脚本。
4. 编辑器类脚本基于父脚本环境的变量决定回跳菜单，注意 `setlocal` 会隔离变量作用域。

### 自更新与安装流程

- 启动器自身通过 `git fetch origin` 比较本地与上游提交检查更新，并可直接 `git pull` 自更新（见 `Launcher.bat` 顶部与 `check_launcher_updates` / 对应 Batch 逻辑）。
- `installer.bat` / `install.sh` 负责安装 Git、Node.js、Miniconda，克隆 `https://github.com/SillyTavern/SillyTavern.git`（及可选 Extras、XTTS），并在桌面创建快捷方式。
- 日志与状态文件写入 `bin/logs/`（被 `.gitignore` 忽略，含 `stl.log`、`st_console_output.log`、GPU/VPN/端口检测结果等）。

## 其他约定

- 文档为 `README.md`、`README-zh-cn.md`、`README-zh-tw.md`；GitHub Issue 模板与 `.github/labeler.yml` 依赖标题/正文中的带 emoji 平台标记（如 `🪟 Windows`）自动打标签。
- 仅有的 GitHub Actions 工作流是 issue labeler，没有 CI 构建或测试。
