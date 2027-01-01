---
linkTitle: RibbonSpinBox
title: 数字输入框
type: docs
weight: 90
---

## 1 概述

通过增减按钮编辑有范围的整数，也可开启直接输入。

- 父类：QML 为 `SpinBox`，Widgets 为 `QSpinBox`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `from` | `int` | 允许的最小值。 |
| `to` | `int` | 允许的最大值。 |
| `value` | `real` | 当前数值，范围见本页说明。 |
| `stepSize` | `var` | 每次增减的数值。 |
| `editable` | `var` | 是否允许用键盘直接编辑数值。 |
| `iconSource` | `int` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `valueModified()` | `signal` | 用户操作改动数值时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setRange(int, int)` | 设置允许的最小值和最大值。 |
| `setValue(int)` | 当前数值，范围见本页说明。 |
| `setSingleStep(int)` | 每次增减的数值。 |
| `setReadOnly(bool)` | 是否禁止编辑当前文字或数值。 |
| `setIconSource(int value)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `valueChanged(int)` | 存储的数值变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSpinBox {
    from: 1
    to: 12
    value: 6
    editable: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSpinBox(parent);
control->setRange(1, 12);
control->setValue(6);
```

步长与数值使用相同单位。原生端沿用 QSpinBox 的整数语义。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSpinBox.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)
