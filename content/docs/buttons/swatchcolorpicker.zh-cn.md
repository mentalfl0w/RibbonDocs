---
linkTitle: RibbonSwatchColorPicker
title: 主题色板
type: docs
weight: 130
---

## 1 概述

从可配置的色板网格中选择颜色。

- 父类：QML 为 `Grid`，Widgets 为 `QWidget`。

![RibbonUIAPP 中的主题色板，左为 QML，右为 Widgets](/imgs/components/swatches.webp)

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `colors` | `var` | 该组件使用的自定义颜色列表。 |
| `currentColor` | `color` | 当前选中的颜色。 |
| `activated(color)` | `signal` | 用户选取或激活某个值时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setColors(const QList<QColor> &colors)` | 该组件使用的自定义颜色列表。 |
| `setCurrentColor(const QColor &color)` | 当前选中的颜色。 |
| `currentColorChanged(QColor)` | 选中颜色变化时发出。 |
| `activated(QColor)` | 用户选取或激活某个值时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSwatchColorPicker {
    colors: ["#156082", "#e97132", "#4ea72e"]
    currentColor: "#156082"
    onActivated: function(color) { console.log(color) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSwatchColorPicker(parent);
control->setColors({QColor("#156082"), QColor("#e97132"), QColor("#4ea72e")});
control->setCurrentColor(QColor("#156082"));
```

用 currentColor 保存状态，只有用户点选时才需要执行的操作连接 activated。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonSwatchColorPicker.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)
