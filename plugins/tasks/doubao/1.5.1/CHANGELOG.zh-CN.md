---
changelogVersion: 1
plugin: "doubao"
version: "1.5.1"
locale: "zh-CN"
---
# Changelog

## [1.5.1]

### Added

- 新增 Seedance 2.5 Flash（`doubao-seedance-2-5-flash-261115`）视频生成，支持 480p 和 720p，最长 30 秒，可以传入参考视频。
- Seedance 2.5（`doubao-seedance-2-5-260628`）现在也能生成 4k 视频，原有的 480p、720p、1080p 保持不变。

### Migration

- 给用户启用 `doubao-seedance-2-5-flash-261115` 之前，先为它设置价格。它的价格表有 480p 和 720p 两档 token 单价，每档都要分别设置有参考视频和无参考视频的价格。
- 给 `doubao-seedance-2-5-260628` 增加 4k 档的 token 单价，同样要分别设置有、无参考视频两种情况。没设置之前，请求 4k 的视频计费不正确。
