---
linkTitle: RibbonTabBar
title: 功能区页签栏
type: docs
weight: 40
---

## 1 概述

管理功能区页、页签按钮和右侧工具栏。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `content` | `alias` | 由组件承载的子项或内容定义。 |
| `rightToolBar` | `alias` | 右侧命令区域或其布局。 |
| `folded` | `bool` | 功能区内容或通知列表是否收起。 |
| `count` | `alias` | 页数。 |
| `showSettingsBtn` | `bool` | 是否显示功能区设置入口。 |
| `setPage()` | `function` | 用从 0 开始的索引切换页面。 |
| `addPage()` | `function` | 向导航容器注册页面。 |
| `settingsBtnClicked()` | `signal` | 点击设置按钮时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `addPage(RibbonTabPage *page, bool highlight = false)` | 向导航容器注册页面。 |
| `setPage(int index)` | 用从 0 开始的索引切换页面。 |
| `setFolded(bool folded)` | 功能区内容或通知列表是否收起。 |
| `rightToolBar()` | 右侧命令区域或其布局。 |
| `setShowSettingsBtn(bool value)` | 是否显示功能区设置入口。 |
| `currentChanged(int)` | 当前页面变化时发出。 |

## 3 示例代码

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

需要让通知栏随功能区联动时，将它装入 RibbonWindow。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

相关组件 · [`RibbonTabPage`]({{< relref "/docs/window/tabpage" >}}) · [`RibbonTabGroup`]({{< relref "/docs/window/tabgroup" >}})
