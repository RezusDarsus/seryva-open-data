<div align="center">

# Seryva open data

### The adult-domain list behind the Seryva app

[![Licence: CC BY-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--SA%204.0-1f5c4a)](LICENSE)
[![Domains](https://img.shields.io/badge/domains-1.73%20million-141B24)](adult-domains/stats.json)

[Download page](https://data.seryva.app/adult-domains/) · [The list](adult-domains/seryva-adult-domains.txt.gz) · [Build statistics](adult-domains/stats.json)

</div>

Seryva is an Android app that helps people stay away from explicit content, with protection that runs on the phone.
This repository publishes the adult-domain list the app uses, under the same licence as its sources.

## What's here

| File | Contents |
| --- | --- |
| [`adult-domains/seryva-adult-domains.txt.gz`](adult-domains/seryva-adult-domains.txt.gz) | 1,731,105 host names, gzip-compressed text, one per line. A listed name also covers its subdomains |
| [`adult-domains/seryva-adult-domains.txt.gz.sha256`](adult-domains/seryva-adult-domains.txt.gz.sha256) | SHA-256 checksum of the list |
| [`adult-domains/stats.json`](adult-domains/stats.json) | Source checksums, counts and false-block measurements |
| [`adult-domains/build_domain_db.py`](adult-domains/build_domain_db.py) | The script that builds the list from its sources |
| [`LICENSE`](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International |

The same files are on [data.seryva.app](https://data.seryva.app/adult-domains/).

## Sources and credit

- **UT1 Blacklists**, "adult" category, by Université Toulouse Capitole (Fabrice Prigent):
  [dsi.ut-capitole.fr/blacklists](https://dsi.ut-capitole.fr/blacklists/). CC BY-SA 4.0.
- **IPFire DBL**, "Pornography" list, by the IPFire Project: [ipfire.org/dbl/lists/porn](https://www.ipfire.org/dbl/lists/porn).
  CC BY-SA 4.0. It merges sources under MIT, Public Domain, CC0, Unlicense and CC BY-SA 3.0 terms, listed on its page.

Snapshots from 2 December 2026; their checksums are in `stats.json`.

## What we changed

- Normalised and deduplicated host names; removed subdomains already covered by a listed parent.
- Kept UT1-only entries only when the name itself is clearly adult, because that category also lists general sites.
- Removed government and education hosts.
- Removed listings that would block a popular site (the [Majestic Million](https://majestic.com/reports/majestic-million),
  CC BY 3.0, used only for this check) unless both sources agree or the name is clearly adult.

In the app, about 1.6 million entries with a clearly adult name block on their own. The rest only count together with
other signals on the page. On a held-out sample of 50,000 popular sites, the list wrongly blocked 1 (0.002%).

## Licence

The list is an adapted database licensed under [CC BY-SA 4.0](LICENSE). You may share and adapt it, including
commercially, if you credit the sources above, say what you changed, and share your adaptation under the same licence.

## Limits

A listing is a category label, not a statement about a site's legality or content. Lists like this contain mistakes
and go out of date. If you think a site is listed wrongly, open an issue here, and tell the source list's maintainer.
