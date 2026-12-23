# SPEC — dev-vault

_Обновлено: 2026-12-24_

## Назначение

`dev-vault` — Obsidian-vault в git-репозитории (`/Users/ruslanaktaev/dev/dev-vault`). Claude работает с ним через Obsidian CLI с помощью проектного скилла `obsidian` (лежит в репозитории и работает только в этом vault).

## Текущее состояние

### Vault
- Vault зарегистрирован в Obsidian под именем `dev-vault`.
- Назначение контента — справочные конспекты для повторения (spaced review): суть, практика, частые ошибки понимания, без пересказа документации.
- Папки-домены: `Clean Architecture/` (8 заметок, включая `Nx монорепа`), `React/` (22: внутренности — `Virtual DOM`, `Fiber и реконсиляция`, `setState и хуки`, `Transitions`, `Rehydration`; база к собесу — 13 заметок из Claude Docs «React: основы к собеседованию» (таблица прогресса в нём личная, не переносится; Server Components и Server Actions из него влиты в заметки `Next.js/`); в MOC раздел «База к собеседованию»; раздел «Состояние и данные» — `Redux Toolkit`, `Побочные эффекты в Redux Toolkit`, `RTK Query`, `TanStack Query`, из того же конспекта Claude Docs), `React Native/` (15, включая `Expo Router`, `Deep Links`, `Fabric`, `JSI`, `TurboModules и Codegen`, `Hermes`, `Потоки и ворклеты`, `Reanimated`, `Виртуализированные списки`, `Холодный старт`, `Утечки памяти` и `Xcode и adb`; источники — конспекты из Claude Docs «React Native: потоки и ворклеты», «shadow tree и render pipeline» (влит в `Fabric`), «Reanimated», «RN: утечки памяти…», «RN: холодный старт и Turbo Modules» (раздел Turbo Modules влит в `TurboModules и Codegen`), «Xcode и adb: минимум для RN»), `Next.js/` (12: App Router разложен по темам — файловые конвенции, параллельные и перехватывающие маршруты, навигация, монтирование, ошибки, Proxy, метаданные, рендеринг, кеширование, Server Actions; источник — справочник «Next.js App Router: полный справочник» из Claude Docs, сверен с Next.js 16.2.9, эксперименты на 16.4.5 помечены в заметках; в MOC шпаргалка «хочу → делаю»), `JavaScript/` (13, включая `Типы`, `Прототипы`, `Промисы`, `Symbol и итераторы`, `Методы Object` (из Claude Docs «Object: keys, values, entries, fromEntries»), `Модули`, а также `Движки JS и браузера`, `Память и сборка мусора`, `Сборка и транспиляция` (из Claude Docs «Фронтенд: конспект для повторения»; его event loop влит в `Event Loop`, RN — в `Hermes`)), `TypeScript/` (14: 10 заметок по системе типов — сужение, generics, keyof/typeof/indexed access, mapped и utility types, as const и satisfies, conditional types и infer, template literal types, структурная типизация и вариантность, any/unknown/never, type и interface; источник — Claude Docs «TypeScript для собеса: типы»; и 4 по модулям — `Модули в TypeScript`, `Declarations`, `declare module и .d.ts`, `Резолвинг пакетов и package.json`; источник — артефакт «Модули в JS и TS», поведение TS проверено автором через tsc 7.0.2; в MOC разделы «Типы», «Модули» и шпаргалка «хочу X — пишу Y»), `Web/` (22: HTTP-заголовки, идемпотентность, Cookies, Сессии и JWT, CORS, OAuth 2.0, PKCE, OIDC, HTTP-кеширование, ETag, CDN, Подписанные ссылки, Redis-кеш, Ключи, подписи и сертификаты, HTTPS и TLS, HTTPS за прокси, HSTS, CSRF, XSS и CSP, отладка, `FormData, File и Blob` (из Claude Docs «Формы, FormData, File и Blob»), `Рендер в браузере` (из «Фронтенд: конспект для повторения»); HTTP и сетевые темы, общие для фронта и бэка; в MOC есть сквозной сценарий логина, список неразобранных тем и открытые вопросы задачами), `HTML и CSS/` (9: блочная модель и display, позиционирование, Flexbox с отличиями RN, Grid, единицы и адаптив, переносы текста, специфичность, семантика, формы в HTML; источник — Claude Docs «HTML и CSS к собеседованию Next.js и RN» и HTML-часть «Формы, FormData, File и Blob»), `Angular/` (12: устройство проекта и SSR, шаблоны, входы/выходы, сигналы, жизненный цикл, проекция контента, директивы, пайпы, стили, DI, RxJS, change detection; источник — Claude Docs «Angular: конспект»), `Algorithms/` (7).
- В каждой папке лежит MOC `<Папка>/<Папка> MOC.md` со списком заметок и описанием.
- Graph view (`.obsidian/graph.json`, только локально, файл в `.gitignore`): цветовые группы по папкам (`path:"<Папка>/"`), стрелки, силы подкручены под кластеры доменов вокруг MOC.
- Настройки: включено автоматическое обновление внутренних ссылок (`.obsidian/app.json` → `"alwaysUpdateLinks": true`). Поэтому rename/move не вызывают блокирующее окно «Обновить ссылки?».

### Конвенции заметок
- Frontmatter: `tags: [<домен>]` (`clean-architecture`, `react`, `react-native`, `nextjs`, `javascript`, `typescript`, `algorithms`, `web`, `html-css`, `angular`; у MOC добавлен `moc`) и `related: ["[[…]]"]`.
- Типы свойств зарегистрированы в `.obsidian/types.json`: `tags` → `tags`, `related` → `multitext`.
- Структура: определение и ключевая идея → где применяется → «Частые ошибки понимания» → «Связи».
- Ссылки на документацию: строка `📖 [Название](url#якорь) · …` сразу под заголовком раздела (H1 — общая страница, `##`/`###` — конкретный раздел доки). Источники: официальные доки библиотек (Expo, React Navigation, RN, React, Next.js, Nx, TS…), для веба и JS — MDN, RFC (datatracker.ietf.org), OIDC Core, OWASP. В «Связях», «Самопроверке» и MOC ссылок нет. `Algorithms/` и `Clean Architecture/` (кроме `Nx монорепа`) без ссылок: официальной доки нет. Все ссылки и якоря проверены curl-ом на 2026-11-03, новые заметки `Next.js/` — на 2026-11-16, `Signing and Credentials` и `Ключи, подписи и сертификаты` — на 2026-11-17, `Промисы` — на 2026-11-20, `Модули` и заметки `TypeScript/` — на 2026-11-27, `Потоки и ворклеты`, `Reanimated`, дополнения `Fabric` и `Transitions` — на 2026-12-02, заметки по типам TS, `Холодный старт`, `Утечки памяти`, `Xcode и adb` и дополнение `TurboModules и Codegen` — на 2026-12-11, база React — на 2026-12-14, Redux Toolkit, RTK Query и TanStack Query — на 2026-12-17, `HTML и CSS/`, `FormData, File и Blob` и `Методы Object` — на 2026-12-19, `Angular/` — на 2026-12-24 (angular.dev — SPA: несуществующий путь тоже отдаёт 200, проверять по `<title>`; старые адреса отдают страницу «Redirecting» с `url=`) (MDN переехал на `Web/CSS/Reference/Properties/…` и `Web/CSS/Guides/…`, в заметках уже конечные адреса; у reactnative.dev якорей в HTML нет) (у tanstack.com якоря в HTML есть, у redux-toolkit.js.org id без кавычек). Репозиторий Hermes переехал в `github.com/meta/hermes`, старые ссылки `facebook/hermes` редиректят.
- В «Связях» только смысловые ссылки, у каждой указано, почему она есть. Связи **двусторонние**: `related` совпадает со ссылками в «Связях», и если A ссылается на B, то B ссылается на A.

### Git
- Ветка `main`. `CLAUDE.md` и `SPEC.md` лежат в `.claude/` (Claude Code подхватывает `.claude/CLAUDE.md`). Конфиг vault (`.obsidian/`) в git. Пустая база `Без названия.base` удалена.
- `.gitignore` исключает `.DS_Store`, `.trash/`, `workspace*.json`, `graph.json`, `.obsidian/cache` и всю папку `.obsidian/plugins/` (код, манифесты и `data.json`, где бывают ключи и токены).
- Сторонние плагины стоят только локально, сейчас это `terminal` 3.27.2. Список включённых плагинов хранится в git (`.obsidian/community-plugins.json`). После клона плагины и их настройки нужно поставить заново.
- Remote `origin` — `git@github.com:RuslanAktaev/dev-vault.git`, `main` запушен и отслеживает `origin/main`. Пушит пользователь сам.

### Скилл `obsidian` (`.claude/skills/obsidian/`)
- Проектный скилл, лежит в git. Раньше был глобальным (`~/.claude/skills/`), теперь там его нет. В `SKILL.md` путь к `obs` указан относительно корня vault.
- `SKILL.md` — когда срабатывает скилл, синтаксис CLI, рецепты и правила работы.
- `scripts/obs` — обёртка над `obsidian`:
  - убирает строки мусора лаунчера из stdout (после обновления установщика до 1.13.7 их уже нет, фильтр оставлен на всякий случай);
  - возвращает exit 1, если в выводе есть `Error:`;
  - прерывает вызов через `OBS_TIMEOUT` (по умолчанию 30 с).
- `commands.txt` — полный вывод `obsidian help`.
- Проверено: create, read, append, property:set, search, tasks, task, outline, rename, move, delete, base:query, daily:path.

### Obsidian
- Vault пока открывается только на этом Mac. Obsidian Sync не настроен, хотя core-плагин `sync` включён.
- Установлен Obsidian 1.13.7, установщик тоже 1.13.7 (`obsidian version` → `1.13.7 (installer 1.13.7)`).
- `~/Downloads/Obsidian-1.13.7.dmg` больше не нужен, его можно удалить.

## Известные особенности CLI
- Любая команда возвращает exit 0, даже при ошибке. Поэтому всегда вызывать через `obs`.
- `obsidian help` без аргументов после обновления до 1.13.7 отрабатывает примерно за 2 с (476 строк).
- `rename` при успехе ничего не печатает. `move` требует, чтобы целевая папка существовала. Если в имени папки есть точка (`Next.js/`), в `to=` нужен полный путь файла, иначе будет `Destination file already exists!`.
- Для `.base` нужен `path=` (`file=` не находит базу).
- Открытое модальное окно в Obsidian молча блокирует файловые операции. Проверка: `obs dev:dom selector=".modal-container" total`.
- `\n` в `content=` превращается в перевод строки.
- `property:set … type=list` со значением через запятую пишет **одну строку**, а не список, и заодно переписывает `tags` в блочный вид. Для `related` проще править frontmatter прямо в файле.
- `append` вставляет перед новым текстом пустую строку.

## Особенности UI (сплиты и терминал)
- В контекстном меню файла Obsidian есть только «Открыть в новой вкладке / в области справа / в новом окне» — варианта «снизу/сверху» нет.
- Панель сверху/снизу делается либо перетаскиванием в зону у верхнего/нижнего края **области содержимого**, либо командами `workspace:split-horizontal` (вниз) и `workspace:split-vertical` (вправо). Дефолтных хоткеев у них нет (`hotkeys.json` пустой).
- Панель плагина `terminal` не принимает drop в области содержимого: при перетаскивании на неё видны только зоны влево/вправо от панели вкладок. Поэтому таскать нужно вкладку терминала на заметку, а не наоборот.
- Новая вкладка открывается в той панели, которая сейчас активна. Если активна панель терминала, открытие заметки (из CLI или кликом) заменит терминал — сессия Claude Code оборвётся.
- Лечится закреплением вкладки терминала (правый клик по вкладке → «Закрепить»): проверено, закреплённая вкладка не переиспользуется, заметка открывается отдельной вкладкой. Запасной вариант — звать `obs open ... newtab`; у CLI `open` есть только `newtab`, `paneType=tab|split|window` документирован лишь у `daily`.

## Открытые задачи
- [ ] Подготовка к собесам: у vault глубокие заметки про внутренности, но мало базы и проверки по памяти (самопроверка в 43 из 107 заметок). Система типов TS и производительность RN (холодный старт, утечки) закрыты. База React перенесена (2026-12-14); не перенесён конспект Claude Docs «Suspense и родственные возможности React», Redux Toolkit (включая thunk, `extraReducers`, listener middleware), RTK Query и TanStack Query перенесены (2026-12-17); Zustand не разобран. Дальше: RN (вёрстка и Flexbox, `StyleSheet`/`Platform`/safe area/клавиатура, хранилища, OTA и EAS Update, Expo и prebuild, пуши и разрешения, перерисовки и Profiler), браузер (Web Vitals, события и делегирование, хранилища, CSS: stacking context; box model, flex/grid, специфичность перенесены 2026-12-19, critical rendering path и reflow/repaint — 2026-12-24). Тестирование пока не берём: пользователь тесты не писал. Позже: JS-задачи для лайв-кодинга, frontend system design, приёмы алгоритмов.
- [ ] (на будущее) Открывать vault на телефоне. Выбрать способ синхронизации: Obsidian Sync, iCloud или git через плагин Obsidian Git. Учесть, что плагины придётся переустановить и что Terminal на телефоне работать не будет.
