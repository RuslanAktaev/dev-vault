---
tags: [nextjs]
related: ["[[Параллельные и перехватывающие маршруты]]", "[[Монтирование при навигации в Next.js]]", "[[Кеширование в Next.js]]", "[[Proxy (middleware)]]", "[[Transitions]]"]
---
# Навигация в App Router

📖 [Linking and navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating) · [How navigation works](https://nextjs.org/docs/app/getting-started/linking-and-navigating#how-navigation-works)

**Мягкая навигация**: клиентский переход без перезагрузки. Браузер получает только RSC payload изменившихся сегментов, общие layout остаются. **Жёсткая навигация**: полная загрузка документа (F5, ввод URL, `<a>`, переход между разными корневыми layout), всё монтируется заново.

| Способ | Где | Когда |
| --- | --- | --- |
| `<Link>` | серверный и клиентский | основной способ, рендерит настоящий `<a>` |
| `useRouter` | только клиентский | из обработчиков и эффектов |
| `redirect`, `permanentRedirect` | сервер | по условию при рендере или после мутации |
| `proxy.ts` | сервер, до рендера | авторизация, локаль, см. [[Proxy (middleware)]] |
| `history.pushState` | клиент | поменять query без запроса к серверу |

## Link

📖 [Link reference](https://nextjs.org/docs/app/api-reference/components/link#reference) · [Checking active links](https://nextjs.org/docs/app/api-reference/components/link#checking-active-links)

| Проп | Что делает |
| --- | --- |
| `href` | строка или `{ pathname, query }` |
| `replace` | заменить запись истории вместо добавления |
| `scroll={false}` | не прокручивать в начало |
| `prefetch` | `"auto"` (по умолчанию), `true`, `false` |
| `onNavigate` | колбэк в момент навигации |
| `transitionTypes` | типы перехода для View Transitions |

`as`, `shallow`, `locale` — только Pages Router. `<Link>` рендерит `<a>`, поэтому работают SEO, «открыть в новой вкладке» и любые атрибуты `<a>`.

## Префетч

📖 [Prefetching guide](https://nextjs.org/docs/app/guides/prefetching) · [Static vs dynamic routes](https://nextjs.org/docs/app/guides/prefetching#prefetching-static-vs-dynamic-routes) · [Client cache](https://nextjs.org/docs/app/guides/prefetching#client-cache)

- Работает **только в production**, для ссылок в зоне видимости.
- `auto`: статический маршрут грузится целиком, динамический — до ближайшего `loading.tsx`. Без `loading.tsx` динамический маршрут не префетчится.
- `true` — по документации весь маршрут. `false` — ничего.
- Клиентский кеш: статика 5 минут, динамика не кешируется (настраивается `staleTimes`, см. [[Кеширование в Next.js]]).
- В 16 общие layout префетчатся один раз на много ссылок, догружается только недостающее.

Замер на Next.js 16.4.5 (production, `cacheComponents` + `partialPrefetching`) расходится с документацией:
- `auto` до клика не вызывает серверных функций: приходит только каркас (оболочка и fallback из `Suspense`).
- `true` и страница только из `'use cache'`: данные приходят в префетче, после клика запросов нет.
- `true` и на странице есть некешируемая часть: префетч обрывается на внешнем `Suspense`, данные страницы приходят только после клика. Некешируемая функция выполняется дважды (при префетче и после клика), результат префетча не используется. Причина не установлена.
- Не проверялись: тёплый кеш браузера, префетч по hover, реальный IO.

## useRouter

📖 [useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router) · [Router events](https://nextjs.org/docs/app/api-reference/functions/use-router#router-events)

Импорт из `next/navigation` (из `next/router` — это Pages Router). Методы: `push(href, { scroll })`, `replace`, `back`, `forward`, `prefetch`, `refresh`.

`router.refresh()` заново запрашивает серверный рендер текущего маршрута. Состояние клиентских компонентов при этом **сохраняется**.

## redirect, permanentRedirect, notFound

📖 [redirect](https://nextjs.org/docs/app/api-reference/functions/redirect) · [Why 307 and 308](https://nextjs.org/docs/app/api-reference/functions/redirect#why-does-redirect-use-307-and-308) · [permanentRedirect](https://nextjs.org/docs/app/api-reference/functions/permanentRedirect) · [notFound](https://nextjs.org/docs/app/api-reference/functions/not-found)

```tsx
const post = await getPost(id)
if (!post) notFound()                            // ближайший not-found.tsx
if (post.moved) redirect(`/posts/${post.newId}`) // 307
```

- Работают **броском исключения**, поэтому их не оборачивают в `try/catch`.
- `redirect` → 307, `permanentRedirect` → 308, внутри Server Action оба → 303.
- Если стриминг уже начался, статус не поменять: редирект делается на клиенте через meta-тег, а `notFound()` оставляет 200 и добавляет `noindex`.

## Хуки состояния маршрута

📖 [usePathname](https://nextjs.org/docs/app/api-reference/functions/use-pathname) · [useSearchParams](https://nextjs.org/docs/app/api-reference/functions/use-search-params) · [useSelectedLayoutSegment](https://nextjs.org/docs/app/api-reference/functions/use-selected-layout-segment) · [useLinkStatus](https://nextjs.org/docs/app/api-reference/functions/use-link-status)

Только в клиентских компонентах:

| Хук | Возвращает |
| --- | --- |
| `usePathname()` | `/blog/hello` |
| `useSearchParams()` | read-only `URLSearchParams` |
| `useParams()` | `{ slug: 'hello' }` |
| `useSelectedLayoutSegment()` | активный сегмент на уровень ниже вызывающего layout |
| `useSelectedLayoutSegments()` | все активные сегменты ниже layout |
| `useLinkStatus()` | `pending` родительского `<Link>` во время перехода |

- `router.events` нет. Смену маршрута ловят эффектом на `[pathname, searchParams]`.
- Индикатор перехода: `useLinkStatus` внутри `<Link>` или `useTransition` вокруг `router.push`.
- `useSearchParams` в статическом маршруте требует `<Suspense>` вокруг компонента, иначе production-сборка падает: «Missing Suspense boundary with useSearchParams».

## History API для query

📖 [Native History API](https://nextjs.org/docs/app/getting-started/linking-and-navigating#native-history-api)

`window.history.pushState`/`replaceState` интегрированы с `usePathname` и `useSearchParams`. Сортировка и фильтры меняют адрес без запроса к серверу:

```tsx
const params = new URLSearchParams(searchParams.toString())
params.set('sort', 'asc')
window.history.pushState(null, '', `?${params.toString()}`)
```

## Частые ошибки понимания
- Ждать префетч в `next dev`. Он работает только в production.
- Динамический маршрут без `loading.tsx` и удивляться медленному клику: он не префетчится вовсе.
- `redirect()` внутри `try/catch`. `catch` перехватит служебное исключение.
- Импортировать `useRouter` из `next/router`. В App Router — `next/navigation`.
- Думать, что `router.refresh()` сбросит клиентское состояние. Он обновляет только серверную часть.

### Самопроверка
- Что получает браузер при мягком переходе и что при жёстком?
- Почему динамический маршрут без `loading.tsx` не префетчится?
- Какие коды дают `redirect` и `permanentRedirect` в компоненте и в Server Action?
- Как отследить смену страницы для аналитики без `router.events`?

## Связи
- [[Параллельные и перехватывающие маршруты]] — перехват и память слотов работают только при мягкой навигации.
- [[Монтирование при навигации в Next.js]] — что из дерева живёт и что пересоздаётся при этих переходах.
- [[Кеширование в Next.js]] — префетч кладёт сегменты в Router Cache, его время жизни — `staleTimes`.
- [[Proxy (middleware)]] — серверный редирект до рендера, раньше любого `redirect()` в компоненте.
- [[Transitions]] — навигация идёт как transition: старая страница видна, пока не готова новая, а `useTransition` даёт индикатор.
