---
tags: [nextjs]
related: ["[[Файловые конвенции App Router]]", "[[Server Actions]]", "[[Error Boundaries]]"]
---
# Ошибки в App Router

📖 [Error handling](https://nextjs.org/docs/app/getting-started/error-handling)

Ошибки делятся на два вида, и у каждого своё решение.

| | Ожидаемые | Неперехваченные исключения |
| --- | --- | --- |
| Примеры | валидация, неверный пароль, 404 из API | баг, сбой сети, исключение в рендере |
| Как обрабатывать | вернуть **значением** (`useActionState`) | error boundary: `error.tsx`, `global-error.tsx` |

Ожидаемые ошибки форм разобраны в [[Server Actions]].

## error.tsx

📖 [error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error) · [error.digest](https://nextjs.org/docs/app/api-reference/file-conventions/error#errordigest) · [retry](https://nextjs.org/docs/app/api-reference/file-conventions/error#retry) · [reset](https://nextjs.org/docs/app/api-reference/file-conventions/error#reset) · [Nested error boundaries](https://nextjs.org/docs/app/getting-started/error-handling#nested-error-boundaries)

```tsx
// app/dashboard/error.tsx
'use client' // error boundary — всегда клиентский

export default function Error({
  error,
  unstable_retry,
}: {
  error: Error & { digest?: string }
  unstable_retry: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => unstable_retry()}>Try again</button>
    </div>
  )
}
```

- Ловит исключения в **детях** своего сегмента. Ошибку `layout` того же сегмента — нет: `error` вложен внутрь `layout`. Её ловит граница уровнем выше.
- `unstable_retry()` заново запрашивает содержимое сегмента и перерисовывает его. `reset()` только сбрасывает состояние ошибки без запроса и при ошибке серверного компонента не помогает. Документация (16.2.9) советует `unstable_retry()`.
- `error.digest` — хеш для поиска в серверных логах. В production текст ошибки серверного компонента клиенту не отдаётся, видно только общее сообщение.

## global-error.tsx

📖 [Global errors](https://nextjs.org/docs/app/getting-started/error-handling#global-errors) · [global-error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error#global-error)

Лежит в корне `app`, ловит ошибки корневого layout и template и **заменяет** его. Поэтому сам содержит `<html>` и `<body>`. Тоже `'use client'`.

## Что error boundary не ловит

📖 [React: error boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)

Ошибки в обработчиках событий и в асинхронном коде вне рендера: он выполняется после рендера. Там нужен `try/catch` и состояние.

Пример: RTK Query и TanStack Query возвращают ошибку полем хука (`error`, `isError`) и не бросают. `error.tsx` не сработает, пока исключение не бросят в рендере сами (`unwrap()`, `throw error`).

## notFound и коды ответа

📖 [not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) · [Streaming: status codes](https://nextjs.org/docs/app/guides/streaming#status-codes)

- `notFound()` бросает служебное исключение и показывает ближайший `not-found.tsx`. Корневой `app/not-found.tsx` отвечает за любой неизвестный URL.
- Настоящий 404 будет, только если ответ ещё не начал стримиться. После отправки `<Suspense>`-fallback статус уже 200: Next.js добавит `<meta name="robots" content="noindex">`. Поэтому `notFound()` зовут до `Suspense` и долгих `await`.
- Так же с редиректами: после начала стриминга они выполняются на клиенте.

## Что показывается

| Ситуация | Что видно |
| --- | --- |
| Серверный компонент ждёт `await` | `loading.tsx` или ближайший `<Suspense fallback>` |
| Исключение в рендере сегмента | `error.tsx` сегмента или ближайший выше |
| Исключение в корневом layout | `global-error.tsx` |
| `notFound()` или неизвестный URL | `not-found.tsx` |
| Ошибка валидации формы | состояние из `useActionState` |
| Ошибка в обработчике события | свой `try/catch` + состояние |

## Частые ошибки понимания
- Писать `error.tsx` без `'use client'`.
- Ждать, что `error.tsx` поймает ошибку соседнего `layout.tsx`.
- Рассчитывать, что `error.tsx` поймает ошибку из `onClick` или из хука данных.
- `reset()` для ошибок серверных компонентов. Данные заново не запросятся, нужен `unstable_retry()`.
- Вызывать `notFound()` после `Suspense` и удивляться статусу 200.

### Самопроверка
- Где положить границу, чтобы поймать ошибку `app/dashboard/layout.tsx`?
- Чем `unstable_retry` отличается от `reset`?
- Почему `notFound()` иногда отдаёт 200?
- Как показать ошибку запроса RTK Query через `error.tsx`?

## Связи
- [[Файловые конвенции App Router]] — порядок вложенности `layout` → `error` объясняет, что граница ловит.
- [[Server Actions]] — ожидаемые ошибки форм возвращаются из действия значением.
- [[Error Boundaries]] — что граница ошибок в React ловит и не ловит, почему только класс.
