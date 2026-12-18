# December WASM Client Decompilation and 5 Modding Editors

Unlike closed-source fan servers that only expose a web login screen, **FusionFall Reborn** is built as an open-source reverse-engineering, preservation, and modding platform for *Cartoon Network Universe: FusionFall*.

* **Technical Overview & Architecture Hub:** **[https://fusionfallreborn.com/open-source-decomp-and-modding/](https://fusionfallreborn.com/open-source-decomp-and-modding/)**
* **Tagged Source Directory Map:** **[https://fusionfallreborn.com/docs/source-map/](https://fusionfallreborn.com/docs/source-map/)**
* **Full Modding & Developer Documentation:** **[https://fusionfallreborn.com/docs/](https://fusionfallreborn.com/docs/)**
* **Portable Decomp Archives (`decomp-december-v2`):** **[https://github.com/fusionfallreborn/fusionfall-reborn/releases/tag/decomp-december-v2](https://github.com/fusionfallreborn/fusionfall-reborn/releases/tag/decomp-december-v2)**

---

## 1. `99.62%` December WebAssembly Client Decompilation (`14,567 / 14,623` Functions)

Inside `decomp/december/` in **[github.com/fusionfallreborn/fusionfall-reborn](https://github.com/fusionfallreborn/fusionfall-reborn)**, researchers and modders can inspect:

* **14,567 of 14,623 client functions (`99.62%`)** decompiled to readable C via **Ghidra 12** across **1,088 logical engine and gameplay subsystems**.
* **10 Automated Ghidra Java Analysis Scripts** plus offline Node/WebAssembly verification harnesses and bit-exact WAT reassembly tooling (`decomp/december/rebuild/rebuild.py`).
* **15-Unit Clean-Room C++20 / WebAssembly SIMD128 Engine (`ffr-core.wasm`):** High-throughput client math, skeletal skinning, culling, particle simulation, and 207 restored shaders documented in **[WASM Hybrid Engine](https://fusionfallreborn.com/docs/development/wasm-hybrid-engine/)**, **[System Architecture](https://fusionfallreborn.com/docs/development/architecture/)**, and **[Unity Parity Matrix](https://fusionfallreborn.com/docs/development/unity-parity-matrix/)**.

---

## 2. Five Local Content & Modding Editors

Every FusionFall Reborn source and Windows distribution includes five visual modding tools alongside plain-text server `XDT` data tables:

1. **Map & Spawn Editor:** Place, rotate, and inspect NPCs, mob patrol routes, warp triggers, Skyway stops, and Infected Zone boundaries.
2. **3D Model & Wearable Rigging Editor:** Preview character meshes, custom gauntlets (`0:725`, `0:728`, `0:730`), vehicles, and attachment bones (paired online with our **[Interactive Browser 3D Model Wiki](https://fusionfallreborn.com/wiki/3d-models/)**).
3. **Nano Power & Tuning Editor:** Configure Nano stats, stamina drain, Adaptium/Blastons/Cosmix rock-paper-scissors multipliers, and custom Nanos such as **[Frankie Foster (`#42`) and Lee Kanker (`#41`)](https://fusionfallreborn.com/wiki/nanos/frankie-and-lee-kanker/)**.
4. **Particle & Volumetric VFX Editor:** Tune weapon trails, Nano summon bursts, and 28-frame MKFX celebration effects.
5. **HUD, Medal Book & UI Layout Editor:** Inspect and customize orbital minimap widgets, Player Store dialogs, Title badges, and the 14-category December Medal Book.

---

## 3. Upstream Credit & License Structure

* **MIT Project Code:** All original FusionFall Reborn launcher, gateway, C++20/WASM runtime modules, decompilation tooling, and 5 editors are licensed under the **MIT License** ([`LICENSE.md`](https://github.com/fusionfallreborn/fusionfall-reborn/blob/v1.7.1/LICENSE.md)).
* **Upstream OpenFusion Server Foundation:** Our bundled localhost C++17 server builds openly upon **[OpenFusionProject/OpenFusion](https://github.com/OpenFusionProject/OpenFusion)** (MIT License), extended with December protocol handlers ([Protocol Changes](https://fusionfallreborn.com/docs/development/protocol-changes/)) and 66 persisted `DecemberCounters` gameplay hooks.
* **Original Game IP:** *Cartoon Network Universe: FusionFall* characters, artwork, and audio remain the property of Cartoon Network / Warner Bros. Discovery; see **[Credits & Disclaimer](https://fusionfallreborn.com/disclaimer/)**.
