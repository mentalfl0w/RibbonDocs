---
linkTitle: RibbonText
title: Themed text
type: docs
weight: 50
---

## 1 Overview

Displays themed text with optional selection and editing features.

- Parent classes: QML `TextEdit`, Widgets `QTextEdit`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `viewOnly` | `bool` | Enables display-only presentation. |
| `readOnly` | `bool` | Prevents editing the current text or value. |
| `color` | `color` | The color used to draw this item's foreground, fill or effect. |
| `wrapMode` | `enum` | Controls how text wraps across lines. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setViewOnly(bool value)` | Enables display-only presentation. |
| `setReadOnly(bool)` | Prevents editing the current text or value. |
| `setWordWrapMode(QTextOption::WrapMode)` | Controls wrapping in the native text editor. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonText {
    text: qsTr("Ready")
    viewOnly: true
    font.pixelSize: 14
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonText(parent);
control->setText(QObject::tr("Ready"));
control->setViewOnly(true);
```

Use viewOnly for display text. Configure the inherited editing API when the text should be selectable or editable.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonText.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
