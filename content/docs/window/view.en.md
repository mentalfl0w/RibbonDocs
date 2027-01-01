---
linkTitle: RibbonView
title: Ribbon content view
type: docs
weight: 50
---

## 1 Overview

Provides a themed content surface below the ribbon.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `content` | `alias` | The child items or content definition hosted by the component. |
| `spacing` | `int` | Space between content items in pixels. |
| `bgColor` | `alias` | Background fill color. |
| `bgVisible` | `alias` | Whether the background is painted. |
| `isMainView` | `bool` | Uses the view as the window's main surface for style and layout. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `contentLayout()` | The native layout used to add child controls. |
| `setSpacing(int value)` | Space between content items in pixels. |
| `setBackgroundColor(QColor color)` | Background fill color. |
| `setBackgroundVisible(bool show)` | Whether the background is painted. |
| `setBorderFix(int top, int bottom)` | Adjusts the painted top and bottom edges to align with adjacent components. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonView {
    spacing: 12
    RibbonText { text: qsTr("Ready"); viewOnly: true }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonView(parent);
control->setSpacing(12);
auto *label = new RibbonUIWidget::RibbonText(control);
label->setText(QObject::tr("Ready"));
control->contentLayout()->addWidget(label);
```

Use RibbonPaperView when the content should sit inside a page of a defined size.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonView.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
