---
tags: [angular]
related: ["[[Устройство проекта Angular]]", "[[Сигналы]]"]
---
# DI и сервисы

📖 [Dependency injection](https://angular.dev/guide/di) · [Defining dependency providers](https://angular.dev/guide/di/defining-dependency-providers) · [Hierarchical injectors](https://angular.dev/guide/di/hierarchical-dependency-injection)

**Определение.** Сервис — класс с `@Injectable({ providedIn: 'root' })`, который создаётся один раз на приложение. Получают его через `inject()`: `private books = inject(BooksService);`. `inject()` работает только в контексте внедрения: поле класса, конструктор, фабрика провайдера. Старый способ — параметр конструктора, он тоже работает.

**Чем лучше `export const x = new Service()`.** У константы жёсткая привязка к модулю, экземпляр создаётся сразу при импорте и один на всё приложение, зависимости передаются вручную, подменить в тесте сложно. DI даёт подмену через провайдер, ленивое создание, разные области видимости и общий жизненный цикл с компонентом.

## Виды провайдеров
- `useClass` — DI создаёт экземпляр указанного класса, так подменяют сервис. У класса ставят `@Injectable()`.
- `useValue` — готовое значение, отдаётся как есть. `useValue: MyClass` отдаст сам класс, не экземпляр.
- `useFactory` — значение считает функция при первом запросе токена. Внутри работает `inject()`, поэтому значение можно собрать из других сервисов.
- `useExisting` — псевдоним: токен отдаёт то, что лежит под другим токеном.

```ts
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    { provide: BooksService, useClass: MockBooksService },
  ],
};
```

## Иерархия и поиск
Два дерева: `ElementInjector` (по одному на элемент, пустой, пока у компонента или директивы нет `providers`) и `EnvironmentInjector` (корень: `providers` в `app.config.ts`, `providers` маршрута).

Поиск идёт сначала вверх по `ElementInjector` (компонент, затем родители), потом по `EnvironmentInjector` (маршрут, затем корень). Побеждает первый найденный провайдер: чем ближе к месту запроса, тем выше приоритет. Не нашёл нигде — `NullInjectorError`.

- `providers` в `@Component` или `@Directive`: свой экземпляр на каждый экземпляр компонента. `viewProviders` виден только шаблону компонента.
- `providers` маршрута: экземпляр для этого маршрута и вложенных.
- `providers` в `app.config.ts`: на всё приложение, переопределяет `providedIn` у класса.
- `providedIn: 'root'`: запасной вариант, если явного провайдера нет.

Настройка поиска: `inject(Token, { self, skipSelf, optional, host })`. `self` — только на этом элементе, `skipSelf` — начать с родителя, `optional` — вернуть `null` вместо ошибки, `host` — не выходить за пределы хост-элемента.

## InjectionToken
Нужен, когда в DI кладут то, у чего нет класса: объект конфига, число, строку, функцию, интерфейс. Токен один на всё приложение: его импортируют из одного файла, а `new InjectionToken(...)` в другом месте создаст другой токен и даст `NullInjectorError`. Строка в конструкторе нужна только для отладки.

```ts
// app-config.token.ts
export interface AppConfig { apiUrl: string; }
export const APP_CONFIG = new InjectionToken<AppConfig>('app.config');

// app.config.ts
providers: [{ provide: APP_CONFIG, useValue: { apiUrl: 'https://api.example.com' } }]

// books.service.ts
private config = inject(APP_CONFIG);   // тип AppConfig выводится сам
```

Значение по умолчанию задают в самом токене, тогда провайдер не нужен, но его можно переопределить: `new InjectionToken<number>('max.pages', { providedIn: 'root', factory: () => 100 })`.

Токен вместо `export const` нужен, когда значение подменяют в тесте, на другом маршруте или в `providers` компонента, не трогая код, который его читает. Если подменять не нужно, хватит обычной константы.

## Multi-providers
С `multi: true` провайдеры одного токена не заменяют друг друга, а собираются в массив. Так устроены интерцепторы и любые «плагины»: каждый файл добавляет свой элемент в общий токен.

```ts
const LOCALE = new InjectionToken<string[]>('locale');

providers: [
  { provide: LOCALE, multi: true, useValue: 'en' },
  { provide: LOCALE, multi: true, useValue: 'sk' },
]

inject(LOCALE); // ['en', 'sk']
```

## Частые ошибки понимания
- **«`providedIn: 'root'` главнее всего».** Это запасной вариант, явный провайдер ближе к месту запроса побеждает.
- **«`providers` в компоненте дают общий сервис».** Каждый экземпляр компонента получает свой экземпляр сервиса.
- **«`inject()` можно вызвать в любом методе».** Только в контексте внедрения.
- **«Два `new InjectionToken('x')` — один токен».** Это разные объекты, токены сравниваются по ссылке.

### Самопроверка
- В каком порядке Angular ищет провайдер?
- Как подменить сервис моком для всего приложения?
- Когда нужен `InjectionToken` и почему его создают в одном файле?

## Связи
- [[Устройство проекта Angular]] — `app.config.ts` — корневые провайдеры, `importProvidersFrom` для старых модулей.
- [[Сигналы]] — `effect` вне контекста внедрения получает `Injector` явно.
