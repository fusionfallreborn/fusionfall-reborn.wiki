# Localhost 127.0.0.1 OpenFusion Server and Save Data Guide

When you download **[FusionFall Reborn `v1.7.1`](https://fusionfallreborn.com/download/)**, your computer runs a complete, self-contained **C++17 OpenFusion server** bound strictly to `127.0.0.1`. Your characters never expire, never depend on an external host staying online, and can be backed up or moved between computers like any ordinary file.

* **Step-by-Step Save Migration Guide:** **[https://fusionfallreborn.com/docs/move-your-save/](https://fusionfallreborn.com/docs/move-your-save/)**
* **Launcher & Portable Database Reference:** **[https://fusionfallreborn.com/docs/guides/launcher-and-saves/](https://fusionfallreborn.com/docs/guides/launcher-and-saves/)**
* **Hosting a Private LAN/Friends Server Safely:** **[https://fusionfallreborn.com/docs/guides/hosting-a-server/](https://fusionfallreborn.com/docs/guides/hosting-a-server/)**

---

## 1. Where Local Characters Live on Disk

Inside your extracted FusionFall Reborn folder (for example, `C:\Games\FusionFall-Reborn\`), all player data lives inside:

```text
saves/
  save.db        # Primary SQLite 3 database (accounts, characters, inventory, Nanos, quests, medals)
  save.db-wal    # Write-Ahead Log (flushed automatically when the launcher closes cleanly)
  save.db-shm    # Shared-memory index while the local server is running
```

### Safe Backup & Upgrade Procedure
1. **Close `FusionFall Reborn.exe` completely** before copying `saves/save.db` so SQLite checkpoints any pending `-wal` transactions.
2. Copy `saves/save.db` to a backup folder (or paste it into a newly extracted `v1.7.1` folder).
3. On startup, the bundled C++17 server automatically runs non-destructive schema migrations (such as adding the `DecemberCounters` table for the 247 Medal Book achievements while keeping all existing characters, gear, and Nanos intact).

---

## 2. Why Local Saves and Online `FusionFall.org` Characters Stay Separate

* **Local Browser Mode (`Ctrl + Shift + B` in FusionFall Reborn):** Connects your desktop browser to `127.0.0.1` on your own PC and reads `saves/save.db`. Keep the desktop launcher open in the background while playing.
* **Live Multiplayer (`https://fusionfall.org/play-fusionfall/`):** Connects to the shared online **FusionFall Forever** MMO world where hundreds of players trade, chat, and run Fusion Lairs together. Online characters are stored on the live multiplayer server so anti-cheat and economy leaderboards remain fair.
* Need help matching the right login or save file? Open **[Player Help (`fusionfallreborn.com/player-help/`)](https://fusionfallreborn.com/player-help/)**.
