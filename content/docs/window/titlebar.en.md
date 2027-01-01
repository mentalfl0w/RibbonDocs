---
linkTitle: RibbonTitleBar
title: Ribbon title bar
type: docs
weight: 60
---

## 1 Overview

Hosts window actions, appearance switches and application shortcuts.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `title` | `string` | Title shown for this item. |
| `showPinBtn` | `bool` | Shows the pin action in the title bar. |
| `showStyleSwitch` | `bool` | Shows the Classic and Modern style switch. |
| `showDarkmodeBtn` | `bool` | Shows the theme toggle in the title bar. |
| `leftContent` | `alias` | Container or layout for items on the left. |
| `rightContent` | `alias` | Container or layout for items on the right. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setShowPinBtn(bool visible)` | Shows the pin action in the title bar. |
| `setShowStyleSwitch(bool visible)` | Shows the Classic and Modern style switch. |
| `setShowDarkmodeBtn(bool visible)` | Shows the theme toggle in the title bar. |
| `leftContent()` | Container or layout for items on the left. |
| `rightContent()` | Container or layout for items on the right. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTitleBar {
    title: qsTr("Editor")
    showDarkmodeBtn: true
    showStyleSwitch: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTitleBar(parent);
control->setShowDarkmodeBtn(true);
control->setShowStyleSwitch(true);
```

RibbonWindow creates a title bar. In a native window, set the caption on the window with setWindowTitle().

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTitleBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
