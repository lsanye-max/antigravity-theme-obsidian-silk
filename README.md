# 幽岚素光 (Obsidian Silk & Alabaster Mist) — Antigravity 液态玻璃动态主题

专为 **Google Antigravity App（`v2.42.0+` 桌面端）** 打造的深浅双套光学液态玻璃主题：
- **光学丝绸焦散壁纸**：由 WebGL2 流体焦散着色器烘焙为 4 张**无缝循环超轻量动态 WebP**（`640×360` GPU 双线性平滑缩放，极低内存与 CPU 占用）。
- **深浅双套**：
  - **幽岚 · Obsidian Silk（Dark）**：黑曜深空底 + 青碧丝绸光幕 + 香槟金焦散高光脊线。
  - **素光 · Alabaster Mist（Light）**：珠光云母白 + 青瓷薄雾 + 暖香槟晨光折射。
- **对话全局透明底**：对话态自动切换低对比度柔和壁纸（`chat-dark.webp` / `chat-light.webp`），搭配高折射磨砂玻璃气泡与代码块（WCAG AA 对比度达标）。

---

## 在任意电脑（当前电脑 / 家里电脑）上安装与应用

### 第一步：拉取主题插件到本地 Antigravity 插件目录

在终端（macOS / Linux）或 PowerShell（Windows）中运行：

```bash
# macOS / Linux
git clone https://github.com/lsanye-max/antigravity-theme-obsidian-silk.git ~/.gemini/config/plugins/obsidian-silk-theme
```

```powershell
# Windows (PowerShell)
git clone https://github.com/lsanye-max/antigravity-theme-obsidian-silk.git "$HOME\.gemini\config\plugins\obsidian-silk-theme"
```

> 以后如果在云端更新了主题，在任意一台电脑上进入该目录执行 `git pull` 即可自动热重载同步。

### 第二步：在本地 Antigravity App 中一键绑定并应用

打开本地桌面端 **Antigravity App（`v2.42.0+`）**，在对话框中发送以下 `/theme` 指令（它会自动读取你刚克隆到本地的 `theme-spec.json` 和 4 张无缝动态 `.webp` 壁纸，生成匹配当前 App 版本的 `themes/` 配置）：

```text
/theme Configure the existing plugin at ~/.gemini/config/plugins/obsidian-silk-theme using its theme-spec.json and bundled seamless animated WebP wallpapers (assets/home-dark.webp, assets/chat-dark.webp, assets/home-light.webp, assets/chat-light.webp). Create paired Dark ("Obsidian Silk") and Light ("Alabaster Mist") themes with translucent optical liquid-glass surfaces for sidebar, chat bubbles, code blocks, and composer so the animated wallpaper remains softly visible across the entire Chat view while preserving WCAG AA contrast.
```

完成后：
1. 点击对话中返回的插件卡片（或进入 **Plugins > Installed > Obsidian Silk & Alabaster Mist**），点击 **Apply**。
2. 随时可在 **Settings > Appearance > Preset** 中切换深浅预设或恢复默认主题。

---

## 文件说明

- `assets/home-dark.webp` / `assets/chat-dark.webp` — 幽岚（深色）主界面与对话透明底无缝动态壁纸
- `assets/home-light.webp` / `assets/chat-light.webp` — 素光（浅色）主界面与对话透明底无缝动态壁纸
- `theme-spec.json` — 深浅双套液态玻璃与 Prism 语法高亮色值规范
- `preview.html` — 本地浏览器可直接双击打开的 WebGL2 实时光学预览页
- `plugin.json` — Antigravity 标准插件清单
