---
tags: [react]
related: ["[[Event Loop]]", "[[Rehydration]]", "[[Nx монорепа]]", "[[Идемпотентность и чистые функции]]", "[[Actions и оптимистичный UI]]", "[[Redux Toolkit]]", "[[Побочные эффекты в Redux Toolkit]]", "[[TanStack Query]]"]
---
# RTK Query

📖 [RTK Query overview](https://redux-toolkit.js.org/rtk-query/overview)

**Определение.** Слой загрузки и кэширования серверных данных поверх Redux Toolkit. Описываешь эндпоинты, а RTK Query сам генерирует хуки, редьюсер и middleware с кэшем.

## Ключевые понятия

📖 [Cache behavior](https://redux-toolkit.js.org/rtk-query/usage/cache-behavior) · [Automated re-fetching (tags)](https://redux-toolkit.js.org/rtk-query/usage/automated-refetching#selectively-invalidating-lists) · [Queries](https://redux-toolkit.js.org/rtk-query/usage/queries#frequently-used-query-hook-return-values)

- `createApi({ baseQuery, endpoints })`. `baseQuery` обязателен (обычно `fetchBaseQuery({ baseUrl })`, можно свой над axios). `builder.query` — чтение, `builder.mutation` — изменение. Хуки по имени: `use<Имя>Query`, `use<Имя>Mutation`. Обычно один api на смысловую область.
- **Кэш-ключ = эндпоинт + сериализованные аргументы.** `getUser(1)` и `getUser(2)` — разные записи, одинаковые аргументы — одна запись на все хуки.
- **Подписки.** Каждый компонент с хуком — подписчик. Когда подписчиков нет, запись удаляется через `keepUnusedDataFor` (по умолчанию 60 с, задаётся на api или эндпоинт).
- **Дедупликация.** Десять компонентов с одним запросом → один сетевой запрос.
- **Теги.** `providesTags` на query, `invalidatesTags` на mutation, типы объявляют в `tagTypes`. Тег только с типом инвалидирует весь тип, с типом и `id` — точное совпадение; для списков виртуальный `id: 'LIST'`. Запись с подписчиками перезапрашивается, **без подписчиков — удаляется**.
- `isLoading` — первая загрузка без данных. `isFetching` — любой запрос, включая рефетч. При смене аргументов `data` держит прошлый результат (даже от старых аргументов), `currentData` — только для текущих (пока грузится, `undefined`). `data` + `isFetching` — оставить старое и приглушить; `currentData` — скелетон без чужих данных.
- `skip: true` или `skipToken` — не запрашивать, пока нет параметра (состояние `isUninitialized`).
- `selectFromResult` — точечные ререндеры.

## Подключение к стору

```ts
export const api = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  tagTypes: ['Todo'],
  endpoints: (builder) => ({
    getTodos: builder.query<Todo[], void>({
      query: () => 'todos',
      providesTags: ['Todo'],
    }),
    addTodo: builder.mutation<Todo, NewTodo>({
      query: (body) => ({ url: 'todos', method: 'POST', body }),
      invalidatesTags: ['Todo'],
    }),
  }),
})
export const { useGetTodosQuery, useAddTodoMutation } = api

export const store = configureStore({
  reducer: { [api.reducerPath]: api.reducer, auth: authReducer }, // кеш в state.api рядом со слайсами
  middleware: (getDefaultMiddleware) => getDefaultMiddleware().concat(api.middleware),
})
setupListeners(store.dispatch) // только для refetchOnFocus / refetchOnReconnect
```

Без `api.reducer` и `api.middleware` кеш, теги и поллинг не работают. `concat` к `getDefaultMiddleware()` — чтобы не потерять стандартные мидлвары.

## Когда уходит запрос

📖 [Refreshing cached data](https://redux-toolkit.js.org/rtk-query/usage/cache-behavior#refreshing-cached-data) · [Conditional fetching](https://redux-toolkit.js.org/rtk-query/usage/conditional-fetching)

- Триггеры: смена аргументов (для них нет записи), `skip` из `true` в `false`, `refetch`, инвалидация тегов, `pollingInterval` (по умолчанию `0`), `refetchOnFocus` / `refetchOnReconnect` (по умолчанию выключены), монтирование — только с `refetchOnMountOrArgChange`.
- Обычный ререндер запрос не запускает. Без подписчиков запросов нет.
- `refetchOnMountOrArgChange`: `false` (по умолчанию) — пока запись в кеше, не запрашивать; `true` — всегда; число `n` — если данные старше `n` секунд. Ближайший аналог `staleTime` из [[TanStack Query]], а `keepUnusedDataFor` — аналог `gcTime`.

## Ручное обновление кэша

📖 [Manual cache updates](https://redux-toolkit.js.org/rtk-query/usage/manual-cache-updates) · [selectInvalidatedBy](https://redux-toolkit.js.org/rtk-query/api/created-api/api-slice-utils#selectinvalidatedby) · [Streaming updates](https://redux-toolkit.js.org/rtk-query/usage/streaming-updates)

- В `onQueryStarted(arg, { dispatch, getState, queryFulfilled })`: `api.util.updateQueryData(endpoint, arg, draft => …)` правит существующую запись (Immer; нет записи — колбэк не выполнится) и возвращает патч с `undo()`.
- **Pessimistic** — после `await queryFulfilled`. **Optimistic** — до него, в `catch` вызвать `patch.undo()`.
- `api.util.upsertQueryData(endpoint, arg, value)` — создать или заменить запись готовым значением (ответом мутации).
- `api.util.selectInvalidatedBy(getState(), tags)` — все записи, которые затронули бы теги (`{ endpointName, originalArgs }`): так обновляют все закэшированные фильтры и страницы.
- `onCacheEntryAdded` с `await cacheDataLoaded` / `await cacheEntryRemoved` — WebSocket: стримить обновления в запись и закрыть соединение при её удалении.

## Мутации

📖 [Mutations](https://redux-toolkit.js.org/rtk-query/usage/mutations#shared-mutation-results)

- Вызов `update(params)` возвращает промис с `unwrap`, `abort`, `reset`. Без `unwrap()` ошибка не бросается, а приходит как `{ error }`, поэтому `await update(params).unwrap()` в `try/catch`.
- Результат мутации не кэшируется: состояние принадлежит вызову хука и сбрасывается при размонтировании (запрос при этом не отменяется). `fixedCacheKey` делит состояние мутации между компонентами.
- Связка со слайсом: `addMatcher(api.endpoints.login.matchFulfilled, (state, { payload }) => { state.token = payload.token })` в `extraReducers` слайса `auth` — после успешного логина токен попадает в стор без ручного `dispatch`.

## Где применяется

📖 [Server side rendering](https://redux-toolkit.js.org/rtk-query/usage/server-side-rendering) · [Persistence and rehydration](https://redux-toolkit.js.org/rtk-query/usage/persistence-and-rehydration)

Серверное состояние: списки, детали, CRUD. В Nx лежит в `data-access`-библиотеке, фичи используют хуки.

## Частые ошибки понимания
- Использовать его для клиентского состояния (открыта ли модалка, форма). Для этого есть slice или локальный state.
- Ждать, что мутация сама обновит список. Без тегов или ручного `updateQueryData` ничего не произойдёт.
- Путать `isLoading` и `isFetching` → при рефетче мигает скелетон. Показывать `data` от прошлых аргументов там, где нужен `currentData`.
- Ждать рефетча при монтировании, когда запись в кэше: по умолчанию его нет (`refetchOnMountOrArgChange: false`).
- Передавать в хук новый объект аргументов на каждом рендере. Сериализация стабильна, но лишние вычисления и вопросы к `skip` всё равно остаются.
- `unwrap()` у мутации: без него ошибка не бросается, а приходит в результате.

### Самопроверка
- Подключи api к стору со слайсом `auth`. Что сломается без `api.middleware`?
- Что произойдёт при инвалидации тега у записи без подписчиков?
- Optimistic update через `onQueryStarted`: где `updateQueryData`, где `undo()`?

## Связи
- [[Event Loop]] — запросы — промисы, обновления стора приходят в микротасках и тасках. Отсюда состояния `pending` / `fulfilled` и гонки.
- [[Rehydration]] — при SSR кэш RTK Query заполняется на сервере и восстанавливается на клиенте (`extractRehydrationInfo`). Также он может конфликтовать с redux-persist.
- [[Nx монорепа]] — API-слайсы живут в `data-access`, отделённые от UI.
- [[Идемпотентность и чистые функции]] — query соответствует safe и cacheable чтению, mutation не safe и требует инвалидации кеша; повторять мутацию безопасно только если она идемпотентна.
- [[Actions и оптимистичный UI]] — оптимистичный UI средствами React 19 без кэша запросов.
- [[Redux Toolkit]] — RTK Query живёт в том же сторе, что и обычные слайсы.
- [[Побочные эффекты в Redux Toolkit]] — `matchFulfilled` эндпоинта ловят через `addMatcher`; при listener middleware порядок `prepend(...).concat(api.middleware)`.
- [[TanStack Query]] — та же задача без Redux: ключи вместо тегов, `staleTime`/`gcTime` вместо `refetchOnMountOrArgChange`/`keepUnusedDataFor`.
