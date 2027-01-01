---
linkTitle: RibbonToolTip
title: 工具提示
type: docs
weight: 80
---

## 1 概述

在控件附近显示简短说明。

- 父类：QML 为 `ToolTip`，Widgets 为 `QLabel`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `visible` | `bool` | 控制元素是否显示。 |
| `delay` | `int` | 显示提示前的等待时间，单位为毫秒。 |
| `timeout` | `int` | 工具提示自动隐藏前的时长，单位为毫秒。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `delay` | 显示提示前的等待时间，单位为毫秒。 |
| `attach(QWidget *widget)` | 把提示行为绑定到控件。 |
| `showAt(const QPoint &globalPosition)` | 在全局坐标指定位置显示提示。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonToolTip {
    text: qsTr("Save document")
    delay: 500
}
```

### 3.2 Widgets

示例中的 parent 是需要绑定此提示的控件。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonToolTip(parent);
control->setText(QObject::tr("Save document"));
control->delay = 500;
control->attach(parent);
```

图标含义不明确时，用简短的操作名称或说明补足。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonToolTip.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
