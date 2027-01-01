---
linkTitle: RibbonMessageListView
title: 消息列表视图
type: docs
weight: 40
---

## 1 概述

显示可滚动的收发消息记录。

- 父类：QML 为 `RibbonView`，Widgets 为 `QScrollArea`。

[查看本组组件的展示]({{< relref "/docs/views#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `messageModel` | `alias` | 保存消息列表的模型。 |
| `delegate` | `alias` | 用于显示每条消息的 QML 委托。 |
| `autoScrollToBottom` | `bool` | 新增消息后是否滚动到最新一条。 |
| `animationTime` | `int` | 相应过渡的持续时间或延迟，单位为毫秒。 |
| `scrollToBottom()` | `function` | 滚动到消息列表末尾。 |
| `scrollToUp()` | `function` | 滚动到消息列表开头。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `append(const QString &sender, const QString &text, bool received = true)` | 用发送者、内容和收发方向创建并添加消息。 |
| `addMessage(RibbonMessage *message)` | 添加已创建的原生消息控件。 |
| `autoScrollToBottom` | 新增消息后是否滚动到最新一条。 |
| `animationTime` | 相应过渡的持续时间或延迟，单位为毫秒。 |
| `scrollToBottom()` | 滚动到消息列表末尾。 |
| `clearMessages()` | 清空消息列表或通知队列。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageListView {
    width: 300
    height: 200
    autoScrollToBottom: true
    delegate: RibbonMessage {
        RibbonText { text: model.text; viewOnly: true }
    }
    Component.onCompleted: messageModel.append({ text: qsTr("Ready"), recieved: true })
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageListView(parent);
control->autoScrollToBottom = true;
control->append(QObject::tr("System"), QObject::tr("Ready"), true);
```

QML 模型保留既有的角色名 recieved，原生 append 接收布尔值 received。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageListView.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

相关组件 · [`RibbonMessage`]({{< relref "/docs/overlays/message" >}})
