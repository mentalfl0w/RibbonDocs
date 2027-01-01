---
linkTitle: RibbonTableView
title: Table view
type: docs
weight: 10
---

## 1 Overview

Displays named columns and row data with optional inline editing and custom cells.

- Parent classes: QML `TableView`, Widgets `QTableView`.

![Table view in RibbonUIAPP, QML left and Widgets right](/imgs/components/table.webp)

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `columnsData` | `var` | Ordered list of the row keys used as columns. |
| `rowsData` | `var` | Row objects containing values keyed by column name. |
| `columnsReadability` | `var` | Whether all columns or individual columns can be edited. |
| `columnsWidth` | `var` | Overrides individual column widths. |
| `showHeader` | `bool` | Shows the column header row. |
| `showRowIndex` | `bool` | Shows the extra row number column. |
| `showCellToolTip` | `bool` | Shows a tooltip for clipped cell text. |
| `appendRow()` | `function` | Appends one row object to the table. |
| `clear()` | `function` | Clears the table's rows. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setColumnsData(const QStringList &columns)` | Ordered list of the row keys used as columns. |
| `setRowsData(const QVariantList &rows)` | Row objects containing values keyed by column name. |
| `setColumnsReadability(const QList<bool> &editable)` | Whether all columns or individual columns can be edited. |
| `setColumnsWidth(const QList<int> &widths)` | Overrides individual column widths. |
| `setShowHeader(bool visible)` | Shows the column header row. |
| `setShowRowIndex(bool visible)` | Shows the extra row number column. |
| `setShowCellToolTip(bool enabled)` | Shows a tooltip for clipped cell text. |
| `setCellFactory(const QString &column, CellFactory factory)` | Assigns a native widget factory to a named column. |
| `appendRow(const QVariantMap &row)` | Appends one row object to the table. |
| `clear()` | Clears the table's rows. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTableView {
    columnsData: ["name", "score"]
    rowsData: [{ name: "Ada", score: 10 }]
    columnsReadability: [true, false]
    showHeader: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTableView(parent);
control->setColumnsData({QStringLiteral("name"), QStringLiteral("score")});
control->appendRow({{QStringLiteral("name"), QStringLiteral("Ada")},
                    {QStringLiteral("score"), 10}});
control->setColumnsReadability(QList<bool>{true, false});
```

The keys in each row must match columnsData. In columnsReadability, true makes a column editable.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTableView.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbontable.h)

Related components · [`RibbonDelegateChoice`]({{< relref "/docs/views/delegatechoice" >}})
