---
tags: [javascript]
related: ["[[Типы]]", "[[Функции и execution context]]", "[[Промисы]]", "[[Методы Object]]"]
---
# Symbol и итераторы

**Определение.** `Symbol` — примитив, каждое значение которого уникально. Используется как ключ свойства, который не столкнётся с другими. Итератор — объект с методом `next()`, который возвращает `{ value, done }`. Итерируемый объект — тот, у которого есть метод `[Symbol.iterator]()`, возвращающий итератор.

## Symbol

📖 [MDN: Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) · [Well-known symbols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol#well-known_symbols) · [Global symbol registry](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol#shared_symbols_in_the_global_symbol_registry)

- `Symbol('id')` всегда новый: `Symbol('id') !== Symbol('id')`. Описание нужно только для отладки.
- `Symbol.for('id')` берёт символ из глобального реестра по ключу: два вызова вернут один и тот же символ.
- Встроенные символы (`Symbol.iterator`, `Symbol.asyncIterator`, `Symbol.toPrimitive`) — точки, через которые движок вызывает твой код.

## Протокол итерации

📖 [Iteration protocols](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) · [Iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) · [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol)

`for...of`, спред `[...x]`, деструктуризация `const [a, b] = x` и `Array.from` вызывают `x[Symbol.iterator]()` и дёргают `next()`, пока не придёт `done: true`.

```js
class Bag {
  items = [1, 2, 3];
  *[Symbol.iterator]() {
    yield* this.items;
  }
}
for (const x of new Bag()) console.log(x); // 1, 2, 3
[...new Bag()]; // [1, 2, 3]
```

Существующий объект делают итерируемым присваиванием (функция обычная, не стрелочная — нужен `this`):

```js
const bag = { items: [1, 2, 3] };
bag[Symbol.iterator] = function* () {
  yield* this.items;
};
[...bag]; // [1, 2, 3]
```

- `*[Symbol.iterator]() { … }` — **объявление метода** с вычисляемым именем, а не вызов. Звёздочка делает его генератором. Вызывает его движок при `for...of`, спреде и деструктуризации.
- Для класса метод объявляют в классе, а не вешают на экземпляр: иначе его нет у других экземпляров, и TS ругается на тип.

## Генераторы

📖 [function*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*) · [Iterators and generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_generators#generator_functions)

- Вызов генераторной функции тело не выполняет, а возвращает объект-генератор. Он одновременно итератор (есть `next`) и итерируемый (его `[Symbol.iterator]` возвращает его самого).
- `next()` вызывает движок, когда генератор используется в `for...of` или спреде.
- `yield [1, 2, 3]` отдаёт один элемент — массив. `yield* [1, 2, 3]` отдаёт элементы по одному.
- `yield* x` ≈ `for (const v of x) yield v`: берёт итератор `x`, а не индексы, поэтому работает с любым итерируемым (Set, строка, другой генератор).
- `return x` попадает в `{ value: x, done: true }`. `for...of` и спред это значение игнорируют. Значение выражения `yield* inner()` — это `return` делегата.

```js
function* inner() { yield 1; return 'end'; }
function* outer() {
  const r = yield* inner(); // r === 'end'
  yield r;
}
[...outer()]; // [1, 'end']
```

## Частые ошибки понимания
- **«`*[Symbol.iterator]()` что-то вызывает».** Это объявление метода, вызывает его движок.
- **«`yield` и `yield*` одинаковы».** `yield` отдаёт значение целиком, `yield*` делегирует и отдаёт элементы по одному.
- **«`for...of` видит `return` генератора».** Нет, цикл заканчивается на `done: true` и это значение пропускает.
- **«`Symbol('x') === Symbol('x')`».** Нет. Одинаковые символы по ключу даёт только `Symbol.for`.

## Связи
- [[Типы]] — `symbol` — один из семи примитивов.
- [[Функции и execution context]] — генератор приостанавливает свой контекст на `yield` и возвращает его на стек при `next()`.
- [[Промисы]] — промис даёт одно значение, для потока значений — async iterator и `for await...of`.
- [[Методы Object]] — `Object.fromEntries` принимает любой iterable пар; ключи-символы `keys`/`entries` пропускают.
