---
id: COMP-FILTER-WINDOW-001
title: Окно фильтра
scope: company
status: approved
source_type: figma
source: https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-2537
inspected_at: 2026-12-16
reviewed_at: 2026-12-16
publication: public-authorized-by-user
related:
  - components/button
  - components/close-button
  - components/input
  - components/combobox
  - components/menu
  - components/chips
---

# Окно фильтра

## Назначение и статус

Составной компонент для представления параметров фильтрации. Источник — страница Figma «⛔ Окно с фильтрами», исследованная непосредственно 16.12.2026. Пользователь подтвердил актуальность для команды LMS: другого стандарта пока нет; при появлении новой версии обновить запись. Разрешено размещение в публичном репозитории. Статус approved относится к зафиксированному визуальному стандарту для LMS, не к неподтверждённой функциональной логике. В исходнике встречаются вложенные компоненты _OLDButton.

## 1. Варианты окна

Оба примера имеют состояние «Без набранных», Окно=true, Документы=Все, Непрочитанные=false.

| Параметр | С разделами | Два столбца |
|---|---|---|
| Figma | [27732:12750](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12750) | [30524:329](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=30524-329) |
| Размер примера | 400 × 293 px | 400 × 214 px |
| Шапка | 400 × 44 px, белая | 400 × 44 px, фон окна |
| Содержимое | Верхний белый блок и «МОЖНО ОТОБРАТЬ» | Два столбца параметров |
| Внутренняя ширина | 366 px | 366 px |
| Отступы слева / справа | 18 / 16 px | 18 / 16 px |
| Высота строк | 24 px | 24 px |
| Между строками | 6 px сверху, 2 px в нижних столбцах | 2 px |
| Ширина столбца | 183 px | 183 px |
| Нижний отступ | 12 px сверху, 16 px снизу | 16 px |

Контейнер: фон #F8F8F8, радиус 12 px, тень 0 0 18px 0 #0000001F. Высоты — размеры конкретных примеров, не универсальные ограничения. Нижняя область: вертикальные отступы 16 px, зазор от заголовка до столбцов 4 px. «МОЖНО ОТОБРАТЬ»: Inter Regular 12 px, верхний регистр, трекинг 1,2 px, #656C87, дополнительный отступ слева 10 px. Верхний блок: «Весь период» (Inter Semi Bold 16 px), «Все документы», «Все состояния» (Inter Regular 14 px). Предметные значения приведены как примеры.

## 2. Шапка и команды

Источники: [_header](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12525), [_Подтверждение](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12539), [_clearButton](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12562).

- Высота 44 px, горизонтальный отступ 8 px; заголовок слева, команды справа.
- Иконка заголовка 14 × 14 px; промежуток 6 px.
- «ФИЛЬТР»: Inter Regular 16 px, uppercase, #CC3D00, трекинг 1,6 px.
- «Сбросить»: ссылка 56 × 24 px в примере, Inter Regular 12 px, #8991A9; hover и press.
- Подтверждение doneButton: зелёная круглая кнопка 28 × 28 px, #12A12C, белая иконка 16 px; textButton: «Построить», высота 24 px, белый фон, контур #F88F62, текст 14 px, горизонтальный отступ 12 px.
- Закрытие: toolButton, размер l (28), 28 × 28 px.
- Зазор между сбросом и подтверждением 8 px, между группой команд и закрытием 12 px.
- Семантика применения/отмены, сохранение набранных параметров, условие появления сброса и выбор вида подтверждения не установлены визуальным примером.

## 3. Пункт фильтра

[filter/_пункт фильтра в окне](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12480). Свойства: Размещение («Отбираются» / «Можно отобрать»), selected, dateRange, ⛔ hover. 10 вариантов.

| Состояние | Обычное | Hover |
|---|---|---|
| Отбираются, selected=true, dateRange=false/true | #EBF4FF | #DBECFF |
| Отбираются, selected=false, dateRange=false/true | Без подложки | #F3F4F8 |
| Можно отобрать, selected=false, dateRange=false | Без подложки | #FFFFFF |

Высота 24 px, радиус 12 px, горизонтальный отступ 8 px, внутренний зазор 4 px в соответствующих вариантах. Текст Inter Regular 14 px / line-height 18 px, период в показанных вариантах Semi Bold 16 px / 19 px. Для «Отбираются» основной текст чёрный, для «Можно отобрать» — #656C87. Hover подтверждён прототипом; полный сценарий переноса между областями не подтверждён.

## 4. Параметр и составные параметры

[filter/Параметр new](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12507): кнопка, поле ввода, кнопка+поле. Метка: видимость и текст настраиваются; высота области 15 px, Inter Regular 12 px, #8991A9. Видимость очистки — отдельное свойство. Зазор кнопка+поле 6 px. Размеры примеров соответственно 72 × 40, 184 × 42, 328 × 40 px.

[filter/Двойной параметр new](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12544), [Текст в двойном](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12557): два значения, свойство third для третьего; точка 3 × 3 px #656C87; высота 24 px, горизонтальные отступы 10 px, промежутки 6 px, радиус 100 px. Текст Inter Regular 14 px #656C87, белая подложка на hover; отдельный hover текста. «Отправитель · Кроме» — пример, логика операторов не установлена.

## 5. Поля фильтра

[filter/_поле](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12616). 7 типов, 12 вариантов.

| inputType | default | contrast |
|---|---|---|
| text | есть | не показан |
| lookupSolo | есть | есть |
| lookup | есть | есть |
| date | есть | есть |
| rangeDate | есть | есть |
| rangeDate + Time | есть | есть |
| range | есть | не показан |

Высота показанных полей 24 px, текст 14 px, нижняя граница #D2D6DA в показанных типах, белая подложка в контрастных вариантах. Числовой интервал: «от», «до». Свойства: видимость очистки, счётчик, кнопка панели, параметры даты/времени и границ диапазона, видимость денежной единицы. Ширину брать из макета выбранного типа; примеры 104–316 px не являются универсальными ограничениями. Ввод, валидация, клавиатура и формат дат требуют отдельного функционального стандарта.

## 6. История и вспомогательные компоненты

[history](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=27732-12567): pin, unpin, favorite, unfavorite; hover, hoverFilter. Пункт 24 px, горизонтальный отступ 8 px, радиус 12 px; на hover белая подложка. Unpin/unfavorite: текст Semi Bold 14 px. Иконка 16 px в области 24 × 24 px видима при hover=true, hoverFilter=true. Подтверждены hover и переход после задержки; сохранение истории и избранного не подтверждено.

Дополнительно: [пункт фильтра в поиске](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=28094-331) (26 px, два hover-варианта), [кнопка очистки в поиске](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=28094-344) (24 × 24 px, два hover-варианта), [cloud](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl/Default-components?node-id=40300-1051) (6 вариантов, type, contrastBackground, hover, 24 px). Для этих трёх наборов проверены структура и размеры, но не полный визуальный состав и взаимодействия.

## 7. Дизайн-токены

Имена переменных из Figma и значения в изученных макетах. Сопоставлять с [справочной выгрузкой](../../tokens/reference-ui-kit.json); не заменять глобальную коллекцию автоматически. Иные темы не проверены.

| Figma variable | Значение |
|---|---|
| background/unaccented_background-color | #F8F8F8 |
| background/background-color | #FFFFFF |
| background/hover_background-color | #F3F4F8 |
| background/same/secondary_same_background-color | #EBF4FF |
| background/same/secondary_hover_same_background-color | #DBECFF |
| background/contrast/success_color | #12A12C |
| text/text-color | #000000 |
| text/label_contrast_text-color | #656C87 |
| text/label_text-color | #8991A9 |
| border/primary_border-color | #F88F62 |
| border-radius/border-radius_m | 12 px |
| offset/offset_s | 8 px |
| offset/offset_2xs | 4 px |
| font/font-size/font-size_xs | 12 px |
| font/font-size/font-size_m | 14 px |
| font/font-size/font-size_xl | 16 px |
| font/line-height/line-height_m | 18 px |
| font/line-height/line-height_xl | 19 px |
| inline_height/inline_height_m | 24 px |
| inline_height/inline_height_l | 28 px |
| components/button/border-radius_button | 100 px |

Цвет заголовка, часть границ и размеры компоновки в извлечённом представлении заданы непосредственно значениями: не выдавать за подтверждённые привязки к переменным. Иконки брать из действующего корпоративного кита.

## 8. Применение в LMS (рекомендация, не правило исходника)

Использовать в реестрах учеников, курсов, групп, заданий и занятий. Названия и значения параметров определяются предметной областью. Основные и дополнительные условия размещать по соответствующему варианту исходного окна. Перед реализацией проверять правила применения, сброса/закрытия, позиционирование, переполнение, мобильное представление, доступность и клавиатуру.

## 9. Проверка

Изучены метаданные страницы, контекст двух окон, пунктов, параметров, полей, подтверждения, двойного параметра и истории. Получен обзор первых 100 из 167 взаимодействий; подтверждены hover, press сброса и отложенные переходы истории. Сквозная логика фильтра не проверена. Полноценный интерактивный компонент не реализован: текущая задача — документирование. Согласовано пользователем 16.12.2026 как действующий для LMS стандарт до обновления.
