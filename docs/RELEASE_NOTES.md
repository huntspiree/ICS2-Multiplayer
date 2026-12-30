# ICS2 Multiplayer 1.0 RC3 — pre-release / предварительная версия

**Plugin:** `0.9.9.3` · **Network protocol:** `18` (documented) · **Status:** release candidate, testing.

> These are notes for the supplied RC3 build, not a claim that a downloadable release is already published. Stable 1.0 has no announced date. Check [Releases](https://github.com/huntspiree/ICS2-Multiplayer/releases) for available builds.

## English

The RC3 candidate implements two-player cooperative play with a host-managed world and shared economy. Network logic covers:

- Direct IPv4/UDP connection, optional room password, player models, joint sleep, configurable friendly damage and collisions.
- Shared balance, PC sessions, payments, reviews, food/game orders, shops, deliveries and furniture.
- Management software, skill progression, hiring/staff, second cafe and in-game mining.
- NPCs, animals, world time and weather, elevators, cooking, cleaning, home and selected quests.
- Selected minigames, three co-op save slots and F8 diagnostics.

This is a feature overview, not a change-by-change comparison to an earlier release. [Full feature list, installation and recorded tests](../README.md).

**Testing notes:** local two-process test records include a single debit for simultaneous last-item purchase, matching furniture after rejoin and restart, power interruption handling, a reconnect after simulated loss and single payout for a forced race finish. Some scenarios used test code. Remote long sessions, object handling on disconnect, natural race finish and visual/audio synchronization are still being tested.

**Install:** BepInEx 5 on both computers. Place one `ICS2Coop.dll` in `windows_content/BepInEx/plugins/ICS2Coop/`; close the game and back up co-op saves before upgrading. Use the same build on both PCs. Default port: `27880/UDP`. Current UI: Russian. The F8 RC3/17 label is outdated.

**Build verification:** SHA-256 of the two identical DLLs provided for this documentation:

```text
895ddb764de6987bf6a93c31c28841273ab0e5539f90bb21bac8521a56a62daa
```

This hash describes the supplied RC3 DLL only. A different release package or later build may have a different hash.

## Русский

RC3 — кандидат в релиз для совместной игры вдвоём с общим миром и экономикой. В сборке реализована сетевая логика подключения, моделей игроков, совместного сна, кассы, посетителей, заказов, покупок, мебели, компьютеров, развития, персонала, NPC, животных, погоды, лифта, быта и отдельных мини-игр. Есть три сетевых слота и панель F8.

Это обзор функций текущей сборки, а не полный список изменений относительно предыдущей версии. [Полное описание и установка](README.ru.md).

**Тесты:** по заметкам проекта при локальном запуске двух процессов проверены некоторые покупки, совпадение мебели при повторном входе, сон и перезапуск, отключение света, имитация обрыва связи и принудительный финиш скачек. Часть сценариев запускалась тестовым кодом. Длительные сессии через Porthole и отдельные механики ещё проверяются.

**Установка:** BepInEx 5 на обоих ПК, одна DLL по пути `windows_content/BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Перед обновлением закройте игру и сделайте резервную копию сетевых сохранений. Используйте одинаковую сборку, порт по умолчанию `27880/UDP`. Подпись RC3/17 в F8 устарела.

[Сообщить об ошибке / Report a bug](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose).
