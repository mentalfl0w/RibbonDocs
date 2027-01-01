---
linkTitle: RibbonMessageBarGroup
title: Message bar group
type: docs
weight: 30
---

## 1 Overview

Queues notifications and switches between compact and expanded presentation.

- Parent classes: QML `RibbonBlur`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `folded` | `alias` | Whether the ribbon content or notification list is collapsed. |
| `animationTime` | `int` | Duration or delay for the related transition, in milliseconds. |
| `messageModel` | `alias` | Model holding the list of messages. |
| `showMessage()` | `function` | Adds a notification with a severity and a text message. |
| `clearMessages()` | `function` | Clears the message list or notification queue. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setFolded(bool folded)` | Whether the ribbon content or notification list is collapsed. |
| `animationTime` | Duration or delay for the related transition, in milliseconds. |
| `showMessage()` | Adds a notification with a severity and a text message. |
| `clearMessages()` | Clears the message list or notification queue. |
| `currentMessage()` | Accesses the notification currently shown in the collapsed group. |
| `countChanged(int)` | Emitted when the notification count changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageBarGroup {
    animationTime: 250
    Component.onCompleted: showMessage(RibbonMessageBar.Success, qsTr("Saved"))
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageBarGroup(parent);
control->animationTime = 250;
control->showMessage(RibbonUIWidget::RibbonMessageBar::Success, QObject::tr("Saved"));
```

In a RibbonWindow, let the window place the group relative to the ribbon.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageBarGroup.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

Related components · [`RibbonMessageBar`]({{< relref "/docs/overlays/messagebar" >}}) · [`RibbonWindow`]({{< relref "/docs/window/window" >}})
