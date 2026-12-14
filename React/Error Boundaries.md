---
tags: [react]
related: ["[[Suspense, lazy и use]]", "[[Ошибки в App Router]]"]
---
# Error Boundaries

📖 [Catching rendering errors with an Error Boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)

**Определение.** Без границы ошибка при рендере убирает весь UI. Error Boundary показывает fallback вместо упавшей части, остальное приложение работает. Срабатывает ближайшая граница выше по дереву.

- **Ловит** ошибки рендера потомков, в том числе дальних, и ошибки внутри `startTransition`.
- **Не ловит** обработчики событий, серверный рендер, ошибки самой границы, асинхронный код (`setTimeout`, `requestAnimationFrame`). Там `try/catch`, ошибку кладут в state и показывают fallback.
- Пишется только классом: `getDerivedStateFromError` для fallback, `componentDidCatch` для логирования. На практике — `react-error-boundary`, в Next.js — файл `error.js` (подробно в [[Ошибки в App Router]]).

## Частые ошибки понимания
- **«Граница поймает ошибку в `onClick`».** Нет, только ошибки рендера.
- **«Можно написать функциональным компонентом».** Только класс или библиотека.

### Самопроверка
- Какие ошибки Error Boundary не ловит и что делать с ними?
- Что будет, если упал виджет внутри своей границы при общей границе вокруг приложения?

## Связи
- [[Suspense, lazy и use]] — отклонённый промис в `use` и упавший `lazy` попадают в границу.
- [[Ошибки в App Router]] — `error.js` и `global-error.js` — границы ошибок Next.js.
