---
tags: [react]
related: ["[[Redux Toolkit]]", "[[RTK Query]]", "[[Идемпотентность и чистые функции]]"]
---
# Побочные эффекты в Redux Toolkit

📖 [Side Effects Approaches](https://redux.js.org/usage/side-effects-approaches)

**Зачем.** Редьюсер — чистая функция: по состоянию и экшену сразу возвращает новое состояние. Запросы и запись в хранилище в нём делать нельзя, их выносят в thunk или listener middleware.

| Задача | Инструмент |
|---|---|
| Запустить асинхронную операцию явно | thunk (`createAsyncThunk`), через `dispatch` |
| Изменить состояние в ответ на экшен | `extraReducers` в слайсе |
| Выполнить эффект в ответ на экшен | listener middleware |

Thunk экшены **не слушает**: он выполняется один раз, когда его задиспатчили.

## createAsyncThunk

📖 [createAsyncThunk](https://redux-toolkit.js.org/api/createAsyncThunk#unwrapping-result-actions)

- `createAsyncThunk(typePrefix, payloadCreator)`. Первый аргумент — **строка-префикс** (`'users/fetchAll'`), не экшен. Второй — async-функция, получает параметры вызова и `thunkAPI` (`dispatch`, `getState`, `rejectWithValue`, `signal`).
- Из префикса собираются три типа: `…/pending`, `…/fulfilled` (результат в `action.payload`), `…/rejected` (ошибка в `action.error`). При `dispatch` thunk сам отправляет `pending`, запускает функцию и по итогу шлёт `fulfilled` или `rejected`.
- `.unwrap()` у промиса возвращает данные или бросает ошибку.
- По сути обёртка над ручным thunk с `try/catch`. Для серверных данных при [[RTK Query]] или [[TanStack Query]] почти не нужен: кеш и флаги там из коробки. Остаётся для не-HTTP операций (чтение хранилища на старте, цепочки шагов).

## extraReducers и матчеры

📖 [extraReducers](https://redux-toolkit.js.org/api/createSlice#extrareducers) · [Matching Utilities](https://redux-toolkit.js.org/api/matching-utilities)

- `extraReducers` — реакция слайса на экшены, которых нет в его `reducers`: экшены thunk'а, другого слайса (`logout` очищает корзину), `createAction`. Внутри тот же Immer.
- `addCase(криэйтор, редьюсер)` — один конкретный экшен. `addMatcher(матчер, редьюсер)` — экшены по условию.
- **Экшен** — объект `{ type, payload }`. **Криэйтор** — функция, создающая экшен: «что отправить». **Матчер** — `(action) => boolean`: «на что реагировать». У матчера нет одного типа, поэтому в `addCase` он не подходит.
- Готовые матчеры: `isAnyOf`, `isAllOf`, `isPending`, `isFulfilled`, `isRejected`; у эндпоинтов RTK Query — `matchPending`, `matchFulfilled`, `matchRejected`.

```ts
// users/slice.ts
export const fetchUsers = createAsyncThunk('users/fetchAll', async () => {
  const response = await fetch('/api/users')
  if (!response.ok) throw new Error('Failed to fetch users')
  return (await response.json()) as User[]
})

type UsersState = { entities: User[]; status: 'idle' | 'loading' | 'failed'; error: string | null }
const initialState: UsersState = { entities: [], status: 'idle', error: null }

const usersSlice = createSlice({
  name: 'users',
  initialState,
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.status = 'loading'
        state.error = null
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.status = 'idle'
        state.entities = action.payload // то, что вернула функция thunk'а
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.error.message ?? 'Unknown error'
      })
  },
})
export default usersSlice.reducer

// store.ts
import usersReducer from './users/slice'
export const store = configureStore({ reducer: { users: usersReducer } })
export type RootState = ReturnType<typeof store.getState>
export type AppDispatch = typeof store.dispatch

// UsersList.tsx
export function UsersList() {
  const { entities, status, error } = useSelector((state: RootState) => state.users)
  const dispatch = useDispatch<AppDispatch>() // без AppDispatch thunk не пройдёт по типам
  useEffect(() => {
    dispatch(fetchUsers())
  }, [dispatch])
  if (status === 'loading') return <p>Загрузка...</p>
  if (status === 'failed') return <p>Ошибка: {error}</p>
  return <ul>{entities.map((u) => <li key={u.id}>{u.name}</li>)}</ul>
}
```

Чужой экшен: слайс `cart` импортирует `logout` из `auth` и в `extraReducers` пишет `addCase(logout, (state) => { state.items = [] })`. После `dispatch(logout())` срабатывают оба слайса.

## Listener middleware

📖 [createListenerMiddleware](https://redux-toolkit.js.org/api/createListenerMiddleware)

- Запускает эффект в ответ на экшен **после** того, как редьюсеры его обработали и состояние обновилось. `effect` может быть async, в нём можно делать запросы и `listenerApi.dispatch(...)`.
- Условие срабатывания — ровно одно из четырёх: `type`, `actionCreator`, `matcher`, `predicate(action, currentState, previousState)`. У каждого RTK-криэйтора есть `.match`, поэтому `actionCreator: x` — то же, что `matcher: x.match`.
- Один экземпляр `createListenerMiddleware()` на стор, слушателей (`startListening`) сколько угодно, обычно раскладывают по фичам.
- Подключается через **`.prepend(...)`**: ему могут приходить экшены с функциями, поэтому он стоит до проверки сериализуемости. Вместе с RTK Query: `getDefaultMiddleware().prepend(listenerMiddleware.middleware).concat(api.middleware)`.

```ts
// listeners.ts — один экземпляр на весь стор
import { createListenerMiddleware } from '@reduxjs/toolkit'
import { setCredentials, logout } from './auth/slice'

export const listenerMiddleware = createListenerMiddleware()

listenerMiddleware.startListening({
  actionCreator: setCredentials,
  effect: async (action) => {
    await secureStorage.setItem('token', action.payload.token) // Secure Store, MMKV, cookie…
  },
})
listenerMiddleware.startListening({
  actionCreator: logout,
  effect: async () => {
    await secureStorage.removeItem('token')
  },
})

// store.ts
import authReducer from './auth/slice'
import { listenerMiddleware } from './listeners'
export const store = configureStore({
  reducer: { auth: authReducer },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().prepend(listenerMiddleware.middleware),
})

// LoginForm.tsx
dispatch(setCredentials({ user, token })) // редьюсер запишет данные, потом слушатель сохранит токен
```

**Формулировка для собеса:** «`createAsyncThunk` отправляет `pending`, `fulfilled` и `rejected`, а слайс ловит их в `extraReducers`. Серверные данные у нас в RTK Query, Redux держит только `auth`. Для эффектов по экшенам — listener middleware».

## Частые ошибки понимания
- **«`createAsyncThunk` принимает экшен».** Первый аргумент — строка-префикс.
- **«Thunk слушает экшены».** Слушают слайс (`extraReducers`) и listener middleware.
- **`matchFulfilled` в `addCase`.** Матчер передают в `addMatcher`.
- **Эффект в редьюсере** (запрос, запись в хранилище). Редьюсер должен оставаться чистым.

### Самопроверка
- Напиши `fetchUsers` через `createAsyncThunk` от слайса до компонента.
- Чем отличаются экшен, экшен-криэйтор и матчер?
- Как сохранить токен в хранилище после `setCredentials` и почему не в редьюсере?
- Почему listener middleware подключают через `prepend`?

## Связи
- [[Redux Toolkit]] — слайс, стор и `AppDispatch`, без которого `dispatch` не примет thunk.
- [[RTK Query]] — матчеры эндпоинтов (`matchFulfilled`) ловят в `extraReducers`; его middleware подключается после listener middleware.
- [[Идемпотентность и чистые функции]] — редьюсер обязан быть чистым, поэтому всё нечистое выносят в thunk и слушатели.
