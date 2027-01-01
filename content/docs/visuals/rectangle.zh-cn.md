---
linkTitle: RibbonRectangle
title: 圆角容器
type: docs
weight: 70
---

## 1 概述

绘制可分别指定圆角和内容内边距的容器。

- 父类：QML 为 `Item`，Widgets 为 `RibbonSurface`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `color` | 绘制此项前景、填充或效果所用的颜色。 |
| `radius` | `int` | 容器圆角或效果半径，单位为像素。 |
| `topLeftRadius` | `int` | 左上角圆角半径。 |
| `topRightRadius` | `int` | 右上角圆角半径。 |
| `bottomLeftRadius` | `int` | 左下角圆角半径。 |
| `bottomRightRadius` | `int` | 右下角圆角半径。 |
| `topPadding` | `int` | 顶部边界到子内容的内边距。 |
| `clipToRadius` | `bool` | 是否按圆角轮廓裁剪子内容。 |
| `contentItem` | `alias` | 承载组件子内容的容器。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setColor(QColor color)` | 绘制此项前景、填充或效果所用的颜色。 |
| `setRadius(int value)` | 容器圆角或效果半径，单位为像素。 |
| `setCornerRadii(int topLeft, int topRight, int bottomRight, int bottomLeft)` | 分别设置四个角的圆角半径。 |
| `setPadding(QMargins padding)` | 边界到内容的内边距。 |
| `setClipToRadius(bool enabled)` | 是否按圆角轮廓裁剪子内容。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonRectangle {
    width: 180
    height: 68
    radius: 8
    leftPadding: 12
    clipToRadius: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonRectangle(parent);
control->resize(180, 68);
control->setCornerRadii(8, 8, 4, 4);
control->setPadding(QMargins(12, 0, 12, 0));
control->setClipToRadius(true);
```

原生端各圆角参数从左上角开始，按顺时针排列。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonRectangle.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
