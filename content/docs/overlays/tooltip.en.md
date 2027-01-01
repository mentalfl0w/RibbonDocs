---
linkTitle: RibbonToolTip
title: Tooltip
type: docs
weight: 80
---

## 1 Overview

Shows a short explanation beside a control.

- Parent classes: QML `ToolTip`, Widgets `QLabel`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `visible` | `bool` | Controls whether the element is shown. |
| `delay` | `int` | Time before showing the tooltip, in milliseconds. |
| `timeout` | `int` | Time until the tooltip hides, in milliseconds. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `delay` | Time before showing the tooltip, in milliseconds. |
| `attach(QWidget *widget)` | Attaches tooltip behavior to a widget. |
| `showAt(const QPoint &globalPosition)` | Shows the tooltip at a global point. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonToolTip {
    text: qsTr("Save document")
    delay: 500
}
```

### 3.2 Widgets

Here parent is the widget to which the tooltip is attached.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonToolTip(parent);
control->setText(QObject::tr("Save document"));
control->delay = 500;
control->attach(parent);
```

Use a short action label or describe the behavior when the icon alone is ambiguous.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonToolTip.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
