---
linkTitle: RibbonBusyBar
title: Busy bar
type: docs
weight: 30
---

## 1 Overview

Animates a row of dots while the end time is unknown.

- Parent classes: QML `BusyIndicator`, Widgets `RibbonAnimation`.

[Gallery preview for this group]({{< relref "/docs/progress#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `running` | `bool` | Whether the busy animation is running. |
| `color` | `color` | The color used to draw this item's foreground, fill or effect. |
| `barWidth` | `real` | Width of the progress or busy track in pixels. |
| `barHeight` | `real` | Height of the progress or busy track in pixels. |
| `indicatorNumber` | `int` | Count of dots in the busy indicator. |
| `animationDuration` | `int` | Length of one animation cycle in milliseconds. |
| `reversed` | `bool` | Reverses the direction of the dot sequence. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setRunning(bool value)` | Whether the busy animation is running. |
| `setColor(QColor value)` | The color used to draw this item's foreground, fill or effect. |
| `setBarWidth(int value)` | Width of the progress or busy track in pixels. |
| `setBarHeight(int value)` | Height of the progress or busy track in pixels. |
| `setIndicatorNumber(int value)` | Count of dots in the busy indicator. |
| `setAnimationDuration(int ms)` | Length of one animation cycle in milliseconds. |
| `setReversed(bool value)` | Reverses the direction of the dot sequence. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBusyBar {
    running: true
    barWidth: 150
    indicatorNumber: 5
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBusyBar(parent);
control->setBarWidth(150);
control->setIndicatorNumber(5);
control->setRunning(true);
```

Bind running to the actual busy state so the animation stops when the operation finishes.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBusyBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
