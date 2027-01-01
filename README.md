<p align="center">
  <img src=".github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <strong>English</strong> · <a href="docs/README.ru.md">Русский</a> · <a href="docs/README.tr.md">Türkçe</a> · <a href="docs/README.de.md">Deutsch</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.pt-BR.md">Português (BR)</a> · <a href="docs/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · Unofficial two-player co-op mod<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1"><strong>1.1 Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.1/ICS2_Multiplayer_1.1.zip"><img width="31%" src=".github/assets/download-en.svg" alt="Download ICS2_Multiplayer_1.1.zip"></a>
  <a href="#quick-start"><img width="31%" src=".github/assets/play-en.svg" alt="How to play"></a>
  <a href="BOOSTY.md"><img width="31%" src=".github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#controls">Controls</a> · <a href="#saves">Saves</a> · <a href="https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md">Report a bug</a> · <a href="docs/RELEASE_1.1.md">Release notes</a>
</p>

> [!IMPORTANT]
> Close the game and back up `%USERPROFILE%\AppData\LocalLow\Cheesecake Dev\Internet Cafe Simulator 2\ICS2Multiplayer` if present. Start with an empty co-op slot. The host may lose control after sleep and rejoining.

A free, unofficial two-player community mod by **huntspiree** and **furikDev**. Each player needs a legitimate Steam copy of Internet Cafe Simulator 2 on Windows x64, Steam online and the same plugin **1.1.0.4** (IC2C 19). Earlier LAB and 1.0 builds are incompatible. The menu is in Russian. Game files and the loader are sold or distributed separately.

## Quick start

1. Install the game through Steam on both PCs, launch once and exit. Browse local files and open `windows_content`, beside `Internet Cafe Simulator 2.exe`.
2. For a clean install, extract [BepInEx 5.4.23.6 for Windows x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) there. Launch from Steam to the main menu and exit.
3. Move older plugin copies outside `BepInEx/plugins`. Merge the ZIP’s `BepInEx` folder into `windows_content`. Keep exactly one `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. The included source is optional.
4. Launch from Steam and open **Сетевая игра** (Multiplayer). Switch transport until **Steam / 2** appears, then enter the password. Switching clears the field.

### Join by code

**Host.** Add each other as Steam friends. Choose **Создать комнату**, a name, an empty slot and a unique room password. Leave **Друзья** (friends) selected. Press **Открыть комнату**. Once loaded, use **Esc → Сетевая игра → Копировать код комнаты**. Share the numeric code and password privately, then resume.

**Guest.** From the main menu choose **Сетевая игра → Подключиться → Steam / 2**. Enter the code and password and click **Войти в кафе хоста**. Overlay invites may fail. Ask for the new code if the room was recreated.

### Find a public room

The host can switch **Друзья** to **Публичная** before opening the room. Choose a public title without personal details or passwords. The guest opens **Список комнат Steam**, refreshes with **Обновить**, enters the password and selects **Войти**. Up to 50 matching rooms appear. Steam usually omits full rooms. The mod checks the password after Steam lobby entry, before world access. A failed handshake may require reopening the room. Play with trusted people.

### Manual UDP / Porthole

Both players switch to UDP and use a trusted LAN or join the same Porthole network separately. Enter the host’s IPv4 on that network, matching UDP port (default 27880) and password if set. UDP traffic is unencrypted. Both players still need Steam online and a license.

**In game.** Use Esc → Сетевая игра for room controls or F8 as a shortcut. Only the host pauses the shared world. Put down items, sleep together and wait for the next day before leaving. Disconnecting does not save the café.

## Features

One of you can keep the café running while the other heads into town for a graphics card. When the order arrives, unpack it together and put the new PC to work. Every sale adds to your shared balance, and every purchase comes out of it.

| In the café | Around town |
| --- | --- |
| Build PCs, set prices and handle session requests. | Shop for hardware, order online and collect deliveries. |
| Serve food, collect payments and keep the power on. | Follow quests, play minigames and head home to save. |
| Hire staff, change the décor and expand the business. | Explore together with a choice of 12 characters. |

<details>
<summary><strong>Full feature list</strong> · 8 categories, from rooms to minigames</summary>

The host manages the shared world. Some actions run on the host’s PC and the guest sees their results. See [testing status](#testing-status) for the limits of the preview.

### Room and connection

- Steam rooms require a password. Hosts choose friends-only or public access.
- The host runs the world. The guest receives a temporary copy in memory.
- Custom UDP port, optional password and network-protocol compatibility check.
- The panel shows connection status, latency and player count. The guest gets one automatic reconnect attempt after a timeout.
- Guests can leave at any time. Closing a room returns the guest to the main menu and releases the cursor.
- Host controls shared pause. Guest can open their own menu without stopping the world.

### Players and interaction

- Nicknames and 12 selectable characters with 3D previews, saved selection and in-game model changes.
- Visible partner, look direction, walking, crouching, punches, gestures, carried items and elevator-aware positioning.
- Nicknames are hidden when the other player is obstructed.
- Optional player collisions and friendly damage (PvP), controlled by the host.
- Each character has individual health, hit reactions, knockout and recovery. Players can interact with each other and NPCs.
- A readiness indicator shows when both players agree to sleep and advance the day.

### Cafe, money and customers

- Both players share a balance. The host authorizes supported transactions and uses request IDs to avoid duplicate charges.
- Cafe opening and closing, sign, garage door, lights and electrical panel.
- PC-session requests, duration, extensions, acceptance or refusal, workstation status, assignment and occupancy.
- Customer payments, payment notifications, tips, and the status/timer of customers leaving without paying.
- Customer reviews, text and ratings.
- Game orders, acceptance/cancellation, customer waiting time, handing over the correct disc and payment.
- Food orders, acceptance/cancellation, food readiness, serving and payment.

### Furniture, equipment and shopping

- Pick up, carry, throw and place items. Joining restores positions, rotations and held items.
- Restore desks, chairs, monitors, PC cases, keyboards, mice, TVs, consoles, controllers and workstation connections.
- Catch Up arcade machines: host validates ownership of a specific instance, installed machines remain fixed, guest reconciles the list with the host, and power loss interrupts service.
- Physical shops and used goods, native purchase prompts, shared stock and assortment updates.
- Zamazor online store: cart, checkout, delivery queue, boxes and unpacking.
- Buy snack and drink vending machines. In-game mining equipment follows the usual unlock requirements.
- Cafe and item IDs for matching identical objects when loading saved worlds.

### Computers, progression and staff

- Management PC power and selected window states, app downloads, game purchases and workstation pricing.
- Antivirus scanning/removal, Premium status and automatic request-acceptance purchase.
- Two progression systems: 28 skill-tree nodes and 5 upgradeable abilities found in the tested game version. Points, unlocks and levels are shared · the host validates availability and current level.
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
- Time and weather are shared. Rain effects depend on whether each player is under cover.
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
| Blackjack | Shared dealer, individual hands and choices, bets from shared balance, host-resolved outcomes. Each player closes their interface independently. |
| Horse racing | Shared race, participants, time, movement and winner. Each press adds $100 from shared balance · $1,000 shared limit per horse. Host settles payout. |
| Club slot machines | Reel animation and machine occupancy. Some payout scenarios still need testing. |

All bets and payments are in-game currency only.

</details>

## Controls

| Key | Action |
| --- | --- |
| <kbd>E</kbd> | Contextual game interaction: buy, collect payment, serve food, hand over a disc or place an in-game bet. |
| <kbd>Esc</kbd> | Standard menu. The host can pause both players. |
| <kbd>F8</kbd> | Co-op panel, diagnostics and leaving the room. |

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
- To roll back, both players must restore the same older DLL. If necessary, the host should restore the pre-update multiplayer save folder.

## Testing status

Players confirmed Steam code entry in LAB3. Local 1.1 checks cover compilation, menu handlers, room filters, code forwarding, UDP loopback and simulated shelf purchases. A failed item registration now rolls back. The reported sequence of free items after buying a bat did not reproduce under ordinary fixture conditions.

This build still needs a two-PC playthrough for Steam discovery and joining, shopping, mop and thermometer poses, pickup, placement, throwing, handoff and reconnecting. NPCs may jitter on death. See CHANGELOG.md inside the ZIP for the test plan.

[Report a bug](https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md) · [GitHub Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases)

## Developers

[@huntspiree](https://github.com/huntspiree) and [@furikDev](https://github.com/furikDev) · [Contributors](CONTRIBUTORS.md) · [Support the project on Boosty](BOOSTY.md)

ICS2 Multiplayer is an unofficial, AI-assisted community mod for Internet Cafe Simulator 2. The base game is required and sold separately. The game and its assets belong to their respective owners.

[v1.1](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1) · [1.1 Preview](docs/RELEASE_1.1.md) · [v1.0](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)
