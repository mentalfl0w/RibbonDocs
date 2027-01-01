---
linkTitle: RibbonSurface
title: Themed surface
type: docs
weight: 60
---

## 1 Overview

Draws a filled surface with an optional border.

- Parent classes: QML `Rectangle`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `color` | `color` | The color used to draw this item's foreground, fill or effect. |
| `borderColor` | `string` | Color of the surface's border. |
| `borderWidth` | `real` | Thickness of the surface's border in pixels. |
| `radius` | `real` | Corner radius or effect radius in pixels. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setColor(QColor color)` | The color used to draw this item's foreground, fill or effect. |
| `setBorderColor(QColor color)` | Color of the surface's border. |
| `setBorderWidth(qreal value)` | Thickness of the surface's border in pixels. |
| `setRadius(int value)` | Corner radius or effect radius in pixels. |
| `setCornerRadii(int topLeft, int topRight, int bottomRight, int bottomLeft)` | Sets the four individual corner radii. |

## 3 Example code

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

Use RibbonRectangle if the surface also needs content padding or clipping.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSurface.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
