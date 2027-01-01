---
linkTitle: RibbonSpinBox
title: Spin box
type: docs
weight: 90
---

## 1 Overview

Edits bounded integers with step buttons and optional direct entry.

- Parent classes: QML `SpinBox`, Widgets `QSpinBox`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `from` | `int` | Minimum allowed value. |
| `to` | `int` | Maximum allowed value. |
| `value` | `real` | Current numeric value; use the range described in the example. |
| `stepSize` | `var` | Amount added or subtracted by one step. |
| `editable` | `var` | Enables keyboard entry in the value field. |
| `iconSource` | `int` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `valueModified()` | `signal` | Emitted when user interaction changes the value. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setRange(int, int)` | Sets the minimum and maximum accepted values. |
| `setValue(int)` | Current numeric value; use the range described in the example. |
| `setSingleStep(int)` | Amount added or subtracted by one step. |
| `setReadOnly(bool)` | Prevents editing the current text or value. |
| `setIconSource(int value)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `valueChanged(int)` | Emitted when the stored value changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSpinBox {
    from: 1
    to: 12
    value: 6
    editable: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSpinBox(parent);
control->setRange(1, 12);
control->setValue(6);
```

Use a step size in the same units as the value. Qt Widgets uses native integer QSpinBox semantics.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSpinBox.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)
