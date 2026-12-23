---
tags: [nextjs]
related: ["[[Rehydration]]", "[[App Router и Server Components]]", "[[Рендеринг в App Router]]", "[[Кеширование в Next.js]]", "[[CDN]]", "[[Устройство проекта Angular]]"]
---
# SSR / SSG / ISR

📖 [Pages Router: SSR](https://nextjs.org/docs/pages/building-your-application/rendering/server-side-rendering) · [SSG](https://nextjs.org/docs/pages/building-your-application/rendering/static-site-generation)

Стратегии того, **когда** генерируется HTML страницы.

| Стратегия | Когда рендерится HTML | Свежесть данных | Цена |
|---|---|---|---|
| **SSG** | при сборке | на момент билда | дешёвая: CDN |
| **ISR** | при сборке + фоновая перегенерация | «почти свежие» | дешёвая + периодическая работа сервера |
| **SSR** | на каждый запрос | всегда свежие | сервер на каждый запрос, выше TTFB |
| **CSR** | в браузере | свежие | пустой HTML, хуже SEO и первая отрисовка |

## ISR подробнее

📖 [Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration) · [Time-based revalidation](https://nextjs.org/docs/app/guides/incremental-static-regeneration#time-based-revalidation) · [On-demand revalidation](https://nextjs.org/docs/app/guides/incremental-static-regeneration#on-demand-revalidation-with-revalidatepath)

Модель **stale-while-revalidate**: по истечении `revalidate` первый запрос получает **старую** версию, а в фоне запускается перегенерация. Следующие запросы получают новую. On-demand: `revalidatePath` / `revalidateTag` (например, из вебхука CMS).

## Pages Router vs App Router

📖 [App Router: Caching and revalidating](https://nextjs.org/docs/app/getting-started/caching-and-revalidating) · [Pages Router: Rendering](https://nextjs.org/docs/pages/building-your-application/rendering)

- **Pages**: явные функции — `getStaticProps` (+ `revalidate` → ISR), `getServerSideProps` (SSR), `getStaticPaths`.
- **App Router**: стратегия **выводится** из того, как ты получаешь данные. Маршрут статический по умолчанию и становится динамическим при использовании `cookies()`, `headers()`, `searchParams`, некэшируемого `fetch`. Настройки: `export const revalidate`, `dynamic`, `fetch(url, { next: { revalidate, tags } })`. Модель кэширования менялась от версии к версии (в Next 15 `fetch` по умолчанию больше не кэшируется), поэтому поведение надо сверять с версией проекта. Подробно — в [[Рендеринг в App Router]] и [[Кеширование в Next.js]].

## Частые ошибки понимания
- SSR = «без JS на клиенте». Нет: HTML с сервера всё равно гидрируется.
- ISR даёт свежие данные сразу после `revalidate`. Нет: первый запрос после истечения получает stale.
- Случайно сделать всю страницу динамической одним вызовом `cookies()` в layout.
- Выбирать стратегию на всё приложение. Её выбирают **на маршрут** (или даже на сегмент или запрос).

## Связи
- [[Rehydration]] — любой серверный HTML затем гидрируется на клиенте.
- [[App Router и Server Components]] — в App Router стратегия рендеринга определяется серверными компонентами и их кэшированием.
- [[Рендеринг в App Router]] — как App Router сам выбирает статику или динамику, `generateStaticParams`, стриминг и PPR.
- [[Кеширование в Next.js]] — уровни кеша, `revalidate`, теги и ручная инвалидация, на которых держится ISR.
- [[CDN]] — ISR превращается в `s-maxage` + `stale-while-revalidate`, которые исполняет CDN перед Next.js.
- [[Устройство проекта Angular]] — в Angular те же режимы задают по маршрутам через `RenderMode`.
