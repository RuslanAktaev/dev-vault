---
tags: [react-native]
related: ["[[New Architecture]]", "[[Fiber и реконсиляция]]", "[[setState и хуки]]", "[[JSI]]", "[[TurboModules и Codegen]]", "[[Потоки и ворклеты]]", "[[Reanimated]]"]
---
# Fabric

📖 [RN: Fabric renderer](https://reactnative.dev/architecture/fabric-renderer) · [Glossary: Fabric](https://reactnative.dev/architecture/glossary#fabric-renderer)

**Определение.** Fabric — рендерер новой архитектуры React Native с ядром на C++, общим для iOS и Android. Реконсилер и Fiber те же, что в вебе: Fiber решает, что изменилось, а Fabric доставляет это в нативный UI. Вместо `react-dom` в RN раньше был рендерер **Paper** (через bridge), теперь Fabric.

## Устройство

📖 [Cross-platform implementation](https://reactnative.dev/architecture/xplat-implementation) · [Threading model](https://reactnative.dev/architecture/threading-model)

Рендерер из двух частей, связанных через JSI:
- **JS-сторона** — хост-конфиг для реконсилера (`nativeFabricUIManager`);
- **C++-ядро** — Shadow Tree, layout, commit, diff, mount.

## Что делает, по шагам

📖 [Render pipeline](https://reactnative.dev/architecture/render-pipeline) · [Initial render](https://reactnative.dev/architecture/render-pipeline#initial-render)

1. Принимает от реконсилера **хост-операции** через JSI: создать узел, клонировать, добавить ребёнка, завершить корень. Дерево файберов Fabric **не видит**, оно целиком в JS.
2. Строит иммутабельное **Shadow Tree** клонированием.
3. **Yoga** считает layout.
4. **Commit**: новое дерево становится актуальным.
5. **Diff** с тем, что сейчас смонтировано → список мутаций.
6. **Mount**: UI-поток применяет мутации к нативным view. Это единственная платформо-специфичная часть: Obj-C/Swift и Java/Kotlin.
7. События (касания, layout-колбэки) идут обратно в JS.

Сравнений два: в JS (реконсиляция по Fiber) и в C++ (diff Shadow Tree).

Между кодом и экраном три дерева, DOM в RN нет:

| Дерево | Где | Что внутри | Зачем |
|---|---|---|---|
| элементы и fiber (в вебе «virtual DOM») | JS | все компоненты, включая твои | понять, что изменилось в компонентах |
| Shadow Tree | C++ | только хост-узлы, стили, layout | посчитать layout и найти, что менять |
| нативные вьюхи | iOS, Android | настоящие view | то, что видит пользователь |

У fiber хост-элемента `stateNode` указывает на его ShadowNode (это возможно через JSI). У твоих компонентов ShadowNode нет.

## Shadow Tree

📖 [Glossary: Shadow Tree](https://reactnative.dev/architecture/glossary#react-shadow-tree-and-react-shadow-node) · [Phase 2: Commit](https://reactnative.dev/architecture/render-pipeline#phase-2-commit)

- **Не новое понятие.** В старой архитектуре тоже было (`RCTShadowView`, `ReactShadowNode`), но жило только на нативной стороне: мутабельное, своё для каждой платформы, за bridge.
- В Fabric — на C++, общее для платформ, **иммутабельное**, доступно из JS через JSI.
- Содержит **только хост-узлы** (`View`, `Text`, `Image`). У функциональных компонентов своего узла нет.
- Не мутируется и не перестраивается целиком. При изменении **клонируется путь от изменённого узла до корня**, остальное переиспользуется (structural sharing). Старая версия остаётся нетронутой, поэтому другие потоки читают её безопасно. Идея та же, что у `alternate` в Fiber.
- **View flattening**: узлы, нужные только для layout (например, `View` без фона, границ и обработчиков), могут не становиться нативными view.
- Fiber и Shadow Tree переиспользуют работу по-разному: рабочая копия fiber **мутируется** у затронутых узлов, а ShadowNode **не меняется никогда**, только копируется. Переключение: у Fiber указатель `current` на commit React, у Fabric ссылка на корень на commit Fabric.

### Пример: что копируется

📖 [Phase 1: Render](https://reactnative.dev/architecture/render-pipeline#phase-1-render) · [Phase 2: Commit](https://reactnative.dev/architecture/render-pipeline#phase-2-commit)

```tsx
<View>                              {/* Root */}
  <View />                          {/* A    */}
  <View>                            {/* B    */}
    <View style={{ height: h }} />  {/* B1: h 40 → 60 */}
    <View style={{ height: 30 }} /> {/* B2   */}
  </View>
</View>
```

**Render** собирает новое дерево снизу вверх, от изменённого узла к корню: `B1′` (новая высота), `B′` (дети `B1′` и прежний `B2`), `Root′` (дети прежний `A` и `B′`). Шаги React и C++ чередуются на одном потоке: React обработал хост-элемент, синхронно вызвал C++ клонировать узел, пошёл дальше. Элементы и ShadowNode не один к одному: элементы `A` и `B2` созданы заново, но их ShadowNode прежние, потому что пропсы те же.

**Commit**: `B1` вырос, и `B2` сдвинулся с `y=40` на `y=60`, хотя его стили не менялись. Общий узел менять нельзя, иначе изменится и старое дерево, поэтому на commit `B2` клонируется в `B2′`. `A` не сдвинулся и остаётся общим.

| Узел | После render | После commit (менялась высота `B1`) | После commit (менялся только цвет `B1`) |
|---|---|---|---|
| `B1`, `B`, `Root` | копии | копии | копии |
| `B2` | общий | копия: сдвинулся | общий |
| `A` | общий | общий | общий |

Общими со старым деревом остаются узлы, у которых не изменились **пропсы, дети и layout**. «Нетронутый» узел (те же стили) всё равно копируется, если сосед поменял его позицию или размер.

**Mount** меняет вьюхи `B1`, `B2` и родителей, чей размер вырос. `A` не трогают.

## Зачем diff, если Fabric и так знает об изменениях

📖 [Render pipeline: Mount](https://reactnative.dev/architecture/render-pipeline#phase-3-mount) · [View flattening](https://reactnative.dev/architecture/view-flattening)

Клонирование значит «возможно, изменилось», diff — «точно отличается от того, что на экране». Разница появляется, потому что:
- React мог клонировать узел с теми же значениями props;
- изменение могло затронуть только узлы, у которых из-за flattening нет нативных view;
- между двумя mount могло пройти несколько commit, а нужна только итоговая разница;
- layout мог дать те же размеры.

Получается два фильтра: Fiber решает, какие хост-узлы обновить, а Fabric отдаёт нативной стороне только реальную разницу.

## Yoga и layout

📖 [Yoga](https://yogalayout.dev/docs/about-yoga) · [RN: Flexbox](https://reactnative.dev/docs/flexbox) · [Glossary: Yoga tree](https://reactnative.dev/architecture/glossary#yoga-tree-and-yoga-node)

- Yoga — flexbox-движок на C++. Считает layout в **commit над клонированным Shadow Tree, до mount**, на том потоке, где идёт commit. При обычном обновлении от React это JS-поток: C++ вызывается через JSI без смены потока, и пока Yoga считает, JS-поток занят. При срочном событии commit может пройти на UI-потоке (см. [[Потоки и ворклеты]]). Пересчитываются только dirty-узлы.
- К mount у каждого узла уже есть фрейм. UI-поток применяет готовые числа (x, y, w, h) и ничего не считает.
- Поэтому layout можно прочитать из JS синхронно: `measure`, `useLayoutEffect`.
- **Алгоритм платформо-независимый, входные данные платформо-зависимые**: размер области, масштаб экрана, множитель шрифта, RTL, safe area, клавиатура, поворот приходят от хоста. Для `Text` и `TextInput` Yoga вызывает measure-функцию через платформенный слой (CoreText на iOS, свой текстовый движок на Android). Это точка, где C++ обращается к нативному коду ещё до mount.

## От `setState` до экрана

📖 [Render pipeline: React state updates](https://reactnative.dev/architecture/render-pipeline#react-state-updates)

1. `setState` кладёт обновление в очередь хука, ставит lane и `childLanes`, планирует render.
2. **Render (JS)**: вызываются компоненты, элементы сверяются с файберами по `type`/`key`, строится work-in-progress, расставляются `flags`, для хост-узлов вызываются хост-операции рендерера.
3. Через JSI в C++ создаются или клонируются ShadowNode (клонируется путь до корня).
4. **Commit**: Yoga считает layout, новое Shadow Tree становится актуальным.
5. **Mount**: diff со смонтированным деревом → мутации → UI-поток применяет их к нативным view. Платформа рисует кадр.

В вебе шаги 1–2 те же, а вместо 3–5 `react-dom` в commit-фазе меняет DOM, и перерисовывает браузер.

Слово commit здесь значит две вещи. Commit React: fiber переключает `current`, привязывает refs, запускает эффекты; передаёт готовое дерево в C++ (`completeRoot`). Commit Fabric: layout и tree promotion, вьюхи ещё не меняются, на экране старая картинка.

## Где живут состояние и логика

📖 [Threading model](https://reactnative.dev/architecture/threading-model) · [Render scenarios](https://reactnative.dev/architecture/threading-model#render-scenarios)

- На JS-потоке остаются описание UI, состояние и логика: `useState`, Zustand, TanStack Query, обработчики. Fabric получает только хост-операции.
- Вне основного JS-потока: Reanimated и Gesture Handler (worklets на UI-потоке, не зависят от занятости JS), логика нативных модулей, внутреннее состояние кастомных нативных вьюх.

## Кастомная нативная вьюха

📖 [Fabric Native Components](https://reactnative.dev/docs/fabric-native-components-introduction) · [Using Codegen](https://reactnative.dev/docs/the-new-architecture/using-codegen)

- Обычный компонент из `View` и `Text` остаётся JS-кодом, Codegen его не трогает: нативными становятся только примитивы, через общий конвейер Fabric.
- Codegen нужен для **своей нативной вьюхи** (карта, плеер, WebView). Спек описывает пропсы, события и команды, Codegen генерирует C++ для Fabric (Props, ComponentDescriptor, ShadowNode, EventEmitter) и нативные интерфейсы. Саму вьюху на Swift/Kotlin пишет разработчик.
- C++-слой нужен, потому что Shadow Tree живёт в C++, и Fabric должен знать пропсы, события, команды и как создавать ShadowNode.
- Раньше был `ViewManager` с макросами (`RCT_EXPORT_VIEW_PROPERTY`) и сопоставлением пропсов по строкам в рантайме.

```ts
// MyMapNativeComponent.ts — суффикс NativeComponent обязателен
import type { ViewProps } from 'react-native';
import codegenNativeComponent from 'react-native/Libraries/Utilities/codegenNativeComponent';

interface NativeProps extends ViewProps {
  zoom?: number;
}

export default codegenNativeComponent<NativeProps>('MyMap');
```

## Коротко для собеседования
Рендерер новой архитектуры RN. Иммутабельный Shadow Tree на C++, JSI вместо асинхронного JSON-bridge, Yoga считает layout до mount, UI-поток применяет diff. Это даёт синхронный layout и concurrent-режим React.

## Частые ошибки понимания
- **«Fabric — новый реконсилер».** Реконсилер тот же, Fabric — рендерер.
- **«Fabric видит дерево компонентов».** Только хост-узлы, полученные через хост-операции.
- **«Shadow Tree появился в Fabric».** Был и раньше, но мутабельный, нативный и за bridge.
- **«UI-поток считает layout».** Layout готов к mount, UI-поток только применяет фреймы. Исключение — commit, который сам идёт на UI-потоке.
- **«Shadow tree — это shadow DOM или virtual DOM».** Shadow DOM — из Web Components. Virtual DOM соответствует элементам и fiber в JS.
- **«Изменения применяются к старому дереву» / «новое дерево — полная копия».** Собирается новое, неизменённые ветки общие.
- **«Commit собирает дерево».** Собирает render, commit считает layout и фиксирует дерево.
- **«На commit копируются все остальные узлы».** Только общие, у которых изменился layout.
- **«Для любого компонента нужен Codegen».** Только для кастомной нативной вьюхи. Компоненты из `View` и `Text` — обычный JS.
- **«Diff лишний, раз есть клонирование».** Клон — кандидат на изменение, diff отсекает то, что на экране не поменялось.

## Связи
- [[New Architecture]] — Fabric — одна из частей: JSI, Fabric, TurboModules, Codegen.
- [[Fiber и реконсиляция]] — реконсилер и Fiber решают, что изменить; Fabric получает хост-операции. `alternate` и клонирование Shadow Tree — одна идея.
- [[setState и хуки]] — начало цепочки «от `setState` до экрана».
- [[JSI]] — JS-рендерер вызывает C++ UIManager (`nativeFabricUIManager`) через JSI, узлы в JS — ссылки на C++-объекты.
- [[TurboModules и Codegen]] — Codegen генерирует C++-часть кастомной нативной вьюхи.
- [[Потоки и ворклеты]] — на каком потоке идут render, commit и mount и что зависает, когда поток занят.
- [[Reanimated]] — анимация через ворклет меняет вьюху, минуя render и commit React.
