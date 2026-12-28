# 幽岚素光 v2.0 (Obsidian Silk & Alabaster Mist) — Antigravity 液态玻璃动态主题

专为 **Google Antigravity App（`v2.42.0+` 桌面端）** 打造的深浅双套光学液态玻璃主题（v2.0 全面画质与可读性升级）：

- **主界面 Home — 1080p 高清无马赛克 + 10.8 秒舒缓流动**：`assets/home-dark.webp` / `assets/home-light.webp` 升级为 **`1920×1080 / q=94`** + 亚像素防色带抖动（dither），在 4K 屏下同样细腻顺滑、彻底消除暗部 8×8 马赛克与色带，去掉细碎星点，保留纯粹丝滑的流体丝绸焦散光影。
- **对话界面 Chat — 4K 无限清晰零马赛克**：`assets/chat-dark.svg` / `assets/chat-light.svg` 改为纯矢量高阶 CSS-SVG 极慢光幕（`< 4 KB`，26–34 秒极慢呼吸），任何高分屏下绝对零马赛克、不占内存。
- **斜杠命令 `/` 与所有浮层菜单高对比度**：所有弹窗、下拉框、`/` 斜杠命令补全与 `@` 提及菜单均采用 **94–95% 高不透明度磨砂底** + 明确选中行高亮，彻底杜绝文字穿透看不清。

---

## 在任意电脑上安装与应用

### 首次安装（克隆到本地插件目录）

```bash
# macOS / Linux
git clone https://github.com/lsanye-max/antigravity-theme-obsidian-silk.git ~/.gemini/config/plugins/obsidian-silk-theme
```

```powershell
# Windows (PowerShell)
git clone https://github.com/lsanye-max/antigravity-theme-obsidian-silk.git "$HOME\.gemini\config\plugins\obsidian-silk-theme"
```

### 已有旧版本？直接一键拉取 v2.0 更新

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/obsidian-silk-theme pull
```

```powershell
# Windows (PowerShell)
git -C "$HOME\.gemini\config\plugins\obsidian-silk-theme" pull
```

### 在本机桌面端 Antigravity App（**Local 本地对话**）中运行以下 `/theme` 指令生效

```text
/theme Update the existing plugin at ~/.gemini/config/plugins/obsidian-silk-theme using its updated theme-spec.json (v2.0.0). Use assets/home-dark.webp for Dark Home and assets/chat-dark.svg for Dark Chat; use assets/home-light.webp for Light Home and assets/chat-light.svg for Light Chat. Keep sidebar, chat bubbles, code blocks, and composer as refined translucent liquid glass, AND critically enforce high-opacity frosted surfaces (94% dark rgba(11,18,27,0.94) with #F2F8F6 text and rgba(124,234,208,0.18) active highlight; 95% light rgba(252,254,253,0.95) with #0F1F1B text and rgba(24,100,84,0.14) active highlight) for ALL floating popovers, dropdowns, tooltips, slash-command (/) autocomplete menus, and @ mention menus so command text is always razor-sharp and never bleeds through.
```

完成后点击插件卡片上的 **Apply**（或在 **Settings > Appearance > Preset** 中重新选择 **Obsidian Silk** / **Alabaster Mist**）即可立即生效。
