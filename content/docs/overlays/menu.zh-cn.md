---
linkTitle: RibbonMenu
title: 菜单
type: docs
weight: 40
---

## 1 概述

在随主题变化的弹出菜单中收集命令。

- 父类：QML 为 `Menu`，Widgets 为 `QMenu`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 此项显示的标题。 |
| `bgColor` | `string` | 背景填充颜色。 |
| `isDarkMode` | `bool` | 控制组件是否采用深色外观。 |
| `open()` | `function` | 打开浮层、菜单、引导或视图。 |
| `close()` | `function` | 关闭浮层或菜单。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTitle(const QString &)` | 此项显示的标题。 |
| `addAction(QAction *)` | 向菜单添加或创建 QAction。 |
| `addSeparator()` | 向菜单加入标准原生分隔线。 |
| `popup(const QPoint &, QAction * = nullptr)` | 在屏幕指定位置显示原生菜单。 |
| `exec()` | 同步显示菜单并返回选中的操作。 |

## 3 示例代码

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

菜单可由按钮或光标位置打开，用一个菜单操作对应一条命令。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenu.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
