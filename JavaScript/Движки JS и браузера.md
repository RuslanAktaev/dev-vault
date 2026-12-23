---
tags: [javascript]
related: ["[[Hermes]]", "[[Event Loop]]", "[[Рендер в браузере]]", "[[Память и сборка мусора]]"]
---
# Движки JS и браузера

📖 [MDN: JavaScript technologies overview](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/JavaScript_technologies_overview)

**Определение.** JS-движок выполняет JavaScript. Движок браузера отвечает за DOM, стили, layout и отрисовку и подключает JS-движок. `fetch`, таймеры и WebSocket даёт окружение (Web API в браузере, свои API в Node), а не сам язык.

| Где | Движок браузера | JS-движок |
|---|---|---|
| Chrome, Edge, Opera, Яндекс | Blink | V8 |
| Firefox | Gecko | SpiderMonkey |
| Safari | WebKit | JavaScriptCore |
| Node, Deno | нет | V8 |
| Bun | нет | JavaScriptCore |
| React Native | нет | Hermes (можно JavaScriptCore) |

На iPhone почти все браузеры работают на WebKit и JavaScriptCore.

## React Native

📖 [RN: Using Hermes](https://reactnative.dev/docs/hermes) · [RN 0.84: Hermes V1 by Default](https://reactnative.dev/blog/2026/02/11/react-native-0.84)

- JS-движок по умолчанию Hermes (с RN 0.70), с RN 0.84 по умолчанию Hermes V1. Можно подключить JavaScriptCore.
- Движка браузера нет: Fabric рендерит нативные компоненты, Yoga считает раскладку, JSI связывает JS с нативным кодом. Бандлер — Metro.

## Частые ошибки понимания
- **«V8 рисует страницу».** Рисует движок браузера (Blink). V8 только выполняет JS.
- **«Chrome на iPhone работает на Blink».** На iOS почти все браузеры используют WebKit.
- **«`setTimeout` — часть JavaScript».** Его даёт окружение.

### Самопроверка
- Чем движок браузера отличается от JS-движка?
- Какой JS-движок у Node, у Bun, у React Native?
- Почему код, работающий в Chrome на Android, может вести себя иначе в Chrome на iPhone?

## Связи
- [[Hermes]] — JS-движок React Native: байткод на сборке, без JIT.
- [[Event Loop]] — очереди и таймеры даёт окружение, а не движок.
- [[Рендер в браузере]] — что делает движок браузера: DOM, CSSOM, layout, paint.
- [[Память и сборка мусора]] — сборщик мусора — часть JS-движка.
