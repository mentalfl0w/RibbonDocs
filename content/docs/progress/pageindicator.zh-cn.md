---
linkTitle: RibbonPageIndicator
title: 分页指示器
type: docs
weight: 50
---

## 1 概述

用圆点或页码表示当前所在的页。

- 父类：QML 为 `PageIndicator`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/progress#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `count` | `int` | 页数。 |
| `currentIndex` | `int` | 当前项的索引，从 0 开始。 |
| `showPagination` | `bool` | 是否显示数字页码。 |
| `startWithZero` | `bool` | 是否从 0 开始显示页码。 |
| `headCount` | `int` | 省略显示时保留的开头页数。 |
| `tailCount` | `int` | 省略显示时保留的末尾页数。 |
| `previewWindow` | `int` | 当前页周围可见的页码范围。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setCount(int value)` | 页数。 |
| `setCurrentIndex(int value)` | 当前项的索引，从 0 开始。 |
| `setShowPagination(bool value)` | 是否显示数字页码。 |
| `setStartWithZero(bool value)` | 是否从 0 开始显示页码。 |
| `setPageWindow(int headCount, int previewWindow, int tailCount)` | 设置省略分页的开头、当前页附近和末尾范围。 |
| `currentIndexChanged(int)` | 选中索引变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonPageIndicator {
    count: 10
    currentIndex: 2
    showPagination: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPageIndicator(parent);
control->setCount(10);
control->setCurrentIndex(2);
control->setShowPagination(true);
```

即使界面上的页码从 1 开始，currentIndex 仍从 0 开始。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPageIndicator.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
