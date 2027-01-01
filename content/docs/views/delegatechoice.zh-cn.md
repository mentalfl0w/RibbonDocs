---
linkTitle: RibbonDelegateChoice
title: 表格单元格委托
type: docs
weight: 20
---

## 1 概述

为 RibbonTableView 提供默认的单元格呈现。

- 父类：QML 为 `DelegateChoice`，Widgets 为 `QStyledItemDelegate`。

[查看本组组件的展示]({{< relref "/docs/views#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `column` | `int` | 匹配对应委托时使用的列过滤值。 |
| `row` | `int` | 匹配对应委托时使用的行过滤值。 |
| `roleValue` | `var` | 委托匹配的模型角色值。 |
| `itemWidth` | `real` | 该委托创建的单元格所请求的宽度。 |
| `itemHeight` | `real` | 该委托创建的单元格所请求的高度。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `paint(QPainter *, const QStyleOptionViewItem &, const QModelIndex &)` | 用原生委托绘制单元格。 |
| `createEditor(QWidget *, const QStyleOptionViewItem &, const QModelIndex &)` | 创建原生单元格编辑控件。 |
| `setEditorData(QWidget *, const QModelIndex &)` | 将单元格数据传给编辑控件。 |
| `setModelData(QWidget *, QAbstractItemModel *, const QModelIndex &)` | 将编辑结果写回模型。 |

## 3 示例代码

### 3.1 QML

把委托选项放在来自 Qt.labs.qmlmodels 的 DelegateChooser 中。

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

把委托安装到使用它的表格上。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *table = new RibbonUIWidget::RibbonTableView(parent);
auto *control = new RibbonUIWidget::RibbonDelegateChoice(table);
table->setItemDelegate(control);
```

QML 将它用在 DelegateChooser 内。Widgets 则把 QStyledItemDelegate 安装到视图上。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonDelegateChoice.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbontable.h)
