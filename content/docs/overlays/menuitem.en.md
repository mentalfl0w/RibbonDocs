---
linkTitle: RibbonMenuItem
title: Menu item
type: docs
weight: 50
---

## 1 Overview

Represents a command inside a menu, with optional text, icon and checked state.

- Parent classes: QML `MenuItem`, Widgets `RibbonButton`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `string` | Visible label or text content. |
| `iconSource` | `var` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `iconSourceFilled` | `var` | Alternate glyph used when a filled icon is requested. |
| `checkable` | `bool` | Whether activation can toggle the checked state. |
| `showHighlight` | `bool` | Shows the highlight when the menu entry is hovered or selected. |
| `triggered()` | `signal` | Emitted when the menu action is activated. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setIconSource(int glyph)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `setIconSourceFilled(int glyph)` | Alternate glyph used when a filled icon is requested. |
| `setCheckable(bool)` | Whether activation can toggle the checked state. |
| `triggered(bool)` | Emitted when the menu action is activated. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMenuItem {
    text: qsTr("Show grid")
    checkable: true
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMenuItem(parent);
control->setText(QObject::tr("Show grid"));
control->setCheckable(true);
control->setChecked(true);
```

Use RibbonMenu::addAction() for QAction-based commands and RibbonMenuItem for the reusable native button form.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenuItem.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
