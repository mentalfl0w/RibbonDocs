---
linkTitle: RibbonDelegateChoice
title: Table cell delegate
type: docs
weight: 20
---

## 1 Overview

Supplies the standard cell presentation used by RibbonTableView.

- Parent classes: QML `DelegateChoice`, Widgets `QStyledItemDelegate`.

[Gallery preview for this group]({{< relref "/docs/views#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `column` | `int` | Column filter for matching delegate choices. |
| `row` | `int` | Row filter for matching delegate choices. |
| `roleValue` | `var` | Model role value matched by the delegate choice. |
| `itemWidth` | `real` | Width requested by cells using this delegate. |
| `itemHeight` | `real` | Height requested by cells using this delegate. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `paint(QPainter *, const QStyleOptionViewItem &, const QModelIndex &)` | Renders a cell with the native delegate. |
| `createEditor(QWidget *, const QStyleOptionViewItem &, const QModelIndex &)` | Creates the native cell editor. |
| `setEditorData(QWidget *, const QModelIndex &)` | Transfers item data into the editor. |
| `setModelData(QWidget *, QAbstractItemModel *, const QModelIndex &)` | Transfers edits into the model. |

## 3 Example code

### 3.1 QML

Place the choice inside a DelegateChooser imported from Qt.labs.qmlmodels.

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonDelegateChoice {
    column: 0
    itemWidth: 120
    itemHeight: 30
}
```

### 3.2 Widgets

Install the delegate on the table that will use it.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *table = new RibbonUIWidget::RibbonTableView(parent);
auto *control = new RibbonUIWidget::RibbonDelegateChoice(table);
table->setItemDelegate(control);
```

QML uses a choice inside a DelegateChooser. In Widgets it is a QStyledItemDelegate installed on the view.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonDelegateChoice.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbontable.h)
