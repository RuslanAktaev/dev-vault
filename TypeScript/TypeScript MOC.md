---
tags: [moc, typescript]
related: []
---
# TypeScript MOC

Две части: система типов (для собеса, от частых тем к редким) и модули.

## Типы

- [[Сужение типов]] — `typeof`, `instanceof`, `in`, discriminated union, `x is Foo`, исчерпанность через `never`.
- [[Generics]] — параметр типа, `extends` как ограничение формы, значения по умолчанию, `K extends keyof T`.
- [[keyof, typeof и indexed access]] — union ключей, тип значения, `T[K]`, `T[number]`.
- [[Mapped types и utility types]] — index signature против mapped type, модификаторы, key remapping, `Partial` / `Pick` / `Omit` изнутри.
- [[as const и satisfies]] — проверка против типа результата, union из массива, `as const satisfies`.
- [[Conditional types и infer]] — `infer`, `ReturnType` / `Awaited`, распределение по union и как его отключить.
- [[Template literal types]] — перемножение union, `Capitalize`, геттеры через `as`, разбор строки через `infer`.
- [[Структурная типизация и вариантность]] — проверка лишних полей, branded types, ко-, контра- и инвариантность, метод против свойства-функции.
- [[any, unknown и never]] — крайние точки иерархии, где встречается `never`, `as` и `as unknown as T`.
- [[type и interface]] — union и intersection, конфликт полей, `extends` против `&`, что выбрать.

## Модули

Порядок чтения: модули в TS → declarations → declare module и .d.ts → резолвинг пакетов. Перед этим — [[Модули]] из JavaScript.

- [[Модули в TypeScript]] — script и module, что не делает файл модулем, типы и рантайм как две системы, Program и `include`, tsconfig для бандлера и для Node.
- [[Declarations]] — пространства value / type, `declare` и где он нужен, declaration merging, merge против augmentation против замены, namespace.
- [[declare module и .d.ts]] — два способа описать модуль, три вида `.d.ts`, augmentation, ассеты и env, автоэкспорт в ambient-контексте, пара `.js` + `.d.ts`.
- [[Резолвинг пакетов и package.json]] — как TS и бандлер ищут файл, порядок поиска типов, `@types`, `paths`, `main` / `types` / `exports` и условия.

## Хочу X — пишу Y

| Хочу | Пишу | Файл |
|---|---|---|
| глобальную переменную (`BUILD_ID`) | `declare const BUILD_ID: string;` | script, без `import`/`export` |
| расширить `window` / `process.env` без импортов | `interface Window {...}` или `declare namespace NodeJS {...}` | script. Хрупко: ломается от любого `import` |
| расширить `window` / `process.env` надёжно | `declare global { ... }` | module (`export {}` или `import`) |
| типы для пакета без типов | `declare module 'x' { export ... }` | script, под `include` |
| ассеты (`*.png`, `*.svg`) | `declare module '*.png' { const src: ...; export default src }` | script |
| дополнить чужой модуль (`express`, `next-auth`) | `declare module 'x' { interface ... }` | module (`import 'x'`) |
| полностью заменить типы пакета | `declare module 'x' { ... }`, описав всё нужное | script, под `include` |
| типы к своему старому `.js` | `weather.d.ts` с `export ...` рядом с `weather.js` | то же имя, top-level `export` |
| общие типы проекта | `export type ...` | обычный `.ts` |
| типы своей публикуемой библиотеки | ничего, `declaration: true` | — |
