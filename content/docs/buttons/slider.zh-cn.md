---
linkTitle: RibbonSlider
title: 滑块
type: docs
weight: 100
---

## 1 概述

沿轨道调节数值，可显示增减按钮。

- 父类：QML 为 `Item`，Widgets 为 `QSlider`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `value` | `alias` | 当前数值，范围见本页说明。 |
| `horizontal` | `bool` | 为 true 时横向放置，为 false 时纵向放置。 |
| `showButton` | `bool` | 是否显示轨道旁的增减按钮。 |
| `showTooltip` | `bool` | 是否启用控件的工具提示。 |
| `showFilledColor` | `bool` | 是否显示滑块轨道的已填充区段。 |
| `slideWidth` | `int` | 滑块轨道的长度。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setValue(int)` | 当前数值，范围见本页说明。 |
| `setRange(int, int)` | 设置允许的最小值和最大值。 |
| `setOrientation(Qt::Orientation)` | 水平或垂直方向。 |
| `setShowButton(bool show)` | 是否显示轨道旁的增减按钮。 |
| `setShowTooltip(bool show)` | 是否启用控件的工具提示。 |
| `setSlideWidth(int width)` | 滑块轨道的长度。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSlider {
    slideWidth: 160
    value: 50
    showButton: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSlider(parent);
control->setRange(0, 100);
control->setValue(50);
control->setShowButton(true);
control->setSlideWidth(160);
```

QML 滑块按整数步长在 0–100 之间变化。两端共用数值时，可将原生滑块设置为相同范围。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSlider.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
