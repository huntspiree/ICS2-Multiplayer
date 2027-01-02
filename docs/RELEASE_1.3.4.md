## ICS2 Multiplayer 1.3.4 — Public Preview

Free, unofficial co-op for Internet Cafe Simulator 2. Run one café with up to four players (one host and three guests). Everyone needs Windows x64, their own Steam copy, BepInEx 5.4.23.6 x64 and **plugin 1.3.4.0 (IC2C 25)**.

### What's new / Что нового

- **One team, one till.** Share progress and purchases across the group. The host keeps the world save.
- **Returning to the café.** Fixed restoration of lights, completed quests and office upgrade levels.
- **Equipment sales.** The host validates sales of old hardware held in hand to prevent duplicate payouts.
- **Mining and cash.** Share BTC and mining progress, install GPUs and trade at the host’s rate. Collect money from both registers and the tip box.

**По-русски** · До четырёх игроков могут вести одно кафе с общей кассой. При загрузке восстанавливаются свет, завершённые задания и уровни кабинетов. Хост проверяет продажу техники из рук и задаёт курс обмена BTC. Синхронизированы майнинг, установка видеокарт, сбор денег из обеих касс и чаевых.

### Installation / Установка

1. Close the game on every PC. Back up the host’s multiplayer saves and the previous DLL.
2. Install [BepInEx 5.4.23.6 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) in `windows_content` beside the game EXE. Launch once and exit.
3. Download **ICS2_Multiplayer_1.3.4.zip** under Assets. Merge its `BepInEx` folder into `windows_content`. Keep just one `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`.
4. Launch through Steam. Open **Сетевая игра** and start with an empty slot. Share the room code and password privately or browse public rooms.

**Обновиться нужно всем.** Закройте игру, сохраните копию сетевых миров хоста и старой DLL. Распакуйте архив мода в `windows_content` с объединением папок. Для первой проверки выберите пустой слот.

### Known limitations / Известные ограничения

Offline checks were reported by the developers. A four-PC Steam session is still unconfirmed. Selling directly from the backpack is outside the new sale checks. There is no host migration. Use manual UDP only on trusted networks.

Игра вчетвером через Steam ещё требует проверки. Новая защита от повторной выплаты действует только при продаже из рук. При выходе хоста мир остаётся у него.

[English guide](https://github.com/huntspiree/ICS2-Multiplayer/blob/main/README.md) · [Русское руководство](https://github.com/huntspiree/ICS2-Multiplayer/blob/main/docs/README.ru.md) · [All releases](https://github.com/huntspiree/ICS2-Multiplayer/releases) · [Report a bug](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose)

Developed by @huntspiree and @furikDev. The game and loader are distributed separately.

**Download** · ICS2_Multiplayer_1.3.4.zip (192,965 bytes)<br>
**SHA-256** · `fed4a63c3df865b51f640618f98170c9df9acd752f21d49eef271b846946ac65`
