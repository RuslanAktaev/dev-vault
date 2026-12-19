---
tags: [web]
related: ["[[Формы в HTML]]", "[[HTTP-заголовки]]", "[[Server Actions]]", "[[Методы Object]]"]
---
# FormData, File и Blob

📖 [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) · [Using FormData objects](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects)

**Определение.** `FormData` — встроенный объект (браузер, Node, React Native), который хранит пары «имя и значение». Под одним именем может лежать несколько значений, значение — строка или файл. В `fetch` он уходит телом в формате `multipart/form-data`. Это главный способ отправить файл: JSON держит только текст.

## FormData

```js
const data = new FormData();        // пустой
const data2 = new FormData(form);   // заполнен полями формы
```

Форму надо передать явно: без неё объект пустой, сам по странице он ничего не ищет. Из формы попадают только поля с `name`, поля с `disabled` пропускаются. Неотмеченный чекбокс не попадает вовсе, отмеченный без `value` даёт строку `'on'`. Значения из `type="number"` приходят строками.

```js
data.append('tag', 'react');     // добавить, старые значения остаются
data.append('tag', 'next');
data.set('username', 'aktaev');  // заменить все значения этого имени

data.get('username');            // первое значение или null
data.getAll('tag');              // ['react', 'next']
data.has('tag');                 // true
data.delete('tag');              // удалить все значения имени

```

Главное различие: `append` добавляет, `set` заменяет.

### Перебор
`FormData` итерируемый: при переборе отдаёт пары `[имя, значение]`. Методов массива у него нет.

```js
for (const [name, value] of data) console.log(name, value);
data.forEach((value, name) => {});   // в колбэке сначала значение, потом имя
data.keys(); data.values();          // итераторы имён и значений
[...data];                           // массив пар, дальше map и filter
Object.fromEntries(data);            // объект; при повторе имени остаётся последнее значение

JSON.stringify(data);                     // '{}': собственных полей у FormData нет
JSON.stringify(Object.fromEntries(data)); // '{"username":"ruslan"}'
```

## Файл из формы
Поле `input type="file"` отдаёт `FileList`, список объектов `File`, даже если файл один. В `FormData` из формы файл попадает автоматически.

```js
form.addEventListener('submit', async (event) => {
  event.preventDefault();

  const data = new FormData(form);
  const file = data.get('avatar');   // объект File

  // Если файл не выбран, придёт пустой File: name '' и size 0
  if (file.size === 0) return;

  await fetch('/api/profile', {
    method: 'POST',
    body: data, // Content-Type не ставим
  });
});
```

Файлы в JSON не проходят: `JSON.stringify` превращает `File` в `{}`, содержимое теряется.

## Blob и File

📖 [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob) · [File](https://developer.mozilla.org/en-US/docs/Web/API/File)

`Blob` — неизменяемый кусок бинарных данных с `size` и `type`. Методы: `text()`, `arrayBuffer()`, `slice()`. `File` это `Blob` плюс `name` и `lastModified`. `File` наследует `Blob`: всё, что умеет `Blob`, умеет и `File`.

```js
const blob = new Blob(['привет'], { type: 'text/plain' });
console.log(blob.size, blob.type);        // 12 'text/plain' (кириллица в UTF-8 по 2 байта)

const file = new File(['привет'], 'a.txt', { type: 'text/plain' });
console.log(file.name, file.lastModified);
console.log(file instanceof Blob);        // true

await file.text();                        // 'привет'
await file.arrayBuffer();                 // байты
```

Аргументы: `new Blob(parts, options)`. `parts` — массив частей (строки, другие `Blob`, `ArrayBuffer`), они склеиваются в одно содержимое. Строку надо оборачивать в массив. `options.type` — MIME-тип, по умолчанию пустая строка. У `File` между ними идёт имя: `new File(parts, name, options)`, в `options` ещё можно задать `lastModified`.

📖 [URL.createObjectURL()](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static)

Превью картинки без загрузки на сервер:

```js
const url = URL.createObjectURL(file);
img.src = url;
// когда ссылка больше не нужна:
URL.revokeObjectURL(url);
```

Ответ `fetch` тоже можно получить как `Blob`: `await response.blob()`.

## Свой файл вручную
Если формы нет или файл создаётся в коде, добавляй его через `append`.

```js
const data = new FormData();
data.append('username', 'ruslan');                                   // строка
if (input.files[0]) data.append('avatar', input.files[0]);           // File из input
data.append('note', new File(['привет'], 'note.txt', { type: 'text/plain' }));

const meta = new Blob([JSON.stringify({ a: 1 })], { type: 'application/json' });
data.append('meta', meta, 'meta.json');                              // Blob с именем

const png = await new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
data.append('snapshot', png, 'snapshot.png');                        // Blob из canvas
```

- Третий аргумент `append` (имя файла) работает только для `Blob` и `File`. Без него у `Blob` будет имя `blob`.
- `Blob` внутри `FormData` превращается в `File`.
- Обычный объект превратится в строку `'[object Object]'`: его сначала переводят в `JSON.stringify` или в `Blob`.
- Несколько файлов под одним именем: несколько `append` и чтение через `getAll`.

## Что уходит по сети

📖 [RFC 7578: multipart/form-data](https://datatracker.ietf.org/doc/html/rfc7578)

Когда в `fetch` передаёшь `body: data`, браузер записывает тело в формате `multipart/form-data`. Это то же тело запроса, меняется только формат записи. Каждое поле идёт отдельной частью, файл как есть, в байтах.

```text
POST /api/profile
Content-Type: multipart/form-data; boundary=XyZ

--XyZ
Content-Disposition: form-data; name="username"

ruslan
--XyZ
Content-Disposition: form-data; name="avatar"; filename="cat.png"
Content-Type: image/png

(байты файла)
--XyZ--
```

`XyZ` — разделитель частей. Его выбирает сам браузер и пишет в заголовок. Поэтому `Content-Type` руками не задают: если поставить `multipart/form-data` вручную, разделитель потеряется и сервер не разберёт тело.

## base64

📖 [Base64](https://developer.mozilla.org/en-US/docs/Glossary/Base64)

`base64` — способ записать любые байты обычными текстовыми символами (буквы, цифры, `+`, `/`). Каждые 3 байта превращаются в 4 символа, поэтому размер растёт примерно на треть. Пример: `btoa('hi')` даёт `'aGk='`. Нужен там, где можно передать только текст, например файл внутри JSON.

## React Native

📖 [Networking](https://reactnative.dev/docs/network)

В RN файла `File` из пикера нет. В `FormData` кладут обычный объект с тремя полями, а файл по `uri` читает нативный слой.

`uri` — строка с адресом файла на телефоне, например `file:///data/user/0/com.myapp/cache/ImagePicker/abc123.jpg`. Пикер копирует выбранное фото в кеш приложения, и `uri` указывает на эту копию. Содержимого в ней нет: файл читает нативный слой RN в момент отправки, поэтому в память JS он не попадает.

- Пикеры отдают `uri` всегда, а `base64` только по запросу: `base64: true` в `expo-image-picker`, `includeBase64: true` в `react-native-image-picker`.
- Для загрузки через `FormData` base64 не нужен: файл вырастет примерно на треть.
- На Android видео из галереи может прийти как `content://...`, а на вебе `uri` это `blob:http://...`.

```jsx
// photo приходит из пикера, например expo-image-picker: { uri, fileName, mimeType }
async function send(photo) {
  const data = new FormData();
  data.append('username', 'ruslan');
  data.append('avatar', {
    uri: photo.uri,                       // file:///...
    name: photo.fileName ?? 'avatar.jpg',
    type: photo.mimeType ?? 'image/jpeg',
  });

  await fetch('https://example.com/api/upload', {
    method: 'POST',
    body: data, // Content-Type снова не ставим
  });
}
```

TypeScript на такой `append` ругается, поэтому объект обычно приводят через `as unknown as Blob`.

## Next.js

📖 [Forms](https://nextjs.org/docs/app/guides/forms)

В Server Actions функция из `action` формы получает `FormData`.

```tsx
export default function Page() {
  async function save(formData: FormData) {
    'use server';
    const name = formData.get('username');
    const file = formData.get('avatar') as File;
    console.log(name, file.name, file.size);
  }

  return (
    <form action={save}>
      <input name="username" />
      <input name="avatar" type="file" />
      <button type="submit">Сохранить</button>
    </form>
  );
}
```

## Частые ошибки понимания
- **«Для файла надо поставить `Content-Type: multipart/form-data`».** Тогда пропадёт `boundary` и сервер не разберёт тело. Заголовок ставит браузер.
- **«`new FormData()` сам соберёт поля со страницы».** Без формы в аргументе он пустой.
- **«`multipart/form-data` — отдельное место для файлов».** Это формат записи того же тела запроса.
- **«Файл можно положить в JSON».** `JSON.stringify(file)` даёт `{}`. Только через base64, и он вырастет на треть.
- **«В RN `append` принимает `File`».** Там кладут `{ uri, name, type }`, файл читает нативный слой.

### Самопроверка
- Чем `append` отличается от `set`?
- Почему `Content-Type` для `FormData` не задают руками?
- Как отличить «файл не выбран» в `FormData` из формы?
- Что кладут в `FormData` в React Native вместо `File`?

## Связи
- [[Формы в HTML]] — откуда берутся поля: `name`, `form.elements`, перехват `submit`.
- [[HTTP-заголовки]] — `Content-Type: multipart/form-data; boundary=…` с параметром `boundary`, который пишет браузер.
- [[Server Actions]] — действие из `<form action>` получает `FormData` на сервере.
- [[Методы Object]] — `Object.fromEntries(data)` превращает `FormData` в объект для JSON.
