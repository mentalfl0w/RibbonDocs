---
linkTitle: RibbonRectangle
title: Padded rectangle
type: docs
weight: 70
---

## 1 Overview

Draws a container with per-corner radii and padding around its children.

- Parent classes: QML `Item`, Widgets `RibbonSurface`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `color` | `color` | The color used to draw this item's foreground, fill or effect. |
| `radius` | `int` | Corner radius or effect radius in pixels. |
| `topLeftRadius` | `int` | Radius of the top-left corner. |
| `topRightRadius` | `int` | Radius of the top-right corner. |
| `bottomLeftRadius` | `int` | Radius of the bottom-left corner. |
| `bottomRightRadius` | `int` | Radius of the bottom-right corner. |
| `topPadding` | `int` | Padding between the top edge and the child content. |
| `clipToRadius` | `bool` | Clips children at the rounded boundary. |
| `contentItem` | `alias` | Container for the component's child content. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setColor(QColor color)` | The color used to draw this item's foreground, fill or effect. |
| `setRadius(int value)` | Corner radius or effect radius in pixels. |
| `setCornerRadii(int topLeft, int topRight, int bottomRight, int bottomLeft)` | Sets the four individual corner radii. |
| `setPadding(QMargins padding)` | Inset between the edge and its content. |
| `setClipToRadius(bool enabled)` | Clips children at the rounded boundary. |

## 3 Example code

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

Native per-corner arguments run clockwise from top-left.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonRectangle.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
