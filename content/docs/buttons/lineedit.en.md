---
linkTitle: RibbonLineEdit
title: Single-line input
type: docs
weight: 60
---

## 1 Overview

Edits a single line of text with an optional leading icon and clear button.

- Parent classes: QML `TextField`, Widgets `QLineEdit`.

[Gallery preview for this group]({{< relref "/docs/buttons#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `placeholderText` | `string` | Hint shown when the field is empty. |
| `iconSource` | `int` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `showClearBtn` | `bool` | Shows the button that clears the current input. |
| `commit()` | `signal` | Emitted on the component's confirmation action. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setPlaceholderText(const QString &)` | Hint shown when the field is empty. |
| `setIconSource(int value)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `setShowClearBtn(bool enabled)` | Shows the button that clears the current input. |
| `commit()` | Emitted on the component's confirmation action. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonLineEdit {
    placeholderText: qsTr("Search")
    showClearBtn: true
    onCommit: console.log(text)
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonLineEdit(parent);
control->setPlaceholderText(QObject::tr("Search"));
control->setShowClearBtn(true);
```

Use commit for confirmed input and textChanged for updates while typing.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonLineEdit.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
