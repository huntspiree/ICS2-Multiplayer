# ICS2 Multiplayer

<p align="center">
  <strong>One cafe. Two players. One shared adventure.</strong><br>
  An unofficial online co-op mod for Internet Cafe Simulator 2.
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases"><img alt="Release candidate 1.0 RC3" src="https://img.shields.io/badge/status-1.0%20RC3-orange"></a>
  <img alt="Players: 2" src="https://img.shields.io/badge/co--op-2%20players-2ea44f">
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows-0078D4">
  <img alt="BepInEx 5" src="https://img.shields.io/badge/loader-BepInEx%205-6f42c1">
  <img alt="Plugin 0.9.9.3" src="https://img.shields.io/badge/plugin-0.9.9.3-blue">
</p>

<p align="center">
  <b>English</b> · <a href="docs/README.ru.md">Русский</a> · <a href="docs/README.tr.md">Türkçe</a> · <a href="docs/README.de.md">Deutsch</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.pt-BR.md">Português (Brasil)</a> · <a href="docs/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases"><strong>Download / Releases</strong></a> ·
  <a href="#quick-start">Installation & setup</a> ·
  <a href="#features">All features</a> ·
  <a href="#controls">Controls</a> ·
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues">Report a bug</a>
</p>

> [!IMPORTANT]
> **Current build: 1.0 RC3 (plugin 0.9.9.3), a pre-release candidate.** Stable 1.0 is coming; no release date is announced. This build is intended for testing. The mod's current interface is in Russian; the documentation is multilingual. Both players must use the exact same build. A downloadable package, when available, will be listed under [Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases). Do not download the repository's source-code ZIP expecting it to contain the mod.

## Developers

[@huntspiree](https://github.com/huntspiree) · [@rostislav56565](https://github.com/rostislav56565)

## About the mod

Run an internet cafe together instead of playing alone. Build gaming PCs, manage customers, order hardware, prepare food, pay for upgrades and explore the city with a friend. One player can look after the cafe while the other goes shopping — everything happens in the same world, with one shared cash balance and persistent progress owned by the host.

ICS2 Multiplayer is a community-made, AI-assisted (vibe-coded) modification, built for two-player co-op. It is not an official multiplayer feature of the base game.

## At a glance

| | |
| --- | --- |
| Players | 2 (one host, one guest) |
| Game | Internet Cafe Simulator 2, Steam Windows version |
| Mod loader | BepInEx 5 |
| Network | Direct IPv4, UDP; LAN or a shared virtual network such as Porthole |
| Default port | `27880/UDP` |
| Shared progress | Host's world, shared money, three independent co-op save slots |
| Mod version | 1.0 RC3 / plugin `0.9.9.3` / protocol `18` |
| Interface | Russian |
| Documentation | English, Russian, Turkish, German, Spanish, Brazilian Portuguese, Simplified Chinese |

## Quick start

### 1. Install on both computers

- Both players need their own installed copy of Internet Cafe Simulator 2 for Windows and BepInEx 5 ([BepInEx releases](https://github.com/BepInEx/BepInEx/releases)).
- Close the game. Back up the existing co-op saves before updating. Move any previous mod DLL **outside** the plugins directory.
- Obtain the same mod build from [Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases) when a package is available. If you have the standalone DLL, place it in the folder shown below. For an archive containing a `BepInEx` folder, merge it into the game directory.
- The expected layout (inside `windows_content`, next to the game executable) is:

```text
windows_content/
├── Internet Cafe Simulator 2.exe
└── BepInEx/
    └── plugins/
        └── ICS2Coop/
            └── ICS2Coop.dll
```

Keep only one copy of the plugin. Start the game and check that the multiplayer menu appears.

### 2. Create a room (host)

1. From the main menu open **Сетевая игра** (Multiplayer) → **Создать комнату** (Create room).
2. Choose a save slot and character. Set your nickname, UDP port, and an optional password. Enable PvP or player collisions if desired.
3. Select **Открыть комнату** (Open room) and finish the initial world setup.
4. Give your friend your IPv4 address, port and password (if enabled), privately.

### 3. Join (guest)

1. Choose **Сетевая игра** (Multiplayer) → **Подключиться** (Connect).
2. Enter the host's IPv4 address, the same port and password.
3. Pick a character and select **Войти в кафе хоста** (Enter host's cafe). You do not need to load your own cafe.
4. Before ending a session, put down carried items and sleep together. Wait until the next day and the save operation have finished.

### Connection options

| Method | Address to enter |
| --- | --- |
| Same local network | Host's LAN IPv4 address |
| Porthole / shared virtual network | Host's IPv4 in that network |
| Two game processes on the same computer (testing) | `127.0.0.1` |

The mod does not set up Porthole or encrypt network traffic. Use a trusted network; do not expose the UDP port publicly. There is no built-in Steam matchmaking or server browser.

## Features

The following categories describe mechanisms with network logic in RC3. Some actions are host-authoritative; the guest sees their results. Implementation does not mean every scenario has been fully tested. See [testing status](#testing-status).

### Room and connection

- Multiplayer menu, room creation and direct joining without a mandatory room key.
- A host-managed world; the guest receives a temporary in-memory copy.
- Custom UDP port, optional password and network-protocol compatibility check.
- Connection, latency and player-count indicators; connection-loss warning and one automatic reconnect attempt after a timeout.
- Guest can leave; host can close the room and return the guest to the main menu with a free cursor.
- Host controls shared pause. Guest can open their own menu without stopping the world.

### Players and interaction

- Nicknames and 12 selectable characters with 3D previews, saved selection and in-game model changes.
- Visible partner, look direction, walking, crouching, punches, gestures, carried items and elevator-aware positioning.
- Nicknames are hidden when the other player is obstructed.
- Optional player collisions and friendly damage (PvP), controlled by the host.
- Individual health, hit reactions, knockout and recovery; partner and NPC interaction state.
- Shared sleep with a readiness indicator; both players must agree to advance the day.

### Cafe, money and customers

- Shared balance, purchases and customer income; host-authorized operations and request IDs for supported transactions to avoid duplicate execution.
- Cafe opening and closing, sign, garage door, lights and electrical panel.
- PC-session requests, duration, extensions, acceptance or refusal, workstation status, assignment and occupancy.
- Customer payments, payment notifications, tips, and the status/timer of customers leaving without paying.
- Customer reviews, text and ratings.
- Game orders, acceptance/cancellation, customer waiting time, handing over the correct disc and payment.
- Food orders, acceptance/cancellation, food readiness, serving and payment.

### Furniture, equipment and shopping

- Pick up, carry, throw and place items; position, rotation, held-item state and placement restored on join.
- Desks, chairs, monitors, PC cases, keyboards, mice, TVs, consoles and controllers; workstation attachment restoration.
- Catch Up arcade machines: host validates ownership of a specific instance, installed machines remain fixed, guest reconciles the list with the host, and power loss interrupts service.
- Physical shops and used goods, native purchase prompts, shared stock and assortment updates.
- Zamazor online store: cart, checkout, delivery queue, boxes and unpacking.
- Snack and drink vending machines; mining equipment purchases subject to the game's unlock conditions.
- Cafe and item IDs for matching identical objects when loading saved worlds.

### Computers, progression and staff

- Management PC power and selected window states, app downloads, game purchases and workstation pricing.
- Antivirus scanning/removal, Premium status and automatic request-acceptance purchase.
- Two progression systems: 28 skill-tree nodes and 5 upgradeable abilities found in the tested game version. Points, unlocks and levels are shared; the host validates availability and current level.
- Upgrade purchases, finish/decor choices and LED colors.
- Hiring and firing, employee occupation state and working days.
- Second cafe, extra booths, upgrades, lighting and manager.
- In-game mining, rig state, graphics cards and power.
- In-game music player state (track selection, repeat and shuffle).

### City, NPCs and animals

- Host-managed crowds: character spawning, movement, rotation, animations, health and actions.
- Movement smoothing, fallback coordinates during lag and recovery of routes to workstations.
- Cats, dogs and camel state, position/activity and animations where supported.
- Robber, stolen equipment, bomber/explosions, fires and extinguishing.
- Time of day, day progression, weather and temperature; rain display accounts for each player's shelter.
- Doors, home door after knockout, elevators, floors and elevator doors.
- Distance-based audio for selected sources such as doors, PCs, fans, air conditioners, animals and NPCs.

### Everyday life, cooking and quests

- Dirt, cleaning, cafe odor and deodorizer spray.
- Air-conditioner settings and automatic mode, fans, room temperatures.
- Kitchen doors, oven and pizza reheating, bread and toaster, coffee maker, coffee pot and cup filling.
- Home upgrades, fridge food and selected family states (spouse's work, money and mood).
- Tutorial and selected city quests, stages and quest markers.

### Minigames

| Activity | Networked behavior |
| --- | --- |
| Blackjack | Shared dealer, individual hands and choices, bets from shared balance, host-resolved outcomes; each player closes their interface independently. |
| Horse racing | Shared race, participants, time, movement and winner. Each press adds $100 from shared balance; $1,000 shared limit per horse. Host settles payout. |
| Club slot machines | Reel animation and machine occupancy; payout behavior in every scenario is not yet verified. |

All bets and payments are in-game currency only.

## Controls

| Key | Action |
| --- | --- |
| **E** | Contextual game interaction: buy, collect payment, serve food, hand over a disc or place an in-game bet. |
| **Esc** | Standard menu; host can pause both players. |
| **F8** | Co-op panel, diagnostics and leaving the room. |

The F8 panel displays role, connection, ping, cash, NPCs, elevator, orders and furniture movement. It also lets you respond to pending PC-session requests, change character, switch between 3D and basic models, save a diagnostic report or leave.

## Saves

The host has **three separate multiplayer save slots**. Start a new world, load an existing co-op world, or import a separate copy of single-player progress. For the first test, use an empty slot.

```text
%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer\
```

- World files: `coop-1.save`, `coop-2.save`, `coop-3.save`. Opening an occupied slot refreshes its `.save.bak` backup.
- To clear a slot, use Create room, choose the slot, select Delete and confirm before opening the room. The old file is retained with a `.deleted-….bak` suffix.
- To restore, close the game, move the current slot file aside and copy the desired backup under the original name, `coop-N.save`.
- Never overwrite the vanilla `save-data.save` with a co-op save.
- To roll back, both players must restore the same older DLL; if necessary, the host should restore the pre-update multiplayer save folder.

## Testing status

RC3 plugin `0.9.9.3` uses network protocol `18` according to the supplied build documentation. Some UI text still says `RC3 / 17`; use the same DLL on both computers, not that label.

### Recorded local tests

These observations come from the project's test notes, not independent tests run for this README. Two game processes ran on one computer using separate test profiles. Purchases in an intermediate build used actual **E** input with automated aiming; most other scenarios were triggered with test code calling game methods.

| Scenario | Recorded result |
| --- | --- |
| Simultaneous purchase of the last mouse | One item and one $152 debit |
| Four identical Catch Up machines | All four persisted at matching positions after reconnecting |
| Power off | Customer stopped playing; new sessions blocked until power returned |
| Sleep and restart both games | Matching day, balance and 35 saved items |
| Rejoin after further purchases | Matching 37 items, $14,736 and 125 shop stock entries |
| Simulated 19-second connection loss | Guest rejoined automatically |
| Two bets on the same horse | Forced finish produced one payout |
| Host closes room | Guest returned to main menu with visible, free cursor |

### Still being tested / known limitations

- Long sessions across two computers using Porthole, network latency and disconnects while carrying objects.
- NPC/animal movement when players are far apart.
- Manual unpacking and placement of identical arcade machines, natural horse-race finish and the home door after knockout.
- Held-item appearance, animations, camera reactions and audio at different distances.
- Unity lighting and object-unloading errors were observed; their relationship to the mod is unconfirmed.
- No Steam matchmaking, four-player rooms or competitive cafe mode. One cafe economy is shared.

## Troubleshooting

**Multiplayer menu does not appear:** verify BepInEx 5 and the DLL path. Remove duplicate copies; look in `BepInEx/LogOutput.log`.

**Guest cannot connect:** confirm matching builds, host's correct IPv4, UDP port, room status and password. If using Porthole, confirm both players are in the same virtual network. Check that the host permits the game through their firewall on the trusted network.

**Wrong version in F8:** the outdated RC3/17 label is a known display issue in this build. Both computers must use the same DLL.

**Objects or balance become inconsistent:** avoid further transactions, save a diagnostic report and both logs. Preserve the host's save backups before attempting a rollback.

## Report a bug

Use [GitHub Issues](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose). Please include:

1. Plugin version, host/guest roles, connection method and in-game day.
2. Reproduction steps, expected result and what each player saw. For purchases, record the balance before and after.
3. Before the next launch, save both `BepInEx/LogOutput.log` files. From F8 select **Save report** (Сохранить отчёт) and attach `BepInEx/ICS2Coop_RuntimeDump.txt`.
4. Remove personal information, network addresses and passwords before posting. Screenshots from both perspectives help.

## Release notes

Read the [RC3 release notes](docs/RELEASE_NOTES.md). The stable 1.0 release is planned; exact timing and final contents have not been confirmed.

## About this project

Created by the ICS2 Multiplayer project as an unofficial, AI-assisted mod. The game and its assets belong to their respective rights holders. The base game is required and is not included in the mod.

If you enjoy the project, consider starring the repository or sharing useful bug reports.
