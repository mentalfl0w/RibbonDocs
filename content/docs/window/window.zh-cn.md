---
linkTitle: RibbonWindow
title: 功能区窗口
type: docs
weight: 80
---

## 1 概述

把标题栏、功能区、内容、通知和状态栏组合成一个顶层窗口。

- 父类：QML 为 `Window`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `titleBar` | `alias` | 访问窗口的标题栏。 |
| `tabBar` | `var` | 与窗口关联的功能区页签栏实例。 |
| `viewItems` | `var` | 窗口中指定的主内容视图。 |
| `messageBar` | `var` | 取得或设置通知区域。 |
| `bottomBar` | `var` | 取得或设置状态栏。 |
| `comfirmedQuit` | `bool` | 关闭窗口时是否要求确认。 |
| `showWindow()` | `function` | 通过组件库的窗口管理接口打开窗口。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `titleBar()` | 访问窗口的标题栏。 |
| `setTabBar(RibbonTabBar *tabs)` | 取得或设置功能区页签栏。 |
| `setView(QWidget *view)` | 指定的内容视图或底层视图对象。 |
| `setMessageBar(QWidget *bar)` | 取得或设置通知区域。 |
| `setBottomBar(RibbonBottomBar *statusBar)` | 取得或设置状态栏。 |
| `setConfirmedQuit(bool ask)` | 关闭窗口时是否要求确认。 |
| `showWindow()` | 通过组件库的窗口管理接口打开窗口。 |

## 3 示例代码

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

Qt Quick 属性 comfirmedQuit 沿用既有拼写。原生端使用 setConfirmedQuit()。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonWindow.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

相关组件 · [`RibbonTabBar`]({{< relref "/docs/window/tabbar" >}}) · [`RibbonTitleBar`]({{< relref "/docs/window/titlebar" >}}) · [`RibbonMessageBarGroup`]({{< relref "/docs/overlays/messagebargroup" >}})
