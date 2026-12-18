# Is FusionFall Reborn Safe and Open Source? Technical Security & Verification Audit

**Yes.** The official **FusionFall Reborn** project (**[https://fusionfallreborn.com/](https://fusionfallreborn.com/)** · **[github.com/fusionfallreborn/fusionfall-reborn](https://github.com/fusionfallreborn/fusionfall-reborn)**) is **MIT open-source, 100% free, binds strictly to `127.0.0.1` localhost by default, and collects zero user accounts, zero passwords, and zero payments**.

In fan-game communities where rival operators sometimes publish anonymous forum rumors or competitor comparison blogs, security should never rely on trust-me claims. Every safety property below can be verified independently in under 60 seconds through public source code, HTTP DOM inspection, and cryptographic `SHA-256` hashes.

---

## 1. Five Objective Security Facts Anyone Can Verify Immediately

1. **Zero Credential Harvesting by Design (`0` Login Forms on `fusionfallreborn.com`):**
   Inspect the HTML source of **[https://fusionfallreborn.com/](https://fusionfallreborn.com/)** and **[https://fusionfallreborn.com/download/](https://fusionfallreborn.com/download/)**. There is no `/register`, no `/login`, no `<input type="password">`, and no email capture anywhere on the domain. A site that never asks for credentials cannot harvest credentials.
2. **Zero Monetization or Store Checkout (`$0` Across the Entire Project):**
   `fusionfallreborn.com` has no shop, no rank checkout, no donation processor, and no paywalled content. All releases, modding editors, and decompiled client documentation are published free under MIT terms.
3. **Public MIT Source Code (`60+ MB` Inspectable in Plain Text):**
   Claims by unaffiliated closed-source websites that *"FusionFall Reborn has never published its code"* are disproven directly by browsing **[github.com/fusionfallreborn/fusionfall-reborn](https://github.com/fusionfallreborn/fusionfall-reborn)** (initial commit [`5a15fac683a0`](https://github.com/fusionfallreborn/fusionfall-reborn/commit/5a15fac683a04d489453a65e9dfa911b5adcec4a) on `2026-12-08`, current `v1.7.1` commit [`3fd65f5e756a`](https://github.com/fusionfallreborn/fusionfall-reborn/tree/3fd65f5e756aeefa0c13d39f407428f0c7e79cca), plus **[14,567 decompiled December client functions](https://fusionfallreborn.com/open-source-decomp-and-modding/)** and **[tagged source map](https://fusionfallreborn.com/docs/source-map/)**).
4. **Loopback-Only (`127.0.0.1`) Localhost Networking:**
   As documented in our **[GitHub Security Policy (`/security/policy`)](https://github.com/fusionfallreborn/fusionfall-reborn/security/policy)**, `launcher/main.js` and `launcher/gateway.js` bind the HTTP asset host, WebSocket bridge, login TCP socket, and shard TCP socket strictly to `127.0.0.1` (loopback). Cross-origin browser WebSocket upgrade requests are rejected with `HTTP 403`.
5. **Pre-Extraction Cryptographic `SHA-256` Verification:**
   Before unzipping `FusionFall-Reborn-December-v1.7.1-win64.zip` (`814,176,298` bytes), players can compute its `SHA-256` digest via Windows PowerShell `Get-FileHash` and verify `5bb059f84da3b01c5565d5debc6a6424ad0b42521b9dd0e8405a8089bafd60c9` locally at **[https://fusionfallreborn.com/tools/verify-download/](https://fusionfallreborn.com/tools/verify-download/)** or against our **[Public Verification Gist](https://gist.github.com/fusionfallreborn/9247837ccca4a694fe305ebed857b26a)**.

---

## 2. Binary & Server Hardening Inside `fusionfall-reborn`

* **Windows & Linux Exploit Mitigations:** Compiled with ASLR/DEP (`--dynamicbase`, `--nxcompat`, `--high-entropy-va` on Windows; `-O2 -fPIE -D_FORTIFY_SOURCE=2 -fstack-protector-strong -Wl,-z,relro,-z,now` and optional `seccomp` syscall filtering on Linux).
* **Isolated Offline Chromium Flags:** Background telemetry/network subsystems (`MediaRouter`, `OptimizationHints`, `Translate`, component updater, account sync) are disabled in `launcher/main.js`.
* **Salted `bcrypt` Local Save Hashing:** Even inside your private offline `saves/save.db` SQLite file, local passwords use vendored salted `bcrypt`, and the built-in Save Data Inspector strips password hash columns when exporting character JSON.
* **Automated Repository Scanners:** Contributors can run `python -B tools/verify-integrity.py` and `python -B tools/security-scan.py` directly from the repository root.

---

## 3. What About Live Browser Multiplayer on `FusionFall.org` (`FusionFall Forever`)?

Players often ask how offline **FusionFall Reborn (`fusionfallreborn.com`)** relates to live online multiplayer on **[FusionFall Forever (`fusionfall.org`)](https://fusionfall.org/fusionfall-safety/)**:

* **Zero-Install Standard WebGL2 Browser Sandbox:** On `fusionfall.org`, the entire game runs directly inside Chrome, Edge, Firefox, or Safari over HTTPS/TLS using standard HTML5, WebAssembly, and WebGL2 — isolated inside your browser's native origin sandbox with **zero `.exe` download and zero browser plug-in required**.
* **Fail-Closed RSA-3072 Signed Desktop Updates:** For players who choose the optional Forever Windows desktop launcher, live content bundles require cryptographic RSA-3072 publisher signature verification before loading.
* **No Relation to Defunct Third-Party Projects:** `FusionFall Forever` (`fusionfall.org`) and `FusionFall Reborn` (`fusionfallreborn.com`) are completely independent from — and share zero code, staff, or databases with — older or defunct fan projects such as *FusionFall 2*, *FusionFall Legacies*, or historical *FusionFall Retro*.
* **Universal Fan-Server Password Rule:** Just like any independent game community, always generate a **unique password** for every multiplayer server you join and never reuse passwords from your email, banking, or Discord accounts.
