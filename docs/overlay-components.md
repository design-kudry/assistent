# Компоненты темы: сверка с Figma

| Компонент | Настройки |
| --- | --- |
| [Checkbox](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=22515-21450) | 16×16 px, радиус 6 px. Пустой — прозрачный с обводкой Text/Tertiary; выбранный и промежуточный — голубые с белой галочкой или чертой. |
| [ComboboxList](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=21272-18933) | Surface, обводка Context menu, тень Popover. Контейнер: радиус 16 px, внутренний отступ 8 px. Строка: радиус 12 px, отступы 4×8 px, минимум 36 px; [строка с описанием](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=22968-227221) — около 51 px. [Наведение](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=24016-350695) и подсветка с клавиатуры — Navigation/Item/Background-active. Выбранный пункт выделяется цветом текста, без полосы. |
| [Tooltip](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=22796-13388) | Отступ 8 px, между заголовком и текстом 4 px, перед кнопками и между ними 8 px. Радиус 12 px. Цвет текста и статусные фоны из темы. |
| [Modal, Light](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=21216-124249) / [Dark](https://www.figma.com/design/686IP0J8jTGiix3IXVcA45?node-id=21359-151051) | Фон Surface, радиус 20 px для стандартной формы, тень Popover: 0 8px 28px, в светлой теме #102A3A / 10%, в тёмной — чёрный / 25%. Затемнение берётся из Background/Overlay. Для модалки загрузки внутренние отступы 20 px и разрыв 24 px задаются в содержимом приложения. |

Обычные компоненты Consta 5.33.3 получают стили после подключения пресета. Для двухстрочного пункта в `Combobox` используйте [рендер с описанием](combobox-list.md). `Tooltip` с заголовком и действиями использует [классы разметки](tooltip.md). Старые экранные переопределения цветов и отступов могут перекрывать тему — их следует убрать при подключении.
