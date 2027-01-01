---
linkTitle: RibbonColorPicker
title: 颜色选择器
type: docs
weight: 140
---

## 1 概述

组合主题色和标准色，并可展开编辑 RGBA 数值。

- 父类：QML 为 `Rectangle`，Widgets 为 `QWidget`。

![RibbonUIAPP 中的颜色选择器，左为 QML，右为 Widgets](/imgs/components/color-picker.webp)

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `currentColor` | `color` | 当前选中的颜色。 |
| `colors` | `alias` | 该组件使用的自定义颜色列表。 |
| `expanded` | `bool` | 通道编辑区是否展开。 |
| `activated(color)` | `signal` | 用户选取或激活某个值时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setCurrentColor(const QColor &color)` | 当前选中的颜色。 |
| `setExpanded(bool expanded)` | 通道编辑区是否展开。 |
| `isExpanded()` | 返回通道编辑区是否展开。 |
| `swatchPicker()` | 访问内置色板以修改可选色。 |
| `activated(QColor)` | 用户选取或激活某个值时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonColorPicker {
    currentColor: "#156082"
    expanded: true
    onActivated: function(color) { console.log(color) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonColorPicker(parent);
control->setCurrentColor(QColor("#156082"));
control->setExpanded(true);
```

展开更多颜色可逐通道编辑数值，Alpha 与 RGB 一样采用 0–255。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonColorPicker.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)

相关组件 · [`RibbonSwatchColorPicker`]({{< relref "/docs/buttons/swatchcolorpicker" >}})
