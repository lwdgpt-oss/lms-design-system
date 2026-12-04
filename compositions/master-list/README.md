---
id: REF-UI-MASTER-LIST
title: "Мастер-список"
scope: company
status: draft
applicability: lms-candidate
source: SRC-UIKIT-001
source_commit: 69177cfce249df9ef506da7a8d4aa762e4c24bd7
reviewed_at: null
---

# Мастер-список

Список или навигация в двухколоночном реестре; дерево до трёх уровней и счётчики.

## Варианты и параметры из справочника
- Список
- Навигация
- _bricks/counter
- _bricks/iconsView
- _bricks/offsetHierarhy
- _bricks/textContent
- switch
- grouping

Имена параметров: `selected`, `⛔ hover`, `itemType`, `iconPosition`, `arrowPosition`, `offsetHierarhyVisible + _bricks/offsetHierarhy.level`, `_bricks/iconsView.arrowState`, `_bricks/iconsView.arrowType`, `_bricks/iconsView.⛔hover`, `_bricks/counter.state`, `switch.selected`, `switch.hover`, `grouping.headerPosition`, `grouping.lineVisible#114:7`, `grouping.headerVisible#114:3`, `_header.expanderAlign`, `_header.style`, `_header._hover`.

## Источники и интерактивность
- [Документация коллег](https://github.com/mariesmi/ui-kit/blob/69177cfce249df9ef506da7a8d4aa762e4c24bd7/components/master-list/README.md)
- [Оригинальная интерактивная демонстрация](https://mariesmi.github.io/ui-kit/catalog/#master-list)
- [Указанный в источнике макет Figma](https://www.figma.com/design/nuC4KFMiS36uDWDUp9wKGl?node-id=7571-22445) (не проверен командой LMS)
- Примечание по первоисточнику: страница «✅ Списки для двухколоночных реестров»; секция «УДАЛИТЬ. НЕАКТУАЛЬНО» (34232:13566) и пример MasterDetail (7577:23863) собраны из устаревших _componentsMaster/navigation и _doubleCounter — в кит не входят


## Применение в LMS
Кандидат в общую библиотеку LMS. Проверить соответствие актуальным корпоративным стандартам, параметры, сценарии и доступность.

Не утверждён. Код и ресурсы коллег не скопированы; демонстрация открывается на их сайте. Не считать production-компонентом.
