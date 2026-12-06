<div align="center">

# PasteSlot

**Type it once. Paste it anywhere.**

A tiny, fully-offline quick-paste tool for macOS and Windows.
9 hotkey slots, an unlimited snippet library, and a clipboard history — no account, no cloud, no tracking.

<br>

[**Download for Windows (.zip)**](https://github.com/KevinShavv/PasteSlot/releases/download/v1.0-preview/PasteSlot-Windows-v1.0-preview.zip)
&nbsp;·&nbsp;
[**Download for macOS (.dmg)**](https://github.com/KevinShavv/PasteSlot/releases/download/v1.0-preview/PasteSlot-Mac-v1.0-preview.dmg)
&nbsp;·&nbsp;
[All releases](https://github.com/KevinShavv/PasteSlot/releases)

<br>

<a href="videos/PasteSlot-Promo-EN.mp4"><img src="screenshots/preview-en.webp" width="760" alt="PasteSlot promo video — live preview"></a>

**▶ [Full promo video — 43 s · 1080p60 · with sound](videos/PasteSlot-Promo-EN.mp4)** · **[中文宣传片](videos/PasteSlot-Promo-ZH.mp4)**

<sub>The clip above is the promo, playing on a loop and muted. Click it — or either link — to watch the full 43-second video with sound.</sub>

<br>

<img src="screenshots/quick-window.png" width="760" alt="PasteSlot quick window">

</div>

---

<a name="english"></a>

## English

### The idea

You type the same things over and over — canned replies, prompts, addresses, screenshots, contract templates. Save them into **9 quick slots** and paste any one of them into any text field with a single keystroke. Only the **right-hand** Option / Alt is used, so it never fights with other apps' shortcuts.

### Shortcuts

| Keys | Action |
|---|---|
| **Right ⌥ / Right Alt** + 1–9 | Paste quick slot 1–9 |
| **Right ⌥ + ⌘** / **Right Alt + Ctrl** + 1–9 | Save the selection into a quick slot |
| **Right ⌥ / Right Alt** + 0 | Open the snippet panel (everything, searchable) |
| **Right ⌥ + ⌘** / **Right Alt + Ctrl** + 0 | Save the selected text to the library (unlimited) |

Any combination can be remapped in Settings, with a conflict-risk warning shown before you commit.

### Features

- **9 quick slots + unlimited library** — text, images and files
- **Clipboard history** — adjustable from 1 to 5000 entries; content flagged private by password managers is never recorded
- **Quick window & snippet panel** — click to paste, search, drag to reorder, batch actions
- **Clipboard restored after every paste** — your original copy is never lost
- **Sounds, open at login, English / Chinese UI, custom data location** — external drives work too

<img src="screenshots/snippet-panel.png" width="760" alt="Snippet panel with search">

### Install

| OS | Package | How |
|---|---|---|
| macOS 13+ | `PasteSlot-Mac-v1.0-preview.dmg` | Open the DMG, double-click “Install PasteSlot”, then turn PasteSlot on under System Settings → Privacy & Security → Accessibility |
| Windows 10 / 11 | `PasteSlot-Windows-v1.0-preview.zip` | Unzip, run `install.bat`, click “Install now”. No admin rights needed |

Grab both from [Releases](https://github.com/KevinShavv/PasteSlot/releases).

> **Windows users:** the zip is a source bundle, not a prebuilt EXE. `install.bat` compiles `PasteSlot.cs` on your machine with the C# compiler that already ships with Windows — so there is nothing to trust but the code you can read. It also means Windows SmartScreen has no reason to block an unknown binary.

### Privacy

PasteSlot contains **no networking code** — nothing is uploaded, synced or tracked. Everything is stored on your computer as plain files (`.txt`, `.png`, file copies). To back up or move to a new machine, just copy the data folder.

### Source code

The Windows build ships `PasteSlot.cs` inside the zip: `install.bat` compiles it locally with the C# compiler already in Windows. It is a single file, C# 5, with no third-party dependencies. The macOS build is native Swift/AppKit. See [License](LICENSE).

### Status

Current version **v1.0-preview**. Bugs and suggestions are welcome in [Issues](https://github.com/KevinShavv/PasteSlot/issues).

---

<a name="中文"></a>

## 中文

### 它解决什么

你反复输入同样的内容——预设回复、提示词、地址、截图、合同模板。把它们存进 **9 个快捷槽**，在任何输入框里一按就粘贴。只用**右边**的 Option / Alt，不会和其他软件的快捷键冲突。

### 宣传片

<a href="videos/PasteSlot-Promo-ZH.mp4"><img src="screenshots/preview-zh.webp" width="720" alt="PasteSlot 宣传片 实际画面预览"></a>

**▶ [完整中文宣传片 — 43 秒 · 1080p60 · 带声音](videos/PasteSlot-Promo-ZH.mp4)** · **[English promo](videos/PasteSlot-Promo-EN.mp4)**

<sub>上面这段是宣传片本身，正在无声循环播放。点它（或右边的链接）看完整的 43 秒带声音版本。</sub>

### 快捷键

| 按键 | 作用 |
|---|---|
| **右 ⌥ / 右 Alt** + 1~9 | 粘贴快捷槽 1~9 |
| **右 ⌥ + ⌘** / **右 Alt + Ctrl** + 1~9 | 把选中的内容存进快捷槽 |
| **右 ⌥ / 右 Alt** + 0 | 打开片段面板：全部内容，支持搜索 |
| **右 ⌥ + ⌘** / **右 Alt + Ctrl** + 0 | 把选中的文字存进片段库（条数不限） |

组合键可在设置里自定义，选好后会提示冲突风险。

### 功能

- **9 个快捷槽 + 无限片段库**：文字、图片、文件都能存
- **剪贴板记忆**：条数可设 1~5000；密码管理器标记为隐私的内容不会被记录
- **快捷窗口 / 片段面板**：点一下就粘贴，支持搜索、拖动排序、批量操作
- **粘贴后自动恢复剪贴板**：不会弄丢你原来复制的内容
- **音效、开机自启、中英双语、自选存储位置**（可以放外接硬盘）

### 安装

| 系统 | 安装包 | 方法 |
|---|---|---|
| macOS 13+ | `PasteSlot-Mac-v1.0-preview.dmg` | 打开后双击「安装 PasteSlot」，再到「系统设置 → 隐私与安全性 → 辅助功能」里打开开关 |
| Windows 10 / 11 | `PasteSlot-Windows-v1.0-preview.zip` | 解压后双击 `install.bat`，点「一键安装」；不需要管理员权限 |

到 [Releases](https://github.com/KevinShavv/PasteSlot/releases) 下载。

> **Windows 用户注意**：zip 里是源码包，不是现成的 exe。`install.bat` 会用 Windows 自带的 C# 编译器在你本机现场编译 `PasteSlot.cs`——你信的是能读到的代码，而不是一个来历不明的二进制；也因此不会有 SmartScreen 拦截「未知发布者」。

### 隐私

程序里**没有任何联网代码**：不上传、不同步、不统计。所有内容以普通文件（`.txt` / `.png` / 文件副本）保存在本机，备份或换电脑时拷走整个文件夹即可。

### 关于源码

Windows 安装包里带 `PasteSlot.cs`：`install.bat` 用 Windows 自带的 C# 编译器在本地现场编译。单文件、C# 5、零第三方依赖。macOS 版是原生 Swift/AppKit。见 [License](LICENSE)。

> 这个软件由 **Kevin Shaw** 独立开发。愿意改代码自己用没问题，但请不要换个名字当成自己的作品分发。

### 状态

当前版本 **v1.0-preview**（预览版）。遇到问题或有建议，欢迎提 [Issue](https://github.com/KevinShavv/PasteSlot/issues)。

---

<div align="center">

Made by **Kevin Shaw** ·
[GitHub](https://github.com/KevinShavv) ·
小红书 / Xiaohongshu `5548042542` ·
[Instagram](https://www.instagram.com/kevinshavv) ·
[X](https://x.com/UED2M)

Free for personal use and use within organizations. See [License](LICENSE).

</div>
