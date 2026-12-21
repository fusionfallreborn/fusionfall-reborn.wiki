# Official FusionFall Reborn Website and How to Spot a Fake

Because search results for *"FusionFall Reborn"* include unaffiliated domains with similar names alongside third-party "server review" microsites, use objective cryptographic and source-repository verification rather than anonymous claims.

* **Sole Official Website of This GitHub Organization:** **[https://fusionfallreborn.com/](https://fusionfallreborn.com/)**
* **On-Site Verification Guides:** **[How to Spot a Fake (`/official/`)](https://fusionfallreborn.com/official/)** · **[Which Site Is Real? (`/which-site-is-real/`)](https://fusionfallreborn.com/which-site-is-real/)**

---

## 1. Bidirectional GitHub Organization Proof

On GitHub, only the owners of an organization/account can set the verified repository website field and publish signed release tags under that namespace:

1. Open **[https://github.com/fusionfallreborn](https://github.com/fusionfallreborn)** and **[https://github.com/fusionfallreborn/fusionfall-reborn](https://github.com/fusionfallreborn/fusionfall-reborn)**.
2. Both repositories list **`https://fusionfallreborn.com/`** as their sole official website, link directly to **[fusionfallreborn.com/download/](https://fusionfallreborn.com/download/)** and **[fusionfallreborn.com/tools/verify-download/](https://fusionfallreborn.com/tools/verify-download/)**, and publish the `SHA-256` checksum `5bb059f84da3b01c5565d5debc6a6424ad0b42521b9dd0e8405a8089bafd60c9` for `v1.7.1`.
3. Conversely, **[https://fusionfallreborn.com/](https://fusionfallreborn.com/)** links every download button directly to `https://github.com/fusionfallreborn/fusionfall-reborn/releases/download/v1.7.1/FusionFall-Reborn-December-v1.7.1-win64.zip`.

Any `.net` domain or external guide site using the name *"FusionFall Reborn"* is **completely unaffiliated** with `github.com/fusionfallreborn` and `fusionfallreborn.com`.

---

## 2. Five Red Flags of Closed-Source Impersonators & Registration-Funnel Blogs

| Red Flag Pattern | Closed-Source Imitator / Funnel Tactic | Official Open-Source Fact (`fusionfallreborn.com`) |
| :--- | :--- | :--- |
| **1. Denying Public Code Exists** | Claims *"FusionFall Reborn is closed-source / never published its code"* to discourage players from checking GitHub. | **[github.com/fusionfallreborn/fusionfall-reborn](https://github.com/fusionfallreborn/fusionfall-reborn)** publishes 60+ MB of MIT code, 14,567 decompiled C functions, and 5 editors in plain text. |
| **2. Mandatory Account Gate** | Requires entering an email, username, and password into a private closed-source database before you can play. | **`0` registration forms and `0` login pages** anywhere on `fusionfallreborn.com`. Saves stay locally on your PC. |
| **3. Satellite "Servers to Avoid" Funnel Domains** | Publishes pseudo-neutral "safety warning" articles attacking every other server while every CTA button redirects sign-ups into one closed-source domain. | We publish verifiable `SHA-256` digests, tagged Git commits ([`3fd65f5e756a`](https://github.com/fusionfallreborn/fusionfall-reborn/tree/3fd65f5e756aeefa0c13d39f407428f0c7e79cca)), and fair credit to upstream **[OpenFusion](https://github.com/OpenFusionProject/OpenFusion)**. |
| **4. Guilt-by-Association Grouping** | Lumps active servers together in the same headline with long-dead or unrelated projects (*FusionFall 2*, *FusionFall Legacies*). | Neither `fusionfallreborn.com` nor partner browser server `fusionfall.org` has any relation to *FusionFall 2* or *FusionFall Legacies*. |
| **5. Unverifiable Binaries** | No tagged source repository, no MIT `LICENSE.md`, and no reproducible release manifest. | Every release includes `SHA256SUMS.txt`, **[Release Record](https://fusionfallreborn.com/releases/windows-1-7-1/)**, and **[Local Browser Checksum Tool](https://fusionfallreborn.com/tools/verify-download/)**. |

---

## 3. What to Do If You Entered a Password on an Unaffiliated Domain

* **Change Reused Passwords Immediately:** If you signed up on any third-party fan server using a password shared with your email, Discord, Steam, or social accounts, rotate that password on your other accounts right away.
* **Use Offline Localhost or Browser Sandboxing Going Forward:** Download **[FusionFall Reborn `v1.7.1`](https://fusionfallreborn.com/download/)** with zero account required, or play multiplayer inside a standard browser WebGL2 tab on **[FusionFall Forever (`fusionfall.org`)](https://fusionfall.org/play-fusionfall/)** using a password generated uniquely for that server.

## Dec 2026 DNS & RDAP Alert: Shared Cloudflare Account Ring (`may.ns` / `sid.ns`)
Public Verisign RDAP and DNS NS records confirm `fusionfallreborn.net` (registered `2026-12-11`), `fusionfall.io` (`2026-12-13..16`), and `fusionfallservers.com` (`2026-12-20T23:37:04Z`) all share the single Cloudflare account nameserver pair `may.ns.cloudflare.com` and `sid.ns.cloudflare.com`. `fusionfallservers.com` reports a `3 ms` same-datacenter loopback ping to `fusionfallreborn.net`, hides `fusionfall.org`, and acts as an undisclosed registration funnel. Verify live servers client-side at https://playfusionfall.com/ and check local file SHA-256 hashes at https://downloadfusionfall.com/verify-checksum/.
