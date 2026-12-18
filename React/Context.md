---
tags: [react]
related: ["[[Мемоизация и React Compiler]]", "[[Паттерны компонентов]]", "[[useSyncExternalStore]]", "[[Redux Toolkit]]"]
---
# Context

📖 [Passing data deeply with context](https://react.dev/learn/passing-data-deeply-with-context) · [Optimizing re-renders](https://react.dev/reference/react/useContext#optimizing-re-renders-when-passing-objects-and-functions)

**Определение.** Context передаёт значение вниз по дереву без пропсов. Потребитель (`useContext`) перерендеривается при любом изменении `value`, которое сравнивается по ссылке через `Object.is`.

```jsx
// Плохо: новый объект на каждый рендер провайдера — все потребители перерендерятся
<UserContext.Provider value={{ user, setUser }}>

// 1. Стабилизировать ссылку
const value = useMemo(() => ({ user, setUser }), [user]);

// 2. Разделить state и actions
<UserStateContext.Provider value={user}>
  <UserActionsContext.Provider value={setUser}>{children}</UserActionsContext.Provider>
</UserStateContext.Provider>
```

- `setUser` из `useState` стабилен, в зависимости `useMemo` его не пишут.
- Подписаться на часть `value` нельзя. Кнопка выхода, которой нужен только `setUser`, читает отдельный контекст и не перерендеривается при смене `user`.
- `memo` на потребителе от ререндера по контексту не защищает.
- Компилятор закэширует объект в `value`, но разделение контекстов — архитектурное решение, его он не сделает.
- Ререндеры обычно не критичны. Узкие места — частые обновления при многих потребителях. Сначала Profiler.

## Частые ошибки понимания
- **«`memo` спасёт потребителя».** Контекст проходит мимо `memo`.
- **«Потребитель реагирует только на поле, которое читает».** На любое изменение `value`.

### Самопроверка
- Почему `value={{ user, setUser }}` будит всех потребителей?
- Два способа это исправить.
- Как сделать, чтобы компонент с `setUser` не ререндерился при смене `user`?

## Связи
- [[Мемоизация и React Compiler]] — `useMemo` для `value`; `memo` от контекста не спасает.
- [[Паттерны компонентов]] — compound components раздают state потомкам через context.
- [[useSyncExternalStore]] — внешний стор с подпиской: альтернатива контексту для часто меняющихся данных.
- [[Redux Toolkit]] — `Provider` Redux тоже передаёт стор через контекст, но компоненты подписываются на выбранный кусок и не перерисовываются все разом.
