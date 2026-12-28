<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.com/en/games/no-asteroids/)

# No Asteroids - Мод-меню [EN / RU]

SX-19 Onboard Terminal has been updated to `v2.0.1` for Steam patch `1.1.3` (BuildID `27693063`). Both classic Cheat Engine tables (`v2.0`) remain unchanged and work on BuildID `27693063`. It runs on Windows and Steam Deck / Proton, starts with all shift toggles off, and works in single-player or as co-op host (active toggles switch off automatically when joining another player's lobby). All builds are free and open; support on [Boosty](https://boosty.to/cd_tixo) is completely voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.com/en/games/no-asteroids/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/e3df6474-7865-4719-8a58-c84be12d93ea)

Download `NoAsteroids-ModMenu-v2.0.1.zip`, `NoAsteroids-CheatTable-RU-v2.0.zip`, and `NoAsteroids-CheatTable-EN-v2.0.zip` in release `v2.0.1` under [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases).

![SX-19 Onboard Terminal for No Asteroids](docs/screenshots/cover_wide.png)

## What Changed in v2.0.1

- Updated SX-19 for Steam patch `1.1.3` (BuildID `27693063`): fixed window mode switching and object lookup after the game update, and fixed a crash when closing the game window.
- Cheat Engine tables (`RU` and `EN`, `v2.0`, 12 scripts each) remain unchanged and compatible with BuildID `27693063`.

## Features (16 Options)

- **Shift & Suit**: infinite `O2` oxygen, infinite `H2O2` jetpack fuel, unlimited cargo hold, refill explosives, heavy charges, boosters, beacons, and grenades, movement and jump speed (`1x / 1.5x / 2x / 3x`), and instant return to lander.
- **Drill & Ship**: drill power and radius (`1x / 2x / 3x / 5x`), unlock all tools, 6 ship weapon slots, and tractor beam, max suit and jetpack skills, drones and upgrades, ship gun battery without drain, and cleaner bot & deck repair.
- **Resources & Time**: add `+100,000` or `+1,000,000` credits, push the impact countdown back by `+10` days, and freeze the day timer.
- **Interface**: built-in `RU / EN` language switch, UI scale (`80%` to `200%`), and corner mini-HUD.
- **Cheat Engine Tables (`NoAsteroids_EN_v2.0.CT`, `NoAsteroids_RU_v2.0.CT`)**: 12 scripts covering credits (`+100k / +1M`), `O2`, cargo (`999,999`), `H2O2`, `2x` speed & jump, explosive charges, gun battery, 6 weapon slots & tractor beam, max tool upgrades, `+10` days, and day timer freeze. Toggle entries one by one (do not use `Ctrl+A`); cargo and speed revert when unchecked.

## Screenshots

| Shift & Suit (O2 and H2O2 Jetpack) | Drill & Ship (Gun Battery & Upgrades) |
| :---: | :---: |
| ![SX-19 Shift and Suit tab over live gameplay](docs/screenshots/en_01_suit_v20.png) | ![SX-19 Drill and Ship tab over live gameplay](docs/screenshots/en_02_drill_ship_v20.png) |

| Steam Deck 1280x800 Layout | Cheat Engine Table v2.0 (EN, 12 Scripts) |
| :---: | :---: |
| ![SX-19 Steam Deck 1280x800 layout](docs/screenshots/en_03_deck_v20.png) | ![Cheat Engine Table v2.0 EN over live gameplay](docs/screenshots/en_04_ct_v20.png) |

## Controls

- `F1` or `F2` (gamepad `L3 + R3`): open or close SX-19 terminal.
- `Q / E`: switch tabs (input stays captured while open).
- `Arrows / Enter`: toggle options, `Alt+1..8`: quick toggles, `Alt+0`: Panic Reset, `Esc`: close.

## Install

- **Windows**: extract `NoAsteroids-ModMenu-v2.0.1.zip` and run `Install_SX19.bat` (or `Установить_SX19.bat` for Russian prompts). The script backs up original files in `trainer_backup_orig` and leaves any unrelated `d3d12.dll` untouched. Run `Uninstall_SX19.bat` (or `Удалить_SX19.bat`) to restore.
- **Steam Deck / Linux Proton**: extract the archive, run `chmod +x ./install-steamdeck.sh && ./install-steamdeck.sh --install`, and set Steam Launch Options to `WINEDLLOVERRIDES="version=n,b" %command%`. Uninstall: `./install-steamdeck.sh --uninstall`.
- **Cheat Engine (`.CT`)**: open `NoAsteroids_EN_v2.0.CT` (or `NoAsteroids_RU_v2.0.CT`) in Cheat Engine `7.4+`, launch the game, and toggle scripts one by one.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `NoAsteroids-ModMenu-v2.0.1.zip` | 0 / 68 | `aa6e4ce84c0d06bcbf2d3731628438477da577c2d0f78d74ae956e5f3ee49364` | [Open](https://www.virustotal.com/gui/file/aa6e4ce84c0d06bcbf2d3731628438477da577c2d0f78d74ae956e5f3ee49364) |
| `version.dll` | 0 / 70 | `c10e53520658ac058e0ad7d419f6ef1db245c3c8489fc380e3a2b3f0c6fdc734` | [Open](https://www.virustotal.com/gui/file/c10e53520658ac058e0ad7d419f6ef1db245c3c8489fc380e3a2b3f0c6fdc734) |
| `NoAsteroids-CheatTable-RU-v2.0.zip` | 0 / 65 | `0afca685dd2addc6500d8243c6190bc01e1c42107a2b304b1a6ca6d7a036bc83` | [Open](https://www.virustotal.com/gui/file/0afca685dd2addc6500d8243c6190bc01e1c42107a2b304b1a6ca6d7a036bc83) |
| `NoAsteroids-CheatTable-EN-v2.0.zip` | 0 / 65 | `5670b2458931540a99f0105b58091eb39b5592872a0d0c73af1aafbbe84392ff` | [Open](https://www.virustotal.com/gui/file/5670b2458931540a99f0105b58091eb39b5592872a0d0c73af1aafbbe84392ff) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases)
- [Game page with demo video and screenshots](https://neoru-droid.com/en/games/no-asteroids/)
- [Boosty (optional voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# No Asteroids - Мод-меню [EN / RU]

Бортовой терминал SX-19 обновлён до `v2.0.1` под актуальный патч Steam (`1.1.3`, BuildID `27693063`). Обе классические таблицы Cheat Engine (`v2.0`) остались без изменений и работают на BuildID `27693063`. Выпуск работает на Windows и Steam Deck / Proton: все переключатели стартуют выключенными, а при входе в чужое кооперативное лобби отключаются сами. Все файлы бесплатны и открыты для всех; поддержка на [Boosty](https://boosty.to/cd_tixo) полностью добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.com/games/no-asteroids/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/e3df6474-7865-4719-8a58-c84be12d93ea) · [Telegram @neoru_droid](https://t.me/neoru_droid)

## Что нового в v2.0.1

- Совместимость с патчем Steam `1.1.3` (BuildID `27693063`): исправлены переключение режима окна и поиск объектов после обновления игры, устранён вылет при закрытии окна игры.
- Обе таблицы Cheat Engine (`RU` и `EN`, `v2.0`, по 12 скриптов) не пересобирались и работают на BuildID `27693063`.

![Бортовой терминал SX-19 для No Asteroids](docs/screenshots/cover_wide.png)

## Что умеет терминал SX-19 (16 функций)

- **Смена и скафандр:** бесконечный кислород O2, топливо джетпака H2O2, безлимитный трюм, пополнение взрывчатки, тяжёлых зарядов, ускорителей, маяков и гранат, скорость бега и прыжка (`1x`, `1.5x`, `2x`, `3x`) и мгновенный возврат к челноку.
- **Бур и корабль:** мощность и радиус бура (`1x`, `2x`, `3x`, `5x`), открытие всех инструментов, 6 слотов орудий корабля и тягового луча, максимальные навыки скафандра, дроны и апгрейды, батарея орудий корабля без разряда, дрон-уборщик и ремонт палубы.
- **Ресурсы и время:** начисление `+100 000` и `+1 000 000` кредитов, откат таймера на `+10` дней до удара и заморозка счётчика дней.
- **Таблица Cheat Engine (`NoAsteroids_RU_v2.0.CT`, `NoAsteroids_EN_v2.0.CT`):** 12 скриптов (кредиты `+100 000` / `+1 000 000`, O2, трюм `999 999`, H2O2, скорость `2x`, заряды взрывчатки, батарея орудий, 6 слотов орудий и тяговый луч, улучшения бура, `+10` дней и заморозка таймера). Включайте пункты по одному (не через `Ctrl+A`); трюм и скорость возвращаются назад при снятии галочек.

## Скриншоты из игры

| Смена и скафандр (O2 и джетпак H2O2) | Бур и корабль (батарея орудий и апгрейды) |
| :---: | :---: |
| ![Смена и скафандр поверх живой игры](docs/screenshots/ru_01_suit_v20.png) | ![Бур и корабль поверх живой игры](docs/screenshots/ru_02_drill_ship_v20.png) |

| Steam Deck 1280x800 (компактный масштаб) | Таблица Cheat Engine v2.0 (RU, 12 скриптов) |
| :---: | :---: |
| ![Компактный режим Steam Deck 1280x800](docs/screenshots/ru_03_deck_v20.png) | ![Таблица Cheat Engine v2.0 на русском](docs/screenshots/ru_04_ct_v20.png) |

## Управление

- `F1` или `F2` (на геймпаде `L3 + R3`) - открыть или закрыть терминал.
- `Q / E` - переключение вкладок (клавиши не уходят в игру, пока меню открыто).
- `Стрелки / Enter` - переключение пунктов, `Alt+1..8` - быстрые клавиши, `Alt+0` - сброс, `Esc` - закрыть.

## Установка и удаление

- **Windows:** распакуйте `NoAsteroids-ModMenu-v2.0.1.zip` и запустите `Установить_SX19.bat` (или `Install_SX19.bat`). Скрипт сохраняет резервную копию в `trainer_backup_orig` и не трогает сторонний `d3d12.dll`. Для отката запустите `Удалить_SX19.bat` (или `Uninstall_SX19.bat`).
- **Steam Deck / Linux Proton:** распакуйте архив, выполните `chmod +x ./install-steamdeck.sh && ./install-steamdeck.sh --install`, а в параметрах запуска Steam укажите `WINEDLLOVERRIDES="version=n,b" %command%`. Удаление: `./install-steamdeck.sh --uninstall`.
- **Cheat Engine (`.CT`):** откройте `NoAsteroids_RU_v2.0.CT` (или `NoAsteroids_EN_v2.0.CT`) в Cheat Engine `7.4+`, запустите игру и включайте пункты по одному.

## VirusTotal и SHA-256

| Файл | Результат | SHA-256 | Отчёт |
| :--- | :---: | :--- | :--- |
| `NoAsteroids-ModMenu-v2.0.1.zip` | 0 / 68 | `aa6e4ce84c0d06bcbf2d3731628438477da577c2d0f78d74ae956e5f3ee49364` | [Открыть](https://www.virustotal.com/gui/file/aa6e4ce84c0d06bcbf2d3731628438477da577c2d0f78d74ae956e5f3ee49364) |
| `version.dll` | 0 / 70 | `c10e53520658ac058e0ad7d419f6ef1db245c3c8489fc380e3a2b3f0c6fdc734` | [Открыть](https://www.virustotal.com/gui/file/c10e53520658ac058e0ad7d419f6ef1db245c3c8489fc380e3a2b3f0c6fdc734) |
| `NoAsteroids-CheatTable-RU-v2.0.zip` | 0 / 65 | `0afca685dd2addc6500d8243c6190bc01e1c42107a2b304b1a6ca6d7a036bc83` | [Открыть](https://www.virustotal.com/gui/file/0afca685dd2addc6500d8243c6190bc01e1c42107a2b304b1a6ca6d7a036bc83) |
| `NoAsteroids-CheatTable-EN-v2.0.zip` | 0 / 65 | `5670b2458931540a99f0105b58091eb39b5592872a0d0c73af1aafbbe84392ff` | [Открыть](https://www.virustotal.com/gui/file/5670b2458931540a99f0105b58091eb39b5592872a0d0c73af1aafbbe84392ff) |

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/no-asteroids-mod-ru/releases)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.com/games/no-asteroids/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
