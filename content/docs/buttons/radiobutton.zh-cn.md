---
linkTitle: RibbonRadioButton
title: 单选按钮
type: docs
weight: 50
---

## 1 概述

在互斥选项中选择一项。

- 父类：QML 为 `RadioButton`，Widgets 为 `QRadioButton`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `checked` | `bool` | 是否已选中或开启。 |
| `autoExclusive` | `bool` | 使同一父控件下的按钮互斥选择。 |
| `labelColor` | `color` | 单选按钮标签的文字颜色。 |
| `toggled()` | `signal` | 选中状态变化时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setChecked(bool)` | 是否已选中或开启。 |
| `setAutoExclusive(bool)` | 使同一父控件下的按钮互斥选择。 |
| `toggled(bool)` | 选中状态变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonRadioButton {
    text: qsTr("Portrait")
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonRadioButton(parent);
control->setText(QObject::tr("Portrait"));
control->setChecked(true);
```

同组按钮应共享父项，也可用 QML 的 ButtonGroup 或 C++ 的 QButtonGroup 显式分组。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonRadioButton.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
