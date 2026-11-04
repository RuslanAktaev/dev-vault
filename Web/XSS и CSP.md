---
tags: [web]
related: ["[[CSRF]]", "[[Cookies]]", "[[Сессии и JWT]]", "[[HTTP-заголовки]]", "[[PKCE]]", "[[HSTS]]", "[[HTTPS за прокси]]"]
---
# XSS и CSP

📖 [MDN: XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) · [MDN: CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)

**Определение.** XSS (Cross-Site Scripting) — выполнение чужого скрипта на твоём origin. CSP (Content Security Policy) — заголовок ответа, в котором сервер говорит браузеру, откуда странице можно загружать и выполнять скрипты, стили и картинки и куда отправлять запросы. Всё, что политика не разрешила, браузер блокирует.

## Почему XSS — самое опасное

📖 [Anatomy of an XSS attack](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS#anatomy_of_an_xss_attack) · [OWASP: XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

Скрипт на твоём origin обходит почти все остальные защиты: читает страницу и CSRF-токен, шлёт запросы от имени пользователя, читает токены из `localStorage`. Поэтому экранирование вывода и CSP приоритетнее остального. `HttpOnly` не даёт украсть куку, но скрипт может пользоваться сессией прямо со страницы.

## Как CSP защищает

📖 [XSS and resource loading](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP#xss_and_resource_loading) · [Content-Security-Policy directives](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy#directives)

Атакующий сумел вставить `<script>украсть()</script>`. Без CSP браузер его выполнит. С `script-src 'self'` откажется: инлайн-скрипты запрещены, внешние — только со своего домена.

Экранирование не даёт вставить код, CSP не даёт выполнить вставленное. Это два слоя, а не замена друг другу.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
```

| Директива | Что ограничивает |
|---|---|
| `default-src` | Значение по умолчанию для остальных |
| `script-src` | Откуда выполнять скрипты |
| `style-src`, `img-src` | Стили и картинки |
| `connect-src` | Куда слать `fetch`, XHR и WebSocket. Мешает утечке данных |
| `frame-ancestors` | Кто может встраивать страницу в iframe (защита от clickjacking) |
| `object-src`, `base-uri`, `form-action` | Плагины, тег `<base>`, адреса отправки форм |

## Свои инлайн-скрипты: nonce

📖 [Nonces](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP#nonces) · [Strict CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP#strict_csp) · [Next.js: CSP](https://nextjs.org/docs/app/guides/content-security-policy)

`'unsafe-inline'` не используют: он убирает основную защиту. Вместо него сервер на **каждый ответ** генерирует случайное значение (nonce) и кладёт его и в заголовок, и в свои теги:

```html
<!-- Content-Security-Policy: script-src 'nonce-r4nd0m' -->
<script nonce="r4nd0m">init()</script>
```

Скрипт атакующего значения не знает и не выполнится. Альтернатива — хеш конкретного скрипта в политике. В Next.js политику с nonce обычно ставят в middleware (proxy).

## Как внедрять

📖 [Content-Security-Policy-Report-Only](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy-Report-Only) · [Testing your policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP#testing_your_policy)

Сначала `Content-Security-Policy-Report-Only`: он ничего не блокирует, а присылает отчёты о нарушениях. Когда отчёты чистые, меняют на боевой `Content-Security-Policy`.

## Ограничения

📖 [OWASP: CSP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)

- CSP — второй слой, экранирование вывода он не заменяет.
- `'unsafe-inline'` и `'unsafe-eval'` сводят защиту к нулю.
- Длинный список разрешённых доменов ненадёжен: на разрешённом CDN или JSONP-эндпоинте может найтись способ выполнить свой код. JSONP — устаревший способ получать данные через тег `<script>`.

## Остальные security-заголовки

📖 [OWASP: HTTP Security Response Headers](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)

Ставятся один раз в конфиге или middleware, в Node — пакетом `helmet`:
- `Content-Security-Policy` — главная защита от XSS;
- `X-Content-Type-Options: nosniff` — браузер не угадывает тип файла по содержимому, а верит `Content-Type`;
- `frame-ancestors` в CSP (или старый `X-Frame-Options`) — запрет встраивания в iframe;
- `Referrer-Policy` — сколько адреса уходит в `Referer`; `Permissions-Policy` — доступ к камере, геолокации и другим API;
- `Strict-Transport-Security` → [[HSTS]].

## Что от чего защищает

| Механизм | От чего защищает | От чего не защищает |
|---|---|---|
| CORS | Чтение ответа чужим сайтом | CSRF: запрос уходит, побочный эффект происходит |
| `SameSite` | CSRF через куки | XSS |
| `HttpOnly` | Кражу куки через XSS | Использование сессии скриптом |
| CSP | XSS: ограничивает источники скриптов | Логические ошибки авторизации |

## Частые ошибки понимания
- **«Есть CSP — экранировать не нужно».** CSP — второй слой.
- **«`HttpOnly` защищает от XSS».** Только от кражи куки. Запросы от имени пользователя скрипт отправит.
- **«Добавлю `'unsafe-inline'`, чтобы заработало».** Это отключает основную защиту. Нужен nonce или хеш.
- **«Nonce можно сгенерировать один раз».** Он должен быть новым в каждом ответе, иначе атакующий его узнает.

## Связи
- [[CSRF]] — XSS обходит защиту от CSRF: скрипт на твоём origin читает токен сам.
- [[Cookies]] — `HttpOnly` закрывает чтение куки скриптом.
- [[Сессии и JWT]] — токен в `localStorage` украдёт любой XSS.
- [[HTTP-заголовки]] — CSP устроен как набор директив.
- [[PKCE]] — PKCE не спасает от XSS в самом клиенте.
- [[HSTS]] — ещё один security-заголовок.
- [[HTTPS за прокси]] — `upgrade-insecure-requests` маскирует mixed content за прокси, но не чинит причину.
