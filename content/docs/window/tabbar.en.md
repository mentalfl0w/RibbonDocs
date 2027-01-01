---
linkTitle: RibbonTabBar
title: Ribbon tab bar
type: docs
weight: 40
---

## 1 Overview

Manages ribbon pages, their tab buttons and the toolbar at the right.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `content` | `alias` | The child items or content definition hosted by the component. |
| `rightToolBar` | `alias` | The content area or layout for the commands at the right. |
| `folded` | `bool` | Whether the ribbon content or notification list is collapsed. |
| `count` | `alias` | Number of pages. |
| `showSettingsBtn` | `bool` | Shows the ribbon settings entry point. |
| `setPage()` | `function` | Selects a page by zero-based index. |
| `addPage()` | `function` | Registers a page with its navigation container. |
| `settingsBtnClicked()` | `signal` | Emitted when the settings button is clicked. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `addPage(RibbonTabPage *page, bool highlight = false)` | Registers a page with its navigation container. |
| `setPage(int index)` | Selects a page by zero-based index. |
| `setFolded(bool folded)` | Whether the ribbon content or notification list is collapsed. |
| `rightToolBar()` | The content area or layout for the commands at the right. |
| `setShowSettingsBtn(bool value)` | Shows the ribbon settings entry point. |
| `currentChanged(int)` | Emitted when the active page changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabBar {
    showSettingsBtn: false
    RibbonTabPage {
        title: qsTr("Home")
        RibbonTabGroup { width: 150; text: qsTr("Editing") }
    }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabBar(parent);
auto *page = new RibbonUIWidget::RibbonTabPage(control);
page->setTitle(QObject::tr("Home"));
control->addPage(page);
control->setShowSettingsBtn(false);
```

Install it in RibbonWindow when using the integrated notification area.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

Related components · [`RibbonTabPage`]({{< relref "/docs/window/tabpage" >}}) · [`RibbonTabGroup`]({{< relref "/docs/window/tabgroup" >}})
