---
tags: [nextjs]
related: ["[[App Router и Server Components]]", "[[Параллельные и перехватывающие маршруты]]", "[[Ошибки в App Router]]", "[[Монтирование при навигации в Next.js]]", "[[Метаданные и встроенные компоненты]]", "[[Expo Router]]"]
---
# Файловые конвенции App Router

📖 [Project structure](https://nextjs.org/docs/app/getting-started/project-structure) · [File-system conventions](https://nextjs.org/docs/app/api-reference/file-conventions)

Папка `app` — дерево маршрутов. Каждая вложенная папка — **сегмент URL**, но публичным маршрутом она становится только когда в ней есть `page` или `route`. Справочник сверен с Next.js 16.2.9.

## Структура проекта

📖 [Top-level folders](https://nextjs.org/docs/app/getting-started/project-structure#top-level-folders) · [Top-level files](https://nextjs.org/docs/app/getting-started/project-structure#top-level-files) · [Colocation](https://nextjs.org/docs/app/getting-started/project-structure#colocation) · [src folder](https://nextjs.org/docs/app/api-reference/file-conventions/src-folder)

- Папки верхнего уровня: `app` (App Router), `pages` (Pages Router, можно держать рядом), `public` (статика от корня сайта), `src` (необязательная).
- Файлы верхнего уровня: `next.config.js`, `proxy.ts` (раньше `middleware.ts`), `instrumentation.ts` (мониторинг), `.env*`, `tsconfig.json`.
- С `src` в неё переезжает только `app` (и `proxy.ts`, он лежит рядом с `app`). `public`, `package.json`, конфиги и `.env*` остаются в корне.
- **Колокация**: наружу уходит только то, что вернули `page` и `route`, поэтому компоненты, утилиты и стили можно класть рядом.

```text
app/
  layout.tsx                → обязательный корневой layout
  page.tsx                  → /
  blog/
    page.tsx                → /blog
    PostCard.tsx            (не маршрут, лежит рядом)
    [slug]/page.tsx         → /blog/hello
  _lib/format.ts            (приватная папка)
  api/health/route.ts       → GET /api/health
```

## Специальные файлы

📖 [page](https://nextjs.org/docs/app/api-reference/file-conventions/page) · [layout](https://nextjs.org/docs/app/api-reference/file-conventions/layout) · [template](https://nextjs.org/docs/app/api-reference/file-conventions/template) · [loading](https://nextjs.org/docs/app/api-reference/file-conventions/loading) · [not-found](https://nextjs.org/docs/app/api-reference/file-conventions/not-found) · [route](https://nextjs.org/docs/app/api-reference/file-conventions/route)

В сегменте файлы вкладываются друг в друга в порядке **`layout` → `template` → `error` → `loading` → `not-found` → `page`** (или вложенный `layout`). Из этого порядка следует, что `error.tsx` не ловит ошибки `layout` своего же сегмента.

| Файл | Назначение | Клиентский? |
| --- | --- | --- |
| `page` | UI маршрута, делает путь публичным | серверный по умолчанию |
| `layout` | Рамка для сегмента и вложенных, **живёт** между переходами | серверный по умолчанию |
| `template` | Как layout, но **пересоздаётся** при навигации | серверный по умолчанию |
| `loading` | Заглушка: Next.js оборачивает страницу в `<Suspense fallback={<Loading />}>` | любой |
| `error` | Error boundary сегмента | обязателен `'use client'` |
| `global-error` | Ошибки корневого layout, заменяет его целиком | обязателен `'use client'` |
| `not-found` | UI для `notFound()` и неизвестных URL | любой |
| `route` | HTTP-обработчик вместо UI | не компонент |
| `default` | Запасной UI слота, см. [[Параллельные и перехватывающие маршруты]] | любой |

Про `error` и `global-error` подробно — в [[Ошибки в App Router]].

### page: params и searchParams — это Promise

📖 [page props](https://nextjs.org/docs/app/api-reference/file-conventions/page#props) · [PageProps helper](https://nextjs.org/docs/app/api-reference/file-conventions/page#page-props-helper) · [Reading params in Client Components](https://nextjs.org/docs/app/api-reference/file-conventions/page#reading-searchparams-and-params-in-client-components)

С Next.js 15 `params` и `searchParams` приходят промисами. Глобальный хелпер `PageProps<'/route'>` выводит типы по строке маршрута.

```tsx
// app/blog/[slug]/page.tsx — серверная страница
export default async function Page(props: PageProps<'/blog/[slug]'>) {
  const { slug } = await props.params
  const query = await props.searchParams
  return <h1>{slug}</h1>
}
```

Клиентская страница не может быть `async`. Два варианта:

1. `use(props.params)` из React 19. Компонент приостанавливается, пока промис не выполнен, поэтому выше нужен `Suspense` или `loading.tsx`. Годится только для `page` и `layout`: только им Next.js передаёт эти пропсы.
2. Хуки `useParams()` и `useSearchParams()` из `next/navigation`. Работают в любом клиентском компоненте на любой глубине, промисов нет.

### layout: вложение и пропсы

📖 [layout props](https://nextjs.org/docs/app/api-reference/file-conventions/layout#props) · [Root layout](https://nextjs.org/docs/app/api-reference/file-conventions/layout#root-layout) · [Caveats](https://nextjs.org/docs/app/api-reference/file-conventions/layout#caveats)

- Корневой `app/layout.tsx` обязателен и единственный содержит `<html>` и `<body>`.
- Layout вложенной папки встаёт на место `children` родительского. Для `/dashboard/settings`:

```tsx
<RootLayout>              {/* app/layout.tsx */}
  <DashboardLayout>       {/* app/dashboard/layout.tsx */}
    <SettingsPage />      {/* app/dashboard/settings/page.tsx */}
  </DashboardLayout>
</RootLayout>
```

- Пропсы layout: `children` (если не отрисовать — содержимое папки не появится), `params` (Promise), и **по пропу на каждый слот** `@имя` рядом с ним. `LayoutProps<'/dashboard'>` выводит все три.
- Layout **не получает `searchParams`** и не знает текущий URL: он не перерендеривается при смене адреса внутри своего сегмента. URL читают клиентские дети через `usePathname`/`useSearchParams`.

### template

📖 [Templates during navigation and remounting](https://nextjs.org/docs/app/api-reference/file-conventions/template#templates-during-navigation-and-remounting)

Интерфейс как у layout, но получает новый ключ на каждую навигацию внутри сегмента: состояние клиентских детей сбрасывается, эффекты перезапускаются. Нужен для анимаций входа, логирования просмотра на каждый переход, сброса формы. Подробнее о том, что живёт, — в [[Монтирование при навигации в Next.js]].

### route

📖 [HTTP methods](https://nextjs.org/docs/app/api-reference/file-conventions/route#http-methods) · [RouteContext helper](https://nextjs.org/docs/app/api-reference/file-conventions/route#route-context-helper)

```ts
// app/dashboard/[team]/route.ts
import type { NextRequest } from 'next/server'

export async function GET(request: NextRequest, ctx: RouteContext<'/dashboard/[team]'>) {
  const { team } = await ctx.params
  return Response.json({ team, path: request.nextUrl.pathname })
}
```

- Web API `Request`/`Response`. Методы `GET POST PUT PATCH DELETE HEAD OPTIONS`. Нет метода → `405`. `OPTIONS` Next.js реализует сам, если его нет.
- `route` и `page` **не могут** лежать в одном сегменте.
- Не кешируются по умолчанию. `GET` можно закешировать через `export const dynamic = 'force-static'`, остальные методы — никогда.

## Папки-соглашения

📖 [Dynamic routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes) · [Route groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups) · [Private folders](https://nextjs.org/docs/app/getting-started/project-structure#private-folders) · [Multiple root layouts](https://nextjs.org/docs/app/getting-started/project-structure#creating-multiple-root-layouts)

| Имя папки | Что делает | Пример |
| --- | --- | --- |
| `[slug]` | Динамический сегмент, один уровень | `/blog/hello` |
| `[...slug]` | Catch-all, **1+** уровней, `params.slug` — массив | `/docs/a/b`, но не `/docs` |
| `[[...slug]]` | Optional catch-all, **0+** уровней, на корне `undefined` | `/shop` и `/shop/a/b` |
| `(group)` | Группа, в URL не попадает | `(marketing)/about` → `/about` |
| `_private` | Исключена из роутинга целиком | не маршрут |
| `@slot` | Слот параллельного маршрута, в URL не попадает | проп layout |
| `(.)x` `(..)x` `(...)x` | Перехват маршрута | модалка поверх страницы |

- **Группы** нужны, чтобы организовать код и дать частям сайта разные layout. Если общего корневого layout нет, у каждой группы свой со своими `<html>`/`<body>`. Переход между такими корнями — **полная перезагрузка**.
- **`_private`** — страховка, а не обязательное правило. Папка без `page`/`route` и так не маршрут, но остаётся сегментом: положи туда `page` позже — маршрут появится. Внутри `_` не появится никогда.

## Частые ошибки понимания
- Синхронный доступ к `params.slug`. В 15+ это Promise: `await params` или `use(params)`.
- Ждать `searchParams` в layout. Их получает только `page`.
- `error.tsx` рядом с `layout.tsx` ловит ошибки этого layout. Нет: он вложен внутрь layout. Нужен `error.tsx` уровнем выше или `global-error.tsx`.
- `[...slug]` совпадает с корнем раздела. Нет, это делает только `[[...slug]]`.
- Положить `route.ts` и `page.tsx` в одну папку. Это ошибка сборки.

### Самопроверка
- В каком порядке вкладываются специальные файлы сегмента и что из этого следует для `error.tsx`?
- Как прочитать `params` в клиентской странице и в клиентском компоненте глубже по дереву?
- Чем отличается папка `_lib` от папки `lib` без `page` внутри?
- Почему layout не получает `searchParams`?

## Связи
- [[App Router и Server Components]] — какие из этих файлов серверные, а какие требуют `'use client'`, и почему.
- [[Параллельные и перехватывающие маршруты]] — `@slot`, `default` и маркеры `(.)` подробно.
- [[Ошибки в App Router]] — как работают `error`, `global-error` и `not-found`.
- [[Монтирование при навигации в Next.js]] — layout живёт, template и page пересоздаются: таблица переходов.
- [[Метаданные и встроенные компоненты]] — файлы-ресурсы (`icon`, `sitemap.ts`, `opengraph-image`) тоже лежат в `app` и тоже конвенции.
- [[Expo Router]] — перенял файловую модель: `app/`, `_layout`, группы, `[param]`, `[...rest]`.
