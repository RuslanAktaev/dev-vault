---
tags: [typescript]
related: ["[[Модули]]", "[[Модули в TypeScript]]", "[[declare module и .d.ts]]", "[[Nx монорепа]]"]
---
# Резолвинг пакетов и package.json

📖 [Node: Package entry points](https://nodejs.org/api/packages.html#package-entry-points) · [TS: node_modules package lookups](https://www.typescriptlang.org/docs/handbook/modules/reference.html#node_modules-package-lookups) · [TS: Publishing](https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html)

**Резолвинг** — поиск файла по строке из `import`. TS ищет файл с **типами**, Node или бандлер — файл с **кодом**, и делают это независимо: TS `.js` не читает, бандлер `.d.ts` не читает. Поля `package.json` (`main`, `types`, `exports`) — указатели, по которым они ищут.

## TS и бандлер ищут по-разному

📖 [TS: package.json main and types](https://www.typescriptlang.org/docs/handbook/modules/reference.html#packagejson-main-and-types) · [TS: file extension substitution](https://www.typescriptlang.org/docs/handbook/modules/reference.html#file-extension-substitution)

| Кто | Что ищет | Откуда |
|---|---|---|
| TS | файл с типами | `exports` → `types`, поле `types`, `.d.ts` рядом с `main`, `@types` |
| Node | файл с кодом | `exports` (условия `import`, `require`, `default`), иначе `main` |
| Бандлер | файл с кодом | `exports` (ещё `browser`, `react-native`), затем `module`, затем `main`. Поле `types` **игнорирует** |

Для относительного `./weather`:
- TS пробует `.ts`, `.tsx`, `.d.ts` (и `.js` при `allowJs`);
- бандлер — свой список (`resolve.extensions` в webpack и Vite, `sourceExts` в Metro): `.js`, `.ts`, `.tsx`, `.json`. **Не `.d.ts`**.

| Лежат | TS | Бандлер | Итог |
|---|---|---|---|
| `weather.js` + `weather.d.ts` | читает `.d.ts` | грузит `.js` | работает |
| только `weather.d.ts` | доволен | «Can't resolve './weather'» | падает сборка или запуск |
| `weather.ts` + `weather.d.ts` | берёт `.ts` | берёт `.ts` | `.d.ts` не нужен |

**Порядок поиска типов пакета** (`import 'lib'`): TS ищет `node_modules/lib` в текущей папке, затем выше по дереву, и берёт первое найденное:
1. `exports` → условие `types`.
2. Поле `types` (или `typings`) в корне `package.json`.
3. `.d.ts` рядом с `main`: `dist/index.js` → `dist/index.d.ts`.
4. `index.d.ts` в корне пакета.
5. `node_modules/@types/lib`. Для `@scope/pkg` — `@types/scope__pkg`.

Не нашёл — ошибка или `any`, по `noImplicitAny`. Совпадение имён `.js` и `.d.ts` нужно только для шага 3 и для относительного импорта.

Пример `{ "main": "dist/index.js", "types": "dist/types/api.d.ts" }`: TS читает `api.d.ts`, Node грузит `index.js`, и никто не проверяет, что одно описывает другое.

## @types

- Резолвинг `@types` делает **компилятор TS**, а не npm. `npm install @types/lodash` просто кладёт пакет в `node_modules/@types/lodash`, для npm это обычный scope.
- npm разбирает `@scope/name` механически: `"name": "@raktaev/lib"` ляжет в `node_modules/@raktaev/lib` без всяких прав. Права на scope проверяются только при `npm publish`, для бесплатной публикации нужен `--access public`.
- Автоподхват `node_modules/@types/*` зашит в TS. Свой scoped-пакет с `declare module` так не подхватится: нужен `include`, `/// <reference types>` или импорт.

## npm-пакет и Nx-алиас, paths

📖 [paths](https://www.typescriptlang.org/tsconfig/paths.html) · [paths does not affect emit](https://www.typescriptlang.org/docs/handbook/modules/reference.html#paths-does-not-affect-emit)

| | `import 'some-lib'` | `import '@myorg/ui'` (Nx) |
|---|---|---|
| Кто ищет | TS по Node-алгоритму, рантайм отдельно | TS через `paths`, бандлер отдельно |
| Где лежит | `node_modules/some-lib/` | папка в монорепе |
| Откуда типы | `types` в `package.json` или `@types/*` | прямо из исходника `.ts` (`src/index.ts`) |
| Нужен `declare module` | только если типов нет | никогда |

`paths` работают **только при проверке типов**. Рантайму нужна своя настройка: `resolve.alias` в webpack и Vite, `babel-plugin-module-resolver` или `extraNodeModules` в Metro. Next.js читает `paths` из `tsconfig` сам. В Nx генераторы настраивают обе стороны согласованно. Рассинхрон — «тайпчек прошёл, а при запуске `Cannot find module`».

`'/lib/weather'` с ведущим слешем — абсолютный путь файловой системы, а не от корня проекта. Пишут `'./lib/weather'` или алиас `'@/lib/weather'`.

## package.json публикуемого пакета

📖 [Node: main](https://nodejs.org/api/packages.html#main) · [TS: Including declarations in your npm package](https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html#including-declarations-in-your-npm-package)

Нужно, когда **публикуешь** пакет. В своём проекте и в Nx-монорепе эти поля не нужны: TS читает `.ts` напрямую, алиасы ведут на `src/index.ts`.

Поля `main`, `types`, `exports` **ничего не создают**. Файлы делает сборщик автора, автор прописывает пути к ним, читают пути инструменты того, кто установил пакет.

| Шаг | Кто | Где |
|---|---|---|
| создать `.js` и `.d.ts` | сборщик автора: `tsc`, tsup, Vite, Nx | его конфиг: `outDir`, `declaration`, entry |
| указать, где лежат | автор (или сборщик, если сам пишет `package.json`) | `main`, `types`, `exports` |
| найти и загрузить | Node, бандлер, TS пользователя | ничего настраивать не нужно |

Поменял `outDir` и не поправил пути — `package.json` указывает на несуществующий файл. Сборка автора пройдёт, сломается у пользователей.

| Сборщик | Куда кладёт |
|---|---|
| `tsc` | `outDir` + структура от `rootDir`; `.d.ts` только при `declaration: true`. `src/index.ts` → `dist/index.js` + `dist/index.d.ts` |
| tsup | `outDir` + имя entry, типы при `dts: true`: `index.mjs`, `index.cjs`, `index.d.mts`, `index.d.cts` |
| Vite (library mode) | `build.lib`, типы — плагин `vite-plugin-dts` |
| Nx | зависит от экзекьютора; `dist/libs/my-lib/...`, `package.json` для публикации обычно генерирует сам |

Надёжно узнать путь — собрать и посмотреть: `find dist -name "*.d.ts"`.

**`main`** — главный JS-файл, его грузит рантайм. Нет `main` — Node ищет `index.js` в корне. Есть `exports` — современные инструменты берут его, `main` остаётся для старых. TS без `types` пробует `.d.ts` рядом с `main`.

**`types`** — `.d.ts` точки входа, читает **только TS**. Без него у пользователя TS7016 и всё `any`, если типы не лежат рядом с `main` под тем же именем. Пишут всегда, чтобы не полагаться на догадку. С `main` поле никак не связано.

### exports

📖 [Node: Conditional exports](https://nodejs.org/api/packages.html#conditional-exports) · [Node: Subpath patterns](https://nodejs.org/api/packages.html#subpath-patterns) · [TS: package.json exports](https://www.typescriptlang.org/docs/handbook/modules/reference.html#packagejson-exports) · [Metro: Package exports](https://metrobundler.dev/docs/package-exports/)

Замена `main`, которая решает три его проблемы:

| Проблема `main` | Решение `exports` |
|---|---|
| один путь на всех, а ESM и CJS нужны разные файлы (костыль — поле `module`, Node его не знает) | **условия**: `import` → `.mjs`, `require` → `.cjs` |
| подпуть `lib/debounce` работает, только если файл физически там лежит | **подпути**: любой путь импорта → любой файл |
| можно импортировать любой внутренний файл | **инкапсуляция**: доступно только перечисленное, иначе `ERR_PACKAGE_PATH_NOT_EXPORTED` |

Платформенные варианты (`browser`, `react-native`) раньше были отдельными нестандартными полями, в `exports` это тоже условия.

```json
"exports": {
  ".": "./dist/index.js",
  "./utils": "./dist/utils.js",
  "./components/*": {
    "types": "./dist/components/*/index.d.ts",
    "import": "./dist/components/*/index.js",
    "require": "./dist/components/*/index.cjs",
    "default": "./dist/components/*/index.js"
  }
}
```

- `"."` — сам пакет (`import 'my-lib'`). Пути начинаются с `./`.
- `import 'my-lib/dist/internal/a.js'` → `ERR_PACKAGE_PATH_NOT_EXPORTED`. Без `exports` такой импорт сработал бы.
- `*` подставляется как есть и совпадает со слешами: `ui-kit/components/a/b` даст `*` = `a/b`. Существование файла паттерн не проверяет.
- Префикс делают конкретным (`./components/*`). `"./*"` откроет наружу всё содержимое `dist`.

**Условия.** У каждого инструмента свой набор верных условий. Он идёт по ключам **сверху вниз** и берёт первый верный.

| Условие | Когда верно |
|---|---|
| `types` | ищет TS |
| `import` / `require` | подключают через `import` (ESM) / `require` (CJS) |
| `node` | запускает Node |
| `browser` | бандлер собирает для браузера |
| `react-native` | собирает Metro |
| `development` / `production` | режим сборки |
| `default` | всегда, запасной вариант |

```json
".": {
  "types": "./dist/index.d.ts",
  "react-native": "./dist/index.native.js",
  "browser": "./dist/index.browser.js",
  "import": "./dist/index.mjs",
  "require": "./dist/index.cjs",
  "default": "./dist/index.js"
}
```

| Кто | Его условия | Возьмёт |
|---|---|---|
| Node, `import` | `node`, `import`, `default` | `index.mjs` |
| Node, `require` | `node`, `require`, `default` | `index.cjs` |
| Metro | `react-native`, `import`/`require`, `default` | `index.native.js` |
| Vite для браузера | `browser`, `import`, `default` | `index.browser.js` |
| TS | `types`, `import`/`require`, `default` | `index.d.ts` |

Решает позиция ключа, а не «специфичность». Если `import` стоит выше `react-native`, Metro возьмёт `import`. Порядок: `types` первым, платформенные (`react-native`, `browser`, `node`) выше общих, `default` последним. Условия можно вкладывать: `"browser": { "import": ..., "require": ... }`. Большинству пакетов хватает `types`, `import`, `require`.

Metro поддерживает `exports` по умолчанию с версии 0.82 (React Native 0.79). В старых версиях поддержка выключена, и Metro читает `react-native` и `main` в корне.

### Как поля сочетаются

📖 [TS: node10](https://www.typescriptlang.org/docs/handbook/modules/reference.html#node10-formerly-known-as-node)

| Кто | Есть `exports` | Нет `exports` |
|---|---|---|
| Node (современный) | только `exports` | `main`, иначе `index.js` |
| бандлеры | `exports` | `module`, затем `main` |
| TS, `moduleResolution: bundler` / `node16` / `nodenext` | `exports` → `types` | `types`, затем запасные шаги |
| TS, `moduleResolution: node10` (старое `node`) | `exports` игнорирует | `types`, затем запасные шаги |

Поэтому пишут всё сразу: `exports` для современных инструментов, `main` и `types` для старых.

```json
{
  "name": "weather-sdk",
  "main": "./dist/index.cjs",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs"
    }
  },
  "files": ["dist"]
}
```

Dual-пакет: один `index.d.ts` на ESM и CJS TS может понять неправильно для одного из форматов. Аккуратнее отдельные `.d.mts` и `.d.cts` во вложенных условиях: `"import": { "types": "./dist/index.d.mts", "default": "./dist/index.mjs" }`. tsup генерирует их сам.

### Проверка перед публикацией

📖 [Are the types wrong?](https://arethetypeswrong.github.io/)

```bash
npm run build                         # или nx build my-lib
find dist -name "*.d.ts"              # где реально лежат типы
npm pack --dry-run                    # какие файлы уйдут в npm (поле files)
npx @arethetypeswrong/cli --pack .    # найдёт ли TS типы при разных moduleResolution
npx publint                           # ошибки в main / types / exports
```

Каждый путь из `main`, `types`, `exports` должен быть в выводе `npm pack --dry-run`. В Nx публикуется `package.json` из папки сборки (`dist/libs/my-lib/package.json`), проверять надо его.

**Не путать** `types` в `package.json` (путь к `.d.ts` пакета, пишет автор) и `compilerOptions.types` в `tsconfig` (какие `@types` подключить глобально, пишешь ты, см. [[Модули в TypeScript]]).

## Частые ошибки понимания
- «Бандлер читает `types`». Только TS.
- «`types` в `package.json` создаёт `.d.ts`». Это указатель, файл создаёт сборщик.
- «`@types` подхватывает npm». Подхватывает компилятор TS.
- «Порядок условий в `exports` не важен». Берётся первое верное: `types` первым, `default` последним.
- «`paths` хватит для алиаса». Рантайму нужна своя настройка, кроме Next.js.
- «TS проверит, что `.d.ts` описывает `main`». Поля не связаны.

## Связи
- [[Модули]] — форматы CJS и ESM, ради которых в `exports` есть условия `import` и `require`.
- [[Модули в TypeScript]] — `moduleResolution` задаёт, читает ли TS `exports`; `compilerOptions.types` подключает `@types`.
- [[declare module и .d.ts]] — когда резолвинг типов не нашёл, их описывают `declare module`.
- [[Nx монорепа]] — алиасы `@myorg/ui` через `paths` ведут на исходники, поэтому `package.json` нужен только при публикации.
