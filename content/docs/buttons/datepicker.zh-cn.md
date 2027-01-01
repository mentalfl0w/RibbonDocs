---
linkTitle: RibbonDatePicker
title: 日期选择器
type: docs
weight: 150
---

## 1 概述

可直接编辑年月日，也可打开日历选取日期。

- 父类：QML 为 `Row`，Widgets 为 `QWidget`。

![RibbonUIAPP 中的日期选择器，左为 QML，右为 Widgets](/imgs/components/date-picker.webp)

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `currentDate` | `date` | 当前选中的日期。 |
| `activated(date)` | `signal` | 用户选取或激活某个值时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setCurrentDate(QDate date)` | 当前选中的日期。 |
| `currentDateChanged(QDate)` | 选中日期变化时发出。 |
| `activated(QDate)` | 用户选取或激活某个值时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonDatePicker {
    currentDate: new Date(2026, 0, 15)
    onActivated: function(date) { console.log(date) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonDatePicker(parent);
control->setCurrentDate(QDate(2026, 1, 15));
```

用数字构造 JavaScript Date 时月份从 0 开始，QDate 的月份从 1 开始。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonDatePicker.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)

相关组件 · [`RibbonSpinBox`]({{< relref "/docs/buttons/spinbox" >}})
