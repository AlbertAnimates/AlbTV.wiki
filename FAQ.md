# ❓ FAQ

### Where do the channels come from?
All from the open-source [iptv-org/iptv](https://github.com/iptv-org/iptv) project and Free Codecs — community-maintained databases of **publicly available, legal** streams that broadcasters themselves put online (news orgs, public broadcasters, government channels). Streams are not hosted on our servers and we have no control over their availability.

### Why is a stream unplayable?
Streams are maintained by individual broadcasters, not by us. They can go offline, change URL, require geographic access (geo-blocking), or drop from server load / rights changes. The nightly bot flags the dead ones as `[DEAD]` (see [[Nightly-Validation-Bot]]).

### Can you add Video On Demand (VOD)?
**No.** This is a live-channel playlist (`.m3u`), not a VOD library. The only on-demand item is the self-hosted [[The-Welcome-Channel]].

### Is this legal / are streams pirated?
**Zero pirated streams.** Every entry is a broadcaster's own public feed, sourced from iptv-org. No pay-TV, no scraped premium networks, no subscriptions bypassed. The whole project is CC0-1.0.

### Why no EPG / TV guide?
Guide data is heavy (multi-MB) and slows older hardware. AlbTV keeps the list lean (~36 KB) so it loads instantly even on a 2017 TV. The trade-off: channel *names* carry the metadata (resolution, `[Geo-blocked]`, etc.) instead of a program grid. See [[Channel-Categories]].

### Why does the Welcome channel fail but others work?
It's hosted on GitHub Pages (`github.io`), which some networks block. The rest of the list comes from broadcasters directly and is unaffected. See [[Players-&-Devices]].

### How often is it updated?
Validated **every night** automatically. New channels are curated by hand and added in releases (see [[Changelog]]).

### Can I contribute?
Yes — suggest channels or report dead ones via [issues](https://github.com/AlbertAnimates/AlbTV/issues). Adding sources from Free Codecs is welcome.