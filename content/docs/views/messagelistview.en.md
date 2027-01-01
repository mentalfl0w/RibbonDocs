---
linkTitle: RibbonMessageListView
title: Message history view
type: docs
weight: 40
---

## 1 Overview

Displays a scrolling history of received and sent messages.

- Parent classes: QML `RibbonView`, Widgets `QScrollArea`.

[Gallery preview for this group]({{< relref "/docs/views#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `messageModel` | `alias` | Model holding the list of messages. |
| `delegate` | `alias` | QML component used to draw each message. |
| `autoScrollToBottom` | `bool` | Scrolls to the latest message after additions. |
| `animationTime` | `int` | Duration or delay for the related transition, in milliseconds. |
| `scrollToBottom()` | `function` | Moves to the end of the message list. |
| `scrollToUp()` | `function` | Moves to the beginning of the message list. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `append(const QString &sender, const QString &text, bool received = true)` | Creates and appends a message using sender, text and direction. |
| `addMessage(RibbonMessage *message)` | Adds a prebuilt native message widget. |
| `autoScrollToBottom` | Scrolls to the latest message after additions. |
| `animationTime` | Duration or delay for the related transition, in milliseconds. |
| `scrollToBottom()` | Moves to the end of the message list. |
| `clearMessages()` | Clears the message list or notification queue. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageListView {
    width: 300
    height: 200
    autoScrollToBottom: true
    delegate: RibbonMessage {
        RibbonText { text: model.text; viewOnly: true }
    }
    Component.onCompleted: messageModel.append({ text: qsTr("Ready"), recieved: true })
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageListView(parent);
control->autoScrollToBottom = true;
control->append(QObject::tr("System"), QObject::tr("Ready"), true);
```

The Qt Quick model uses the existing role spelling recieved. The native append method takes received as a bool.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageListView.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

Related components · [`RibbonMessage`]({{< relref "/docs/overlays/message" >}})
