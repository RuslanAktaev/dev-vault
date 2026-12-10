---
tags: [typescript]
related: ["[[Сужение типов]]", "[[Структурная типизация и вариантность]]", "[[Declarations]]"]
---
# type и interface

📖 [Differences between type aliases and interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)

**Определение.** `A | B` — значение одного из типов, `A & B` — значение, которое подходит под оба. `interface` описывает форму объекта и умеет сливаться, `type` может описать любой тип, но не сливается.

## Union

📖 [Union types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)

Доступны только члены, которые есть у **всех** вариантов, пока тип не сужен.

```ts
declare const pet: Cat | Dog;
pet.name;     // ок: есть у обоих
pet.meow();   // ошибка: у Dog нет
```

**Пропсы с режимом** — discriminated union целых объектов: после проверки `props.mode` сужается весь объект, включая `form`. Поле `form: A | B` или generic `T extends A | B` связи между `mode` и `form` не дают.

```ts
type FormProps =
  | { mode: 'register'; form: RegisterForm }
  | { mode: 'update'; form: EditForm };
```

## Intersection

📖 [Intersection types](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)

Для объектов — слияние полей: `{ name: string } & { age: number }`. Конфликт не даёт ошибки в самом `&`, а даёт `never`:

```ts
type X = { id: string } & { id: number };   // id: string & number = never
type Y = { kind: 'a' } & { kind: 'b' };     // весь тип never
```

## interface: extends и слияние

📖 [Extending types](https://www.typescriptlang.org/docs/handbook/2/objects.html#extending-types)

- `extends`: конфликтующее поле — ошибка сразу. Сузить можно (`id: 'x'` при `id: string`), заменить на несовместимое нельзя: наследник должен быть подтипом.
- Одноимённые `interface` в одном скоупе сливаются, одноимённые `type` — ошибка Duplicate identifier. Так расширяют библиотеки и `window`. Подробно — в [[Declarations]].

## Сравнение

| | `interface` | `type` |
|---|---|---|
| Слияние одноимённых | да | нет, ошибка |
| Что описывает | объектные типы, включая функции | любой: примитив, union, tuple, mapped, conditional |
| Расширение | `extends`, конфликт — ошибка | `&`, конфликт — `never` |

**Что выбрать.** `interface` — для контрактов объектов и там, где нужно слияние. `type` — для union, tuple, mapped, conditional и утилит. Для обычных объектов подходят оба, важнее единый стиль.

## Частые ошибки понимания
- **«`&` с конфликтом полей даст ошибку».** Даст `never`, тихо.
- **«`extends` и `&` одинаковы».** `extends` ругается на конфликт сразу, `&` нет.
- **«Можно обратиться к полю любого варианта union».** Только к общим, пока тип не сужен.

### Самопроверка
- В чём разница между `type` и `interface`?
- Что будет с `{ id: string } & { id: number }`?
- Как типизировать пропсы компонента с разными режимами?

## Связи
- [[Сужение типов]] — union объектов с меткой сужается проверкой метки.
- [[Структурная типизация и вариантность]] — `interface extends` проверяет, что наследник — подтип.
- [[Declarations]] — правила declaration merging: что с чем сливается и в каком скоупе.
