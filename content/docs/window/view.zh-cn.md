---
linkTitle: RibbonView
title: 功能区内容视图
type: docs
weight: 50
---

## 1 概述

为功能区下方的内容提供随主题变化的容器。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `content` | `alias` | 由组件承载的子项或内容定义。 |
| `spacing` | `int` | 内容项之间的间隔，单位为像素。 |
| `bgColor` | `alias` | 背景填充颜色。 |
| `bgVisible` | `alias` | 是否绘制背景。 |
| `isMainView` | `bool` | 按窗口主内容区域处理样式和布局。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `contentLayout()` | 用于添加原生子控件的布局。 |
| `setSpacing(int value)` | 内容项之间的间隔，单位为像素。 |
| `setBackgroundColor(QColor color)` | 背景填充颜色。 |
| `setBackgroundVisible(bool show)` | 是否绘制背景。 |
| `setBorderFix(int top, int bottom)` | 调整顶部和底部的绘制边界，以和相邻区域对接。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonView {
    spacing: 12
    RibbonText { text: qsTr("Ready"); viewOnly: true }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonView(parent);
control->setSpacing(12);
auto *label = new RibbonUIWidget::RibbonText(control);
label->setText(QObject::tr("Ready"));
control->contentLayout()->addWidget(label);
```

需要固定页面尺寸的文档区域时，使用 RibbonPaperView。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonView.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
