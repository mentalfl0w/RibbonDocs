---
linkTitle: RibbonThemeCenter
title: 主题中心
type: docs
weight: 10
---

## 1 概述

提供一个用于调整主题色和窗口边框的设置面板。

- 父类：QML 为 `Column`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `showWindowBorder` | `bool` | 是否在主题编辑器显示窗口边框设置。 |
| `colors` | `var` | QML 编辑器展示的主题色字段。 |
| `hex` | `string` | 编辑输入框使用的十六进制颜色文本。 |
| `presets` | `var` | 主题编辑器提供的预设颜色。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setShowWindowBorder(bool visible)` | 是否在主题编辑器显示窗口边框设置。 |
| `resetColors()` | 重置自定义主题色。 |
| `configurationChanged()` | 原生主题编辑器修改配置时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonThemeCenter {
    showWindowBorder: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonThemeCenter(parent);
control->setShowWindowBorder(true);
```

可把面板放在应用设置中，主题改动会作用于同一主题范围内的其他控件。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonThemeCenter.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonwidgettheme.h)
