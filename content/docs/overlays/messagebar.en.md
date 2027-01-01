---
linkTitle: RibbonMessageBar
title: Message bar
type: docs
weight: 20
---

## 1 Overview

Shows a status message with severity, optional actions and a dismiss control.

- Parent classes: QML `Rectangle`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `type` | `int` | Severity enum for the notification. |
| `text` | `alias` | Visible label or text content. |
| `rounded` | `bool` | Uses rounded corners when enabled. |
| `isMultiline` | `bool` | Allows more than one line of notification text. |
| `externalURL` | `string` | Optional destination link for the notification. |
| `actionALabel` | `string` | Label of the first optional action. |
| `dismissClicked()` | `signal` | Emitted when the user presses the dismiss action. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setType(Type type)` | Selects the kind, location or severity used by the component. |
| `setText(const QString &text)` | Visible label or text content. |
| `setRounded(bool value)` | Uses rounded corners when enabled. |
| `setMultiline(bool value)` | Allows more than one line of notification text. |
| `setExternalURL(const QUrl &url, const QString &label = {})` | Optional destination link for the notification. |
| `setActionALabel(const QString &label)` | Label of the first optional action. |
| `dismissed()` | Emitted after the notification has been dismissed. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageBar {
    type: RibbonMessageBar.Success
    text: qsTr("Saved")
    rounded: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageBar(parent);
control->setType(RibbonUIWidget::RibbonMessageBar::Success);
control->setText(QObject::tr("Saved"));
control->setRounded(true);
```

Pass the severity enum rather than styling the background alone. It gives the message the corresponding icon and colors.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
