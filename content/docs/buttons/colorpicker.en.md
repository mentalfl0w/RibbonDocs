---
linkTitle: RibbonColorPicker
title: Color picker
type: docs
weight: 140
---

## 1 Overview

Combines theme and standard swatches with an expandable RGBA editor.

- Parent classes: QML `Rectangle`, Widgets `QWidget`.

![Color picker in RibbonUIAPP, QML left and Widgets right](/imgs/components/color-picker.webp)

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `currentColor` | `color` | The current color selection. |
| `colors` | `alias` | Custom list of colors used by the component. |
| `expanded` | `bool` | Whether the channel editor is expanded. |
| `activated(color)` | `signal` | Emitted when the user selects or activates a value. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setCurrentColor(const QColor &color)` | The current color selection. |
| `setExpanded(bool expanded)` | Whether the channel editor is expanded. |
| `isExpanded()` | Returns whether the channel editor is expanded. |
| `swatchPicker()` | Accesses the embedded palette to customize its swatches. |
| `activated(QColor)` | Emitted when the user selects or activates a value. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonColorPicker {
    currentColor: "#156082"
    expanded: true
    onActivated: function(color) { console.log(color) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonColorPicker(parent);
control->setCurrentColor(QColor("#156082"));
control->setExpanded(true);
```

Expand More Colors to edit individual channels. Alpha uses the same 0–255 range as RGB.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonColorPicker.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)

Related components · [`RibbonSwatchColorPicker`]({{< relref "/docs/buttons/swatchcolorpicker" >}})
