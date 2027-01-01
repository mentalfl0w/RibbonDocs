---
linkTitle: RibbonTourContent
title: 引导步骤内容
type: docs
weight: 110
---

## 1 概述

在操作引导中呈现当前步骤的标题和正文。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `contentMargins` | `real` | 引导内容区域的内边距。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTitle(const QString &title)` | 此项显示的标题。 |
| `setText(const QString &text)` | 界面显示的文字或正文。 |

## 3 示例代码

### 3.1 QML

在引导内容的上下文中使用该组件，那里提供 popup ID 和当前步骤数据。

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTourContent {
    contentMargins: 18
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTourContent(parent);
control->setTitle(QObject::tr("Save"));
control->setText(QObject::tr("Use this command to save your work."));
```

QML 的默认内容会从引导上下文获取当前步骤，应在 RibbonTour 内使用。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTourContent.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
