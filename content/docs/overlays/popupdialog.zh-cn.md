---
linkTitle: RibbonPopupDialog
title: 操作确认对话框
type: docs
weight: 100
---

## 1 概述

通过标题、正文和可配置的按钮请求用户确认。

- 父类：QML 为 `RibbonPopup`，Widgets 为 `RibbonPopup`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 此项显示的标题。 |
| `message` | `string` | 对话框显示的正文。 |
| `buttonFlags` | `int` | 按位标记需要显示的三类对话框按钮。 |
| `neutralText` | `string` | 中立操作按钮文字。 |
| `negativeText` | `string` | 否定操作按钮文字。 |
| `positiveText` | `string` | 肯定操作按钮文字。 |
| `positiveClicked()` | `signal` | 点击肯定操作按钮时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTitle(const QString &title)` | 此项显示的标题。 |
| `setMessage(const QString &message)` | 对话框显示的正文。 |
| `setButtonFlags(int buttons)` | 按位标记需要显示的三类对话框按钮。 |
| `setNeutralText(const QString &text)` | 中立操作按钮文字。 |
| `setNegativeText(const QString &text)` | 否定操作按钮文字。 |
| `setPositiveText(const QString &text)` | 肯定操作按钮文字。 |
| `positiveClicked()` | 点击肯定操作按钮时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    RibbonButton {
        text: qsTr("Save")
        onClicked: confirmation.open()
    }
    RibbonPopupDialog {
        id: confirmation
        title: qsTr("Save changes?")
        message: qsTr("Your edits are ready to save.")
        positiveText: qsTr("Save")
        onPositiveClicked: console.log("Save confirmed")
    }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPopupDialog(parent);
control->setTitle(QObject::tr("Save changes?"));
control->setMessage(QObject::tr("Your edits are ready to save."));
control->setPositiveText(QObject::tr("Save"));
```

先连接按钮对应的信号，再打开对话框，在信号处理里执行操作。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPopupDialog.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
