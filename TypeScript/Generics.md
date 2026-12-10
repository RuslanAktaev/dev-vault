---
tags: [typescript]
related: ["[[keyof, typeof и indexed access]]", "[[Conditional types и infer]]", "[[Сужение типов]]", "[[Структурная типизация и вариантность]]"]
---
# Generics

📖 [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

**Определение.** Generic — параметр типа: тип, который подставляется при использовании. Нужен, когда тип результата зависит от типа аргумента, но заранее неизвестен. Без него выбор между `any` (теряем типы) и копией функции под каждый тип.

```ts
function first(arr: any[]): any { return arr[0]; }   // результат any

function first<T>(arr: T[]): T { return arr[0]; }    // T выводится из аргумента
const n = first([1, 2, 3]);      // number
```

Явно писать `first<number>(...)` обычно не нужно: `T` выводится сам. Generic бывает у функций, интерфейсов, типов и классов.

## Ограничения: extends

📖 [Generic constraints](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-constraints)

Без ограничения про `T` ничего не известно, и к его полям обращаться нельзя. `extends` задаёт минимум, который `T` обязан иметь. Это «подходит под форму», а не наследование.

```ts
function id<T extends { length: number }>(x: T): T { return x; }
id("abc");   // string: результат остаётся точным типом
id(42);      // ошибка: у number нет length
```

## Значения по умолчанию

📖 [Generic parameter defaults](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-parameter-defaults)

```ts
interface Response<T = unknown> { data: T; status: number }
const a: Response = { data: 1, status: 200 };   // data: unknown
```

## Связь между параметрами

📖 [Type parameters in constraints](https://www.typescriptlang.org/docs/handbook/2/generics.html#using-type-parameters-in-generic-constraints)

Один параметр ограничивают через другой:

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
getProp({ id: 1, name: "a" }, "name");   // string
getProp({ id: 1, name: "a" }, "oops");   // ошибка
```

`keyof` и `T[K]` — в [[keyof, typeof и indexed access]].

## Частые ошибки понимания
- **«Generic — то же, что `any`».** Generic сохраняет связь между входом и выходом, `any` её теряет.
- **«`extends` в generic — наследование».** Это ограничение формы, подходит любой тип с нужными полями.
- **«`T extends X` обрезает результат до `X`».** Результат остаётся точным выведенным типом.

### Самопроверка
- Зачем generics, если есть `any` и `unknown`?
- Когда тип выводится сам, а когда его надо указывать?
- Напиши `getProp` и обёртку над `fetch` с типом ответа.

## Связи
- [[keyof, typeof и indexed access]] — `K extends keyof T` и `T[K]` — главный приём связи параметров.
- [[Conditional types и infer]] — conditional types работают над параметрами типа и распределяются по union только для голого `T`.
- [[Сужение типов]] — type guard `x is T` и проверки внутри generic-функций.
- [[Структурная типизация и вариантность]] — общий `T` связывает параметр обработчика с элементами массива, иначе мешает контравариантность.
