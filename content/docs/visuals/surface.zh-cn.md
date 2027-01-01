---
linkTitle: RibbonSurface
title: 主题表面
type: docs
weight: 60
---

## 1 概述

绘制可带边框的填充表面。

- 父类：QML 为 `Rectangle`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `color` | 绘制此项前景、填充或效果所用的颜色。 |
| `borderColor` | `string` | 表面边框颜色。 |
| `borderWidth` | `real` | 表面边框宽度，单位为像素。 |
| `radius` | `real` | 容器圆角或效果半径，单位为像素。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setColor(QColor color)` | 绘制此项前景、填充或效果所用的颜色。 |
| `setBorderColor(QColor color)` | 表面边框颜色。 |
| `setBorderWidth(qreal value)` | 表面边框宽度，单位为像素。 |
| `setRadius(int value)` | 容器圆角或效果半径，单位为像素。 |
| `setCornerRadii(int topLeft, int topRight, int bottomRight, int bottomLeft)` | 分别设置四个角的圆角半径。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSurface {
    width: 160
    height: 56
    color: RibbonTheme.palette.panel
    borderColor: RibbonTheme.palette.line
    borderWidth: 1
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSurface(parent);
control->resize(160, 56);
control->setBorderWidth(1);
control->setRadius(4);
```

需要对子内容设置内边距或裁剪时，使用 RibbonRectangle。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSurface.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
