---
tags: [angular]
related: ["[[Сигналы]]", "[[DI и сервисы]]", "[[SSR-SSG-ISR]]", "[[Сборка и транспиляция]]"]
---
# Устройство проекта Angular

📖 [Anatomy of components](https://angular.dev/guide/components) · [Angular CLI](https://angular.dev/tools/cli) · [Workspace configuration](https://angular.dev/reference/configs/workspace-config)

**Определение.** Современное Angular-приложение собирается из standalone-компонентов: корневой компонент запускается через `bootstrapApplication`, глобальные провайдеры лежат в `app.config.ts`, маршруты в `app.routes.ts`. NgModule для нового кода не нужен.

## Цепочка запуска
`index.html` содержит `<app-root>`, `main.ts` вызывает `bootstrapApplication(App, appConfig)`, `App` показывает `app.html`, где `<router-outlet />` выводит страницы из `app.routes.ts`. Суффикс `.component` в новых проектах не используется: класс `App`, файл `app.ts`.

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig).catch((err) => console.error(err));
```

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)],
};
```

```ts
// src/app/app.ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css',
})
export class App {
  protected readonly title = signal('angular-intro');
}
```

## NgModule
Не удалён, но для нового кода не нужен: компоненты, директивы и пайпы standalone по умолчанию. Модуль из старой библиотеки подключают так:
- модуль с компонентами, директивами и пайпами — в `imports` компонента;
- модуль с сервисами — через `importProvidersFrom` в `app.config.ts` (всё приложение) или в `providers` маршрута (этот маршрут и дочерние).

Старый вариант: поле `providers` в `@NgModule` и `forRoot()`.

## TypeScript
Интерфейсы, union-типы (`'idle' | 'loading' | 'error'`), generics с ограничением (`T extends { id: number }`), utility types `Omit`, `Partial`, `Pick`. Strict mode включён в новых проектах.

## CLI и angular.json
- `ng g c|s|pipe|directive|guard <имя>`, флаги `--inline-template`, `--inline-style`, `--skip-tests`, `--dry-run`. Файлы создаются без суффикса `.component`.
- В `angular.json` блоки `build`, `serve`, `test`. `ng build` по умолчанию берёт конфигурацию `production`, `ng serve` — `development`.
- `budgets` ограничивают размер бандла, `assets` копируются как есть (из `public/`), `styles` — глобальные стили.
- Файла environments по умолчанию нет: `ng generate environments`.

## SSR, SSG, CSR

📖 [Server-side and hybrid rendering](https://angular.dev/guide/ssr)

Сейчас называется Angular SSR, пакет `@angular/ssr` (раньше Angular Universal, `@nguniversal/*`). Включается через `provideServerRendering`, режим по маршрутам задаётся в `RenderMode`:
- `RenderMode.Client`: CSR, страницу собирает браузер из JS.
- `RenderMode.Server`: SSR, сервер собирает HTML на каждый запрос (страницы с данными пользователя).
- `RenderMode.Prerender`: SSG, HTML строится один раз при сборке (одинаковые для всех страницы: about, блог, документация).

## Частые ошибки понимания
- **«Без NgModule нельзя подключить старую библиотеку».** Компоненты модуля идут в `imports` компонента, провайдеры — через `importProvidersFrom`.
- **«`ng build` собирает dev-версию».** По умолчанию `production`, а `ng serve` — `development`.
- **«Angular Universal — актуальное имя».** Теперь `@angular/ssr`, режим задаётся на уровне маршрута.

### Самопроверка
- Как проходит запуск от `index.html` до страницы из `app.routes.ts`?
- Как подключить NgModule с сервисами только для одного маршрута?
- Чем `RenderMode.Server` отличается от `RenderMode.Prerender`?

## Связи
- [[Сигналы]] — поле `title = signal(...)` в корневом компоненте, в шаблоне `{{ title() }}`.
- [[DI и сервисы]] — `providers` в `app.config.ts` — корневой `EnvironmentInjector`.
- [[SSR-SSG-ISR]] — те же режимы рендеринга в Next.js; в Angular их тоже выбирают по маршрутам.
- [[Сборка и транспиляция]] — сборка на esbuild, `ng serve` на Vite.
