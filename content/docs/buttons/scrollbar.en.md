---
linkTitle: RibbonScrollBar
title: Scroll bar
type: docs
weight: 110
---

## 1 Overview

Lets the user scroll a view by dragging a thumb.

- Parent classes: QML `ScrollBar`, Widgets `QScrollBar`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `position` | `real` | Scroll thumb position relative to the content. |
| `size` | `real` | Visible proportion of the scrollable content. |
| `active` | `bool` | Shows the indicator in its active state. |
| `orientation` | `enum` | Horizontal or vertical orientation. |
| `policy` | `enum` | Controls when the scroll bar is visible. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setValue(int)` | Current numeric value; use the range described in the example. |
| `setPageStep(int)` | Page step used when scrolling along the native bar. |
| `setOrientation(Qt::Orientation)` | Horizontal or vertical orientation. |
| `setAlwaysOn(bool show)` | Keeps the native scrollbar visible. |
| `valueChanged(int)` | Emitted when the stored value changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonScrollBar {
    orientation: Qt.Vertical
    policy: ScrollBar.AsNeeded
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonScrollBar(parent);
control->setOrientation(Qt::Vertical);
control->setAlwaysOn(false);
```

Attach ScrollBar.vertical to a Flickable in QML. Install the native bar on the scroll area with setVerticalScrollBar().

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonScrollBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
