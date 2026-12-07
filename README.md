![SNOW STATION](media/cover.jpg)

# SNOW STATION · ПОЛЯРНАЯ СТАНЦИЯ

**Одна смена. Семь суток. Ни одного выхода наружу.**

Зима 1985-го, 65-й градус северной широты. Ты заступаешь дежурным на метеостанцию, куда приезжаешь на бортовом СЗ-452 по единственной дороге через снег. Дальше — расписание сроков наблюдений, сводки на передатчик, дизель, дрова, забитые снегом двери и техника, которая ломается ровно тогда, когда нужна больше всего.

И метель, которая не прекращается.

Атмосферный хоррор от первого лица в одной локации: никакого бега по открытому миру, только станция, двор, машина и то, что стоит в снегу и ждёт, пока ты отвернёшься.

![Станция в метель](media/shot-02.jpg)

## Что внутри

- **Распорядок, а не песочница.** Восемь сроков наблюдений в сутках: пропустил — получил выговор, а не «попробуй ещё раз».
- **Станция как механизм.** Дизель, дрова, ящики, двери, багажник, передатчик. Всё ломается и всё можно починить руками.
- **Мини-игры без интерфейса-калькулятора.** Колка поленьев, вскрытие банки, отсчёт по шкале — коротко, по делу, в кадре.
- **Тишина как давление.** Метель, ветер, скрип, гул дизеля и почти никакой музыки.
- **Гость.** Он приходит не по расписанию.

## Скриншоты

| | |
|---|---|
| ![Дорога через снег](media/shot-01.jpg) | ![Двор станции](media/shot-02.jpg) |
| ![Северное сияние](media/shot-03.jpg) | ![Кто-то за окном](media/shot-04.jpg) |

## Трейлер

40 секунд, 1920×1080, 60 fps — [смотреть/скачать](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4)

## Скачать

| Файл | Размер |
|---|---|
| [SnowStationSetup.exe](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) — установщик 1.0.3, сборка 08.12.2026 | 308,1 МБ |
| [SnowStation_trailer_v13_60fps_1080p.mp4](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4) — трейлер | 117,8 МБ |

Версия **1.0.3** — про слабые ПК: при первом запуске игра сама ставит пресет по видеокарте (встройка и GTX 700/900 — низкий, GTX 10xx/16xx — средний, RTX 20xx и новее — высокий), низкий пресет стал легче (рендер 0,50, без MSAA, FSR2 и теней) и на 5060 Ti даёт 289 FPS против 127 на высоком, у PerformanceGuard появился четвёртый шаг, а `SnowStation-safe.cmd` запускает игру на OpenGL, если Vulkan не работает. [Что именно изменилось →](https://github.com/Frontaltt/Snow-Station/releases/tag/v1.0.3)

Файлы больше 100 МБ лежат в [релизах](https://github.com/Frontaltt/Snow-Station/releases), а не в дереве репозитория — ограничение GitHub на размер одного файла. Исходный код здесь не публикуется.

## Системные требования

- Windows 10/11 x64
- Видеокарта с поддержкой Vulkan или Direct3D 12; если Vulkan не работает — рядом с exe лежит `SnowStation-safe.cmd` (OpenGL, низкий пресет)
- 8 ГБ ОЗУ, ~1 ГБ на диске

## Установка

1. Скачать `SnowStationSetup.exe`.
2. Запустить, пройти мастер установки.
3. Играть.

---

## English

**One shift. Seven days. No way out.**

Winter, 1985. 65° north. You drive in on the only road through the snow, in a battered СЗ-452, and take over the watch at a weather station. From there it is observation times, radio reports, the diesel generator, firewood, doors packed shut with snow, and equipment that breaks exactly when you need it most.

And a blizzard that never stops.

A first-person atmospheric horror set in a single location: no open world to run through, just the station, the yard, the truck — and the thing standing in the snow, waiting for you to turn away.

**Included:** eight observation times per day with real consequences · the station as a machine you keep alive by hand — diesel, firewood, crates, doors, the radio · short diegetic mini-games (splitting logs, opening a can, reading a gauge) · wind, hum and almost no music · and a guest who does not follow the schedule.

Runs on older GPUs: the quality preset is picked automatically from the video card, and `SnowStation-safe.cmd` next to the exe launches the OpenGL fallback if Vulkan is unavailable.

**Download** (v1.0.3, build 08.12.2026): [installer](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) · [trailer, 40 s, 1080p60](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4)

**Requires:** Windows 10/11 x64, a Vulkan or Direct3D 12 capable GPU, 8 GB RAM, ~1 GB disk.
