---
tags: [nextjs]
related: ["[[Навигация в App Router]]", "[[Файловые конвенции App Router]]", "[[Параллельные и перехватывающие маршруты]]", "[[Routing]]", "[[StrictMode и Activity]]"]
---
# Монтирование при навигации в Next.js

📖 [Layouts: caveats](https://nextjs.org/docs/app/api-reference/file-conventions/layout#caveats) · [Template behavior](https://nextjs.org/docs/app/api-reference/file-conventions/template#behavior)

При мягкой навигации Next.js делает **частичный рендер**: обновляется только изменившаяся часть дерева сегментов, общие родительские layout остаются на месте. Что именно происходит со страницей, которую покидают, зависит от режима: без Cache Components она размонтируется, с ними прячется через `<Activity>`.

## Без Cache Components

📖 [Templates during navigation and remounting](https://nextjs.org/docs/app/api-reference/file-conventions/template#templates-during-navigation-and-remounting)

```text
app/
  layout.tsx              ← корень
  dashboard/
    layout.tsx            ← L1
    template.tsx          ← T1
    page.tsx              ← /dashboard
    settings/page.tsx     ← /dashboard/settings
    [id]/page.tsx         ← /dashboard/42
```

| Переход | Корневой layout | `dashboard/layout` | `dashboard/template` | Страница |
| --- | --- | --- | --- | --- |
| `/dashboard` → `/dashboard/settings` | живёт | живёт | пересоздаётся | новая |
| `/dashboard/1` → `/dashboard/2` | живёт | живёт | пересоздаётся | новая |
| `/dashboard` → `/other` | живёт | уходит | уходит | уходит |
| `?tab=a` → `?tab=b` | живёт | живёт | живёт | та же, перерендер с новым `searchParams` |

- **Живёт** — `useState` не сбрасывается, `useEffect` не перезапускается, DOM тот же.
- **Пересоздаётся** — новый экземпляр: состояние сброшено, эффекты заново. Template пересоздаётся при смене своего сегмента, включая значение динамического параметра, но не при смене только query.
- **Слоты** при мягкой навигации хранят активное состояние, даже если оно не совпадает с URL.
- **Жёсткая навигация** (F5, `<a>`, ввод URL, смена корневого layout) сбрасывает всё.

Проверить можно пробником в layout, template и page:

```tsx
'use client'
import { useEffect, useState } from 'react'

export function Probe({ name }: { name: string }) {
  const [count, setCount] = useState(0)
  useEffect(() => {
    console.log(`[${name}] mount`)
    return () => console.log(`[${name}] unmount`)
  }, [name])
  return <button onClick={() => setCount(count + 1)}>{name}: {count}</button>
}
```

В dev Strict Mode монтирует дважды, лишние логи при первом заходе — норма.

## С Cache Components: страницы прячутся через Activity

📖 [cacheComponents: Navigation with Activity](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents#navigation-with-activity) · [Preserving UI state](https://nextjs.org/docs/app/guides/preserving-ui-state) · [bfcacheId](https://nextjs.org/docs/app/api-reference/functions/use-router#bfcacheid)

С `cacheComponents: true` ушедшая страница **не размонтируется**: React `<Activity>` прячет её через `display: none`. Сохраняются `useState`, черновики форм, скролл, раскрытые `<details>`, позиция видео.

- В DOM **до 3 маршрутов** (1 видимый и 2 скрытых). Самый давно показанный вытесняется и при возврате рендерится заново.
- `router.bfcacheId` — идентификатор сегмента. **Меняется** при push и replace. **Не меняется** при back/forward, `refresh()` и смене только search или hash.
- `<form key={bfcacheId}>` сбрасывает форму на новых переходах и сохраняет её на back/forward. Документация называет это инструментом миграции и советует сбрасывать по месту.

Проверено экспериментом (Next.js 16.4.5, React 19.3.0, production, Playwright), в документации этого нет:
- `replace` оставляет прежнюю страницу скрытой в DOM, как и `push`. Отличие только в истории браузера: туда нельзя вернуться через `back`.
- Цепочка `replace` a → b → c → d ведёт себя как цепочка `push`: максимум 3 страницы в DOM, `bfcacheId` новый каждый раз, `history.length` не растёт.
- `push` на ещё сохранённую страницу показывает её с прежним состоянием, без mount, но с новым `bfcacheId`.
- `back`/`forward`: mount нет, только cleanup и setup эффектов.
- `replace` на тот же URL или с другим search: ничего не меняется, эффекты не вызываются.
- Не проверено: рендер вытесненной страницы при возврате, `router.refresh()`.

### Эффекты при скрытии и показе

📖 [Effect and media cleanup](https://nextjs.org/docs/app/guides/preserving-ui-state#effect-and-media-cleanup) · [Distinguishing first mount](https://nextjs.org/docs/app/guides/preserving-ui-state#distinguishing-first-mount-from-re-show)

- Скрытие = cleanup всех эффектов, показ = setup заново. Эффект срабатывает при **каждом** показе. Первое монтирование отличают по `ref`: он не сбрасывается.
- Cleanup `useLayoutEffect` выполняется синхронно до скрытия: так закрывают меню без вспышки старого состояния.
- `display: none` не останавливает `<video>` и `<audio>`: паузу ставят в cleanup `useLayoutEffect`.

### Что сбрасывать вручную

📖 [Choosing what to preserve](https://nextjs.org/docs/app/guides/preserving-ui-state#choosing-what-to-preserve) · [Testing](https://nextjs.org/docs/app/guides/preserving-ui-state#testing)

| Случай | Как |
| --- | --- |
| Меню, popover | cleanup `useLayoutEffect` или `onNavigate` у `<Link>` |
| Форма после отправки | сбросить состояние в обработчике до `router.push` |
| Устаревшее «Сохранено» | cleanup `useLayoutEffect` с флагом в `ref` |
| Все поля формы | callback ref, который вызывает `form.reset()` при скрытии |
| Диалог с эффектом инициализации | открытость из search-параметра, а не из `useState` |
| Смена пользователя | `key={userId}`; при выходе `window.location.href`, а не `router.push` |
| Глобальные стили страницы | `media` у `<style>`: `''` видна, `'not all'` скрыта |

E2E-тесты: скрытые страницы остаются в DOM. В Playwright `getByRole` их пропускает, а `getByLabel`, `getByPlaceholder` и `locator` находят. Нужен `.filter({ visible: true })`.

## Частые ошибки понимания
- Ждать перезапуска эффекта layout при переходе между его дочерними страницами. Layout живёт, реагировать надо на `usePathname`.
- Считать, что `replace` уничтожает страницу. С Cache Components она остаётся скрытой в DOM.
- С Cache Components ждать, что эффект страницы выполнится один раз. Он срабатывает на каждый показ.
- Переносить сюда модель React Navigation. Там экран под верхним живёт и **не** чистит эффекты, а при `back` верхний размонтируется. Здесь скрытая страница чистит эффекты, а `back` ничего не размонтирует.

### Самопроверка
- Что происходит с template при смене `/dashboard/1` на `/dashboard/2` и при смене только `?tab`?
- Почему layout не получает `searchParams`?
- Когда меняется `bfcacheId` и как с его помощью сбросить форму только на новых переходах?
- Сколько страниц держит Activity и какая вытесняется первой?

## Связи
- [[Навигация в App Router]] — какие переходы мягкие, а какие жёсткие.
- [[Файловые конвенции App Router]] — layout и template как файлы, их пропсы.
- [[Параллельные и перехватывающие маршруты]] — слоты хранят состояние, `default.tsx` — что будет после жёсткой загрузки.
- [[Routing]] — та же задача в React Navigation: что размонтируется при push, pop и replace.
- [[StrictMode и Activity]] — как `<Activity>` прячет компонент: state и DOM живут, эффекты очищаются.
