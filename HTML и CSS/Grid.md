---
tags: [html-css]
related: ["[[Flexbox]]", "[[Единицы и адаптив]]"]
---
# Grid

📖 [Basic concepts of grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Basic_concepts)

**Определение.** `display: grid` на родителе включает сетку по двум осям. Колонки задаёт `grid-template-columns`, отступы между клетками `gap`. Дети раскладываются по клеткам слева направо и сверху вниз, лишние уходят на следующую строку.

```css
.parent {
  display: grid;
  grid-template-columns: 100px 1fr 2fr;
  gap: 10px;
}
```

## Колонки и fr
`fr` это доля свободного места. Сначала вычитаются фиксированные колонки и `gap`, остаток делится по долям.

```css
.parent {
  display: grid;
  width: 420px;
  gap: 20px;
  grid-template-columns: 100px 1fr 2fr;
}
/* 420 - 100 - 40 = 280, итого колонки 100, ~93, ~187 */
```

Пиксели не зависят от ширины родителя, `fr` подстраивается. Если содержимое шире своей доли, колонка `fr` растянется под него.

## Строки
Строки создаются сами по высоте контента.

```css
grid-template-rows: 100px 50px; /* первые две строки */
grid-auto-rows: 80px;           /* остальные */
```

## Размещение элементов
Номера стоят на границах колонок, минус считает с конца.

```text
   |  колонка 1  |  колонка 2  |  колонка 3  |
   1             2             3             4
  -4            -3            -2            -1
```

```css
.a { grid-column: 1 / 3; }  /* первые две колонки */
.a { grid-column: span 2; } /* занять две */
.a { grid-column: 1 / -1; } /* вся ширина */
.a { grid-row: 1 / 3; }     /* две строки */
```

- Элементы без заданного места встают в свободные клетки.
- Два элемента, явно поставленные на одно место, накладываются.
- Если `grid-column` выходит за объявленные колонки, браузер добавит недостающие.

## repeat, minmax, auto-fit

📖 [repeat()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/repeat)

- `repeat(сколько, что)`: первый аргумент число, `auto-fit` или `auto-fill`, второй ширина колонки. `repeat(3, 1fr)` это `1fr 1fr 1fr`. Работает только в `grid-template-columns` и `grid-template-rows`.
- `minmax(мин, макс)`: колонка не уже первого и не шире второго. Только для грида, для обычных элементов есть `min-width`, `max-width` и `clamp()`.
- `auto-fit`: столько колонок, сколько влезает. Пустые схлопываются, а `auto-fill` их сохраняет.

```css
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
```

Как посчитать при ширине 900px и `gap: 20px`:
1. Колонки: (900 + 20) ÷ (200 + 20) = 4,18, значит 4.
2. Ширина: (900 − 3 × 20) ÷ 4 = 210px.

Если элементов всего два, `auto-fit` даст каждому 440px.

## Выравнивание и области

📖 [grid-template-areas](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/grid-template-areas)

```css
justify-items: center; /* в клетке по горизонтали */
align-items: center;   /* в клетке по вертикали */
```

```css
.parent {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "header header"
    "side   main";
}
.header { grid-area: header; }
.side   { grid-area: side; }
.main   { grid-area: main; }
```

## Grid или Flex
- Flex: одна линия (шапка, ряд кнопок).
- Grid: две оси (каркас страницы, сетка карточек).
- В React Native грида нет.

## Частые ошибки понимания
- **«`1fr` — доля всей ширины».** Доля того, что осталось после фиксированных колонок и `gap`.
- **«Номера в `grid-column` — номера колонок».** Это номера линий между колонками, их на одну больше.
- **«`auto-fit` и `auto-fill` одинаковы».** При малом числе элементов `auto-fit` растягивает их, `auto-fill` оставляет пустые колонки.

### Самопроверка
- Какие ширины колонок у `100px 1fr 2fr` при `width: 420px` и `gap: 20px`?
- Сколько колонок и какой ширины даст `repeat(auto-fit, minmax(200px, 1fr))` при 900px и `gap: 20px`?
- Как растянуть элемент на всю ширину, не зная числа колонок?

## Связи
- [[Flexbox]] — когда хватает одной оси, берут Flex.
- [[Единицы и адаптив]] — `fr` работает только в гриде, `repeat(auto-fit, minmax())` даёт адаптив без media queries.
