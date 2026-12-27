> 🌐 [中文](README.md) | **English**

# WeiRuan Music Downloader

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-music-download)](https://github.com/weiruankeji2025/weiruan-music-download)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-weiruan.org-blue)](https://weiruan.org)
[![Version](https://img.shields.io/badge/version-1.4.1-blue.svg)](https://github.com/weiruankeji2025/weiruan-music-download)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Ready-brightgreen.svg)](https://www.tampermonkey.net/)

A userscript for downloading music from mainstream music platforms, designed to be simple: capture the audio while it plays and download the best quality found in one click.

## Features

- **Multi-platform**: NetEase Cloud Music, QQ Music, Kugou, Kuwo, Migu, Ximalaya, Bilibili, etc.
- **Smart capture**: automatically captures audio URLs from page network requests; supports XHR / Fetch / Blob
- **Polished UI**: modern interface with a floating button and dialog
- **Smart recommendation**: detects file sizes and recommends the highest-quality audio file (marked ★)
- **One-click download**: detects the currently playing song for one-click download
- **Dark mode**: follows the system dark mode automatically

Supported platforms: NetEase Cloud Music (music.163.com), QQ Music (y.qq.com), Kugou (www.kugou.com), Kuwo (www.kuwo.cn), Migu (music.migu.cn), Ximalaya (www.ximalaya.com), Bilibili (www.bilibili.com).

Quality reference: standard 128kbps MP3, high 192kbps MP3, very high 320kbps MP3, lossless 800–1400kbps FLAC.

### Platform status (spot-checked 2026-12-21, stated as-is)

The main path is **capturing the audio URL during playback** (play first, then click the floating button). The table below describes each platform's API fallback / info endpoints; the capture path itself needs testing in a real browser.

| Platform | API fallback status | Notes |
|---|---|---|
| NetEase Cloud Music | ✅ Fixed | The paugram fallback now reads the top-level `link` from the current flat structure; the dead (404) autumnfish fallback was removed. Official external links for paid/VIP tracks may redirect to 404 |
| QQ Music | ⚠️ Info fixed, download via capture | Song-info fields updated to the current `name/title` and `album.name` (legacy `songname/albumname` still supported); download links still rely mainly on playback capture — no API direct link |
| Kugou | ⚠️ Endpoint still alive | `play/getdata` responded in spot checks; no end-to-end verification with a real song |
| Kuwo | ❌ API not verified working | The old hardcoded `kw_token` was removed (see below); without a valid token the endpoint returns `success:false` ("The request is illegal!"). It now reads the page cookie, or a user-supplied token, or sends none — but **getting a direct link this way is unverified**; rely on playback capture |
| Ximalaya | ❌ API not verified working | `revision/play/v1/audio` returned 404/timeouts in spot checks; whether the endpoint changed is unconfirmed; rely on playback capture |
| Migu / Bilibili | ⚠️ Capture only | No API fallback; playback capture only. Bilibili's endpoint was blocked by anti-scraping (412) in spot checks, unverified |

> **Kuwo token note**: the script no longer ships any token. At request time it first reads `kw_token` from the current Kuwo page cookie; if that fails you can enter your own via the userscript menu item "设置酷我 kw_token（可选）" (Set Kuwo kw_token, optional — stored only in local userscript storage, empty to clear); if neither is set, the request goes out without one. Any token hardcoded in old versions should be treated as publicly exposed — do not reuse it.

## Installation / Usage

### 1. Install a browser extension

Any one of: Tampermonkey for Chrome / Edge ([tampermonkey.net](https://www.tampermonkey.net/)), Greasemonkey for Firefox, Userscripts for Safari.

### 2. Install the script

Click to install: **[weiruan-music-downloader.user.js](weiruan-music-downloader.user.js)**

Or install manually: open `weiruan-music-downloader.user.js`, copy all of it, create a new script in the Tampermonkey dashboard, paste and save.

### Basic usage

1. Open a supported music site
2. **Play** the music you want first (the script captures the playing audio link automatically)
3. Click the **purple floating button** at the bottom-right of the page
4. Review the captured audio links in the dialog
5. Download the largest file (the one marked ★ is recommended)

### Notes

1. **For learning and research only**: please support legitimate music and respect copyright
2. **VIP songs**: some VIP-only songs may not download, or only a preview version may be available
3. **Network**: a stable connection is required
4. **Browser compatibility**: a modern browser such as Chrome, Firefox or Edge is recommended

### FAQ

- **"No audio link captured"?** Make sure the music is playing; if it already is, refresh the page and play again.
- **Some songs won't download?** Copyright restrictions or VIP requirements may prevent getting a download link.
- **QQ Music capture not working?** Refresh the page and play again; check the console for the XHR-hook-injected message.
- **Kuwo / Ximalaya download gives no direct link?** Their API fallbacks are currently not verified working (see the table above) — play the track first and download from the captured audio links.
- **How to pick the best quality?** The script detects file sizes and recommends one (marked ★); generally, larger files mean better quality.

### Changelog (excerpt)

- **v1.4.1** (2026-12-21): removed the hardcoded Kuwo `kw_token` (now page-cookie / user-supplied via menu / empty); NetEase paugram fallback reads the flat-structure `link`, dead autumnfish fallback removed; QQ song info updated to `name/title` and `album.name` (legacy fields supported); README honestly marks the Kuwo/Ximalaya APIs as not verified working. Added parser unit tests `tests/parsers.test.js` (`node --test tests/parsers.test.js`)
- **v1.4.0**: fixed QQ Music audio capture; uses `unsafeWindow` to bypass the Tampermonkey sandbox
- **v1.3.0**: stronger audio capture — deep XHR/Fetch response parsing, Blob audio capture, AudioContext hook
- **v1.2.0**: file-size detection, filters out tiny invalid files (<100KB), sorts by size and recommends the largest
- **v1.0.0**: first release, supporting NetEase, QQ, Kugou, Kuwo, Migu, Ximalaya and Bilibili

## Related projects

- [WeiRuan Toolbox (all tools)](https://weiruan.org/index.php/tools/)
- [weiruan-music](https://github.com/weiruankeji2025/weiruan-music) — modern web music player (multi-cloud storage)
- [weiruan-youtube-Download](https://github.com/weiruankeji2025/weiruan-youtube-Download) — YouTube download toolkit

## License

[GPL-3.0](LICENSE)
