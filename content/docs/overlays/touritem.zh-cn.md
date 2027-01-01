---
linkTitle: RibbonTourItem
title: 引导步骤
type: docs
weight: 120
---

## 1 概述

把标题和说明关联到引导中需要高亮的控件。

- 父类：QML 为 `RibbonObject`，Widgets 为 `QObject`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 此项显示的标题。 |
| `text` | `string` | 界面显示的文字或正文。 |
| `target` | `var` | 该组件关联的目标控件或表面。 |
| `enterFunc` | `var` | 进入此引导步骤时调用的回调。 |
| `exitFunc` | `var` | 离开此引导步骤时调用的回调。 |
| `propertiesUpdated()` | `signal` | 步骤或菜单数据变化时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTitle(const QString &title)` | 此项显示的标题。 |
| `setText(const QString &text)` | 界面显示的文字或正文。 |
| `setTarget(QWidget *target)` | 该组件关联的目标控件或表面。 |
| `entered()` | 进入此步骤时发出。 |
| `exited()` | 离开此步骤时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTourItem {
    title: qsTr("Save")
    text: qsTr("Save the document here.")
}
```

### 3.2 Widgets

指定现有目标控件，再把步骤加入 RibbonTour。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTourItem(parent);
control->setTitle(QObject::tr("Save"));
control->setText(QObject::tr("Save the document here."));
control->setTarget(parent);
```

步骤打开前，把 target 指向已经显示并完成布局的控件。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTourItem.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
