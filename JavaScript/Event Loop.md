---
tags: [javascript]
related: ["[[Функции и execution context]]", "[[RTK Query]]", "[[Rehydration]]", "[[New Architecture]]", "[[setState и хуки]]", "[[Промисы]]", "[[Потоки и ворклеты]]", "[[Движки JS и браузера]]", "[[Рендер в браузере]]"]
---
# Event Loop

📖 [MDN: Execution model — job queue and event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model#job_queue_and_event_loop)

**Определение.** JS выполняет код в **одном потоке** на одном call stack. Асинхронность обеспечивает окружение (браузер или Node): оно выполняет операции и ставит колбэки в очереди. Event Loop берёт их по одной, **когда стек пуст**.

Таймеры, `fetch` и DOM — не часть языка, их даёт среда (Web API в браузере, libuv в Node). Работу делает среда, а в очередь попадает колбэк, когда она готова.

## Модель (браузер)

📖 [MDN: Tasks vs microtasks](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide#tasks_vs._microtasks) · [HTML spec: Event loops](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops)

1. Выполнить одну **задачу** (macrotask): сам скрипт тоже задача, `setTimeout`, `setInterval`, событие, сетевой колбэк, `MessageChannel`.
2. Выполнить **все микрозадачи** до опустошения очереди: реакции промисов (`then` / `catch` / `finally`, продолжение после `await`), `queueMicrotask`, `MutationObserver`. Микрозадачи, созданные в процессе, тоже выполняются.
3. Если пора, **рендер**: `requestAnimationFrame` → style → layout → paint.
4. Повторить.

```js
console.log(1);
setTimeout(() => console.log(4));
Promise.resolve().then(() => console.log(3));
console.log(2);
// 1 2 3 4
```

📖 [MDN: dispatchEvent](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent) · [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)

- При `el.click()` и `dispatchEvent()` обработчики выполняются синхронно, а не задачей.
- `requestAnimationFrame` вызывается перед отрисовкой кадра, поэтому его порядок относительно `setTimeout(0)` не гарантирован.

## Промисы и `async` синхронны до первой паузы

📖 [async function: execution order](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function#async_functions_and_execution_order) · [Run-to-completion](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model#run-to-completion)

- `new Promise(executor)` выполняет `executor` **синхронно**. В очередь микрозадач уходит только реакция (`then`).
- `async`-функция выполняется синхронно до первого `await`. Всё после `await` идёт микрозадачей.
- `async`-функция всегда возвращает промис. `throw` внутри превращается в rejected-промис, поэтому `try/catch` вокруг вызова без `await` ошибку не поймает.

```js
async function f() {
  console.log('A');   // синхронно
  await null;
  console.log('C');   // микрозадача
}
f(); console.log('B'); // A B C

try { fails(); } catch {}          // не поймает: fails() вернула rejected-промис
try { await fails(); } catch {}    // поймает
```

## Node.js

📖 [Node.js: Event loop, timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

Фазы: timers → pending → poll (I/O) → check (`setImmediate`) → close. `process.nextTick` выполняется **раньше** промисов между операциями.

## Где важно
- Длинная синхронная задача (>50 мс) блокирует ввод и рендер. Лечение: разбить работу, отдать управление (`setTimeout`, `scheduler.yield`), вынести в Web Worker.
- Порядок обновлений состояния после `await`, батчинг в React.
- Гонки запросов: ответы приходят в порядке завершения, а не отправки.

## Частые ошибки понимания
- `setTimeout(fn, 0)` выполнится сразу. Нет: это следующая задача, после всех микрозадач и, возможно, после рендера. Для вложенных таймеров есть минимальная задержка.
- `await` блокирует поток. Нет: он приостанавливает только функцию, остаток идёт микрозадачей.
- Бесконечная цепочка микрозадач «асинхронна, значит безопасна». Нет: она блокирует рендер так же, как синхронный цикл.
- Промисы — это «многопоточность». JS-код всё равно выполняется в одном потоке.
- «Executor промиса асинхронный». Нет: он выполняется сразу, асинхронна только реакция.
- «`try/catch` ловит ошибку `async`-функции». Только если её вызов стоит под `await`.

## Связи
- [[Функции и execution context]] — Event Loop ждёт, пока call stack контекстов опустеет.
- [[RTK Query]] — запросы, подписки и обновления кэша — асинхронные задачи и микрозадачи. Отсюда `isFetching` и гонки.
- [[Rehydration]] — восстановление стора из хранилища асинхронно, первый рендер происходит раньше.
- [[New Architecture]] — старый Bridge — асинхронная очередь сообщений между потоками. JSI позволяет синхронный вызов прямо из стека.
- [[setState и хуки]] — React планирует render микрозадачей после клика и макрозадачей через Scheduler для остального.
- [[Промисы]] — API промисов: состояния, цепочки, комбинаторы, async/await.
- [[Потоки и ворклеты]] — в RN тот же принцип очереди: занятый JS-поток задерживает обработчики, но не нативный скролл.
- [[Движки JS и браузера]] — очереди и таймеры даёт окружение, а не JS-движок.
- [[Рендер в браузере]] — что происходит на шаге рендера: layout, paint, composite.
