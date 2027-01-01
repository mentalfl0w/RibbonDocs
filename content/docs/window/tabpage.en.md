---
linkTitle: RibbonTabPage
title: Ribbon page
type: docs
weight: 30
---

## 1 Overview

Hosts the horizontally arranged groups belonging to one tab.

- Parent classes: QML `Item`, Widgets `QScrollArea`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `title` | `string` | Title shown for this item. |
| `content` | `Component` | The child items or content definition hosted by the component. |
| `delegateList` | `var` | Definitions of the groups to load for the page. |
| `preloadDelay` | `int` | Delay in milliseconds before preloading neighbour pages. |
| `animationsActive` | `bool` | Whether the page should run its animations. |
| `getItem()` | `function` | Returns the group at the given index once available. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTitle(const QString &title)` | Title shown for this item. |
| `addGroup(QWidget *group)` | Adds a group that the page retains. |
| `addGroupFactory(Factory factory)` | Registers a factory for a lazily created group. |
| `setPreloadDelay(int ms)` | Delay in milliseconds before preloading neighbour pages. |
| `animationsActive()` | Whether the page should run its animations. |
| `getItem(int index)` | Returns the group at the given index once available. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabPage {
    title: qsTr("Home")
    RibbonTabGroup { width: 150; text: qsTr("Editing") }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabPage(parent);
control->setTitle(QObject::tr("Home"));
auto *group = new RibbonUIWidget::RibbonTabGroup(control);
group->setText(QObject::tr("Editing"));
control->addGroup(group);
```

Declare the groups as child components in QML. Native groups added directly retain their state, while factory groups can be released off screen.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabPage.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
