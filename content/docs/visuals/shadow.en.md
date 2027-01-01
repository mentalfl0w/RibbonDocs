---
linkTitle: RibbonShadow
title: Drop shadow
type: docs
weight: 30
---

## 1 Overview

Adds a configurable shadow around a surface.

- Parent classes: QML `DropShadow`, Widgets `QGraphicsDropShadowEffect`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `source` | `Item` | The item from which the shadow shape is generated. |
| `radius` | `real` | Corner radius or effect radius in pixels. |
| `horizontalOffset` | `real` | Horizontal displacement of the shadow. |
| `verticalOffset` | `real` | Vertical displacement of the shadow. |
| `shadowColor` | `color` | Base color of the shadow. |
| `shadowOpacity` | `real` | Opacity applied to the shadow color. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setBlurRadius(qreal)` | Size of the blur kernel or effect. |
| `setOffset(qreal, qreal)` | Sets the native shadow's horizontal and vertical displacement. |
| `setShadowColor(QColor value)` | Base color of the shadow. |
| `setShadowOpacity(qreal value)` | Opacity applied to the shadow color. |

## 3 Example code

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

Here parent is the widget that receives the effect.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonShadow(parent);
control->setBlurRadius(12);
control->setOffset(0, 2);
control->setShadowOpacity(0.2);
parent->setGraphicsEffect(control);
```

QML uses a source item or a layer effect. Widgets installs the effect on the target widget.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonShadow.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
