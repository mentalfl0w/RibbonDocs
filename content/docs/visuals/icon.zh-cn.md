---
linkTitle: RibbonIcon
title: 功能区图标
type: docs
weight: 40
---

## 1 概述

绘制 Ribbon 图标集中的字形。

- 父类：QML 为 `Text`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `iconSource` | `int` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `iconSourceFilled` | `int` | 使用实心样式时所取的备用字形。 |
| `iconSize` | `int` | 图标大小，单位为像素。 |
| `filled` | `bool` | 有实心字形时是否使用实心字形。 |
| `color` | `color` | 绘制此项前景、填充或效果所用的颜色。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setIconSource(int value)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `setIconSourceFilled(int value)` | 使用实心样式时所取的备用字形。 |
| `setIconSize(int value)` | 图标大小，单位为像素。 |
| `setFilled(bool value)` | 有实心字形时是否使用实心字形。 |
| `setColor(QColor value)` | 绘制此项前景、填充或效果所用的颜色。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonIcon {
    iconSource: RibbonIcons.Save
    iconSize: 20
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>
#include <RibbonUICore/ribbonicons.h>

auto *control = new RibbonUIWidget::RibbonIcon(parent);
control->setIconSource(RibbonUICore::codepoint(RibbonUICore::Icon::Save));
control->setIconSize(20);
```

当空心与实心图标的字形编号不同时，可显式指定实心编号。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonIcon.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
