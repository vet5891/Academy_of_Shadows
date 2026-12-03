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
10. `… looking slightly downward, soft shadow, serene expression`  +

(«…» = константа выше. Для этих кадров **bypass PLUS(full)**, FACE weight 0.8.)

**Негатив (один на все):**
```
deformed face, asymmetric eyes, blurry face, plastic skin, waxy skin, airbrushed,
bad anatomy, extra fingers, watermark, text, signature, low quality
```

---
# 💇 Пак A: причёски — варьируем, чтобы не «приклеилась»

Сейчас во всех кадрах одна коса/пучок → если так и оставить, LoRA впечёт её в лицо, и «распущенные волосы» потом будут сопротивляться. Поэтому **в паке A делаем 3–4 причёски**, каждую подписываем в caption.

---

## 🎯 План: 3–4 причёски × несколько ракурсов

| Причёска | EN-тег для caption | Сколько кадров |
|---|---|---|
| Коса/пучок (текущая) | `braided updo` | 2–3 |
| Распущенные | `loose hair`, `long wavy hair down` | 2–3 |
| Хвост | `ponytail`, `high ponytail` | 1–2 |
| (опц.) Пучок высокий | `high bun` | 1–2 |

Итого ~8–10 кадров пака A с разными волосами — достаточно, чтобы LoRA выучила **лицо отдельно от причёски**.

---

## 🔧 Как менять причёску в графе

В positive-промпте **замени блок про волосы** на нужный тег, остальное (лицо, свет, фон) оставь:

**Распущенные:**
```
young woman, oval face, hazel-green eyes, fair warm skin,
long dark wavy hair down, loose hair over shoulders,
face close-up, front-facing, soft studio light, calm
```

**Хвост:**
```
... dark hair in a high ponytail, face close-up, ...
```

**Пучок высокий:**
```
... dark hair in a high bun, face close-up, ...
```

IP-Adapter тянет лицо; волосы возьмутся из **текста** (если референс-кроп с косой — текст всё равно перебивает причёску при достаточном CFG). Если волосы упрямо остаются косой — подними CFG до 5–6 или добавь в negative `braided updo, braid`.

---

## 🏷️ Caption: обязательно называй причёску

Каждый `.txt` должен содержать тег причёски, иначе LoRA не научится её отделять:

```
Izotta, young woman, face close-up, front-facing, long wavy hair down, earrings, bare shoulders, neutral gray background, soft studio light, calm
```
```
Izotta, young woman, face close-up, three-quarter left, high ponytail, earrings, bare shoulders, neutral gray background, soft studio light, calm
```

Триггер `Izotta` = лицо (константа). Причёска = переменная, управляемая словом.

---

## ⚠️ Нюансы

- **Лицо во всех причёсках — то же** (тот же IP-Adapter face reference). Меняется только текст про волосы.
- **Фон/свет** держи нейтральным и похожим — чтобы варьировалась именно причёска, а не всё сразу.
- **Кроп до головы** (без плеч) как договаривались — но для распущенных волос плечи/локоны могут попадать; это ок, главное лицо крупно.
- После каждой причёски **caption обновляй** под реальное фото (AI-капционер + проверка).

---

## 📌 Порядок работы

1. Сгенерируй 2–3 кадра **распущенных** (front + three-quarter).
2. 1–2 кадра **хвоста**.
3. (опц.) 1–2 кадра **высокого пучка**.
4. Кроп до головы, caption с тегом причёски, сложи в `noble_girl/` под следующими номерами после текущих.

Прогони первые «распущенные» и покажи — проверим, что лицо то же, а волосы реально сменились (не осталась коса). 🎯

---



# 🧍 Пак B: полу-рост (waist-up / chest-up)

Цель пака B — научить LoRA **плечам, шее, осанке и верхней части тела**, плюс дать вариативность одежды/причёски на более широком кадре. Лицо остаётся тем же (триггер `Izotta`).

---

## 📐 Настройки

| Параметр | Значение |
|---|---|
| Разрешение | **896 × 1152** (4:5) или **832 × 1216** (2:3) |
| Steps | 30 |
| CFG | 3–5 |
| Sampler | dpmpp_2m_sde / karras |
| IP-Adapter FACE | weight 0.8 (лицо) |
| IP-Adapter PLUS full | **включён** (Ctrl+B снят), weight 0.3–0.4 (тело) |
| Референс full | полный рост в спорт-топе (или платье) |

---

## ✍️ Промпты (6–8 кадров)

Константа: `Izotta trigger не нужен в промпте (LoRA ещё не обучена); используем identity block + тело.`

**Identity + тело (константа):**
```
young woman, oval face, dark brown hair, hazel-green eyes, fair warm skin,
slender build, slender neck, narrow shoulders, photorealistic, sharp focus
```

**Переменные (меняй под кадр):**

1. **Спорт-топ, анфас, руки по швам:**
```
..., waist-up portrait, front-facing, beige sports bra, arms at sides,
neutral gray background, soft studio light, calm expression
```

2. **Спорт-топ, три четверти, рука на бедре:**
```
..., waist-up portrait, three-quarter left, beige sports bra, hand on hip,
neutral gray background, soft studio light, confident expression
```

3. **Белая блузка, анфас:**
```
..., waist-up portrait, front-facing, white linen blouse, open collar,
arms relaxed, neutral gray background, soft daylight, gentle smile
```

4. **Чёрный топ, три четверти вправо:**
```
..., waist-up portrait, three-quarter right, black fitted top,
arms crossed loosely, neutral gray background, soft studio light, neutral
```

5. **Платье с V-вырезом, анфас:**
```
..., waist-up portrait, front-facing, navy blue dress with v-neckline,
hands clasped in front, neutral gray background, soft studio light, calm
```

6. **Свитер, три четверти, волосы распущены:**
```
..., waist-up portrait, three-quarter left, cream knit sweater,
long wavy hair down, arms relaxed, neutral gray background, warm light, soft smile
```

7. **(опц.) Рубашка джинсовая, хвост:**
```
..., waist-up portrait, front-facing, denim shirt unbuttoned over white tee,
high ponytail, hands in pockets (visible), neutral gray background, daylight, casual
```

8. **(опц.) Топ на бретелях, профиль:**
```
..., chest-up portrait, left profile, black spaghetti strap top,
hair in a bun, neutral gray background, soft side light, serene
```

**Negative (один на все):**
```
deformed face, asymmetric eyes, blurry face, plastic skin, bad anatomy,
extra fingers, missing arms, distorted hands, watermark, text, low quality,
full body, legs visible, wide shot
```
(добавлен `full body, legs visible` — чтобы не уползало в полный рост).

---

## 🏷️ Caption для пака B

Каждый `.txt` описывает **тип кадра + одежду + причёску + позу + фон + свет**:

```
Izotta, young woman, waist-up portrait, front-facing, beige sports bra, arms at sides, braided updo, neutral gray background, soft studio light, calm
```
```
Izotta, young woman, waist-up portrait, three-quarter left, white linen blouse, long wavy hair down, hand on hip, neutral gray background, soft daylight, gentle smile
```

Триггер `Izotta` = лицо+тело. Одежда/причёска/поза = переменные.

---

## ⚠️ Нюансы пака B

- **PLUS full включён** (weight 0.3–0.4) — тянет телосложение из референса.
- **Одежда варьируется** (спорт / блузка / топ / платье / свитер) — чтобы LoRA не впекла один наряд.
- **Причёска варьируется** (коса / распущенные / хвост / пучок) — продолжение пака A.
- **Руки видны** — следи за анатомией; если пальцы кривые → перегенерируй или inpaint потом.
- **Не полный рост** — negative включает `full body, legs visible`; если всё равно уползает → добавь `cropped at waist, upper body only` в positive.

---

## 📌 Порядок

1. Включи PLUS full (Ctrl+B на второй ноде → снять bypass).
2. Прогони кадры 1–3 (спорт-топ + блузка) → проверь тело + лицо.
3. Если тело консистентно и лицо то же → гони остальные 3–5.
4. Кроп не нужен (уже waist-up); caption под каждый кадр.
5. Сложи в `noble_girl/` под следующими номерами после пака A.

Покажи первые 2–3 кадра пака B — проверим, держится ли тело + лицо вместе. 🎯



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



