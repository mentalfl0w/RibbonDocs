---
linkTitle: RibbonRadioButton
title: Radio button
type: docs
weight: 50
---

## 1 Overview

Selects one option from a mutually exclusive group.

- Parent classes: QML `RadioButton`, Widgets `QRadioButton`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `checked` | `bool` | Whether the control is selected or on. |
| `autoExclusive` | `bool` | Lets sibling buttons participate in exclusive selection. |
| `labelColor` | `color` | Color of the radio button's label. |
| `toggled()` | `signal` | Emitted when the checked state changes. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setChecked(bool)` | Whether the control is selected or on. |
| `setAutoExclusive(bool)` | Lets sibling buttons participate in exclusive selection. |
| `toggled(bool)` | Emitted when the checked state changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonRadioButton {
    text: qsTr("Portrait")
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonRadioButton(parent);
control->setText(QObject::tr("Portrait"));
control->setChecked(true);
```

Give related buttons the same parent, or group them explicitly with ButtonGroup in QML and QButtonGroup in C++.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonRadioButton.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
