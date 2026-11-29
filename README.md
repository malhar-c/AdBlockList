# AdBlockList

A single, deduplicated master blocklist for **AdGuard Home on low-RAM OpenWrt routers** (built for a 500 MB device).
It combines a few hand-picked sources and removes duplicates and subdomains that a parent rule already covers.
A GitHub Action rebuilds it every day.

## Use it

Add this URL in AdGuard Home → *Filters → DNS blocklists*, and disable the individual source lists:

```
https://raw.githubusercontent.com/malhar-c/AdBlockList/dist/blocklist.txt
```

The compiled list lives on the `dist` branch, which is force-pushed as a single commit, so the repo history doesn't grow.

## Sources

| List | Why |
|---|---|
| HaGeZi Ultimate | Main ads / tracking / malware list |
| HaGeZi TIF **Medium** | Threat intel. The full TIF has ~875k rules, too many for 500 MB of RAM |
| uBlock₀ Badware risks | Small, scam / badware domains |
| `allowlist.txt` | Your own exceptions |

Dropped for size or overlap: 1Hosts Xtra (~666k unique, aggressive, false positives), full TIF, OISD Big (~80% overlap), AdGuard DNS filter (mostly covered by HaGeZi).

## Fixing false positives

Add a line to [`allowlist.txt`](allowlist.txt), e.g. `@@||example.com^`, and push. The list rebuilds automatically.

## Router tips (low RAM)

- Set `GOMEMLIMIT=200MiB` (and optionally `GOGC=40`) in AdGuard Home's service environment. Memory spikes while a filter is refreshed, because the old and new copies are both in memory for a moment.
- Keep query-log and statistics retention short.
- Set the filter update interval to 24 h. The list itself only changes daily.
