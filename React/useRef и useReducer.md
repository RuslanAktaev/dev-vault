---
tags: [react]
related: ["[[Формы]]", "[[Кастомные хуки]]", "[[setState и хуки]]"]
---
# useRef и useReducer

## useRef

📖 [Referencing a value with a ref](https://react.dev/reference/react/useRef#referencing-a-value-with-a-ref)

Возвращает объект `{ current }`, один и тот же на каждом рендере. Значение переживает ререндеры, а его изменение ререндер не вызывает.

| | Обычная переменная | `useRef` | `useState` |
|---|---|---|---|
| Переживает ререндер | нет | да | да |
| Изменение вызывает ререндер | нет | нет | да |

- Выбор ref или state — один вопрос: должно ли изменение обновить экран.
- Переменная вне компонента переживает рендеры, но общая для всех экземпляров; ref у каждого свой.
- `ref.current` не читают и не пишут в рендере (кроме ленивой инициализации `if (!ref.current) ref.current = ...`). В обработчиках и эффектах можно.
- Применения: id таймера, DOM-элемент, `AbortController`, предыдущее значение.

### ref как проп и useImperativeHandle

📖 [ref as a prop](https://react.dev/blog/2024/12/05/react-19#ref-as-a-prop) · [useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)

- React 19: `ref` приходит в функциональный компонент обычным пропом, `forwardRef` не нужен: `function MyInput({ ref }) { return <input ref={ref} /> }`. Раньше `ref` в props не попадал.
- `useImperativeHandle(ref, () => ({ focus() {...} }))` отдаёт родителю свой набор методов вместо DOM-узла. Нужен редко — ограничить то, что компонент раскрывает.

## useReducer

📖 [Comparing useState and useReducer](https://react.dev/learn/extracting-state-logic-into-a-reducer#comparing-usestate-and-usereducer)

- Лучше `useState`, когда логика обновления сложная и связанная, много обработчиков меняют state похоже, логику хочется вынести в чистую функцию: её можно тестировать, а в редьюсере видно, какое действие что изменило.
- Редьюсер `(state, action) => newState` не зависит от компонента и лежит вне его.
- Несколько `dispatch` подряд применяются по очереди, как функциональный апдейтер: три `dispatch({ type: 'inc' })` дают +3.
- `dispatch` стабилен, в зависимости эффекта его можно не писать.
- Redux — тот же паттерн с глобальным стором. Рекомендуемый способ — Redux Toolkit (`createSlice`, `configureStore`); `createStore` помечен deprecated, но работает.

## Частые ошибки понимания
- **«Изменил `ref.current` — экран обновится».** Ref ререндер не вызывает.
- **«Переменная вне компонента = ref».** Она общая для всех экземпляров.
- **«`forwardRef` нужен всегда».** С React 19 `ref` — обычный проп.

### Самопроверка
- Ref или state для id таймера? Для значения, которое видно на экране?
- Почему нельзя читать `ref.current` в рендере?
- Когда `useReducer` лучше `useState`?

## Связи
- [[Формы]] — uncontrolled-поле читают через ref.
- [[Кастомные хуки]] — `usePrevious` и `useThrottle` держат значения в ref.
- [[setState и хуки]] — у `useRef` в файбере один объект `{ current }`, очередь обновлений есть только у `useState` и `useReducer`.
