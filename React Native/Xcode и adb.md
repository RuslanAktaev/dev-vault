---
tags: [react-native]
related: ["[[Холодный старт]]", "[[Утечки памяти]]", "[[Deep Links]]"]
---
# Xcode и adb

**Определение.** Минимум инструментов, чтобы запускать RN-приложение на симуляторе, эмуляторе и устройстве, ставить сборки и профилировать.

| Инструмент | Чем управляет |
|---|---|
| `xcrun simctl` | симуляторы iOS |
| `devicectl` | реальные устройства iOS |
| `adb` | уже запущенное Android-устройство или эмулятор: установка, логи, порты |
| `emulator` | запуск Android-эмулятора |

Синтаксис запоминать не нужно: `xcrun simctl help`, `adb help`.

## Run destination и Device Hub

📖 [Running your app on devices](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices) · [Device Hub](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)

- Устройство выбирают в тулбаре Xcode слева от Run (run destination). В меню только то, что подходит схеме: симуляторы популярных моделей и спаренные устройства. Запустился iPad вместо iPhone — значит, в меню выбран iPad.
- **Device Hub** — окно управления устройствами, заменило Devices and Simulators. Открыть: run destination → Manage Devices… или Xcode → Open Developer Tool → Device Hub.
- В боковой панели только добавленные или уже выбранные симуляторы и спаренные устройства. Запуск симулятора — выбрать и Start.
- **Добавить симулятор:** `+` → Simulators → модель, имя, версия iOS → Create. Нужной версии iOS нет — сначала скачать её платформу как компонент Xcode.
- **Реальное устройство:** кабель, Trust на устройстве, в Device Hub — Pair. При необходимости Developer Mode (Privacy & Security → Developer Mode, с перезагрузкой). Без кабеля — `+` → Pair Nearby Device… (iOS 27+).

## Profile (Instruments)

Instruments — отдельная программа Apple, ставится с Xcode: показывает, на что приложение тратит время, процессор и память.

1. Product → Profile (`Cmd + I`): Xcode соберёт приложение и откроет Instruments.
2. Шаблон: **App Launch** (запуск, см. [[Холодный старт]]), **Time Profiler** (процессор), **Allocations** / **Leaks** (память, см. [[Утечки памяти]]).
3. Проверить вверху Device и Target, нажать запись. Stop — остановка; App Launch может остановиться сам по «Stop recording after».

Debug-сборка RN ведёт себя иначе, чем release, её цифры не равны продакшену. Какую сборку берёт Profile, задаёт действие Profile в схеме.

## xcrun simctl

📖 [Interacting with devices using the command line](https://developer.apple.com/documentation/xcode/interacting-with-devices-using-the-command-line)

`xcrun` запускает CLI-инструменты из активного Xcode (`xcode-select --print-path`). `simctl` идёт с приложением Xcode, не с Command Line Tools.

```bash
xcrun simctl list devices available       # список симуляторов
xcrun simctl boot "iPhone 17"             # запустить по имени
open -a Simulator                         # показать окно
xcrun simctl shutdown all                 # выключить все
xcrun simctl install booted ./App.app     # установить .app
xcrun simctl launch booted com.my.app     # запустить по bundle id
xcrun simctl terminate booted com.my.app  # закрыть
xcrun simctl openurl booted myapp://home  # открыть deep link
```

`booted` вместо UDID — запущенный сейчас симулятор. `openurl` удобен для проверки [[Deep Links]].

Для реальных устройств — `devicectl device install app --device <id> <path>` и `devicectl device process launch --device <id> <bundle-id>`.

## adb

📖 [Android Debug Bridge](https://developer.android.com/tools/adb) · [Emulator из командной строки](https://developer.android.com/studio/run/emulator-commandline)

```bash
adb devices -l                          # подключённые устройства
adb install -r app.apk                  # установить поверх старой версии
adb uninstall com.my.app                # удалить
adb reverse tcp:8081 tcp:8081           # устройство видит Metro на компьютере
adb reverse --list                      # проброшенные порты
adb shell am start -S -W com.my.app/.MainActivity   # запуск и TotalTime
adb logcat                              # логи устройства
adb kill-server                         # перезапуск, если adb завис
```

- `adb reverse REMOTE LOCAL` — порт на устройстве ведёт на порт компьютера. Для RN это 8081 (Metro) и 9090 (Reactotron).
- `TotalTime` из `am start -W` — время до первого кадра (TTID), не TTI.
- Эмулятор `adb` не запускает: `emulator -list-avds`, затем `emulator -avd <имя>` (или из Android Studio, AVD Manager). После загрузки он появится в `adb devices`.

## Частые ошибки понимания
- **«`simctl` есть в Command Line Tools».** Он идёт с полным Xcode.
- **«`adb` запускает эмулятор».** Для этого команда `emulator`, `adb` работает с уже запущенным.
- **«Профилирую debug-сборку и получаю цифры продакшена».** Нужна release-конфигурация в действии Profile.

### Самопроверка
- Устройство не видит Metro: какая команда это чинит?
- Как открыть deep link в запущенном симуляторе?
- Какой шаблон Instruments для старта, какой для памяти?

## Связи
- [[Холодный старт]] — App Launch в Instruments и `adb shell am start -W` для замеров старта.
- [[Утечки памяти]] — Leaks и Allocations, когда растёт память нативной части.
- [[Deep Links]] — `simctl openurl` и `adb shell am start -d` открывают ссылку на устройстве.
