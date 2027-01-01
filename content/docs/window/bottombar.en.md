---
linkTitle: RibbonBottomBar
title: Ribbon bottom bar
type: docs
weight: 70
---

## 1 Overview

Organizes status text and compact actions at the bottom of the window.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `leftContent` | `alias` | Container or layout for items on the left. |
| `rightContent` | `alias` | Container or layout for items on the right. |
| `showVersion` | `bool` | Shows the library version label. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `leftContent()` | Container or layout for items on the left. |
| `rightContent()` | Container or layout for items on the right. |
| `setShowVersion(bool visible)` | Shows the library version label. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBottomBar {
    showVersion: false
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBottomBar(parent);
control->setShowVersion(false);
```

Use the left and right content areas to keep application status separate from view actions.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBottomBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
