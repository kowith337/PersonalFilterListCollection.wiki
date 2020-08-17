# Chromium-based browsers comparision

| Feature/Browser | Bromite Vanilla | Bromite | Marmaduke | Ungoogled | Chrome | Brave | Vivaldi | Kiwi | Iron | Whale |
| --------------- | --------------- | ------- | --------- | --------- | ------ | ----- | ------- | ---- | ---- | ----- |
|                 |                 |         |           |           |        |       |         |      |      |       |
| Is WebView? |  |  |  |  |  |  |  |  |  |  |
| User Agent | 📱 | 🃏 | 🃏 |  | 📱 | 📱 | 📳 |  |  |  |
| Extensions | ❌ | ❌ | ❌ | ⭕ | ❌ | ❌ | ❌ | ⭕ | ❌ | ❌ |
| Custom DoH |  | ⭕ | ⭕ | ⭕ |  |  |  |  |  |  |
| Proxy change |  | ⭕ | ⭕ |  |  |  |  |  |  |  |
| Canvas Protection (FP) |  | ⭕ | ⭕ |  |  |  |  |  |  |  |
| Customiseable SubResources |  | ⭕ | ⭕ |  |  |  |  |  |  |  |
| Extended AdBlock filtering |  |  |  |  |  | ⭕ |  |  |  |  |
| Browser Sync | 🎫 |  |  |  | 🎫 | 🖥 |  |  |  | 🎫 |
| QUIC by default |  |  |  |  |  |  |  |  |  |  |
| DNS Interception | ⚠ | ➖ | ➖ | ➖ | ⚠ | ⚠ | ⚠ | ⚠ | ⚠ | ⚠ |
| NTP Zuckestions¹ | ⚠ | ⁉ | ⁉ | ⁉ | ⚠ | ⚠ | ⚠ | ⚠ | ⚠ | ⚠ |
| ASync-DNS by default |  |  |  |  |  |  |  |  |  |  |
| Data Saver choice by default |  |  |  |  |  |  |  |  |  |  |
| Google Account attention | ⚠ |  |  |  |  |  |  |  |  |  |

### Remarks for feature
1. Neither about inserting website shortcut and/or preload news article in new tab page

### Feature Legend

**Privacy-aware**
- 🟢 Not supported and/or Off by default.
- 🟠 Supported and/or On by default, but not fully functional or likely disabled by other means.
- 🔴 Supported and/or On by default.

**User agent**
- 📱 Your real device name, include device build information.
- 📳 Same as above, but stripped some device informations. (e.g. Build numbers)
- 🃏 Fake user agent that spoof as other device, it may also spoof Android OS version, too.

**Sync**
- 🎫 Sync with online credentials (e.g. Google, Microsoft, Facebook, Line)
- 🖥 Sync across devices and not rely to any credentials.