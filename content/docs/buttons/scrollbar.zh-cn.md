---
linkTitle: RibbonScrollBar
title: 滚动条
type: docs
weight: 110
---

## 1 概述

用户可拖动滑块滚动视图。

- 父类：QML 为 `ScrollBar`，Widgets 为 `QScrollBar`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `position` | `real` | 滑块相对于内容的位置。 |
| `size` | `real` | 滚动内容的可见比例。 |
| `active` | `bool` | 是否将指示器显示为活动状态。 |
| `orientation` | `enum` | 水平或垂直方向。 |
| `policy` | `enum` | 控制滚动条何时可见。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setValue(int)` | 当前数值，范围见本页说明。 |
| `setPageStep(int)` | 原生滚动条的单页滚动步长。 |
| `setOrientation(Qt::Orientation)` | 水平或垂直方向。 |
| `setAlwaysOn(bool show)` | 是否保持原生滚动条可见。 |
| `valueChanged(int)` | 存储的数值变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonScrollBar {
    orientation: Qt.Vertical
    policy: ScrollBar.AsNeeded
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonScrollBar(parent);
control->setOrientation(Qt::Vertical);
control->setAlwaysOn(false);
```

QML 用 ScrollBar.vertical 绑定 Flickable。原生端用 setVerticalScrollBar() 安装到滚动区。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonScrollBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
