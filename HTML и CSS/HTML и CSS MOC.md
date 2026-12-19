---
tags: [moc, html-css]
related: []
---
# HTML и CSS MOC

База вёрстки к собеседованию: как браузер считает размеры и раскладывает элементы, и чем от этого отличается React Native.

Порядок чтения: блочная модель → позиционирование → Flexbox → Grid → единицы и адаптив → переносы текста → специфичность → семантика → формы.

- [[Блочная модель и display]] — `content-box` против `border-box`, расчёт ширины, `block`/`inline`/`inline-block`.
- [[Позиционирование]] — от чего отсчитывается `absolute`, `fixed`, три состояния `sticky`.
- [[Flexbox]] — оси и выравнивание, `flex-basis`/`grow`/`shrink`, `flex: 1`, отличия React Native.
- [[Grid]] — `fr`, линии и размещение, `repeat`/`minmax`/`auto-fit` с расчётом, области, Grid или Flex.
- [[Единицы и адаптив]] — `em` против `rem`, `vw`/`vh`, mobile first, viewport, `useWindowDimensions` в RN.
- [[Переносы и обрезка текста]] — таблица `white-space`, многоточие, `numberOfLines` в RN.
- [[Специфичность]] — три разряда, старший побеждает, наследование слабее любого правила.
- [[Семантика HTML]] — теги разметки, `button` против `div`.
- [[Формы в HTML]] — `label`, `name`, `button type`, перехват `submit`, `form.elements`, JSON или FormData.

Что дальше уходит по сети с файлами — [[FormData, File и Blob]] в Web.

## Ещё не разобрано
- Stacking context и `z-index`.
- Critical rendering path, reflow и repaint.
