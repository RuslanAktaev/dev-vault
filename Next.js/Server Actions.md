---
tags: [nextjs]
related: ["[[App Router и Server Components]]", "[[Кеширование в Next.js]]", "[[Ошибки в App Router]]", "[[Actions и оптимистичный UI]]", "[[FormData, File и Blob]]"]
---
# Server Actions

📖 [Mutating data](https://nextjs.org/docs/app/getting-started/mutating-data) · [use server](https://nextjs.org/docs/app/api-reference/directives/use-server) · [Forms guide](https://nextjs.org/docs/app/guides/forms) · [React: Server Functions](https://react.dev/reference/rsc/server-functions)

Server Action — async-функция, которая выполняется на сервере, а вызывается с клиента: из `<form action>`, обработчика или пропа. Объявляется директивой `'use server'`: в начале файла для всех экспортов или в теле одной функции. Это **публичный HTTP-эндпоинт**, а не приватная функция.

Это фича React, а не Next.js: в React 19 они называются Server Functions и работают в любом фреймворке с поддержкой RSC. Next.js их реализует. Предназначены для мутаций, а не для получения данных.

## Типичный цикл мутации

📖 [Revalidate data](https://nextjs.org/docs/app/getting-started/mutating-data#revalidate-data) · [Redirect after a mutation](https://nextjs.org/docs/app/getting-started/mutating-data#redirect-after-a-mutation) · [Cookies](https://nextjs.org/docs/app/getting-started/mutating-data#cookies)

```ts
// app/actions.ts
'use server'
import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  const post = await db.post.create({ data: { title } })
  revalidatePath('/posts')       // список устарел
  redirect(`/posts/${post.id}`)  // вне try/catch: работает броском исключения
}
```

```tsx
// серверная страница: форма работает даже без JS
<form action={createPost}>
  <input name="title" />
  <button type="submit">Создать</button>
</form>
```

- Сохранить → инвалидировать кеш (`updateTag`, `revalidateTag`, `revalidatePath`, см. [[Кеширование в Next.js]]) → при необходимости `redirect`.
- `redirect` в действии отдаёт 303.
- Cookies: `const store = await cookies()` из `next/headers`, затем `get`/`set`/`delete`. После изменения cookie Next.js перерендерит текущую страницу и layout.

## Безопасность

📖 [Built-in Server Actions security features](https://nextjs.org/docs/app/guides/data-security#built-in-server-actions-security-features) · [Validating client input](https://nextjs.org/docs/app/guides/data-security#validating-client-input) · [Authentication and authorization](https://nextjs.org/docs/app/guides/data-security#authentication-and-authorization)

- Документация советует относиться к действиям как к публичным API.
- Проверка авторизации **на странице** на действие не распространяется: его можно вызвать напрямую. Авторизация и валидация входных данных — **внутри каждого** действия.

## Состояние формы

📖 [Showing a pending state](https://nextjs.org/docs/app/getting-started/mutating-data#showing-a-pending-state) · [React: useActionState](https://react.dev/reference/react/useActionState)

Ожидаемые ошибки (валидация, «неверный пароль») действие **возвращает как значение**, а не бросает. Клиент читает его через `useActionState`. Сигнатура действия тогда `(prevState, formData)`.

```ts
'use server'
export async function createUser(prev: { message: string }, formData: FormData) {
  const email = formData.get('email') as string
  if (!email.includes('@')) return { message: 'Неверный email' }
  await db.user.create({ data: { email } })
  return { message: '' }
}
```

```tsx
'use client'
import { useActionState } from 'react'

export function Signup() {
  const [state, formAction, pending] = useActionState(createUser, { message: '' })
  return (
    <form action={formAction}>
      <input name="email" />
      <p aria-live="polite">{state.message}</p>
      <button disabled={pending}>Sign up</button>
    </form>
  )
}
```

Ещё два хука React 19: `useFormStatus` (состояние «отправляется» внутри формы) и `useOptimistic` (оптимистичный UI).

## Route Handlers вместо действий

📖 [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers) · [Webhooks](https://nextjs.org/docs/app/api-reference/file-conventions/route#webhooks)

`route.ts` нужен, когда обращаются по HTTP **извне**: вебхуки, мобильный клиент, сторонние сервисы. Из своего серверного компонента `fetch` на свой же Route Handler не делают: вызывают ту же функцию напрямую. Для пререндеренных компонентов такой вызов ломает сборку, для динамических это лишний HTTP-запрос.

## Частые ошибки понимания
- Считать действие приватным, раз оно в серверном файле. Это публичный эндпоинт.
- Проверять права только на странице.
- `redirect` внутри `try`. `catch` перехватит служебное исключение.
- Бросать исключение на ошибке валидации. Его поймает `error.tsx`, а не форма; ожидаемые ошибки возвращают значением.
- Делать `fetch('/api/...')` из серверного компонента на собственный Route Handler.

### Самопроверка
- Почему авторизацию проверяют в каждом действии?
- Какую сигнатуру должно иметь действие для `useActionState`?
- Когда нужен Route Handler, а когда хватит Server Action?
- Какой статус отдаёт `redirect` внутри действия?

## Связи
- [[App Router и Server Components]] — действия — единственные функции, которые можно передать через границу server → client.
- [[Кеширование в Next.js]] — после мутации вызывают `updateTag`, `revalidateTag` или `revalidatePath`.
- [[Ошибки в App Router]] — ожидаемые ошибки возвращаются из действия, неперехваченные уходят в `error.tsx`.
- [[Actions и оптимистичный UI]] — `useActionState` и `useOptimistic` на стороне React, transition и `<form action>`.
- [[FormData, File и Blob]] — что лежит в `FormData`, который получает действие из `<form action>`, и как достать файл.
