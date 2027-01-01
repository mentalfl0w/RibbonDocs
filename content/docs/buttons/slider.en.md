---
linkTitle: RibbonSlider
title: Slider
type: docs
weight: 100
---

## 1 Overview

Adjusts a value along a track, with optional step controls.

- Parent classes: QML `Item`, Widgets `QSlider`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `value` | `alias` | Current numeric value; use the range described in the example. |
| `horizontal` | `bool` | Chooses horizontal rather than vertical orientation when true. |
| `showButton` | `bool` | Shows the step buttons next to the track. |
| `showTooltip` | `bool` | Enables the component's tooltip. |
| `showFilledColor` | `bool` | Shows the filled portion of the slider track. |
| `slideWidth` | `int` | Length of the slider track. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setValue(int)` | Current numeric value; use the range described in the example. |
| `setRange(int, int)` | Sets the minimum and maximum accepted values. |
| `setOrientation(Qt::Orientation)` | Horizontal or vertical orientation. |
| `setShowButton(bool show)` | Shows the step buttons next to the track. |
| `setShowTooltip(bool show)` | Enables the component's tooltip. |
| `setSlideWidth(int width)` | Length of the slider track. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSlider {
    slideWidth: 160
    value: 50
    showButton: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSlider(parent);
control->setRange(0, 100);
control->setValue(50);
control->setShowButton(true);
control->setSlideWidth(160);
```

The QML slider uses integer steps from 0 to 100. Set the same range in Widgets when sharing a value between the two.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSlider.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
