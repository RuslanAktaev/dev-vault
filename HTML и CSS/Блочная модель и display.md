---
tags: [html-css]
related: ["[[Позиционирование]]", "[[Flexbox]]", "[[Стили компонентов]]", "[[Рендер в браузере]]"]
---
# Блочная модель и display

📖 [The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) · [box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/box-sizing)

**Определение.** Каждый элемент — прямоугольник из четырёх слоёв: контент, `padding`, `border`, `margin`. `box-sizing` решает, к чему относится `width`: только к контенту или к контенту вместе с `padding` и `border`.

## box-sizing
- По умолчанию (`content-box`) `width` — это только контент. Padding и border прибавляются с обеих сторон: `width: 200px; padding: 20px; border: 5px` → 200 + 20×2 + 5×2 = **250px**.
- При `border-box` padding и border входят в `width`: видимая ширина 200px, контенту остаётся 150px.
- `margin` в видимую ширину не входит ни при каком `box-sizing`.

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

## display

📖 [display](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/display)

- `block`: с новой строки, без заданной ширины занимает всю ширину родителя.
- `inline`: в строку, `width` и `height` игнорируются.
- `inline-block`: в строку, `width` и `height` работают, без них размер по содержимому.

## Частые ошибки понимания
- **«`width: 200px` — это 200px на экране».** Только при `border-box`. При `content-box` к ним прибавятся padding и border.
- **«`margin` входит в ширину при `border-box`».** Нет, `border-box` включает только padding и border.
- **«У `inline` можно задать высоту».** Игнорируется, нужен `inline-block` или `block`.

### Самопроверка
- Какая видимая ширина у `width: 200px; padding: 20px; border: 5px` без сброса и с `border-box`?
- Чем `inline-block` отличается от `inline`?

## Связи
- [[Позиционирование]] — `position` меняет, где стоит этот прямоугольник и участвует ли он в потоке.
- [[Flexbox]] — во flex-контейнере размер по главной оси задаёт `flex-basis`, а не только `width`.
- [[Стили компонентов]] — тег Angular-компонента по умолчанию `inline`, поэтому ему ставят `:host { display: block }`.
- [[Рендер в браузере]] — `display: none` не попадает в render tree, смена размеров запускает reflow.
