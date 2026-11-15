---
tags: [moc, nextjs]
related: []
---
# Next.js MOC

Заметки по App Router сверены с документацией Next.js 16.2.9. Часть поведения проверена экспериментами на 16.4.5, такие места помечены в заметках.

## Роутинг
- [[Файловые конвенции App Router]] — структура проекта, `page`/`layout`/`template`/`route`, порядок вложенности, `[slug]`, `(group)`, `_private`.
- [[Параллельные и перехватывающие маршруты]] — `@slot`, `default.tsx`, маркеры `(.)`/`(..)`/`(...)`, модалка с прямой ссылкой.
- [[Навигация в App Router]] — мягкая и жёсткая навигация, `Link`, префетч, `useRouter`, `redirect`, хуки маршрута.
- [[Монтирование при навигации в Next.js]] — что живёт и что пересоздаётся при переходах, Cache Components и `<Activity>`, `bfcacheId`.
- [[Ошибки в App Router]] — ожидаемые ошибки и исключения, `error`/`global-error`/`not-found`, коды ответа при стриминге.
- [[Proxy (middleware)]] — `proxy.ts` до рендера: редиректы, rewrites, cookies, `matcher`.
- [[Метаданные и встроенные компоненты]] — `metadata`, файлы-ресурсы, `Image`, `Font`, `Script`, `Form`.

## Рендеринг и данные
- [[App Router и Server Components]] — RSC и `'use client'` как граница бандла, RSC payload, композиция, провайдеры.
- [[SSR-SSG-ISR]] — когда генерируется HTML: таблица стратегий, stale-while-revalidate, Pages Router против App Router.
- [[Рендеринг в App Router]] — статика или динамика, `generateStaticParams`, `connection()`, стриминг, Partial Prerendering.
- [[Кеширование в Next.js]] — уровни кеша, опции `fetch`, route segment config, `'use cache'`, теги и ручная инвалидация.
- [[Server Actions]] — мутации через `'use server'`, безопасность, `useActionState`, Route Handlers.

## Шпаргалка: хочу → делаю

| Хочу | Делаю | Где подробно |
| --- | --- | --- |
| Страница на `/blog` | `app/blog/page.tsx` | [[Файловые конвенции App Router]] |
| Рамка раздела, не перерисовывается | `layout.tsx` | [[Монтирование при навигации в Next.js]] |
| Рамка, сбрасывается при каждом переходе | `template.tsx` | [[Монтирование при навигации в Next.js]] |
| Скелетон на время загрузки | `loading.tsx` или `<Suspense>` | [[Рендеринг в App Router]] |
| Часть страницы грузится независимо | `@slot` + проп в layout | [[Параллельные и перехватывающие маршруты]] |
| Модалка с прямой ссылкой | `@modal/(.)path/page.tsx` + `default.tsx` | [[Параллельные и перехватывающие маршруты]] |
| Ловить ошибки рендера | `error.tsx` с `'use client'` | [[Ошибки в App Router]] |
| Страница 404 | `not-found.tsx` + `notFound()` | [[Ошибки в App Router]] |
| JSON API, вебхук | `route.ts` | [[Server Actions]] |
| Мутация из формы | `<form action={serverAction}>` | [[Server Actions]] |
| Редирект до рендера | `proxy.ts` | [[Proxy (middleware)]] |
| Title и description | `metadata` / `generateMetadata` | [[Метаданные и встроенные компоненты]] |
| Свежие данные автору сразу после мутации | `updateTag(tag)` в Server Action | [[Кеширование в Next.js]] |
| Обновить в фоне | `revalidateTag(tag, 'max')` | [[Кеширование в Next.js]] |
| Обновить серверные данные на клиенте | `router.refresh()` | [[Навигация в App Router]] |
| Активная ссылка | `usePathname()` / `useSelectedLayoutSegment()` | [[Навигация в App Router]] |
