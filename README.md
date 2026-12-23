<p align="center">
  <img src="docs/assets/logo.png" alt="Sawgrass" width="420">
</p>

<h3 align="center">A multiplayer platform for GTA VI</h3>
<p align="center"><b>Run your own server. Build your own game modes. Join with one launcher.</b></p>

<p align="center">
  <a href="https://sawgrass.online"><img src="https://img.shields.io/badge/Website-sawgrass.online-7cf000?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website: sawgrass.online"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Launcher_0.4.6-14e1f0?style=for-the-badge&logo=windows&logoColor=white" alt="Download the launcher 0.4.6"></a>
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

Sawgrass is a multiplayer platform for GTA VI: our own dedicated server written in Rust, a client module loaded into the game, a scripting API for game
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
server opens. In the last ten days much more was built: voice chat, client-side scripts, storage for resources,
swimming, reloads, players' own outfits, and explosions that reach other players. Most of what one player sees of
another is still **built but not yet confirmed by a person in the game** (see [Progress](#progress)), and confirming it
is the current work. The launcher, player accounts, player-hosted servers and their web panel are in use.

> [!IMPORTANT]
> **Unofficial fan project.** Sawgrass is not affiliated with, endorsed or approved by Rockstar Games, Take-Two
> Interactive. No game files, game code or download links are here, and none will be given.
> Sawgrass doesn't help anyone get a copy of any game; use it only with a copy you have the right to use. It never
> connects the game to Rockstar or GTA Online services: sessions run on Sawgrass servers that players and
> communities host themselves. Free, no warranty. See [Legal](#legal).

---

<!-- TODO(Stiv): add launcher screenshots to docs/assets/screens/ and replace each placeholder below. -->

| | |
|:-:|:-:|
| <img src="docs/assets/launcher-servers.png" alt="Launcher, Servers page" width="100%"> | <img src="/docs/assets/launcher-browse.png" alt="Launcher, Servers page" width="100%"> |
| **Servers:** the selected server, its players and ping, and one Play button | **Browse:** every server in one table, with your own and your friends' servers on top |
| <img src="/docs/assets/launcher-host.png" alt="Launcher, Servers page" width="100%"> | <img src="/docs/assets/launcher-settings.png" alt="Launcher, Servers page" width="100%"> |
| **Your own server:** a setup code and the install command for a VPS | **Settings:** the game file, your name, language, updates |


**Contents:** [At a glance](#at-a-glance) · [Progress](#progress) · [Where it stands](#where-it-stands) ·
[How things are tested](#how-things-are-tested) · [What works today](#what-works-today) ·
[Controls](#controls-in-game) · [The launcher](#the-sawgrass-launcher) · [Hosting a server](#hosting-a-server) ·
[Roadmap](#roadmap) · [Roadblocks](#roadblocks) · [Help us](#where-we-could-use-help) ·
[Become a tester](#become-a-tester) · [Parts](#parts) · [How the work runs](#how-the-work-runs) · [Legal](#legal)

<sub>Status as of **2026-12-23**: Launcher **0.4.6**. Every claim below comes from the project's own capability map,
merged changes, test runs and lab reports.</sub>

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
  every player is meant to see the same damage: tyres, rims, doors, windows, fire and wrecks. In lab runs of the real
  game, the damage a watching player saw matched the driver's in 9 runs out of 9.
- **Voice and text chat.** Push-to-talk voice that fades with distance, and a text chat window. Both are built and
  waiting for their first check in the game.
- **An empty, quiet world.** While connected, the game's own pedestrians and traffic are removed, there is no wanted
  level, the police ignore players, and no story save is written.
- **Separate worlds on one server.** Routing buckets: players in other buckets are not seen, and each bucket has its
  own clock and weather.
- **Web pages in the game.** A server's resource can open a web page drawn over the game; what one player types on
  it reaches every player who has it open. The page's files come over the game connection.
- **Game modes on both sides.** Resources run sandboxed Luau on the server and on the player's PC, keep data across
  restarts, and can use map blips, markers, notices, key bindings, standing NPCs, map files and HTTP requests.
- **Bans that hold.** A banned player is refused with the reason; the game tries three times, shows the reason and
  closes.
- **The Sawgrass Launcher (0.4.6):** public servers with live status, sign-in with Telegram or Fluxer, signed
  downloads checked by SHA-256 and an Ed25519 signature, player-hosted servers joined by code, a server list inside
  the game, five languages (English, Russian, Spanish, Portuguese, French).
- **An autonomous test lab.** An agent starts the game, a local server and bots by itself and measures sync errors
  frame by frame. It now studies collisions between cars, and has recorded **327 of 327** vehicle models in the game.

## Progress

The goal broken into the features a player would notice. **Progress** is our estimate from the project's capability
map: every behaviour one player can see of another has a row, and a row counts in full when a person saw it work in
the game, half when it is built and merged but not yet confirmed in the game, and a quarter when only part of it
works. Changes merged by 2026-12-23 are counted. Three things are merged but left out: animations and handcuffs given
by server scripts, which the game can't show yet, and the swing of a punch, which did not play when it was last tried.
"Checked" means a person saw it work in the game on a named build, or an automatic test in the game passed.

### 1. One shared world

| Feature | Progress | Checked in the game | Still to do |
|---|---|---|---|
| Other players on foot: place, pace, turning, crouch, jumps, swimming | ▰▰▰▰▰▱▱▱▱▱ 48 % | Name tags over heads | Confirm walking and running in step, falls, swimming, each player's own body and outfit; jumps and climbs; taking cover |
| Animations | ▰▰▰▱▱▱▱▱▱▱ 27 % | — | Confirm full-body and upper-body animations and the relayed body poses; clips, handcuffs and freezing given by server scripts |
| Driving | ▰▰▰▰▰▱▱▱▱▱ 53 % | Police cars with lightbar and markings, set by the server; trunks held by the server; side hits between two cars at 20-40 m/s (lab run) | Confirm smooth driving at speed, engine and siren for others, helicopters and planes; parked cars resting on their wheels at once |
| Getting in and seats | ▰▰▰▰▰▱▱▱▱▱ 54 % | Changing seats inside a car; a passenger taking the wheel the driver left | Confirm the smoother passenger ride, entry animations, getting out while moving, late joiners seeing seated players |
| Car damage | ▰▰▰▰▰▱▱▱▱▱ 47 % | A watching player gets the damage the driver has, 9 runs of 9 (lab run) | Confirm each kind of damage by eye; broken single lights; dents where the car was hit |
| Weapons and shooting | ▰▰▰▰▰▱▱▱▱▱ 47 % | A weapon given by the server arrives in about 3 s, earlier weapons kept (lab run) | Confirm aiming, reloads, weapon changes, weapons carried on the body, grenades and rockets for others; more than two handguns and two long guns |
| Close combat, death and respawn | ▰▰▰▰▰▱▱▱▱▱ 46 % | — | Confirm punches, grabs, falls, death and respawn decided by the server; the punch's swing and flinch |
| World and connection | ▰▰▰▰▰▰▱▱▱▱ 63 % | Same time of day; empty world; no wanted level; routing buckets; bans | Confirm the loading page while joining, join tickets, account bans, reconnecting; weather and doors in the game; the world running on behind the pause menu |
| Scripting and pages for game modes | ▰▰▰▰▰▰▰▰▰▱ 88 % ¹ | Web pages over the game, shared between players; F8 command box; pages installed by the launcher; the admin menu (F2) | Confirm client scripts, blips, markers, notices, key bindings and NPCs; show placed objects in the game |

<sub>¹ Covers only the four behaviours of pages and commands in the capability map. The new client-side functions are not
in this number yet.</sub>

### 2. Joining and hosting

These four are our own estimates; they have no rows in the capability map.

| Feature | Progress | Done | Still to do |
|---|---|---|---|
| The launcher | ▰▰▰▰▰▰▰▰▱▱ 80 % | Public servers with search and favourites, server list in the game, sign-in with Telegram or Fluxer, signed downloads, self-update, five languages | First-run download into an empty folder confirmed |
| Player-hosted servers | ▰▰▰▰▰▰▰▱▱▱ 70 % | One command on a Linux VPS, join by `SG-XXXX` code; a web panel with players, bans, resources, console, a team with roles, and automatic updates while the server is empty | Password-protected servers |
| Modding kit | ▰▰▰▰▰▱▱▱▱▱ 50 % | A resource template, a local server with bots to try a mod without the game, an API reference generated from the code, a guide and checks for AI coding agents, example resources | Tried by authors outside the team; more complete examples |
| Scale | ▱▱▱▱▱▱▱▱▱▱ 0 % | 3,800 bots on two cores in load tests | Real players on public servers, gateways in their own processes, moderation |

## Where it stands

| Phase | Goal | Status |
|---|---|---|
| 1 Foundation and measurements | Workspace, rules, CI; every big choice measured first (storage, transport, serialization, compression, visibility, scripting, voice, tick model) | ✅ Done |
| 2 The server, without the game | Parallel tick for 4096 players, delta snapshots, movement and rate checks, durable storage, Luau resources; load-tested with bots | ✅ Done |
| 3 Players in the game | The client module in the game, players and bots meeting in one world, name tags, the server's clock, an empty world | ✅ Done |
| 4 Cars | Several players in one car, damage, police cars, trunks | 🛠️ In progress: colours, plates, mods and cars across the streaming range are built; collisions are being measured in the lab |
| 5 Shootouts, voice and looks | Weapons, health, death and respawn from the server; each player's own model and clothes; proximity voice | 🛠️ In progress: all built, voice included; now being confirmed in the game |
| 6 A platform for resources | Everything a game mode needs from the public API | 🛠️ In progress: server and client scripts, storage, web pages, blips, markers, NPCs and map files built; placed objects next |
| 7 Launcher, hub and modding kit | Launcher, accounts, player-hosted servers; a modding kit made for people and AI agents | 🛠️ In progress: launcher, hub, hosting, web panel and the first modding kit built |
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
| A remote player walking where its owner walks | The lab (2026-12-14), a lab build | Position p95 **0.04-0.05 m** in three walking scenarios (budget 0.10 m), against 2.1-2.7 m without the change. This exact change is not in the released build yet |
| A weapon given by the server | The lab (2026-12-13) | Given in about 3 s, no crash or refusal, earlier weapons kept |
| A banned player is refused | Seen in the game (2026-12-05) | The game tries three times, shows the reason and closes |

### Cars

| Feature | Tested | Result / proof |
|---|---|---|
| Changing seats inside a car; a passenger taking the wheel the driver left | Seen in the game (2026-12-05) | No getting out needed |
| Police cars: lightbar, markings and police tag set by the server | Seen in the game (2026-12-05) | Set on a civilian model by the server |
| A car's trunk holds the same items for everyone | Seen in the game (2026-12-05) | The server keeps the items |
| Two cars hitting each other from the side at 20-40 m/s | The lab (2026-12-17) | 29 hits: the hit car changed speed as it should, with no snap back. Wider collision measurements are still running |
| Damage seen by a watching player | The lab (2026-12-17) | The same as the driver's in **9 of 9** runs; new damage arrives in 30-150 ms |
| Seats, driving with two, a ruined car | Built; automatic in-game scenarios written, results not yet published | The scenario: a bot walks to its car, takes every seat, drives, gets out of a moving car, and shoots a tyre, a window and a light; the server decides what breaks |

### The world

| Feature | Tested | Result / proof |
|---|---|---|
| The same time of day for everyone | Seen in the game (2026-12-05) | The server's hour set without washing the picture out |
| No pedestrians or traffic of the game while connected | Seen in the game (2026-12-05) | Swept and removed around the player |
| No wanted level, police ignore players, no story save | Seen in the game (2026-12-05) | |
| Routing buckets | Seen in the game (2026-12-05) | Players and entities in other buckets are not seen; each bucket's clock shows only there |
| A resource's web page over the game, shared between players | Seen in the game (2026-12-05) | A note written on the demo board reached everyone with the page open |
| Pages installed by the launcher | Seen in the game (2026-12-05) | The web host and its runtime installed by Play |
| The admin menu: world, teleport, vehicles, appearance, weapons, players | Seen in the game (2026-12-16) | Opens over the game; its vehicle and character previews appear, with some twitching that has been worked on since |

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
| F6 | The launcher's server list; on the project's test servers also the developer menu's tools |
| N | Hold to talk (voice chat; the key can be changed) |
| T | Text chat, on servers that run the chat resource |
| F2 | Admin menu, for admins on servers that run it |
| F7 | On the project's test servers: developer menu with automatic tests and human checks |
| F8 | Command box: send a server command as your player and see the answer |
| F5 | Take the keyboard and mouse back from every web page |

Everything else is the normal game controls.

## The Sawgrass Launcher

One program instead of scripts: `SawgrassLauncher.exe`, a single portable file written in Rust, no installer.
Download it from [Releases](../../releases) or [sawgrass.online](https://sawgrass.online).

| Page | What it does |
|---|---|
| **Servers** | Every server in one table, public ones, yours and your friends', with search, filters and favourites; a friend's server is added by its code (`SG-XXXX`). Each server has a page with its description, players and ping, what is still missing, and **Play** |
| **Your own server** | The servers you own or help to run; creating and managing one happens in the web panel, [panel.sawgrass.online](https://panel.sawgrass.online) |
| **How to join** | Four steps to the game |
| **Settings** | The game file, the compatibility layer, language (English, Russian, Spanish, Portuguese, French), account, updates, developer mode |

How it works:

- **Sign-in with Telegram or Fluxer** in the browser, or with an access code from the project's Telegram bot. The
  session is sealed on your PC with Windows DPAPI and never shown to anyone.
- **Your own compatibility layer.** You install the program that runs the game on Windows yourself; the launcher
  downloads none. It finds known layers on your PC, or you give the path to one, and you can add several.
- **Only the Sawgrass mod loads.** With a layer the launcher knows, your other mods are set aside while you play and
  put back afterwards.
- **The server list in the game.** F6 opens it while you play.
- **Signed downloads.** Each build's file list is signed with Ed25519 and every file is checked by SHA-256 before it
  replaces the old one. Only missing or changed files are downloaded, and a switch back to a server you played on
  downloads nothing.
- **The right build for each server.** Servers can run different builds; Play refuses a module that doesn't speak the
  server's protocol, and downloads the right one first.
- **Self-update.** The launcher replaces itself only with a newer, checked version.
- **Server passwords** are ready in the launcher (asked once, kept sealed on your PC, never sent to the hub); servers
  do not support them yet.

The launcher's source code is published with every release under AGPL-3.0.

## Hosting a server

Anyone can run a Sawgrass server on their own Linux VPS:

1. Open the web panel, [panel.sawgrass.online](https://panel.sawgrass.online), sign in with the account you use in the
   launcher and create a server.
2. On the VPS, run the install command the panel shows. It installs a signed server release, registers it with the
   hub and keeps it up to date; the owner can update and roll back.
3. Share the server's `SG-XXXX` code with friends. They add it in the launcher and press Play.

In the panel the owner also sees players, bans, the console and the log, starts and stops resources, adds their own
from a zip link, and invites a team with roles and permissions.

A player-hosted server serves its own resources and a mirror of the client build, so players download them from the
owner's machine.

## Roadmap

Top of the list right now:

1. **Confirm in the game what is built.** Move the "built" rows of the capability map to "works", with automatic
   in-game tests where the game can report a number and human checks where it can't. First: weapons between two
   players, voice, swimming, players' own outfits.
2. **Cars that collide right.** The lab measures contacts between cars at many speeds and angles, so that a crash ends
   the same way for everyone.
3. **Animation in step.** Remote players' steps and poses in phase with their owner's.
4. **Weapons for real.** Every one of the game's 100 weapon items held and fired as itself, with the server deciding
   damage.
5. **Finish the resource platform:** placed objects shown in the game, animations given by scripts, voice channels
   for radio and phone calls.
6. **Password-protected servers.**
7. **The reference roleplay server,** written only on the public API.

## Roadblocks

What's stopping us right now:

- **Checking takes people.** Features are merged faster than two or more players can sit down and confirm them in the
  game. This is where testers help most.
- **Animation out of step.** In the lab's walking runs the remote player was in the right place and doing the right
  action, but its step was in phase in only 16-23 % of frames. Relayed body poses are now built to address this and
  have not been measured yet.
- **Hard crashes.** After a side hit at 50-70 m/s the player's own car sometimes freezes.
- **Weapons:** the game holds back weapons past two handguns and two long guns; in a lab run 46 of the 100 weapon items
  arrived.
- **Jumps and climbs** are sent by their owner; the first two ways to make a remote player jump did nothing in the
  game, and the third is not yet confirmed.
- **Animations given by server scripts** and **placed objects** are held by the server, but the game does not show
  them yet.
- **Not built yet:** breaking a single light of a car, dents in its body where it was hit, and taking cover.
- **A parked car can hang over the ground** for a while after it appears, until someone drives it.

## Where we could use help

- **Testers** with a gaming PC, for multiplayer sessions (see below).
- **Rust:** server, client module, bots and tooling.
- **Luau resource authors:** game modes and the reference roleplay server.
- **More agent hands:** a person with their own AI coding agent can take a lane end to end under the project's rules.

Reach us on [Discord](https://discord.gg/gvYN6hWGsa) or [Telegram](https://t.me/sawgrass_mp), or see [sawgrass.online](https://sawgrass.online).

## Become a tester

We need people with a working setup who can play short sessions with other players and say what they see.

**[Apply on Discord](https://discord.gg/gvYN6hWGsa)**: tell us your graphics card and when you can play.

What you need: a Windows gaming PC, a
copy of the game you have the right to use that reaches free roam, a compatibility layer
you installed yourself, and the Sawgrass Launcher. Sawgrass does not
provide or help get any part of the game, and nothing from the game is shared here.

## Parts

| Part | What |
|---|---|
| **Dedicated server** (Rust) | One world for 4096 players: parallel tick, delta snapshots over QUIC, server authority, movement and cheat checks, durable storage |
| **Client module** (Rust) | Loaded into the game; connects it to any Sawgrass server and syncs players, cars and the world |
| **Luau scripting** | A server's rules as resources: sandboxed Luau scripts with deadlines and memory caps over a public API |
| **Web host** | Draws resources' web pages over the game |
| **Load-test bots** (Rust) | Headless clients that speak the real protocol; also replay recorded sessions and drive the in-game auto tests |
| **Sawgrass Launcher** (Rust, egui) | Server list, sign-in, signed downloads, player-hosted servers. **Source published with each release, AGPL-3.0** |
| **Hub** | Player accounts through Telegram and Fluxer, the list of player-hosted servers with join codes, signed client downloads |
| **Web panel** | Creating and running a player-hosted server from the browser |
| **The lab** | Autonomous measurement of sync errors in the real game |

## How the work runs

Sawgrass is built by a small team of people and AI coding agents. Agents work under written rules and checks: every
change is a reviewed pull request with tests, every behaviour players see has an ID in the capability map, and every
big choice was measured before it was made. People set the direction, play the test builds and approve big changes.

## Legal

Sawgrass is an unofficial, non-commercial fan project. It is not affiliated with, endorsed, sponsored or approved by
Rockstar Games or Take-Two Interactive. Grand Theft Auto, GTA, Grand Theft Auto VI and Rockstar
Games are trademarks of Take-Two Interactive Software, Inc. They are named only to
say what Sawgrass works with.

- **No game content.** This repository and its releases have no game files, game code, assets or download
  links, and won't give any. Sawgrass doesn't help anyone get a copy of any game. Use it only with
  a copy you have the right to use, and follow the laws and terms that apply to you.
- **Offline from official services.** Sawgrass never connects the game to Rockstar Games or GTA Online, and it isn't a cheat for any official online mode. Sessions run on Sawgrass servers.
- **Free software, no warranty.** The Sawgrass Launcher is licensed under the GNU Affero General Public License
  v3.0 ([LICENSE-sawgrass-AGPL](LICENSE-sawgrass-AGPL)); provided as is, use at your own risk.
- **Rights holders:** open an issue titled "Rights holder request" and the material will be taken down promptly.
portwatch-verify-ct1mdswpiyqe
gtavimods-DFQF
