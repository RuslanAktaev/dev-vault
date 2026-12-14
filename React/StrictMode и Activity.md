---
tags: [react]
related: ["[[Эффекты]]", "[[Монтирование при навигации в Next.js]]"]
---
# StrictMode и Activity

**Определение.** Обе темы про то, что эффект должен переживать повторный цикл «setup → cleanup → setup». StrictMode проверяет это в dev, Activity делает это в проде при скрытии и показе.

## StrictMode

📖 [StrictMode](https://react.dev/reference/react/StrictMode) · [Effect firing twice in development](https://react.dev/learn/synchronizing-with-effects#how-to-handle-the-effect-firing-twice-in-development)

`<StrictMode>` включает проверки только в dev, в проде ничего не делает:
- компоненты рендерятся лишний раз — ловит нечистый рендер;
- эффекты и ref-колбэки проходят лишний цикл setup → cleanup → setup — ловит отсутствующий cleanup;
- предупреждает об устаревших API.

Порядок на маунте: `render`, `render`, `effect`, `cleanup`, `effect`. Последний `cleanup` — только при реальном размонтировании.

Двойной запуск не лечат `useRef`-флагом «уже запускался» и не выключают StrictMode: баг останется, в проде компонент тоже может смонтироваться заново. Cleanup должен отменять то, что сделал setup, чтобы два цикла не отличались от одного.

## Activity

📖 [Activity](https://react.dev/reference/react/Activity)

```jsx
<Activity mode={isOpen ? 'visible' : 'hidden'}>
  <Sidebar />
</Activity>
```

- `hidden` — компонент не размонтируется: скрыт через `display: none`, state и DOM сохраняются (текст в `textarea`).
- Эффекты, включая layout-эффекты, при скрытии очищаются, при показе запускаются снова.
- Условный рендер `{show && <Comp />}` размонтирует и теряет state и DOM.
- Побочные эффекты самого DOM остаются: скрытое `<video>` продолжит играть, нужен эффект с паузой в cleanup.

## Частые ошибки понимания
- **«StrictMode работает в проде».** Только dev.
- **«Двойной эффект — баг StrictMode, глушу флагом».** Это проверка: нужен корректный cleanup.
- **«Activity в `hidden` размонтирует компонент».** State и DOM живут, очищаются только эффекты.

### Самопроверка
- Что выведется на маунте в StrictMode: render, effect, cleanup — в каком порядке?
- Почему нельзя чинить двойной запуск `useRef`-флагом?
- Чем `<Activity mode="hidden">` отличается от `{show && <Comp />}`?

## Связи
- [[Эффекты]] — cleanup должен полностью отменять setup.
- [[Монтирование при навигации в Next.js]] — Next.js прячет уходящую страницу через `<Activity>`.
