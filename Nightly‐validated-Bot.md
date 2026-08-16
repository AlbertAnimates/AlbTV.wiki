# 🤖 Nightly Validation Bot

Streams die. URLs change. Broadcasters go offline. Instead of letting the list rot, **a bot checks every stream every night while everyone's asleep.**

## What it does (at 3:00 AM UTC)
1. Wakes up on a free GitHub Actions runner.
2. Pings every URL in `russia.m3u` and `albania.m3u` (reads only the first 2 KB — doesn't download whole streams).
3. **Alive** → leaves it (and removes any old `[DEAD]` tag if it recovered).
4. **Dead** → appends `[DEAD]` to the channel name. *Never deletes* — a stream might come back tomorrow.
5. Commits the updated playlists as **`AlbTV Bot`** with a timestamped summary.

Half an hour later (3:30 AM), a second script **recounts** all channels and updates the live badge in the README.

## The files
| File | Type | Job |
|---|---|---|
| `validate.py` | 🐍 Python | Pings streams, tags the dead ones |
| `counter.py` | 🐍 Python | Counts channels, updates the README badge |
| `.github/workflows/validate.yml` | 📋 YAML schedule | Runs `validate.py` at 3:00 AM |
| `.github/workflows/counter.yml` | 📋 YAML schedule | Runs `counter.py` at 3:30 AM |

> **Python vs YAML:** the `.py` files are the *workers* (they do the checking/counting). The `.yml` files are the *schedule* (they tell GitHub "at 3 AM, run this Python file, then commit"). The YAML wakes the Python up; the Python does the work; the YAML commits the result.

## Geo-blocked streams
The bot tests from GitHub's US/EU servers, so region-locked Russian streams (Пятый Канал, ТВ-3 on `ngenix.net`) can look "dead" from there even though they work in Russia. A skip-list keeps those from being falsely tagged.

## Why tag instead of delete?
A CDN hiccup could take a stream down for one night and bring it back the next. Tagging survives that; deleting would lose the channel forever on a single bad night. After a week of consistent `[DEAD]`, it's pruned by hand.

*This is what makes AlbTV a service, not just a static file: it maintains itself.*