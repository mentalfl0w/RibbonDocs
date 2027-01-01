---
linkTitle: RibbonComboBox
title: Combo box
type: docs
weight: 80
---

## 1 Overview

Chooses one item from a list.

- Parent classes: QML `ComboBox`, Widgets `QComboBox`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `model` | `var` | List or model supplying the available entries. |
| `currentIndex` | `int` | Zero-based index of the current item. |
| `currentText` | `string` | The text of the current selection. |
| `iconSource` | `int` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `componentWidth` | `int` | Width of the combo box control. |
| `componentHeight` | `int` | Height of the combo box control. |
| `activated(int)` | `signal` | Emitted when the user selects or activates a value. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `addItems(const QStringList &)` | Appends a list of display labels to the choice model. |
| `setCurrentIndex(int)` | Zero-based index of the current item. |
| `setIconSource(int code)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `currentIndexChanged(int)` | Emitted when the selected index changes. |
| `activated(int)` | Emitted when the user selects or activates a value. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonComboBox {
    model: [qsTr("Draft"), qsTr("Final")]
    currentIndex: 0
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonComboBox(parent);
control->addItems({QObject::tr("Draft"), QObject::tr("Final")});
control->setCurrentIndex(0);
```

Use activated for a user choice and currentIndexChanged for all selection changes.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonComboBox.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
