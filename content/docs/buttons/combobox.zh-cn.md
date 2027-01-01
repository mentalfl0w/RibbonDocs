---
linkTitle: RibbonComboBox
title: 下拉选择框
type: docs
weight: 80
---

## 1 概述

从候选列表中选中一项。

- 父类：QML 为 `ComboBox`，Widgets 为 `QComboBox`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `model` | `var` | 提供候选项的列表或模型。 |
| `currentIndex` | `int` | 当前项的索引，从 0 开始。 |
| `currentText` | `string` | 当前选中项的文字。 |
| `iconSource` | `int` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `componentWidth` | `int` | 下拉框控件宽度。 |
| `componentHeight` | `int` | 下拉框控件高度。 |
| `activated(int)` | `signal` | 用户选取或激活某个值时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `addItems(const QStringList &)` | 向候选模型追加一组显示文字。 |
| `setCurrentIndex(int)` | 当前项的索引，从 0 开始。 |
| `setIconSource(int code)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `currentIndexChanged(int)` | 选中索引变化时发出。 |
| `activated(int)` | 用户选取或激活某个值时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonComboBox {
    model: [qsTr("Draft"), qsTr("Final")]
    currentIndex: 0
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonComboBox(parent);
control->addItems({QObject::tr("Draft"), QObject::tr("Final")});
control->setCurrentIndex(0);
```

仅响应用户选择时用 activated，程序切换也要响应时用 currentIndexChanged。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonComboBox.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
