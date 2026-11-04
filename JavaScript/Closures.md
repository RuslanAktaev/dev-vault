---
tags: [javascript]
related: ["[[Функции и execution context]]", "[[This binding]]", "[[Идемпотентность и чистые функции]]", "[[setState и хуки]]"]
---
# Closures

📖 [MDN: Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures)

**Определение.** Замыкание — функция вместе со **ссылкой** на лексическое окружение, в котором она была создана. Это не копия значений и не контекст вызова. Функция «помнит» переменные внешней области видимости даже после того, как внешняя функция завершилась.

```js
function counter() {
  let n = 0;
  return () => ++n;   // замыкает n
}
const next = counter();
next(); next(); // 2
```

## Ключевая идея

📖 [Lexical scoping](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures#lexical_scoping) · [Closure scope chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures#closure_scope_chain)

- Захватывается **переменная (binding), а не её значение**. Если переменная изменится, замыкание увидит новое значение.
- Замыкание создаётся **при каждом вызове** внешней функции. Каждый вызов даёт новое окружение, поэтому два счётчика из двух вызовов `counter()` независимы.
- Окружение живёт, пока на него есть ссылка, даже после того как внешняя функция завершилась и её контекст снят со стека.
- Область видимости **лексическая**: определяется тем, где функция написана, а не тем, где вызвана.

## Где применяется

📖 [Practical closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures#practical_closures) · [Emulating private methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures#emulating_private_methods_with_closures) · [Closures in loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures#creating_closures_in_loops_a_common_mistake)

Приватное состояние и модули, фабрики функций, частичное применение и каррирование, memoize, обработчики событий и колбэки, хуки React (каждый рендер — новое замыкание над props и state).

## Частые ошибки понимания
- **`var` в цикле.** `var` — одна переменная на всю функцию, и все колбэки замыкают её. Вызываются они после цикла, когда `i` уже 3. `let` создаёт новое окружение на каждую итерацию. Причина не в `setTimeout`, а в общей переменной и вызове после её изменения.

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j)); // 0 1 2
```
- **Stale closure в React**: `useEffect` / `setInterval` / `useCallback` с неполными зависимостями видят значения из старого рендера. Лечится правильными deps, функциональным `setState(prev => …)` или `useRef`.
- **Утечки памяти**: замыкание удерживает всё окружение. Долгоживущий обработчик держит большие объекты.
- «Замыкание копирует значения» — нет, см. выше.

## Связи
- [[Функции и execution context]] — замыкание — ссылка функции на Lexical Environment контекста, где она создана.
- [[This binding]] — контраст: scope лексический, а `this` динамический (кроме стрелочных функций, которые берут `this` лексически, как замыкание).
- [[Идемпотентность и чистые функции]] — функция, читающая через замыкание изменяемую переменную, нечистая: тот же аргумент может дать другой результат.
- [[setState и хуки]] — `count` в рендере — константа, захваченная замыканием; `setState` — диспетчер, замкнутый на файбер.
