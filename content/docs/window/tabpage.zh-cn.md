---
linkTitle: RibbonTabPage
title: 功能区页
type: docs
weight: 30
---

## 1 概述

承载一个页签中的横向功能分组。

- 父类：QML 为 `Item`，Widgets 为 `QScrollArea`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 此项显示的标题。 |
| `content` | `Component` | 由组件承载的子项或内容定义。 |
| `delegateList` | `var` | 页面需要加载的分组定义。 |
| `preloadDelay` | `int` | 预加载相邻页面前的等待时间，单位为毫秒。 |
| `animationsActive` | `bool` | 页面是否适合运行动画。 |
| `getItem()` | `function` | 分组可用时，返回指定索引处的分组。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTitle(const QString &title)` | 此项显示的标题。 |
| `addGroup(QWidget *group)` | 加入由页面持续保留的分组。 |
| `addGroupFactory(Factory factory)` | 注册按需创建分组的工厂。 |
| `setPreloadDelay(int ms)` | 预加载相邻页面前的等待时间，单位为毫秒。 |
| `animationsActive()` | 页面是否适合运行动画。 |
| `getItem(int index)` | 分组可用时，返回指定索引处的分组。 |

## 3 示例代码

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

QML 在页内声明子分组。原生端直接加入的分组会保留状态，通过工厂添加的分组离屏后可释放。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabPage.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
