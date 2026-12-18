---
tags: [react]
related: ["[[Побочные эффекты в Redux Toolkit]]", "[[RTK Query]]", "[[Context]]", "[[useSyncExternalStore]]", "[[TanStack Query]]"]
---
# Redux Toolkit

📖 [createSlice](https://redux-toolkit.js.org/api/createSlice) · [configureStore](https://redux-toolkit.js.org/api/configureStore) · [TypeScript Quick Start](https://redux.js.org/tutorials/typescript-quick-start#define-typed-hooks)

**Определение.** Официально рекомендованный способ писать Redux: тот же Redux, но без бойлерплейта (строковые константы, экшен-криэйторы, `switch`, ручное копирование состояния).

**Что где живёт.** Глобальный стор — для общего клиентского состояния: сессия, токен, роль, права. Серверные данные — в кеше запросов ([[RTK Query]], [[TanStack Query]]), иначе стор дублирует кеш. Локальное состояние — в компонентах.

## Слайс

📖 [Writing Reducers with Immer](https://redux-toolkit.js.org/usage/immer-reducers)

- `createSlice({ name, initialState, reducers })`. `name` — префикс типов экшенов (`auth/logout`).
- Возвращает два объекта для разных мест: **`slice.reducer`** — в стор, **`slice.actions`** — в компоненты. Экшен-криэйторы генерируются из имён функций в `reducers`, сами редьюсеры пишешь ты.
- **Immer.** В редьюсер приходит прокси-драфт, поэтому можно писать `state.value += 1`: Immer строит из изменений новый неизменяемый объект. Правило: либо мутировать драфт, либо вернуть новое значение, не оба сразу. Тот же Immer в `updateQueryData` у RTK Query; в `setQueryData` у TanStack Query его нет.
- Данные экшена — `action.payload`, тип `PayloadAction<T>`. `dispatch(setCredentials({ user, token }))` — весь объект становится `payload`.
- `initialState` типизируют явно, иначе TS выведет `user: null` и присвоить `User` будет нельзя.
- `extraReducers` — реакция на чужие экшены, см. [[Побочные эффекты в Redux Toolkit]].

## Стор и хуки

- `configureStore({ reducer: { auth: authReducer } })`: поле `reducer` (не `reducers`), ключ становится куском состояния `state.auth`.
- Типы выводятся из стора: `RootState = ReturnType<typeof store.getState>`, `AppDispatch = typeof store.dispatch`. `RootState` ловит опечатки в селекторах (`state.user` вместо `state.auth.user`), `AppDispatch` позволяет диспатчить thunk. Хуки оборачивают один раз: `useSelector.withTypes<RootState>()`, `useDispatch.withTypes<AppDispatch>()`.
- `<Provider store={store}>` один раз на корне. Хуки берут стор из контекста, но обновления приходят по подписке: `useSelector` перерисовывает компонент, только когда изменился выбранный кусок.
- `useSelector((state) => state.auth.user)` — селектор получает всё состояние. Повторяющиеся выносят в функцию рядом со слайсом (`selectUser`), производные данные — `createSelector`.
- `dispatch(logout())` — в `dispatch` передают **экшен**, результат вызова криэйтора.

```ts
// auth/slice.ts
type AuthState = { user: User | null; token: string | null }
const initialState: AuthState = { user: null, token: null }

const slice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    setCredentials: (state, action: PayloadAction<{ user: User; token: string }>) => {
      state.user = action.payload.user
      state.token = action.payload.token
    },
    logout: (state) => {
      state.user = null
      state.token = null
    },
  },
})
export const { reducer } = slice                         // в стор
export const { setCredentials, logout } = slice.actions  // в компоненты

// store.ts
export const store = configureStore({ reducer: { auth: reducer } })
export type RootState = ReturnType<typeof store.getState>
export type AppDispatch = typeof store.dispatch

// App.tsx
<Provider store={store}><Main /></Provider>

// Main.tsx
export function Main() {
  const user = useSelector((state: RootState) => state.auth.user)
  const dispatch = useDispatch()
  return (
    <div>
      <p>{user?.name}</p>
      <button onClick={() => dispatch(logout())}>Logout</button>
    </div>
  )
}
```

## Частые ошибки понимания
- **`dispatch(logout)`.** Передан сам криэйтор, а не экшен; нужно `dispatch(logout())`.
- **`state.user`, когда слайс подключён под `auth`.** Путь — `state.auth.user`; без `RootState` опечатка пройдёт молча.
- **`payload` без `PayloadAction`.** Тип `any`, TS ничего не проверит.
- **Путать, что куда.** `slice.reducer` — в стор, `slice.actions` — в компоненты.
- **Класть серверные данные в слайс.** Это работа кеша запросов.

### Самопроверка
- Напиши слайс `auth`, стор с типами и компонент с кнопкой Logout.
- Почему в редьюсере можно писать `state.x = 1` и что нельзя делать одновременно с этим?
- Чем `Provider` Redux отличается от обычного контекста по ререндерам?

## Связи
- [[Побочные эффекты в Redux Toolkit]] — редьюсер чистый, эффекты уходят в thunk и listener middleware, а реакция на чужие экшены — в `extraReducers`.
- [[RTK Query]] — серверные данные живут в его кеше, который подключается к тому же стору рядом со слайсами.
- [[Context]] — `Provider` передаёт стор через контекст, но потребители не перерисовываются все разом: обновления идут по подписке.
- [[useSyncExternalStore]] — на нём построен `useSelector` в react-redux: стор — внешний источник с подпиской.
- [[TanStack Query]] — кэш серверных данных без Redux; с ним в сторе остаётся только клиентское состояние.
