<p align="center">
  <img src=".github/assets/cafe.webp" width="100%" alt="ICS2 Multiplayer — Internet Cafe Simulator 2">
</p>

<p align="center">
  <strong>English</strong> · <a href="docs/README.ru.md">Русский</a> · <a href="docs/README.tr.md">Türkçe</a> · <a href="docs/README.de.md">Deutsch</a> · <a href="docs/README.es.md">Español</a> · <a href="docs/README.pt-BR.md">Português (BR)</a> · <a href="docs/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Internet Cafe Simulator 2</strong> · Unofficial two-player co-op mod<br>
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0"><strong>1.0 Public Preview</strong></a> · Windows / Steam · <a href="https://github.com/BepInEx/BepInEx/releases">BepInEx 5</a>
</p>

<p align="center">
  <a href="https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip"><img width="31%" src=".github/assets/download-en.svg" alt="Download ICS2_Multiplayer_1.0.zip"></a>
  <a href="#quick-start"><img width="31%" src=".github/assets/play-en.svg" alt="How to play"></a>
  <a href="BOOSTY.md"><img width="31%" src=".github/assets/boosty.svg" alt="Boosty"></a>
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#controls">Controls</a> · <a href="#saves">Saves</a> · <a href="#troubleshooting">Troubleshooting</a> · <a href="docs/RELEASE_NOTES.md#english">Release notes</a>
</p>

> [!IMPORTANT]
> **Start in an empty co-op slot.** In this preview, the host may lose control after sleeping and rejoining. [Back up your saves](#saves) before updating. The in-game co-op menu is in Russian.

## Quick start

### Install on both PCs

1. Install **Internet Cafe Simulator 2** for Windows from Steam and [BepInEx 5](https://github.com/BepInEx/BepInEx/releases). Close the game and move any old copy of `ICS2Coop.dll` outside the plugins folder.
2. Both players should download [**ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip) from the [v1.0 release](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0). Earlier builds, including RC4, cannot join a 1.0 room.
3. Copy the archive’s **BepInEx** folder into `windows_content`, next to `Internet Cafe Simulator 2.exe`. Merge the folders. You can skip `Source`.

Check that you have **one** plugin at this path, then launch the game.

```text
windows_content/BepInEx/plugins/ICS2Coop/ICS2Coop.dll
```

### Open the café

On both PCs, select **Сетевая игра** (Multiplayer) in the main menu.

| Host · Player 1 | Guest · Player 2 |
| --- | --- |
| Choose **Создать комнату** (Create room). Pick a character, nickname and empty slot. | Choose **Подключиться** (Connect). Leave your own café unloaded. |
| Set a password and port. Choose whether players can collide or damage each other. | Enter the host’s IPv4 address, UDP port and password. Choose your character. |
| Click **Открыть комнату** (Open room) and finish setting up the world. | Once the room is open, click **Войти в кафе хоста** (Enter host’s café). |

**Connection** · Use the host’s address on your shared LAN or Porthole network. The default port is `27880/UDP`. Traffic is unencrypted. Keep the port private and play on a trusted network.

**Before leaving** · Put down carried items, sleep together and wait for the next day. Disconnecting does not save the café.

<details>
<summary>Which address should we use? Can we join through Steam?</summary>

Use the host’s LAN IPv4 when you share a local network. For Porthole, connect both PCs to the same virtual network first, then use the host’s IPv4 in that network. Share connection details privately. The address `127.0.0.1` only works for two instances on a single PC.

There is no Steam matchmaking or server browser. The mod does not configure Porthole for you.

</details>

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

- Multiplayer menu, room creation and direct joining without a mandatory room key.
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

**v1.0 Public Preview** · Plugin `1.0.0` · Protocol `19` · [Release notes](docs/RELEASE_NOTES.md#english) · [RC3 archive](docs/RC3.md)

The team tested RC4 gameplay with two game instances on one PC. The 1.0 package was compiled and checked without a new playthrough. Testing on two PCs over Porthole is still pending.

- **After sleeping and rejoining**, the host may lose control. Keep a backup from before the session.
- **Elevators and carried items** need more testing. An elevator may ignore a guest’s command, and a carried chair’s network ID can change after rejoining.

<details>
<summary>Earlier test results and remaining checks</summary>

### Earlier local tests (pre-release builds)

Two game processes ran on one computer using separate test profiles. Purchases in an intermediate build used actual **E** input with automated aiming. Most other scenarios were triggered with test code calling game methods.

| Scenario | Recorded result |
| --- | --- |
| Simultaneous purchase of the last mouse | One item and one $152 debit |
| Four identical Catch Up machines | All four persisted at matching positions after reconnecting |
| Power off | Customer stopped playing. New sessions blocked until power returned |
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
- Unity lighting and object-unloading errors were observed. Their relationship to the mod is unconfirmed.
- No Steam matchmaking, four-player rooms or competitive cafe mode. One cafe economy is shared.

</details>

## Troubleshooting

<details>
<summary><strong>There’s no multiplayer menu</strong></summary>

Check that BepInEx 5 is installed beside the game executable. Verify the path in [Quick start](#quick-start), remove duplicate copies of `ICS2Coop.dll` and check `BepInEx/LogOutput.log` after launch.

</details>

<details>
<summary><strong>The guest cannot join, or the versions differ</strong></summary>

1. Install the same [1.0 ZIP](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip) on both PCs, keeping only one copy of the plugin on each.
2. Confirm that the host opened the room. Check the host’s IPv4 on the shared network, the UDP port and the password.
3. For Porthole, make sure both players joined the same network. Check that the host’s firewall permits the game on the trusted network.

</details>

<details>
<summary><strong>Money or items are out of sync</strong></summary>

Pause purchases. After a timeout, wait for the automatic reconnect attempt. Compare both balances and check for an existing order before buying again. Keep the host’s backups and capture both players’ logs before restarting.

</details>

## Report a bug

[**Open a bug report**](https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=bug_report.md) · [Suggest a feature](https://github.com/huntspiree/ICS2-Multiplayer/issues/new?template=feature_request.md) · [Two-PC test checklist](docs/README.ru.md#ручной-чек-лист-совместного-теста) (RU)

1. Include the plugin version, connection method, game day, steps and what the host and guest each saw. For a purchase, include the balance before and after.
2. Before restarting, save both players’ `BepInEx/LogOutput.log`. Use <kbd>F8</kbd> → **Сохранить отчёт** (Save report) to generate `BepInEx/ICS2Coop_RuntimeDump.txt`.
3. Remove passwords, IP addresses and personal details from logs and screenshots before sharing.

## Developers

[@huntspiree](https://github.com/huntspiree) and [@furikDev](https://github.com/furikDev) · [Contributors](CONTRIBUTORS.md) · [Support the project on Boosty](BOOSTY.md)

ICS2 Multiplayer is an unofficial, AI-assisted community mod for Internet Cafe Simulator 2. The base game is required and sold separately. The game and its assets belong to their respective owners.
