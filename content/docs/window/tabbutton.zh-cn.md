---
linkTitle: RibbonTabButton
title: 功能区页签按钮
type: docs
weight: 10
---

## 1 概述

用于选择功能区页，亦可通过页签发出折叠请求。

- 父类：QML 为 `TabButton`，Widgets 为 `QAbstractButton`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `highlight` | `bool` | 是否对该页签使用强调样式。 |
| `folded` | `bool` | 功能区内容或通知列表是否收起。 |
| `need_fold()` | `signal` | 请求切换功能区的折叠状态。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setHighlighted(bool on)` | 是否对该页签使用强调样式。 |
| `setFolded(bool on)` | 功能区内容或通知列表是否收起。 |
| `foldRequested(bool)` | 请求切换功能区的折叠状态。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabButton {
    text: qsTr("Home")
    highlight: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabButton(parent);
control->setText(QObject::tr("Home"));
control->setHighlighted(true);
```

由 RibbonTabBar 统一维护选中和折叠状态。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabButton.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
