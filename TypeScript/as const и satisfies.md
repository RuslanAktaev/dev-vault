---
tags: [typescript]
related: ["[[keyof, typeof и indexed access]]", "[[any, unknown и never]]"]
---
# as const и satisfies

**Определение.** Оба оператора ставятся на выражение и управляют тем, какой тип из него получится. TS различает **проверку** («подходит ли под тип») и **тип результата**. Аннотация делает обе сразу, `as const` и `satisfies` их разделяют.

| | Что проверяет | Тип результата |
|---|---|---|
| `: T` | подходит ли под `T` | `T` (точность потеряна) |
| `satisfies T` | подходит ли под `T` | выведенный из значения |
| `as const` | ничего | выведенный, максимально точный и `readonly` |
| `as T` | почти ничего | `T`, даже если это ложь |

## as const

📖 [Const assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)

Отключает расширение литералов: строки и числа остаются литералами, поля становятся `readonly`, массив — `readonly`-кортежем.

```ts
let a = { prop: "hello" };            // { prop: string }
let b = { prop: "hello" } as const;   // { readonly prop: "hello" }

const ROLES = ["admin", "user", "guest"] as const;
type Role = typeof ROLES[number];     // "admin" | "user" | "guest"
```

Последний приём заменяет `enum`: список живёт в одном месте, есть и в рантайме, и в типах.

- Применяется только к литералам. `someVar as const` и `fn() as const` — ошибка TS1355.
- У `const c = "hello"` ничего не добавляет: тип уже `"hello"`. Нужен там, где TS расширяет: `let`, поля, элементы массива, `return`, аргумент.

## satisfies

📖 [The satisfies operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator)

Проверяет, что выражение подходит под `T`, но **не меняет** выведенный тип. Решает проблему аннотации, которая стирает точность:

```ts
type RGB = [number, number, number];

const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Record<"red" | "green", string | RGB>;

palette.green.toUpperCase();   // ок: green — string
// с аннотацией `: Record<...>` здесь была бы ошибка: green может быть RGB
```

Опечатку в ключе ловит так же, как аннотация.

## Где и как долго действуют
- Ставятся на любое выражение: аргумент, `return`, элемент массива. На практике — один раз там, где значение создаётся.
- Действуют только на своё выражение. Копия (`const b = a`) наследует тип. `let x = {...} satisfies T` потом проверяется по выведенному типу, `T` уже забыт: нужен контроль при каждом присваивании — ставят `: T`.
- `{ ... } as const satisfies Config` — максимально точный тип с проверкой против `Config`.

## Частые ошибки понимания
- **«`satisfies` меняет тип переменной на `T`».** Тип остаётся выведенным, `T` только проверяет.
- **«`as const` можно повесить на переменную».** Только на литерал в месте создания.
- **«`as T` — то же, что `satisfies T`».** `as` не проверяет и может соврать.

### Самопроверка
- Как из массива значений получить union литералов?
- Чем `satisfies` отличается от `: T` и от `as T`?
- Зачем `as const satisfies` вместе?

## Связи
- [[keyof, typeof и indexed access]] — `typeof X[number]` превращает массив `as const` в union.
- [[any, unknown и never]] — `as T` и `as unknown as T` — приведение без проверки, в отличие от `satisfies`.
