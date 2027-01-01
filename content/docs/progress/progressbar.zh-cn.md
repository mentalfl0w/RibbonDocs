---
linkTitle: RibbonProgressBar
title: 进度条
type: docs
weight: 10
---

## 1 概述

用横向进度条显示任务完成比例。

- 父类：QML 为 `Item`，Widgets 为 `RibbonAnimation`。

[查看本组组件的展示]({{< relref "/docs/progress#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `value` | `alias` | 当前数值，范围见本页说明。 |
| `indeterminate` | `alias` | 在没有确定完成比例时使用不定进度动效。 |
| `barWidth` | `int` | 进度或忙碌条的宽度，单位为像素。 |
| `barHeight` | `int` | 进度或忙碌条的高度，单位为像素。 |
| `showText` | `bool` | 是否显示指示器旁边或内部的文字。 |
| `text` | `string` | 界面显示的文字或正文。 |
| `textLabelPosition` | `int` | 选择文字相对于进度条摆放的位置。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setValue(qreal value)` | 当前数值，范围见本页说明。 |
| `setIndeterminate(bool value)` | 在没有确定完成比例时使用不定进度动效。 |
| `setBarWidth(int value)` | 进度或忙碌条的宽度，单位为像素。 |
| `setBarHeight(int value)` | 进度或忙碌条的高度，单位为像素。 |
| `setShowText(bool value)` | 是否显示指示器旁边或内部的文字。 |
| `setText(const QString &value)` | 界面显示的文字或正文。 |
| `valueChanged(qreal)` | 存储的数值变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonProgressBar {
    barWidth: 180
    value: 0.65
    showText: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonProgressBar(parent);
control->setBarWidth(180);
control->setValue(0.65);
control->setShowText(true);
```

已知进度时传入 0–1。无法计算比例时开启 indeterminate。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonProgressBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
