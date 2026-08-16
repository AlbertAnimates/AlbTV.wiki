# 🎬 The Welcome Channel

Channel **1** — `Welcome to AlbTV (1080p)` — is a short self-hosted intro video. Unlike the other channels (which point at third-party broadcasters), this one is **made by us and hosted by us**.

## How it streams (HLS)
The original trailer was a single 2K `.mp4`. For reliable streaming it was converted into **HLS** — chopped into small chunks with two manifest files:
- master.m3u8 (url in playlist)
- playlist-1.m3u8 (lists the chunks)
- segment-1-(1-4).ts
The player reads `master.m3u8`, follows it to the variant playlist, then pulls the `.ts` segments one by one. All paths are **relative**, so the whole package moves around as one unit.

- **Hosted on:** GitHub Pages → `https://albertanimates.github.io/AlbTV/master.m3u8`
- **Codec:** H.264 + AAC (`avc1.640028, mp4a.40.2`) — plays everywhere
- **Resolution:** 1920×1080 (downscaled from the 2560×1440 source for smoother streaming)
- **Length:** ~7 seconds, 4 segments

## How the trailer was made
Built frame-by-frame in **KineMaster** on a phone — see [[Behind-the-Scenes]] for the 16× timelapse.

## Why it sometimes doesn't play
It lives on `github.io`. Networks that block GitHub Pages will fail to load channel 1 even when the rest of the list works fine. See [[Players-&-Devices]].
