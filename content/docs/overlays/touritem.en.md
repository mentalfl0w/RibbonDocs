---
linkTitle: RibbonTourItem
title: Guided tour step
type: docs
weight: 120
---

## 1 Overview

Associates a title and explanation with one control highlighted by the tour.

- Parent classes: QML `RibbonObject`, Widgets `QObject`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `title` | `string` | Title shown for this item. |
| `text` | `string` | Visible label or text content. |
| `target` | `var` | The control or surface used as the target. |
| `enterFunc` | `var` | Callback invoked on entering the step. |
| `exitFunc` | `var` | Callback invoked on leaving the step. |
| `propertiesUpdated()` | `signal` | Emitted after step or menu data changes. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTitle(const QString &title)` | Title shown for this item. |
| `setText(const QString &text)` | Visible label or text content. |
| `setTarget(QWidget *target)` | The control or surface used as the target. |
| `entered()` | Emitted when entering the step. |
| `exited()` | Emitted when leaving the step. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTourItem {
    title: qsTr("Save")
    text: qsTr("Save the document here.")
}
```

### 3.2 Widgets

Assign the existing target widget and then add the step to a RibbonTour.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTourItem(parent);
control->setTitle(QObject::tr("Save"));
control->setText(QObject::tr("Save the document here."));
control->setTarget(parent);
```

Set target to a control with a visible geometry before that step opens.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTourItem.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
