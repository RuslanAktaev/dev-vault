---
tags: [nextjs]
related: ["[[App Router и Server Components]]", "[[SSR-SSG-ISR]]", "[[Кеширование в Next.js]]"]
---
# Рендеринг в App Router

📖 [Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data) · [Caching without Cache Components](https://nextjs.org/docs/app/guides/caching-without-cache-components)

Next.js сам решает, рендерить маршрут **на сборке** (статический) или **на каждый запрос** (динамический), по тому, что читает код. Достаточно одного запросозависимого API, чтобы маршрут стал динамическим. С Cache Components решение принимается не для маршрута, а для каждого куска страницы (Partial Prerendering).

## Статический или динамический

📖 [Dynamic segments without generateStaticParams](https://nextjs.org/docs/app/getting-started/linking-and-navigating#dynamic-segments-without-generatestaticparams) · [fetch: auto no cache](https://nextjs.org/docs/app/api-reference/functions/fetch#optionscache)

«Зависит от запроса» — значит читает **входящий запрос пользователя к сайту**, а не исходящий `fetch` к API. Если неизвестно, кто придёт, страницу нельзя собрать заранее.

Маршрут динамический, если есть хотя бы одно:
- `cookies()`, `headers()`, `searchParams`, `connection()`;
- динамический сегмент `[slug]` без `generateStaticParams`;
- `fetch` с `cache: 'no-store'`;
- `export const revalidate = 0` или `dynamic = 'force-dynamic'`.

**`fetch` без опций режим не определяет**, он подстраивается (`auto no cache`):

| На странице | Режим | Когда выполнится `fetch` |
| --- | --- | --- |
| только `fetch(url)` | статический | один раз на `next build` |
| `fetch(url)` + `cookies()` | динамический | на каждый запрос |
| `fetch(url, { cache: 'no-store' })` | динамический | на каждый запрос |

## generateStaticParams и dynamicParams

📖 [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params) · [Subset of paths at build time](https://nextjs.org/docs/app/api-reference/functions/generate-static-params#subset-of-paths-at-build-time) · [Disable rendering for unspecified paths](https://nextjs.org/docs/app/api-reference/functions/generate-static-params#disable-rendering-for-unspecified-paths)

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch('https://.../posts').then((r) => r.json())
  return posts.slice(0, 10).map((p: { slug: string }) => ({ slug: p.slug }))
}

export const dynamicParams = false // пути вне списка → 404
```

- Возвращают весь список, часть или `[]`. Пути не из списка рендерятся **при первом заходе и дальше отдаются как статика**. Это не динамический рендер: их просто не было в списке.
- Всегда возвращайте массив, иначе маршрут останется динамическим.
- С Cache Components правила другие: доступ к `params` без `generateStaticParams` оборачивают в `<Suspense>`.

Проверено на Next.js 16.4.5 (`next build` + `next start`, без `cacheComponents`, curl по два запроса на путь):

| Вариант | build | Путь из списка | Путь не из списка |
| --- | --- | --- | --- |
| без `generateStaticParams` | динамический | — | рендер на каждый запрос |
| `[one, two]` | SSG | готов со сборки | первый запрос рендер, дальше кеш |
| `[]` | SSG без путей | — | первый запрос рендер, дальше кеш |
| список + `searchParams` | динамический | рендер на каждый запрос | рендер на каждый запрос |
| список + `dynamicParams = false` | SSG | готов со сборки | 404 |

- Чтение `searchParams` отменяет `generateStaticParams` целиком: даже пути из списка на сборке не генерируются.
- Совет документации «для ISR в рантайме нужен `[]`» не подтвердился: при непустом списке остальные пути тоже кешируются.
- Кешируется **любой** слаг, даже несуществующий (`/zzz` → 200 и в кеш с `s-maxage=31536000`). Без `notFound()` для неизвестных значений каждый случайный URL — новая запись в кеше.

## Управлять режимом явно

📖 [connection](https://nextjs.org/docs/app/api-reference/functions/connection) · [Route segment config: dynamic](https://nextjs.org/docs/app/guides/caching-without-cache-components#dynamic)

| Хочу | Как |
| --- | --- |
| Статика принудительно | `export const dynamic = 'force-static'` |
| Динамика принудительно | `await connection()` (предпочтительно) или `dynamic = 'force-dynamic'` |
| Только нужные пути на сборке | `generateStaticParams` + `dynamicParams` |
| Интервал перегенерации | `export const revalidate = 3600` или `fetch(url, { next: { revalidate } })` |

`connection()` останавливает пререндер: всё ниже выполняется только на запросе. Нужен, когда компонент не читает запрос, но результат должен быть разным (`Math.random()`, `new Date()`). Опции кеша — в [[Кеширование в Next.js]].

## Стриминг

📖 [Streaming guide](https://nextjs.org/docs/app/guides/streaming) · [Push dynamic access down](https://nextjs.org/docs/app/guides/streaming#push-dynamic-access-down) · [loading.js vs Suspense](https://nextjs.org/docs/app/guides/streaming#when-to-use-loadingjs-vs-suspense)

Сервер сразу отправляет готовую часть (layout, шапку), на месте `<Suspense>` — `fallback`, а когда данные готовы, досылает кусок HTML с payload по тому же соединению. `loading.tsx` делает то же для всего сегмента.

**Чем выше в дереве `await`, тем дольше вся страница ждёт.** Спускайте `await` (и чтение `params`, `searchParams`, `cookies()`) в компонент, которому нужны данные, и оборачивайте его в `Suspense`:

```tsx
export default function Page() {
  return (
    <main>
      <Header />                       {/* уходит сразу */}
      <Suspense fallback={<Skeleton />}>
        <List />                       {/* сам ждёт свои данные */}
      </Suspense>
    </main>
  )
}

async function List() {
  const data = await getSlowData()
  return <ul>{/* ... */}</ul>
}
```

## Cache Components и Partial Prerendering

📖 [Cache Components](https://nextjs.org/docs/app/getting-started/caching) · [Static, cached and streaming](https://nextjs.org/docs/app/getting-started/caching#static-cached-and-streaming) · [Random values and timestamps](https://nextjs.org/docs/app/getting-started/caching#random-values-and-timestamps)

`cacheComponents: true` в `next.config`. На `next build` Next.js рендерит страницу без пользователя и собирает **статическую оболочку** (static shell). Её браузер получает сразу, остальное дотекает потоком.

| Что в коде компонента | В оболочке? |
| --- | --- |
| Обычный JSX, детерминированные вычисления | да |
| `'use cache'` (выполняется на билде вместе с запросами к БД и API) | да |
| `cookies()`, `headers()`, `searchParams` | нет: на билде нет запроса |
| Данные **без** `'use cache'` (`fetch`, БД) | нет: в этом режиме они динамические по умолчанию |
| `Math.random()`, `Date.now()`, `crypto.randomUUID()` | нужно явное решение |

- Кусок, который в оболочку не попал, оборачивают в `<Suspense>`: в оболочке будет `fallback`. Без обёртки и без `'use cache'` сборка падает: `Uncached data was accessed outside of <Suspense>`.
- Случайное значение: `'use cache'` — посчитано один раз для всех; `await connection()` внутри `<Suspense>` — на каждый запрос.
- Одна страница сочетает три вида контента: статический JSX, кешированные данные (`'use cache'` + `cacheLife('hours')` + `cacheTag`) и стриминг на запрос (`cookies()` в `Suspense`).

## Частые ошибки понимания
- Считать, что `fetch` делает страницу динамической. Без опций он выполнится один раз на сборке.
- «Зависит от запроса» = делает запросы к API. Нет, речь о входящем запросе: cookies, заголовки, query.
- Читать `searchParams` в странице с `generateStaticParams` и ждать статику. Весь маршрут станет динамическим.
- Не вызывать `notFound()` для неизвестного слага: кеш забьётся мусорными путями.
- `await` в корне страницы. Блокирует всю страницу, стриминг не помогает.

### Самопроверка
- Перечисли, что делает маршрут динамическим.
- Что произойдёт с путём, которого нет в `generateStaticParams`, при `dynamicParams` `true` и `false`?
- Зачем `connection()`, если есть `dynamic = 'force-dynamic'`?
- Что попадает в статическую оболочку при Cache Components и почему падает сборка без `Suspense`?

## Связи
- [[App Router и Server Components]] — рендерятся серверные компоненты; клиентские получают готовый HTML и гидрируются.
- [[SSR-SSG-ISR]] — общая модель стратегий; здесь — как App Router выбирает её сам.
- [[Кеширование в Next.js]] — `revalidate`, кеш `fetch`, `'use cache'` и ручная инвалидация.
