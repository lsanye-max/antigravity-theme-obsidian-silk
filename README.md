# 幽岚素光 v3.1 (Obsidian Silk & Alabaster Mist) — Antigravity 极低 CPU 液态玻璃主题

专为 **Google Antigravity App（`v2.42.0+` 桌面端）** 打造的深浅双套光学液态玻璃主题（**v3.1 彻底修复 4K 屏主界面 CPU 飙高问题**）：

- **彻底告别 99°C 高 CPU 占用**：所有丝绸褶皱 `<path>` 与焦散线条全部改为 **100% 静态矢量**（零每帧路径重算、零粗描边重绘、零全屏 `<rect>` 过绘），内部光栅缓冲锁定为 `1280×720`（较 4K 软光栅减少 9 倍像素填充量，经 GPU 硬件平滑拉伸零马赛克），仅保留 3 个轻量径向光晕 `<circle>` 柔和游动。
- **额外附带 0% CPU 纯静态 4K 备用壁纸**：`assets/home-dark-static.svg` / `assets/home-light-static.svg`，笔记本续航或极限降温场景可随时切换。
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
