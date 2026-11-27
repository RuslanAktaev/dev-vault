---
tags: [typescript]
related: ["[[Declarations]]", "[[Модули в TypeScript]]", "[[Резолвинг пакетов и package.json]]"]
---
# declare module и .d.ts

📖 [Ambient modules](https://www.typescriptlang.org/docs/handbook/modules/reference.html#ambient-modules) · [Module augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation) · [Global augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#global-augmentation)

Чтобы `import ... from 'x'` получил типы, TS должен узнать, что такое `'x'`. Способов два: **файл** с top-level `export` (имя модуля — путь к файлу) или **блок** `declare module 'x'` в script-файле (имя — строка в блоке). Тот же блок в файле-модуле ничего не объявляет, а **дополняет** существующий модуль. `.d.ts` — файл только с типами, он описывает реализацию, которая лежит где-то ещё.

## Два способа описать модуль

| | A: файл | B: блок `declare module 'x'` |
|---|---|---|
| Что пишешь | top-level `export` в файле | `declare module 'x' { }` в **script**-файле |
| Файл после этого | модуль | остаётся script |
| Имя модуля | путь к файлу или имя пакета, найденное резолвингом | строка в блоке |
| Как TS находит | резолвинг: путь, `package.json`, `@types`, `paths` | по имени, из реестра ambient-модулей |
| Нужен `include` | нет, если файл достижим по `import` | **да**, иначе TS блок не увидит |
| Применение | типы библиотеки (`index.d.ts`), общие типы проекта | пакет без типов, ассеты (`'*.png'`) |

При `import 'x'` TS сначала ищет ambient-объявление `declare module 'x'`, потом файл резолвингом, иначе ошибка.

**Способ A.** Так устроены типы почти всех библиотек: `node_modules/@types/weather-sdk/index.d.ts` с обычными `export`. `declare module 'weather-sdk'` там не пишут, имя уже задано путём. Если описать библиотеку в своём файле с `export`, имя модуля будет путём к твоему файлу: типы придётся импортировать из одного места, код из другого. `paths` (`"lib-name": ["./types/lib-name"]`) направит имя на твой файл, но только для TS, бандлер будет искать настоящую библиотеку.

**Способ B.** В script-файле блок объявляет модуль по имени, файла-пакета не нужно:

```ts
// src/types/weather-sdk.d.ts — нет top-level import/export, лежит под include
declare const BUILD_ID: string;        // всё ещё глобальная: файл остался script

declare module 'weather-sdk' {
  export function getTemp(c: string): number;
}

// любой другой файл
import { getTemp } from 'weather-sdk';  // сам .d.ts импортировать не нужно
```

Если у пакета уже есть типы, блок в script-файле их **заменяет целиком**: всё, что не описано в блоке, пропадает (`import { other } from 'm2'` → TS2305). Нужно редко, когда типы пакета неверны.

## Три вида .d.ts

| | 1: глобальные | 2: файл-модуль | 3: `declare module 'x'` |
|---|---|---|---|
| Файл | script | module | script |
| Где `export` | нет | top-level | внутри блока |
| Как попадает в TS | `include` | `import` по пути или имени пакета | `include` |
| Как использовать | просто имя (`BUILD_ID`, `window.analytics`) | `import ... from './lib/weather'` | `import ... from 'x'` |
| Имя файла важно | нет | **да**: совпадает с путём в `import` и с `.js` | нет |
| Применение | `BUILD_ID`, `Window`, `process.env` | типы библиотеки, `.d.ts` рядом с `.js` | пакет без типов, ассеты |

Ещё два пути в Program: `typeRoots`/`types` (пакеты `@types`) и `/// <reference>` (см. [[Модули в TypeScript]]).

Из script-файла импортировать имена нельзя: `import { x } from './types'` → TS2306 «File is not a module». Side-effect `import './types'` допустим, но если файл под `include`, не нужен.

Если TS не видит декларацию: для видов 1 и 3 проверь `include` (`npx tsc --noEmit --listFiles`), для вида 2 — что путь в `import` совпадает с именем файла.

## Augmentation: блок в файле-модуле

📖 [Module augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation)

Дополнить модуль, не теряя того, что уже описано: `Request` в Express, `Session` в next-auth, `DefaultTheme` в styled-components, `RootParamList` в React Navigation.

```ts
// src/types/express-augment.d.ts, под include
import 'express';                       // 1. делает файл модулем
declare module 'express' {              // 2. дополняет модуль 'express'
  interface Request { user?: { id: string; role: string } }
}

// src/server.ts — этот .d.ts не импортирует
import type { Request } from 'express';
function handler(req: Request) { req.user?.id; }  // работает, старые поля на месте
```

**Один синтаксис, два значения** — решает вид файла:

| Файл | Блок `declare module 'x'` | Старое содержимое `'x'` |
|---|---|---|
| script | объявляет модуль | **заменяется** |
| module | **дополняет** модуль | **остаётся** |

В файле-модуле `'x'` резолвится как в `import`, относительно файла. Поэтому можно дополнить и модуль по пути: `declare module './config'`. В script-файле `'x'` — просто имя в общем реестре.

**Как сделать файл модулем:**

| Способ | Что даёт |
|---|---|
| `import 'express';` | модуль **и** проверка, что `'express'` существует |
| `export {};` | только модуль. Опечатка `'expres'` в `.d.ts` пройдёт молча, дополнение ничего не дополнит |

Поэтому лучше `import 'x'`, а `export {}` — когда импортировать нечего. Если дополняемого модуля нет, `import ... from 'x'` даст TS2307.

**Почему дополнение видно во всём проекте**, хотя файл — модуль: приватны только имена, которые файл объявляет у себя. Блок `declare module 'express'` у себя ничего не объявляет, он вливает поля в модуль `'express'`, а тот один на весь проект. Так же `declare global` пишет в глобальный скоуп изнутри модуля.

| В файле-модуле | Видно снаружи? |
|---|---|
| `declare const X` | нет |
| `declare module 'express' { }` | да, везде |
| `declare global { }` | да, везде |

Интерфейсы внутри блока сливаются с настоящими по правилам [[Declarations]]: новое поле добавляется, тип существующего поля поменять нельзя (TS2717), метод с другими аргументами становится перегрузкой. Свой `interface Request` на верхнем уровне файла, вне блока, с библиотечным не сольётся.

| Задача | Файл | Результат |
|---|---|---|
| добавить немного | модуль: `import 'x'` + `declare module 'x'` | дополнение |
| полностью переписать типы пакета | script: `declare module 'x'` | замена |
| пакет без типов | script: `declare module 'x'` | новый модуль |

## Типовые сценарии

**Пакет без типов.** TS пишет «Could not find a declaration file for module», код работает. Одно из двух:

```ts
declare module 'untyped-lib' {
  export function foo(a: string): number;   // описать то, чем пользуешься: проверка есть
}

declare module 'untyped-lib';               // заглушка без скобок: всё any
```

**Ассеты по маске.** `*` — любое имя.

```ts
declare module '*.png' {
  const src: number;            // что реально отдаёт бандлер
  export default src;
}
```

Если бандлер отдаёт другой тип (в RN `require('./a.png')` — `number`, в Next `import img from './a.png'` — объект), TS этого не заметит. Сначала проверь, нет ли готовых типов у Next или Expo.

**Типы env.** Цель: `process.env.API_KEY` типа `string`, а не `string | undefined`.

```ts
// Вариант 1: env.d.ts без import/export
declare namespace NodeJS {
  interface ProcessEnv { API_KEY: string }
}

// Вариант 2: env.d.ts
export {};
declare global {
  namespace NodeJS {
    interface ProcessEnv { API_KEY: string }
  }
}
```

| Файл | Тип `process.env.API_KEY` |
|---|---|
| вариант 1 | `string` |
| вариант 1 + любой `import`/`export` | `string \| undefined`, сломалось молча |
| вариант 2 | `string` |

Вариант 2 надёжнее: не ломается от `import` и позволяет импортировать типы (`import type { User }`), а с импортом файл всё равно станет модулем. `export {}` нужен только потому, что `declare global` разрешён лишь в модуле (в script — TS2669). Если в файле уже есть `import`, он лишний.

## export в ambient-контексте

📖 [Ambient modules](https://www.typescriptlang.org/docs/handbook/modules/reference.html#ambient-modules)

В `.d.ts` и блоке `declare module` все объявления верхнего уровня **экспортируются автоматически**, пока нет export-декларации (`export {}`, `export { x }`, `export =`). Модификатор `export` перед именем автоэкспорт не отключает.

| Внутри блока или `.d.ts`-модуля | `X` без `export` импортируется? |
|---|---|
| ни одного `export` | да |
| `const X; export const Y;` | **да** |
| `const X; export const Y; export {};` | нет, TS2459 |
| `const X; const Y; export { Y };` | нет, TS2459 |

`export const VERSION: string;` без значения значит «значение есть в настоящем JS-модуле, вот его тип». Разрешено только в ambient-контексте, в `.ts` это TS1155. Встречается в типах библиотек, в выводе `tsc` (`export declare const API_URL = "x"`), в ассетах, внутри `declare module` и `declare global`.

## .d.ts

📖 [Declaration files: by example](https://www.typescriptlang.org/docs/handbook/declaration-files/by-example.html) · [skipLibCheck](https://www.typescriptlang.org/tsconfig/skipLibCheck.html) · [declaration](https://www.typescriptlang.org/tsconfig/declaration.html)

| | `.ts` | `.d.ts` |
|---|---|---|
| Содержимое | код и типы | только объявления, реализация запрещена |
| Компилируется в `.js` | да | нет |
| Оба лежат рядом, `import './foo'` | берётся `.ts` | игнорируется |
| `skipLibCheck: true` | проверяется | пропускается, ошибки в своём `.d.ts` можно не увидеть |
| Babel / SWC / Metro | вырезают типы | не видят |
| `moduleDetection: force` | модуль | остаётся script |

- Для `declare module` и глобальных объявлений компилятору всё равно, `.ts` или `.d.ts`. `.d.ts` принят, потому что сразу видно «только типы» и файл не подключат как код.
- Из `.d.ts` можно импортировать типы (`import type { User } from './types/user'`, расширение не пишут), но не код: рантайм-файла нет.
- В `.js` `declare` не бывает.

**Откуда берутся:**
1. **Генерирует `tsc`** при `declaration: true`: из `.ts` получаются `.js` + `.d.ts` с `export declare ...`. Точные, потому что выведены из кода. Нужно, когда публикуешь библиотеку, иначе у потребителей не будет типов. Для своей TS-библиотеки `declare module` не пишут.
2. **Пишут руками** для внешнего кода: `declare module`, ассеты, глобальные переменные, типы к чужому `.js`. Это независимое утверждение, оно может разойтись с реальностью.
3. Типы самого языка и окружения (`lib.dom.d.ts`, `lib.es2020.d.ts`) подключает опция `lib`.

### Пара .js + .d.ts

```ts
// weather.js — реализация
export const VERSION = '1.0';
export function getTemp(c) { return 21; }

// weather.d.ts — типы
export const VERSION: string;
export function getTemp(c: string): number;

// import { getTemp } from './weather'  → TS читает .d.ts, бандлер грузит .js
```

Без `weather.js` всё скомпилируется, но упадёт при запуске. Так устроены пакеты в `node_modules`, старый JS-файл в TS-проекте, вывод `tsc` с `declaration: true`.

Имена должны совпадать, если файл находится по пути импорта:

| Что переименовал | Что сломается |
|---|---|
| `weather.d.ts` → `types.d.ts` | TS: TS7016, модуль станет `any`. Рантайм работает |
| `weather.js` → `api.js` | бандлер или Node: «Can't resolve './weather'». TS молчит, `.js` он не проверяет |

Второе опаснее. У пакетов путь к `.d.ts` можно задать в `package.json` явно ([[Резолвинг пакетов и package.json]]).

`.ts` + `.d.ts` рядом смысла не имеют: TS пробует `.ts`, `.tsx`, `.d.ts` по порядку и берёт первый, а типы `.ts` и так в нём.

### Файл стал модулем

Добавил в глобальный `.d.ts` один `import type` ради удобства — и всё, что работало без импорта, пропало:

```ts
// types.d.ts
declare const BUILD_ID: string;
export {};                         // файл стал модулем
// other.ts
console.log(BUILD_ID);             // TS2304 Cannot find name 'BUILD_ID'
```

- `declare const` / `function` / `class`, `interface`, `type` — теперь приватны.
- Глобальные типы (`Window`, `ProcessEnv`) надо обернуть в `declare global { }`.
- `declare namespace NodeJS { }` без обёртки перестаёт сливаться с настоящим, молча.
- `declare module 'x'` становится augmentation, для несуществующего модуля — TS2307.
- Top-level `export const V: string` глобальным не станет, нужен `declare global`.

## Что реально нужно в React, Next, RN

- **Общие типы проекта**: обычный `.ts` с `export type`, не `.d.ts`. В Nx — `libs/shared/types/src/index.ts` и `import type { User } from '@org/types'`.
- Пропсы рядом с компонентом (`export type ButtonProps`), barrel-файлы (`export type { User } from './user'`), сгенерированные типы (GraphQL, OpenAPI, Prisma).
- **Augmentation**: next-auth, react-navigation, styled-components, expo-router.

```ts
// next-auth.d.ts
import 'next-auth';
declare module 'next-auth' {
  interface Session { user: { id: string } }
}
```

- `declare module 'lib'` для нетипизированного пакета, `declare module '*.svg'` / `'*.png'` / `'*.module.css'` для ассетов.
- `declare global` для `Window` и `ProcessEnv`.
- Понимать, что `include` решает, увидит ли TS твой `.d.ts`, и что `import` превращает файл в модуль.

`declare enum`, `module Foo` без кавычек, `namespace` для своего кода нужны в основном для чтения legacy.

## Если declare module не работает

1. Файл под `include` нужного `tsconfig` или его импортирует кто-то из Program.
2. В файле нет лишнего top-level `import`/`export`, иначе вместо нового модуля получится augmentation.
3. Имя в `declare module 'x'` совпадает с именем в `import`.
4. TS Server перезапущен.
5. `tsc --listFiles` показывает файл.

## Частые ошибки понимания
- «`declare module` проверяет, что пакет есть». Это обещание: пакета нет — `Cannot find module` при запуске, функции нет — `TypeError`, возвращает не то — молчаливый баг.
- «`declare module 'x'` в script дополнит типы пакета». Заменит целиком.
- «Файл с augmentation — модуль, значит дополнение приватное». Модуль `'x'` один на проект, дополнение видно везде.
- «`export {}` и `import 'x'` одинаковы». `import 'x'` ещё и проверит имя модуля.
- «`export` перед именем в `.d.ts` скрывает остальные имена». Скрывает только export-декларация: `export {}` или `export { ... }`.
- «Положу `weather.d.ts` — и всё заработает». Без `weather.js` упадёт рантайм, TS не предупредит.
- «Своей TS-библиотеке нужен `declare module`». Нет, `declaration: true` сгенерирует `.d.ts` из кода.

## Связи
- [[Declarations]] — что такое `declare` и по каким правилам сливаются объявления при augmentation.
- [[Модули в TypeScript]] — script или module решает, объявит блок модуль или дополнит его; `.d.ts` действует, только если попал в Program.
- [[Резолвинг пакетов и package.json]] — как TS по имени пакета находит `.d.ts`: `types`, `exports`, `@types`.
