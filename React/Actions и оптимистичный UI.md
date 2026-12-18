---
tags: [react]
related: ["[[Transitions]]", "[[Формы]]", "[[Server Actions]]", "[[RTK Query]]", "[[TanStack Query]]"]
---
# Actions и оптимистичный UI

**Определение.** **Transition** — режим, в котором React выполняет несрочное обновление и следит за его завершением. **Action** — функция, выполняемая внутри transition, в том числе async. На Actions в React 19 построены `<form action>`, `useActionState` и `useOptimistic`.

- В Action попадают вручную (`startTransition(async () => {...})`) или через Action-проп (`<form action={fn}>`), тогда React оборачивает сам.
- React сам вызывает функцию и получает её промис: пока он не завершён, transition идёт. `set`-вызовы после `await` оборачивают в `startTransition` повторно.
- Что даёт transition форме: встроенный `isPending`, согласованные обновления, прерываемый рендер после ответа, основа для `useOptimistic`.

## form action

📖 [form](https://react.dev/reference/react-dom/components/form) · [useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)

- React вызывает `fn(formData)` с полями, у которых есть `name`. Не нужны `onSubmit`, `preventDefault` и пары `value`/`onChange`.
- Pending доступен потомкам через `useFormStatus`. Ошибки уходят в ближайший Error Boundary.
- После успеха неуправляемые поля сбрасываются. Чтобы сохранить ввод при ошибке, верни значения из action и подставь в `defaultValue`.

## useActionState

📖 [useActionState](https://react.dev/reference/react/useActionState)

```jsx
async function updateName(prevState, formData) {
  const name = formData.get('name');
  if (!name) return { error: 'Name is required' };
  await api.updateName(name);
  return { error: null };
}

const [state, submitAction, isPending] = useActionState(updateName, { error: null });
// <form action={submitAction}> ... {state.error}
```

- `state` — сначала начальное, потом то, что вернул action. `prevState` — состояние на момент вызова; не нужен — всё равно объявляют `(_prev, formData)`.
- Вызовы идут по очереди, каждый получает результат предыдущего. `isPending` свой у каждого экземпляра.
- Вне `<form action>` вызывать внутри `startTransition`, иначе ошибка в dev.
- Польза — не писать `setIsLoading(true)` и `finally`.

## useOptimistic

📖 [useOptimistic](https://react.dev/reference/react/useOptimistic)

```jsx
const [optimisticName, setOptimisticName] = useOptimistic(name);

async function submitAction(formData) {
  const newName = formData.get('name');
  setOptimisticName(newName);                // 1. сразу показали
  const updated = await updateName(newName); // 2. ждём сервер
  startTransition(() => action(updated));    // 3. кладём реальное значение
}
```

| Момент | `name` (реальное) | `optimisticName` (на экране) |
|---|---|---|
| До отправки | Alice | Alice |
| Сервер отвечает | Alice | Bob |
| Ответ пришёл, state обновлён | Bob | Bob |
| Ошибка, state не менялся | Alice | Alice |

- Откат не пишется руками: наложение живёт, пока идёт Action, и исчезает по его завершении при любом результате. Итог решает реальный state.
- Успешный запрос без обновления реального state — на экране вернётся старое значение.
- `setOptimistic` — только внутри Action, до `await`. Вне Action значение сразу откатывается.
- Аргумент хука — реальное значение на каждом рендере, а не начальное. Источник любой: `useState`, проп, стор, результат `useActionState`.
- Оптимистичное видно только там, где читают `optimisticValue`.
- Для списков — редьюсер: `useOptimistic(todos, (cur, t) => [...cur, t])`.

**Вместе.** Обёртка `formAction` сначала вызывает `setOptimistic`, потом `dispatchAction` из `useActionState`. Оптимистичное значение ставят в обёртке, а не в action: вызовы `dispatchAction` идут по очереди, и при быстром втором нажатии обновление появилось бы с задержкой. Хуки друг о друге не знают: связаны общим Action и тем, что `state` передан в `useOptimistic`.

## Частые ошибки понимания
- **«`useActionState` создаёт transition».** Transition даёт `<form action>` или `startTransition`, хук только возвращает функцию.
- **«`setState` после `await` остаётся в transition».** Его оборачивают повторно.
- **«Откат `useOptimistic` пишут в `catch`».** Наложение исчезает само по завершении Action.

### Самопроверка
- Что такое Action и как в него попасть?
- Какие три значения возвращает `useActionState` и что приходит в `prevState`?
- Почему после неудачного запроса `useOptimistic` показывает старое значение без кода отката?
- Где ставить `setOptimistic`, когда он вместе с `useActionState`?

## Связи
- [[Transitions]] — Action — это функция внутри transition.
- [[Формы]] — `<form action>` и `FormData` вместо controlled-полей.
- [[Server Actions]] — action формы часто серверная функция, ожидаемые ошибки она возвращает в `state`.
- [[RTK Query]] — оптимистичные обновления на уровне кэша запросов.
- [[TanStack Query]] — оптимистичное обновление в кэше запросов через `onMutate` с откатом в `onError`.
