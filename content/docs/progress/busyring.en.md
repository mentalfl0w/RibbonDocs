---
linkTitle: RibbonBusyRing
title: Busy ring
type: docs
weight: 40
---

## 1 Overview

Shows a rotating ring while waiting for work to complete.

- Parent classes: QML `BusyIndicator`, Widgets `RibbonAnimation`.

[Gallery preview for this group]({{< relref "/docs/progress#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `running` | `bool` | Whether the busy animation is running. |
| `radiusLength` | `real` | Controls the circular indicator radius. |
| `radiusWidth` | `real` | Controls the width of the ring strokes. |
| `animationDuration` | `int` | Length of one animation cycle in milliseconds. |
| `clockwise` | `bool` | Runs the busy indicator clockwise when enabled. |
| `reverseColor` | `bool` | Reverses the ring's color progression. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setRunning(bool value)` | Whether the busy animation is running. |
| `setRadiusLength(int value)` | Controls the circular indicator radius. |
| `setRadiusWidth(int value)` | Controls the width of the ring strokes. |
| `setAnimationDuration(int ms)` | Length of one animation cycle in milliseconds. |
| `setClockwise(bool value)` | Runs the busy indicator clockwise when enabled. |
| `setReverseColor(bool value)` | Reverses the ring's color progression. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBusyRing {
    running: true
    radiusLength: 14
    clockwise: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBusyRing(parent);
control->setRadiusLength(14);
control->setClockwise(true);
control->setRunning(true);
```

Use RibbonProgressRing when the task can report a completion fraction.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBusyRing.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
