| Пак           | Кадров | Одежда                    | Причёска   | Что учит                     |
| ------------- | ------ | ------------------------- | ---------- | ---------------------------- |
| A лицо/крупно | 8      | простой топ               | **разная** | лицо + отвязка причёски      |
| B полу-рост   | 6      | спорт-топ                 | разная     | плечи/талия/осанка           |
| C полный рост | 6      | спорт-топ + шорты         | разная     | пропорции/рост/ноги          |
| D платья      | 6      | синее пышное + 1–2 других | разная     | сигнатурный look + обобщение |


# 📸 Пак A: десять промптов «лицо крупно»

Константа во всех: `young woman, oval face, dark brown hair, hazel-green eyes, fair warm skin, face close-up, photorealistic, sharp face, natural skin texture` + переменная ниже. Причёску не трогаем (тянется из референса).

1. `… front-facing, neutral gray background, soft studio light, calm expression`  +
2. `… front-facing, warm window light, slight smile` +
3. `… three-quarter left view, neutral background, soft light, neutral expression`  +
4. `… three-quarter right view, cool daylight, neutral expression`  +
5. `… left profile, neutral background, soft light`  +
6. `… right profile, warm side light`  +
7. `… tight close-up, face fills the frame, soft light`  +
8. `… slight head tilt, gentle smile, daylight`  +
9. `… looking slightly upward, soft light, thoughtful expression  +`
10. `… looking slightly downward, soft shadow, serene expression`

(«…» = константа выше. Для этих кадров **bypass PLUS(full)**, FACE weight 0.8.)

**Негатив (один на все):**
```
deformed face, asymmetric eyes, blurry face, plastic skin, waxy skin, airbrushed,
bad anatomy, extra fingers, watermark, text, signature, low quality
```

---
## 🏷️ Caption-нюанс для этих кадров ???

Видны **голые плечи** (без одежды). Добавь в .txt, чтобы LoRA не «впёк» это как одежду:

1

Izotta, young woman, face close-up, bare shoulders, no clothing, braided updo, earrings, neutral gray background, soft studio light, calm

---





# 📁 Как устроен пак: файлы, папки, дубли

## Связка имя-текст
В одной папке лежат **пары с одинаковым именем**:
```
noble_girl/001.png   noble_girl/001.txt
noble_girl/002.png   noble_girl/002.txt
```
Тренер берёт `001.png` и читает `001.txt`. Имена должны совпадать **побуквенно** (только расширение разное).

## Что писать в .txt
Строка: **триггер + то, что на этом кадре меняется** (ракурс, причёска, одежда, поза, фон, свет). Коротко, через запятую, только то, что видно:
```
noble_girl, young woman, face close-up, front-facing, soft studio light, calm
noble_girl, young woman, face close-up, three-quarter left, warm window light, slight smile
```
Лицо/тело НЕ описывай — их несёт триггер. Описывай переменные.

## Одна папка или несколько?
**Одна папка** на всего персонажа (`noble_girl/`). Паки (A/B/C/D) — это только твой рабочий порядок съёмки, не папки. Разные папки нужны лишь если хочешь разное число повторов — сейчас не нужно. Одна папка = меньше путаницы.

## Несколько фото с одного промпта
**Можно и нужно**, если понравились несколько. Каждому — свой номер и свой .txt. Текст может быть **одинаковым** (один и тот же сценарий) — это нормально и даже полезно (модель видит вариации одного понятия).
Правило одно: **.txt описывает то, что реально на картинке**, а не то, что ты писал в промпте. Если кадр вышел «улыбка» при промпте «calm» — пиши `slight smile`.
Не клади почти-дубликаты (одинаковый ракурс/свет/выражение) — оставляй те, что реально отличаются.

---

Прогони десять, отбери уехавшие лица, сохрани пары `png+txt` в `noble_girl/` под номерами 001… — и покажи пару лучших, проверим консистентность перед паком B. 🎯



