---
tags: [web]
related: ["[[HTTPS и TLS]]", "[[Cookies]]", "[[HTTP-заголовки]]", "[[XSS и CSP]]", "[[HTTPS за прокси]]"]
---
# HSTS

📖 [MDN: Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security) · [RFC 6797](https://datatracker.ietf.org/doc/html/rfc6797)

**Определение.** HSTS (HTTP Strict Transport Security) — заголовок ответа, после которого браузер ходит на домен только по HTTPS.

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

## Какую проблему решает

📖 [RFC 6797: Threat model](https://datatracker.ietf.org/doc/html/rfc6797#section-2.3)

Пользователь набирает `example.com` без схемы или идёт по старой ссылке `http://`. Первый запрос уходит открытым текстом. Атакующий в той же сети перехватывает его и не даёт перейти на HTTPS (SSL stripping). Если у куки нет `Secure`, она уйдёт в этом же запросе.

## Как работает

📖 [MDN: Directives](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security#directives) · [RFC 6797: Header syntax](https://datatracker.ietf.org/doc/html/rfc6797#section-6.1)

- Заголовок приходит в ответе по HTTPS.
- Браузер запоминает домен на `max-age` секунд и дальше сам меняет `http://` на `https://` ещё до отправки запроса.
- Предупреждение о невалидном сертификате на таком домене обойти нельзя.

**Первый визит остаётся уязвимым** (trust on first use): пока не пришёл первый ответ с заголовком, браузер о домене ничего не знает. Это закрывает **preload**: домен вносят в список, зашитый в браузер, через hstspreload.org. Требования: `max-age` не меньше года, `includeSubDomains` и HTTPS на всех поддоменах.

## Что важно понимать

📖 [Preloading](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security#preloading_strict_transport_security) · [hstspreload.org](https://hstspreload.org/)

- Правило хранится в браузере и привязано к домену, а не к сессии или вкладке. Оно переживает перезапуск, а `max-age` обновляется с каждым ответом. В инкогнито стирается при закрытии окна.
- Действует на любой запрос к хосту: навигацию, `fetch`, XHR, подресурсы. Поддомены — только с `includeSubDomains`. На IP-адреса не работает.
- Защищает прежде всего переход пользователя на сайт (набранный адрес, закладка, старая ссылка). В коде и так пишут `https://` или относительные URL, а `http://` с HTTPS-страницы блокирует mixed content.
- Для куки с идентификатором сессии нужны оба: `Secure` и HSTS.
- Начинай с маленького `max-age` и увеличивай. `preload` и `includeSubDomains` откатываются очень трудно.

## Частые ошибки понимания
- **«Редирект с http на https достаточно».** Первый запрос до редиректа всё равно уходит открытым, его и перехватывают.
- **«HSTS защищает с первого визита».** Только с preload.
- **«`Secure` на куке заменяет HSTS».** `Secure` не даёт куке уйти по http, но не мешает подменить страницу на первом шаге. Нужны оба.

## Связи
- [[HTTPS и TLS]] — HSTS не добавляет защиты соединению, а не даёт его обойти.
- [[Cookies]] — `Secure` и HSTS вместе защищают куку сессии.
- [[HTTP-заголовки]] — `Strict-Transport-Security` устроен как набор директив.
- [[XSS и CSP]] — `Strict-Transport-Security` — один из security-заголовков рядом с CSP.
- [[HTTPS за прокси]] — не путать: HSTS работает в браузере, а приложение за прокси всё равно не знает про https.
