---
tags: [typescript]
related: ["[[Generics]]", "[[Mapped types и utility types]]", "[[Template literal types]]", "[[any, unknown и never]]"]
---
# Conditional types и infer

📖 [Conditional types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)

**Определение.** `T extends U ? X : Y` — «если `T` подходит под `U`, то `X`, иначе `Y`». Это единственный синтаксис, остальное — приёмы вокруг него.

```ts
type A<T> = T extends string ? string : number;
A<"abc">;   // string
```

## infer

📖 [Inferring within conditional types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#inferring-within-conditional-types)

Деструктуризация на уровне типов: условие проверяет форму, `infer X` называет то, что стоит на этом месте. Пишется только после `extends`, виден только в ветке «да».

```ts
type Unwrap<T> = T extends Promise<infer U> ? U : T;
Unwrap<Promise<string>>;   // string
Unwrap<boolean>;           // boolean (ветка else)

type ReturnType<F> = F extends (...args: any[]) => infer R ? R : never;
type Parameters<F> = F extends (...args: infer P) => any ? P : never;
type Awaited<T>    = T extends Promise<infer U> ? Awaited<U> : T;   // упрощённо
```

- Работает в аргументе generic, возврате и аргументах функции, элементе массива или кортежа (`[infer Head, ...infer Rest]`), поле объекта, куске шаблонной строки.
- «Любой `T<U>` → `U`» не написать: тип нельзя параметризовать generic'ом без аргумента. Для каждой обёртки своя версия (`UnwrapPromise`, `UnwrapArray`).
- `Unwrap2<T, U> = T extends Promise<U> ? U : T` — ловушка: `U` приходится передавать самому, с дефолтом получится `unknown`.

## Приёмы
1. **`never` как «ничего».** Ветка с `never` исчезает из union, так фильтруют:
    ```ts
    type Exclude<T, U> = T extends U ? never : T;
    Exclude<"a" | "b" | "c", "a">;   // "b" | "c"
    ```
2. **Распределение по union.** Если `T` — голый параметр, условие применяется к каждому члену отдельно: `ToArray<string | number>` → `string[] | number[]`.
3. **Отключение распределения** — обернуть в кортеж: `[T] extends [any] ? T[] : never` даёт `(string | number)[]`.
4. **Цепочки** — ветка сама conditional type: if / else if / else.
5. **Рекурсия** — тип вызывает себя (`Awaited`, `DeepPartial`).

📖 [Distributive conditional types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#distributive-conditional-types)

## Частые ошибки понимания
- **«`infer` можно писать где угодно».** Только в части после `extends`.
- **«Union проверяется целиком».** Для голого `T` условие распределяется по членам; целиком — только через `[T]`.
- **«Параметр вместо `infer` сделает то же».** Его придётся знать и передать заранее.

### Самопроверка
- Напиши `ReturnType`, `Parameters` или `Awaited`.
- Почему `ToArray<string | number>` даёт `string[] | number[]` и как получить `(string | number)[]`?
- Как через `never` отфильтровать union?

## Связи
- [[Generics]] — conditional type работает над параметром типа; распределение есть только у голого параметра.
- [[Mapped types и utility types]] — `Exclude` и `never` в `as` убирают ключи; `Omit` построен на `Exclude`.
- [[Template literal types]] — `infer` внутри шаблона разбирает строку.
- [[any, unknown и never]] — `never` как пустой union, который исчезает при объединении.
