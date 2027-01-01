---
linkTitle: RibbonBottomBar
title: 功能区底栏
type: docs
weight: 70
---

## 1 概述

在窗口底部组织状态文字与常用操作。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `leftContent` | `alias` | 左侧内容容器或布局。 |
| `rightContent` | `alias` | 右侧内容容器或布局。 |
| `showVersion` | `bool` | 是否显示组件库版本标记。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `leftContent()` | 左侧内容容器或布局。 |
| `rightContent()` | 右侧内容容器或布局。 |
| `setShowVersion(bool visible)` | 是否显示组件库版本标记。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBottomBar {
    showVersion: false
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBottomBar(parent);
control->setShowVersion(false);
```

可利用左右两个内容区分别放置应用状态和视图操作。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBottomBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
