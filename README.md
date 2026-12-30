# Edge 主页（edge-home）

一个极简、单文件的浏览器主页：搜索 + 壁纸。

在线地址：https://lib4864-eng.github.io/edge-home/

## 功能

- **搜索**：Google / Bing / DuckDuckGo / Brave / Yandex / Startpage / Ecosia / Mojeek / SearXNG / 维基百科，不含百度和 360；可加自定义引擎（URL 里用 `{q}` 占位）。
- **壁纸**：动态视频（在线 mp4/webm 直链、本地视频存 IndexedDB）、小红车（Wallpaper Engine）工坊预览图、随机风景、必应每日一图、图片/动图直链、本地图片、纯色。
- **小红车**：填工坊链接或作品 ID，自动抓预览图并去掉 Steam 图床缩放参数取原图（1920×1080）；作者只传了小图时会提示改用工坊页大截图。
- **小红车动态壁纸**：工坊网页端只提供静态截图，动态本体在 Steam 加密 .pkg 里。用 7-Zip 打开 `steamapps\workshop\content\431960\<作品ID>\` 里的 .pkg 取出 mp4，再用「本地视频」加载。
- 其他：时钟、遮罩深浅 / 背景模糊滑杆、静态图缓慢缩放（微动效）、定时轮播、深浅主题、快捷入口、`/` 聚焦搜索。

## 用法

把 https://lib4864-eng.github.io/edge-home/ 填进 Edge 的「启动页」即可。设置全部存在浏览器本地，不上传任何数据。

## 说明

单文件 `index.html`，无构建、无依赖、原生 JS。图片源 Picsum，视频示例来自 Pexels / Pixabay 免费素材。