---
tags: [nextjs]
related: ["[[Навигация в App Router]]", "[[Expo Router]]"]
---
# Proxy (middleware)

📖 [Proxy: getting started](https://nextjs.org/docs/app/getting-started/proxy) · [proxy.js reference](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) · [Migration to proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#migration-to-proxy)

В Next.js 16 `middleware.ts` переименован в **`proxy.ts`**, экспортируемая функция — `proxy`. Один файл на проект, рядом с `app` (в корне или в `src`). Выполняется на сервере **до** рендера маршрута: может перенаправить, переписать запрос, поставить заголовки и cookies.

## Порядок выполнения

📖 [Execution order](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#execution-order)

`headers` и `redirects` из `next.config.js` → **proxy** → `beforeFiles` rewrites → файлы и маршруты → `afterFiles` rewrites → `fallback` rewrites.

## Примеры

📖 [Using cookies](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#using-cookies) · [Setting headers](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#setting-headers)

```ts
// proxy.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  const token = request.cookies.get('session')?.value
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  if (request.nextUrl.pathname.startsWith('/about')) {
    return NextResponse.rewrite(new URL('/about-2', request.url)) // URL в браузере прежний
  }
  return NextResponse.next()
}

export const config = { matcher: ['/dashboard/:path*', '/about'] }
```

- Cookies читаются из `request.cookies` (`get`, `getAll`, `has`, `delete`), ставятся на ответе: `const res = NextResponse.next(); res.cookies.set('k', 'v'); return res`.
- **Redirect** меняет адрес в браузере. **Rewrite** — нет: тот же URL обслуживает другой маршрут.

## Matcher

📖 [matcher](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#matcher) · [Negative matching](https://nextjs.org/docs/app/api-reference/file-conventions/proxy#negative-matching)

Без `matcher` proxy вызывается на **каждый** запрос, включая статику. Типичный шаблон: все страницы, кроме API, статики и префетч-запросов:

```ts
export const config = {
  matcher: [
    {
      source: '/((?!api|_next/static|_next/image|favicon.ico).*)',
      missing: [
        { type: 'header', key: 'next-router-prefetch' },
        { type: 'header', key: 'purpose', value: 'prefetch' },
      ],
    },
  ],
}
```

## Что делать в proxy

📖 [Use cases](https://nextjs.org/docs/app/getting-started/proxy#use-cases) · [Limitations](https://nextjs.org/docs/app/getting-started/proxy#limitations)

- Да: быстрая проверка cookie, редиректы, rewrites, заголовки (например CSP), выбор локали.
- Нет: тяжёлая логика и запросы к БД на каждый запрос.
- Авторизацию **дублируют** ближе к данным: в Server Actions и Route Handlers. Proxy — первый фильтр, а не единственная защита.

## Частые ошибки понимания
- Искать `middleware.ts` в Next.js 16. Файл и функция переименованы.
- Забыть `matcher` и гонять proxy на каждую картинку и префетч.
- Считать proxy достаточной защитой. Действия и обработчики вызываются напрямую.
- Путать rewrite с redirect: rewrite не меняет URL в браузере, отсюда и ошибки гидрации у `usePathname`.

### Самопроверка
- Где лежит `proxy.ts` при использовании `src`?
- Что выполнится раньше: `redirects` из `next.config.js` или proxy?
- Зачем исключать из `matcher` префетч-запросы?
- Почему проверку прав нельзя оставить только в proxy?

## Связи
- [[Навигация в App Router]] — proxy — самый ранний способ редиректа, до `redirect()` в компоненте.
- [[Expo Router]] — аналог `+middleware.ts`: тоже один файл, только на сервере, на клиентскую и нативную навигацию не влияет.
