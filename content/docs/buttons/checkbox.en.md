---
linkTitle: RibbonCheckBox
title: Check box
type: docs
weight: 40
---

## 1 Overview

Lets users select or clear independent options.

- Parent classes: QML `Button`, Widgets `QCheckBox`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `checked` | `bool` | Whether the control is selected or on. |
| `textOnLeft` | `bool` | Places the option label on the left. |
| `btnSize` | `int` | Size of the check mark box. |
| `showTooltip` | `bool` | Enables the component's tooltip. |
| `toggled()` | `signal` | Emitted when the checked state changes. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setChecked(bool)` | Whether the control is selected or on. |
| `setTextOnLeft(bool enabled)` | Places the option label on the left. |
| `setCheckedColors(QColor fill, QColor ink = {})` | Sets the fill and optional mark color of the checked checkbox. |
| `toggled(bool)` | Emitted when the checked state changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonCheckBox {
    text: qsTr("Include comments")
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonCheckBox(parent);
control->setText(QObject::tr("Include comments"));
control->setChecked(true);
```

Use a switch for an immediately applied setting when its on and off states should be more prominent.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonCheckBox.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
