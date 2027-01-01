---
linkTitle: RibbonSwatchColorPicker
title: Swatch color picker
type: docs
weight: 130
---

## 1 Overview

Selects a color from a configurable grid of swatches.

- Parent classes: QML `Grid`, Widgets `QWidget`.

![Swatch color picker in RibbonUIAPP, QML left and Widgets right](/imgs/components/swatches.webp)

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `colors` | `var` | Custom list of colors used by the component. |
| `currentColor` | `color` | The current color selection. |
| `activated(color)` | `signal` | Emitted when the user selects or activates a value. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setColors(const QList<QColor> &colors)` | Custom list of colors used by the component. |
| `setCurrentColor(const QColor &color)` | The current color selection. |
| `currentColorChanged(QColor)` | Emitted when the selected color changes. |
| `activated(QColor)` | Emitted when the user selects or activates a value. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSwatchColorPicker {
    colors: ["#156082", "#e97132", "#4ea72e"]
    currentColor: "#156082"
    onActivated: function(color) { console.log(color) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSwatchColorPicker(parent);
control->setColors({QColor("#156082"), QColor("#e97132"), QColor("#4ea72e")});
control->setCurrentColor(QColor("#156082"));
```

Use currentColor for state and activated when only user selections should trigger an action.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonSwatchColorPicker.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)
