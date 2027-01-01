---
linkTitle: RibbonProgressRing
title: 环形进度条
type: docs
weight: 20
---

## 1 概述

用圆环显示完成进度，也可在圆心显示文字。

- 父类：QML 为 `RibbonProgressBar`，Widgets 为 `RibbonProgressBar`。

[查看本组组件的展示]({{< relref "/docs/progress#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `value` | `real` | 当前数值，范围见本页说明。 |
| `indeterminate` | `bool` | 在没有确定完成比例时使用不定进度动效。 |
| `ringWidth` | `real` | 用于绘制环形指示器的宽度。 |
| `showText` | `bool` | 是否显示指示器旁边或内部的文字。 |
| `centerInTextLabel` | `bool` | 将文字标签放在圆环中心。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setValue(qreal value)` | 当前数值，范围见本页说明。 |
| `setIndeterminate(bool value)` | 在没有确定完成比例时使用不定进度动效。 |
| `setRingWidth(qreal value)` | 用于绘制环形指示器的宽度。 |
| `setShowText(bool value)` | 是否显示指示器旁边或内部的文字。 |
| `setCenterInTextLabel(bool value)` | 将文字标签放在圆环中心。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonProgressRing {
    value: 0.7
    ringWidth: 4
    showText: true
    centerInTextLabel: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonProgressRing(parent);
control->setValue(0.7);
control->setRingWidth(4);
control->setShowText(true);
control->setCenterInTextLabel(true);
```

横向空间有限，或需要把数值放在指示器内部时，可用环形进度条。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonProgressRing.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
