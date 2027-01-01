---
linkTitle: RibbonBusyRing
title: 环形忙碌指示器
type: docs
weight: 40
---

## 1 概述

通过旋转圆环提示后台工作正在进行。

- 父类：QML 为 `BusyIndicator`，Widgets 为 `RibbonAnimation`。

[查看本组组件的展示]({{< relref "/docs/progress#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `running` | `bool` | 忙碌动画是否运行。 |
| `radiusLength` | `real` | 控制圆形指示器半径。 |
| `radiusWidth` | `real` | 控制圆环线条宽度。 |
| `animationDuration` | `int` | 一次动画周期的时长，单位为毫秒。 |
| `clockwise` | `bool` | 开启后顺时针运行动画。 |
| `reverseColor` | `bool` | 反转圆环颜色的变化顺序。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setRunning(bool value)` | 忙碌动画是否运行。 |
| `setRadiusLength(int value)` | 控制圆形指示器半径。 |
| `setRadiusWidth(int value)` | 控制圆环线条宽度。 |
| `setAnimationDuration(int ms)` | 一次动画周期的时长，单位为毫秒。 |
| `setClockwise(bool value)` | 开启后顺时针运行动画。 |
| `setReverseColor(bool value)` | 反转圆环颜色的变化顺序。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBusyRing {
    running: true
    radiusLength: 14
    clockwise: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBusyRing(parent);
control->setRadiusLength(14);
control->setClockwise(true);
control->setRunning(true);
```

任务能够报告完成比例时，用 RibbonProgressRing。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBusyRing.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
