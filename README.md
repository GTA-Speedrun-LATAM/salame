# SA:LAME

**English** · [Español](README.es.md) · [Português](README.pt.md) · [Polski](README.pl.md)

> ## Project archived: the Online Races server is offline
> The mod still installs, but it can't connect to any room. If someone from the community picks it up and brings the server back, it will be announced on [Discord](https://discord.gg/DcGSeSgkFG).
>
> This mod was born from long nights and a simple idea: running San Andreas shouldn't have to be something you do alone. It was weeks of staying up late: the first thing I opened when I woke up and the last thing I closed. There were rooms that crashed mid-run and early mornings chasing a crash that only happened on one PC.
>
> At some point, between all that and things that don't belong here, I ran out of strength. Nothing happened with the project or with anyone in the community. It's longer and more mine than that, and right now I have nowhere left to draw what the mod needs.
>
> What I do take with me is watching you run Los Santos, Badlands, Las Venturas, All Races and fun categories together, chat mid-run and fight over a record by seconds. And laughing at the bugs: your own cars despawning out of nowhere, or a ghost knocking over the other runner's fences and throwing off their run. That happened, and we built it together.
>
> Thanks to joak0o, aze47, adsharega, terkz, d4n1elit0_xd and everyone who ran, reported a bug or put up with a broken version without complaining (much). Special thanks to EzeKah, who tested everything, found bugs nobody else could see and brought ideas to get more people on board. I'm surely forgetting someone: sorry, this is for you too.
>
> — evadirlo

[![Latest version](https://img.shields.io/github/v/release/pcamposu/salame-online?label=version)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/pcamposu/salame-online/total?label=downloads)](../../releases)
[![GTA San Andreas 1.0 US](https://img.shields.io/badge/GTA%20SA-1.0%20US-orange)](#requirements)
[![Requires SpeedrunSilentPatchSA](https://img.shields.io/badge/requires-SpeedrunSilentPatchSA-blue)](https://ssp.gta.run/)
[![Discord](https://img.shields.io/badge/Discord-GTA%20Speedrun%20LATAM-5865F2?logo=discord&logoColor=white)](https://discord.gg/DcGSeSgkFG)

**San Andreas: Live Async Multiplayer Engine.** Live GTA San Andreas speedrun races against other runners.

The name says how it works. Every runner plays their own game and shares no world with anyone (that's the async part), but everyone starts at the same moment and sees the others on screen while they run (that's the live part). The others show up as ghosts: they don't collide with you, can't hurt you and don't change anything in your game.

SA:LAME is a project of the GTA Speedrun LATAM community. Anyone can download it and play; you don't need to be part of the community. Races are organized, new versions announced and problems reported on the [Discord](https://discord.gg/DcGSeSgkFG).

![Online Races menu](imagenes/menu.jpg)

The mod adds an option to the game menu, Online Races. From there you enter the lobby, create or pick a room, and start the run with everyone else. At the end, the room shows who finished first and in what time.

Outside a room, the game works exactly as always.

[Download the latest version](../../releases/latest) · [Community Discord](https://discord.gg/DcGSeSgkFG)

## What's included

### Lobby and rooms

![Room list](imagenes/lobby-en.png)

- The list shows each room's name, run type, players, leader, password and status.
- You can create your own room, with a password and a time limit.
- The game asks for your name once, inside the menu, and remembers it. Two players can use the same name: each one carries a number next to it, like `ana (12)`.
- A room holds up to 1000 players. Your game only draws the players near you.
- If the leader leaves, the room picks another one. When it's empty, it's deleted.

![Create a room](imagenes/crear-sala-en.png)

### Languages

The mod is in English, Spanish, Portuguese and Polish. Pick one under LANGUAGE, above the room list.

### Run types

- FULL RUN and LOS SANTOS start from a new game.
- BADLANDS, SAN FIERRO, DESERT, LAS VENTURAS and RTLS start from a fixed segment save.
- ALL RACES: win every race, in any order you like.

Each segment's save and replay download on their own when you join the room. You don't need to copy files or touch your saves.

### Before the start

![Waiting room](imagenes/sala-pt.png)

- Every player marks I'M READY and the leader starts the run. Each name shows its ping.
- In RULES, the leader changes the run type, the time limit and the password.
- There's a 3-second countdown and everyone loads the game at once.

![Countdown](imagenes/cuenta-regresiva.jpg)

### During the run

![The start](imagenes/largada.png)

- You see the other runners as ghosts, with their name and a dot on the radar.
- The race clock sits at the top of the screen.
- On the right, live standings like LiveSplit: position, times and missions. F8 switches them between full, without missions, or compact.
- F9 hides the other players. F10 hides the chat, the standings and the notices, if you'd rather run without distractions.
- To reset, use Load Game on slot 8 in a segment, or New Game in FULL RUN and LOS SANTOS. More in [Saves and replays in a room](#saves-and-replays-in-a-room).
- Saving and loading your own games during the run is fine. Loading a save from outside the run makes you DNF.
- F1, F2 and F3 work like in the normal game, with the run's own replay.
- You can leave the game window in the background and the room stays active.
- If your internet drops, the game reconnects on its own and the server holds your place for 30 seconds. Your time keeps running and the others see that you dropped and came back.

![Mid-run](imagenes/en-carrera.png)

### Customize

![Customize](imagenes/personalizar-en.png)

In Online, CUSTOMIZE opens a test game with an example CJ. There you can:

- Drag the chat, the standings, the notices and the controls somewhere else, and resize them with the wheel or the corner. Right-click puts a panel back.
- Choose how visible the ghosts are: their bodies, cars, names, bars and stars.
- Change the keys for the chat, the standings, and hiding players or the interface.

Save and exit applies the changes. Exit without saving drops them.

### Saves and replays in a room

A segment is like starting the run halfway through: you arrive with a save and a replay that already existed on your disk. The room gives you both. Your own files are never touched.

**The save: slot 8**

- When you join a segment room, slot 8 in the Load Game menu shows the segment's save, not yours.
- The run starts by loading that save. To reset, open Load Game and pick slot 8: you're back at the start of the segment.
- If you save during the run, it goes to your real slots. Loading slot 8 again in the room loads the segment save again.
- When you leave the room, slot 8 shows your own game again.

**The replay: F1, F2 and F3**

- F1 plays back the last seconds you just played.
- F2 saves that recording.
- F3 plays the saved recording.

Inside a room, F2 and F3 use a replay of the run, separate from your `replay.rep`:

- At the start, that replay is the segment's. If you press F3 before recording anything, that's what you see.
- If you record with F2 (say, a PCJ in Life's a Beach or right at a fade), F3 plays your recording.
- Every reset, whether loading slot 8 or New Game, puts the segment replay back. What you recorded with F2 is lost, just as if you'd started the run over.
- FULL RUN and LOS SANTOS have no segment replay: F3 plays nothing until you record something with F2.
- The other runners don't appear in your replays: they're neither recorded nor shown while you watch one. They see your last position until it ends.
- When you leave the room, F2 and F3 go back to your usual `replay.rep`.

### Chat

In the room menu, press Y to type. During the run, press T. It's the same conversation in both places, and long messages wrap to the next line instead of being cut.

### Finish line and results

- The mod detects when you reach the finish of each run type, for example the Mission Passed of the segment's last mission.
- The server stamps the time, the same way for everyone.
- When someone finishes, a notice shows up on screen. At the end you get the results table.
- Once the first runner finishes, the rest have 10 minutes. Whoever doesn't finish is DNF.
- Six seconds after the end, everyone goes back to the room menu for the next run.

## Installation

### Requirements

- GTA San Andreas for PC, version 1.0 US.
- SpeedrunSilentPatchSA, downloadable at [ssp.gta.run](https://ssp.gta.run/). Without it, the menu shows *Online Races (needs SSP)* in red and won't let you in.

### Steps

1. Install SpeedrunSilentPatchSA following the instructions at [ssp.gta.run](https://ssp.gta.run/).
2. Download `salame-X.Y.Z.asi` from [Releases](../../releases/latest).
3. Copy the file into the game's `scripts` folder. If it doesn't exist, create it next to `gta_sa.exe`.
4. Open the game, press Esc and go into Online Races.
5. Type your name and pick a room.

To update, delete the old `.asi` from `scripts` and copy the new one. The server doesn't accept old versions: if yours doesn't match, the game tells you whether to update the mod or wait for the server to be updated.

To uninstall, delete the `.asi` from the `scripts` folder.

## Questions

**Does it change my saves or my replay?**
No. Segment saves and replays are kept separately. When you leave the room, slot 8 shows your game again and F2/F3 go back to your `replay.rep`.

**Does anything change if I play alone?**
No. As long as you're not in a room, the game works exactly as always.

**Do I have to be in the community to play?**
No. Anyone who downloads the `.asi` can join rooms. The Discord is for finding people to race with.

**Where do I report problems or suggest ideas?**
On the [community Discord](https://discord.gg/DcGSeSgkFG).

## License

SA:LAME is closed-source software. Anyone can download and use it for free. Redistributing, modifying or selling it is not allowed. Details in [LICENSE](LICENSE).
