---
linkTitle: RibbonMessageBarGroup
title: 消息提示栏组
type: docs
weight: 30
---

## 1 概述

管理多条通知，在收起和展开的表现间切换。

- 父类：QML 为 `RibbonBlur`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `folded` | `alias` | 功能区内容或通知列表是否收起。 |
| `animationTime` | `int` | 相应过渡的持续时间或延迟，单位为毫秒。 |
| `messageModel` | `alias` | 保存消息列表的模型。 |
| `showMessage()` | `function` | 添加一条包含级别和正文的通知。 |
| `clearMessages()` | `function` | 清空消息列表或通知队列。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setFolded(bool folded)` | 功能区内容或通知列表是否收起。 |
| `animationTime` | 相应过渡的持续时间或延迟，单位为毫秒。 |
| `showMessage()` | 添加一条包含级别和正文的通知。 |
| `clearMessages()` | 清空消息列表或通知队列。 |
| `currentMessage()` | 访问收起状态下当前显示的通知。 |
| `countChanged(int)` | 通知数量变化时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMessageBarGroup {
    animationTime: 250
    Component.onCompleted: showMessage(RibbonMessageBar.Success, qsTr("Saved"))
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMessageBarGroup(parent);
control->animationTime = 250;
control->showMessage(RibbonUIWidget::RibbonMessageBar::Success, QObject::tr("Saved"));
```

放在 RibbonWindow 中时，让窗口统一处理分组与功能区的位置关系。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMessageBarGroup.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

相关组件 · [`RibbonMessageBar`]({{< relref "/docs/overlays/messagebar" >}}) · [`RibbonWindow`]({{< relref "/docs/window/window" >}})
