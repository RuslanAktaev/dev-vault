---
tags: [typescript]
related: ["[[Модули в TypeScript]]", "[[declare module и .d.ts]]", "[[type и interface]]"]
---
# Declarations

**Определение.** Объявления в TS создают сущности в одном или нескольких **пространствах имён**: *значений* (value), *типов* (type) и *namespace*. Отдельный вид — **ambient-объявления** (`declare`, `.d.ts`): они описывают то, что существует в рантайме, но JS не генерируют.

## Пространства объявлений

📖 [Declaration merging: basic concepts](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#basic-concepts)

| Объявление | value | type |
|---|---|---|
| `interface`, `type` | — | ✔ |
| `const` / `let` / `function` | ✔ | — |
| `class`, `enum` | ✔ | ✔ |
| `namespace` | ✔ (если есть значения) | ✔ |

Поэтому `class Foo` можно использовать и как значение, и как тип, а `interface` — только как тип.

## declare

📖 [Declaration files: introduction](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html) · [Ambient modules](https://www.typescriptlang.org/docs/handbook/modules/reference.html#ambient-modules)

`declare` говорит компилятору: **«это существует в рантайме, вот тип, кода не генерируй»**. Из JS такие объявления исчезают полностью. Это утверждение, а не проверка.

`declare` пишут перед тем, у чего **нет реализации в этом файле**: значения, тела функции, кода класса. Без него TS решит, что реализацию забыли.

```ts
const X = 'abc';                 // значение есть: declare не нужен
declare const Y: string;         // значение снаружи: declare нужен
declare function g(): number;    // тела нет: declare нужен
declare class Client { connect(): void }
declare enum Direction { Up, Down }       // enum из кодогенерации, JS не создаётся
declare namespace MyLib { function init(): void }
declare module 'untyped-lib' { export function foo(): string }
declare global { interface Window { myFlag: boolean } }
```

| Что пишешь | `declare` |
|---|---|
| с реализацией: `const X = 1`, `function f() {}`, `class A {}` | не нужен |
| без реализации в `.ts` | **нужен**, иначе `'const' declarations must be initialized` / `Function implementation is missing` |
| без реализации на верхнем уровне `.d.ts` | нужен `declare` **или** `export`, иначе TS1046 |
| `interface`, `type` | не нужен никогда, реализации у них не бывает. `declare interface` в `.ts` допустим, но ничего не меняет |
| `declare module 'x' { }`, `declare global { }` | часть синтаксиса, пишется всегда |
| объявления **внутри** `declare module` / `declare global` | **нельзя**: блок уже ambient (`A 'declare' modifier cannot be used in an already ambient context`, у `interface` — TS1038) |

- `declare module` внутри `declare global` писать нельзя: это два отдельных блока верхнего уровня.
- `export const X: string;` в обычном `.ts` — ошибка TS1155. `export declare const X: string;` в `.ts` допустим, но значения в рантайме не будет.
- Если реализацию пишешь сам на TS, `declare` не нужен: обычный `export`. `declare` — для чужого JS, глобального скрипта, нативного модуля, значения от бандлера.

Перегрузки и функция со статикой:

```ts
declare function createElement(tag: 'div'): HTMLDivElement;
declare function createElement(tag: string): HTMLElement;

declare function MyPlugin(el: HTMLElement): void;
declare namespace MyPlugin {
  const version: string;
  function extend(fn: Function): void;
}
```

Как `declare module`, `declare global` и `.d.ts` работают с модулями — в [[declare module и .d.ts]].

## Declaration merging

📖 [Merging interfaces](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#merging-interfaces) · [Namespaces with classes, functions, enums](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#merging-namespaces-with-classes-functions-and-enums) · [Disallowed merges](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#disallowed-merges)

Одноимённые объявления **в одном скоупе** сливаются в одно, если это позволяет их вид. Важны не файлы, а скоуп.

| Что с чем | Результат |
|---|---|
| `interface` + `interface` | сливаются, поля складываются |
| то же, поле с одним именем и разным типом | ошибка TS2717 |
| то же, метод с одним именем и разными аргументами | перегрузки |
| `class` + `interface` | у класса появляются поля интерфейса |
| `namespace` + `namespace` | экспортированные члены складываются; член без `export` во втором блоке не виден |
| `namespace` + `class` / `function` / `enum` | `namespace` добавляет статические члены. Так функции дают свойства |
| то же, но `namespace` выше класса | ошибка TS2434: `namespace` должен идти после |
| `enum` + `enum` | члены складываются |
| `declare module 'x'` + `declare module 'x'` в script-файлах | экспорты складываются |
| `type` + `type`, `class` + `class` | «Duplicate identifier» |
| `const` / `let` + одноимённое | ошибка TS2451 |
| `function` + `function` с телами | ошибка TS2393 |

Поэтому `type` и `interface` почти взаимозаменяемы, но слияние и augmentation есть только у `interface`.

### Что значит «один скоуп»

| Где лежат два `interface Foo` | Сливаются? |
|---|---|
| в одном файле | да |
| в двух script-файлах | да, по всему проекту |
| в двух файлах-модулях | нет, у каждого свой приватный `Foo` |
| один в модуле, другой в `declare global { }` | сливается только то, что в `declare global` |
| внутри `declare module 'x'` и в самом `'x'` | да, это augmentation |

Свой интерфейс не сливается с интерфейсом библиотеки, если написан просто на верхнем уровне:
- `import 'lib'` + свой `interface Foo`: новый приватный `Foo`. Голый `import 'lib'` ничего не приносит в скоуп, только делает файл модулем.
- `import { Foo } from 'lib'` + свой `interface Foo`: ошибка TS2440 «Import declaration conflicts with local declaration».
- `interface Foo` **внутри** `declare module 'lib' { }`: сольётся с настоящим `Foo`.

### Merge, augmentation и замена

| | Что это | Где | Старое |
|---|---|---|---|
| **Merge** | механизм: одноимённые объявления в одном скоупе объединяются | везде | остаётся, объединяется |
| **Augmentation** | применение merge к чужому: модулю (`declare module 'x'` в файле-модуле) или глобальному скоупу (`declare global`) | файл-модуль | остаётся, новое добавляется |
| **Замена** | не merge: новое объявление модуля затирает старое | `declare module 'x'` в script-файле | пропадает |

Слияние своих кусков (`declare namespace MyLib` в двух script-файлах) — merge, но не augmentation: чужого модуля нет.

Где встречается: `@types/node` собирает `ProcessEnv` из разных `.d.ts`; `interface Window { }` в script-файле сливается с `Window` из `lib.dom`.

## Triple-slash, namespace, module

📖 [Triple-slash directives](https://www.typescriptlang.org/docs/handbook/triple-slash-directives.html) · [Namespaces](https://www.typescriptlang.org/docs/handbook/namespaces.html)

```ts
/// <reference types="node" />
/// <reference path="./other.d.ts" />
```

Явно подключают файл деклараций или пакет типов. В современных проектах нужны редко.

- `namespace` — понятие только TS, в JS аналога нет. В новом коде его заменили ES-модули. Нужен для legacy UMD-библиотек (jQuery) и для слияния с глобальными (`NodeJS`).
- `module Foo { }` без кавычек — устаревший синоним `namespace Foo`. `declare module express {}` без кавычек — тоже namespace, а не ambient-модуль.
- `declare module 'foo'` с кавычками используется постоянно.

## Частые ошибки понимания
- «`declare` что-то создаёт». Нет: это обещание компилятору. Если в рантайме этого нет, будет ошибка.
- «`type` и `interface` взаимозаменяемы». Почти, но слияние и augmentation возможны только у `interface`.
- «Писать `declare` внутри `declare module`». Нельзя, блок уже ambient.
- «Два `interface Foo` в разных файлах сольются». Только если оба файла script или это augmentation.
- «Свой `interface Request` дополнит `Request` из Express». Только внутри `declare module 'express'`.

## Связи
- [[Модули в TypeScript]] — script или module определяет скоуп, а значит, сольются ли объявления.
- [[declare module и .d.ts]] — augmentation и `declare global` — это declaration merging с чужим модулем или глобальным скоупом.
- [[type и interface]] — когда брать `interface`, а когда `type`; слияние — главное отличие.
