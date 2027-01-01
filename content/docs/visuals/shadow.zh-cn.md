---
linkTitle: RibbonShadow
title: 投影
type: docs
weight: 30
---

## 1 概述

为表面添加可配置的投影。

- 父类：QML 为 `DropShadow`，Widgets 为 `QGraphicsDropShadowEffect`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `source` | `Item` | 用于生成投影形状的源项目。 |
| `radius` | `real` | 容器圆角或效果半径，单位为像素。 |
| `horizontalOffset` | `real` | 投影的水平偏移。 |
| `verticalOffset` | `real` | 投影的垂直偏移。 |
| `shadowColor` | `color` | 投影的基准颜色。 |
| `shadowOpacity` | `real` | 投影颜色使用的不透明度。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setBlurRadius(qreal)` | 模糊效果的半径。 |
| `setOffset(qreal, qreal)` | 设置原生投影的水平与垂直偏移。 |
| `setShadowColor(QColor value)` | 投影的基准颜色。 |
| `setShadowOpacity(qreal value)` | 投影颜色使用的不透明度。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    width: 200
    height: 100
    RibbonRectangle {
        width: 140
        height: 56
        anchors.centerIn: parent
        color: RibbonTheme.palette.panel
        radius: 6
        layer.enabled: true
        layer.effect: RibbonShadow {
            radius: 12
            verticalOffset: 2
            shadowOpacity: 0.2
        }
    }
}
```

### 3.2 Widgets

示例中的 parent 是需要加投影的控件。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonShadow(parent);
control->setBlurRadius(12);
control->setOffset(0, 2);
control->setShadowOpacity(0.2);
parent->setGraphicsEffect(control);
```

QML 可指定 source 或用作图层效果。Widgets 把效果装到目标 QWidget 上。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonShadow.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
