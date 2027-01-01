---
linkTitle: RibbonWindow
title: Ribbon window
type: docs
weight: 80
---

## 1 Overview

Combines a title bar, ribbon, content view, notifications and status bar in one top-level window.

- Parent classes: QML `Window`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `titleBar` | `alias` | Accesses the window's title bar. |
| `tabBar` | `var` | The tab bar instance associated with the window. |
| `viewItems` | `var` | The window's assigned main content view. |
| `messageBar` | `var` | Gets or installs the notification area. |
| `bottomBar` | `var` | Gets or installs the status bar. |
| `comfirmedQuit` | `bool` | Whether closing the window requests confirmation. |
| `showWindow()` | `function` | Opens an application window using the library's window management API. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `titleBar()` | Accesses the window's title bar. |
| `setTabBar(RibbonTabBar *tabs)` | Gets or installs the ribbon navigation. |
| `setView(QWidget *view)` | The assigned or underlying content view. |
| `setMessageBar(QWidget *bar)` | Gets or installs the notification area. |
| `setBottomBar(RibbonBottomBar *statusBar)` | Gets or installs the status bar. |
| `setConfirmedQuit(bool ask)` | Whether closing the window requests confirmation. |
| `showWindow()` | Opens an application window using the library's window management API. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonWindow {
    width: 900
    height: 600
    visible: true
    title: qsTr("Editor")
    RibbonTabBar {
        RibbonTabPage {
            title: qsTr("Home")
            RibbonTabGroup { width: 150; text: qsTr("Editing") }
        }
    }
    RibbonView { isMainView: true }
    RibbonBottomBar {}
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonWindow;
control->setWindowTitle(QObject::tr("Editor"));
control->resize(900, 600);
auto *tabs = new RibbonUIWidget::RibbonTabBar(control);
auto *home = new RibbonUIWidget::RibbonTabPage(tabs);
home->setTitle(QObject::tr("Home"));
tabs->addPage(home);
control->setTabBar(tabs);
control->setView(new RibbonUIWidget::RibbonView(control));
control->show();
```

The Qt Quick name comfirmedQuit keeps its existing spelling. The native setter is setConfirmedQuit().

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonWindow.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

Related components · [`RibbonTabBar`]({{< relref "/docs/window/tabbar" >}}) · [`RibbonTitleBar`]({{< relref "/docs/window/titlebar" >}}) · [`RibbonMessageBarGroup`]({{< relref "/docs/overlays/messagebargroup" >}})
