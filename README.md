![SNOW STATION](media/cover.jpg)

# SNOW STATION · ПОЛЯРНАЯ СТАНЦИЯ

**Одна смена. Семь суток. Ни одного выхода наружу.**

Зима 1985-го, 65-й градус северной широты. Ты заступаешь дежурным на метеостанцию, куда приезжаешь на бортовом СЗ-452 по единственной дороге через снег. Дальше — расписание сроков наблюдений, сводки на передатчик, дизель, дрова, забитые снегом двери и техника, которая ломается ровно тогда, когда нужна больше всего.

И метель, которая не прекращается.

Атмосферный хоррор от первого лица в одной локации: никакого бега по открытому миру, только станция, двор, машина и то, что стоит в снегу и ждёт, пока ты отвернёшься.

| | |
|---|---|
| ![Двор станции днём](media/shot-01.jpg) | ![Изба: печь, стол, приборы](media/shot-02.jpg) |

## Что нового в 1.3.3

Патч к 1.3.2: стены и предметы больше не проваливаются в чёрное — текстуры читаются и в темноте. Плюс настройки, которые этому мешали, и переписанный звук двери.

- **Гамма гасила кадр.** Ползунок ниже 0.85 в этом шейдере не смягчал картинку, а затемнял её: кадр возводится в степень `1/gamma`, и всё темнее 0.2 уходило в чёрный. Старые конфиги с 0.70 давали ровно «стены чернеют, текстура пропала». Нижняя граница поднята до 0.85.
- **Виньетка.** 0.36 съедала треть яркости по краям, а стены и углы дома стоят как раз у краёв кадра. Потолок 0.30, старые значения ограничиваются.
- **Ночной свет.** Небо давало только синюю заливку сверху, поэтому вертикальные плоскости (стены, бочки, кузов УАЗа) читались чёрными силуэтами. Добавлена слабая лунная подсветка с противоположной стороны, ночная заливка неба 0.30 → 0.44, ночная экспозиция 1.18 → 1.24.
- **Металл моделей.** Металличность выше 0.5 без карты отражений — чёрный контур. Ограничена, добавлен краевой блик, совсем тёмные альбедо подняты.
- **Плоские поверхности.** Материалы без текстурных карт (брезент, коврик, краска ящика) получили общее «зерно» и микрорельеф; финальный проход поднимает всё, что осталось почти чёрным.
- **«Качество моделей» снова работает.** Раньше значение сохранялось и рисовалось в меню, но в рендер не попадало. Теперь управляет порогом авто-LOD и дальностью отсечения мелочи.
- **Низкий пресет.** Тени больше не отключаются, разрешение рендера 0.55 → 0.62: плоскость без теней и микрорельефа выглядела залитой краской.
- **Дверь и скрип больше не режут ухо.** Звук двери строился на пиле 44 Гц — её гармоники уходили в верх и давали жужжание вместо петли. Переписан на низкий скользящий тон с мягкой атакой, второй гармоникой и фильтром. Скрип дерева переехал с 300–930 Гц на 215–560 Гц, добротность снижена. Громкость двери −6 → −15 дБ, скрипа −8 → −17 дБ, межкомнатной двери и будки — тише на те же 8 дБ.

## Что нового в 1.3.2

Патч к 1.3.1: ветер полностью убран из звука, полноэкранный режим починен. Метель и заметание снега как механика остались — исчез только звук.

- **Ветер в звуке убран целиком.** Четыре слоя (ровный ветер, вой, снежная крупа, «гул дома») вместе с генераторами, шиной `Wind` и ползунком «Ветер». В миксе остались шаги, дверь, печь, дизель, скрип дерева, приборы и гость.
- **Полноэкранный режим починен.** Godot открывал фуллскрин на той же «точке», где стояло окно: при двух мониторах кадр уезжал за край экрана. Теперь окно проверяется на видимость и притягивается на свой экран, а неисправный эксклюзивный режим откатывается в обычный фуллскрин.
- **Без чёрных полос.** `window/stretch/aspect = "expand"` — на 16:10 и 21:9 картинка заполняет экран целиком.

## Что нового в 1.3.1

Патч к 1.3: проход по коду и моделям, восемь исправленных дефектов. Игровой контент и сейвы не менялись.

- **Снег больше не зарастает сам по себе.** Глубина перестала «накапливаться» при каждой загрузке сейва, а базовая текстура глубины снова обновляется — двор выглядит одинаково и на первом, и на десятом заходе.
- **Сугроб у двери.** Нанос больше не гасит соседнюю геометрию и берёт собственный коллайдер; гребень снова прижат к двери, а не отодвинут от неё.
- **Локализация.** Дубликат ключа больше не роняет весь перевод, а `RichTextLabel`, `LineEdit` и списки тоже переводятся — в английском интерфейсе не остаётся русских хвостов.
- **Металл.** Модели без metallic-карты перестали читаться чёрным силуэтом: бочки, хомуты и рама получили диффузный отклик вместо провала в черноту.
- **Снег во дворе.** Убрана «клинка» из-под снега у дороги и в кадре главного меню: дюны не ставятся в двор и на подъезд, их кайма уходит глубже под снег.

## Что нового в 1.3

- **Снег стал физикой, а не текстурой.** Глубина считается по всей карте: следы, тропа и расчищенное крыльцо заплывают обратно, двор держится дольше целины, по целине идёшь медленнее.
- **Гость больше не просто стоит.** Если он заносит выход, у двери вырастает настоящий нанос — его видно, по нему можно ударить лопатой, и через него не пройти.
- **Оптимизация.** Тени, свет и снег пересобраны: GPU занят ровно тем, что видно, дом и улица считают свет раздельно, дальние объекты уходят в дешёвые LOD. На слабых картах пресет подбирается сам.
- **Новый вид меню и мастера установки** — минимализм: текст, воздух, один кадр станции.
- **Багофиксы:** следы от дверей, дрожание текстур при открытии, повёрнутый стул у стола, полка в бочках второй комнаты, летающие лампы над столом, кривой снег у стены дома, катсцена с проездом сквозь столбик, Esc из книг, будка с открывающимися створками, гамма, геймпад (в том числе DualShock/DualSense на Linux).

## Что внутри

- **Распорядок, а не песочница.** Восемь сроков наблюдений в сутках: пропустил — получил выговор, а не «попробуй ещё раз».
- **Станция как механизм.** Дизель, дрова, ящики, двери, багажник, передатчик. Всё ломается и всё можно починить руками.
- **Живой снег.** Глубина снега считается по всей карте: следы, тропа и расчищенное крыльцо постепенно заплывают обратно. В штиль след держится почти сутки, в метель — пару игровых часов. Двор, где ходили, заметён куда слабее целины, и по целине ты реально идёшь медленнее и проваливаешься.
- **Мини-игры без интерфейса-калькулятора.** Колка поленьев, вскрытие банки, отсчёт по шкале, карточный «Караван» на столе у окна — коротко, по делу, в кадре.
- **Тишина как давление.** Метель, ветер, скрип, гул дизеля и почти никакой музыки.
- **Гость.** Он приходит не по расписанию.

## Скриншоты

| | |
|---|---|
| ![Главное меню](media/menu.jpg) | ![«Караван» на столе у окна](media/shot-03.jpg) |
| ![Он стоит за окном](media/shot-04.jpg) | ![Растопленная печь](media/shot-05.jpg) |

## Скачать

| Файл | Что это |
|---|---|
| [SnowStationSetup.exe](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) — установщик **1.3.3**, сборка 20.12.2026 | 309,7 МБ |
| [SnowStation-linux-x86_64.tar.gz](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation-linux-x86_64.tar.gz) — сборка для Linux x86_64 | 308,8 МБ |

Файлы больше 100 МБ лежат в [релизах](https://github.com/Frontaltt/Snow-Station/releases), а не в дереве репозитория — ограничение GitHub на размер одного файла. Исходный код здесь не публикуется.

## Системные требования

- Windows 10/11 x64 или Linux x86_64
- Видеокарта с поддержкой Vulkan или Direct3D 12; если Vulkan не работает — рядом с exe лежит `SnowStation-safe.cmd` (OpenGL, низкий пресет)
- 8 ГБ ОЗУ, ~1 ГБ на диске
- Геймпад не обязателен, но поддерживается: раскладка, навигация по меню, вибрация, авто-переключение на пад при нажатии любой кнопки

## Установка

![Мастер установки](media/setup.jpg)

1. Скачать `SnowStationSetup.exe` (Linux — распаковать архив и запустить `SnowStation.sh`).
2. Запустить, пройти мастер установки: язык, папка, вахта.
3. Играть.

---

## English

**One shift. Seven days. No way out.**

Winter, 1985. 65° north. You drive in on the only road through the snow, in a battered СЗ-452, and take over the watch at a weather station. From there it is observation times, radio reports, the diesel generator, firewood, doors packed shut with snow, and equipment that breaks exactly when you need it most.

And a blizzard that never stops.

A first-person atmospheric horror set in a single location: no open world to run through, just the station, the yard, the truck — and the thing standing in the snow, waiting for you to turn away.

**New in 1.3.3:** walls and props no longer fall into black — wood grain and paint stay readable at night. The gamma slider below 0.85 was not softening the picture but darkening it (the frame is raised to `1/gamma`, so everything under 0.2 went to black); the floor is now 0.85, and the vignette cap drops to 0.30. A faint moonlight fill from the opposite side, ambient 0.30 → 0.44 and night exposure 1.18 → 1.24 give vertical surfaces something to catch. Metallic materials without a reflection map are capped, flat unpainted surfaces get procedural grain and micro-relief, the model-quality setting now actually drives auto-LOD and cull distance, and the low preset keeps shadows with render scale 0.62. The door sound was rebuilt off a 44 Hz saw whose harmonics buzzed instead of creaking; the timber creak moved from 300–930 Hz down to 215–560 Hz, and both are about 8 dB quieter.

**New in 1.3.2:** wind is gone from the mix entirely — all four layers (steady wind, howl, spindrift, the indoor house rumble) with their generators, the Wind bus and the wind slider; steps, doors, stove, diesel, timber creak, instruments and the guest stay. Fullscreen is fixed for multi-monitor setups (the window used to open off-screen and look broken) and the picture now fills 16:10 and 21:9 displays without black bars. Weather and snow drifting are untouched — only the sound is gone.\n\n**New in 1.3.1:** a code pass over the whole project: eight fixed defects, no content changes, 1.3 saves still load. The snow depth no longer keeps growing with every save load, the door drift no longer hides neighbouring geometry and peaks at the door again, the localisation survives duplicate keys and covers rich text, inputs and lists, and glTF models without a metallic map stop rendering as black silhouettes. Dunes are no longer placed in the yard or on the approach — the sliver poking out of the snow is gone.\n\n**New in 1.3:** snow works as a field across the whole map (tracks and a cleared porch fill back in), the guest can bury the door under a real drift you have to dig through, lighting and shadows were rebuilt for a much lighter GPU load, plus a long list of fixes (door marks and texture jitter, tilted chair, lamps floating over the table, the opening drive-through cutscene, Esc out of books, gamma, gamepad on Linux). The menu and the installer are redesigned in a minimalist key.

**Included:** eight observation times per day with real consequences · the station as a machine you keep alive by hand — diesel, firewood, crates, doors, the radio · short diegetic mini-games (splitting logs, opening a can, reading a gauge, a card game on the windowsill) · wind, hum and almost no music · and a guest who does not follow the schedule.

Runs on older GPUs: the quality preset is picked automatically from the video card, and `SnowStation-safe.cmd` next to the exe launches the OpenGL fallback if Vulkan is unavailable.

**Download** (v1.3.3, build 20.12.2026): [installer](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStationSetup.exe) · [Linux x86_64](https://github.com/Frontaltt/Snow-Station/releases/latest/download/SnowStation-linux-x86_64.tar.gz)

**Requires:** Windows 10/11 x64 or Linux x86_64, a Vulkan or Direct3D 12 capable GPU, 8 GB RAM, ~1 GB disk.
