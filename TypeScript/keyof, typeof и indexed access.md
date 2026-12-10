---
tags: [typescript]
related: ["[[Generics]]", "[[Mapped types и utility types]]", "[[as const и satisfies]]"]
---
# keyof, typeof и indexed access

**Определение.** Операции только на уровне типов: в рантайме их нет, они стираются при компиляции.

## keyof

📖 [Keyof type operator](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)

`keyof T` — union всех ключей типа как литералов.

```ts
interface User { id: number; name: string }
type K = keyof User;   // "id" | "name"
```

- Используют там, где нужен набор допустимых ключей (`K extends keyof T` в [[Generics]]) и как набор для перебора в mapped types.
- С index signature результат шире: `keyof { [k: string]: number }` — `string | number`, потому что числовые ключи в JS тоже строки.

## typeof в позиции типа

📖 [Typeof type operator](https://www.typescriptlang.org/docs/handbook/2/typeof-types.html)

Берёт тип значения при компиляции. Не путать с рантайм-`typeof`, который возвращает строку.

```ts
const config = { host: "x", port: 1 };
type Config = typeof config;            // { host: string; port: number }
type ConfigKey = keyof typeof config;   // "host" | "port"
```

## Indexed access: T[K]

📖 [Indexed access types](https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html)

Тип значения по ключу.

```ts
type A = User["name"];        // string
type B = User[keyof User];    // number | string — union значений
type C = string[][number];    // string — тип элемента массива
```

## Частые ошибки понимания
- **«`typeof` в типе — то же, что в JS».** В типе он берёт тип переменной при компиляции, в JS возвращает строку в рантайме.
- **«`keyof` всегда даёт литералы».** С index signature `[k: string]` получится `string | number`.

### Самопроверка
- Как получить union ключей объекта-константы? Union его значений?
- Как получить тип элемента массива?
- Что вернёт `keyof` для типа с `[key: string]: V`?

## Связи
- [[Generics]] — `K extends keyof T` и возврат `T[K]` связывают параметры.
- [[Mapped types и utility types]] — `[K in keyof T]: T[K]` перебирает ключи и берёт тип значения.
- [[as const и satisfies]] — `typeof ROLES[number]` от массива `as const` даёт union литералов.
