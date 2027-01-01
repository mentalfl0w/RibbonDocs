---
linkTitle: RibbonMessage
title: 消息气泡
type: docs
weight: 10
---

## 1 概述

展示一条消息的发送方与气泡内容。

- 父类：QML 为 `Rectangle`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `senderText` | `string` | 消息旁显示的发送者文字。 |
| `dataModel` | `var` | 气泡使用的消息数据，包含收发方向。 |
| `content` | `alias` | 由组件承载的子项或内容定义。 |
| `padding` | `real` | 边界到内容的内边距。 |
| `fontSize` | `int` | 消息内部文字的默认字号。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setSenderText(const QString &text)` | 消息旁显示的发送者文字。 |
| `setReceived(bool received)` | 该气泡是否表示收到的消息。 |
| `setText(const QString &text)` | 界面显示的文字或正文。 |
| `addContent(QWidget *widget)` | 在消息气泡内加入自定义控件。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageListView {
    width: 300
    height: 160
    delegate: RibbonMessage {
        senderText: qsTr("System")
        dataModel: model
        RibbonText { text: model.text; viewOnly: true }
    }
    Component.onCompleted: messageModel.append({ text: qsTr("Ready"), recieved: true })
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessage(parent);
control->setSenderText(QObject::tr("System"));
control->setReceived(true);
control->setText(QObject::tr("Ready"));
```

用 RibbonMessageListView 管理多条气泡消息。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessage.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
