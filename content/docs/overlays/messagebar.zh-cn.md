---
linkTitle: RibbonMessageBar
title: 消息提示栏
type: docs
weight: 20
---

## 1 概述

展示带级别的状态提示，可提供操作按钮和关闭入口。

- 父类：QML 为 `Rectangle`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `type` | `int` | 通知的级别枚举。 |
| `text` | `alias` | 界面显示的文字或正文。 |
| `rounded` | `bool` | 是否采用圆角。 |
| `isMultiline` | `bool` | 是否允许通知正文显示多行。 |
| `externalURL` | `string` | 通知中可选的目标链接。 |
| `actionALabel` | `string` | 第一项可选操作的按钮文字。 |
| `dismissClicked()` | `signal` | 用户点击关闭通知的操作时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setType(Type type)` | 选择组件使用的类型、位置或级别。 |
| `setText(const QString &text)` | 界面显示的文字或正文。 |
| `setRounded(bool value)` | 是否采用圆角。 |
| `setMultiline(bool value)` | 是否允许通知正文显示多行。 |
| `setExternalURL(const QUrl &url, const QString &label = {})` | 通知中可选的目标链接。 |
| `setActionALabel(const QString &label)` | 第一项可选操作的按钮文字。 |
| `dismissed()` | 通知关闭后发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageBar {
    type: RibbonMessageBar.Success
    text: qsTr("Saved")
    rounded: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageBar(parent);
control->setType(RibbonUIWidget::RibbonMessageBar::Success);
control->setText(QObject::tr("Saved"));
control->setRounded(true);
```

用级别枚举表达消息类型，它会同时决定图标与配色。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
