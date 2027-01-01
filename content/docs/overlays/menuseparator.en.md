---
linkTitle: RibbonMenuSeparator
title: Menu separator
type: docs
weight: 60
---

## 1 Overview

Separates groups of menu actions.

- Parent classes: QML `MenuSeparator`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `color` | `string` | The color used to draw this item's foreground, fill or effect. |
| `isDarkMode` | `bool` | Controls the component's dark appearance. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setVisible(bool)` | Controls whether the element is shown. |
| `setFixedHeight(int)` | Sets the exact height of the separator. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMenuSeparator {
    color: RibbonTheme.palette.line
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMenuSeparator(parent);
```

Declare it between QML menu items. For a standard native QMenu use addSeparator().

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenuSeparator.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
