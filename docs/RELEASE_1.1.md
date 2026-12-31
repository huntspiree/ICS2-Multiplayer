# ICS2 Multiplayer 1.1 Preview

**[Download 1.1 ZIP / Скачать 1.1 ZIP](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.1/ICS2_Multiplayer_1.1.zip)** · [Release / Релиз](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.1)

Free unofficial two-player community mod by [huntspiree](https://github.com/huntspiree) and [furikDev](https://github.com/furikDev). Both players need legitimate Steam copies of Internet Cafe Simulator 2, Steam online, Windows x64, [BepInEx 5.4.23.6 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) and this same plugin build **1.1.0.4** (IC2C 19). Earlier LAB and 1.0 builds are incompatible.

[Install and play](https://github.com/huntspiree/ICS2-Multiplayer/blob/main/README.md) · [Установка и подключение](https://github.com/huntspiree/ICS2-Multiplayer/blob/main/docs/README.ru.md) · [Previous release](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0)

**Back up co-op saves and use an empty slot.** Copy the ZIP's BepInEx folder into windows_content after installing the loader. Remove older copies of ICS2Coop.dll from the plugins directory.

- Steam / 2 supports friends by numeric code and an opt-in public room list. Both require a room password. Prefer codes over overlay invitations. Manual UDP / Porthole remains available.
- Use Esc → Сетевая игра to copy the code, check status or leave. F8 remains available. Menu text is lighter and clearer.
- The host validates each shelf purchase and rolls back failed deliveries. Remote mop and thermometer grips have separate alignment.

**Test limits.** Players confirmed code entry on LAB3. This build passed compilation, archive verification, local UDP handshake, offline menu and directory logic and simulated store checks. An injected registration failure now leaves no unpaid item. The original bat sequence did not reproduce under ordinary fixture conditions. This build still needs a two-PC test of Steam, shopping and hand poses. Invitations may fail, NPCs may jitter on death and host controls can freeze after sleeping and rejoining.

### Для игроков

Бесплатный неофициальный мод на двоих. Обоим нужны лицензия Steam и одинаковая сборка. Сначала сделайте копию сетевых сохранений и выберите пустой слот. Хост копирует код через **Esc → Сетевая игра** и передаёт его вместе с паролем лично. Гость вводит их в **Подключиться → Steam / 2**. Список открывается кнопкой **Список комнат Steam**. Видимость для всех включается хостом отдельно. Вход по коду подтверждён на LAB3. Новая версия ещё требует проверки вдвоём.

### SHA-256

```text
0c97802f5fed67639908d01ce759f67b00551605ffba1ebace266ad72f3f0c3c  ICS2_Multiplayer_1.1.zip
```
