---
linkTitle: RibbonScrollIndicator
title: Scroll indicator
type: docs
weight: 120
---

## 1 Overview

Shows the visible portion of a scrollable area without a draggable handle.

- Parent classes: QML `ScrollIndicator`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `position` | `real` | Scroll thumb position relative to the content. |
| `size` | `real` | Visible proportion of the scrollable content. |
| `active` | `bool` | Shows the indicator in its active state. |
| `orientation` | `enum` | Horizontal or vertical orientation. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPosition(qreal value)` | Scroll thumb position relative to the content. |
| `setPageSize(qreal size)` | Normalized proportion of the visible content. |
| `setActive(bool on)` | Shows the indicator in its active state. |
| `setOrientation(Qt::Orientation orientation)` | Horizontal or vertical orientation. |

## 3 Example code

### 3.1 QML

For a scrolling view, bind these values to the visible area of the Flickable.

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

Pass normalized values for position and visible size, or bind them to the scroller.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonScrollIndicator.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
