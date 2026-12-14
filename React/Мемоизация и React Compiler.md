---
tags: [react]
related: ["[[Рендер и key]]", "[[Context]]", "[[Transitions]]"]
---
# Мемоизация и React Compiler

**Определение.** `memo` пропускает ререндер компонента, если пропсы не изменились (поверхностно, через `Object.is`). `useMemo` кэширует значение, `useCallback` — функцию между рендерами. React Compiler делает то же автоматически на этапе сборки.

## memo и useCallback

📖 [memo: minimizing props changes](https://react.dev/reference/react/memo#minimizing-props-changes) · [useCallback: skipping re-rendering](https://react.dev/reference/react/useCallback#skipping-re-rendering-of-components)

Стрелка, переданная в `memo`-компонент, создаётся заново каждый рендер родителя, ссылка новая — `memo` не защищает. Лечится `useCallback`:

```jsx
const handleClick = useCallback(() => console.log('click'), []);
return <Child onClick={handleClick} />;
```

`useCallback` сам по себе ничего не ускоряет. Смысл только с потребителем, который сравнивает ссылки: `memo`-компонентом или массивом зависимостей.

## useMemo

📖 [Should you add useMemo everywhere?](https://react.dev/reference/react/useMemo#should-you-add-usememo-everywhere)

- Пересчёт только при смене зависимостей. Даёт кэш и стабильную ссылку для `memo` и эффектов.
- Производное значение без кэша и ссылки не требует `useMemo`, его просто считают в теле.
- На дешёвых операциях бесполезен: хранение и сравнение зависимостей тоже стоят работы.

## React Compiler

📖 [Introduction](https://react.dev/learn/react-compiler/introduction) · [Installation](https://react.dev/learn/react-compiler/installation)

Babel-плагин `babel-plugin-react-compiler`, а не сборщик. На сборке добавляет кэширование в компоненты, рантайм React не меняет.

- Мемоизирует значения в теле компонента и кастомного хука: вычисления, функции, объекты, JSX. В примере выше `useCallback` и `memo` писать не нужно.
- Вызовы хуков и функции вне компонентов не мемоизирует. Первый рендер не ускоряет.
- Работает только на коде, соблюдающем Rules of React; компонент с нарушениями пропускает.
- `useMemo` / `useCallback` остаются запасным выходом (значение в зависимостях эффекта). Существующую мемоизацию без тестов не удаляют.
- `"use no memo"` исключает компонент; в `compilationMode: 'annotation'` компилируются только компоненты с `"use memo"`.

| Стек | Как включить |
|---|---|
| Next.js 16+ | `babel-plugin-react-compiler` + `reactCompiler: true` в `next.config.ts` (в 15 — в `experimental`) |
| Expo | `experiments.reactCompiler: true` в `app.json`; с SDK 54 Babel настраивается сам |
| Чистый Babel | плагин первым в `plugins` |

**Babel** — транспайлер: код → AST → плагины правят дерево → код. Работает с файлами по одному, а сборщик (Vite, webpack, Metro) собирает граф зависимостей в бандлы.

## Profiler

📖 [Profiler](https://react.dev/reference/react/Profiler)

Сначала замер, потом оптимизация.

- Вкладка Profiler в React DevTools: запись, причина рендера (props, state, hook).
- **Commit** «1 / 9» — первый из девяти коммитов записи. Справа «What caused this update?» — какой компонент запустил коммит.
- **Flamegraph** — дерево на момент коммита. Цветные блоки рендерились (жёлтый дольше), серые — нет. **Ranked** — только рендерившиеся, по времени.
- `3.2ms of 101.6ms` — собственное время и время поддерева.
- Компонент `<Profiler id onRender>` вызывает `onRender` на каждый коммит поддерева; в проде по умолчанию отключён.

Список перерисовывается при вводе в соседний input: вынести state input в свой компонент, затем `memo` со стабильными пропсами, `useDeferredValue`, debounce, виртуализация.

## Частые ошибки понимания
- **«`useCallback` ускоряет».** Без потребителя, сравнивающего ссылки, только добавляет работу.
- **«React Compiler — новый сборщик».** Это Babel-плагин внутри существующего пайплайна.
- **«С компилятором `useMemo` больше не нужен никогда».** Остаётся для точного контроля, например зависимостей эффекта.

### Самопроверка
- Почему `memo` не спасает ребёнка, которому передают стрелку?
- Когда `useMemo` лишний?
- Что мемоизирует React Compiler и чего не трогает?
- Как найти в Profiler, кто запустил коммит?

## Связи
- [[Рендер и key]] — композиция через `children` избавляет от `memo` без кода.
- [[Context]] — `useMemo` стабилизирует `value` провайдера; `memo` от контекста не защищает.
- [[Transitions]] — `useDeferredValue` даёт выигрыш, только если тяжёлый список в `memo` или под компилятором.
