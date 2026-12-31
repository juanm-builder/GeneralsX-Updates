# Generals X Nightfall updates

[Latest release and test results](https://github.com/juanm-builder/GeneralsX-Updates/releases/latest) · [Release history](https://github.com/juanm-builder/GeneralsX-Updates/releases)

This is the update channel for **Generals X Launcher** on Apple silicon Macs. It covers Generals, Zero Hour, Reborn and Zombies Nightfall.

**[Nightfall 1.5.2.9](https://github.com/juanm-builder/GeneralsX-Updates/releases/tag/v1.5.2.9)** runs on [GeneralsX 1.5.2](https://github.com/fbraz3/GeneralsX/releases/tag/1.5.2). The multiplayer code is **126C-A0CB-AEF3**. Allow **8 GB free** for installation. The launcher downloads about **76 MB** from an intact 1.5.2.8 installation.

## Update before playing together

1. Save your game and quit. Keep a copy of any saves or replays you want to use with older versions.
2. Open the existing Nightfall launcher in Applications. Click **Check for Updates**, then **Install 1.5.2.9**.
3. If the launcher lists running games, save any work before choosing **Quit and Update**. Let it restart.
4. Compare the **Multiplayer build** code at the top right on every Mac. Click the code to copy it. The codes must match.
5. Pick the same game, map and speed. For LAN, join the host's room. For internet play, use separate GeneralsOnline accounts and the same private custom room. Wait for the map to load and click **Ready**. If the checkmark never appears, click **Ready** again. The host should wait until everyone shows as ready.

## What changed in 1.5.2.9

The game could close when a selected or hovered unit crossed the edge of the screen. Ammo and passenger indicators now wait for the health bar to come back into view. This fix covers all four games. Combat, maps, save formats and LAN rules are unchanged from 1.5.2.8.

## Playing together

- **Send cash or switch sides.** Press **Tab** in a Zero Hour, Reborn or Zombies match. Choose a player, enter an amount, then confirm **Send**. You can pay an ally or an opponent. **Leave** on your own row makes former allies enemies. **Join** requires every active human on the other team to accept within 30 seconds. You keep your units, buildings and funds. A merger must leave an opponent. The infected always stay hostile.
- **Last Frontier.** In Zombies Occupied matches, the last tunnel starts a **30-second regroup**. Every surviving infected then attacks exposed entrances, reinforced by **twice the map's starting population** from the opposite edge. The attack avoids the rear and routes through nearby teammates. Allies on opposite ends share one reinforcement pool. Clear the assault to win together, or keep fighting if other teams remain. Older boss saves enter the new countdown.
- **Try the finale.** **Last Frontier** opens a single-player Red Harvest save with the last missile in flight at 19:27. **Wall Test** and **Siege Drill** are also single-player shortcuts. To play with friends, choose **Play Zombies Nightfall** and start a multiplayer match.

## Reborn on LAN

Use **1.5.2.9** on every Mac. This release keeps the Reborn fixes from 1.5.2.8. The game can request a missing turn again and adjusts the input delay to the group’s connection. Multi-barrel weapons use the same firing state across different camera views. The renderer also splits heavy vehicle traffic into smaller batches of tracks. Earlier game versions keep their original behavior.

If one player stops receiving orders, leave the match running while it tries to reconnect. After control returns, issue a fresh order. If anyone goes straight to the summary screen, keep the logs from the host and the affected player before starting another match. Open **Logs** in the launcher and **Saves & Settings → Replays** for the recording. If the game closed, also look for the matching GeneralsX .ips report in <code>~/Library/Logs/DiagnosticReports/</code>. Logs may contain names and local network addresses, so share them privately.

## Play an earlier version together

Finish your match and click **Game Versions…**. Pick the same row on each Mac. Select **Download** the first time or **Use Version** for a verified copy. The choice applies to all four games and persists until you switch or install an update.

| Game version | Multiplayer code | What's included |
| --- | --- | --- |
| 1.5.2.9 | 126C-A0CB-AEF3 | Current build with the unit indicator fix |
| 1.5.2.8 | D3D9-3C6E-FF87 | Last Frontier and diplomacy before the indicator fix |
| 1.5.2.1 | 77EB-6126-81F9 | Patient Zero and 24 maps |
| 1.0.10.8 | CDFC-BFA6-DD8A | Same game build as 1.0.10.7 |
| 1.0.10.6 | AFAB-D79E-401A | Earlier multiplayer rules |

Allow 8 GB free per older version. The launcher remains current, verifies each signed game and keeps separate saves, replays and settings. Use **Saves & Settings** to find the active profile. Copy compatible older saves into its **Save** folder, keeping the originals. **Use Current** returns to your usual game and files offline. The trash button removes an inactive download and keeps its profiles.

## What you need

- A compatible Nightfall installation with your game data on Apple silicon. The build targets macOS 11 or later and uses local macOS signatures without Apple notarization.
- Enough disk space to stage a complete app. The launcher verifies signed metadata, reuses matching files, downloads changes and checks the staged app before switching versions.

## Release files

Each stable release includes validation results, checksums, the matching source archive and the signed file list used by the launcher. The file releases hold compressed update objects. The launcher handles those automatically. New installations need the base launcher and game data separately.
