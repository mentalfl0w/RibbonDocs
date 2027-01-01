---
linkTitle: RibbonMenu
title: Menu
type: docs
weight: 40
---

## 1 Overview

Collects transient commands in a themed popup menu.

- Parent classes: QML `Menu`, Widgets `QMenu`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `title` | `string` | Title shown for this item. |
| `bgColor` | `string` | Background fill color. |
| `isDarkMode` | `bool` | Controls the component's dark appearance. |
| `open()` | `function` | Opens the popup, menu, tour or view. |
| `close()` | `function` | Closes the popup or menu. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTitle(const QString &)` | Title shown for this item. |
| `addAction(QAction *)` | Adds a QAction or creates one for the menu. |
| `addSeparator()` | Adds a standard native menu separator. |
| `popup(const QPoint &, QAction * = nullptr)` | Shows the native menu at a position on screen. |
| `exec()` | Runs the menu synchronously and returns the chosen action. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMenu {
    title: qsTr("Edit")
    RibbonMenuItem { text: qsTr("Copy") }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMenu(parent);
control->setTitle(QObject::tr("Edit"));
control->addAction(QObject::tr("Copy"));
```

Show the menu from a button or at the cursor. Use a menu action for a single command.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenu.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
