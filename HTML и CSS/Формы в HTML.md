---
tags: [html-css]
related: ["[[Семантика HTML]]", "[[FormData, File и Blob]]", "[[Формы]]"]
---
# Формы в HTML

📖 [form](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form) · [label](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label)

**Определение.** Форма собирает поля и отправляет их одним действием. Отправка идёт по клику на `submit` или по Enter в поле, без перехвата страница перезагрузится.

```html
<form id="profile">
  <label for="username">Имя</label>
  <input id="username" name="username" type="text" required>

  <label>
    Аватар
    <input name="avatar" type="file" accept="image/*">
  </label>

  <button type="submit">Отправить</button>
</form>
```

- `label` связывается с полем через `for` и `id` или вложенностью. Клик по подписи ставит курсор в поле, скринридер её озвучивает. `placeholder` подпись не заменяет. В React вместо `for` пишут `htmlFor`.
- `name` определяет ключ, под которым значение уйдёт на сервер. Поле без `name` не отправляется.
- `type` меняет клавиатуру на телефоне и включает проверку (`email`, `number`, `tel`).
- `required`, `minlength`: проверка браузера. Сервер всё равно проверяет сам.
- `button` внутри формы без `type` считается `submit`. Кнопке, которая не должна отправлять форму, ставят `type="button"`.

## Перехват отправки

📖 [submit event](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event) · [HTMLFormElement.elements](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/elements)

Отправить данные можно двумя способами: как JSON или как FormData. Без файлов — JSON, значения читаются из полей напрямую:

```js
const form = document.querySelector('#profile');

form.addEventListener('submit', async (event) => {
  event.preventDefault(); // отменяем перезагрузку

  const payload = {
    username: form.elements.username.value,
    email: form.elements.email.value,
  };

  await fetch('/api/profile', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });
});
```

С файлом тело — `new FormData(form)`, и `Content-Type` не ставят (см. [[FormData, File и Blob]]). Если значения лежат в состоянии React, `FormData` для JSON не нужен: отправляешь `JSON.stringify({ username, email })`.

`form.elements` — живая коллекция полей формы: `input`, `select`, `textarea`, `button`. Поле берут по `name` или `id`: `form.elements.email.value`. Имя с дефисом пишут в скобках: `form.elements['full-name']`. Это надёжнее, чем `form.email`: имена вроде `name` или `action` иначе пересекаются со свойствами самой формы.

## Частые ошибки понимания
- **«Поле без `name` тоже уйдёт».** Не уйдёт: ключа нет.
- **«`placeholder` заменяет `label`».** Он исчезает при вводе и не связывает подпись с полем.
- **«Кнопка «Отмена» в форме ничего не отправит».** Без `type="button"` она `submit`.
- **«`required` — это валидация».** Это удобство в браузере, проверка всё равно на сервере.

### Самопроверка
- Почему форма перезагружает страницу и как это отменить?
- Как связать `label` с полем двумя способами?
- Почему `form.elements.name` надёжнее, чем `form.name`?

## Связи
- [[Семантика HTML]] — `button` против `div`: фокус, Enter, отправка формы.
- [[FormData, File и Blob]] — что делать, когда в форме есть файл, и что уходит по сети.
- [[Формы]] — те же поля в React: controlled и uncontrolled, React Hook Form.
