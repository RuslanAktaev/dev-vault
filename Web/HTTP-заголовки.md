---
tags: [web]
related: ["[[Cookies]]", "[[CORS]]", "[[HTTP-кеширование]]", "[[HSTS]]", "[[XSS и CSP]]", "[[HTTPS за прокси]]", "[[FormData, File и Blob]]"]
---
# HTTP-заголовки

📖 [MDN: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers) · [RFC 9110: Fields](https://datatracker.ietf.org/doc/html/rfc9110#section-5)

**Определение.** Заголовки — это метаданные запроса и ответа. Через них клиент и сервер договариваются о формате и сжатии тела, передают авторизацию и куки, делают редиректы и включают политики безопасности.

## Устройство: имя, значение, директива

📖 [RFC 9110: Field names](https://datatracker.ietf.org/doc/html/rfc9110#section-5.1) · [Field values](https://datatracker.ietf.org/doc/html/rfc9110#section-5.5) · [Parameters](https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.6)

Заголовок — это пара «имя: значение». В `Content-Type: application/json` имя `Content-Type`, значение `application/json`.

Значение может быть:
- словом, числом или датой;
- списком через запятую: `Accept-Encoding: gzip, br`;
- токеном с параметрами после `;`: `text/html; charset=utf-8`;
- набором директив.

**Директива** — отдельная инструкция внутри значения. В `Cache-Control: public, max-age=3600, must-revalidate` один заголовок и три директивы, каждая задаёт кешу своё правило.
- Директивы бывают флагами (`no-store`, `public`, `immutable`) и с аргументом (`max-age=3600`).
- Так же устроены `Content-Security-Policy` (`script-src 'self'`) и `Strict-Transport-Security`.
- Директива — часть значения, а не отдельный заголовок. У заголовков вроде `Content-Type` то же самое обычно называют «параметром». Единого строгого термина нет.

## Заголовки, которые встречаются постоянно

📖 [MDN: HTTP headers by category](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers#authentication)

| Заголовок | Зачем |
|---|---|
| `Content-Type` | Что лежит в теле. От него зависит, как тело распарсят и пойдёт ли CORS-preflight |
| `Authorization` | `Bearer <token>`, Basic |
| `Accept`, `Accept-Encoding` | Что клиент умеет принять: формат, сжатие (gzip, br) |
| `Location` | Куда редиректить |
| `Set-Cookie` / `Cookie` | Сервер ставит куку / браузер её возвращает |
| `Origin` | С какого origin пришёл кросс-доменный запрос |
| `X-Forwarded-For` / `-Proto` / `-Host` | Какими были IP клиента, схема и хост до прокси. Доверять можно только значениям, которые поставил свой прокси |

## Частые ошибки понимания
- **Директива и заголовок — разные вещи.** `max-age=3600` — директива внутри `Cache-Control`, а не отдельный заголовок.
- **Доверять `X-Forwarded-*` от кого угодно.** Клиент может прислать их сам. Учитывать их можно только за своим прокси и только если в приложении настроено доверие к нему. Ошибка в этой настройке даёт, например, бесконечные редиректы на HTTPS.
- **Склеивать несколько `Set-Cookie` через запятую.** Нельзя: запятая встречается внутри `Expires`. Подробности в [[Cookies]].

## Связи
- [[Cookies]] — `Set-Cookie` и `Cookie`: формат, атрибуты, почему каждая кука ставится отдельным заголовком.
- [[CORS]] — `Origin` и семейство `Access-Control-*`. От `Content-Type` и `Authorization` зависит, пойдёт ли preflight.
- [[HTTP-кеширование]] — `Cache-Control`, `ETag`, `Vary` — главные заголовки кеширования, `Cache-Control` устроен как набор директив.
- [[HSTS]] — `Strict-Transport-Security`: только HTTPS, preload.
- [[XSS и CSP]] — `Content-Security-Policy` и остальные security-заголовки (`nosniff`, `Referrer-Policy`, `Permissions-Policy`).
- [[HTTPS за прокси]] — `X-Forwarded-*` подробно: TLS termination, что ломается, `trust proxy`, разбор `X-Forwarded-For`.
- [[FormData, File и Blob]] — `Content-Type: multipart/form-data; boundary=…`: параметр пишет браузер, поэтому заголовок руками не ставят.
