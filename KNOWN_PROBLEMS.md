# Known problems

For version 1.1.7.52 on Windows and the public Android beta. Last changed: 31 December 2026.

Your problem is not here? [Report it](../../issues/new/choose).

## Faults in Sentrax

| What happens | What you can do |
|---|---|
| **Windows: in a rare case Sentrax can press a gem button.** This can happen before version 1.2.0, when all builders are busy. | Until you have 1.2.0: open **Upgrades** and set **Remove obstacles** to **Off**. Then press **Stop** and **Play**, it counts from the next start. |
| **Android: in a rare case the app can press a gem button.** This can happen before version 0.9.8, when all builders are busy. | Until you have 0.9.8: stop Sentrax, open **Upgrades**, switch off **Upgrade buildings**, then press **Play**. Sentrax keeps attacking, but starts no upgrades, walls or research and removes no obstacles until you switch it on again. |
| **Builder Base stops attacking after a new Army Camp.** The new camp is empty, and with an empty camp the game allows no attack. Sentrax leaves it to you and says so in the log. | In the Builder Base tap **Battle**, then **Edit Army**, and choose troops for the empty camp. |
| **A siege machine opens too early.** This can happen while all your heroes are being upgraded. | Leave the siege machine out of the army until a hero is back. |
| **One account that cannot be opened holds up the others**, for example because it is no longer in your Supercell ID list. | Turn that account off on the **Accounts** page. |
| **Android: the app stops after a while.** The beta can run out of memory. | Start it again. Closing other apps first can help. |
| **Android: some switches do nothing.** The app shows switches for the Smart loot filter, Discord messages and the village data, but these work on the PC only. | Set a fixed loot minimum instead. |
| **Android: a stop goal is ignored.** | Press **Stop** yourself. |
| **Android: upgrades start with the goal "Rush Town Hall",** and the app does not ask you. | Choose your goal on the **Upgrades** page before you switch upgrades on. |

## Limits, not faults

- The game has to be set to **English**. In any other language Sentrax stops and tells you so.
- Only **Google Play Games for PC**. BlueStacks, LDPlayer and other emulators do not work.
- The same village cannot be open on two devices. If you open it on your phone, the PC is logged out. Sentrax waits and logs in again.
- With **full storages** and nothing left to buy, loot is lost, for a bot as well as for a player.
- After a **Clash of Clans update** a changed screen can stop Sentrax until we have adapted it.
- Our server restarts once a day between 4:00 and 5:00 German time. The website may not answer for a few minutes. Sentrax on your PC keeps farming.
- On Android, Discord messages, the Smart loot filter, reading the building levels, watching the gem count, Clan Games and stopping by itself are missing, and your loot is shown in the app, not in the dashboard. Walls and account switching are not proven there yet.

## Often asked

**"Hardware virtualization must be turned on".** See step 2 of the [setup guide](SETUP.md). After changing the BIOS, shut the PC down completely once, wait ten seconds and start it again.

**The game window is not found.** Open Clash of Clans in Google Play Games and wait until you see your village, then press Play again. You can also pick the window under **Settings > Game window**.

**It attacks but places nothing.** Train an army in the game first.

**"Not connected" or "no device key".** Open **Settings > Connect with sentrax.cc** and confirm the code in the browser. A code works for 10 minutes.

**"Sentrax is already running on another PC".** A plan farms on one device at a time. Stop it on the other one first.

**The game does not open, or the screen stays black.** Look for a small Google Play Games window that waits for an answer. It sometimes asks which Google account to use.
