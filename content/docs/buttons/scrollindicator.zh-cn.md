---
linkTitle: RibbonScrollIndicator
title: 滚动指示器
type: docs
weight: 120
---

## 1 概述

显示滚动区当前可见范围，自身不承担拖动交互。

- 父类：QML 为 `ScrollIndicator`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `position` | `real` | 滑块相对于内容的位置。 |
| `size` | `real` | 滚动内容的可见比例。 |
| `active` | `bool` | 是否将指示器显示为活动状态。 |
| `orientation` | `enum` | 水平或垂直方向。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPosition(qreal value)` | 滑块相对于内容的位置。 |
| `setPageSize(qreal size)` | 可见内容在整个范围内的占比。 |
| `setActive(bool on)` | 是否将指示器显示为活动状态。 |
| `setOrientation(Qt::Orientation orientation)` | 水平或垂直方向。 |

## 3 示例代码

### 3.1 QML

用于滚动视图时，把这些值绑定到 Flickable 的可见区域。

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonScrollIndicator {
    orientation: Qt.Vertical
    position: 0.25
    size: 0.4
    active: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonScrollIndicator(parent);
control->setOrientation(Qt::Vertical);
control->setPosition(0.25);
control->setPageSize(0.4);
control->setActive(true);
```

位置和可见比例使用归一化值，可与实际滚动容器绑定。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonScrollIndicator.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
