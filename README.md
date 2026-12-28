<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance** — co-op for the first **Kingdom Come: Deliverance**: live through the host's story together, up to 4 players.

> **First public beta (v0.4.11) — expect bugs.** So far it was tested on one PC, with a program playing the 1 to 3 friends. It has not been tried yet with several real players over Steam, so you may be among the first. If something breaks, press F7 → "Send the log to the author" or write on the Nexus page: it helps a lot.

## What works now
- Up to 4 players. Join through a Steam invite or a lobby code, also in the middle of a game. If the host leaves, another player takes over.
- **The host's story is shared:** quests and objectives start, move on and end in your game too. Partners standing near vote on the answers in the host's dialogues.
- You see your friends walk, ride, fight and carry a torch, in their own clothes and with their own weapons.
- NPCs, animals, enemies and the time of day are shared with the friends near you; loot can be shared too, and you get half of the XP friends earn near you.
- Enemies spread over all players and fight the same player on every screen.
- Instead of dying from a blow you are knocked down for 60 s, and a friend can help you up.
- Walk up to a friend and press **E**: trade, a duel with a stake, dice, a race, archery. You can even pick their pocket.
- "Fellowship": a perk branch that grows only by playing together, 8 levels and 8 perks.
- If a friend is jailed, you have 60 s to pay their bail to any guard.
- Chat, pings, marks on the compass, voice chat (off at first).
- **Co-op saves go to a game line of their own**, your single-player saves stay as they are.
- A new game can skip the prologue.
- Menu and notices in English, Russian, Polish, German, Czech, Spanish, Portuguese (Brazil) and Chinese (Simplified).

## Not there yet
- Sleeping and waiting together: when one player sleeps, time can jump for everybody, and quests with a time limit can fail.
- Watching cutscenes together: only the player who started one sees it, the others get a notice.
- The stories of the DLCs were not tested in co-op.
- Losing a quest fist fight still counts as being knocked down by an enemy. A fix is on its way.

## Install
1. Unzip the archive anywhere and close the game.
2. Run `install.bat`. It finds the game through Steam and first makes a copy of your saves in `Saved Games\kingdomcome_backups`.
3. Start the game from Steam as usual. Everybody needs the same version of the mod.

Uninstall: `uninstall.bat`. Your saves are not touched.

## How to play
1. Everybody loads a save from after the prologue, or starts a new game with "Skip the prologue: Yes". **A new game can delete the old saves in its slot:** make a copy and read what the game asks.
2. One player presses **F7** (or Esc → Co-op) and picks "Host a game for friends". The lobby code is shown there.
3. The others pick "Join with a code" or accept the Steam invite. You have to be Steam friends with the host; to play with others, the host picks "Host a public game".
4. Too far apart? F7 → Players → the friend's name → go to them.

Keys:
- **F7** — the co-op book (menu)
- **E** near a friend — talk to them
- **Y** — chat
- **Middle mouse button** — ping
- **F8** — follow a friend after their fast travel (within 30 s)

The book also has a "Beta tester kit": the best gear, 100,000 groschen and every skill at 20. It changes your character for good, so leave it alone if you want to play normally.

## Reports and logs
This beta sends its log to the author: at the start and at the exit, every minute in co-op (every 3 minutes alone), and when something breaks. Names, chat, lobby codes, Steam IDs, addresses and folders are cut out first, and memory dumps are never sent. At the start the mod also asks GitHub whether there is a new version. To turn the reports off, put this in `Bin\Win64\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```
With `send_logs=0` instead, only the logs are turned off and error reports stay on.

## Requirements
Kingdom Come: Deliverance on Steam, the current version (1.9.8). Everybody needs the same version of the mod. Other mods: a player can join only with mods the host has too.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
