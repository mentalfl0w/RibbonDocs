---
linkTitle: RibbonPopupDialog
title: Decision dialog
type: docs
weight: 100
---

## 1 Overview

Prompts for a decision with a title, message and configurable buttons.

- Parent classes: QML `RibbonPopup`, Widgets `RibbonPopup`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `title` | `string` | Title shown for this item. |
| `message` | `string` | Body text shown in the dialog. |
| `buttonFlags` | `int` | Bit flags selecting which of the three dialog actions appear. |
| `neutralText` | `string` | Text of the neutral action. |
| `negativeText` | `string` | Text of the negative action. |
| `positiveText` | `string` | Text of the positive action. |
| `positiveClicked()` | `signal` | Emitted when the positive action is clicked. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTitle(const QString &title)` | Title shown for this item. |
| `setMessage(const QString &message)` | Body text shown in the dialog. |
| `setButtonFlags(int buttons)` | Bit flags selecting which of the three dialog actions appear. |
| `setNeutralText(const QString &text)` | Text of the neutral action. |
| `setNegativeText(const QString &text)` | Text of the negative action. |
| `setPositiveText(const QString &text)` | Text of the positive action. |
| `positiveClicked()` | Emitted when the positive action is clicked. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    RibbonButton {
        text: qsTr("Save")
        onClicked: confirmation.open()
    }
    RibbonPopupDialog {
        id: confirmation
        title: qsTr("Save changes?")
        message: qsTr("Your edits are ready to save.")
        positiveText: qsTr("Save")
        onPositiveClicked: console.log("Save confirmed")
    }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPopupDialog(parent);
control->setTitle(QObject::tr("Save changes?"));
control->setMessage(QObject::tr("Your edits are ready to save."));
control->setPositiveText(QObject::tr("Save"));
```

Connect the button signal before opening the dialog, then perform the action from the signal handler.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPopupDialog.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
