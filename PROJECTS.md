# Project map

Checked 2 December 2026.

The standalone repos are **not all duplicates** of the folders in this monorepo. Most have real code differences. Do not archive a standalone repo until its app has one canonical source.

No standalone repo has a live URL, stars, forks, or GitHub Pages. All are at 0 stars and 0 forks.

| App | Standalone repo | Files different from monorepo | Decision |
|---|---|---:|---|
| Parkir Sharing | `parkir-sharing` | 0 | Archived 2 Dec 2026. Exact duplicate; monorepo copy kept. |
| Hyper Delivery | `hyper-delivery` | 1 | Standalone has a `createGroup({...})` fix. Keep as canonical; sync later. |
| Laundry Optimizer | `laundry-optimizer` | 1 | Keep standalone as canonical; sync later. |
| Digital Ronda | `digital-ronda` | 2 | Keep standalone as canonical; sync later. |
| Ojol Tools | `ojol-tools` | 2 | Keep standalone as canonical; sync later. |
| Skill Sharing | `skill-sharing` | 2 | Keep standalone as canonical; sync later. |
| Antri Virtual | `antri-virtual` | 3 | Keep standalone as canonical; sync later. |
| Besok Libur | `besok-libur` | 3 | Keep standalone as canonical; sync later. |
| Cari Kos | `cari-kos` | 3 | Keep standalone as canonical; sync later. |
| Jastip Mate | `jastip-mate` | 3 | Keep standalone as canonical; sync later. |
| Kost.AI | `kost-ai` | 3 | Keep standalone as canonical; sync later. |
| Rate Card Pro | `rate-card-pro` | 3 | Keep standalone as canonical; sync later. |
| Surat Menyurat | `surat-menyurat` | 3 | Keep standalone as canonical; sync later. |
| TrashTreasure | `trash-treasure` | 3 | Keep standalone as canonical; sync later. |
| UMKM Tools | `umkm-tools` | 4 | Keep standalone as canonical; sync later. |
| Warung Makan | `warung-makan` | 7 | Standalone has tag and sort fixes. Keep as canonical; sync later. |

## Why this file exists

The first audit called these repos exact duplicates. That was wrong. A second check compared the file contents and found differences in 15 of 16 apps. The monorepo copy is older in at least `hyper-delivery` and `warung-makan`; the standalone repos contain fixes that the monorepo does not.

## Next step

1. Choose one canonical source per app.
2. Sync that source into this monorepo.
3. Then archive the standalone repo, never delete it.
4. Finish each app as a live demo with a README and a short case study.
