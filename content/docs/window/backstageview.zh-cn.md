---
linkTitle: RibbonBackStageView
title: 后台视图
type: docs
weight: 120
---

## 1 概述

打开包含侧边导航的设置或文件界面。

- 父类：QML 为 `Popup`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `showBackBtn` | `bool` | 是否显示后台导航的返回按钮。 |
| `backText` | `string` | 返回按钮文字。 |
| `blurEnabled` | `bool` | 在表面支持时启用背景模糊。 |
| `backBtnClicked()` | `signal` | 点击返回按钮时发出。 |
| `show()` | `function` | 显示视图。 |
| `hide()` | `function` | 隐藏视图。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `addItem(RibbonBackStageMenuItem *item, QWidget *page, MenuItemLocation section = Body)` | 向容器注册一项。 |
| `addPage(const QString &text, QWidget *page, MenuItemLocation section = Body)` | 向导航容器注册页面。 |
| `setPage(int index)` | 用从 0 开始的索引切换页面。 |
| `setShowBackBtn(bool visible)` | 是否显示后台导航的返回按钮。 |
| `setBlurEnabled(bool visible)` | 在表面支持时启用背景模糊。 |
| `open()` | 打开浮层、菜单、引导或视图。 |
| `dismiss()` | 关闭当前显示的界面。 |

## 3 示例代码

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

用 Head、Body、Tail 区分菜单分区，通过功能区的设置入口打开视图。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageView.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)

相关组件 · [`RibbonBackStageMenuItem`]({{< relref "/docs/window/backstagemenuitem" >}}) · [`RibbonBackStagePage`]({{< relref "/docs/window/backstagepage" >}})
