---
tags: [react-native]
related: ["[[Потоки и ворклеты]]", "[[Fabric]]", "[[setState и хуки]]"]
---
# Reanimated

📖 [Reanimated: Your First Animation](https://docs.swmansion.com/react-native-reanimated/docs/fundamentals/your-first-animation/) · [Compatibility](https://docs.swmansion.com/react-native-reanimated/docs/guides/compatibility/)

**Определение.** Reanimated выполняет анимации ворклетами на UI-потоке, поэтому занятый JS-поток их не останавливает. Анимация — это значение (shared value), стиль, который от него зависит, и animated-компонент, который этот стиль применяет. Reanimated 4 работает только на новой архитектуре. Потоки, рантаймы и правила shared value — в [[Потоки и ворклеты]].

## База: три кирпича

📖 [useAnimatedStyle](https://docs.swmansion.com/react-native-reanimated/docs/core/useAnimatedStyle/)

```tsx
function Box() {
  const width = useSharedValue(100);                     // 1. значение
  const style = useAnimatedStyle(() => ({                // 2. стиль
    width: width.value,
  }));
  const grow = () => { width.value = withSpring(250); };

  return (
    <>
      <Animated.View style={[styles.box, style]} />      {/* 3. компонент */}
      <Button title="Шире" onPress={grow} />
    </>
  );
}
```

| Кирпич | Что делает | Без него |
|---|---|---|
| `useSharedValue` | значение, доступное JS и UI | `useState` вызывал бы ререндер |
| `useAnimatedStyle` | ворклет, пересчитывает стиль при изменении значения | нечем вычислить стиль; готовое значение можно передать напрямую: `style={{ width }}` |
| `Animated.View` | применяет animated-стиль к нативной вьюхе | обычный `View` не обновится |

```
onPress (JS) → width.value = withSpring(...)
UI, каждый кадр: новое width → useAnimatedStyle → вьюха
```

Ререндера нет: компонент отрендерился один раз.

### Как реагировать на изменение shared value

📖 [useDerivedValue](https://docs.swmansion.com/react-native-reanimated/docs/core/useDerivedValue/) · [useAnimatedReaction](https://docs.swmansion.com/react-native-reanimated/docs/advanced/useAnimatedReaction/)

Чтение `.value` — снимок на этот момент, не подписка. `useEffect` на изменение `.value` не реагирует: он запускается по своим зависимостям. Реагируют только ворклеты:

| Что нужно при изменении `x` | Инструмент |
|---|---|
| обновить стиль | `useAnimatedStyle` |
| получить другое значение | `useDerivedValue` |
| выполнить действие | `useAnimatedReaction`, для JS из него `scheduleOnRN` |

С React Compiler вместо `.value` используют `x.get()` и `x.set()`.

## Функции анимации

📖 [withTiming](https://docs.swmansion.com/react-native-reanimated/docs/animations/withTiming/) · [withSpring](https://docs.swmansion.com/react-native-reanimated/docs/animations/withSpring/) · [cancelAnimation](https://docs.swmansion.com/react-native-reanimated/docs/core/cancelAnimation/)

Прямое присваивание меняет значение скачком, функция анимации ведёт его к цели по кадрам.

| Функция | Что делает | Пример |
|---|---|---|
| `withTiming` | длительность (по умолчанию 300 мс) и easing | `withTiming(1, { duration: 500 })` |
| `withSpring` | физика пружины | `withSpring(0)` |
| `withDecay` | инерция с затуханием, после броска пальцем | `withDecay({ velocity })` |
| `withDelay` | задержка | `withDelay(200, withTiming(1))` |
| `withSequence` | по очереди | `withSequence(withTiming(10), withTiming(0))` |
| `withRepeat` | повтор; `-1` бесконечно, `true` туда-обратно | `withRepeat(withTiming(1), -1, true)` |

Колбэк окончания — ворклет на UI. `finished` равен `false`, если анимацию отменили. Остановить: `cancelAnimation(x)`.

```ts
x.value = withTiming(0, {}, (finished) => {
  if (finished) scheduleOnRN(setDone, true);
});
```

**Свои функции, вызванные изнутри ворклета**, помечают `'worklet'`. Без директивы вызов на UI падает: там такой функции нет. На первом запуске, который идёт на JS, ошибки может не быть. Функцию, нужную только на JS, не помечают и вызывают через `scheduleOnRN`.

```ts
function toPercent(v: number) {
  'worklet';
  return v / 200;
}
const progress = useDerivedValue(() => toPercent(x.value));
```

**Частые переходы между потоками.** Вредит не сам вызов, а частота, умноженная на работу на той стороне. `scheduleOnRN(setX, ...)` на каждом кадре жеста — переход и ререндер на каждом шаге. Движение ведёт shared value, в JS сообщают о конце жеста или смене состояния:

```ts
useAnimatedReaction(
  () => x.value > 100,
  (isFar, wasFar) => {
    if (isFar !== wasFar) scheduleOnRN(setFar, isFar);
  }
);
```

Чтобы изменить shared value из JS, `scheduleOnUI` не нужен: `x.value = withTiming(0)` работает напрямую. Он нужен, когда на UI надо выполнить целую функцию (например, сбросить несколько значений).

## interpolate и производные значения

📖 [interpolate](https://docs.swmansion.com/react-native-reanimated/docs/utilities/interpolate/)

`interpolate` переводит число из одного диапазона в другой: `результат = начало_выхода + доля × (конец_выхода − начало_выхода)`, где доля — пройденная часть входного диапазона. Скролл 25 из 100: доля 0.25, прозрачность 1 + 0.25 × (0 − 1) = 0.75.

```ts
const headerStyle = useAnimatedStyle(() => ({
  opacity: interpolate(scrollY.value, [0, 100], [1, 0], Extrapolation.CLAMP),
}));
```

| `Extrapolation` | За пределами входного диапазона | При `scrollY = 200` |
|---|---|---|
| `EXTEND` (по умолчанию) | продолжает прямую | `-1` |
| `CLAMP` | замирает на крайнем значении | `0` |
| `IDENTITY` | возвращает исходное число | `200` |

Для прозрачности и масштаба почти всегда нужен `CLAMP`, `EXTEND` — для параллакса. Точек может быть больше двух: `interpolate(y, [0, 50, 100], [0, 1, 0.5])`. Для цветов — `interpolateColor`.

`useDerivedValue` создаёт значение из других shared values:

| | `useMemo` | `useDerivedValue` |
|---|---|---|
| пересчёт | на рендере, если изменились deps | когда меняется прочитанный внутри shared value |
| где | JS | UI (ворклет) |
| что возвращает | обычное значение | shared value только для чтения |

Нужен, когда вычисление используется в нескольких местах. Для одного стиля проще считать прямо в `useAnimatedStyle`.

## Жесты

📖 [Gesture Handler: callbacks & events](https://docs.swmansion.com/react-native-gesture-handler/docs/fundamentals/callbacks-events) · [Pan gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/gestures/use-pan-gesture) · [Upgrading to 3](https://docs.swmansion.com/react-native-gesture-handler/docs/guides/upgrading-to-3)

Жесты даёт `react-native-gesture-handler`: он ловит касание, Reanimated двигает вьюху, всё на UI-потоке. Приложение обёрнуто в `GestureHandlerRootView`.

```tsx
function Draggable() {
  const x = useSharedValue(0);
  const start = useSharedValue(0);

  const pan = usePanGesture({
    onBegin: () => { start.value = x.value; },                    // запомнить позицию
    onUpdate: (e) => { x.value = start.value + e.translationX; },
    onDeactivate: () => { x.value = withSpring(0); },             // вернуть на место
  });

  const style = useAnimatedStyle(() => ({ transform: [{ translateX: x.value }] }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.box, style]} />
    </GestureDetector>
  );
}
```

Каждый новый жест начинается с `translationX = 0`, поэтому сдвинутую позицию запоминают в начале.

Жизненный цикл в Gesture Handler 3:

| Колбэк | Когда |
|---|---|
| `onBegin` | жест начал получать касания, условия активации ещё не выполнены |
| `onActivate` | жест распознан, один раз |
| `onUpdate` | новые данные после активации, обычно движение |
| `onDeactivate` | жест закончился, только если активировался; `event.canceled` — если прервали |
| `onFinalize` | жест закончился в любом случае, последним |

```
успешный:          onBegin → onActivate → onUpdate… → onDeactivate → onFinalize
не активировался:  onBegin → onFinalize   (onDeactivate не вызывается)
```

«Вернуть на место» кладут в `onDeactivate`: после `onActivate` он вызовется обязательно. Сброс, нужный при любом исходе, — в `onFinalize`.

В событии: `translationX/Y` (сдвиг от начала жеста), `x/y` (позиция пальца во вьюхе), `absoluteX/Y` (на экране), `velocityX/Y` (скорость, для `withDecay`).

| Gesture Handler 2 | Gesture Handler 3 |
|---|---|
| `Gesture.Pan()`, `Gesture.Tap()` | `usePanGesture()`, `useTapGesture()` |
| `.onStart()` / `.onEnd()` | `onActivate` / `onDeactivate` |
| `Gesture.Simultaneous(a, b)` | `useSimultaneousGestures(a, b)` |

## Скролл

📖 [useAnimatedScrollHandler](https://docs.swmansion.com/react-native-reanimated/docs/scroll/useAnimatedScrollHandler/)

```tsx
const scrollY = useSharedValue(0);
const onScroll = useAnimatedScrollHandler({
  onScroll: (e) => { scrollY.value = e.contentOffset.y; },
});

<Animated.ScrollView onScroll={onScroll}>{content}</Animated.ScrollView>
```

```
через state:    скролл (UI) → onScroll (JS) → setState → render → commit → mount
через ворклет:  скролл (UI) → scrollY.value → стиль шапки
```

## Появление, layout и CSS-переходы

📖 [Entering/exiting](https://docs.swmansion.com/react-native-reanimated/docs/layout-animations/entering-exiting-animations/) · [Layout transitions](https://docs.swmansion.com/react-native-reanimated/docs/layout-animations/layout-transitions/) · [CSS transitions](https://docs.swmansion.com/react-native-reanimated/docs/css-transitions/overview/)

Для типовых анимаций shared values не нужны, хватает пропсов:

```tsx
<Animated.View
  entering={FadeIn}            // появление
  exiting={FadeOut}            // удаление
  layout={LinearTransition}    // смена позиции или размера
/>

// CSS-переход (Reanimated 4): анимирует значение, изменившееся между рендерами
<Animated.View style={{ width: open ? 200 : 100, transitionProperty: 'width', transitionDuration: 300 }} />
```

Изменение shared value CSS-переход не запускает: оно не вызывает ререндер.

| Что нужно | Чем |
|---|---|
| плавно переключить стиль по state | CSS-переход |
| анимировать появление или удаление | `entering`, `exiting` |
| вести за пальцем или скроллом | shared value и `useAnimatedStyle` |

## Производительность

📖 [Performance](https://docs.swmansion.com/react-native-reanimated/docs/guides/performance/)

- Анимируй `transform` и `opacity`, а не `left`/`top`/`margin`/`width`/`height`/`padding`: те пересчитывают layout на каждом кадре. Замена не всегда равноценна: `scale` растягивает содержимое и не сдвигает соседей.
- Тяжёлые расчёты в ворклете тормозят весь интерфейс: UI-поток один.
- Не читай `.value` на JS без нужды: чтение блокирует JS.
- Если много одновременных анимаций роняют FPS, в доке есть feature flags с быстрым путём обновления; у них есть побочные эффекты для касаний.

## Частые ошибки понимания
- **«Изменение shared value перерисует компонент».** Ререндера нет, обновляется только стиль на UI.
- **«`useEffect([x.value])` сработает при изменении».** Не сработает: реагируют только ворклеты.
- **«Своя функция в ворклете вызовется сама».** Без `'worklet'` на UI её нет.
- **«Для записи из JS нужен `scheduleOnUI`».** `x.value = ...` работает напрямую.
- **«Без `CLAMP` значение остановится на краю».** По умолчанию `EXTEND` продолжает прямую.
- **«`onDeactivate` вызывается всегда».** Только если жест активировался; при любом исходе — `onFinalize`.
- **«CSS-переход анимирует shared value».** Только значения, изменившиеся между рендерами.

## Связи
- [[Потоки и ворклеты]] — на чём стоит Reanimated: UI Runtime, ворклеты, shared value, `scheduleOnRN`/`scheduleOnUI`.
- [[Fabric]] — анимация через state проходит render, commit и mount; через ворклет — нет.
- [[setState и хуки]] — shared value в отличие от `useState` не вызывает ререндер.
