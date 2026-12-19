---
tags: [javascript]
related: ["[[Прототипы]]", "[[Symbol и итераторы]]", "[[FormData, File и Blob]]"]
---
# Методы Object

📖 [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries) · [Object.fromEntries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries)

**Определение.** `Object.keys`, `Object.values` и `Object.entries` превращают объект в массив. `Object.fromEntries` делает обратное: собирает объект из пар `[ключ, значение]`. У обычного объекта нет `map`, `filter` и `forEach`, поэтому его перебирают и преобразуют через эти методы.

```js
const user = { name: 'Ruslan', city: 'Astana', age: 29 };

Object.keys(user);     // ['name', 'city', 'age']
Object.values(user);   // ['Ruslan', 'Astana', 29]
Object.entries(user);  // [['name', 'Ruslan'], ['city', 'Astana'], ['age', 29]]

Object.fromEntries([['name', 'Ruslan'], ['age', 29]]); // { name: 'Ruslan', age: 29 }
```

`entries` и `fromEntries` взаимно обратны: `Object.fromEntries(Object.entries(obj))` даёт поверхностную копию.

## Перебор и преобразование

```js
for (const [key, value] of Object.entries(user)) console.log(key, value);
```

Схема преобразования: `entries`, затем методы массива, затем `fromEntries`.

```js
const prices = { apple: 100, pear: 250, plum: 40 };

const result = Object.fromEntries(
  Object.entries(prices)
    .filter(([, price]) => price > 50)           // оставить дороже 50
    .map(([name, price]) => [name, price * 2])   // удвоить цену
);
// { apple: 200, pear: 500 }
```

## Что попадает в результат

📖 [Enumerability and ownership of properties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)

`keys`, `values` и `entries` работают одинаково:
- только **собственные** поля, унаследованные из прототипа пропускаются;
- только **перечисляемые** поля и только со строковыми ключами, ключи-`Symbol` пропускаются;
- порядок: сначала целочисленные ключи по возрастанию, потом остальные в порядке добавления;
- числовые ключи становятся строками;
- на `null` и `undefined` бросают `TypeError`.

```js
Object.entries({ b: 1, 2: 'x', a: 2, 1: 'y' });
// [['1', 'y'], ['2', 'x'], ['b', 1], ['a', 2]]

Object.entries(['a', 'b']); // [['0', 'a'], ['1', 'b']]
Object.entries('hi');       // [['0', 'h'], ['1', 'i']]
```

## fromEntries принимает любой iterable
`Object.fromEntries` принимает не только массив, а любой итерируемый объект, который при переборе отдаёт пары `[ключ, значение]`.

```js
Object.fromEntries(new Map([['a', 1], ['b', 2]]));     // Map
Object.fromEntries(new URLSearchParams('a=1&b=2'));    // параметры запроса
Object.fromEntries(new FormData(form));                // FormData

const map = new Map(Object.entries(user));             // и обратно: объект в Map
```

- Каждый элемент должен быть парой, иначе `TypeError`.
- Если ключ повторяется, остаётся последнее значение.
- Ключ приводится к строке (или остаётся `Symbol`).

## Другие полезные методы

📖 [Object.hasOwn()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwn) · [structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)

```js
Object.assign({}, a, b);       // скопировать собственные поля в первый объект, он же возвращается
({ ...a, ...b });              // то же через spread, создаёт новый объект
Object.hasOwn(user, 'name');   // есть ли собственное поле
Object.freeze(user);           // запретить менять поля (поверхностно)
structuredClone(user);         // глубокая копия
```

## Частые ошибки понимания
- **«`Object.keys` видит поля из прототипа».** Только собственные. Унаследованные видит `for...in`.
- **«Порядок ключей — порядок добавления».** Целочисленные ключи идут первыми и по возрастанию.
- **«`fromEntries(entries(obj))` — глубокая копия».** Поверхностная: вложенные объекты — те же ссылки. Глубокую даёт `structuredClone`.
- **«`fromEntries` работает только с массивом».** С любым iterable пар: `Map`, `URLSearchParams`, `FormData`.
- **«`Object.freeze` замораживает всё».** Только верхний уровень, вложенные объекты меняются.

### Самопроверка
- Какой порядок у `Object.keys({ b: 1, 2: 'x', a: 2, 1: 'y' })`?
- Как удвоить все значения объекта одной цепочкой?
- Почему `Object.fromEntries(new FormData(form))` работает без подготовки?

## Связи
- [[Прототипы]] — методы берут только собственные поля, цепочку прототипов не смотрят.
- [[Symbol и итераторы]] — `fromEntries` перебирает аргумент по протоколу итерации, а ключи-символы `keys`/`entries` пропускают.
- [[FormData, File и Blob]] — `FormData` при переборе отдаёт пары, поэтому `Object.fromEntries(data)` даёт объект для JSON.
