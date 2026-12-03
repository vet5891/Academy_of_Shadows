# 👗 Inpaint: как промптовать смену одежды

## 🔑 Главная формула

Промпт для inpaint описывает **только то, что будет в зоне маски + её связь с телом/светом**. Лицо, фон, позу — **не упоминай** (они остаются, их несёт исходный кадр).

**Шаблон:**
```
[предмет одежды], [материал/текстура], [цвет], [крой/длина],
[детали], [как сидит на теле], [свет/блики]
```

---

## 📋 Пример: меняем синее платье на белое

**Маска:** платье + плечи (можно захватить немного кожи, чтобы шов слился).

**Positive:**
```
white satin evening dress, off-shoulder, fitted bodice, long skirt,
soft drapery, satin sheen, elegant fabric folds,
matching the same pose and lighting, natural cloth wrinkles
```

**Negative:**
```
blue dress, other clothing, straps, sleeves, jewelry change,
background change, face change, plastic fabric, flat cloth
```

**Denoise:** 0.75–0.85 (замена предмета).

---

## 📐 Таблица: что писать под тип задачи

| Задача                     | Пример positive                                        | Denoise   |
| -------------------------- | ------------------------------------------------------ | --------- |
| Просто другой цвет         | `red silk dress, same cut, same pose`                  | 0.6–0.7   |
| Другой фасон               | `short black leather jacket, open, over white t-shirt` | 0.8–0.9   |
| Переодеть целиком          | `casual outfit: denim jacket, white tee, jeans`        | 0.85–0.95 |
| Сезон (зима)               | `warm wool coat, scarf, knitted sweater`               | 0.85      |
| Убрать одежду → голая кожа | `bare skin, natural skin texture, matching lighting`   | 0.7       |

---

## 🎯 Нюансы, которые экономят время

### 1. Упоминай позу/свет коротко
Чтобы новая одежда «села» как надо, добавь 1–2 слова:
```
..., matching her current pose, soft studio light from the left
```
Без этого одежда может получиться с другой освещённостью.

### 2. Материал важнее кроя для реализма
Слова типа `silk, satin, linen, denim, wool, leather, cotton` дают сильную текстуру. Без них ткань часто «пластиковая».

### 3. Запрещай старое в negative
Если меняешь синее платье → обязательно `blue dress` в negative, иначе модель иногда смешивает старое и новое.

### 4. Маска должна быть с запасом
Рисуй маску чуть шире одежды (5–10 px за край), чтобы новый крой не «обрезался» по границе. Если платье длиннее старого — маскируй и часть ног/фона.

### 5. Тело под одеждой
Если новый крой открывает больше кожи (например, топ вместо платья), добавь в промпт:
```
..., visible skin with natural texture, matching skin tone
```
Иначе кожа в зоне маски будет отличаться по тону.

---

## 🧪 Рабочий цикл для Izotta

1. **Маска:** платье целиком (с запасом).
2. **Positive** (пример выше).
3. **Negative:** `blue dress, plastic, face change, background change`.
4. **Denoise 0.8**, steps 30 (как обычно).
5. **Seed fixed** → прогони 3–4 варианта, выбери.
6. Если платье «оторвано» по свету — добавь `matching lighting` в positive.
7. Если шов виден — второй проход inpaint по шву, denoise 0.3–0.4.

---

## 💡 Три готовых промпта на пробу

**Casual look:**
```
casual white linen shirt, unbuttoned at collar, rolled sleeves,
natural wrinkles, warm daylight
```

**Кожаная куртка:**
```
black leather biker jacket, open, over plain white t-shirt,
shiny leather texture, soft reflections
```

**Зимний:**
```
cream wool long coat, high collar, soft cashmere texture,
natural fabric folds, winter daylight
```

Бери один, маскируй платье, запускай — и посмотри, как садится. Потом меняем материал/цвет и сравниваем. 🎯