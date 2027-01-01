---
linkTitle: RibbonTextBoxMenu
title: Text editing menu
type: docs
weight: 70
---

## 1 Overview

Provides common edit actions for a text input.

- Parent classes: QML `RibbonMenu`, Widgets `RibbonMenu`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `inputItem` | `var` | The target input for editing commands. |
| `open()` | `function` | Opens the popup, menu, tour or view. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setInputItem(QWidget *input)` | The target input for editing commands. |
| `popup(const QPoint &, QAction * = nullptr)` | Shows the native menu at a position on screen. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonLineEdit {
    id: editor
    text: qsTr("Editable text")
    RibbonTextBoxMenu { id: editMenu; inputItem: editor }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTextBoxMenu(parent);
control->setInputItem(new RibbonUIWidget::RibbonLineEdit(parent));
```

Pass the input whose selection and clipboard actions the menu should control.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTextBoxMenu.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
