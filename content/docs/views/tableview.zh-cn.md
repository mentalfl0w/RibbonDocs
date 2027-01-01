---
linkTitle: RibbonTableView
title: 表格视图
type: docs
weight: 10
---

## 1 概述

用列名和行数据展示表格，可开启单元格编辑，也可嵌入自定义单元格。

- 父类：QML 为 `TableView`，Widgets 为 `QTableView`。

![RibbonUIAPP 中的表格视图，左为 QML，右为 Widgets](/imgs/components/table.webp)

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `columnsData` | `var` | 按显示顺序定义作为列使用的行数据键。 |
| `rowsData` | `var` | 由行对象组成的数据，每个值以列名为键。 |
| `columnsReadability` | `var` | 是否允许编辑所有列或指定列。 |
| `columnsWidth` | `var` | 覆盖各列的宽度。 |
| `showHeader` | `bool` | 是否显示列标题行。 |
| `showRowIndex` | `bool` | 是否显示额外的行号列。 |
| `showCellToolTip` | `bool` | 单元格文字被截断时是否显示提示。 |
| `appendRow()` | `function` | 向表格追加一行数据。 |
| `clear()` | `function` | 清除表格中的数据行。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setColumnsData(const QStringList &columns)` | 按显示顺序定义作为列使用的行数据键。 |
| `setRowsData(const QVariantList &rows)` | 由行对象组成的数据，每个值以列名为键。 |
| `setColumnsReadability(const QList<bool> &editable)` | 是否允许编辑所有列或指定列。 |
| `setColumnsWidth(const QList<int> &widths)` | 覆盖各列的宽度。 |
| `setShowHeader(bool visible)` | 是否显示列标题行。 |
| `setShowRowIndex(bool visible)` | 是否显示额外的行号列。 |
| `setShowCellToolTip(bool enabled)` | 单元格文字被截断时是否显示提示。 |
| `setCellFactory(const QString &column, CellFactory factory)` | 为指定列设置原生单元格控件工厂。 |
| `appendRow(const QVariantMap &row)` | 向表格追加一行数据。 |
| `clear()` | 清除表格中的数据行。 |

## 3 示例代码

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

行数据的键要与列名一致。columnsReadability 中的 true 表示允许编辑该列。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTableView.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbontable.h)

相关组件 · [`RibbonDelegateChoice`]({{< relref "/docs/views/delegatechoice" >}})
