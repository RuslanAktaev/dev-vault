---
tags: [nextjs]
related: ["[[Рендеринг в App Router]]", "[[SSR-SSG-ISR]]", "[[Server Actions]]", "[[Навигация в App Router]]"]
---
# Кеширование в Next.js

📖 [Caching without Cache Components](https://nextjs.org/docs/app/guides/caching-without-cache-components) · [Cache Components](https://nextjs.org/docs/app/getting-started/caching) · [Revalidating](https://nextjs.org/docs/app/getting-started/revalidating)

Кешей несколько, и главное — понимать, **где** живёт каждый. Модель зависит от режима: без Cache Components кешем управляют опции `fetch` и route segment config, с ними — директива `'use cache'`.

| Уровень | Где | Что хранит | Чем управлять |
| --- | --- | --- | --- |
| `'use cache'` | сервер | результат функции или компонента | `cacheLife`, `cacheTag`, `updateTag`, `revalidateTag` |
| Кеш `fetch` (Data Cache) | сервер | ответы HTTP-запросов | `cache`, `next.revalidate`, `next.tags` |
| Пререндер (Full Route Cache) | сервер | HTML и RSC payload статических маршрутов | `generateStaticParams`, `revalidate`, `revalidatePath` |
| Router Cache | браузер | полученные payload сегментов | `<Link prefetch>`, `router.refresh()`, `staleTimes` |
| Request memoization | один проход рендера | одинаковые GET `fetch` | автоматически; не-`fetch` — `React.cache` |

## Опции fetch

📖 [fetch: options.cache](https://nextjs.org/docs/app/api-reference/functions/fetch#optionscache) · [options.next.revalidate](https://nextjs.org/docs/app/api-reference/functions/fetch#optionsnextrevalidate) · [options.next.tags](https://nextjs.org/docs/app/api-reference/functions/fetch#optionsnexttags)

| Опция | Что делает |
| --- | --- |
| без `cache` (`auto no cache`) | в dev на каждый запрос; на статическом маршруте один раз на сборке; при запросных API — на каждый запрос |
| `cache: 'force-cache'` | свежее совпадение из кеша, иначе сеть и обновление кеша |
| `cache: 'no-store'` | всегда сеть, маршрут становится динамическим |
| `next: { revalidate: N }` | срок жизни ответа N секунд; `false` — бессрочно, `0` — не кешировать |
| `next: { tags: ['posts'] }` | теги для инвалидации; до 256 символов, до 128 тегов на ресурс |

**Порядок важен.** При `fetchCache = 'auto'` кешируются только `fetch`, выполненные **до** `cookies()`, `headers()`, `searchParams`. Чтобы кешировались и после — `fetchCache = 'default-cache'` или `'force-cache'`.

## Route segment config

📖 [dynamic](https://nextjs.org/docs/app/guides/caching-without-cache-components#dynamic) · [fetchCache](https://nextjs.org/docs/app/guides/caching-without-cache-components#fetchcache) · [revalidate](https://nextjs.org/docs/app/guides/caching-without-cache-components#route-segment-config-revalidate) · [dynamicParams](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/dynamicParams) · [runtime](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/runtime) · [preferredRegion](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/preferredRegion)

Экспорты из `layout`, `page` или `route`. `dynamic`, `revalidate` и `fetchCache` работают **только без Cache Components**.

- **`dynamic`**: `'auto'` (по умолчанию); `'force-dynamic'` (рендер на каждый запрос, все `fetch` как `no-store`); `'force-static'` (`cookies`, `headers`, `useSearchParams` возвращают пустое, ревалидация остаётся); `'error'` (статика, ошибка при запросных API — аналог `getStaticProps`).
- **`revalidate`**: `false` (по умолчанию, не устаревает), `N` секунд, `0` (всегда динамический). Это и срок страницы, и значение по умолчанию для `fetch` без своей настройки. Свои `revalidate` у `fetch` он не перекрывает.
- **`dynamicParams`**: `true` — пути вне `generateStaticParams` рендерятся на запросе, `false` — 404.
- **`fetchCache`**: префикс задаёт силу. `default-*` подставляет значение только там, где `cache` не указан. `only-*` подставляет и бросает ошибку на противоположном. `force-*` ставит всем. `force-no-store` ≈ `force-dynamic` для `fetch`.
- **`runtime`**: `'nodejs'` (по умолчанию) или `'edge'`. Edge не поддерживается с Cache Components и в proxy.
- **`preferredRegion`**: строка или массив (= во все регионы). Наследуется от ближайшего layout, дочернее значение заменяет родительское.

## Как сроки складываются

📖 [Revalidation frequency](https://nextjs.org/docs/app/guides/caching-without-cache-components#revalidation-frequency)

Срок страницы = **минимальный `revalidate`** среди страницы, её layout и всех её `fetch`. Данные могут жить дольше страницы, страница дольше данных — нет.

```tsx
export const revalidate = 60

const a = await fetch('/api/a')                               // 60 с, взял у сегмента
const b = await fetch('/api/b', { next: { revalidate: 10 } }) // 10 с
const c = await fetch('/api/c', { cache: 'force-cache' })     // до ручного сброса
```

Страница живёт 10 с. Каждые 10 с она пересобирается, `b` идёт в сеть, `a` — на каждой шестой пересборке, `c` — никогда до сброса. Добавь `no-store` — страница станет динамической, и срок уже не нужен.

## Cache Components: 'use cache'

📖 [use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache) · [cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife) · [cacheTag](https://nextjs.org/docs/app/api-reference/functions/cacheTag) · [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components)

Динамика по умолчанию, кешируют явно — на уровне файла, компонента или функции:

```tsx
import { cacheLife, cacheTag } from 'next/cache'

export async function getPosts() {
  'use cache'
  cacheLife('hours') // вместо revalidate
  cacheTag('posts')  // вместо next.tags
  return db.post.findMany()
}
```

| Без Cache Components | С ними |
| --- | --- |
| `dynamic = 'force-dynamic'` | убрать: динамика по умолчанию |
| `dynamic = 'force-static'` | `'use cache'` + `cacheLife('max')` там, где берутся данные |
| `revalidate = N` | `'use cache'` + `cacheLife(...)` |
| `fetchCache` | `'use cache'` + `cacheLife` |

## ISR: stale-while-revalidate во времени

📖 [Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration) · [Time-based revalidation](https://nextjs.org/docs/app/guides/incremental-static-regeneration#time-based-revalidation)

```text
00:00  сборка            → fetch выполнен, ответ сохранён
00:30  пользователь A    → из кеша
01:10  пользователь B    → СТАРАЯ версия, в фоне новый fetch
01:12  новая версия      → заменяет кеш
01:20  пользователь C    → свежая
```

B не ждёт, но правду видит только C.

## Ручная инвалидация

📖 [updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag) · [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) · [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath) · [Relationship with revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidateTag#relationship-with-revalidatepath)

**Путь указывает на страницу, тег — на данные.** Тег вешают на `fetch` (`next.tags`) или внутри `'use cache'` (`cacheTag`). Один тег — много запросов, у запроса может быть несколько тегов (`['posts', 'post-42']`).

| | `revalidatePath('/posts')` | `revalidateTag('posts', 'max')` | `updateTag('posts')` |
| --- | --- | --- | --- |
| Что | кеш маршрута целиком | данные с тегом на всех страницах | то же |
| Где | Server Action, Route Handler | Server Action, Route Handler | **только** Server Action |
| Когда увидят | при следующем запросе страницы | сначала старое, свежее в фоне | сразу, в том же запросе |
| Когда брать | знаешь конкретную страницу | одни данные в нескольких местах | автор должен сразу увидеть своё (read-your-own-writes) |

- `revalidateTag` без второго аргумента устарел: кеш истекает сразу, следующий запрос ждёт.
- Вебхук CMS — Route Handler с `revalidateTag`: `updateTag` там не работает.
- Известная проблема 16.4.x с `cacheComponents`: чтение после `updateTag()` может один раз вернуть старое, если параллельный запрос уже грузит те же данные из `'use cache'` ([issue #100345](https://github.com/vercel/next.js/issues/100345), на момент проверки открыт).

## Router Cache и memoization

📖 [staleTimes](https://nextjs.org/docs/app/api-reference/config/next-config-js/staleTimes) · [fetch: memoization](https://nextjs.org/docs/app/api-reference/functions/fetch#memoization) · [Reusing data with React.cache](https://nextjs.org/docs/app/getting-started/fetching-data#reusing-data-with-reactcache)

- **Router Cache** в браузере делает переходы по посещённым страницам мгновенными. Сбрасывают его `router.refresh()`, мутация cookie в Server Action, `revalidatePath`/`updateTag` из Server Action. Время жизни: `experimental.staleTimes`, по умолчанию динамика 0 с, статика и `prefetch={true}` 5 минут.
- **Request memoization**: в одном проходе рендера одинаковые GET `fetch` выполняются один раз. Поэтому `generateMetadata` и страница могут звать один URL. Для БД — обёртка `cache` из React.

## Частые ошибки понимания
- Ставить `export const revalidate = 3600` и ждать часа при `fetch` с `revalidate: 10`. Срок страницы — минимум.
- Ждать, что `revalidatePath`/`revalidateTag` сразу перерисуют страницу. Свежее подтянется при следующем запросе.
- Вызывать `updateTag` в Route Handler. Только Server Action.
- Ожидать кеширования `fetch` после `cookies()` при `fetchCache = 'auto'`.
- Смешивать модели: в режиме Cache Components `dynamic`, `revalidate`, `fetchCache` не используются.

### Самопроверка
- Назови уровни кеша и где каждый живёт.
- Сколько проживёт страница с `revalidate = 60` и `fetch` на 10 с? Как часто пойдёт в сеть каждый `fetch`?
- Чем `updateTag` отличается от `revalidateTag(tag, 'max')` и где можно вызвать каждый?
- Почему обновление по тегу удобнее `revalidatePath`, если список постов показан в трёх местах?

## Связи
- [[Рендеринг в App Router]] — какие опции делают маршрут динамическим и что попадает в статическую оболочку.
- [[SSR-SSG-ISR]] — ISR как стратегия, stale-while-revalidate и CDN.
- [[Server Actions]] — инвалидацию вызывают после мутации внутри действия.
- [[Навигация в App Router]] — префетч наполняет Router Cache.
