# 幽岚素光 v3.0 (Obsidian Silk & Alabaster Mist) — Antigravity 液态玻璃动态主题

专为 **Google Antigravity App（`v2.42.0+` 桌面端）** 打造的深浅双套光学液态玻璃主题（v3.0 满帧高刷与浅色流光升级）：

- **原生 60Hz / 120Hz / 144Hz 满帧丝滑 + 4K 零马赛克 + 极低内存**：Home 与 Chat 全部升级为**高阶纯矢量 CSS-SVG 多层丝绸光幕**（仅驱动 GPU 合成层 `transform`/`opacity`，零 `feGaussianBlur`、零 JS、单张 `< 7 KB`），直接跑满显示器原生高刷，彻底告别位图低帧率与色带马赛克。
- **主界面 Home（10–14 秒优雅可见流动）**：
  - **幽岚 · Dark (`assets/home-dark.svg`)**：黑曜深空底 + 青碧与深靛蓝大跨度交错丝绸光带 + 香槟金/青碧焦散高光脊线。
  - **素光 · Light (`assets/home-light.svg`)**：珍珠白底 + 显著强化的青瓷碧、冰雾蓝、暖香槟丝绸流光带 + 亮白焦散高光脊线，一眼看清丝绸在优雅流动。
- **对话界面 Chat（24–32 秒极慢透明底）**：`assets/chat-dark.svg` / `assets/chat-light.svg` 保留丝滑柔和的透明底光影。
- **斜杠命令 `/` 浮层菜单高对比度**：所有弹窗、下拉框、`/` 补全与 `@` 提及菜单强制 **94–95% 高不透明度磨砂底** + 明确选中行高亮。

---

## 在任意电脑上安装与应用

### 第一步：拉取 / 更新 v3.0 到本地插件目录

- **Windows（PowerShell，无需安装 Git）**：
```powershell
$dst = "$HOME\.gemini\config\plugins\obsidian-silk-theme"
$zip = "$env:TEMP\obsidian-silk.zip"
$tmp = "$env:TEMP\obsidian-silk-extract"
Invoke-WebRequest "https://github.com/lsanye-max/antigravity-theme-obsidian-silk/archive/refs/heads/main.zip" -OutFile $zip
if (Test-Path $tmp) { Remove-Item $tmp -Recurse -Force }
Expand-Archive $zip -DestinationPath $tmp -Force
New-Item -ItemType Directory -Path $dst -Force | Out-Null
Copy-Item "$tmp\antigravity-theme-obsidian-silk-main\*" $dst -Recurse -Force
Remove-Item "$dst\assets\*.webp" -ErrorAction SilentlyContinue
Remove-Item $zip,$tmp -Recurse -Force
Write-Host "v3.0.0 更新成功！" -ForegroundColor Green
```

- **macOS / Linux（有 Git）**：
```bash
# 首次安装
git clone https://github.com/lsanye-max/antigravity-theme-obsidian-silk.git ~/.gemini/config/plugins/obsidian-silk-theme

# 已有旧版则直接更新
git -C ~/.gemini/config/plugins/obsidian-silk-theme pull
```

### 第二步：在本机桌面端 Antigravity App（**Local 本地对话**）中运行 `/theme` 生效

```text
/theme Update the existing plugin at ~/.gemini/config/plugins/obsidian-silk-theme using its updated theme-spec.json (v3.0.0). Switch all wallpapers to the new native 60Hz+ pure vector CSS-SVG files: assets/home-dark.svg (Dark Home), assets/chat-dark.svg (Dark Chat), assets/home-light.svg (Light Home), and assets/chat-light.svg (Light Chat). Keep sidebar, chat bubbles, code blocks, and composer as refined translucent liquid glass, AND enforce high-opacity frosted surfaces (94% dark rgba(11,18,27,0.94) with #F2F8F6 text and rgba(124,234,208,0.18) active highlight; 95% light rgba(252,254,253,0.95) with #0F1F1B text and rgba(24,100,84,0.14) active highlight) for ALL floating popovers, dropdowns, tooltips, slash-command (/) autocomplete menus, and @ mention menus.
```

执行完点击插件卡片上的 **Apply**（或在 **Settings > Appearance > Preset** 重新点选一下主题）即可体验 60Hz/120Hz/144Hz 满帧丝绸流动！
