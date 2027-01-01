---
linkTitle: RibbonTextBoxMenu
title: 文本编辑菜单
type: docs
weight: 70
---

## 1 概述

为文字输入控件提供常用编辑操作。

- 父类：QML 为 `RibbonMenu`，Widgets 为 `RibbonMenu`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `inputItem` | `var` | 编辑菜单操作的目标输入控件。 |
| `open()` | `function` | 打开浮层、菜单、引导或视图。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setInputItem(QWidget *input)` | 编辑菜单操作的目标输入控件。 |
| `popup(const QPoint &, QAction * = nullptr)` | 在屏幕指定位置显示原生菜单。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonLineEdit {
    id: editor
    text: qsTr("Editable text")
    RibbonTextBoxMenu { id: editMenu; inputItem: editor }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTextBoxMenu(parent);
control->setInputItem(new RibbonUIWidget::RibbonLineEdit(parent));
```

把需要由菜单控制选区与剪贴板操作的输入控件传给它。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTextBoxMenu.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
