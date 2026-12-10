---
tags: [typescript]
related: ["[[keyof, typeof и indexed access]]", "[[Conditional types и infer]]", "[[Template literal types]]"]
---
# Mapped types и utility types

**Определение.** Index signature описывает объект с любым числом ключей заданного типа. Mapped type строит новый тип, перебирая конкретный набор ключей. Это разные вещи, их часто путают.

| | Index signature | Mapped type |
|---|---|---|
| Запись | `[key: string]: V` | `[K in Keys]: V` |
| Откуда ключи | любая строка (или number, symbol) | конкретный union (`keyof T`, `"a" \| "b"`) |
| Типы значений | один для всех | могут зависеть от ключа (`T[K]`) |

## Index signature

📖 [Index signatures](https://www.typescriptlang.org/docs/handbook/2/objects.html#index-signatures)

```ts
type Dict = { [key: string]: number };
const a: Dict = {};                  // ок, ключей может быть ноль
const c: Dict = { x: "1" };          // ошибка: значение не number
```

- `key` — просто имя-заглушка. Ключ: `string`, `number`, `symbol` или шаблон (`` [key: `data-${string}`] ``). Union литералов туда не поставить.
- Именованные поля должны подходить под тип значения сигнатуры.
- `d.anything` даёт `number`, даже если ключа нет. Флаг `noUncheckedIndexedAccess` добавляет `| undefined`.
- Ограничить количество ключей нельзя: это проверяет код или валидатор.

## Mapped type

📖 [Mapped types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html#mapping-modifiers)

`[K in X]` перебирает union `X`, и все его члены становятся ключами результата, обязательными по умолчанию. Это не рантайм-`in`, а часть синтаксиса.

```ts
type T1 = { [K in "a" | "b"]: number };   // { a: number; b: number }
type Flags = { [K in keyof User]: boolean };
```

- Модификаторы: `?` / `-?` (опциональность), `readonly` / `-readonly`.
- Убрать ключи: `[K in Exclude<keyof T, "id">]: T[K]`.

### Key remapping через as

📖 [Key remapping via as](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html#key-remapping-via-as)

Ключ, который превратился в `never`, пропадает:

```ts
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};
```

## Utility types изнутри

📖 [Utility types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

```ts
type Partial<T>  = { [K in keyof T]?: T[K] };
type Required<T> = { [K in keyof T]-?: T[K] };
type Readonly<T> = { readonly [K in keyof T]: T[K] };
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
type Record<K extends keyof any, V> = { [P in K]: V };
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

`Record<string, V>` — то же, что `{ [key: string]: V }`. `ReturnType`, `Parameters`, `Awaited` построены на `infer` — в [[Conditional types и infer]].

## Частые ошибки понимания
- **«Index signature и mapped type — одно и то же».** Сигнатура принимает любые ключи, mapped type перечисляет конкретные.
- **«В `{ [K in "a" | "b"]: number }` ключи необязательны».** Обязательны оба, нужен `?`.
- **«Index signature гарантирует, что ключ есть».** Чтение несуществующего ключа даёт тип значения без `undefined`, пока не включён `noUncheckedIndexedAccess`.

### Самопроверка
- Напиши `Partial`, `Pick`, `Omit` сам.
- Что делают `-?` и `-readonly`?
- Как через `as` оставить только ключи со строковыми значениями?

## Связи
- [[keyof, typeof и indexed access]] — `keyof T` даёт набор ключей, `T[K]` — тип значения.
- [[Conditional types и infer]] — `never` в `as` и в `Exclude` убирает ключи; часть утилит построена на `infer`.
- [[Template literal types]] — key remapping с шаблоном строит ключи вроде `getName`.
