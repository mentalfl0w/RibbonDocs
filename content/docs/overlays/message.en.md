---
linkTitle: RibbonMessage
title: Message bubble
type: docs
weight: 10
---

## 1 Overview

Displays one message with its sender and bubble content.

- Parent classes: QML `Rectangle`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `senderText` | `string` | Sender label displayed next to the message. |
| `dataModel` | `var` | Data used by the message bubble, including its direction. |
| `content` | `alias` | The child items or content definition hosted by the component. |
| `padding` | `real` | Inset between the edge and its content. |
| `fontSize` | `int` | Default size for text inside the message. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setSenderText(const QString &text)` | Sender label displayed next to the message. |
| `setReceived(bool received)` | Whether the bubble represents an incoming message. |
| `setText(const QString &text)` | Visible label or text content. |
| `addContent(QWidget *widget)` | Inserts a custom widget into the message bubble. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageListView {
    width: 300
    height: 160
    delegate: RibbonMessage {
        senderText: qsTr("System")
        dataModel: model
        RibbonText { text: model.text; viewOnly: true }
    }
    Component.onCompleted: messageModel.append({ text: qsTr("Ready"), recieved: true })
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessage(parent);
control->setSenderText(QObject::tr("System"));
control->setReceived(true);
control->setText(QObject::tr("Ready"));
```

Use RibbonMessageListView to manage a sequence of bubbles.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessage.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
