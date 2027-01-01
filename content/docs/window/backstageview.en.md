---
linkTitle: RibbonBackStageView
title: Backstage view
type: docs
weight: 120
---

## 1 Overview

Opens a settings or file workspace with navigation down the side.

- Parent classes: QML `Popup`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `showBackBtn` | `bool` | Shows the back control in backstage navigation. |
| `backText` | `string` | Text of the back control. |
| `blurEnabled` | `bool` | Enables background blur if supported for the surface. |
| `backBtnClicked()` | `signal` | Emitted when the back button is clicked. |
| `show()` | `function` | Shows the view. |
| `hide()` | `function` | Hides the view. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `addItem(RibbonBackStageMenuItem *item, QWidget *page, MenuItemLocation section = Body)` | Registers an item in the container. |
| `addPage(const QString &text, QWidget *page, MenuItemLocation section = Body)` | Registers a page with its navigation container. |
| `setPage(int index)` | Selects a page by zero-based index. |
| `setShowBackBtn(bool visible)` | Shows the back control in backstage navigation. |
| `setBlurEnabled(bool visible)` | Enables background blur if supported for the surface. |
| `open()` | Opens the popup, menu, tour or view. |
| `dismiss()` | Dismisses the currently presented interface. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStageView {
    showBackBtn: true
    backText: qsTr("Back")
    RibbonBackStageMenuItem {
        menuText: qsTr("Settings")
        type: RibbonBackStageView.MenuItemLocation.Body
        sourceComponent: Component { RibbonBackStagePage { pageName: qsTr("Settings") } }
    }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStageView(parent);
control->setShowBackBtn(true);
auto *settings = new RibbonUIWidget::RibbonBackStagePage(control);
control->addPage(QObject::tr("Settings"), settings);
```

Use the Head, Body and Tail sections to group entries. Open the view from your ribbon settings action.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageView.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

Related components · [`RibbonBackStageMenuItem`]({{< relref "/docs/window/backstagemenuitem" >}}) · [`RibbonBackStagePage`]({{< relref "/docs/window/backstagepage" >}})
