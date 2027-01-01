---
linkTitle: RibbonTabButton
title: Ribbon tab button
type: docs
weight: 10
---

## 1 Overview

Selects a ribbon page and can request folding from the tab strip.

- Parent classes: QML `TabButton`, Widgets `QAbstractButton`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `highlight` | `bool` | Enables the accent treatment for this tab. |
| `folded` | `bool` | Whether the ribbon content or notification list is collapsed. |
| `need_fold()` | `signal` | Requests a change to the ribbon folded state. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setHighlighted(bool on)` | Enables the accent treatment for this tab. |
| `setFolded(bool on)` | Whether the ribbon content or notification list is collapsed. |
| `foldRequested(bool)` | Requests a change to the ribbon folded state. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabButton {
    text: qsTr("Home")
    highlight: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabButton(parent);
control->setText(QObject::tr("Home"));
control->setHighlighted(true);
```

Use RibbonTabBar to coordinate the selected and folded states.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabButton.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
