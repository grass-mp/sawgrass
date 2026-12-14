<p align="center">
  <img src="docs/assets/logo.png" alt="Sawgrass" width="420">
</p>

<h3 align="center">A multiplayer platform for GTA VI on PC</h3>
<p align="center"><b>Run your own server. Build your own game modes. Join with one launcher.</b></p>

<p align="center">
  <a href="https://sawgrass.online"><img src="https://img.shields.io/badge/Website-sawgrass.online-7cf000?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website: sawgrass.online"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Launcher_0.3.24-14e1f0?style=for-the-badge&logo=windows&logoColor=white" alt="Download the launcher 0.3.24"></a>
</p>

<p align="center">
  <a href="https://discord.gg/gvYN6hWGsa"><img src="https://img.shields.io/badge/Discord-Join_us-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://t.me/sawgrass_mp"><img src="https://img.shields.io/badge/Telegram-@sawgrass__mp-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram: @sawgrass_mp"></a>
  <a href="https://x.com/sawgrass_mp"><img src="https://img.shields.io/badge/X-@sawgrass__mp-000000?style=for-the-badge&logo=x&logoColor=white" alt="X: @sawgrass_mp"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/target-4096_players_in_one_world-7cf000?style=flat-square" alt="Target: 4096 players in one world">
  <img src="https://img.shields.io/badge/written_in-Rust_2024-14e1f0?style=flat-square&logo=rust&logoColor=white" alt="Written in Rust 2024">
  <a href="LICENSE-sawgrass-AGPL"><img src="https://img.shields.io/badge/launcher_licence-AGPL--3.0-7cf000?style=flat-square" alt="Launcher licence: AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/built_by-people_%2B_AI_agents-14e1f0?style=flat-square" alt="Built by people and AI agents">
</p>

<p align="center">
  <a href="https://sawgrass.online">Website</a> ·
  <a href="../../releases">Releases</a> ·
  <a href="#at-a-glance">At a glance</a> ·
  <a href="#progress">Progress</a> ·
  <a href="#the-sawgrass-launcher">Launcher</a> ·
  <a href="#hosting-a-server">Hosting</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#become-a-tester">Become a tester</a>
</p>

> [!IMPORTANT]
> **What is in this repository:** the source code of the **Sawgrass Launcher** (AGPL-3.0) and its releases. The
> server, the client module and the rest of the platform are developed in our own repositories and are not published
> here. For the latest development updates and announcements, visit **[sawgrass.online](https://sawgrass.online)**
> and join our **[Discord](https://discord.gg/gvYN6hWGsa)**.

### We are looking for developers and playtesters!

We are growing the team and looking for developers who want to work on the platform, and for players who want to
join multiplayer tests, report bugs and help us improve Sawgrass. Whether you want to build it or play it first, join
our community on [Discord](https://discord.gg/gvYN6hWGsa) and help shape the future of Sawgrass.

---

Sawgrass is a multiplayer platform for GTA VI (Xbox Series build 1.0.2.1) running on PC through a compatibility
layer: our own dedicated server written in Rust, a client module loaded into the game, a scripting API for game
modes, and the **Sawgrass Launcher**.

## The goal

Sawgrass is two things, and it is only finished when both are:

1. **One big shared world, built to be modded.** Up to **4096 players in one world** on one server, with the server
   in charge: it decides where everyone is, what hit what, who owns which car and what is in its trunk. Every server
   owner writes their own game mode as sandboxed Luau resources over a public API (events, commands, permissions,
   state, web pages in the game's picture). Roleplay is the first game mode we build and test for, but it is one mode
   among those anyone can write, not the product itself.
2. **Joining and hosting as easy as any big community-server mod.** Open the launcher, pick a server, press Play.
   The launcher downloads and checks everything the server needs, and keeps itself and the client module up to date.
   Hosting is one command on a Linux VPS: the server registers itself, and friends join it by a short code
   (`SG-XXXX`). No VPN, no port forwarding on a player's PC.

**Where that stands:** the server side is built and load-tested with thousands of bots. In the game, players and
bots meet on one Sawgrass server, walk, ride in one car and change seats, shoot, see car damage, and see web pages a
server opens. Most of what one player sees of another is **built but not yet confirmed by a person in the game** (see
[Progress](#progress)); the current work is moving those rows to "works" with automatic in-game tests and an
autonomous test lab. The launcher, player accounts and player-hosted servers are built and in use by testers.

> [!IMPORTANT]
> **Unofficial fan project.** Sawgrass is not affiliated with, endorsed or approved by Rockstar Games, Take-Two
> Interactive, Microsoft or Xbox. No game files, game code, keys or download links are here, and none will be given.
> Sawgrass doesn't help anyone get a copy of any game; use it only with a copy you have the right to use. It never
> connects the game to Rockstar, GTA Online or Xbox services: sessions run on Sawgrass servers that players and
> communities host themselves. Free, no warranty. See [Legal](#legal).

---

<!-- TODO(Stiv): add launcher screenshots to docs/assets/screens/ and replace each placeholder below. -->

| | |
|:-:|:-:|
| 📷 **[Screenshot placeholder: Launcher, Servers page]**<br><sub>`docs/assets/screens/launcher-servers.png`</sub> | 📷 **[Screenshot placeholder: Launcher, Browse (all servers)]**<br><sub>`docs/assets/screens/launcher-browse.png`</sub> |
| **Servers:** the selected server, its players and ping, the compatibility layer, and one Play button | **Browse:** every server in one table, with your own and your friends' servers on top |
| 📷 **[Screenshot placeholder: Launcher, Your own server]**<br><sub>`docs/assets/screens/launcher-host.png`</sub> | 📷 **[Screenshot placeholder: Launcher, Settings]**<br><sub>`docs/assets/screens/launcher-settings.png`</sub> |
| **Your own server:** a setup code and the install command for a VPS | **Settings:** the game file, your name, language, updates |
| 📷 **[Screenshot placeholder: in game, two players and a shared car]**<br><sub>`docs/assets/screens/game-shared-car.png`</sub> | 📷 **[Screenshot placeholder: in game, a resource's web page]**<br><sub>`docs/assets/screens/game-web-page.png`</sub> |
| **In game:** two players in one car, each in their own seat | **In game:** a server's web page drawn over the game |

<sub>Screenshots taken by the launcher and the game on a tester's PC. Server names, addresses and players shown are
test data.</sub>

**Contents:** [At a glance](#at-a-glance) · [Progress](#progress) · [Where it stands](#where-it-stands) ·
[How things are tested](#how-things-are-tested) · [What works today](#what-works-today) ·
[Controls](#controls-in-game) · [The launcher](#the-sawgrass-launcher) · [Hosting a server](#hosting-a-server) ·
[Roadmap](#roadmap) · [Roadblocks](#roadblocks) · [Help us](#where-we-could-use-help) ·
[Become a tester](#become-a-tester) · [Parts](#parts) · [How the work runs](#how-the-work-runs) · [Legal](#legal)

<sub>Status as of **2026-12-14**: Launcher **0.3.24**, client protocol 36, game build Xbox Series 1.0.2.1. Every
claim below comes from the project's own capability map, test runs and lab reports.</sub>

## At a glance

- **A server built for 4096 players.** Measured with headless bots that speak the real protocol: **3,800 bots fit
  on two CPU cores at 20 Hz**; the server runs at 30 Hz by default and sends each player delta snapshots of the
  nearest entities only.
- **Server authority.** Movement, speed and teleports are checked; a shot that is too far, too fast, without a
  weapon or with too many pellets is refused; car trunks, police-car looks and players' health live on the server.
  Money is kept by one durable writer (RocksDB, **51,542 durable transfers per second** measured).
- **Players meet in the game.** Two or more players and test bots join one Sawgrass server from inside the game, see
  each other walk, run, crouch and jump, and see name tags over each other's heads, chosen by the server.
- **Cars together.** Several players ride in one car, each in their own seat, change seats without getting out, and
  every player sees the same damage: tyres, rims, doors, windows, fire and wrecks.
- **An empty, quiet world.** While connected, the game's own pedestrians and traffic are removed, there is no wanted
  level, the police ignore players, and no story save is written.
- **Separate worlds on one server.** Routing buckets: players in other buckets are not seen, and each bucket has its
  own clock and weather.
- **Web pages in the game.** A server's resource can open a web page drawn over the game; what one player types on
  it reaches every player who has it open. The page's files come over the game connection.
- **Bans that hold.** A banned player is refused with the reason; the game tries three times, shows the reason and
  closes.
- **The Sawgrass Launcher (0.3.24):** server list with live status, Telegram sign-in, signed downloads checked by
  SHA-256 and an Ed25519 signature, a choice of compatibility layer, player-hosted servers joined by code, five
  languages (English, Russian, Spanish, Portuguese, French).
- **An autonomous test lab.** An agent starts the game, a local server and bots by itself and measures sync errors
  frame by frame. Its latest result: a remote player walking now stays within **4-5 cm** (p95) of where its owner
  is, against 2.1-2.7 m before.

## Progress

The goal broken into the features a player would notice. **Progress** is our estimate from the project's capability
map: every behaviour one player can see of another has a row, and a row counts in full when a person saw it work in
the game, half when it is built and merged but not yet confirmed in the game, and a quarter when only part of it
works. "Checked" means a person saw it work in the game on a named build, or an automatic test in the game passed.

### 1. One shared world

| Feature | Progress | Checked in the game | Still to do |
|---|---|---|---|
| Other players on foot: place, pace, turning, crouch, jumps | ▰▰▰▰▱▱▱▱▱▱ 44 % | Name tags over heads; walking in the lab within 5 cm (p95) | Confirm jumps and climbs, each player's own body and clothes, swimming, cover; the walk animation in step with its owner |
| Animations | ▰▰▰▱▱▱▱▱▱▱ 27 % | — | Confirm full-body and upper-body clips in the game; clips, handcuffs and freezing given by server scripts |
| Driving | ▰▰▰▰▰▱▱▱▱▱ 51 % | Police cars with lightbar and markings, set by the server; trunks held by the server | Confirm smooth driving at speed, collisions; engine sound; parked cars resting on their wheels at once |
| Getting in and seats | ▰▰▰▰▰▱▱▱▱▱ 54 % | Changing seats inside a car; a passenger taking the wheel the driver left | Confirm entry animations, getting out while moving, late joiners seeing seated players |
| Car damage | ▰▰▰▰▱▱▱▱▱▱ 47 % | — (built: tyres, rims, doors, windows, fire, wrecks; automatic in-game scenarios written for each) | Broken single lights, dents where the car was hit |
| Weapons and shooting | ▰▰▰▰▱▱▱▱▱▱ 45 % | A weapon given by the server arrives in about 3 s, earlier weapons kept (lab run) | Each of the game's 100 weapon items held as itself; reloading; ammo after a give |
| Close combat, death and respawn | ▰▰▰▰▱▱▱▱▱▱ 46 % | — | Confirm punches, falls, death and respawn decided by the server; the punch's swing and flinch |
| World and connection | ▰▰▰▰▰▱▱▱▱▱ 56 % | Same time of day; empty world; no wanted level; routing buckets; bans | Weather and doors confirmed; a loading page while joining; reasons for a refused join on that page |
| Scripting and pages for game modes | ▰▰▰▰▰▰▰▰▰▱ 90 % | Web pages over the game, shared between players; F8 command box; pages installed by the launcher | Client-side scripts, storage for resources, world objects, map blips, notifications, key bindings, server NPCs |

### 2. Joining and hosting

| Feature | Progress | Done | Still to do |
|---|---|---|---|
| The launcher | ▰▰▰▰▰▰▰▰▱▱ 80 % | Server list, Telegram sign-in, signed downloads, compatibility layers, self-update, five languages | Server browser for many projects' servers; first-run download into an empty folder confirmed |
| Player-hosted servers | ▰▰▰▰▰▰▰▱▱▱ 70 % | One command on a Linux VPS, registration with the hub, join by `SG-XXXX` code, update and roll-back by the owner | Password-protected servers |
| Modding kit | ▰▱▱▱▱▱▱▱▱▱ 10 % | A scripting API reference for resource authors; example resources | A resource template, a local server with bots to try a mod without the game, an API reference generated from the code, a guide for AI coding agents |
| Scale | ▱▱▱▱▱▱▱▱▱▱ 0 % | 3,800 bots on two cores in load tests | Real players on public servers, gateways in their own processes, moderation |

## Where it stands

| Phase | Goal | Status |
|---|---|---|
| 1 Foundation and measurements | Workspace, rules, CI; every big choice measured first (storage, transport, serialization, compression, visibility, scripting, voice, tick model) | ✅ Done |
| 2 The server, without the game | Parallel tick for 4096 players, delta snapshots, movement and rate checks, durable storage, Luau resources; load-tested with bots | ✅ Done |
| 3 Players in the game | The client module in the game, players and bots meeting in one world, name tags, the server's clock, an empty world | ✅ Done |
| 4 Cars | Several players in one car, damage, police cars, trunks | 🛠️ In progress: car looks (colours, plates, mods) and cars across the streaming range |
| 5 Shootouts, voice and looks | Weapons, health, death and respawn from the server; each player's own model and clothes; proximity voice | 🛠️ In progress |
| 6 A platform for resources | Everything a game mode needs from the public API | 🛠️ In progress: server API, web pages, connection gate, buckets done; client scripts and storage next |
| 7 Launcher, hub and modding kit | Launcher, accounts, player-hosted servers; a modding kit made for people and AI agents | 🛠️ In progress: launcher, hub and hosting built; modding kit next |
| 8 Reference roleplay server | A full roleplay mode built only on the public API: characters, chat, inventory, economy, factions, admin tools | 🎯 Next |
| 9 Scale | Real players on public servers, operations and moderation | ⚪ Later |

## How things are tested

| Level | Meaning |
|---|---|
| **Works (seen in the game)** | A person saw it work in the game on a named build. The standard for "done". |
| **Automatic in-game test** | The developer menu's auto tests: a bot acts on the server, the client module compares what the server sent with what the game reports, and gives PASS or FAIL with no person judging. Scenarios cover walking, seats, two players with one car, damage, hits and death, the clock. |
| **Human check** | A scene in the developer menu where a tester looks and presses "Looks right" or "Report a problem", for what can't be read as a number: smoothness, how an animation looks, glass, sound. Reports go to the server as files. |
| **The lab** | An agent runs the game, a local server and bots by itself, records per-frame telemetry and compares a sync method against a measured baseline, with confidence intervals. |
| **Load test** | Thousands of headless bots that walk, drive, shoot, pay each other and misbehave on purpose, against the real server. |
| **CI** | Tests without the game: the server, the protocol, and the client module on a fake game. They prove the logic, not what the game shows. |

Every behaviour has a permanent ID in the capability map, and every test, scenario and tester report names the IDs it
checks. A behaviour that nothing checks is marked as a known gap, not hidden.

## What works today

### Players

| Feature | Tested | Result / proof |
|---|---|---|
| Joining a Sawgrass server from inside the game, with players and bots | Two players + bots | Players and bots meet in one world |
| Name tags over each player's head, chosen by the server | Seen in the game (2026-12-05) | Shown with a player and bots |
| A remote player walking where its owner walks | The lab (2026-12-14) | Position p95 **0.04-0.05 m** in three walking scenarios (budget 0.10 m), against 2.1-2.7 m without the change; heading p95 0.5-2.0°; the same action as its owner in 98.7-99.5 % of frames |
| A weapon given by the server | The lab (2026-12-13) | Given in about 3 s, no crash or refusal, earlier weapons kept |
| A banned player is refused | Seen in the game (2026-12-05) | The game tries three times, shows the reason and closes |

### Cars

| Feature | Tested | Result / proof |
|---|---|---|
| Changing seats inside a car; a passenger taking the wheel the driver left | Seen in the game (2026-12-05) | No getting out needed |
| Police cars: lightbar, markings and police tag set by the server | Seen in the game (2026-12-05) | Set on a civilian model by the server |
| A car's trunk holds the same items for everyone | Seen in the game (2026-12-05) | The server keeps the items |
| Seats, driving with two, damage, a ruined car | Built; automatic in-game scenarios written, results not yet published | The scenario: a bot walks to its car, takes every seat, drives, gets out of a moving car, and shoots a tyre, a window and a light; the server decides what breaks |

### The world

| Feature | Tested | Result / proof |
|---|---|---|
| The same time of day for everyone | Seen in the game (2026-12-05) | The server's hour set without washing the picture out |
| No pedestrians or traffic of the game while connected | Seen in the game (2026-12-05) | Swept and removed around the player |
| No wanted level, police ignore players, no story save | Seen in the game (2026-12-05) | |
| Routing buckets | Seen in the game (2026-12-05) | Players and entities in other buckets are not seen; each bucket's clock shows only there |
| A resource's web page over the game, shared between players | Seen in the game (2026-12-05) | A note written on the demo board reached everyone with the page open |
| Pages installed by the launcher | Seen in the game (2026-12-05) | The web host and its runtime installed by Play |

### The server (without the game)

| Feature | Tested | Result / proof |
|---|---|---|
| Players in one world | Load test | **3,800 bots** on two cores at 20 Hz; at 4,096 the gateway, not the tick, is the limit |
| Durable money | Benchmark | **51,542** durable transfers/s with RocksDB behind one writer (PostgreSQL: 3,437-5,666/s) |
| Bytes on the wire | Benchmark | Delta snapshots: **59 % fewer bytes** |
| Bad connections | Benchmark | QUIC: 202 ms event p99 at 10 % packet loss |
| Runaway scripts | Benchmark | Luau with native code stops every endless loop |

## Controls (in game)

| Key | What it does |
|---|---|
| F6 | Developer menu: tools |
| F7 | Developer menu: automatic tests and human checks |
| F8 | Command box: send a server command as your player and see the answer |
| F5 | Take the keyboard and mouse back from every web page |

Everything else is the normal game controls.

## The Sawgrass Launcher

One program instead of scripts: `SawgrassLauncher.exe`, a single portable file written in Rust, no installer.
Download it from [Releases](../../releases) or [sawgrass.online](https://sawgrass.online).

| Page | What it does |
|---|---|
| **Servers** | The selected server: description, players and ping, which build it runs; the compatibility layer for your graphics card; the Ready card that says what is still missing; and **Play** |
| **Browse** | Every server in one table; **My servers** (the ones you host) and the ones friends shared by code (`SG-XXXX`) on top |
| **Your own server** | Create a server: a one-time setup code and the install command for your VPS; a new secret for a server you host |
| **Guide** | How to join, step by step |
| **Settings** | The game file, your name, language (English, Russian, Spanish, Portuguese, French), updates, developer mode |

How it works:

- **Sign-in with Telegram.** The project's Telegram bot gives an access code; the session is sealed on your PC with
  Windows DPAPI and never shown to anyone.
- **Signed downloads.** Each build's file list is signed with Ed25519 and every file is checked by SHA-256 before it
  replaces the old one. Only missing or changed files are downloaded, and a switch back to a server you played on
  downloads nothing.
- **The right build for each server.** Servers can run different builds; Play refuses a module that doesn't speak the
  server's protocol, and downloads the right one first.
- **Compatibility layers.** The game runs on PC through a compatibility layer; the launcher offers the ones that fit
  your graphics card and downloads only the one you pick.
- **Self-update.** The launcher replaces itself only with a newer, checked version.
- **Server passwords** are asked once, kept sealed on your PC, and never sent to the hub.

The launcher's source code is published with every release under AGPL-3.0.

## Hosting a server

Anyone can run a Sawgrass server on their own Linux VPS:

1. In the launcher, open **Your own server** and press **Create server** to get a one-time setup code.
2. On the VPS, run the install command the launcher shows. It installs a signed server release, registers it with the
   hub and keeps it up to date; the owner can update and roll back.
3. Share the server's `SG-XXXX` code with friends. They add it in the launcher and press Play.

A player-hosted server serves its own resources and a mirror of the client build, so players download them from the
owner's machine.

## Roadmap

Top of the list right now:

1. **Confirm in the game what is built.** Move the "built" rows of the capability map to "works", with automatic
   in-game tests where the game can report a number and human checks where it can't.
2. **Each player's own body.** Remote players made with their own model and clothes, not as copies of the local
   player's character.
3. **Animation in step.** Remote players are in the right place doing the right thing; the next lab stage puts their
   steps in phase with their owner's.
4. **Weapons for real.** Every one of the game's 100 weapon items held and fired as itself, with the server deciding
   damage.
5. **Cars across the streaming range** with no duplicates, and car looks (colours, plates, mods).
6. **Client scripts and storage for resources,** then voice: a relay on the server and push-to-talk by distance.
7. **The reference roleplay server,** written only on the public API.
8. **The modding kit:** a resource template, a local server with bots, a generated API reference, and rules an AI
   coding agent can follow and check its own work against.

## Roadblocks

What's stopping us right now:

- **Remote players look like the local player.** They are copies of the local player's character for now; players'
  models and clothes are held by the server but not shown until remote players are made with their own model.
- **Animation out of step.** In the lab the remote player is in the right place (4-5 cm) and doing the right action
  (99 % of frames), but its bones are 0.29-0.41 m off at p95 and its step is in phase in only 16-23 % of frames. This
  needs the animation's phase.
- **Weapons:** the game's single-item give works for one weapon at a time, but the game holds back weapons past two
  handguns and two long guns, and melee weapons did not arrive in the first run.
- **Jumps and climbs** are sent by their owner; the first two ways to make a remote player jump did nothing in the
  game, and the third is not yet confirmed.
- **No command found yet** to break a single light of a car or to dent its body where it was hit.
- **A parked car can hang over the ground** for a while after it appears, until someone drives it.
- **Compatibility layers.** The game runs on PC only through community compatibility layers that run the Xbox Series
  build; every game or layer update can move the functions Sawgrass needs, and they are found again per build.

## Where we could use help

- **Testers** with a PC that runs the game through a compatibility layer, for multiplayer sessions (see below).
- **Reverse engineering** of the Xbox Series 1.0.2.1 build: animation phase, a single-light break, body dents,
  putting a new vehicle on the ground, the game's weapon limits.
- **Rust:** server, client module, bots and tooling.
- **Luau resource authors:** game modes and the reference roleplay server.
- **More agent hands:** a person with their own AI coding agent can take a lane end to end under the project's rules.

Reach us on [Discord](https://discord.gg/gvYN6hWGsa) or [Telegram](https://t.me/sawgrass_mp), or see [sawgrass.online](https://sawgrass.online).

## Become a tester

We need people with a working setup who can play short sessions with other players and say what they see.

**[Apply on Discord](https://discord.gg/gvYN6hWGsa)**: tell us your graphics card and when you can play.

What you need: a Windows PC with a graphics card that runs one of the compatibility layers the launcher offers, a
copy of the game you have the right to use that reaches free roam, and the Sawgrass Launcher. Sawgrass does not
provide or help get any part of the game, and nothing from the game is shared here.

## Parts

| Part | What |
|---|---|
| **Dedicated server** (Rust) | One world for 4096 players: parallel tick, delta snapshots over QUIC, server authority, movement and cheat checks, durable storage |
| **Client module** (Rust) | Loaded into the game on PC through the compatibility layer's mod loader; connects it to any Sawgrass server and syncs players, cars and the world |
| **Luau scripting** | A server's rules as resources: sandboxed Luau scripts with deadlines and memory caps over a public API |
| **Web host** | Draws resources' web pages over the game |
| **Load-test bots** (Rust) | Headless clients that speak the real protocol; also replay recorded sessions and drive the in-game auto tests |
| **Sawgrass Launcher** (Rust, egui) | Server list, sign-in, signed downloads, compatibility layers, player-hosted servers. **Source published with each release, AGPL-3.0** |
| **Hub** | Player accounts through Telegram, the list of player-hosted servers with join codes, signed client downloads |
| **The lab** | Autonomous measurement of sync errors in the real game |

## How the work runs

Sawgrass is built by a small team of people and AI coding agents. Agents work under written rules and checks: every
change is a reviewed pull request with tests, every behaviour players see has an ID in the capability map, and every
big choice was measured before it was made. People set the direction, play the test builds and approve big changes.

## Legal

Sawgrass is an unofficial, non-commercial fan project. It is not affiliated with, endorsed, sponsored or approved by
Rockstar Games, Take-Two Interactive, Microsoft or Xbox. Grand Theft Auto, GTA, Grand Theft Auto VI and Rockstar
Games are trademarks of Take-Two Interactive Software, Inc.; Xbox is a trademark of Microsoft. They are named only to
say what Sawgrass works with.

- **No game content.** This repository and its releases have no game files, game code, assets, keys, decryption
  tools or download links, and won't give any. Sawgrass doesn't help anyone get a copy of any game. Use it only with
  a copy you have the right to use, and follow the laws and terms that apply to you.
- **Offline from official services.** Sawgrass never connects the game to Rockstar Games, GTA Online or Xbox
  network, and it isn't a cheat for any official online mode. Sessions run on Sawgrass servers.
- **Third-party compatibility layers** are separate projects with their own licences; Sawgrass doesn't include the
  game in them.
- **Free software, no warranty.** The Sawgrass Launcher is licensed under the GNU Affero General Public License
  v3.0 ([LICENSE-sawgrass-AGPL](LICENSE-sawgrass-AGPL)); provided as is, use at your own risk.
- **Rights holders:** open an issue titled "Rights holder request" and the material will be taken down promptly.
