---
tags: [typescript]
related: ["[[Сужение типов]]", "[[as const и satisfies]]", "[[Conditional types и infer]]"]
---
# any, unknown и never

📖 [any](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any) · [unknown](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown) · [never](https://www.typescriptlang.org/docs/handbook/2/functions.html#never)

**Определение.** `unknown` и `never` — две крайние точки иерархии: в `unknown` присваивается всё, `never` присваивается во всё. `any` стоит вне иерархии: он отключает проверку.

| | Положить в него | Присвоить из него | Обратиться к значению |
|---|---|---|---|
| `any` | что угодно | куда угодно, кроме `never` | всё, без проверки |
| `unknown` | что угодно | только в `unknown` и `any` | нельзя, пока не сужен |
| `never` | только `never` | куда угодно | нельзя, даже после сужения |

## any и unknown

```ts
let x: any = 5;
x.foo.bar();               // ок, TS не проверяет

let u: unknown = getData();
u.foo;                     // ошибка
if (typeof u === 'string') u.toUpperCase();   // ок после сужения
```

`unknown` — для данных с неизвестным типом: ответ API, `catch (e)`, `JSON.parse`.

## never

Тип без значений. Где встречается:
- функция, которая всегда бросает или не завершается: `function fail(): never`;
- пересечение несовместимых типов: `string & number`;
- ветка после исчерпывающей проверки (см. [[Сужение типов]]);
- фильтр в conditional types и в `as` у mapped types.

`string | never` — это `string`: `never` не добавляет значений. Сужение не помогает: `typeof n === 'string'` оставляет `never`.

## Приведение: as и двойное as

📖 [Type assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)

`value as T` — заверение компилятору, в рантайме значение не меняется. Обычный `as` работает, только если типы перекрываются.

```ts
const n = 5;
n as string;              // ошибка: не перекрываются
n as unknown as string;   // ок, но .toUpperCase() упадёт в рантайме
```

Через `unknown` можно привести что угодно к чему угодно. Оправдано для неточных типов библиотеки и частичных моков в тестах. Для внешних данных — валидация (zod) или type guard.

## Частые ошибки понимания
- **«`unknown` — безопасный `any`, с ним можно работать так же».** Из `unknown` ничего не достать без сужения.
- **«`any` присваивается во всё».** Кроме `never`.
- **«`as` преобразует значение».** В рантайме ничего не происходит.

### Самопроверка
- В чём разница между `any` и `unknown`?
- Где встречается `never` и почему `string | never` — это `string`?
- Что делает `as unknown as T` и когда это оправданно?

## Связи
- [[Сужение типов]] — `unknown` превращают в конкретный тип проверками; `never` в `default` ловит пропущенный вариант.
- [[as const и satisfies]] — `satisfies` проверяет, `as` только заверяет.
- [[Conditional types и infer]] — `never` в ветке условного типа убирает член union.
