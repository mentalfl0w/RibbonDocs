---
linkTitle: RibbonTabGroup
title: Ribbon group
type: docs
weight: 20
---

## 1 Overview

Groups related commands under one caption with an optional launcher.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `text` | `alias` | Visible label or text content. |
| `showBorder` | `alias` | Shows the boundary of the group. |
| `showOpenExternal` | `bool` | Shows the launcher for additional commands. |
| `externalToolTipText` | `alias` | Tooltip text for the launcher. |
| `openExternal()` | `signal` | Emitted when the launcher is activated. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &text)` | Visible label or text content. |
| `setShowBorder(bool value)` | Shows the boundary of the group. |
| `setShowOpenExternal(bool value)` | Shows the launcher for additional commands. |
| `setExternalToolTipText(const QString &text)` | Tooltip text for the launcher. |
| `addWidget(QWidget *widget)` | Adds a child to the group layout. |
| `openExternal()` | Emitted when the launcher is activated. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabGroup {
    width: 150
    text: qsTr("Editing")
    RibbonButton { text: qsTr("Find") }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabGroup(parent);
control->setText(QObject::tr("Editing"));
auto *find = new RibbonUIWidget::RibbonButton(control);
find->setText(QObject::tr("Find"));
control->addWidget(find);
```

Handle openExternal to open additional settings for the group.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabGroup.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
