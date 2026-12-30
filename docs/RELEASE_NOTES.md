# ICS2 Multiplayer 1.0 · Public Preview

[**Скачать ICS2_Multiplayer_1.0.zip**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip) · [Русское руководство](README.ru.md) · [English guide](../README.md) · [Boosty](../BOOSTY.md)

**Два игрока · Windows / Steam · BepInEx 5 · Плагин 1.0.0 · Протокол 19**

Один игрок открывает кафе, второй подключается к нему. Вы делите кассу, обслуживаете клиентов и обустраиваете зал вместе. Сетевой мир сохраняется у хоста.

## Что изменилось с RC3

- Хост проверяет попадания битой и передаёт гостю позу упавшего NPC. Повторный контакт за один замах не наносит второй удар той же цели.
- После резкой смены высоты клиент сбрасывает старый маршрут. Пауза хоста останавливает воспроизведение движения.
- При переноске игра отслеживает конкретный предмет. Пока его несут, модель и коллайдеры этого экземпляра скрыты в мире.
- Хост управляет движением курьера и моментом доставки. В лобби обновлены оформление и подпись версии в F8.

## Первый запуск

1. Оба игрока устанавливают 1.0. Старые версии, включая RC4, несовместимы. Закройте игру и сделайте копии папки `ICS2Multiplayer` и прежней DLL за пределами BepInEx.
2. Установите BepInEx 5. Скопируйте папку `BepInEx` из ZIP в `windows_content` рядом с EXE игры. Оставьте одну копию `BepInEx/plugins/ICS2Coop/ICS2Coop.dll`. Папка `Source` нужна только для сборки.
3. Хост выбирает «Сетевая игра» → «Создать комнату», пустой слот, пароль и «Открыть комнату». Гость выбирает «Подключиться» и вводит IPv4 хоста, порт UDP (по умолчанию 27880) и пароль. Используйте доверенную сеть. Трафик не шифруется.
4. Перед выходом положите предметы и сохранитесь совместным сном. Разрыв связи не сохраняет мир.

## Известные проблемы

После сна и повторного входа управление хоста может заблокироваться. Команда гостя для лифта требует проверки. После переподключения может измениться сетевой номер переносимого стула. В Unity наблюдались ошибки освещения и выгрузки сцены.

Два экземпляра RC4 проверялись на одном ПК. В 1.0 сохранена игровая логика RC4. Релизную сборку проверили компиляцией и сверкой файлов без повторного запуска. Сессию двух игроков через Porthole пока не проверяли. Подробности в `TESTS_RU.txt` и `PORTHOLE_RU.txt` внутри ZIP.

## English

[**Download the 1.0 ZIP**](https://github.com/huntspiree/ICS2-Multiplayer/releases/download/v1.0/ICS2_Multiplayer_1.0.zip) · [Release page](https://github.com/huntspiree/ICS2-Multiplayer/releases/tag/v1.0) · [Support on Boosty](../BOOSTY.md)

Both players need **1.0.0**. Back up your co-op saves and old DLL, then merge the archive’s `BepInEx` folder into `windows_content`. Keep one copy of the plugin. Start in an empty slot on a trusted network. The host saves the shared world.

Since RC3, this release improves bat hit detection, NPC falls, movement, item handling, courier timing and the lobby. Host controls may lock after sleep and rejoining. Guest elevator commands remain unconfirmed. RC4 gameplay was tested locally. The 1.0 build was compiled and checked without another playthrough. Two-player Porthole testing is pending.

[Report a bug / Сообщить об ошибке](https://github.com/huntspiree/ICS2-Multiplayer/issues/new/choose) · [@huntspiree](https://github.com/huntspiree) · [@furikDev](https://github.com/furikDev)

SHA-256 · `ICS2_Multiplayer_1.0.zip`

`8255de67de2b0e3435aea087f90ebe2b28467008dae71d1a3cd6238c1c7a211a`
