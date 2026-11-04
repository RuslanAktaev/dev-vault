---
tags: [web]
related: ["[[HTTP-заголовки]]", "[[Сессии и JWT]]", "[[CORS]]", "[[Идемпотентность и чистые функции]]", "[[Отладка веб-запросов]]", "[[HSTS]]", "[[CSRF]]", "[[XSS и CSP]]", "[[HTTPS за прокси]]"]
---
# Cookies

📖 [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) · [RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265)

**Определение.** Кука — запись в браузере. Сервер ставит её заголовком `Set-Cookie`, а браузер **сам** прикладывает её к каждому подходящему запросу. Поэтому куки называют «автоматическими credentials»: на этом держатся и удобство сессий, и CSRF.

## Атрибуты

📖 [Set-Cookie: attributes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#attributes) · [Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#security)

| Атрибут | Что делает |
|---|---|
| `HttpOnly` | JS не может прочитать куку, и XSS не украдёт сессию. Для кук с идентификатором сессии обязателен |
| `Secure` | Кука уходит только по HTTPS |
| `SameSite=Lax` | Дефолт. Кука уходит при переходе на сайт по ссылке (GET) и при любых запросах внутри своего site. Не уходит, если запрос инициирует чужая страница: её fetch/XHR, картинки, iframe, POST-формы |
| `SameSite=Strict` | С чужого сайта не уходит никогда, даже при переходе по ссылке |
| `SameSite=None` | Уходит всегда. Требует `Secure`. Нужна встраиваемым виджетам |
| `Domain` | `Domain=example.com` отправляет куку и на все поддомены, то есть расширяет поверхность атаки |
| `Path`, `Max-Age`, `Expires` | Область действия и срок жизни |
| Префиксы `__Host-`, `__Secure-` | Браузер принудительно проверяет `Secure`, `Path=/` и отсутствие `Domain` |

## Origin и site — разные вещи

📖 [MDN Glossary: Origin](https://developer.mozilla.org/en-US/docs/Glossary/Origin) · [Site](https://developer.mozilla.org/en-US/docs/Glossary/Site)

- **Origin** = схема + хост + порт: `https://app.example.com:443`.
- **Site** = регистрируемый домен: публичный суффикс плюс одна метка (eTLD+1), например `example.com`.

`app.example.com` и `api.example.com` — один site, но разные origin. Поэтому кука между ними ходит свободно (SameSite не мешает), а CORS всё равно нужен.

## SameSite: уйдёт ли кука

📖 [Controlling third-party cookies with SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#controlling_third-party_cookies_with_samesite) · [RFC 6265bis: SameSite](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis#name-the-samesite-attribute-2)

«Кросс-сайт» — это запрос со страницы одного site на другой. Сравнивается **site** страницы-инициатора и site адреса запроса, а не origin.

| Запрос | `Lax` | `Strict` | `None` |
|---|---|---|---|
| Страница `app.example.com`, `fetch` на `api.example.com` (тот же site) | уходит | уходит | уходит |
| Страница `evil.com`, `fetch` на `bank.com` | нет | нет | уходит |
| Страница `evil.com`, `<img>` или `<iframe>` с `bank.com` | нет | нет | уходит |
| Страница `evil.com`, форма POST на `bank.com` | нет | нет | уходит |
| Клик по ссылке с `evil.com` на `bank.com` (GET) | уходит | нет | уходит |
| Ввод адреса или закладка | уходит | уходит | уходит |

Почему `Lax` пропускает переход по ссылке: иначе пользователь после каждого клика по ссылке на банк оказывался бы разлогинен. К тому же переход — это GET, а GET ничего менять не должен.

### Что именно пропускает Lax
`Lax` прикладывает куку к кросс-сайт запросу, только если выполнены **оба** условия:
- это **навигация верхнего уровня**, то есть пользователь уходит на другую страницу;
- метод **безопасный** (GET).

| Что делает чужая страница | Кука при `Lax` |
|---|---|
| Клик по ссылке (GET) | уходит |
| Форма с `method="GET"` | уходит |
| Форма с `method="POST"` | не уходит |
| `fetch`, XHR | не уходит |
| `<img>`, `<iframe>`, `<script>` | не уходит |

- У ввода адреса или закладки нет страницы-инициатора. Такой запрос не кросс-сайт, и кука уходит при любом `SameSite`.
- «Не уходит» значит только одно: браузер не приложил куку к запросу. Запрос доходит до сервера без неё, кука остаётся в хранилище, ошибки нет. Причину подсвечивает DevTools.
- Без `SameSite` Chromium-браузеры считают куку `Lax`, а другие браузеры ведут себя по-разному. Поэтому значение лучше указывать явно.
- **`Strict` и серверный рендеринг.** Пользователь пришёл по ссылке с чужого сайта, и первый запрос уходит без куки. У приложения с SSR (Next.js, Laravel, Phoenix) он увидит страницу анонима. У SPA с публичной оболочкой этой проблемы нет: оболочке кука не нужна, а следующие `fetch` идут уже с собственной страницы, и кука к ним прикладывается.

## Какие куки браузер приложит к запросу

📖 [Define where cookies are sent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#define_where_cookies_are_sent) · [RFC 6265: The Cookie header](https://datatracker.ietf.org/doc/html/rfc6265#section-5.4)

Браузер проверяет все условия. Если не выполнено хотя бы одно, куки в запросе не будет, и ошибки тоже не будет.

| Условие | Что проверяется |
|---|---|
| `Domain` | Подходит ли хост запроса |
| `Path` | Начинается ли путь запроса с `Path` куки |
| `Secure` | Идёт ли запрос по HTTPS |
| `SameSite` | Не кросс-сайт ли запрос (таблицы выше) |
| `credentials` | Для запроса на другой origin нужны `credentials: 'include'` во `fetch` и CORS с credentials |

## Domain и Path

📖 [Define where cookies are sent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#define_where_cookies_are_sent) · [RFC 6265: Domain matching](https://datatracker.ietf.org/doc/html/rfc6265#section-5.1.3) · [Path matching](https://datatracker.ietf.org/doc/html/rfc6265#section-5.1.4)

**Domain.** Указать можно только хост, который ставит куку, или его родительский домен. Сервер на `app.example.com` может поставить `app.example.com` или `example.com`. Соседний `api.example.com`, чужой домен или публичный суффикс (`com`, `co.uk`) браузер отклонит, и кука не появится.

| Как поставлена кука | Куда уйдёт |
|---|---|
| Без `Domain` (host-only) | Только на хост, который её поставил |
| `Domain=example.com` | На `example.com` и все поддомены |
| `Domain=app.example.com` | На `app.example.com` и его поддомены |

Ведущая точка в `Domain=.example.com` игнорируется.

**Path** ограничивает куку путём внутри хоста: `Path=/auth/refresh` уходит только на запросы, путь которых начинается с `/auth/refresh`. Это удобство, а не защита: страницы одного origin видят куки друг друга через `document.cookie`, граница безопасности — origin. Без `Path` браузер берёт путь по умолчанию из адреса, где куку поставили, поэтому `Path=/` лучше указывать явно.

## Префиксы `__Host-` и `__Secure-`

📖 [Cookie prefixes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies#cookie_prefixes)

Это правила, которые браузер проверяет при **записи** куки. Если условие не выполнено, `Set-Cookie` молча отклоняется.
- `__Host-`: есть `Secure`, `Path=/`, нет `Domain`, и `Set-Cookie` пришёл по HTTPS. Кука привязана к точному хосту, и поддомен её не подменит.
- `__Secure-`: достаточно `Secure` и HTTPS.
- Префикс и срок жизни не зависят друг от друга. `__Host-sid` без `Max-Age` живёт до закрытия браузера, но защиту префикса сохраняет.

## Формат Set-Cookie и Cookie

📖 [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) · [MDN: Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cookie) · [RFC 6265: Set-Cookie syntax](https://datatracker.ietf.org/doc/html/rfc6265#section-4.1)

Сначала пара `имя=значение`, дальше атрибуты через `;`:

```http
Set-Cookie: sid=abc123; Path=/; Max-Age=3600; Secure; HttpOnly; SameSite=Lax
```

- Единственная обязательная часть — `sid=abc123`, то есть имя и значение.
- Остальное — атрибуты: флаги (`Secure`, `HttpOnly`) и атрибуты со значением (`Max-Age=3600`, `SameSite=Lax`, `Path=/`, `Domain=example.com`).
- Порядок атрибутов и регистр их имён не важны.

**Несколько кук** ставятся несколькими заголовками `Set-Cookie` в одном ответе. Через запятую их не склеивают, потому что запятая встречается внутри `Expires`.

```http
Set-Cookie: __Host-sid=abc123; Path=/; Max-Age=86400; Secure; HttpOnly; SameSite=Lax
Set-Cookie: theme=dark; Path=/; Max-Age=31536000; SameSite=Lax
```

Первая кука — идентификатор сессии под префиксом `__Host-`. Вторая — настройка интерфейса без `HttpOnly`, чтобы её мог читать JS.

**Что браузер отправляет обратно.** Заголовок `Cookie` содержит только пары `имя=значение` всех подходящих кук, одной строкой через `; `. Атрибутов в нём нет, поэтому сервер не видит ни срок жизни, ни `SameSite` пришедшей куки.

```http
Cookie: __Host-sid=abc123; theme=dark
```

**Срок жизни.**
- `Max-Age=3600` — секунды с момента получения.
- `Expires=Wed, 21 Oct 2026 07:28:00 GMT` — абсолютная дата в HTTP-формате.
- Если заданы оба, приоритет у `Max-Age`. Если ни одного, кука сессионная и живёт до закрытия браузера.

**Удаление.** Нужно отдать ту же куку с `Max-Age=0` (или `Expires` в прошлом) и **теми же** `Domain` и `Path`. Если они не совпадут, браузер сочтёт это другой кукой, и старая останется.

```http
Set-Cookie: sid=; Path=/; Max-Age=0
```

**Значение** не должно содержать пробелов, запятых, точек с запятой и кавычек. Если они есть в данных, значение кодируют (`encodeURIComponent`, base64).

**Из кода:**

```js
// Express: maxAge здесь в миллисекундах
res.cookie('sid', id, { httpOnly: true, secure: true, sameSite: 'lax', path: '/', maxAge: 3600 * 1000 });

// браузер: одна строка ставит одну куку; HttpOnly из JS поставить нельзя
document.cookie = 'theme=dark; Max-Age=31536000; Path=/; SameSite=Lax';
```

Куку с `HttpOnly` нельзя прочитать через `document.cookie`. Заголовок `Set-Cookie` из ответа `fetch` JS тоже не видит: он скрыт от скриптов.

**Лимит** — около 4 КБ на куку. Кука уходит с каждым подходящим запросом, поэтому большие данные в ней не хранят.

## Кука и сессия — разные вещи

📖 [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

Что лежит в куке, решает приложение: идентификатор сессии (`sid`), язык и тема, согласие на cookies, id посетителя для аналитики, корзина гостя, CSRF-токен. К сессии входа относится только первое.

Слово «сессионная» про куку означает только «без срока»: такая кука без `Expires` и `Max-Age` живёт до закрытия браузера. Постоянная кука (с `Max-Age` или `Expires`) переживает перезапуск браузера. С серверной сессией это не связано, понятия независимы:
- кука с идентификатором сессии может быть как без срока, так и со сроком («запомнить меня»). Защищают её `HttpOnly`, `Secure`, `SameSite`, лучше ещё и `__Host-`;
- кука без срока может хранить что угодно, не обязательно сессию.

Кука и серверная сессия живут независимо друг от друга:
- кука жива, а запись на сервере истекла: сервер не знает такой `sid` и просит войти заново;
- запись на сервере жива, а куки нет: для сервера пользователь аноним.

«Запомнить меня» — это постоянная кука на недели плюс продление сессии на сервере.

## Где применяется
Сессии входа, CSRF-токены, настройки интерфейса, аналитика. Любая аутентификация через куку: серверная сессия, BFF после OAuth/OIDC.

## Почему кука не отправляется
- Во фронтовом `fetch` забыли `credentials: 'include'`.
- `SameSite` блокирует кросс-сайт запрос.
- `Secure`-кука на `http://`. На `localhost` Chrome это допускает, другие браузеры нет.
- Не совпали `Domain` или `Path`.
- Браузер режет сторонние (third-party) куки.

Где смотреть: DevTools → Application → Cookies. Во вкладке Network у `Set-Cookie` браузер показывает причину, по которой отклонил куку.

## Частые ошибки понимания
- **«Кука не ушла — значит ошибка».** Нет: браузер молча не приложил её, а запрос прошёл без куки.
- **Путать site и origin.** SameSite сравнивает site, CORS и `document.cookie` работают по origin.
- **`Path` как защита.** Нет, это только фильтр. Граница безопасности — origin.
- **Удалить куку, не указав прежние `Domain`/`Path`.** Браузер создаст новую куку, а старая останется.
- **«Сессионная кука = кука с сессией».** «Сессионная» значит только «без срока жизни».
- **`SameSite=None` без `Secure`.** Браузер такую куку не примет.

## Связи
- [[HTTP-заголовки]] — `Set-Cookie` и `Cookie` — обычные заголовки, и правила их значений общие.
- [[Сессии и JWT]] — кука служит транспортом для session id. Где хранить токены: HttpOnly-кука против `localStorage`.
- [[CORS]] — кука на другой origin уходит только с `credentials: 'include'` и `Allow-Credentials: true`. Origin против site.
- [[Идемпотентность и чистые функции]] — `Lax` пропускает переход по ссылке именно потому, что GET по контракту safe.
- [[Отладка веб-запросов]] — симптом «кука не ставится или не уходит».
- [[HSTS]] — `Secure` и HSTS вместе защищают куку сессии от перехвата по http.
- [[CSRF]] — `SameSite` — главный барьер против CSRF. `Domain` отвечает «куда», `SameSite` — «от чьего имени».
- [[XSS и CSP]] — `HttpOnly` закрывает кражу куки, но не использование сессии скриптом.
- [[HTTPS за прокси]] — фреймворк не ставит `Secure`-куку, если за прокси считает соединение http.
