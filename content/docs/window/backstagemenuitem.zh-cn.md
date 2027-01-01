---
linkTitle: RibbonBackStageMenuItem
title: 后台菜单项
type: docs
weight: 110
---

## 1 概述

定义用于切换页面或执行命令的后台入口。

- 父类：QML 为 `RibbonObject`，Widgets 为 `QAbstractButton`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `menuText` | `string` | 后台导航内显示的文字。 |
| `type` | `var` | 该菜单项所属分区，取 Head、Body 或 Tail。 |
| `sourceComponent` | `var` | 作为页面加载的内联 QML 组件。 |
| `sourceUrl` | `var` | 待加载 QML 页面的 URL。 |
| `sourceArgs` | `var` | 传给被加载页面的属性。 |
| `clickOnly` | `bool` | 激活时执行命令，保留当前页面。 |
| `clickFunc` | `var` | 仅执行命令的菜单项使用的回调。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setClickOnly(bool value)` | 激活时执行命令，保留当前页面。 |
| `clicked(bool)` | 点击控件时发出。 |

## 3 示例代码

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

开启 clickOnly 后，该项作为命令使用。Qt Quick 提供 clickFunc，Widgets 连接 clicked。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageMenuItem.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
