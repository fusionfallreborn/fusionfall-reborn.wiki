# Download FusionFall Reborn v1.7.1 for Windows (Portable 64-Bit & SHA-256 Guide)

**FusionFall Reborn `v1.7.1`** is distributed free as a standalone, portable 64-bit Windows archive with **zero installer registry hooks, zero required web account, and a bundled localhost (`127.0.0.1`) C++17 OpenFusion server**.

* **Primary Download Portal:** **[https://fusionfallreborn.com/download/](https://fusionfallreborn.com/download/)**
* **GitHub Release Tag (`v1.7.1`):** **[https://github.com/fusionfallreborn/fusionfall-reborn/releases/tag/v1.7.1](https://github.com/fusionfallreborn/fusionfall-reborn/releases/tag/v1.7.1)**
* **Published Release Record:** **[https://fusionfallreborn.com/releases/windows-1-7-1/](https://fusionfallreborn.com/releases/windows-1-7-1/)**
* **Client-Side Checksum Verifier:** **[https://fusionfallreborn.com/tools/verify-download/](https://fusionfallreborn.com/tools/verify-download/)**

---

## 1. Official `v1.7.1` Release Artifact Specifications

Before opening any archive claiming to be FusionFall Reborn, confirm its byte count and cryptographic `SHA-256` digest match the immutable GitHub Release record published on `2026-12-12T01:17:37Z` from tagged commit [`3fd65f5e756aeefa0c13d39f407428f0c7e79cca`](https://github.com/fusionfallreborn/fusionfall-reborn/tree/3fd65f5e756aeefa0c13d39f407428f0c7e79cca):

| File | Exact Byte Size | Published `SHA-256` Checksum |
| :--- | :--- | :--- |
| `FusionFall-Reborn-December-v1.7.1-win64.zip` | `814,176,298` bytes | `5bb059f84da3b01c5565d5debc6a6424ad0b42521b9dd0e8405a8089bafd60c9` |
| `FusionFall Reborn.exe` (Launcher) | Bundled inside ZIP | `31ad458e4d8d04164652574f4cbf9cf05e3e661975110e58585bbdcd1b035f32` |
| `resources/game/server/fusion.exe` (Local C++17 Server) | Bundled inside ZIP | `82c81879c7632d7f6fc4db300fc178fcabfb81ccc30ab2b219a5c4c75e6e74ef` |

### Verify Checksum in Windows PowerShell (Read-Only, Zero File Execution)

Open PowerShell in your `Downloads` directory and run:

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FusionFall-Reborn-December-v1.7.1-win64.zip').Hash
```

Paste the 64-character hex string into **[https://fusionfallreborn.com/tools/verify-download/](https://fusionfallreborn.com/tools/verify-download/)**. The comparison executes locally in your browser without uploading the `814 MB` file.

---

## 2. Step-by-Step Portable Windows Setup

1. **Extract to a Standard User-Writable Folder:**
   Unzip `FusionFall-Reborn-December-v1.7.1-win64.zip` into a clean writable path such as `C:\Games\FusionFall-Reborn\`. Avoid extracting directly inside `C:\Program Files\` or running directly from inside Windows Explorer's temporary `.zip` preview window so the bundled SQLite database (`saves\save.db`) can write character checkpoints atomically.
2. **Start `FusionFall Reborn.exe`:**
   The desktop launcher automatically starts three loopback-only (`127.0.0.1`) background services: the local static asset host, the WebSocket-to-TCP packet gateway, and the C++17 OpenFusion shard/login server.
3. **Click `Play Now` (or `Play in Browser`):**
   Wait ~3 seconds for the three green localhost indicators, then launch the game window or open your local world in Chrome/Edge via `Ctrl + Shift + B`.
4. **Create a Local Character Offline:**
   Inside the in-game login screen, click **Create a New Account** to create a local profile stored strictly inside `saves\save.db` on your computer. No data is sent to any external server or website.

> **Troubleshooting Windows Startup or GPU Performance:** See **[Windows Startup & Performance Notes](https://fusionfallreborn.com/docs/windows-performance/)** and **[Quick Start Guide](https://fusionfallreborn.com/docs/guides/quick-start/)**.

---

## 3. Linux Native Server Build & September Pure WebGL2 Baseline

* **Linux / Source Compilation:** Clone `https://github.com/fusionfallreborn/fusionfall-reborn.git`, run `./scripts/build-server.sh` and `./scripts/start-linux.sh`, or follow **[Compiling & Build Instructions](https://fusionfallreborn.com/docs/development/compiling-and-build/)**.
* **Lightweight September Pure WebGL2 Edition (`v1.0.1`):** Lower-spec laptops that prefer the pure Three.js/WebGL2 baseline without the December WASM engine overlay can inspect **[fusionfallreborn/fusionfall-reborn-september](https://github.com/fusionfallreborn/fusionfall-reborn-september)**.
* **Zero-Download Browser Multiplayer Option:** To play online with friends on macOS, Windows, Linux, iOS, or Android without downloading an archive, open **[FusionFall Forever (`fusionfall.org/play-fusionfall/`)](https://fusionfall.org/play-fusionfall/)**.
