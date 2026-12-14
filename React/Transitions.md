---
tags: [react]
related: ["[[setState и хуки]]", "[[Fiber и реконсиляция]]", "[[Навигация в App Router]]", "[[Мемоизация и React Compiler]]", "[[Actions и оптимистичный UI]]", "[[Suspense, lazy и use]]"]
---
# Transitions

📖 [startTransition](https://react.dev/reference/react/startTransition) · [useTransition](https://react.dev/reference/react/useTransition) · [useDeferredValue](https://react.dev/reference/react/useDeferredValue)

**Определение.** `startTransition` помечает обновления состояния как несрочные. React рендерит их прерываемо и в первую очередь обрабатывает срочные обновления, например ввод. Что считать несрочным, решает разработчик: React сам не знает, какое обновление тяжёлое.

## Зачем

JS однопоточный: пока идёт render, браузер не обрабатывает ввод. До React 18 render нельзя было прервать, и тяжёлый список на каждую букву подвешивал поле ввода.

С transition:
- React рендерит кусками примерно по 5 мс и между ними отдаёт управление браузеру;
- пришло срочное обновление — недоделанный render выбрасывается, сначала срочное, потом transition заново с актуальными данными;
- пока render не закончен, на экране старый UI, а не наполовину новый.

```jsx
function onChange(e) {
  setQuery(e.target.value);       // срочно: поле сразу показывает букву
  startTransition(() => {
    setFilter(e.target.value);    // несрочно: тяжёлый список
  });
}
```

## Что это изнутри

📖 [The function I pass to startTransition executes immediately](https://react.dev/reference/react/useTransition#the-function-i-pass-to-starttransition-executes-immediately)

Обычная функция из `react`. На время вызова твоей функции ставит глобальный признак «идёт transition» (в React 19 — `ReactSharedInternals.T`), вызывает её синхронно и снимает признак. `setState`, выбирая lane, смотрит на признак: стоит — несрочная lane, нет — по типу события.

Отсюда «обновление внутри `startTransition`» — это `setState`, вызванный **синхронно**, пока выполняется переданная функция:

```jsx
startTransition(() => {
  setFilter(v);                        // ✅ transition
  setTimeout(() => setSort('asc'), 0); // ❌ вызовется позже, признак уже снят
});
```

## `useTransition`

📖 [Displaying a pending visual state](https://react.dev/reference/react/useTransition#displaying-a-pending-visual-state) · [React doesn't treat my state update after await as a Transition](https://react.dev/reference/react/useTransition#react-doesnt-treat-my-state-update-after-await-as-a-transition)

`const [isPending, startTransition] = useTransition()` — то же плюс `isPending`. Внутри: `setPending(true)` срочно, а `setPending(false)` в том же несрочном render, что и твои обновления, поэтому индикатор гаснет ровно когда готов новый UI.

React 19: можно передать `async`-функцию, `isPending` держится до её завершения. Но `setState` после `await` уже не transition, его снова оборачивают в `startTransition`.

## `useDeferredValue`

📖 [How is deferring a value different from debouncing and throttling?](https://react.dev/reference/react/useDeferredValue#how-is-deferring-a-value-different-from-debouncing-and-throttling)

Когда `setState` не твой (значение пришло из props), обернуть нечего. `useDeferredValue(query)` сначала отдаёт старое значение, а с новым рендерит в фоне с низким приоритетом. Механизм тот же.

## Transition против debounce

| | debounce | `useTransition` |
|---|---|---|
| Что делает | откладывает вызов на N мс | обновление сразу, но с низким приоритетом |
| Задержка | фиксированная, даже на быстром устройстве | нет, зависит от устройства |
| Прерывание | нет, начатый рендер блокирует поток | да |
| Нагрузка на сеть | снижает число запросов | не влияет |

- Transition не ускоряет рендер, объём работы тот же. Нужен под тяжёлый рендер или слабое устройство: сначала замерить.
- Значение самого text input внутри transition обновлять нельзя: `setQuery` вне `startTransition`, тяжёлый `setList` внутри.
- `useDeferredValue` даёт выигрыш, только если тяжёлый список — отдельный компонент в `memo` (или под компилятором). Признак «список догоняет» — `query !== deferredQuery`.
- Debounce и transition решают разные задачи и совместимы.

## Кто оборачивает за тебя

- **Next.js App Router**: навигация через `<Link>` и `router.push` — transition. Старая страница видна, пока грузится новая.
- **Actions в React 19**: функция в `<form action={...}>` выполняется как transition.
- **Suspense**: если обновление в transition приостановилось на загрузке, React оставляет старый UI вместо fallback.

В своём коде (фильтры, поиск, тяжёлые вкладки) оборачивать нужно самому.

## Частые ошибки понимания
- **«Это debounce».** Функция вызывается сразу, обновление ставится в очередь сразу. Меняется только приоритет render, задержки нет.
- **«Ускоряет `fetch` внутри».** Transition помечает `setState`, а не произвольный код.
- **«Можно обернуть `setState` controlled-инпута».** Ввод должен быть срочным, иначе поле будет отставать.
- **«`setState` после `await` тоже в transition».** Признак снят, когда функция дошла до `await`.

### Самопроверка
- Чем transition отличается от debounce?
- Почему `setState` в `setTimeout` внутри `startTransition` срочный?
- Как `isPending` узнаёт, что новый UI готов?
- Когда нужен `useDeferredValue`, а не `startTransition`?

## Связи
- [[setState и хуки]] — `startTransition` меняет lane, которую получает обновление из `setState`.
- [[Fiber и реконсиляция]] — прерываемый render и приоритеты по lanes, ради которых обход файберов сделан циклом.
- [[Навигация в App Router]] — навигация идёт как transition: старая страница видна, пока не готова новая, а `useTransition` даёт индикатор.
- [[Мемоизация и React Compiler]] — `useDeferredValue` помогает, только если тяжёлая часть в `memo` или под компилятором.
- [[Actions и оптимистичный UI]] — Action — функция внутри transition; на них построены формы, `useActionState`, `useOptimistic`.
- [[Suspense, lazy и use]] — обновление в transition не прячет уже показанный контент за fallback.
