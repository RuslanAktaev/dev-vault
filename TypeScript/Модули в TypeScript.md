---
tags: [typescript]
related: ["[[Модули]]", "[[Declarations]]", "[[declare module и .d.ts]]", "[[Резолвинг пакетов и package.json]]", "[[Сборка и транспиляция]]"]
---
# Модули в TypeScript

📖 [Modules: Theory](https://www.typescriptlang.org/docs/handbook/modules/theory.html) · [Modules: Reference](https://www.typescriptlang.org/docs/handbook/modules/reference.html)

TS повторяет разницу между классическим скриптом и модулем (см. [[Модули]]) на уровне типов: файл бывает **script** (общий глобальный скоуп) или **module** (свой скоуп). При этом TS только проверяет типы, а код загружает Node или бандлер. Это две независимые системы, и связывает их только строка в `import`.

Поведение TS в заметках про модули и декларации проверено через `tsc` 7.0.2.

## Script или module

📖 [Scripts and modules in JavaScript](https://www.typescriptlang.org/docs/handbook/modules/theory.html#scripts-and-modules-in-javascript) · [moduleDetection](https://www.typescriptlang.org/tsconfig/moduleDetection.html)

> Файл с хотя бы одним **top-level** `import` или `export` — **модуль**. Иначе — **script**.

```ts
// A.ts: script
const x = 5;

// B.ts: module, одного export хватает
export const x = 5;
```

- **script**: объявления всех script-файлов попадают в одну общую таблицу символов. TS считает их одним большим файлом, разбитым на части. Аналог — классический `<script>`.
- **module**: у каждого файла своя таблица символов. Аналог — `type="module"`, файл CommonJS, ESM в Node.

Это эвристика компилятора TS для графа типов. Браузер и Node понятия «script-файл TS» не знают.

**Порядок TS не отслеживает.** Для типов все script-файлы видят друг друга при любом порядке. А в браузере важен порядок тегов: если `b.js` подключён раньше `a.js`, TS не предупредит, ошибка будет при запуске.

**Что не делает файл модулем:**
- `declare module 'x' { }` и `declare global { }`. Файл остаётся script, пока нет обычного top-level `import`/`export`.
- `require()` и `module.exports`. TS не считает их признаком модуля, хотя Node изолирует такой файл. Поэтому пишут `import`/`export`, даже если на выходе будет `require`.
- Расширение. `.ts`, `.mts`, `.cts`, `.d.ts` на script/module не влияют. `.mts` задаёт только формат вывода (`.mjs`).

Опция `moduleDetection`: `auto` (по умолчанию) смотрит на `import`/`export`, а при `module: node16`/`nodenext` ещё и на `"type": "module"` в `package.json`. `force` делает модулем каждый не-декларационный файл, `.d.ts` остаётся script.

### Как script или module меняет конструкции

| Конструкция | В script | В module |
|---|---|---|
| `declare const` / `function` / `class` | глобально | приватно для файла |
| `interface`, `type` | глобально | приватно, наружу только через `export` |
| `declare namespace X` без обёртки | глобально, сливается с одноимённым | приватно, **не сливается** |
| `declare global { }` | **ошибка TS2669** | глобально |
| `declare module 'x' { }` | объявляет **новый** модуль | **augmentation** существующего |

Подробно про `declare module` и `declare global`: [[declare module и .d.ts]].

## Два мира: типы и рантайм

📖 [Module resolution is host-defined](https://www.typescriptlang.org/docs/handbook/modules/theory.html#module-resolution-is-host-defined)

Один `import ... from 'x'` обрабатывают двое:

| Кто | Что делает | Откуда берёт |
|---|---|---|
| **TS** (tsc, редактор) | ищет типы для `'x'` | `declare module`, `.d.ts`, `@types`, `.ts`-файлы |
| **Node / бандлер** | загружает код `'x'` | `node_modules`, файл, алиас |

Связывает их только строка `'x'`. Отсюда:
- типы есть, кода нет: TS доволен, запуск падает;
- код есть, типов нет: запуск работает, TS пишет `Could not find a declaration file`;
- `paths` из `tsconfig` работают только для TS, бандлеру нужна своя настройка алиасов;
- TS не проверяет, что типы соответствуют коду.

## Program: какие файлы видит TS

📖 [include](https://www.typescriptlang.org/tsconfig/include.html) · [files](https://www.typescriptlang.org/tsconfig/files.html) · [types](https://www.typescriptlang.org/tsconfig/types.html) · [typeRoots](https://www.typescriptlang.org/tsconfig/typeRoots.html)

**Program** — набор файлов, которые TS читает и проверяет вместе. TS читает не весь диск: файл вне Program он не видит, его `declare` и `declare module` не действуют.

Файл попадает в Program двумя путями:
1. **`tsconfig.json`**: `include` (папки и маски, `**` — любая вложенность) и `files` (конкретные файлы). Это стартовые файлы.
2. **`import`**: если файл из Program импортирует другой файл, тот тоже попадает в Program, даже вне `include`. И дальше по цепочке.

```json
{ "include": ["src", "types/**/*.d.ts"], "files": ["global.d.ts"] }
```

| Файл | В Program? |
|---|---|
| под `include` | да |
| вне `include`, но его импортирует файл из Program | да |
| вне `include`, никто не импортирует | **нет** |

- Нет ни `include`, ни `files`: TS берёт все `.ts` и `.d.ts` в папке проекта. С `include: ["src"]` файлы вне `src` выпадают, `types/global.d.ts` надо добавить отдельно.
- В Nx у каждого проекта свой `tsconfig` (`tsconfig.app.json`, `tsconfig.lib.json`) и свой `include`.
- Файл вне `include` VS Code открывает с настройками по умолчанию, а не с твоими.
- Script-файл можно подключить side-effect импортом `import './script-file'`: имена из него станут доступны глобально. `import { helper } from './script-file'` даст TS2306, экспортов нет. Если так приходится подключать `.d.ts`, правильнее расширить `include`.

**Пакеты `@types`** подключаются отдельно:

| Поле `compilerOptions` | Что делает |
|---|---|
| `types` | какие пакеты из `@types` подключить целиком (`["node", "jest"]`). Не указано — **все** |
| `typeRoots` | где их искать, по умолчанию `node_modules/@types` |

Подключённый пакет даёт глобальные имена без `import` (`process`, `describe`). Пакеты, которые импортируют явно (`import ... from 'lodash'`), находятся резолвингом и без этого списка. `include` подключает твои файлы, `types` — готовые пакеты по имени. Свой `.d.ts` обычно кладут под `include`, `typeRoots` нужен редко.

### Program и бандл — разные вопросы

| | Program (TS) | Бандл |
|---|---|---|
| Стартовый набор | `include` / `files` | точка входа (entry) |
| Чем достраивается | цепочка `import` | цепочка `import` |
| Файл только в `include`, никто не импортирует | **есть** | **нет** |

Поэтому `types.d.ts` под `include` виден тайпчекеру, но в бандл не попадает. Обычный `util.ts`, который никто не импортирует, тоже не попадёт в бандл. Разница в том, что `.ts` при желании можно подключить импортом, а `.d.ts` кода не несёт.

### Проверка

```bash
npx tsc --noEmit --listFiles | grep types     # попал ли файл в Program
npx tsc --showConfig                          # какие настройки применились
npx tsc --noEmit --traceResolution | grep lib # как искался модуль
```

В VS Code после правок `.d.ts`: «TypeScript: Restart TS Server».

## tsconfig для бандлера и для Node

📖 [Choosing compiler options](https://www.typescriptlang.org/docs/handbook/modules/guides/choosing-compiler-options.html) · [moduleResolution bundler](https://www.typescriptlang.org/docs/handbook/modules/reference.html#bundler) · [node16 / nodenext](https://www.typescriptlang.org/docs/handbook/modules/reference.html#node16-node18-node20-nodenext) · [Node: mandatory file extensions](https://nodejs.org/api/esm.html#mandatory-file-extensions)

**React, Next.js, React Native.** TS только проверяет типы, собирает бандлер, поэтому `noEmit`.

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ES2020",
    "lib": ["DOM", "DOM.Iterable", "ES2020"],
    "jsx": "react-jsx",
    "noEmit": true,
    "strict": true
  }
}
```

- `module: ESNext` — оставить `import`/`export` как есть, остальное сделает бандлер.
- `moduleResolution: bundler` — искать как бандлер: расширения можно не писать, `exports` в `package.json` учитывается.
- `lib: DOM` даёт глобалы браузера (`window`, `document`). В RN конфиг обычно наследуется от пресета.
- Babel, SWC и esbuild обрабатывают файлы **по одному** и просто вырезают типы. `.d.ts` читают только `tsc` и редактор, поэтому ошибки типов сборку не ломают.

**Node напрямую.** Тут важно, как Node реально загрузит файл, поэтому TS строже.

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "target": "ES2022",
    "outDir": "dist"
  }
}
```

- Формат каждого `.ts` определяется как у Node: по ближайшему `"type"` в `package.json`. `.mts` всегда ESM, `.cts` всегда CJS.
- В ESM-файлах относительный импорт **требует расширения** результата: `import './x.js'`, хотя файл называется `x.ts`. Node грузит то, что выдал `tsc`.
- В ESM-файле нет `require` и `__dirname`.
- Типы Node (`process`, `Buffer`, `fs`) приходят из `@types/node`, а не из `lib`.

| | Бандлер | Node напрямую |
|---|---|---|
| Кто собирает | Next / Metro / Vite | `tsc`, потом `node` |
| `module` / `moduleResolution` | `ESNext` / `bundler` | `NodeNext` / `NodeNext` |
| Расширения в импортах | не нужны | нужны в ESM (`./x.js`) |
| Глобальные типы | `lib.dom` | `@types/node` |
| Что выполняется | результат бандлера | вывод `tsc` |

## Частые ошибки понимания
- «`declare module` или `declare global` делают файл модулем». Нет, только top-level `import`/`export`.
- «`require` делает файл модулем для TS». Нет, файл остаётся script.
- «`.mts` или `.d.ts` — всегда модуль». Расширение на script/module не влияет.
- «TS проверит порядок скриптов». Для типов script-файлы видят друг друга всегда.
- «Файл в `include` попадёт в бандл». В бандл попадает только то, до чего дошла цепочка `import` от точки входа.
- «`paths` настроил — алиас работает». Только в TS, бандлеру нужна своя настройка.
- «В Node ESM писать `./x.ts`». Пишут расширение результата: `./x.js`.

## Связи
- [[Модули]] — классический скрипт и модуль в JS, CommonJS и ESM: то, что TS повторяет на уровне типов.
- [[Declarations]] — script или module решает, сольются ли одноимённые объявления.
- [[declare module и .d.ts]] — `declare module` в script объявляет модуль, а в module дополняет его. `.d.ts` видны, только если попали в Program.
- [[Резолвинг пакетов и package.json]] — как TS и бандлер по строке из `import` независимо находят файл с типами и файл с кодом.
- [[Сборка и транспиляция]] — Babel и бандлеры: типы вырезаются, а не проверяются.
