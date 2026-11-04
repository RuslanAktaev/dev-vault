---
tags: [web]
related: ["[[Cookies]]", "[[CORS]]", "[[XSS и CSP]]", "[[Идемпотентность и чистые функции]]", "[[Сессии и JWT]]", "[[OAuth 2.0]]"]
---
# CSRF

📖 [MDN: CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF) · [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

**Определение.** CSRF (Cross-Site Request Forgery) — подделка запроса от имени залогиненного пользователя. Чужая страница заставляет браузер отправить запрос на твой сайт, браузер сам прикладывает куку, и сервер считает запрос настоящим.

CSRF возможен только там, где аутентификация едет в автоматически отправляемых credentials: куки, Basic. Токен в `Authorization`, который код добавляет вручную, от CSRF не страдает. Сегодня главный барьер — `SameSite` на куке сессии.

## Как выглядит атака

📖 [MDN: CSRF overview](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF#overview)

Ты залогинен на `bank.com` и открываешь `evil.com`. Скрытая форма там отправляет `POST bank.com/transfer`. Браузер прикладывает твою куку, банк выполняет перевод.

**Что получает атакующий.** Не куку и не session id: куки `bank.com` лежат в браузере, и `evil.com` их не читает. Ему нужно только, чтобы браузер отправил запрос, а куку тот приложит сам. Цель — действие от твоего имени: перевод, смена email или пароля, удаление. Ответ банка скрипт `evil.com` не прочитает (same-origin policy). **CSRF — про действия, а не про кражу данных.**

## Почему не спасает `Domain`
`Domain` и `Path` отвечают на вопрос «куда слать куку»: куки `bank.com` уходят только на `bank.com`. Но атакующему и не нужно получать куку, он отправляет запрос на настоящий `bank.com`. Запрос со своей страницы и с чужой приходят с одинаково валидной кукой. `SameSite` добавляет недостающее: **с какой страницы** ушёл запрос. `Domain` — «куда», `SameSite` — «от чьего имени».

## Где `Lax` не помогает

📖 [Defense in depth: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF#defense_in_depth_samesite_cookies)

`Lax` (дефолт) прикладывает куку, когда пользователь сам переходит по ссылке или отправляет GET-форму. Это сделано нарочно, иначе каждый переход на банк из письма или поиска разлогинивал бы. Подробная таблица в [[Cookies]].

Отсюда дыра: если на сервере есть действие по GET (`GET /delete?id=5`, `GET /logout`, `GET /transfer?...`), атакующему достаточно обычной ссылки на `evil.com`. Клик — переход по ссылке — `Lax` пропускает куку — действие выполнено.

Защита держится на двух правилах вместе:
- `SameSite` закрывает чужие POST и фоновые запросы;
- «GET ничего не меняет» закрывает то, что `Lax` пропускает намеренно.

## Защита слоями

📖 [Defenses against CSRF](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF#defenses_against_csrf) · [Fetch metadata](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF#fetch_metadata)

1. `SameSite=Lax` или `Strict` на куке сессии (по умолчанию уже работает).
2. CSRF-токен для изменяющих запросов.
3. Проверка `Origin` и `Sec-Fetch-Site` на сервере.
4. Состояние не меняется через GET.
5. Кастомный заголовок или JSON content-type: такой кросс-origin запрос требует preflight, и без разрешения CORS браузер его не отправит.

## CSRF-токен

📖 [MDN: CSRF tokens](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF#csrf_tokens) · [OWASP: Synchronizer token pattern](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#synchronizer-token-pattern)

Случайная строка, которую сервер выдаёт только твоей странице. Куку браузер прикладывает сам, а токен нужно добавить явно, и чужой странице взять его неоткуда.
1. Ты открываешь `bank.com/transfer`. Сервер генерирует токен, сохраняет в твоей сессии и вставляет в ответ: скрытым полем `<input type="hidden" name="csrf" value="a8f3...">` или в `<meta>` для JS.
2. При отправке токен уходит в теле формы или, для `fetch`, в заголовке вроде `X-CSRF-Token`. Кука сессии уходит отдельно, автоматически.
3. Сервер сравнивает токен из запроса с токеном в сессии. Не совпал — 403.

Атакующий соберёт форму, но токена в ней не будет: страницу `bank.com` он прочитать не может, угадать случайную строку тоже. В Laravel это делает middleware и директива `@csrf` в форме.

## Частые ошибки понимания
- **«CORS защищает от CSRF».** Нет. CORS не даёт прочитать ответ, а запрос уходит и побочный эффект происходит.
- **«Атакующий крадёт куку».** Не крадёт и не должен: её приложит браузер.
- **«`HttpOnly` спасает от CSRF».** `HttpOnly` закрывает чтение куки скриптом, а при CSRF куку никто не читает.
- **«С `Lax` можно не думать».** GET-действия остаются открытыми.
- **«API на Bearer-токене тоже уязвим».** Нет, если токен в заголовке добавляет код, а не браузер.

## Связи
- [[Cookies]] — `SameSite`: что именно пропускает `Lax`, origin против site.
- [[CORS]] — preflight как побочная защита. CORS не заменяет защиту от CSRF.
- [[XSS и CSP]] — XSS обходит защиту от CSRF: скрипт на твоём origin прочитает токен и отправит запрос сам.
- [[Идемпотентность и чистые функции]] — правило «GET безопасен» закрывает то, что `Lax` пропускает намеренно.
- [[Сессии и JWT]] — CSRF-токен хранится в серверной сессии. HttpOnly-кука против `localStorage`.
- [[OAuth 2.0]] — `state` защищает редирект OAuth от CSRF.
