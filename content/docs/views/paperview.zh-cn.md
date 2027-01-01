---
linkTitle: RibbonPaperView
title: 文档纸页视图
type: docs
weight: 30
---

## 1 概述

把内容放入一个可设定尺寸的纸页容器。

- 父类：QML 为 `RibbonView`，Widgets 为 `RibbonView`。

[查看本组组件的展示]({{< relref "/docs/views#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `pageWidth` | `int` | 纸页宽度，单位为像素。 |
| `pageHeight` | `int` | 纸页高度，单位为像素。 |
| `pageMargin` | `int` | 纸页内容周围的留白。 |
| `pageRadius` | `int` | 纸页表面的圆角半径。 |
| `content` | `alias` | 由组件承载的子项或内容定义。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPageWidth(int value)` | 纸页宽度，单位为像素。 |
| `setPageHeight(int value)` | 纸页高度，单位为像素。 |
| `setPageMargin(int value)` | 纸页内容周围的留白。 |
| `setPageRadius(int value)` | 纸页表面的圆角半径。 |
| `pageLayout()` | 用于在纸页内添加控件的布局。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonPaperView {
    pageWidth: 760
    pageHeight: 980
    pageMargin: 24
    RibbonText { text: qsTr("Document"); viewOnly: true }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPaperView(parent);
control->setPageWidth(760);
control->setPageHeight(980);
control->setPageMargin(24);
```

文档内容放在纸页内部，工具栏放在外层窗口。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPaperView.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpaper.h)
