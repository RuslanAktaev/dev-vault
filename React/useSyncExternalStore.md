---
tags: [react]
related: ["[[Context]]", "[[Кастомные хуки]]", "[[Redux Toolkit]]"]
---
# useSyncExternalStore

📖 [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore#subscribing-to-an-external-store) · [Subscribing to a browser API](https://react.dev/reference/react/useSyncExternalStore#subscribing-to-a-browser-api)

**Определение.** Подписывает компонент на источник данных, которым управляет не React: свой стор, `window`, `navigator.onLine`.

```js
const value = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

- **`subscribe(callback)`** — сохраняет колбэк туда, откуда его вызовут при изменении, и **возвращает отписку**.
- **`getSnapshot()`** — текущее значение. Пока данные не менялись, возвращает ту же ссылку: хук сравнивает снимки через `Object.is`. Новый объект на каждый вызов (`{ todos: store.todos }`) — бесконечный цикл.
- **`getServerSnapshot`** — для серверного рендера и гидрации. Без него рендер на сервере упадёт; в Next.js обязателен, даже если стор не трогает браузерные API.
- Данные меняют иммутабельно. Мутация на месте (`result.count++`) оставит ту же ссылку, и компонент не перерисуется.
- Если стор изменился во время transition, React переделает обновление как блокирующее, чтобы все компоненты показали одну версию.

## Подписка на браузер

```js
const windowStore = {
  subscribe: (listen) => {
    addEventListener("resize", listen);
    return () => removeEventListener("resize", listen);
  },
  getSnapshot: () => innerWidth,
  getServerSnapshot: () => 0,
};
const useWindowWidth = () =>
  useSyncExternalStore(windowStore.subscribe, windowStore.getSnapshot, windowStore.getServerSnapshot);
```

`addEventListener` — то же, что `listeners.add`, а обход слушателей браузером — то же, что `listeners.forEach`.

## Свой стор

```js
const listeners = new Set();
let result = {
  count: 0,
  increment: () => {
    result = { ...result, count: result.count + 1 };   // новый снимок
    listeners.forEach((listen) => listen());
  },
};
const counterStore = {
  subscribe: (listen) => {
    listeners.add(listen);
    return () => listeners.delete(listen);
  },
  getSnapshot: () => result,
};
const useCounter = () =>
  useSyncExternalStore(counterStore.subscribe, counterStore.getSnapshot, counterStore.getSnapshot);
```

Два независимых компонента с `useCounter()` обновляются вместе, без пропсов, контекста и `useState`. На сервере состояние модуля общее для всех запросов.

## Частые ошибки понимания
- **«`getSnapshot` может собирать новый объект».** Только ту же ссылку, пока данные не менялись.
- **«`subscribe` можно ничего не возвращать».** Тогда подписка не снимется.
- **«Изменятель создают внутри `subscribe`».** Тогда второй подписчик затрёт первого: стор и его методы общие.

### Самопроверка
- Напиши `useWindowWidth` и стор счётчика с несколькими подписчиками.
- Почему мутация на месте не перерисует компонент?
- Зачем третий аргумент?

## Связи
- [[Context]] — подписка на внешний стор вместо контекста, который будит всех потребителей.
- [[Кастомные хуки]] — подписку на внешний источник правильно делать этим хуком, а не эффектом с `useState`.
- [[Redux Toolkit]] — `useSelector` в react-redux построен на этом хуке: Redux-стор — внешний источник с подпиской.
