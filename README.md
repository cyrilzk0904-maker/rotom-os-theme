# Rotom OS — Antigravity UI Theme Plugin

> 洛托姆（No.479）天生就是能附身电子设备的等离子体宝可梦——还有什么比它更适合作为 AI Agent 的主题呢？  
> A sleek Dark & Light UI theme plugin for **Google Antigravity**, inspired by **Rotom (No. 479)** and its five classic Pokémon appliance forms.

---

## 特性亮点 / Features

- **欢迎页 → 对话页联动演出（Home → Chat Handoff）**
  - **欢迎页（New chat）**：极简微点阵「宝可梦 PC 盒」内带 `NO.479` 像素精灵球角标，**6 只原版游戏像素微缩图**（本体 + 加热 / 清洗 / 结冰 / 旋转 / 切割）在问候语正上方错峰 Q 弹悬浮待命。
  - **进入对话（Chat）**：发出消息后，**原始洛托姆**立刻“跳”到对话框上方右缘（`chatColumn`）原地蹦跳冒像素电火花陪你干活，其余五形态退居对话背景右下角极简 HUD 槽位待命。
- **100% 纯矢量轻量动态 SVG**：零外链、零大图依赖，全套插件总大小不到 330 KB，开启 `pixelated` 锐化且完整支持 `prefers-reduced-motion`。
- **深浅双模式高对比度配色（WCAG AA）**：
  - **Dark（Plasma Command Deck）**：深海科技蓝 `#0c111b` + 等离子橙 `#ff6b35` + 电光青 `#5be7ff`
  - **Light（Rotom Phone Studio）**：清爽冰白 `#f3f6fb` + 朱橙 `#cf4110` + 深青 `#007094`

---

## 快速安装 / Installation

### 方式一：一行 Git 命令安装（推荐）

**macOS / Linux:**
```bash
git clone https://github.com/cyrilzk0904-maker/rotom-os-theme.git ~/.gemini/config/plugins/rotom-os
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/cyrilzk0904-maker/rotom-os-theme.git "$env:USERPROFILE\.gemini\config\plugins\rotom-os"
```

### 方式二：手动下载 ZIP 安装

1. 下载本仓库 ZIP（或 Release 中的 `rotom-os-v1.0.0.zip`）并解压。
2. 将解压后的文件夹重命名为 `rotom-os`，放到 Antigravity 全局插件目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\rotom-os`
   - **macOS / Linux**：`~/.gemini/config/plugins/rotom-os`

### 启用主题 / Apply Theme

1. 安装完成后，Antigravity 会自动发现插件（如界面未及时刷新，可重启一次桌面端）。
2. 打开左侧 **插件（Plugins / Customizations） → Rotom OS → Themes**，点击 **Apply** 即可启用。
3. 随时可在 **Settings → Appearance → Preset** 中切换深浅模式或恢复 `Default`。

---

## 目录结构 / Structure

```text
rotom-os/
├── plugin.json
├── README.md
├── LICENSE
├── themes/
│   ├── rotom-os-dark.json
│   └── rotom-os-light.json
└── assets/
    ├── logo.svg
    ├── home-dark.svg
    ├── home-light.svg
    ├── chat-dark.svg
    ├── chat-light.svg
    ├── chat-column-dark.svg
    └── chat-column-light.svg
```

---

## 致谢与版权声明 / Credits & Disclaimer

- 本主题为**非商业宝可梦同人二创（Fan-made, Non-commercial）**，仅用于个人界面美化与社区交流。
- Pokémon 及 Rotom（洛托姆）相关角色与原版游戏像素形象版权归 Nintendo / Creatures Inc. / GAME FREAK inc. / The Pokémon Company 所有。
- 像素微缩图数据致谢开源项目 [msikma/pokesprite](https://github.com/msikma/pokesprite)。
- 主题配置文件、配色方案、SVG 布局与动效代码采用 MIT License 开源。
