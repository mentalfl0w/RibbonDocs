---
linkTitle: RibbonBackStageGroup
title: 后台分组
type: docs
weight: 90
---

## 1 概述

在后台页面上组合设置项或文件操作。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `groupName` | `string` | 后台分组标题。 |
| `titleFontSize` | `int` | 标题字号，单位为像素。 |
| `bgColor` | `string` | 背景填充颜色。 |
| `bgRadius` | `real` | 背景圆角半径，单位为像素。 |
| `contentItem` | `alias` | 承载组件子内容的容器。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setGroupName(const QString &text)` | 后台分组标题。 |
| `setTitleFontSize(int size)` | 标题字号，单位为像素。 |
| `setBackground(QColor color, int radius = 0)` | 设置原生背景颜色和可选圆角值。 |
| `contentLayout()` | 用于添加原生子控件的布局。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStageGroup {
    groupName: qsTr("Appearance")
    titleFontSize: 16
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStageGroup(parent);
control->setGroupName(QObject::tr("Appearance"));
control->setTitleFontSize(16);
```

给分组一个能说明其内容的简短标题。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageGroup.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
