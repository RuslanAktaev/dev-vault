---
tags: [typescript]
related: ["[[Mapped types и utility types]]", "[[Conditional types и infer]]"]
---
# Template literal types

📖 [Template literal types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html#string-unions-in-types)

**Определение.** Синтаксис шаблонных строк JS в позиции типа: из строковых литералов и union собирается новый строковый литерал.

```ts
type Greeting = `hello ${"world"}`;   // "hello world"
```

## Union в подстановке

Union в `${...}` даёт каждую комбинацию, два union перемножаются:

```ts
type Variant = `${"sm" | "lg"}-${"red" | "blue"}`;
// "sm-red" | "sm-blue" | "lg-red" | "lg-blue"
```

Комбинации растут быстро (3 × 4 × 5 = 60), а у TS есть предел размера union.

## Преобразователи строк

📖 [Intrinsic string manipulation types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html#intrinsic-string-manipulation-types)

`Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`.

## С mapped types

```ts
type Getters<T> = {
  [K in keyof T & string as `get${Capitalize<K>}`]: () => T[K];
};
// Getters<{ name: string }> → { getName: () => string }
```

`& string` нужен, потому что `keyof` может вернуть `number` и `symbol`, а `Capitalize` принимает только строки.

## С infer

📖 [infer в шаблонах (TS 4.8)](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-8.html#improved-inference-for-infer-types-in-template-string-types)

Шаблон как образец для разбора строки:

```ts
type Split<S> = S extends `${infer A}-${infer B}` ? [A, B] : never;
Split<"a-b-c">;   // ["a", "b-c"]: A до первого разделителя, B — остальное
```

С TS 4.8 `${infer N extends number}` даёт литерал числа (`"100"` → `100`).

## Где применяют
- имена событий: `` `on${Capitalize<E>}` `` → `"onClick" | "onChange"`;
- ключи по шаблону: `` { [key: `data-${string}`]: string } ``;
- типизированные пути (`"user.name"`), CSS-значения (`` `${number}px` ``);
- парсинг строк на уровне типов.

## Частые ошибки понимания
- **«Union в шаблоне даёт склейку».** Даёт все комбинации, и их число перемножается.
- **«`Capitalize<keyof T>` работает всегда».** Без `& string` ошибка: ключи бывают `number` и `symbol`.

### Самопроверка
- Как получить `"onClick" | "onChange"` из `"click" | "change"`?
- Что будет при двух union в одном шаблоне?
- Напиши `Split` или `Trim` через `infer`.

## Связи
- [[Mapped types и utility types]] — key remapping через `as` с шаблоном строит новые имена ключей.
- [[Conditional types и infer]] — `infer` в шаблоне разбирает строку, как деструктуризация.
