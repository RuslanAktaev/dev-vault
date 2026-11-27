---
tags: [moc, typescript]
related: []
---
# TypeScript MOC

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
