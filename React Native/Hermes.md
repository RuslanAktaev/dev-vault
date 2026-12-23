---
tags: [react-native]
related: ["[[New Architecture]]", "[[JSI]]", "[[Потоки и ворклеты]]", "[[Холодный старт]]", "[[Движки JS и браузера]]", "[[Память и сборка мусора]]", "[[Сборка и транспиляция]]"]
---
# Hermes

📖 [RN: Using Hermes](https://reactnative.dev/docs/hermes) · [Hermes на GitHub](https://github.com/facebook/hermes/blob/main/README.md)

**Определение.** Hermes — JS-движок от Meta, сделанный под React Native. Написан на C++ и используется в RN по умолчанию с 0.70. Заменил **JavaScriptCore (JSC)**; V8 и SpiderMonkey в RN по умолчанию никогда не стояли. Hermes только исполняет JS приложения: про UI и натив он ничего не знает.

## Главная идея: AOT вместо JIT

📖 [Hermes: Design](https://github.com/facebook/hermes/blob/main/doc/Design.md)

- JS компилируется в байткод (`.hbc`) **заранее, на этапе сборки**, а не парсится на устройстве при запуске.
- **Плюсы:** быстрее старт (TTI), меньше потребление памяти, меньше размер приложения.
- **Минус:** нет JIT, поэтому тяжёлые вычисления на чистом JS могут работать медленнее, чем в движке с JIT.

## Из чего состоит

📖 [Hermes: Design](https://github.com/facebook/hermes/blob/main/doc/Design.md) · [Hermes: Hades GC](https://github.com/meta/hermes/blob/main/doc/Hades.md) · [Glossary: JSI](https://reactnative.dev/architecture/glossary#javascript-interfaces-jsi)

| Часть | Когда работает | Что делает |
|---|---|---|
| Компилятор | На сборке | JS → байткод |
| VM | В рантайме | Исполняет байткод, GC (Hades: два поколения, основная работа в фоновом потоке) |
| Реализация [[JSI]] | В рантайме | `HermesRuntime` реализует `jsi::Runtime`, через неё RN встраивает движок |

## Что есть в Hermes «из коробки»

📖 [RN: JavaScript environment](https://reactnative.dev/docs/javascript-environment) · [Polyfills](https://reactnative.dev/docs/javascript-environment#polyfills)

- Сам язык: `Array`, `Promise`, `Map`, `JSON` и т. д.
- JSI и `HermesInternal`.
- **Нет** `fetch`, таймеров и `console` как платформенных API: эту среду собирает RN из полифилов и нативных модулей. Браузерных API (`DOM`, `window`) нет вовсе.
- Что RN регистрирует в рантайме при старте — в [[JSI]].

## Бандл

📖 [Metro: Concepts](https://metrobundler.dev/docs/concepts) · [EAS Update](https://docs.expo.dev/eas-update/introduction/)

- **Release:** Metro склеивает и минифицирует JS, Hermes компилирует его в байткод. Файл лежит в приложении: на Android — `assets/index.android.bundle`, на iOS — `main.jsbundle`.
- **Dev:** бандла в приложении нет, Metro раздаёт его по сети.
- **OTA-обновления** (EAS Update, CodePush) возможны именно потому, что JS-бандл — отдельный файл, его можно подменить. Нативный код так обновить нельзя, нужна новая сборка через стор.

## Отладка и профилирование

📖 [React Native DevTools](https://reactnative.dev/docs/react-native-devtools) · [Performance panel](https://reactnative.dev/docs/react-native-devtools#performance-since-083)

React Native DevTools и Hermes sampling profiler.

## Hermes V1

📖 [RN 0.82: Experimental Hermes V1](https://reactnative.dev/blog/2025/10/08/react-native-0.82#experimental-hermes-v1) · [RN 0.84: Hermes V1 by Default](https://reactnative.dev/blog/2026/02/11/react-native-0.84)

Следующее поколение с улучшенными компилятором и VM. В RN 0.82 — экспериментальный opt-in, с RN 0.84 включён по умолчанию.

## Частые ошибки понимания
- **«Hermes — часть новой архитектуры».** Это отдельный движок, он работает и со старой архитектурой. Новая архитектура держится на [[JSI]], который движок-независим.
- **«Hermes заменил V8».** Заменил JSC.
- **«Hermes всегда быстрее».** Быстрее старт и меньше память, но без JIT тяжёлый чистый JS может быть медленнее.
- **«`fetch` и `setTimeout` — часть движка».** Их добавляет RN поверх движка.
- **«Если Hermes на C++, JSI не нужен».** Движок на C++ ничего не знает о RN. [[JSI]] — интерфейс, через который C++-код RN регистрирует в движке свои функции и объекты и работает с JS-значениями.

## Связи
- [[New Architecture]] — Hermes называют рядом с новой архитектурой, но формально это отдельная часть.
- [[JSI]] — Hermes реализует `jsi::Runtime`, через JSI RN добавляет в движок нативные функции.
- [[Потоки и ворклеты]] — Hermes выполняет и основной RN Runtime на JS-потоке, и UI Runtime ворклетов.
- [[Холодный старт]] — байткод снимает парсинг бандла с этапа запуска.
- [[Движки JS и браузера]] — Hermes среди других JS-движков; в RN нет движка браузера.
- [[Память и сборка мусора]] — общие принципы GC, Hades — их реализация в Hermes.
- [[Сборка и транспиляция]] — Metro собирает бандл, который Hermes компилирует.
