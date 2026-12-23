---
tags: [moc, javascript]
related: []
---
# JavaScript MOC

Порядок чтения: типы → контекст → замыкания → this → прототипы → Event Loop → промисы → Symbol и итераторы → методы Object → модули. Окружение: движки → память и сборка мусора → сборка и транспиляция.

- [[Типы]] — 8 типов, `NaN`, `typeof null`, приведение `null`/`undefined`, bigint.
- [[Функции и execution context]] — call stack, две фазы контекста, hoisting и TDZ, виды функций.
- [[Closures]] — функция + лексическое окружение, захват переменной, stale closures.
- [[This binding]] — 4 правила привязки, `bind` против `call`, что делает `new`, стрелочные функции, `this` верхнего уровня по средам.
- [[Прототипы]] — `[[Prototype]]`, `__proto__` и `prototype`, цепочка и поиск, мутация против переприсваивания, связь с `class`.
- [[Event Loop]] — задачи, микрозадачи, рендер, порядок выполнения, синхронный executor и `async` до `await`, отличия Node.
- [[Промисы]] — состояния и executor, then/catch/finally, fetch и `res.ok`, async/await, комбинаторы `all`/`allSettled`/`race`/`any`, задачи к собесу.
- [[Symbol и итераторы]] — уникальные символы и реестр, протокол итерации, генераторы, `yield*`.
- [[Методы Object]] — `keys`/`values`/`entries`/`fromEntries`, что попадает в результат и в каком порядке, `fromEntries` с любым iterable, копии и `freeze`.
- [[Модули]] — классический скрипт и модуль, CommonJS и ESM, live bindings, как Node выбирает формат, CJS через бандлер, tree-shaking и barrel-файлы.
- [[Движки JS и браузера]] — JS-движок против движка браузера, таблица по браузерам и рантаймам, Hermes в RN.
- [[Память и сборка мусора]] — куча и ссылки, достижимость от корней, mark-and-sweep, поколения V8, `WeakMap`, утечки и heap snapshot.
- [[Сборка и транспиляция]] — бандлер против транспилятора, чем собирают Angular, Next.js и RN, Babel вырезает типы, tree shaking, code splitting, HMR, транспиляция против полифилов.
