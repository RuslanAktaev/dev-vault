---
tags: [nextjs]
related: ["[[Файловые конвенции App Router]]", "[[Рендеринг в App Router]]", "[[Server Actions]]", "[[SSR-SSG-ISR]]", "[[Rehydration]]", "[[Virtual DOM]]"]
---
# App Router и Server Components

## App Router

📖 [Next.js: Layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages) · [Nesting layouts](https://nextjs.org/docs/app/getting-started/layouts-and-pages#nesting-layouts)

Файловый роутинг в `app/`, построенный на React Server Components: папка — сегмент URL, `page.tsx` — страница, `layout.tsx` — обёртка, которая **сохраняет состояние** при навигации между дочерними маршрутами. Файлы и папки-соглашения — в [[Файловые конвенции App Router]].

## Server Components (RSC)

📖 [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) · [React: Server Components](https://react.dev/reference/rsc/server-components)

Компоненты **по умолчанию серверные**:
- рендерятся только на сервере, их код **не попадает в клиентский бандл**;
- могут быть `async` и получать данные напрямую (БД, секреты);
- без state, эффектов, обработчиков событий и контекста.

| | Серверный | Клиентский |
| --- | --- | --- |
| `async`/`await` в теле | да | нет |
| БД, секреты, файлы | да | нет |
| `useState`, `useEffect`, `onClick` | нет | да |
| `window`, `localStorage` | нет | да |
| В JS-бандле | нет | да |
| Рендерит серверные компоненты | да | только переданные как `children`/проп |

Асинхронным может быть **только серверный** компонент. В клиентском `await` живёт в обработчиках, во вложенной async-функции внутри `useEffect` или в библиотеке данных (TanStack Query, RTK Query, SWR). Дождаться промиса прямо в теле клиентского компонента можно только через `use(promise)` из React 19: компонент приостанавливается, выше нужен `Suspense`. Промис обычно создают в серверном компоненте и передают пропсом.

## Что получает браузер

📖 [On the server](https://nextjs.org/docs/app/getting-started/server-and-client-components#on-the-server) · [First load](https://nextjs.org/docs/app/getting-started/server-and-client-components#on-the-client-first-load) · [Subsequent navigations](https://nextjs.org/docs/app/getting-started/server-and-client-components#subsequent-navigations)

**RSC payload** — компактное сериализованное дерево: результат серверных компонентов, заглушки на местах клиентских со ссылками на их JS, и пропсы, которые серверные передают клиентским.

Первая загрузка:
1. Сервер рендерит серверные компоненты в RSC payload.
2. Из payload и клиентских компонентов React на сервере делает HTML.
3. Браузер сразу показывает HTML: быстрый, но неинтерактивный предпросмотр.
4. Payload сопоставляет серверное и клиентское деревья.
5. Гидрация клиентских компонентов. Серверные не гидрируются.

При следующих переходах приходит **только payload**, без HTML. Клиентский React встраивает его в дерево через reconciliation, не теряя состояние клиентских компонентов.

## Client Components

📖 [React: 'use client'](https://react.dev/reference/rsc/use-client) · [Serializable types](https://react.dev/reference/rsc/use-client#serializable-types) · [Interleaving server and client components](https://nextjs.org/docs/app/getting-started/server-and-client-components#interleaving-server-and-client-components)

`'use client'` — **граница**: сам модуль и всё, что он импортирует, попадают в клиентский бандл.
- Client components **тоже рендерятся на сервере в HTML** (SSR) и затем гидрируются.
- Props через границу должны быть сериализуемыми: примитивы, объекты, массивы, `Date`, `Promise`. Функции нельзя, кроме Server Actions.
- Серверный компонент можно передать в клиентский как `children` или проп, но **нельзя импортировать** в клиентском модуле: он станет клиентским.

```tsx
// app/page.tsx (серверный)
import Modal from './ui/modal' // 'use client'
import Cart from './ui/cart'   // серверный, рендерится на сервере

export default function Page() {
  return <Modal><Cart /></Modal>
}
```

**Server Actions** (`'use server'`) — функции, которые вызываются с клиента и выполняются на сервере. Подробно — в [[Server Actions]].

## Провайдеры и защита серверного кода

📖 [Context providers](https://nextjs.org/docs/app/getting-started/server-and-client-components#context-providers) · [Preventing environment poisoning](https://nextjs.org/docs/app/getting-started/server-and-client-components#preventing-environment-poisoning)

- Контекст делают клиентским провайдером, который принимает `children`, и оборачивают им серверное дерево в layout. Провайдер ставят **как можно глубже**.
- Пакет `server-only`: импорт такого модуля в клиентском коде ломает сборку. Так защищают секреты и серверную логику.
- Текущий URL в серверном компоненте не прочитать: так layout сохраняет состояние между переходами. Нужные части пути берут из `params`, полный путь — `usePathname()` в клиентском.

## Ошибка гидрации: usePathname и rewrite

📖 [usePathname](https://nextjs.org/docs/app/api-reference/functions/use-pathname)

Хуки рендера (`useState`, `usePathname`) выполняются и на сервере, и на клиенте. Эффекты — только в браузере.

**Rewrite** (в `next.config.js` или `NextResponse.rewrite()` в proxy) обслуживает запрос другим маршрутом, не меняя адрес. Если статически пререндеренная страница `/` открыта через rewrite `/about → /`, то в HTML `usePathname()` вернул `/`, а на клиенте вернёт `/about`. Получается ошибка гидрации.

Решение из документации: при первом рендере отдавать стабильное значение, а реальный путь подставлять в эффекте и только в маленьком изолированном фрагменте.

```tsx
const pathname = usePathname()
const [clientPathname, setClientPathname] = useState('')
useEffect(() => setClientPathname(pathname), [pathname])
```

## Частые ошибки понимания
- `'use client'` = «рендерится только в браузере». Нет: это граница бандла, SSR всё равно есть.
- Ставить `'use client'` в каждый файл или на всю страницу. Нужно только в точке входа клиентского поддерева. Лучше выносить интерактивность в листья: кнопку, форму, фильтр.
- Ожидать, что `useState` или контекст работают в server component.
- Передавать через границу функции и классы без учёта сериализации.
- Импортировать серверный компонент в клиентский. Передавайте его как `children`.
- Писать `useEffect` + `fetch` для данных страницы. Серверный компонент делает `await` сам, без состояния загрузки.

### Самопроверка
- Что лежит в RSC payload и чем отличаются первая загрузка и следующие переходы?
- Как показать серверный `<Cart>` внутри клиентской `<Modal>`?
- Почему провайдер контекста — клиентский компонент и где его ставить?
- Откуда берётся ошибка гидрации у `usePathname` при rewrite?

## Связи
- [[Файловые конвенции App Router]] — какие файлы образуют маршрут и какие из них обязаны быть клиентскими.
- [[Рендеринг в App Router]] — когда серверные компоненты рендерятся: на сборке, на запросе или частично.
- [[Server Actions]] — мутации через `'use server'`, единственные функции, которые можно передать через границу.
- [[SSR-SSG-ISR]] — стратегия рендеринга маршрута в App Router выводится из данных в серверных компонентах.
- [[Rehydration]] — гидрируются только client components.
- [[Virtual DOM]] — RSC payload — дерево элементов, которое клиент встраивает в своё дерево через reconciliation.
