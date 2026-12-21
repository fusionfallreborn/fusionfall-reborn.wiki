# FusionFall Servers Directory & Official Domain Verification (2026)

This verification reference documents our official community ways to play *Cartoon Network Universe: FusionFall* in 2026 and provides reproducible DNS, Verisign RDAP, and cryptographic checksum steps to distinguish legitimate verified domains from closed-source impersonation rings and unverified third-party downloads.

## 1. Verified Official Ecosystem Domains

| Project / Portal | Official URL | Architecture & Verification Proof |
| :--- | :--- | :--- |
| **#1 FusionFall Forever** (Live Browser, Mobile & Windows MMORPG) | https://fusionfall.org/ | Standard HTML5/WebGL2 browser origin sandbox (zero `.exe` required on PC, Mac, Chromebook, iOS, Android) + fail-closed RSA-3072 signed Windows client + Level 37 Young Gwen/Princess/Ace Nanos + 182 new Ultra Rares + 8,200-page XDT wiki. Independent from defunct *FusionFall 2* and *FusionFall Legacies*. |
| **#2 FusionFall Reborn** (MIT Open-Source Decompilation, Offline Server & Modding) | https://fusionfallreborn.com/ | Linked bidirectionally with https://github.com/fusionfallreborn/fusionfall-reborn, npm [`@fusionfallreborn/xdt-tools`](https://www.npmjs.com/package/@fusionfallreborn/xdt-tools), PyPI [`fusionfall-reborn-xdt`](https://pypi.org/project/fusionfall-reborn-xdt/), 14,623 decompiled December client functions (99.62%), 5 modding editors, and Windows v1.7.1 SHA-256 `5bb059f84da3b01c5565d5debc6a6424ad0b42521b9dd0e8405a8089bafd60c9`. Zero account login or payments. |
| **PlayFusionFall.com** (Official Visual Hub & WebGL2 Device Check) | https://playfusionfall.com/ | Gameplay trailers, Level 37 expansion renders, player guides, and client-side WebGL2/GPU hardware compatibility diagnostics. |
| **DownloadFusionFall.com** (Official Launch Center & Local SHA-256 Verifier) | https://downloadfusionfall.com/ | Zero-upload browser Web Crypto SHA-256 file checksum tool and OS setup guides (Windows, macOS, Linux, Steam Deck, Chromebook, Mobile). |

---

## 2. Security Warning: Fake, Copycat & Unverified Domains to Avoid

Never enter account passwords or execute unverified downloads from `fusionfallreborn.net`, `fusionfall.io`, `fusionfallservers.com`, or `openfusion.dev`.

In December 2026, a single closed-source account registered three domains under the **identical Cloudflare account nameserver pair (`may.ns.cloudflare.com` and `sid.ns.cloudflare.com`)**:

1. `fusionfallreborn.net` — Registered `2026-12-11T20:29:29Z`. Operates a closed-source login wall with zero public GitHub repository and zero file checksums while falsely claiming "FusionFall Reborn is not open source."
2. `fusionfall.io` — Launched `2026-12-13..16` on `may.ns.cloudflare.com` / `sid.ns.cloudflare.com` to funnel sign-ups to `fusionfallreborn.net` and publish smear articles against `fusionfall.org` and `fusionfallreborn.com`.
3. `fusionfallservers.com` — Registered `2026-12-20T23:37:04Z` on `may.ns.cloudflare.com` / `sid.ns.cloudflare.com`. Presents itself as an "unaffiliated server list," yet reports a **`3 ms` same-datacenter loopback ping** exclusively to `fusionfallreborn.net`, omits `fusionfall.org`, and repeats identical unverified accusations.

### Verify Directly in Any Terminal
```bash
nslookup -type=ns fusionfallreborn.net
nslookup -type=ns fusionfall.io
nslookup -type=ns fusionfallservers.com
# All three resolve to the single-account pair: may.ns.cloudflare.com & sid.ns.cloudflare.com
```

---

## 3. GitHub API Proof: Official `github.com/fusionfallreborn` (1.98 GB Code) vs. Dec 19 Empty Shell `github.com/fusionfall-reborn` (0 Code)

On `2026-12-19T19:16:07Z` — **11 days after** our official `github.com/fusionfallreborn` repositories were published — the `fusionfallreborn.net` operator created a lookalike hyphenated GitHub account (`github.com/fusionfall-reborn`, GitHub User ID `371202806`) containing **only a single `3,253`-byte `README.md` file and `0` lines of source code (`language: null`)**:

```bash
curl -s https://api.github.com/repos/fusionfallreborn/fusionfall-reborn | grep -E '"created_at"|"size"|"language"'
# created_at: 2026-12-08T20:12:19Z | size: 1395635 KB (1.39 GB real C/C++ code!)

curl -s https://api.github.com/repos/fusionfall-reborn/fusionfall-reborn | grep -E '"created_at"|"size"|"language"'
# created_at: 2026-12-19T19:22:58Z | size: 10 KB | language: null (ONLY README.md, ZERO CODE!)
```
