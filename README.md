# ☢ CVSS Armageddon

A deliberately silly, 1998-homepage-flavoured dashboard of every **CVSS ≥ 9.0** CVE published in the last 7 or 14 days, ranked by **blast radius × exploitation**: roughly how many systems out there could be running the affected product, combined with how reliably the bug can be exploited (CISA KEV and SSVC from the CVE record).

Live page: GitHub Pages for this repo (Settings → Pages → Deploy from branch `main`, folder `/`).

Two looks: 1998 (neon homepage, the default) and 1995 (grey desktop windows). Link to one with `?css=1998` or `?css=1995`; the switch button updates the address bar, so you can copy the link from there.

## What's in it

- `index.html` – the whole page, no build step. Uses d3 v7 from cdnjs, and [98.css](https://github.com/jdan/98.css) (MIT) from unpkg for the 1995 look, pinned with an integrity hash and only switched on in that mode.
- `data/critical.json` – every CVE first published in the last 14 UTC days whose highest CVSS base score is ≥ 9.0, with a normalised product group.
- `data/all_window.json` – every CVE published in the same window, with score, severity and publication time.
- `data/blast.json` – blast-radius tier per product group (1 = under ~1k deployments, 5 = millions). About 20 tiers are backed by a published install or exposure count (linked in the file); about 140 are order-of-magnitude estimates; the rest are unrated.
- `tools/refresh.py` – rebuilds `data/critical.json` and `data/all_window.json` from [CVEProject/cvelistV5](https://github.com/CVEProject/cvelistV5) for the last 14 UTC days and lists products that have no blast-radius tier yet.
- `tools/add_tiers.py` – merges new tiers into `data/blast.json`. Measured tiers are never overwritten by estimates.
- `tools/groups.py` – normalises vendor/product names into product groups.

## Caveats

- A snapshot, refreshed nightly; the page shows the snapshot time.
- Scores are the highest CVSS in each record (CNA or CISA ADP) and mix CVSS 3.1 and 4.0.
- Blast radius measures how many systems might run a product, not how many are vulnerable. Many of these bugs need a specific configuration.
- Exploitation evidence is CISA's SSVC/KEV enrichment at snapshot time. No evidence is not proof of safety; check the vendor advisory.
- The jokes are jokes. The scores are not.

## Refreshing

```sh
python3 tools/refresh.py --days 14 --work /tmp/cva   # needs curl and network access to GitHub
python3 tools/add_tiers.py new_tiers.json            # optional: tier the products refresh.py lists as UNRATED
```
