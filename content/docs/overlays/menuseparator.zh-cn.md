---
linkTitle: RibbonMenuSeparator
title: 菜单分隔线
type: docs
weight: 60
---

## 1 概述

分隔菜单中的操作组。

- 父类：QML 为 `MenuSeparator`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `color` | `string` | 绘制此项前景、填充或效果所用的颜色。 |
| `isDarkMode` | `bool` | 控制组件是否采用深色外观。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setVisible(bool)` | 控制元素是否显示。 |
| `setFixedHeight(int)` | 设置分隔线的固定高度。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMenuSeparator {
    color: RibbonTheme.palette.line
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMenuSeparator(parent);
```

QML 把它放在两个菜单项之间。原生 QMenu 的标准分隔线用 addSeparator()。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenuSeparator.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
