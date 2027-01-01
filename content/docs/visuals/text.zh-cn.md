---
linkTitle: RibbonText
title: 主题文本
type: docs
weight: 50
---

## 1 概述

显示随主题变化的文字，可根据需要保留选区或编辑能力。

- 父类：QML 为 `TextEdit`，Widgets 为 `QTextEdit`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `viewOnly` | `bool` | 是否启用纯展示状态。 |
| `readOnly` | `bool` | 是否禁止编辑当前文字或数值。 |
| `color` | `color` | 绘制此项前景、填充或效果所用的颜色。 |
| `wrapMode` | `enum` | 控制多行文字的换行方式。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setViewOnly(bool value)` | 是否启用纯展示状态。 |
| `setReadOnly(bool)` | 是否禁止编辑当前文字或数值。 |
| `setWordWrapMode(QTextOption::WrapMode)` | 控制原生文本编辑器的自动换行方式。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonText {
    text: qsTr("Ready")
    viewOnly: true
    font.pixelSize: 14
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonText(parent);
control->setText(QObject::tr("Ready"));
control->setViewOnly(true);
```

只展示文字时用 viewOnly，需要选区或编辑时配置继承的文本接口。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonText.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
