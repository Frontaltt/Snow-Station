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
- **Живой снег.** Глубина снега считается по всей карте: следы, тропа и расчищенное крыльцо постепенно заплывают обратно. В штиль след держится почти сутки, в метель — пару игровых часов. Двор, где ходили, заметён куда слабее целины, и по целине ты реально идёшь медленнее и проваливаешься.
- **Мини-игры без интерфейса-калькулятора.** Колка поленьев, вскрытие банки, отсчёт по шкале, карточный «Караван» на столе у окна — коротко, по делу, в кадре.
- **Тишина как давление.** Метель, ветер, скрип, гул дизеля и почти никакой музыки.
- **Гость.** Он приходит не по расписанию.

## Что нового в 1.3.1

- **Полярное сияние 2.0** — три слоя занавеса, поперечные лучи, градиент от зелёного к фиолетовому, честное перекрытие облаками.
- **«Ультима» доведена до предела** — SSAO в полном разрешении, свечение в семь уровней, мягкие солнечные тени, тени у входного фонаря и лампы крыльца.
- **Снег вплотную** — третья выборка нормали на высокой частоте: крупа и наледь читаются под ногами.
- **Исправления** — пресет графики в паузе больше не зацикливается на четырёх, пар изо рта не прилипает к стене.

## Что было в 1.3

- **Заметание стало живым.** Снег возвращается не «по ночам скриптом», а постоянно: каждая вытоптанная клетка заплывает со своей скоростью, зависящей от ветра и метели. Метель добавляет общий слой поверх всего, потом он медленно оседает.
- **Гость засыпает выход.** Уходил ночью, вы ему не ответили — утром дверь под сугробом. Сугроб настоящий, до 98 % заноса: иногда пробиваетесь руками, иногда нужна лопата.
- **Сугроб — процедурная модель.** Гребень вдоль стены, подветренный склон, бугры и снежные языки. Растёт десятью ступенями, красится тем же снежным материалом, что земля.
- **Лопата возвращает глубину.** Расчистили — под наносом снова нормальный снег, а не яма до земли.
- **Карта снега живёт в сейве.** Глубина пишется в слот и восстанавливается: вернулись в игру — двор, тропа и сугробы на месте.
- **Пресет «Ультима»** — MSAA 4x, тени 8192 при дальности 175 м, объёмный туман, SSIL, SSR и SDFGI разом. Плюс честные переключатели SDFGI и SSR, которые раньше были декоративными галочками.
- **Кадр перестал жечь видеокарту.** Убраны точечные тени у лампочек (каждая — шесть проходов по сцене), статика сшита в чанки, дальние объекты отсекаются по дальности, шейдер снега считает мелкую структуру только вблизи. Замер на RTX 5060 Ti / Ryzen 5 7500F: 199 fps на «высоком», 142 fps на «ультиме».
- **Мелочи:** кадровый лимит 72 в настройках, отмена захвата кнопки геймпада, сторож производительности больше не перезаписывает ваши настройки, светлая полоса снега у дома убрана.

[Что именно изменилось →](https://github.com/Frontaltt/Snow-Station/releases/tag/v1.3.1)

## Скриншоты

| | |
|---|---|
| ![Дорога через снег](media/shot-01.jpg) | ![Двор станции](media/shot-02.jpg) |
| ![Северное сияние](media/shot-03.jpg) | ![Кто-то за окном](media/shot-04.jpg) |

## Трейлер

40 секунд, 1920×1080, 60 fps — [смотреть/скачать](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4)

## Скачать

| Файл | Что это |
|---|---|
| [SnowStationSetup.exe](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) — установщик **1.3.1**, сборка 19.12.2026 | 308,2 МБ |
| [SnowStation-linux-x86_64.tar.gz](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation-linux-x86_64.tar.gz) — сборка для Linux x86_64 | 308,2 МБ |
| [SnowStation_trailer_v13_60fps_1080p.mp4](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4) — трейлер | 117,8 МБ |

Файлы больше 100 МБ лежат в [релизах](https://github.com/Frontaltt/Snow-Station/releases), а не в дереве репозитория — ограничение GitHub на размер одного файла. Исходный код здесь не публикуется.

## Системные требования

- Windows 10/11 x64 или Linux x86_64
- Видеокарта с поддержкой Vulkan или Direct3D 12; если Vulkan не работает — рядом с exe лежит `SnowStation-safe.cmd` (OpenGL, низкий пресет)
- 8 ГБ ОЗУ, ~1 ГБ на диске
- Геймпад не обязателен, но поддерживается: раскладка, навигация по меню, вибрация

## Установка

1. Скачать `SnowStationSetup.exe` (Linux — распаковать архив и запустить `SnowStation.sh`).
2. Запустить, пройти мастер установки.
3. Играть.

---

## English

**One shift. Seven days. No way out.**

Winter, 1985. 65° north. You drive in on the only road through the snow, in a battered СЗ-452, and take over the watch at a weather station. From there it is observation times, radio reports, the diesel generator, firewood, doors packed shut with snow, and equipment that breaks exactly when you need it most.

And a blizzard that never stops.

A first-person atmospheric horror set in a single location: no open world to run through, just the station, the yard, the truck — and the thing standing in the snow, waiting for you to turn away.

**Included:** eight observation times per day with real consequences · the station as a machine you keep alive by hand — diesel, firewood, crates, doors, the radio · short diegetic mini-games (splitting logs, opening a can, reading a gauge, a card game on the windowsill) · wind, hum and almost no music · and a guest who does not follow the schedule.

**New in 1.3.1:** a rebuilt aurora (three curtain layers with rays), Ultima pushed to the limit (full-res SSAO, seven glow levels, sun angular-diameter shadows, lamp shadows), near-field snow normals, plus fixes for the pause-menu preset cycle and breath vapour.

**New in 1.3:** snow that fills itself back in — every footprint and cleared path drifts over at a speed set by the wind, faster in a blizzard; the guest buries your door overnight with a real procedural drift you have to dig out; snow depth now persists in your save; a fourth "Ultima" graphics preset with SDFGI, SSIL, SSR, volumetric fog and 8192 shadows; and a large performance pass (199 fps on the high preset, 142 on Ultima on an RTX 5060 Ti).

Runs on older GPUs: the quality preset is picked automatically from the video card, and `SnowStation-safe.cmd` next to the exe launches the OpenGL fallback if Vulkan is unavailable.

**Download** (v1.3.1, build 19.12.2026): [installer](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) · [Linux x86_64](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation-linux-x86_64.tar.gz) · [trailer, 40 s, 1080p60](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation_trailer_v13_60fps_1080p.mp4)

**Requires:** Windows 10/11 x64 or Linux x86_64, a Vulkan or Direct3D 12 capable GPU, 8 GB RAM, ~1 GB disk.

