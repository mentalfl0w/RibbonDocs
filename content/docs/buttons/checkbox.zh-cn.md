---
linkTitle: RibbonCheckBox
title: 复选框
type: docs
weight: 40
---

## 1 概述

用于独立选中或取消某个选项。

- 父类：QML 为 `Button`，Widgets 为 `QCheckBox`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `checked` | `bool` | 是否已选中或开启。 |
| `textOnLeft` | `bool` | 把选项标签放在控件左侧。 |
| `btnSize` | `int` | 勾选方框大小。 |
| `showTooltip` | `bool` | 是否启用控件的工具提示。 |
| `toggled()` | `signal` | 选中状态变化时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setChecked(bool)` | 是否已选中或开启。 |
| `setTextOnLeft(bool enabled)` | 把选项标签放在控件左侧。 |
| `setCheckedColors(QColor fill, QColor ink = {})` | 设置复选框选中时的填色及可选勾选标记颜色。 |
| `toggled(bool)` | 选中状态变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonCheckBox {
    text: qsTr("Include comments")
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonCheckBox(parent);
control->setText(QObject::tr("Include comments"));
control->setChecked(true);
```

如果设置会立即生效且需要显眼地表达开关状态，可用 RibbonSwitchButton。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonCheckBox.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
