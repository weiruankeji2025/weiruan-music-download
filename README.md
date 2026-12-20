# 威软音乐下载神器

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-music-download)](https://github.com/weiruankeji2025/weiruan-music-download)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)
[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg)](https://github.com/weiruankeji2025/weiruan-music-download)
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
- **如何选择最佳音质？** 脚本会自动检测文件大小并推荐（标记 ★），一般文件越大音质越好。

### 更新日志（节选）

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
