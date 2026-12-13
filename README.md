<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.com/en/games/no-asteroids/)

# No Asteroids - SX-19 Onboard Terminal v1.8 & Cheat Engine Table (.CT)

SX-19 Onboard Terminal overlay for Windows, Steam Deck, and macOS (verified on Steam patch `1.0.15`, BuildID `27142596`, works on `1.0.3 - 1.0.15+`), plus an updated Cheat Engine table (`v1.7`) and a `rev: 7` starter save with `1,100,000` credits. Works in single-player and as co-op host; active toggles turn off automatically when joining someone else's lobby, and all shift options start off. All builds and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.com/en/games/no-asteroids/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/e3df6474-7865-4719-8a58-c84be12d93ea)

Download `NoAsteroids-ModMenu-RU-v1.8.zip` and `NoAsteroids-CheatTable-RU-v1.7.zip` in release `v1.8.0` under [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases) (the `rev: 7` starter save is also available in Releases).

![SX-19 Onboard Terminal for No Asteroids](docs/screenshots/cover_wide.png)

## Features (16 Options)

- **Shift & Suit**: infinite `O2` oxygen, infinite `H2O2` jetpack fuel, unlimited cargo hold, refill explosives, heavy charges, boosters, beacons, and grenades, movement and jump speed (`1x / 1.5x / 2x / 3x`), and instant return to lander.
- **Drill & Ship**: drill power and radius (`1x / 2x / 3x / 5x`), unlock all tools, ship weapon slots, and tractor beam, max suit and jetpack skills, Drones & Upgrades (all drones, solar panels, drill, ship gun, and heavy charge upgrades), **Ship Gun Battery** (fire manual ship guns without battery drain), and **Cleaner Bot & Deck** (deck repair, upgraded washer, and cleaning drone).
- **Resources & Time**: add `+100,000` or `+1,000,000` credits, push the impact countdown back by `+10` days, and freeze the day timer so finished shifts do not bring impact closer.
- **Interface**: built-in Russian and English language switch right in the SX-19 header.
- **Cheat Engine Table (`NoAsteroids_RU_v1.7.CT`)**: updated for `1.0.15` (fixed Player resolver after single-mode jetpack changes). Auto-detects the active `No Asteroids.exe` process; covers credits (`+100,000` / `+1,000,000`), infinite `O2`, unlimited cargo (`999,999`), infinite `H2O2` jetpack, `2x` speed, infinite explosive charges, ship weapon slots and tractor beam, `+10` days, and day timer freeze. Toggle entries one by one (do not use `Ctrl+A`); cargo and speed revert when unchecked.

## Screenshots

| Shift & Suit (O2 and H2O2 Jetpack) | Drill, Ship, Gun Battery & Cleaner Bot |
| :---: | :---: |
| ![SX-19 Shift and Suit tab over live 1.0.15](docs/screenshots/02_sx19_suit.png) | ![SX-19 Drill, Ship, Ship Gun Battery and Cleaner Bot tab](docs/screenshots/03_sx19_drill.png) |

| Resources & Day Timer Freeze | Cheat Engine Table v1.7 on 1.0.15 |
| :---: | :---: |
| ![SX-19 Resources tab with 1,100,000 credits and timer freeze](docs/screenshots/04_sx19_resources.png) | ![Cheat Engine Table v1.7 for No Asteroids 1.0.15](docs/screenshots/ce_1.png) |

| Starter Save (1,100,000 Credits Aboard Ship) |
| :---: |
| ![Starter save aboard the ship with 1,100,000 credits](docs/screenshots/01_gameplay_clean.png) |

## Controls

- `F1` or `F2` (macOS also `Cmd+Shift+M`, gamepad `L3 + R3`): open or close SX-19 terminal.
- `Q / E`: switch tabs (input is captured while the terminal is open so it does not roll the character).
- `Arrows / Enter`: toggle options, `Esc`: close.

## Install

- **Windows**: download `NoAsteroids-ModMenu-RU-v1.8.zip` from [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases), extract the full folder, and run `Установить_SX19.bat`. After Steam updates, run it again and the backup refreshes automatically. Run `Удалить_SX19.bat` to restore original files.
- **Steam Deck / Linux**: in Desktop Mode, unpack the archive and run `chmod +x ./install-steamdeck.sh && ./install-steamdeck.sh --install`. Uninstall: `./install-steamdeck.sh --uninstall`.
- **macOS**: unpack the archive and open `install-macos.command` (or run `sh ./install-steamdeck.sh --install`). Uninstall: `sh ./install-steamdeck.sh --uninstall`.
- **Cheat Engine (`.CT`)**: open `NoAsteroids_RU_v1.7.CT` from `NoAsteroids-CheatTable-RU-v1.7.zip` in Cheat Engine `7.5+`, start the game, and toggle scripts one by one.
- **Starter Save (`rev: 7`)**: close the game, open `%APPDATA%\No Asteroids\Local Storage` (macOS: `~/Library/Application Support/No Asteroids/Local Storage`), back up the existing `leveldb` folder, copy the new `leveldb` folder from the archive, and launch the game -> Continue.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `NoAsteroids-ModMenu-RU-v1.8.zip` | 0 / 64 | `8bb8851d29238cfe708552a3269e279ce4c4e3bc0e91a885b7c3718e22c984e7` | [Open](https://www.virustotal.com/gui/file/8bb8851d29238cfe708552a3269e279ce4c4e3bc0e91a885b7c3718e22c984e7) |
| `NoAsteroids-CheatTable-RU-v1.7.zip` | 0 / 63 | `2edf09be077be0f16e42d33a41d78a1fd683e5750b63a320d734c7fa19274261` | [Open](https://www.virustotal.com/gui/file/2edf09be077be0f16e42d33a41d78a1fd683e5750b63a320d734c7fa19274261) |
| `NoAsteroids_RU_v1.7.CT` | 0 / 61 | `33b07d2dfd7b6ee9ea88b468c151e08da953a13e3d691a73d8d6cf926597ed90` | [Open](https://www.virustotal.com/gui/file/33b07d2dfd7b6ee9ea88b468c151e08da953a13e3d691a73d8d6cf926597ed90) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases)
- [Game page with demo video and screenshots](https://neoru-droid.com/en/games/no-asteroids/)
- [Boosty (optional voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# No Asteroids - Бортовой терминал SX-19 v1.8 и таблица Cheat Engine (.CT)

Сделал бортовой терминал SX-19 для Windows, Steam Deck и macOS, плюс обновлённую таблицу Cheat Engine (`v1.7`) и стартовое сохранение на `1 100 000` кредитов. Проверено на свежем патче Steam `1.0.15` (BuildID `27142596`, подходит для `1.0.3 - 1.0.15+`). Терминал работает в одиночной игре и у хоста в кооперативе; в чужом лобби активные переключатели выключаются сами, а все сменные режимы стартуют выключенными. Все сборки и обновления открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) полностью добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.com/games/no-asteroids/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/e3df6474-7865-4719-8a58-c84be12d93ea) · [Telegram @neoru_droid](https://t.me/neoru_droid)

В `v1.8` обновил установщик под новую структуру патча `1.0.15`, добавил поддержку тяжёлых зарядов, ускорителей, новых апгрейдов зарядов и солнечных панелей, плюс две новые кнопки во вкладку «Бур и корабль»: бесконечную батарею ручных орудий корабля и открытие дрона-уборщика. В таблице Cheat Engine `v1.7` починил джетпак и ускорение 2x после изменений джетпака в `1.0.15`. Оба архива (`NoAsteroids-ModMenu-RU-v1.8.zip` и `NoAsteroids-CheatTable-RU-v1.7.zip`) лежат в релизе `v1.8.0` в [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases).

![Бортовой терминал SX-19 для No Asteroids](docs/screenshots/cover_wide.png)

## Что умеет терминал SX-19 (16 функций)

- **Смена и скафандр:** бесконечный кислород O2, топливо джетпака H2O2, безлимитный трюм, пополнение взрывчатки, тяжёлых зарядов, ускорителей, буровых, маяков и гранат, скорость бега и прыжка (`1x`, `1.5x`, `2x`, `3x`) и мгновенный возврат к челноку.
- **Бур и корабль:** мощность и радиус бура (`1x`, `2x`, `3x`, `5x`), открытие всех инструментов, слотов орудий корабля и тягового луча, максимальные навыки скафандра и джетпака, дроны, солнечные панели и все апгрейды на максимум, **батарея орудий** (стрельба с места стрелка без разряда батареи) и **дрон-уборщик и палуба** (ремонт отсеков, мойка и дрон-уборщик).
- **Ресурсы и время:** начисление `+100 000` и `+1 000 000` кредитов, откат таймера на `+10` дней до удара и заморозка счётчика дней, чтобы завершённые смены не приближали столкновение.
- **Таблица Cheat Engine (`NoAsteroids_RU_v1.7.CT`):** сама находит нужный процесс среди нескольких `No Asteroids.exe`; включает кредиты (`+100 000` и `+1 000 000`), кислород O2, безлимитный трюм (`999 999`), топливо H2O2, скорость `2x`, заряды взрывчатки, слоты орудий и тяговый луч, `+10` дней и заморозку таймера. Включай пункты по одному (не через `Ctrl+A`); при снятии галочек трюм и скорость возвращаются назад.

## Скриншоты из игры

| Смена и скафандр (O2 и джетпак H2O2) | Бур, корабль, батарея орудий и дрон-уборщик |
| :---: | :---: |
| ![Смена и скафандр поверх живой игры 1.0.15](docs/screenshots/02_sx19_suit.png) | ![Вкладка бура, батареи орудий и дрона-уборщика](docs/screenshots/03_sx19_drill.png) |

| Ресурсы и заморозка таймера дней | Таблица Cheat Engine v1.7 под 1.0.15 |
| :---: | :---: |
| ![Ресурсы: баланс 1 100 000 кредитов и заморозка дней](docs/screenshots/04_sx19_resources.png) | ![Таблица Cheat Engine v1.7 для No Asteroids 1.0.15](docs/screenshots/ce_1.png) |

| Стартовое сохранение (1 100 000 кредитов на борту) |
| :---: |
| ![Стартовое сохранение на борту корабля](docs/screenshots/01_gameplay_clean.png) |

## Управление

- `F1` или `F2` (на Mac также `Cmd+Shift+M`, на геймпаде `L3 + R3`) - открыть или закрыть терминал.
- `Q / E` - переключение вкладок (пока окно открыто, клавиши не передаются в игру и персонаж не кренится).
- `Стрелки / Enter` - выбор пунктов, `Esc` - закрыть.

## Установка и удаление

- **Windows:** скачай `NoAsteroids-ModMenu-RU-v1.8.zip` из [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases), распакуй и запусти `Установить_SX19.bat`. После обновлений игры в Steam просто запусти установку ещё раз, резервная копия обновится сама. Для возврата исходных файлов запусти `Удалить_SX19.bat`.
- **Steam Deck / Linux:** в Desktop Mode распакуй архив и выполни `chmod +x ./install-steamdeck.sh && ./install-steamdeck.sh --install`. Для удаления: `./install-steamdeck.sh --uninstall`.
- **macOS:** распакуй архив и открой `install-macos.command` (или выполни `sh ./install-steamdeck.sh --install`). Для удаления: `sh ./install-steamdeck.sh --uninstall`.
- **Cheat Engine (`.CT`):** открой `NoAsteroids_RU_v1.7.CT` из `NoAsteroids-CheatTable-RU-v1.7.zip` в Cheat Engine `7.5+`, запусти игру и включай нужные пункты по одному.
- **Стартовое сохранение (`rev: 7`):** закрой игру, открой `%APPDATA%\No Asteroids\Local Storage` (на macOS `~/Library/Application Support/No Asteroids/Local Storage`), сделай копию старой папки `leveldb`, скопируй новую `leveldb` из архива и запусти игру -> «Продолжить».

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.com/games/no-asteroids/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
