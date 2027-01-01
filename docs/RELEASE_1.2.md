**Both players must update to 1.2. Versions 1.1 and 1.2 cannot connect to each other.**

Download **ICS2_Multiplayer_1.2.zip** under Assets. Close the game and back up your co-op saves. With [BepInEx 5.4.23.6 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6) installed, merge the ZIP’s `BepInEx` folder into `windows_content`. Keep only one copy of `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`.

### What's new
- Steam is now the default. Browse public rooms or join by code in the same menu. Removed the broken Steam Overlay invite option. Manual UDP is still available.
- Added checks for guest disconnects, rejoining, room visibility and AFK status. The menu handles version mismatches, full rooms and timeouts.
- Guests now see saboteurs fall. Sudden turns are filtered, and access to a closed café is checked. Fixed police target selection during guest searches and checked animation parameters. Limited when the other player's elevator interaction icon appears.
- Added diagnostics for monitor freezes. We couldn't reproduce the freeze.
- Choose from nine distinct character models. Updated windups, strikes, the middle-finger gesture and hit reactions. Damage is unchanged.
- Early work on object ownership, café IDs and separate finances for 2.0. Players still share one till. Save files are unchanged.

**Testing** — 21 offline tests passed. A live two-player Steam session still needs testing.

---

**Обоим игрокам нужно обновиться до 1.2. Версии 1.1 и 1.2 несовместимы.**

Скачайте **ICS2_Multiplayer_1.2.zip** в разделе Assets. Закройте игру и сделайте резервную копию сетевых сохранений. Если уже установлен BepInEx 5.4.23.6 x64, скопируйте папку `BepInEx` из архива в `windows_content` с заменой файлов. Оставьте одну копию `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`.

### Сеть и интерфейс
- Steam теперь выбран по умолчанию. Список публичных комнат и вход по коду доступны в одном меню. Убрали неработающее приглашение через Steam Overlay. Подключение по UDP осталось.
- Добавили проверки выхода гостя, повторного входа, видимости комнаты и статуса AFK. Игра обрабатывает несовпадение версий, заполненные комнаты и тайм-ауты.

### Синхронизация
- Гость теперь видит падение диверсанта. Добавили фильтр резких поворотов диверсантов и проверку доступа в закрытое кафе.
- Исправили выбор цели полицейским при обыске гостя и сверили параметры анимации.
- Ограничили показ значка взаимодействия с лифтом для второго игрока.
- Добавили диагностику зависания мониторов. Само зависание пока не удалось воспроизвести.

### Внешний вид
- Убрали дубликаты скинов. Теперь на выбор девять разных моделей.
- Переработали замах, удар, жест со средним пальцем и реакцию на попадание. Урон остался прежним.

### Подготовка к 2.0
Начали работу над владельцами объектов, ID кафе и раздельной экономикой. В версии 1.2 касса по-прежнему общая, сохранения не изменились.

**Тестирование** — пройден 21 офлайн-тест. Совместную игру через Steam ещё предстоит проверить на двух компьютерах.