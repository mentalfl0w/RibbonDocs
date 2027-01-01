---
linkTitle: RibbonBackStageMenuItem
title: Backstage menu entry
type: docs
weight: 110
---

## 1 Overview

Describes an entry that switches to a page or runs an action.

- Parent classes: QML `RibbonObject`, Widgets `QAbstractButton`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `menuText` | `string` | Text shown in the backstage navigation. |
| `type` | `var` | Head, Body or Tail location in the menu. |
| `sourceComponent` | `var` | Inline QML component to load for the page. |
| `sourceUrl` | `var` | URL of the QML page to load. |
| `sourceArgs` | `var` | Properties passed to the loaded page. |
| `clickOnly` | `bool` | Runs the command without changing the selected page. |
| `clickFunc` | `var` | Callback for a command-only entry. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `setClickOnly(bool value)` | Runs the command without changing the selected page. |
| `clicked(bool)` | Emitted when the control is clicked. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStageMenuItem {
    menuText: qsTr("Settings")
    type: RibbonBackStageView.MenuItemLocation.Body
    sourceComponent: Component { RibbonBackStagePage { pageName: qsTr("Settings") } }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStageMenuItem(parent);
control->setText(QObject::tr("Settings"));
control->setClickOnly(false);
```

With clickOnly enabled, the entry acts as a command. In Qt Quick provide clickFunc, or connect clicked in Widgets.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageMenuItem.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
