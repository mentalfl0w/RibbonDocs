---
linkTitle: RibbonTextEdit
title: Multiline input
type: docs
weight: 70
---

## 1 Overview

Edits longer plain text in a scrollable field.

- Parent classes: QML `Item`, Widgets `QPlainTextEdit`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `alias` | Visible label or text content. |
| `placeholderText` | `alias` | Hint shown when the field is empty. |
| `readOnly` | `alias` | Prevents editing the current text or value. |
| `showClearBtn` | `alias` | Shows the button that clears the current input. |
| `iconSource` | `alias` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `maxHeight` | `int` | Maximum height for the multiline field. |
| `commit()` | `signal` | Emitted on the component's confirmation action. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPlainText(const QString &)` | The plain text held by the editor. |
| `setPlaceholderText(const QString &)` | Hint shown when the field is empty. |
| `setReadOnly(bool)` | Prevents editing the current text or value. |
| `setShowClearBtn(bool show)` | Shows the button that clears the current input. |
| `setIconSource(int code)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `commit()` | Emitted on the component's confirmation action. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTextEdit {
    width: 240
    placeholderText: qsTr("Add a note")
    showClearBtn: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTextEdit(parent);
control->setPlaceholderText(QObject::tr("Add a note"));
control->setShowClearBtn(true);
```

QML exposes text directly. Native Widgets uses QPlainTextEdit's plain text API.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTextEdit.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
