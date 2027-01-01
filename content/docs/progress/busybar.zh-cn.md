---
linkTitle: RibbonBusyBar
title: 条形忙碌指示器
type: docs
weight: 30
---

## 1 概述

用移动的圆点表示完成时间未知的任务。

- 父类：QML 为 `BusyIndicator`，Widgets 为 `RibbonAnimation`。

[查看本组组件的展示]({{< relref "/docs/progress#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `running` | `bool` | 忙碌动画是否运行。 |
| `color` | `color` | 绘制此项前景、填充或效果所用的颜色。 |
| `barWidth` | `real` | 进度或忙碌条的宽度，单位为像素。 |
| `barHeight` | `real` | 进度或忙碌条的高度，单位为像素。 |
| `indicatorNumber` | `int` | 忙碌指示器的圆点数量。 |
| `animationDuration` | `int` | 一次动画周期的时长，单位为毫秒。 |
| `reversed` | `bool` | 反转圆点运动方向。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setRunning(bool value)` | 忙碌动画是否运行。 |
| `setColor(QColor value)` | 绘制此项前景、填充或效果所用的颜色。 |
| `setBarWidth(int value)` | 进度或忙碌条的宽度，单位为像素。 |
| `setBarHeight(int value)` | 进度或忙碌条的高度，单位为像素。 |
| `setIndicatorNumber(int value)` | 忙碌指示器的圆点数量。 |
| `setAnimationDuration(int ms)` | 一次动画周期的时长，单位为毫秒。 |
| `setReversed(bool value)` | 反转圆点运动方向。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBusyBar {
    running: true
    barWidth: 150
    indicatorNumber: 5
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBusyBar(parent);
control->setBarWidth(150);
control->setIndicatorNumber(5);
control->setRunning(true);
```

将 running 绑定到实际忙碌状态，任务结束时停止动画。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBusyBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
