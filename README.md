<div align="center">

# ArchConfig

**A self-installing Arch Linux + Hyprland desktop.**

Arch Linux · Wayland · Hyprland (Lua) · Wallust · GPL-3.0

[特性](#features) · [截图](#screenshots) · [快速开始](#install) · [快捷键](#keybindings) · [Shell 工具库](#bash) · [常见问题](#faq)

</div>

---

> **一句话**：这不是一份只供观赏的截图合集——`install.sh` 会装好 143 个依赖、把配置部署进 `~/.config`，重启后就是下面截图里的桌面。

大多数人放弃 Arch，不是因为装不上，而是装完之后的那三天：字体、输入法、主题、状态栏、快捷键、Shell 补全，每一项都要单独查文档、单独调。这个仓库把这些环节收进一条可复现的安装流程，让「重装系统」重新变成一件小事。

**102** 快捷键绑定 · **18** 功能脚本 · **143** 依赖包 · **349** Shell 别名 · **72** Shell 函数 · **20+** 配置模块

<a id="features"></a>

## 特性亮点

| | 特性 | 说明 |
| :-: | --- | --- |
| 🧩 | **可复现的一键安装** | 依赖、配置模块、Fish 插件、系统服务全部由 `install.sh` 完成；装包失败自动重试并回退 `pacman`，已在 Docker 中完整跑通 |
| 🪄 | **Lua 化的 Hyprland** | 配置是代码而不是静态文本：变量、循环、事件回调。HDMI 热插拔时自动切换镜像与缩放（1.25 ↔ 2.0）并重设壁纸 |
| 🌀 | **滚动布局与动效** | 默认 `scrolling` 布局，列宽 0.45；圆角 20、模糊 7×2、激活/非激活透明度 0.87/0.70，全套自定义贝塞尔曲线 |
| 🎨 | **从壁纸生成的主题** | Wallust 取色后，Hyprland 边框与 Rofi 菜单跟随；仓库内附 Waybar 配色模板，一行 `@import` 即可接入 |
| 🇨🇳 | **中文优先** | fcitx5 云拼音 / 简繁转换 / 快速短语，Maple Mono NF CN 等宽字体，QQ / Chrome / Electron 的 Wayland flags 已就位 |
| 🧰 | **工程化的 Shell** | Bash + Fish 双配置：349 个别名与 72 个函数，fzf 驱动的 tmux 会话管理、Docker / MySQL 快捷操作、批量重命名、HTTP 调试、代理开关 |

<a id="screenshots"></a>

## 屏幕截图

> 全部截图取自日常使用环境，未经额外美化。

<div align="center">

**Android Studio** · 主力开发环境

<img src="https://github.com/user-attachments/assets/c9576a59-6fef-4066-a88a-cd968d405c99" width="100%" alt="ArchConfig 的 Android Studio 界面">

</div>

<br />

<div align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/833f53f1-bf95-4fd0-b753-169e3deb004f" width="100%" alt="ArchConfig 的 Kitty 终端界面">
<br />
<sub><b>Kitty</b> · GPU 加速终端</sub>
</td>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/8b0ddb4d-2292-4ac9-9c00-c5790a92b8be" width="100%" alt="ArchConfig 的 LinuxQQ 界面">
<br />
<sub><b>LinuxQQ</b> · Wayland 原生客户端</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/4ecd40bd-9914-4783-98ba-5bf370a39904" width="100%" alt="ArchConfig 的 SwayNC 通知中心">
<br />
<sub><b>SwayNC</b> · 通知中心</sub>
</td>
<td align="center" width="50%">
<img src="https://github.com/user-attachments/assets/ec4e8a75-728a-47a5-8e17-1cc8439130b9" width="100%" alt="ArchConfig 的 VS Code 界面">
<br />
<sub><b>VS Code</b> · 日常编辑器</sub>
</td>
</tr>
<tr>
<td colspan="2" align="center">
<img src="https://github.com/user-attachments/assets/d63aa98c-baad-4360-962f-23e935ebbc11" width="100%" alt="ArchConfig 的 Neovim 界面">
<br />
<sub><b>Neovim</b> · 终端编辑器</sub>
</td>
</tr>
</table>
</div>

<a id="stack"></a>

## 技术栈

| 层 | 组件 | 职责 | 配置 |
| --- | --- | --- | --- |
| 合成器 | **Hyprland**（Lua） | 窗口管理、布局、动画、显示器事件 | [hyprland.lua](./config/hypr/hyprland.lua) |
| 状态栏 | **Waybar** | 工作区、系统状态、自定义模块、CAVA 可视化 | [config](./config/waybar/config) · [style.css](./config/waybar/style.css) |
| 启动器 | **Rofi** | 应用启动、剪贴板、壁纸、计算器、表情、搜索 | [rofi/](./config/rofi/) |
| 通知中心 | **SwayNC** | 通知聚合、勿扰模式 | [config.json](./config/swaync/config.json) |
| 终端 | **Kitty** | GPU 加速终端 | [kitty.conf](./config/kitty/kitty.conf) |
| 文件管理 | **Thunar** | 图形文件管理与自定义动作 | [Thunar/](./config/Thunar/) |
| 锁屏 · 空闲 | **Hyprlock** · **Hypridle** | 锁屏验证与自动熄屏 / 挂起 | [hyprlock.conf](./config/hypr/hyprlock.conf) · [hypridle.conf](./config/hypr/hypridle.conf) |
| 电源菜单 | **Wlogout** | 注销 / 关机 / 重启 | [style.css](./config/wlogout/style.css) |
| 剪贴板 | **cliphist** + **wl-clip-persist** | 文本 / 图片历史，重启不丢 | [ClipManager.sh](./config/hypr/scripts/ClipManager.sh) |
| 壁纸 | **awww** | 壁纸切换与过渡动画 | [WallpaperSelect.sh](./config/hypr/scripts/WallpaperSelect.sh) |
| 主题链 | **Wallust** · **Kvantum** · **qt5ct/qt6ct** · **GTK** | 取色生成与 Qt / GTK 统一 | [wallust/](./config/hypr/wallust/) · [Kvantum/](./config/Kvantum/) |
| 输入法 | **fcitx5** | 中文输入、云拼音、简繁转换 | [fcitx5/conf/](./config/fcitx5/conf/) |
| Shell | **Bash** · **Fish** | 函数库与交互式 Shell | [bash.bashrc](./etc/bash.bashrc) · [fish/](./config/fish/) |
| 增强 | **Pyprland** | 下拉终端、快速运行、缩放 | [config.toml](./config/pypr/config.toml) |
| 字体 | **Maple Mono NF CN** · **Noto** · **Font Awesome** | 界面、终端与图标字体 | [install.sh](./install.sh) |

<a id="structure"></a>

## 项目结构

> 只列出主要路径；`config/` 下的大部分目录会以符号链接的形式出现在 `~/.config`。

```
ArchConfig/
├── config/                     # 用户级配置 → 符号链接到 ~/.config
│   ├── hypr/                   # Hyprland：Lua 主配置、锁屏、空闲、18 个脚本、Wallust 模板
│   ├── waybar/                 # 状态栏：config、4 组模块、CSS、Wallust 输出
│   ├── rofi/                   # 13 套 rasi 主题（另有 1080p / 1440p 变体）
│   ├── swaync/  wlogout/       # 通知中心 / 电源菜单
│   ├── kitty/                  # 终端与主题
│   ├── fcitx5/                 # 中文输入法
│   ├── fish/                   # Fish 配置与插件清单
│   ├── Thunar/  swappy/  fastfetch/  pypr/  cava/
│   ├── qt5ct/  qt6ct/  Kvantum/  gtk-3.0/  gtk-4.0/
│   ├── xsettingsd/             # Qt / GTK 主题链
│   └── *-flags.conf            # Chrome / Electron / QQ 的 Wayland flags
├── etc/                        # 系统级配置
│   ├── bash.bashrc             # 141 别名 + 32 函数
│   ├── pacman.conf  makepkg.conf  environment  profile  safe-rm.conf
│   ├── default/grub
│   ├── modprobe.d/rtw88.conf   # RTL88xx 无线网卡
│   ├── NetworkManager/conf.d/  # 关闭 Wi-Fi 省电
│   ├── pam.d/hyprlock          # 锁屏 PAM
│   └── systemd/                # journald / system.conf / zram
├── home/                       # GTK 主题、图标、gtkrc-2.0
├── local/share/                # fcitx5 主题与字体
├── Misc/firefox/               # user.js 隐私与性能调优
├── Pictures/wallpapers/        # 壁纸目录
├── usr/local/bin/rm            # safe-rm 包装
├── install.sh                  # 一键安装脚本
├── arch_note.md                # Arch 安装笔记
└── README.md
```

<a id="install"></a>

## 快速开始

### 前置条件

| 项目 | 要求 |
| --- | --- |
| 系统 | Arch Linux 或 Arch 系发行版（依赖 `pacman`、`yay` 与 archlinuxcn 源） |
| 权限 | 普通用户 + `sudo`；脚本会拒绝以 root 身份直接运行 |
| 网络 | 可访问 GitHub、AUR 与 archlinuxcn |
| 环境 | 建议在全新系统上安装；脚本会覆盖 `/etc` 下的同名配置 |

> ⚠️ **动手之前**：`install.sh` 会写入 `/etc/pacman.conf`、`/etc/bash.bashrc`、`/etc/profile`、`/etc/environment`、`/etc/pam.d/hyprlock` 等系统文件，并移除 `~/.config` 下的同名目录后建立符号链接。请先备份：`cp -a ~/.config ~/.config.bak`。

### 安装

```bash
git clone https://github.com/LibreGML/ArchConfig.git
cd ArchConfig
./install.sh
```

脚本最后会提示重启。首次运行需要输入 sudo 密码，中间请保持网络畅通。

### 安装脚本做了什么

| # | 步骤 | 说明 |
| :-: | --- | --- |
| 1 | 写入软件源 | 部署 `/etc/pacman.conf`，启用 archlinuxcn，刷新软件源 |
| 2 | 同步资源 | 初始化 Git LFS，拉取字体 / 主题等大文件 |
| 3 | 准备 yay | 已安装则跳过，否则从 archlinuxcn 安装 AUR 助手 |
| 4 | 安装依赖 | 143 个核心包；每个包最多重试多次，失败后回退 `pacman`，最后统一补装 |
| 5 | 可选组件 | AUR 可选包（微信、WPS、Android SDK 等）安装失败只警告，不阻塞流程 |
| 6 | 部署系统配置 | `etc/` 下的 bash.bashrc、pacman、makepkg、PAM、GRUB、journald、zram、RTL88xx、Wi-Fi 省电策略 |
| 7 | 部署用户配置 | 20+ 个 `~/.config` 模块、flags 文件、Fish 插件与主题 / 图标建立符号链接 |
| 8 | 启用服务 | NetworkManager、PipeWire 用户服务；检测到 GRUB 时自动 `grub-mkconfig` |

### 安装之后

- [ ] 重启系统，让服务与内核参数生效
- [ ] 把壁纸放进 `~/Pictures/wallpapers`，按 <kbd>Super</kbd>+<kbd>W</kbd> 选择
- [ ] 确认字体：Maple Mono NF CN、Noto CJK、Font Awesome
- [ ] 按 <kbd>Super</kbd>+<kbd>I</kbd> 打开 `hyprland.lua`，改掉顶部的主修饰键 / 终端 / 文件管理器变量
- [ ] 手动完成安装脚本不会代劳的部分：GTK / Qt 主题、Firefox、IDE 与开发环境

> 如果 Rofi 字体在部分屏幕上偏小，修改 `~/.config/rofi/config.rasi` 中的字号即可；非 Arch 系统请从 [font.subf.dev](https://font.subf.dev/en/download) 下载 Maple Mono NF CN 并解压到 `~/.local/share/fonts`，再执行 `fc-cache -fv`。

<a id="keybindings"></a>

## 快捷键

> <kbd>Super</kbd> 即 Windows 键。下面 **102 条绑定 + 1 个触摸板手势**全部来自 [hyprland.lua](./config/hypr/hyprland.lua)，与配置文件一一对应。工作区号键由 `for i = 1, 10` 循环生成（每类 10 条）；表格按功能分组，含多方向 / 多工作区的行按绑定条数计，例如「4 条」表示四个方向各有一条。

### 应用与窗口（24 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Super</kbd>（单按） | 应用启动器 | Rofi drun，`release` 松手触发 |
| <kbd>Super</kbd>+<kbd>T</kbd> | 终端 | 变量 `term`，默认 Kitty |
| <kbd>Super</kbd>+<kbd>E</kbd> | 文件管理器 | 变量 `files`，默认 Thunar |
| <kbd>Super</kbd>+<kbd>F</kbd> | 文件浏览器 | Rofi filebrowser |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | Firefox | |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | 屏幕取色 | Hyprpicker，取色后复制 |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> | VS Code | |
| <kbd>Super</kbd>+<kbd>C</kbd> | 关闭窗口 | 关闭当前活动窗口 |
| <kbd>Alt</kbd>+<kbd>←</kbd>/<kbd>→</kbd>/<kbd>↑</kbd>/<kbd>↓</kbd> | 切换焦点 | 4 条，朝对应方向 |
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>←</kbd>/<kbd>→</kbd>/<kbd>↑</kbd>/<kbd>↓</kbd> | 移动窗口 | 4 条，朝对应方向 |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>←</kbd>/<kbd>→</kbd>/<kbd>↑</kbd>/<kbd>↓</kbd> | 调整窗口大小 | 4 条，每次 50px，`repeating` 长按连续 |
| <kbd>Super</kbd>+<kbd>↑</kbd> | 全屏 | `fullscreen` 切换 |
| <kbd>Super</kbd>+<kbd>↓</kbd> | 最大化 | `maximized` 切换 |
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>D</kbd> | 移入特殊工作区 | `special` |
| <kbd>Alt</kbd>+<kbd>U</kbd> | 切换特殊工作区 | 显示 / 隐藏 scratchpad |

### 工作区（37 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Super</kbd>+<kbd>1</kbd>…<kbd>0</kbd> | 切换工作区 | 10 条，`workspace 1..10` |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>1</kbd>…<kbd>0</kbd> | 移入并跟随 | 10 条 |
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>1</kbd>…<kbd>0</kbd> | 静默移入 | 10 条，`follow = false` |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>[</kbd> / <kbd>]</kbd> | 移到相邻工作区 | 2 条，`-1` / `+1` 并跟随 |
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>[</kbd> / <kbd>]</kbd> | 静默移到相邻 | 2 条 |
| <kbd>Alt</kbd>+<kbd>Tab</kbd> | 下一个工作区 | `e+1` 循环 |
| <kbd>Alt</kbd> + 滚轮上 / 下 | 上一个 / 下一个工作区 | 2 条，`mouse_up` / `mouse_down` |

### 系统与状态栏（8 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Del</kbd> | 退出会话 | 退出 Hyprland |
| <kbd>Super</kbd>+<kbd>L</kbd> | 锁屏 | `hyprlock -q` |
| <kbd>Super</kbd>+<kbd>I</kbd> | 编辑配置 | 用 Fresh 打开 `hyprland.lua` |
| <kbd>Ctrl</kbd>+<kbd>Super</kbd>+<kbd>O</kbd> | 电源菜单 | `Wlogout.sh` |
| <kbd>Ctrl</kbd>+<kbd>Super</kbd>+<kbd>R</kbd> | 重启 | `systemctl reboot` |
| <kbd>Ctrl</kbd>+<kbd>Super</kbd>+<kbd>P</kbd> | 关机 | `systemctl poweroff` |
| <kbd>Super</kbd>+<kbd>W</kbd> | 选择壁纸 | `WallpaperSelect.sh` |
| <kbd>Super</kbd>+<kbd>B</kbd> | 显示 / 隐藏状态栏 | 向 Waybar 发送 `SIGUSR1` |

### 工具与 Pyprland（5 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Super</kbd>+<kbd>S</kbd> | 网络搜索 | `RofiSearch.sh` |
| <kbd>Super</kbd>+<kbd>V</kbd> | 剪贴板历史 | `ClipManager.sh` |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | 通知中心 | `swaync-client -t -sw` |
| <kbd>Super</kbd>+<kbd>K</kbd> | 下拉终端 | `pypr toggle term` |
| <kbd>Super</kbd>+<kbd>Z</kbd> | 窗口缩放 | `pypr zoom` |

### 截图（6 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> | 区域截图 | `hyprshot -m region -z --clipboard-only` |
| <kbd>Super</kbd>+<kbd>F6</kbd> | 立即截图 | `ScreenShot.sh --now` |
| <kbd>Super</kbd>+<kbd>Shift</kbd>+<kbd>F6</kbd> | 区域截图 | `--area` |
| <kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>F6</kbd> | 延迟 5 秒 | `--in5` |
| <kbd>Super</kbd>+<kbd>Alt</kbd>+<kbd>F6</kbd> | 延迟 10 秒 | `--in10` |
| <kbd>Alt</kbd>+<kbd>F6</kbd> | 活动窗口截图 | `--active` |

### 媒体与功能键（11 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>XF86AudioRaiseVolume</kbd> | 音量 + | 长按连续 |
| <kbd>XF86AudioLowerVolume</kbd> | 音量 - | 长按连续 |
| <kbd>XF86AudioMute</kbd> | 静音 | |
| <kbd>XF86AudioMicMute</kbd> | 麦克风静音 | |
| <kbd>XF86AudioPause</kbd> / <kbd>XF86AudioPlay</kbd> | 播放 / 暂停 | 2 条，均映射 `--pause` |
| <kbd>XF86AudioNext</kbd> | 下一曲 | `--nxt` |
| <kbd>XF86AudioPrev</kbd> | 上一曲 | `--prv` |
| <kbd>XF86AudioStop</kbd> | 停止播放 | `--stop` |
| <kbd>XF86Sleep</kbd> | 挂起 | `systemctl suspend` |
| <kbd>XF86Rfkill</kbd> | 飞行模式 | `AirplaneMode.sh` |

### 鼠标与滚动布局（6 条）

| 快捷键 | 动作 | 说明 |
| --- | --- | --- |
| <kbd>Shift</kbd> + 鼠标左键拖动 | 移动窗口 | `mouse:272` |
| <kbd>Shift</kbd> + 鼠标右键拖动 | 调整窗口大小 | `mouse:273` |
| <kbd>Super</kbd>+<kbd>←</kbd> / <kbd>→</kbd> | 移动列 | 滚动布局 `move ±col` |
| <kbd>Super</kbd>+<kbd>=</kbd> / <kbd>-</kbd> | 调整列宽 | `colresize ±0.1` |

### 触摸板与笔记本（5 条 + 1 手势）

| 操作 | 动作 | 说明 |
| --- | --- | --- |
| 3 指左右滑动 | 切换工作区 | `hl.gesture`，1 个手势 |
| <kbd>XF86KbdBrightnessDown</kbd> / <kbd>Up</kbd> | 键盘背光 - / + | 长按连续 |
| <kbd>XF86MonBrightnessDown</kbd> / <kbd>Up</kbd> | 屏幕亮度 - / + | 长按连续 |
| <kbd>XF86TouchpadToggle</kbd> | 启用 / 禁用触摸板 | `TouchPad.sh` |

> ASUS 的 <kbd>XF86Launch1</kbd> / <kbd>XF86Launch3</kbd> / <kbd>XF86Launch4</kbd>（ROG 控制中心 / LED 模式 / 性能模式）由 `asusd` 与 `rog-control-center` 处理，不在 Hyprland 配置内；要使用请确认已安装 `asusctl`。

<a id="bash"></a>

## Shell 工具库

> 仓库同时提供 Bash 与 Fish 两套配置，安装脚本会全部部署：
>
> - **Bash**：[etc/bash.bashrc](./etc/bash.bashrc) — 1577 行，141 个别名、32 个函数，写入 `/etc/bash.bashrc`，对所有用户生效
> - **Fish**：[config/fish/config.fish](./config/fish/config.fish) — 1540 行，208 个别名、40 个函数，安装脚本会把默认 shell 切换为 Fish（下次登录生效）

### Bash 核心函数

#### 智能查找

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `findfile` | 按名称查找文件 | `findfile pattern` 或 `findfile /path pattern` |
| `finddir` | 按名称查找目录 | `finddir pattern` 或 `finddir /path pattern` |
| `findtext` | 在文件中搜索文本 | `findtext pattern`，优先使用 ripgrep |

- 递归搜索，自动跳过 `.git`、`node_modules` 等目录
- 彩色输出，限制结果数量，避免刷屏

#### 空目录清理

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `rmemptydir` | 递归删除空目录 | `rmemptydir` 或 `rmemptydir /path` |

- 拒绝操作系统关键目录；多轮扫描确保清理彻底；逐条输出删除结果

#### HTTP 调试

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `get` | 发送 GET 请求 | `get 'https://api.example.com' 'param=value'` |
| `post` | 发送 POST 请求 | `post 'https://api.example.com' '{"key":"value"}'` |

- 自动美化 JSON（依赖 `jq`）、URL 参数编码、10 秒超时保护、状态码与错误提示

#### 开发与目录

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `genkey` | 生成随机密钥 | `genkey` |
| `mine` | 修改文件所有权 | `mine file1 dir1` |
| `mktar` | 创建 tar 压缩包 | `mktar dir1 file1` |
| `mkcd` | 创建目录并进入 | `mkcd newdir` |

#### 批量重命名与替换

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `batchrename` | 正则批量重命名 | `batchrename 'old' 'new' file1 file2` |
| `multirename` | 交互式批量重命名 | `multirename file1 file2` |
| `replacetext` | 批量替换文件内容 | `replacetext '*.txt' 'old' 'new'` |

- 支持通配符与 Perl 正则，转义安全，替换前有确认

#### 交互式会话管理

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `tmuxmgr` | Tmux 会话管理界面 | `tmuxmgr` |

- fzf 交互式列表，实时显示会话；可进入、新建、删除会话

### Bash 别名速查

<details>
<summary><strong>Git</strong> · 20 个别名</summary>

| 别名 | 功能 | 完整命令 |
| --- | --- | --- |
| `g` | Git 缩写 | `git` |
| `ginit` | 初始化仓库 | `git init` |
| `gclone` | 浅克隆 | `git clone --recursive --depth=1` |
| `gadd` | 添加文件 | `git add` |
| `gcommit` | 提交 | `git commit` |
| `gupdate` | 快速提交全部改动 | `git add . && git commit -m "..."` |
| `gpush` | 推送 | `git push` |
| `gpull` | 拉取 | `git pull` |
| `gsync` | 同步当前分支 | `git pull origin <branch>` |
| `gsyncrebase` | Rebase 同步 | `git pull --rebase origin <branch>` |
| `pushremote` | 一键推送 | add → commit → pull → push |
| `gstatus` | 状态 | `git status` |
| `glog` | 日志 | `git log` |
| `gloggraph` | 图形化日志 | `git log --graph --oneline --all` |
| `gdiff` | 差异 | `git diff` |
| `greset` | 硬重置 | `git reset --hard` |
| `gundo` | 撤销上次提交 | `git reset --soft HEAD~1` |
| `gstash` | 暂存 | `git stash` |
| `gstashpop` | 恢复暂存 | `git stash pop` |
| `gwhatchange` | 交互式查看变更 | 选择提交查看详情 |

</details>

<details>
<summary><strong>Docker</strong> · 23 个别名</summary>

| 别名 / 函数 | 功能 | 用法 |
| --- | --- | --- |
| `dex` | 进入容器 | `dex container` |
| `dlogs` | 查看日志 | `dlogs container` |
| `dstart` / `dstop` / `drestart` | 启动 / 停止 / 重启 | `dstart container` |
| `drun` | 运行临时容器 | `drun image` |
| `drm` / `drmi` | 强制删除容器 / 镜像 | `drm container` |
| `dbuild` | 构建镜像 | `dbuild tag .` |
| `dpull` | 拉取镜像 | `dpull image:tag` |
| `dps` / `dpsa` | 运行中 / 全部容器 | `dps` |
| `dimages` | 镜像列表 | `dimages` |
| `dcup` / `dcdown` / `dcbuild` | Compose 启动 / 停止 / 构建 | `dcup` |
| `dtop` | 容器资源监控 | `dtop` |
| `dip` | 查看容器 IP | `dip` |
| `denter` | 智能进入容器 | `denter container` |
| `dcp` | 复制文件到容器 | `dcp src dest` |
| `drestore` | 重置 Docker 环境 | `drestore` |
| `dvol` / `dvollist` | 创建并使用 / 列出数据卷 | `dvol name /path image` |

自动检测 `docker-compose` 或 `docker compose`，提供统一命令接口。

</details>

<details>
<summary><strong>MySQL</strong> · 8 个快捷操作</summary>

| 别名 / 函数 | 功能 | 用法 |
| --- | --- | --- |
| `my` | 连接 MySQL | `my` |
| `my-ls` | 列出数据库 | `my-ls` |
| `my-tables` | 列出表 | `my-tables` |
| `my-conn` | 查看连接列表 | `my-conn` |
| `my-vars` | 查看变量 | `my-vars` |
| `my-backup` | 备份单个数据库 | `my-backup dbname` |
| `my-backup-all` | 备份所有数据库 | `my-backup-all` |
| `my-restore` | 恢复数据库 | `my-restore backup.sql.gz dbname` |

自动读取 `~/.my.cnf`，备份支持 gzip 压缩并带二次确认。

</details>

<details>
<summary><strong>文件 · 导航 · 服务 · 常用工具</strong></summary>

| 别名 | 功能 | 说明 |
| --- | --- | --- |
| `ls` / `l` / `ll` / `la` / `lsa` / `lst` / `sl` | 彩色文件列表 | 基于 eza 与图标字体，逐级回退到原生 `ls` |
| `..` / `...` / `....` / `.....` | 上 N 级目录 | |
| `home` / `cache` / `config` / `localshare` / `docs` / `downs` | 快速导航 | 一键进入常用目录 |
| `sc-start` / `sc-stop` / `sc-restart` / `sc-enable` / `sc-disable` | 服务管理 | systemctl 快捷操作 |
| `sc-status` / `sc-failed` / `sc-ls` / `boottime` | 服务状态 | 查看状态与启动耗时 |
| `sshd` / `dockerd` / `mysqld` | 启动常用服务 | |
| `_` / `sus` / `uncd` / `e` | sudo / 提权 / 返回上次目录 / 编辑器 | 编辑器按 Fresh → Vim → Nano 优先级选择 |
| `python` / `py` / `h` | Python3 / history | |
| `vim` / `nvim` / `nano` | 编辑器别名 | 统一指向首选编辑器 |
| `grubmk` | 更新 GRUB | |
| `btrfszip` | Btrfs 压缩优化 | |
| `diskinfo` / `ducks` / `dusort` / `topcpu` / `topmem` / `portproc` | 系统诊断 | 磁盘信息、大文件、CPU / 内存 Top 10、端口占用 |

</details>

<details>
<summary><strong>配置文件快速编辑</strong></summary>

| 函数 | 编辑的文件 |
| --- | --- |
| `bashrc()` | `/etc/bash.bashrc` |
| `localeconf()` | `/etc/locale.gen` |
| `systemconf()` | `/etc/systemd/system.conf` |
| `journalconf()` | `/etc/systemd/journald.conf` |
| `grubconf()` | `/etc/default/grub` |
| `makepkgconf()` | `/etc/makepkg.conf` |

自动检测可用编辑器，自动提权编辑只读文件。

</details>

### Fish Shell

> [config/fish/config.fish](./config/fish/config.fish)：1540 行，208 个别名、40 个函数。安装时通过 fisher 安装插件并切换默认 shell；下面的函数与别名均可直接使用。

#### Fish 插件（fisher 管理）

| 插件 | 作用 |
| --- | --- |
| `jethrokuan/z` | 目录跳转：`z 关键字`，按访问频率排序 |
| `patrickf1/fzf.fish` | fzf 集成：<kbd>Ctrl</kbd>+<kbd>R</kbd> 历史、<kbd>Ctrl</kbd>+<kbd>T</kbd> 文件、<kbd>Alt</kbd>+<kbd>C</kbd> 目录 |
| `ilancosman/tide` | 提示符主题 |
| `jorgebucaran/autopair.fish` | 自动配对括号与引号 |
| `gazorby/fish-abbreviation-tips` | 提示可展开的缩写 |
| `oh-my-fish/plugin-extract` | 统一解压：`x archive`（别名 `x`） |
| `meaningful-ooo/sponge` | 忘记 sudo 时清理上一条命令 |
| `nickeb96/puffer-fish` | 命令缩写扩展 |
| `jorgebucaran/nvm.fish` | Node 版本管理（`nvm install` / `nvm use`） |
| `jorgebucaran/fisher` | 插件管理器本身 |

> 插件清单共 10 个（含 `fisher` 与 `nvm.fish`）；安装脚本自动预装其中 8 个常用插件。

#### Fish 函数：文件与文本

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `findfile` | 按名称查找文件 | `findfile pattern [path]` |
| `finddir` | 按名称查找目录 | `finddir pattern [path]` |
| `findtext` | 搜索文件内容 | `findtext pattern [path]`，优先 ripgrep |
| `rmemptydir` | 递归删除空目录 | `rmemptydir [path]` |
| `replacetext` | 批量替换文件内容 | `replacetext '*.txt' 'old' 'new'` |
| `batchrename` | 正则批量重命名 | `batchrename 'old' 'new' files...` |
| `multirename` | 交互式批量重命名 | `multirename files...` |
| `mktar` | 创建 tar 压缩包 | `mktar dir1 file1` |
| `mkcd` | 创建目录并进入 | `mkcd "My Directory"` |

#### Fish 函数：网络、系统与密钥

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `get` | GET 请求，自动格式化 JSON | `get 'https://api.example.com' 'k=v'` |
| `post` | POST 请求 | `post 'https://api.example.com' '{"k":"v"}'` |
| `setproxy` | 设置 HTTP / HTTPS / ALL 代理 | `setproxy`（127.0.0.1:7897） |
| `noproxy` | 清除代理环境变量 | `noproxy` |
| `gateway` | 输出默认网关 | `gateway` |
| `battery` | 电池电量（upower） | `battery` |
| `mine` | 把文件 / 目录所有权改回当前用户 | `mine file dir` |
| `genkey` | 生成 32 字节 URL 安全随机密钥 | `genkey` |

#### Fish 函数：Arch 包管理

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `lastinstalled` | 最近安装 / 升级的包 | `lastinstalled [N]`，默认 50 条 |
| `fileinpkg` | 列出包内文件并按大小排序 | `fileinpkg <包名>` |
| `installfrom` | 从文本清单批量安装 | `installfrom packages.txt` |

#### Fish 函数：容器、Git 与数据库

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `dtop` | 容器资源监控 | `dtop` |
| `dip` | 查看容器 IP | `dip [container]` |
| `denter` | 智能进入容器 | `denter container` |
| `dcp` | 复制文件到容器 | `dcp src dest` |
| `drestore` | 重置 Docker 环境 | `drestore` |
| `dvol` / `dvollist` | 创建并使用 / 列出数据卷 | `dvol name /path image` |
| `gwhatchange` | 交互式查看 Git 变更 | `gwhatchange` |
| `pushremote` | 一键 add → commit → pull → push | `pushremote` |
| `my-backup` / `my-backup-all` | 备份单个 / 全部数据库 | `my-backup dbname` |
| `my-restore` | 恢复数据库 | `my-restore backup.sql.gz dbname` |

#### Fish 函数：开发与终端

| 函数 | 功能 | 用法 |
| --- | --- | --- |
| `setclip` | 把文本或文件写入剪贴板 | `setclip file` 或 `echo text \| setclip` |
| `buildwx` | 编译微信小程序并打开开发者工具 | `buildwx` |
| `yazi` | 文件管理器包装，退出后回到最后浏览目录 | `yazi [path]` |
| `tmuxmgr` | fzf 交互式 tmux 会话管理 | `tmuxmgr` |

> 另有内部辅助 `_detect_distro`、`_parse_find_args`、`_gradlew`（配合 `buildapp` / `cleanapp` / `runapp`），以及 `fish_command_not_found`：命令不存在时用 pkgfile 反查并提示 `pacman -S`。

#### Fish 别名精选（208 条中的高频部分）

| 别名 | 作用 |
| --- | --- |
| `pac` / `pacs` / `pacss` / `pacsyu` / `pacsyyu` / `pacscc` | pacman 安装、搜索、更新、清缓存 |
| `pacr` / `pacrsn` / `pacqo` / `pacqi` / `pacf` | 卸载、按文件查包、包信息、文件搜索 |
| `yays` / `yayss` / `yaysyu` / `installed` | yay 安装、搜索、更新、显式安装列表 |
| `syu` / `syyu` | 更新系统并同步 fisher 与补全 |
| `npmi` / `rundev` / `runbuild` / `newvue` | npm 安装、开发、构建、Vite 脚手架 |
| `mvninstall` / `mvncompile` / `mvnrun` | Maven 构建、编译、Spring Boot 运行 |
| `buildapp` / `cleanapp` / `runapp` | Gradle 构建、清理、安装 Debug |
| `ls` / `ll` / `l` / `la` / `tree` | eza 彩色列表与树状视图 |
| `catimg` / `diff` / `getclip` | Kitty 看图、Kitty diff、读剪贴板 |
| `x` | 统一解压（extract 插件） |
| `home` / `config` / `docs` / `downs` / `archconfig` | 常用目录一键跳转 |
| `sc-start` / `sc-stop` / `sc-restart` / `sc-status` / `sc-failed` | systemd 服务管理 |
| `journalclean` / `cacheclean` / `pkgclean` | 清理日志、缓存、包缓存 |
| `sduo` / `ayy` / `yyy` | 常见拼写错误纠正 |

> 交互细节：`tide` 提供提示符；`z` 按频率跳转目录；fzf 快捷键接管历史 / 文件 / 目录选择；`autopair` 自动补全括号；`sponge` 清理误输入的命令；`puffer-fish` 展开常用缩写。启动时若安装 fastfetch，会打印系统信息横幅。

<a id="theme"></a>

## 主题系统

主题由两层组成：**静态主题**（GTK / Kvantum / Qt）负责应用外观，**Wallust** 负责从壁纸提取配色并注入桌面组件。

| 环节 | 文件 | 说明 |
| --- | --- | --- |
| 取色 | `config/{hypr,waybar,rofi}/wallust/` | 生成的配色变量，随壁纸变化 |
| Hyprland | `require("wallust.wallust")` | 分组栏边框等使用 `Colors.colorN` |
| Rofi | `@theme "~/.config/rofi/wallust/colors-rofi.rasi"` | 启动器 / 剪贴板 / 壁纸菜单跟随配色 |
| Waybar | `config/waybar/wallust/colors-waybar.css` | 已生成配色，在 `style.css` 中加一行即可启用 |

```css
/* config/waybar/style.css */
@import url("wallust/colors-waybar.css");
```

- **WallpaperSelect.sh**：基于 awww + Rofi 的可视化壁纸选择器，支持过渡动画与 GIF 壁纸
- **静态主题**：`home/dot_themes/` 提供 Flat-Remix GTK 主题，`config/Kvantum/` 提供 Catppuccin（Latte / Mocha）、Colloid、MaterialAdw 四套 Qt 风格
- Wallust 本身未包含在依赖清单中，需要时通过 AUR / archlinuxcn 安装（`wallust`），生成配色后重启 Hyprland 生效

<a id="customize"></a>

## 自定义指南

| 想改什么 | 改哪里 |
| --- | --- |
| 主修饰键 / 终端 / 文件管理器 / 壁纸目录 | [hyprland.lua](./config/hypr/hyprland.lua) 顶部变量区 |
| 布局、圆角、模糊、透明度、动画曲线 | [hyprland.lua](./config/hypr/hyprland.lua) 的 `hl.config` / `hl.animation` 段 |
| 快捷键 | 同文件中的 `hl.bind` 段，一行一条 |
| 显示器缩放与多屏镜像 | 同文件中的 `hl.monitor` 与 `monitor.added/removed` 回调 |
| 状态栏外观与模块 | [waybar/style.css](./config/waybar/style.css) 与 `config/waybar/Modules*` |
| Rofi 主题与字号 | [rofi/](./config/rofi/) 下的 `*.rasi` |
| 快捷键提示面板 | [KeyHints.sh](./config/hypr/scripts/KeyHints.sh) |
| Shell 函数与别名 | [etc/bash.bashrc](./etc/bash.bashrc) |
| 安装的软件包 | [install.sh](./install.sh) 中的 `deps` 数组 |

添加一个快捷键：

```lua
hl.bind("SUPER + SHIFT + P", hl.dsp.exec_cmd("pavucontrol"))
```

<a id="compat"></a>

## 兼容性

| 环境 | 支持情况 |
| --- | --- |
| Arch Linux（x86_64） | ✅ 主力环境，安装脚本完整支持 |
| Arch 系发行版 | ⚠️ 可用，但依赖 pacman / yay / archlinuxcn，需自行处理差异 |
| 非 Arch 发行版 | ❌ 不保证，安装脚本不适用 |
| Wayland 会话 | ✅ 唯一支持的会话类型；X11 不适用 |
| ASUS G15 系列 | ✅ 键盘背光、亮度、触摸板与功能键 |
| Intel 笔记本 | ✅ 已适配亮度与电源相关配置 |
| 多显示器 | ✅ HDMI 插入自动镜像并切换缩放，拔出后恢复笔记本缩放并重设壁纸 |

<a id="faq"></a>

## 常见问题

<details>
<summary><strong>字体显示为方框 / 豆腐块</strong></summary>

安装以下字体后重新登录：`ttf-maplemono-nf-cn`、`noto-fonts-cjk`、`otf-font-awesome`、`ttf-dejavu`。非 Arch 系统从 [font.subf.dev](https://font.subf.dev/en/download) 下载 Maple Mono NF CN，解压到 `~/.local/share/fonts` 后执行 `fc-cache -fv`。

</details>

<details>
<summary><strong>Rofi 字体太小 / 太大</strong></summary>

修改 `~/.config/rofi/config.rasi` 中的字号。不同分辨率下推荐值不同，1440p 与 1080p 的配置分别在 `config/rofi/resolution/` 下。

</details>

<details>
<summary><strong>GTK / Qt 应用主题不一致</strong></summary>

静态主题需要在 qt5ct / qt6ct 与 GTK 设置中手动选择，并重新登录；Wallust 只负责生成配色，不负责应用主题注册。

</details>

<details>
<summary><strong>Waybar 没有出现</strong></summary>

先确认 `~/.config/waybar` 是指向本仓库的符号链接，再按 <kbd>Super</kbd>+<kbd>B</kbd> 显示 / 隐藏状态栏；仍无输出时在终端运行 `waybar` 查看报错。

</details>

<details>
<summary><strong>安装中断了，可以重跑吗？</strong></summary>

可以。脚本会跳过已安装的包、重建符号链接；建议重跑前确认 `/etc/pacman.conf` 已正确写入，否则 yay 可能不可用。

</details>

<details>
<summary><strong>为什么 Hyprland 用 Lua 而不是 hyprlang？</strong></summary>

Lua 能写变量、循环与事件回调：十组工作区绑定由循环生成，显示器热插拔由回调处理，配色从 Wallust 的模块直接 `require`。代价是需要 Hyprland 的 Lua 配置支持，升级前请留意版本变化。

</details>

<details>
<summary><strong>如何卸载 / 回滚？</strong></summary>

删除 `~/.config` 下指向本仓库的符号链接，恢复安装前的备份（`~/.config.bak`）；`/etc` 下的文件用备份或包管理器默认文件覆盖。仓库目前不提供独立卸载脚本。

</details>

<a id="contribute"></a>

## 参与贡献

- 发现 Bug 或有改进想法，欢迎提 Issue；提交 PR 前请先在本地跑一遍 `install.sh` 的相关步骤
- 修改快捷键、脚本或别名时，请同步更新本 README 与 `scripts/KeyHints.sh`，避免文档与配置脱节
- 新增配置目录时，记得在 `install.sh` 的 `configs` 映射表中登记，否则不会被部署

<a id="license"></a>

## 许可证与致谢

本项目以 [GPL-3.0](./LICENSE) 协议开源。

感谢这些项目的作者与社区：Hyprland、Waybar、SwayNC、Kitty、Rofi、Thunar、Hyprlock、Hypridle、Wlogout、Pyprland、Wallust、awww、cliphist、fcitx5、CAVA、Fastfetch、Maple Mono NF CN，以及 Flat-Remix、Catppuccin、Colloid 等主题的作者。

<div align="center">

**如果这套配置帮你省下了一个周末，点一个 ⭐ 就是最好的支持。**

</div>
