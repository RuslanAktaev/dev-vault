---
tags: [react]
related: ["[[Fiber и реконсиляция]]", "[[Closures]]", "[[Event Loop]]", "[[Fabric]]", "[[Reanimated]]", "[[Transitions]]", "[[useRef и useReducer]]"]
---
# setState и хуки

📖 [useState: setState](https://react.dev/reference/react/useState#setstate)

**Определение.** `setState` не рендерит и не вызывает компонент. Он кладёт обновление в очередь хука, помечает файбер и планирует render. Сам хук — объект в связном списке файбера, а вызов `useState()` в компоненте — запрос «дай хук номер N моего файбера».

## Что происходит при вызове `setState`

📖 [Setting state triggers renders](https://react.dev/learn/state-as-a-snapshot#setting-state-triggers-renders) · [setState caveats](https://react.dev/reference/react/useState#setstate-caveats)

Пример: дерево `App → { Sidebar, Layout → Counter }`, в `Counter` вызвали `setCount(4)`.

1. **Обновление кладётся в очередь хука.** Значение не меняется сразу: в `queue` хука записывается «поставить 4». Применится при следующем вызове `Counter`, когда `useState` прочитает очередь.
2. **Ставятся метки.** На `Counter` — lane: «у меня есть работа» и насколько срочная (клик срочный, `startTransition` — нет). На предков `Layout` и `App` — `childLanes`: «ниже есть работа». Render идёт от корня по меткам: в `App` и `Layout` только спускается, не вызывая их, `Sidebar` без меток пропускает целиком, `Counter` вызывает. Метки — указатели к нужному компоненту, а не команда перерисовать родителей.
3. **Render планируется, а не запускается.** Несколько `setState` в одном обработчике дают один render — батчинг.

**Eager bailout.** Если других ожидающих обновлений нет, React может сразу сравнить новое значение со старым через `Object.is` и не планировать render вообще. Срабатывает не всегда, полагаться на это нельзя.

## Когда выполнится render

📖 [React batches state updates](https://react.dev/learn/queueing-a-series-of-state-updates#react-batches-state-updates) · [startTransition](https://react.dev/reference/react/startTransition)

| Откуда обновление | Когда render |
|---|---|
| Дискретное событие: клик, ввод | В конце обработчика, микрозадачей |
| Таймеры, сеть, прочее | Отдельной макрозадачей через Scheduler React |
| `startTransition`, `useDeferredValue` | С низким приоритетом, render прерываемый |

**Батчинг** с React 18 автоматический везде, включая `setTimeout`, промисы и нативные обработчики: несколько `setState` подряд дают один render.

## `count` — константа рендера

📖 [State as a snapshot](https://react.dev/learn/state-as-a-snapshot#rendering-takes-a-snapshot-in-time) · [Updating state based on the previous state](https://react.dev/reference/react/useState#updating-state-based-on-the-previous-state)

Каждый рендер — отдельный вызов функции компонента, и `count` в нём — значение из этого рендера, захваченное замыканием.

```js
setCount(count + 1);
setCount(count + 1);  // итог +1, а не +2: оба раза count одинаковый
setCount(c => c + 1); // апдейтер получает актуальное значение из очереди
```

## Хуки живут в файбере

📖 [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks) · [State is tied to a position in the tree](https://react.dev/learn/preserving-and-resetting-state#state-is-tied-to-a-position-in-the-tree)

- Вызов `useState()` ничего не хранит, он читает хук по порядковому номеру из файбера.
- Реальное хранилище — объект хука в связном списке `fiber.memoizedState`: `memoizedState` (значение), `queue` (обновления), `next` (следующий хук).
- `setState` — диспетчер, привязанный замыканием к конкретному файберу и его очереди. Поэтому его можно передавать куда угодно, и он стабилен между рендерами.
- Хуки сопоставляются **по позиции** в списке. Вызов в `if` или цикле сдвигает порядок, и состояния перепутаются. Отсюда правила хуков.
- Состояние переживает ререндеры, потому что лежит в файбере, а не в функции компонента.

**Как выглядит список.** Отдельного объекта «список» нет: хуки — объекты, каждый ссылается на следующий через `next`, файбер знает только первый.

```js
// useState(0), useRef(null), useEffect(...)
fiber.memoizedState = {
  memoizedState: 0, queue: { ... },                  // useState
  next: {
    memoizedState: { current: null },                // useRef
    next: { memoizedState: /* эффект */, next: null } // useEffect
  }
};
```

На mount каждый вызов хука создаёт объект и добавляет его в конец, на update — берёт текущий и сдвигается на `next`.

| Хук | Что в его `memoizedState` |
|---|---|
| `useState`, `useReducer` | значение, плюс `queue` с обновлениями |
| `useRef` | `{ current }`, один объект на всю жизнь компонента. Смена `current` не вызывает render: в очередь ничего не попадает |
| `useMemo` / `useCallback` | значение или функция и массив зависимостей для сравнения |
| `useEffect` | функция, cleanup, зависимости |

`useContext` в список не попадает: своего состояния нет, значение читается из ближайшего провайдера.

## Частые ошибки понимания
- **«`setState` сразу перерисовывает».** Он только ставит обновление в очередь и планирует render.
- **«После `setState` переменная обновится».** В текущем рендере `count` — константа. Новое значение будет в следующем вызове компонента.
- **«`childLanes` перерисовывает родителей».** Это навигация для render, родители без своих обновлений делают bailout.
- **«Состояние хранится в функции компонента».** В файбере. Функция вызывается заново каждый рендер.
- **«Хук можно вызвать в условии, если условие стабильно».** Правило о порядке вызовов; линтер требует безусловных вызовов.

## Связи
- [[Fiber и реконсиляция]] — файбер, `memoizedState`, `lanes`, render и commit.
- [[Closures]] — `count` внутри рендера — значение, захваченное замыканием. Stale closure в эффектах.
- [[Event Loop]] — render после клика идёт микрозадачей, после таймера — макрозадачей через Scheduler.
- [[Fabric]] — в React Native цепочка от `setState` продолжается через JSI в Shadow Tree.
- [[Reanimated]] — shared value в отличие от `useState` не вызывает ререндер.
- [[Transitions]] — `startTransition` меняет lane, которую получает обновление из `setState`.
- [[useRef и useReducer]] — когда ref вместо state и когда редьюсер вместо `useState`.
