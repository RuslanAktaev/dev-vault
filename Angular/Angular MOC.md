---
tags: [moc, angular]
related: []
---
# Angular MOC

Современный Angular: standalone-компоненты, сигналы вместо большей части хуков и `@Input`, встроенный control flow, DI с иерархией инжекторов, RxJS для потоков. Источник — конспект «Angular: конспект» из Claude Docs.

Порядок чтения: устройство проекта → шаблоны → входы и выходы → сигналы → жизненный цикл → проекция контента → директивы → пайпы → стили → DI → RxJS → change detection.

- [[Устройство проекта Angular]] — цепочка запуска, `app.config.ts`, NgModule и `importProvidersFrom`, CLI, `angular.json`, SSR/SSG/CSR через `RenderMode`.
- [[Шаблоны и привязки]] — `{{ }}`, `[ ]`, `( )`, `[( )]`, `ngModel`, переменные `@for`, устаревшие `*ngIf`/`*ngFor`.
- [[Входы, выходы и model]] — `input`, `output`, `model`, таблица «раньше → сейчас».
- [[Сигналы]] — `signal`, `computed`, `linkedSignal`, `effect` и контекст инъекции, сигналы вне Angular.
- [[Жизненный цикл компонента]] — порядок хуков, что заменили сигналы, `DestroyRef`, кто держит `@if`.
- [[Проекция контента и шаблоны]] — `ng-content` и `select`, `ng-template` и контекст, `#ссылки` и `exportAs`, `viewChild`, шаблон как вход.
- [[Директивы]] — атрибутная, `host`-привязки, структурная и звёздочка.
- [[Пайпы]] — встроенные, свой пайп с параметрами, pure и impure, `async`.
- [[Стили компонентов]] — `Emulated`/`ShadowDom`/`None`, `:host`, `::ng-deep`, CSS-переменные снаружи.
- [[DI и сервисы]] — `inject`, виды провайдеров, иерархия и порядок поиска, `InjectionToken`, multi-providers.
- [[RxJS в Angular]] — cold `Observable` и Subject'ы, операторы `*Map`, объединение потоков, ошибки, `shareReplay`, `toSignal` и `takeUntilDestroyed`.
- [[Change detection и OnPush]] — `Eager` и `OnPush`, что ставит метку, `markForCheck`, как идёт проход.
