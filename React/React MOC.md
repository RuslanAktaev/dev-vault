---
tags: [moc, react]
related: []
---
# React MOC

- [[Virtual DOM]] — идея: render → reconciliation → commit, `key`, почему VDOM не «быстрее DOM».
- [[Fiber и реконсиляция]] — элемент, файбер, реконсилер, рендерер; что хранит файбер, два дерева, ререндер, bailout.
- [[setState и хуки]] — что делает `setState`, когда выполнится render, батчинг, хуки в `memoizedState`.
- [[Transitions]] — `startTransition`, `useTransition`, `useDeferredValue`: несрочные обновления, прерываемый render, кто оборачивает за тебя.
- [[Rehydration]] — два смысла: гидрация SSR-разметки (и mismatch) и восстановление состояния стора.

## База к собеседованию

- [[Рендер и key]] — три причины ререндера, render / commit / paint, композиция вместо `memo`, `key` и сброс state.
- [[Эффекты]] — `useEffect` против `useLayoutEffect`, зависимости и stale closure, гонка запросов, когда эффект не нужен, `useEffectEvent`.
- [[StrictMode и Activity]] — двойной setup → cleanup → setup в dev, скрытие без размонтирования.
- [[Мемоизация и React Compiler]] — `memo`, `useCallback`, `useMemo`, компилятор и как его включить, Profiler.
- [[Context]] — сравнение `value` по ссылке, `useMemo` и разделение state и actions.
- [[Actions и оптимистичный UI]] — Action и transition, `<form action>`, `useActionState`, `useOptimistic`.
- [[Формы]] — controlled и uncontrolled, React Hook Form.
- [[useRef и useReducer]] — ref против state, ref как проп, `useImperativeHandle`, когда редьюсер.
- [[Кастомные хуки]] — `useUser` с отменой, `usePrevious`, `useDebounce`, `useThrottle`.
- [[Suspense, lazy и use]] — fallback и transition, code splitting, `use(promise)`.
- [[Error Boundaries]] — что ловит и что нет, почему класс.
- [[Паттерны компонентов]] — HOC, render props, compound components, порталы.
- [[useSyncExternalStore]] — подписка на внешний стор и браузерный API, правила снимка.

## Состояние и данные

- [[Redux Toolkit]] — что держать в сторе, `createSlice` и Immer, `configureStore` с типами, `useSelector` и `useDispatch`.
- [[Побочные эффекты в Redux Toolkit]] — `createAsyncThunk`, `extraReducers` и матчеры, listener middleware: кто запускает, кто слушает.
- [[RTK Query]] — серверное состояние: кэш по аргументам, подписки, теги, когда уходит запрос, ручное обновление кэша.
- [[TanStack Query]] — ключи и префиксы, `staleTime` и `gcTime`, мутации с откатом, сравнение с RTK Query.

Server Components и Server Actions — в [[App Router и Server Components]] и [[Server Actions]].
