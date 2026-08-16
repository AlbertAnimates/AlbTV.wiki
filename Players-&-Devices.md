# 📺 Players & Devices

Does it actually play? Here's where AlbTV is confirmed working — with real photos.

| Device / Player | m3u8 channels | 📺 Welcome (HLS) | Notes |
|---|---|---|---|
| **Hisense TV + CUB IPTV** | ✅ | ✅ | 203 ch, categories + logos render, 1080p confirmed |
| **Samsung Q7F 65" (Tizen)** | ✅ | ✅ | 2017 Tizen — confirms broad compatibility |
| **CODECS** (Android) | ✅ | ✅ | avc1/mp4a, 1080p, ~49 Mbit/s |
| **VLC** (Desktop/Mobile) | ✅ | ✅ | Most reliable for HLS |
| **TiviMate** (Android TV) | ✅ | ⚠️ | _report your result_ |
| **IPTV Smarters** | ✅ | ❓ | _report your result_ |

**Legend:** ✅ works · ⚠️ partial/buffers · ❌ won't play · ❓ untested — *tell us!*

## Why the Welcome channel is pickier than the rest
The regular channels are plain `.m3u8`/`.ts` streams — they play almost everywhere. The **Welcome channel** is a multi-file HLS package hosted on GitHub Pages (`albertanimates.github.io`). It fails if:
- your network blocks `github.io` (some corporate/school/ISP networks do), or
- your player doesn't support multi-file HLS manifests.

If Welcome fails but everything else works, that's almost certainly a `github.io` reachability issue — the rest of the list is unaffected.

## 🙋 Add your device
Open an [issue](https://github.com/AlbertAnimates/AlbTV/issues) with your player + country and it'll get added to this table.