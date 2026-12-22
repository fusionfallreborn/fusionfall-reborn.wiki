# FusionFall Versions Compared: Reborn, FusionFall.org, OpenFusion and Retrobution

After classic animated shut down the original *FusionFall* servers in 2013, several distinct fan-run preservation and continuation projects emerged. Because third-party blogs sometimes conflate active servers with discontinued historical projects, this reference compares each project's **actual architecture, source availability, and save model**.

* **Full Version Comparison Guide on FusionFall.org:** **[https://fusionfall.org/fusionfall-versions/](https://fusionfall.org/fusionfall-versions/)**

---

## Side-by-Side Technical Comparison (`2026`)

| Project | Official Address / Repo | Play Mode & Platform | Source Code Model | Account & Save Storage | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FusionFall Reborn** | **[fusionfallreborn.com](https://fusionfallreborn.com/)**<br>`github.com/fusionfallreborn` | Offline Windows x64 + localhost browser (`127.0.0.1`) | **MIT Open-Source** (60+ MB repo, 99.62% WASM decomp, 5 editors) | **Zero online account**; local SQLite `saves/save.db` on your PC | Offline singleplayer, modding, GM commands, custom Nanos & Medal Book |
| **FusionFall.org** | **[fusionfall.org](https://fusionfall.org/play-fusionfall/)** | Live Online Multiplayer in **WebGL2 Browser** (PC/Mac/Mobile) + Windows launcher | Sandboxed HTML5/WebGL2 browser client + RSA-3072 signed desktop bundles | Free `fusionfall.org` account (100% of levels 1–36 free) | Instant zero-download browser multiplayer, group Lairs, trading & live updates |
| **OpenFusion (Original & Academy)** | **[github.com/OpenFusionProject/OpenFusion](https://github.com/OpenFusionProject/OpenFusion)** | Multi-platform launcher (`20100104` Original & `20111013` Academy) | **MIT Open-Source** C++ server emulator & Electron launcher | Self-hosted `127.0.0.1` or per-server community login | Pure unmodified 2010 Future-intro or 2011 Academy preservation |
| **FusionFall Retrobution** | Accessed via current OpenFusion launcher community server list | Online Multiplayer (modified Retro-inspired content) | Connects via OpenFusion launcher workflow | Separate Retrobution server account | Players seeking a community-modified Retro-style progression server |

---

## Clarification on Discontinued or Unrelated Projects

* **FusionFall Retro (`2018–2020`):** Historical fan revival that closed permanently in 2020. Old standalone Retro installers no longer connect to live servers ([Retro & Retrobution History](https://fusionfall.org/fusionfall-retro/)).
* **FusionFall 2 / FusionFall Legacies:** Completely separate, unaffiliated projects with **zero shared developers, zero shared code, and zero connection** to either `fusionfallreborn.com` or `fusionfall.org`.
* **Unaffiliated Closed-Source `.net` Domains:** Websites using a `.net` variation of *"FusionFall Reborn"* operate closed-source private databases and have **no affiliation** with the MIT open-source `github.com/fusionfallreborn` repositories or `fusionfallreborn.com` (see **[[Official Website and How to Spot a Fake|Official-FusionFall-Reborn-Website-and-How-to-Spot-a-Fake]]**).
