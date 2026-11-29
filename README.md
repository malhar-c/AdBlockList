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
| AdGuard DNS filter | AdGuard's own ad/tracker list, low false positives (~+114k on top of HaGeZi) |
| OISD Big | "Block, don't break" second opinion (~+43k on top of HaGeZi) |
| HaGeZi TIF **Medium** | Threat intel. The full TIF has ~875k rules, too many for 500 MB of RAM |
| uBlock₀ Badware risks | Small, scam / badware domains |
| `allowlist.txt` | Your own exceptions |

Dropped for size: 1Hosts Xtra (~666k unique, aggressive, false positives) and full TIF (~876k). The current list is ~785k rules.

## Fixing false positives

Add a line to [`allowlist.txt`](allowlist.txt), e.g. `@@||example.com^`, and push. The list rebuilds automatically.

## Router tips (low RAM)

- Set `GOMEMLIMIT=200MiB` (and optionally `GOGC=40`) in AdGuard Home's service environment. Memory spikes while a filter is refreshed, because the old and new copies are both in memory for a moment.
- Keep query-log and statistics retention short.
- Set the filter update interval to 24 h. The list itself only changes daily.
