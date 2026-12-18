---
tags: [react]
related: ["[[RTK Query]]", "[[Redux Toolkit]]", "[[Actions и оптимистичный UI]]"]
---
# TanStack Query

📖 [Overview](https://tanstack.com/query/latest/docs/framework/react/overview) · [Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults)

**Определение.** Библиотека кэширования серверных данных без Redux. `QueryClient` хранит кэш и настройки, `QueryClientProvider` раздаёт его хукам. Запрос: `useQuery({ queryKey, queryFn })`, функцию загрузки пишешь сам. Центрального описания эндпоинтов нет: хуки пишут там, где нужны, обычно в обёртках (`useTodos`, `useAddTodo`).

## Ключ

📖 [Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)

- Массив, хэшируется в строку как `JSON.stringify` с сортировкой полей объектов: порядок полей и ссылки не важны, `undefined`-поля игнорируются. **Порядок элементов массива важен**: `['todos', 1]` ≠ `[1, 'todos']`.
- Только сериализуемое в JSON (без функций и классов).
- Параметры кладёшь в ключ сам (`['todos', filter]`), автоматически, как в RTK Query, они туда не попадают.
- Одинаковый ключ — одна запись на все хуки. Одновременное монтирование — один запрос.

## staleTime и gcTime

📖 [Caching](https://tanstack.com/query/latest/docs/framework/react/guides/caching)

- `staleTime` (по умолчанию `0`) — сколько данные свежие. Свежие запрос не вызывают, устаревшие показываются из кэша и обновляются фоном.
- `gcTime` (по умолчанию 5 минут, на сервере `Infinity`) — сколько запись живёт после ухода последнего компонента.
- Проверяются по очереди: есть ли запись (`gcTime`), потом свежая ли (`staleTime`).

Пример: `staleTime` 1 мин, `gcTime` 5 мин. Монтирование через 30 с — из кэша, без запроса. Через 2 мин — старые данные на экране и фоновый запрос. Через 10 мин — записи нет, загрузка с нуля (`isPending`).

## Когда уходит запрос

- Монтирование, если данные устарели (`refetchOnMount`), фокус окна (`refetchOnWindowFocus`), восстановление сети (`refetchOnReconnect`) — **всё включено по умолчанию**. Плюс `refetchInterval`, смена `queryKey`, `enabled` из `false` в `true`, `refetch`, инвалидация.
- Обычный ререндер запрос не запускает, без смонтированных компонентов запросов нет.
- Повторы при ошибке: 3 раза на клиенте с экспоненциальной задержкой, на сервере 0; у мутаций повторов нет.

## Флаги

📖 [Disabling Queries](https://tanstack.com/query/latest/docs/framework/react/guides/disabling-queries) · [placeholderData](https://tanstack.com/query/latest/docs/framework/react/guides/paginated-queries#better-paginated-queries-with-placeholderdata)

- `isPending` — нет данных; `isLoading` = `isPending && isFetching` (первая загрузка); `isRefetching` = `isFetching && !isPending`.
- `enabled: id != null` вместо `skip`.
- `placeholderData: keepPreviousData` оставляет прошлые данные при смене ключа, `isPlaceholderData` говорит, что на экране они.

## Инвалидация и ручной доступ к кэшу

📖 [Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation#query-matching-with-invalidatequeries) · [Filters](https://tanstack.com/query/latest/docs/framework/react/guides/filters) · [QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient)

- `invalidateQueries({ queryKey: ['todos'] })` — по **префиксу** ключа: активные перезапрашиваются сразу, остальные помечаются устаревшими. Роль тегов играет иерархия ключа: `['todos']` шире, чем `['todos', 1]`.
- Фильтры: `exact`, `type` (`active`/`inactive`/`all`), `stale`, `predicate`, `refetchType` (`none` — только пометить). Без аргументов — весь кэш.
- Один вызов — один префикс. Несвязанные области — несколько вызовов в `Promise.all` или `predicate`.
- `getQueryData`, `setQueryData(key, updater)` — **без Immer**, возвращать новый объект. `setQueriesData(filters, updater)` обновляет все существующие записи по префиксу. `cancelQueries` отменяет идущие запросы.
- `queryOptions({ queryKey, queryFn, staleTime })` собирает ключ и функцию в одном месте для `useQuery`, `useSuspenseQuery` и методов `queryClient`. Фабрика ключей (`todoKeys.list(filter)`) — соглашение, а не правило.

## Мутации

📖 [Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations#mutation-side-effects) · [Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates#via-the-cache)

- `useMutation({ mutationFn, onMutate, onSuccess, onError, onSettled })`, флаг загрузки — `isPending`.
- `mutate` — без промиса, `mutateAsync` — с промисом (для `try/catch`).
- Колбэки хука срабатывают на каждый вызов; переданные в `mutate(vars, { … })` — только для последнего вызова и пока компонент смонтирован.
- Аналог `onQueryStarted`: `onMutate` — до запроса, `onSuccess` — после, `onError` — `catch`, `onSettled` — `finally`. Промис из колбэка ожидается.
- То, что вернул `onMutate`, приходит третьим аргументом в `onError` и четвёртым в `onSettled` (`onMutateResult`, раньше `context`). Хранится отдельно для каждого вызова, поэтому две мутации подряд не затирают снимки.
- Связь мутации с ключами не декларативная, как `invalidatesTags`: её пишут в `onSuccess` обёртки-хука. `MutationCache` с глобальными колбэками — для общего (тост ошибки), не для инвалидации конкретных ключей.

```ts
export function useAddTodo() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: addTodo,
    onMutate: async (newTodo) => {
      await queryClient.cancelQueries({ queryKey: ['todos', 'list'] }) // чтобы запрос не затёр обновление
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos', 'list']) // снимок
      queryClient.setQueryData<Todo[]>(['todos', 'list'], (old) => [...(old ?? []), newTodo])
      return { previousTodos } // придёт в onError третьим аргументом
    },
    onError: (_err, _newTodo, onMutateResult) => {
      queryClient.setQueryData(['todos', 'list'], onMutateResult?.previousTodos) // откат
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos', 'list'] }), // синхронизация
  })
}

// обновить все закэшированные варианты списка (аналог selectInvalidatedBy + updateQueryData)
queryClient.setQueriesData<Todo[]>({ queryKey: ['todos', 'list'] }, (old) =>
  old ? old.filter((t) => t.id !== deletedId) : old,
)
```

Для апдейта существующей записи в `variables` достаточно id, а для добавления нужны данные новой записи: id у неё ещё нет.

## Сравнение с RTK Query

| | [[RTK Query]] | TanStack Query |
|---|---|---|
| Где кэш | Redux-стор (`api.reducer` + middleware) | `QueryClient` |
| Запрос | `createApi` + `baseQuery` | свой `queryFn` |
| Инвалидация | теги, массив в `invalidatesTags` | префикс ключа, вызов в `onSuccess` |
| Жизнь без подписчиков | `keepUnusedDataFor` 60 с | `gcTime` 5 мин |
| Рефетч при монтировании | нет (`refetchOnMountOrArgChange: false`) | да (`staleTime: 0`) |
| Фокус / сеть | выключены, нужен `setupListeners` | включены |
| Не запрашивать | `skip` / `skipToken` | `enabled: false` |
| Прошлые данные при смене аргументов | `data` (а `currentData` — только текущие) | `placeholderData: keepPreviousData` |
| Ручное обновление | `updateQueryData` с Immer | `setQueryData`, новый объект |

TanStack проще на старте (нет каркаса и подключения к стору), но структуру ключей и хуков выстраиваешь сам. RTK Query централизован и привязан к Redux.

## Частые ошибки понимания
- **Не класть параметры в ключ.** Разные фильтры попадут в одну запись.
- **Путать `staleTime` и `gcTime`.** Первое — когда перезапрашивать, второе — когда удалить запись.
- **Удивляться запросам при каждом монтировании и фокусе.** Это дефолты: `staleTime: 0`, `refetchOnWindowFocus: true`.
- **Мутировать `old` в `setQueryData`.** Immer нет, нужен новый объект.
- **Ждать, что `invalidateQueries` примет массив префиксов.** Один фильтр — один префикс.
- **Не отменить запросы в `onMutate`.** Идущий запрос затрёт оптимистичное обновление.

### Самопроверка
- `staleTime` 1 мин, `gcTime` 5 мин: что будет при монтировании через 30 с, 2 мин и 10 мин?
- Напиши оптимистичное добавление с откатом. Зачем `cancelQueries`?
- Как инвалидировать `todos` и `users` одним действием?
- Чем дефолты TanStack Query отличаются от RTK Query?

## Связи
- [[RTK Query]] — та же задача внутри Redux: теги вместо префиксов ключа, `keepUnusedDataFor` вместо `gcTime`.
- [[Redux Toolkit]] — при TanStack Query в Redux остаётся только клиентское состояние, а то и он не нужен.
- [[Actions и оптимистичный UI]] — `useOptimistic` даёт оптимистичный UI в React 19 без кэша запросов; здесь оптимизм живёт в кэше и виден всем подписчикам.
