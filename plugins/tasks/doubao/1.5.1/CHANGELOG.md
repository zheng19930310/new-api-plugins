---
changelogVersion: 1
plugin: "doubao"
version: "1.5.1"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.5.1]

### Added

- Generate videos with Seedance 2.5 Flash, `doubao-seedance-2-5-flash-261115`. It makes 480p and 720p videos up to 30 seconds long and accepts a reference video.
- Seedance 2.5, `doubao-seedance-2-5-260628`, now also makes 4k videos. Its 480p, 720p and 1080p tiers are unchanged.

### Migration

- Set prices for `doubao-seedance-2-5-flash-261115` before you enable it for users. Its price table offers a 480p and a 720p token tier, each priced separately with and without a reference video.
- Add a 4k token price to `doubao-seedance-2-5-260628`, with and without a reference video. Videos that ask for 4k are not charged correctly until that price is set.
