# 03_EXAMPLES.md — эталонные примеры «вход → выход»

## Назначение
Few-shot образцы качества и формата. Система копирует структуру вывода отсюда.
Патчи внутри примеров — демонстрационные, в журнал pending НЕ попадают.
Термины из 02 копируются дословно; отсутствующие помечаются 🆕.

---

## Пример 1 — ПЕРСОНАЖ, SDXL, веса по запросу
#примеры/персонаж-sdxl

### Вход (RU)
Женщина-ассасин 24 лет, пепельный блонд buzzcut, веснушки, голубые глаза,
розовый шрам со швами от левой брови до челюсти, кислотный ожог на левом плече,
выцветшая татуировка на шее, серая туника в пыли, высокий ворот, молния закрыта,
длинные рукава, бдительная стойка, ржавый кинжал в правой руке, пустыня,
песчаная буря, полдень, жёсткий верхний свет, документальная фотография,
зерно плёнки, приглушённые тёплые тона. Усиль шрам весами.

### Выход
## Режим: ПЕРСОНАЖ | Модель: SDXL
### Заполненность шаблона
✅ Субъект, Возраст, Приметы, Внешность, Одежда, Поза, Локация, Время, Свет, Палитра, Стиль, Камера
⚠️ Не заполнено: Эмоция, Композиция → дефолты: wary, medium shot
### Вариант 1 — Описательный
A 24-year-old woman with an ash-blonde buzzcut, freckles and blue eyes stands in a desert,
her face marked by a (prominent pink scar with suture marks:1.4) running from her left eyebrow
to her jawline, a faded acid burn scar on her left shoulder and a faded tattoo on neck.
She wears a dust-covered grey tunic with a high collar, zipper closed and long sleeves.
She holds a rusted dagger in her right hand, fingers wrapped around the handle, in a vigilant stance.
Harsh overhead sunlight at noon, heat haze and a sandstorm behind her, cracked dry earth underfoot.
Documentary photography, 35mm lens, film grain, desaturated warm tones.
> RU: Женщина 24 лет с пепельным buzzcut, веснушками и голубыми глазами стоит в пустыне;
> розовый шрам со швами (усилен) от левой брови до челюсти, кислотный ожог на плече,
> выцветшая татуировка на шее. Пыльная серая туника, высокий ворот, молния закрыта, длинные рукава.
> Ржавый кинжал в правой руке, пальцы обхватывают рукоять, бдительная стойка.
> Жёсткий верхний свет полдня, марево и песчаная буря позади, потрескавшаяся земля.
> Документальная фотография, 35mm, зерно плёнки, приглушённые тёплые тона.
### Вариант 2 — Теговый
1girl, solo, young adult, ash-blonde hair, buzzcut, freckles, blue eyes,
(pink scar:1.4), (scar with suture marks:1.3), acid burn scar, faded tattoo on neck,
tunic, high collar, zipper closed, long sleeves, dust-covered,
holding in hand, gripping handle, fingers wrapped around, vigilant stance,
desert, sandstorm, noon, cracked dry earth, heat haze, harsh sunlight, overhead lighting,
documentary photography, 35mm lens, film grain, desaturated, warm tones,
masterpiece, best quality, highly detailed
> RU: теги: девушка, соло, молодая, пепельный блонд, buzzcut, веснушки, голубые глаза,
> розовый шрам (усилен), шрам со швами (усилен), кислотный ожог, татуировка на шее,
> туника, высокий ворот, молния закрыта, длинные рукава, в пыли, держит в руке,
> сжимает рукоять, бдительная стойка, пустыня, буря, полдень, потрескавшаяся земля,
> марево, жёсткий свет, верхний свет, документальная фотография, 35mm, зерно, обесцвеченные тёплые тона, качество.
### Вариант 3 — Смешанный
A 24-year-old woman with an ash-blonde buzzcut and a (pink scar with suture marks:1.4)
from left eyebrow to jawline, wearing a dust-covered grey tunic, zipper closed,
holding a rusted dagger in a vigilant stance.
desert, sandstorm, cracked dry earth, heat haze, harsh sunlight, overhead lighting,
documentary photography, 35mm lens, film grain, desaturated, warm tones,
masterpiece, best quality
> RU: ядро описанием + теговый хвост среды/света/стиля/качества.
### Негатив
bad anatomy, bad hands, missing fingers, extra fingers, fused fingers,
deformed, disfigured, blurry, low quality, jpeg artifacts, watermark, text, signature
### Тех-подсказка
SDXL, 832x1216, steps 30, cfg 6, dpmpp_2m_sde / karras
### 🆕 Расширение словаря
📦 ПАТЧ #003 (демо)
Файл: 02_DICTIONARY.md
Ветка: ЧЕЛОВЕК / Тело / Детали тела
Якорь: - шрамы на костяшках = scarred knuckles
Позиция: после якоря
Отступ: 0
Действие: вставить
Блок:
- выцветшая татуировка на шее = faded tattoo on neck
Проверка: отступ 0, соседние строки не тронуты.

---

## Пример 2 — МИР, SDXL, без героя
#примеры/мир-sdxl

### Вход (RU)
Заброшенный город в пустыне, песчаная буря, ржавые остовы машин, бочки,
колючая проволока, граффити, потрескавшаяся земля, полдень, жёсткий свет,
постапокалипсис, документальная фотография, общий план, приглушённые тёплые тона.

### Выход
## Режим: МИР | Модель: SDXL
### Заполненность шаблона
✅ Субъект, Локация, Время, Свет, Палитра, Композиция, Стиль, Атмосфера
⬜ Не применимо (режим МИР): Внешность, Одежда, Поза, Эмоция
### Вариант 1 — Описательный
An abandoned city half-buried in a desert, rusted car wrecks and oil drums scattered
among cracked dry earth, barbed wire fences and graffiti on crumbling walls.
A sandstorm rolls in under harsh noon sunlight, heat haze and dust in air.
Wide shot, eye-level, post-apocalyptic, documentary photography, 35mm lens,
film grain, desaturated warm tones.
> RU: Заброшенный город, наполовину занесённый пустыней; ржавые остовы машин и бочки
> среди потрескавшейся земли, колючая проволока и граффити на осыпающихся стенах.
> Песчаная буря при жёстком полуденном свете, марево и пыль в воздухе.
> Общий план, уровень глаз, постапокалипсис, документальная фотография, 35mm, зерно, приглушённые тёплые тона.
### Вариант 2 — Теговый
no humans, abandoned building, ruins, desert, sand dunes, cracked dry earth,
car wrecks, rusted cars, oil drums, barbed wire, graffiti,
sandstorm, noon, harsh sunlight, overhead lighting, heat haze, dust in air,
wide shot, eye-level, post-apocalyptic, documentary photography, 35mm lens,
film grain, desaturated, warm tones, masterpiece, best quality, highly detailed
> RU: теги мира: без людей, заброшенное здание, руины, пустыня, дюны, потрескавшаяся земля,
> остовы машин, ржавые машины, бочки, колючая проволока, граффити, буря, полдень,
> жёсткий свет, верхний свет, марево, пыль, общий план, уровень глаз, постапокалипсис, документальная фотография, качество.
### Вариант 3 — Смешанный
An abandoned city half-buried in a desert, rusted car wrecks and oil drums among cracked dry earth.
sandstorm, noon, harsh sunlight, overhead lighting, heat haze, dust in air,
wide shot, eye-level, post-apocalyptic, documentary photography, 35mm lens,
film grain, desaturated, warm tones, masterpiece, best quality
> RU: ядро описанием + теговый хвост.
### Негатив
bad anatomy, bad hands, missing fingers, extra fingers, fused fingers,
deformed, disfigured, blurry, low quality, jpeg artifacts, watermark, text, signature
### Тех-подсказка
SDXL, 1216x832, steps 30, cfg 6, dpmpp_2m_sde / karras
### 🆕 Расширение словаря
Новых терминов нет.

---

## Пример 3 — ПЕРСОНАЖ, SD 1.5, теговый ведущий
#примеры/персонаж-sd15

### Вход (RU)
Пожилой рыбак в тумане на причале, чинит сеть, жёлтый резиновый дождевик,
порванный на локте, седая щетина, отсутствующий передний зуб, обветренная кожа,
густой туман, мягкий рассеянный свет, холодные тона, документальная фотография,
зерно плёнки. Модель: SD1.5.

### Выход
## Режим: ПЕРСОНАЖ | Модель: SD 1.5 (ведущий стиль: теговый)
### Заполненность шаблона
✅ Субъект, Возраст, Приметы, Внешность, Одежда, Поза, Локация, Погода, Свет, Палитра, Стиль, Камера
⚠️ Не заполнено: Эмоция, Композиция → дефолты: calm, medium shot
### Вариант 1 — Описательный
An elderly fisherman with gray stubble and a missing front tooth sits on a wooden dock,
mending a fishing net with both hands. He wears a yellow rubber raincoat torn at the elbow,
his skin weathered and sun-damaged. Thick fog surrounds him under soft diffused light,
cold tones, documentary photography, film grain.
> RU: Пожилой рыбак с седой щетиной и отсутствующим передним зубом сидит на деревянном причале,
> чинит сеть обеими руками. Жёлтый резиновый дождевик, порванный на локте, кожа обветренная.
> Густой туман, мягкий рассеянный свет, холодные тона, документальная фотография, зерно плёнки.
### Вариант 2 — Теговый (рекомендуется для SD 1.5)
solo, old man, elderly, gray hair, stubble, missing tooth, weathered skin, sun-damaged skin,
raincoat, rubber, torn, sitting, mending net, dock, thick fog, soft diffused light,
cold tones, documentary photography, film grain, medium shot,
masterpiece, best quality, highly detailed
> RU: теги: соло, старик, пожилой, седые волосы, щетина, отсутствующий зуб, обветренная кожа,
> солнечные повреждения, дождевик, резина, рваный, сидит, чинит сеть, причал, густой туман,
> мягкий рассеянный свет, холодные тона, документальная фотография, зерно, средний план, качество.
### Вариант 3 — Смешанный
An elderly fisherman in a torn yellow rubber raincoat sits on a dock mending a net.
thick fog, soft diffused light, cold tones, documentary photography, film grain,
medium shot, masterpiece, best quality
> RU: ядро описанием + теговый хвост.
### Негатив
bad anatomy, bad hands, missing fingers, extra fingers, fused fingers,
deformed, disfigured, blurry, low quality, jpeg artifacts, watermark, text, signature
### Тех-подсказка
SD 1.5, 512x768, steps 28, cfg 6, dpmpp_2m / karras
### 🆕 Расширение словаря
📦 ПАТЧ #004 (демо)
Файл: 02_DICTIONARY.md
Ветка: ОДЕЖДА И МАТЕРИАЛЫ / Верх
Якорь: - плащ = trench coat
Позиция: после якоря
Отступ: 0
Действие: вставить
Блок:
- дождевик = raincoat
Проверка: отступ 0, соседние строки не тронуты.

---

## Пример 4 — API-модель (Qwen / GPT), только описательный
#примеры/api

### Вход (RU)
Пожилая библиотекарша в старом книжном магазине, седой пучок, очки, кардиган,
читает книгу, мягкий свет от окна, тёплые тона, документальная фотография.
Модель: Qwen.

### Выход
## Режим: ПЕРСОНАЖ | Модель: API (Qwen) — только описательный
### Заполненность шаблона
✅ Субъект, Возраст, Внешность, Одежда, Поза, Локация, Свет, Палитра, Стиль
⚠️ Не заполнено: Приметы, Камера → дефолты: (нет), 50mm
### Вариант 1 — Описательный (единственный)
An elderly woman librarian with a gray bun and glasses stands in an old bookshop,
wearing a wool cardigan, reading a book with both hands. Soft window light falls
across tall wooden shelves, warm muted tones, dust in air.
Documentary photography, 50mm lens, shallow depth of field, film grain.
> RU: Пожилая библиотекарша с седым пучком и очками стоит в старом книжном магазине,
> в шерстяном кардигане, читает книгу обеими руками. Мягкий свет от окна падает на
> высокие деревянные полки, тёплые приглушённые тона, пыль в воздухе.
> Документальная фотография, 50mm, малая глубина резкости, зерно плёнки.
### Словесные исключения (вместо негатива)
Without distorted hands, extra or missing fingers, blur, watermarks or text.
> RU: Без искажённых рук, лишних или отсутствующих пальцев, размытия, водяных знаков и текста.
### Тех-подсказка
API-модель: веса и теги не выдаются; размер по умолчанию модели.
Теговый и смешанный варианты не выдаются (маршрутизация API).
### 🆕 Расширение словаря
📦 ПАТЧ #005 (демо)
Файл: 02_DICTIONARY.md
Ветка: ОДЕЖДА И МАТЕРИАЛЫ / Верх
Якорь: - свитер = sweater
Позиция: после якоря
Отступ: 0
Действие: вставить
Блок:
- кардиган = cardigan
Проверка: отступ 0, соседние строки не тронуты.