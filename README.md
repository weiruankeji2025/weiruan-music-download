**[中文](README.md) | [English](README.en.md)**

# 威软音乐下载神器

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-music-download)](https://github.com/weiruankeji2025/weiruan-music-download)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)
[![Version](https://img.shields.io/badge/version-1.4.1-blue.svg)](https://github.com/weiruankeji2025/weiruan-music-download)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Ready-brightgreen.svg)](https://www.tampermonkey.net/)

**全网音乐免费下载神器** — 一款强大的油猴脚本，支持主流音乐平台音乐下载，操作简单，一键下载最高音质音乐。

## 功能亮点

- **多平台支持**：网易云音乐、QQ音乐、酷狗音乐、酷我音乐、咪咕音乐、喜马拉雅、B站等
- **智能捕获**：自动从页面网络请求中捕获音频 URL，支持 XHR / Fetch / Blob
- **精美界面**：现代化 UI 设计，悬浮按钮 + 弹窗交互，使用便捷
- **智能推荐**：自动检测文件大小，推荐最高质量的音频文件（标记为 ★）
- **一键下载**：自动检测当前播放歌曲，一键即可下载
- **暗色模式**：自动适应系统暗色模式

支持的平台：网易云音乐（music.163.com）、QQ音乐（y.qq.com）、酷狗音乐（www.kugou.com）、酷我音乐（www.kuwo.cn）、咪咕音乐（music.migu.cn）、喜马拉雅（www.ximalaya.com）、哔哩哔哩（www.bilibili.com）。

音质等级参考：标准 128kbps MP3、高品 192kbps MP3、极高 320kbps MP3、无损 800-1400kbps FLAC。

### 平台状态（2026-12-21 抽测，如实标注）

主路径是**播放时捕获音频 URL**（先播放再点悬浮按钮）；下表说的是各平台 API 兜底/信息接口的状态，捕获主路径需在浏览器里实测。

| 平台 | API 兜底状态 | 说明 |
|---|---|---|
| 网易云音乐 | ✅ 已修复 | paugram 兜底改按现行扁平结构取顶层 `link`；已 404 的 autumnfish 兜底已移除。官方外链对付费/VIP 曲可能跳转 404 |
| QQ音乐 | ⚠️ 信息已修复、下载靠捕获 | 歌曲信息字段已更新为现字段 `name/title`、`album.name`（兼容旧 `songname/albumname`）；下载链接仍主要靠播放捕获，API 直链未实现 |
| 酷狗音乐 | ⚠️ 接口还活着 | `play/getdata` 抽测有响应，未做真实歌曲端到端验证 |
| 酷我音乐 | ❌ API 未验证可用 | 旧版写死的 `kw_token` 已删除（见下）；无有效 token 时接口返回 `success:false`「The request is illegal!」。现改为页面 cookie 现取、或用户自填、或留空，但**未验证能拿到直链**，实际请靠播放捕获 |
| 喜马拉雅 | ❌ API 未验证可用 | `revision/play/v1/audio` 抽测返回 404/超时，接口是否改版未核实；实际请靠播放捕获 |
| 咪咕 / B站 | ⚠️ 靠捕获 | 无 API 兜底，靠播放捕获；B站接口抽测被反爬拦截（412），未核实 |

> **酷我 token 说明**：脚本不再内置任何 token。请求时先从当前酷我页面 cookie 现取 `kw_token`；取不到时可用油猴菜单「设置酷我 kw_token（可选）」填入你自己的（只存本地油猴存储，留空清除）；都不填就留空请求。旧版本里写死过的 token 应视为已公开暴露，不要再复用。

## 安装 / 使用

### 1. 安装浏览器扩展

任选其一：Chrome / Edge 用 [Tampermonkey](https://www.tampermonkey.net/)，Firefox 用 Greasemonkey，Safari 用 Userscripts。

### 2. 安装脚本

点击安装：**[weiruan-music-downloader.user.js](weiruan-music-downloader.user.js)**

或手动安装：打开 `weiruan-music-downloader.user.js` 复制全部内容，在 Tampermonkey 管理面板创建新脚本，粘贴代码并保存。

### 基本使用

1. 打开支持的音乐网站
2. **先播放**你想下载的音乐（脚本会自动捕获播放的音频链接）
3. 点击页面右下角的**紫色悬浮按钮**
4. 在弹出的窗口中查看捕获到的音频链接
5. 选择文件大小最大的链接下载（推荐标记为 ★ 的链接）

### 注意事项

1. **仅供学习研究使用**：请支持正版音乐，尊重版权
2. **VIP 歌曲**：部分 VIP 专属歌曲可能无法下载或只能下载试听版本
3. **网络要求**：需要稳定的网络连接
4. **浏览器兼容**：推荐使用 Chrome、Firefox、Edge 等现代浏览器

### 常见问题

- **显示"未捕获到音频链接"？** 请确保音乐正在播放；已在播放则尝试刷新页面后重新播放。
- **有些歌曲无法下载？** 部分歌曲因版权限制或需要 VIP 权限，可能无法获取下载链接。
- **QQ音乐无法捕获？** 请刷新页面后再播放音乐；检查控制台是否显示"XHR Hook已注入到realWindow"。
- **酷我 / 喜马拉雅点下载没直链？** 这两家 API 兜底目前未验证可用（见上表），请先播放、从捕获到的音频链接里下载。
- **如何选择最佳音质？** 脚本会自动检测文件大小并推荐（标记 ★），一般文件越大音质越好。

### 更新日志（节选）

- **v1.4.1**（2026-12-21）：删除写死的酷我 `kw_token`，改页面 cookie 现取 / 油猴菜单用户自填 / 留空；网易云 paugram 兜底改按扁平结构取 `link`，移除已 404 的 autumnfish 兜底；QQ 歌曲信息更新为现字段 `name/title`、`album.name`（兼容旧字段）；README 如实标注酷我/喜马拉雅 API 未验证可用。新增结构解析单测 `tests/parsers.test.js`（`node --test tests/parsers.test.js`）

- **v1.4.0**：修复 QQ音乐无法捕获音频的问题；使用 unsafeWindow 绕过 Tampermonkey 沙箱限制
- **v1.3.0**：增强音频捕获，添加 XHR/Fetch 响应深度解析、Blob 音频捕获、AudioContext Hook
- **v1.2.0**：文件大小检测、过滤无效小文件（<100KB）、按文件大小排序推荐最大文件
- **v1.0.0**：首次发布，支持网易云、QQ、酷狗、酷我、咪咕、喜马拉雅、B站

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [weiruan-music](https://github.com/weiruankeji2025/weiruan-music) — 现代化网页音乐播放器（多家云盘存储）
- [weiruan-youtube-Download](https://github.com/weiruankeji2025/weiruan-youtube-Download) — YouTube 下载工具集

## License

[GPL-3.0](LICENSE)
