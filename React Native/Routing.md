---
tags: [react-native]
related: ["[[Expo Router]]", "[[Deep Links]]", "[[Монтирование при навигации в Next.js]]", "[[Утечки памяти]]"]
---
# Routing

📖 [React Navigation: Getting started](https://reactnavigation.org/docs/getting-started) · [Expo Router: Core concepts](https://docs.expo.dev/router/basics/core-concepts/)

Навигация в RN строится не на URL, как в вебе, а на **стеке экранов** и дереве навигаторов.

## React Navigation

📖 [Native Stack](https://reactnavigation.org/docs/native-stack-navigator) · [Nesting navigators](https://reactnavigation.org/docs/nesting-navigators) · [Navigation state](https://reactnavigation.org/docs/navigation-state/) · [Params](https://reactnavigation.org/docs/params#what-should-be-in-params) · [Deep linking](https://reactnavigation.org/docs/deep-linking) · [TypeScript](https://reactnavigation.org/docs/typescript)

- Навигаторы: **stack** (`native-stack` использует нативные примитивы UINavigationController / Fragment), **tabs**, **drawer**. Навигаторы вкладываются друг в друга.
- Состояние навигации — дерево: `{ routes, index }` на каждом уровне.
- Params передаются между экранами и должны быть **сериализуемыми** (нужно для deep links и восстановления состояния).
- Deep linking — конфиг `linking` сопоставляет URL с экранами.
- Типизация: `ParamList` для каждого навигатора.

## Expo Router

📖 [Expo Router: Introduction](https://docs.expo.dev/router/introduction/)

Файловый роутинг **поверх** React Navigation: файл = экран = URL, `_layout.tsx` = навигатор, deep links без отдельного конфига. Подробно — в [[Expo Router]].

## Частые ошибки понимания

📖 [Navigation lifecycle](https://reactnavigation.org/docs/navigation-lifecycle/) · [Stack actions](https://reactnavigation.org/docs/stack-actions/) · [navigate no longer goes back](https://reactnavigation.org/docs/upgrading-from-6.x/#the-navigate-method-no-longer-goes-back-use-popto-instead) · [Navigating to a nested screen](https://reactnavigation.org/docs/nesting-navigators#navigating-to-a-screen-in-a-nested-navigator)

- **Экран под верхним не размонтируется**, когда поверх открывают новый (`push`, `navigate` на новый экран). `useEffect` не перезапустится при возврате. Для этого есть `useFocusEffect` / `useIsFocused`.
  - Размонтируются экраны, которые **уходят из стека**: верхний при `goBack`/`pop`, текущий при `replace`, все выше цели при `popTo`/`popToTop`, весь стек при `reset`.
  - С v7 `navigate` на экран, который уже есть в стеке, назад не возвращается. Для этого есть `popTo` или `navigate(name, params, { pop: true })`.
  - Вкладки в tabs после первого открытия тоже остаются смонтированными.
- Передавать в params функции или большие объекты. Лучше id + загрузка данных на экране.
- Навигация во вложенный навигатор: `navigate('Parent', { screen: 'Child', params })`, а не напрямую.
- Ожидать веб-семантики истории. Stack — это push/pop, а не history API.

## Связи
- [[Expo Router]] — файловый роутер, который строит дерево навигаторов React Navigation из папки `app/`; там конвенции, методы `router`, модалки, защита и тесты.
- [[Deep Links]] — в React Navigation диплинки требуют ручного `linking`-конфига; в Expo Router каждый экран достижим по ссылке сам.
- [[Монтирование при навигации в Next.js]] — та же задача в вебе: там уходящая страница размонтируется или прячется через `<Activity>`, а не остаётся под верхним экраном.
- [[Утечки памяти]] — экран под верхним продолжает жить, и его подписки и таймеры тоже; без cleanup они копятся.
