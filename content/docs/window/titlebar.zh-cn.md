---
linkTitle: RibbonTitleBar
title: 功能区标题栏
type: docs
weight: 60
---

## 1 概述

承载窗口操作、外观切换和应用快捷入口。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `string` | 此项显示的标题。 |
| `showPinBtn` | `bool` | 是否显示标题栏的置顶入口。 |
| `showStyleSwitch` | `bool` | 是否显示 Classic 与 Modern 样式切换。 |
| `showDarkmodeBtn` | `bool` | 是否显示标题栏的主题切换按钮。 |
| `leftContent` | `alias` | 左侧内容容器或布局。 |
| `rightContent` | `alias` | 右侧内容容器或布局。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setShowPinBtn(bool visible)` | 是否显示标题栏的置顶入口。 |
| `setShowStyleSwitch(bool visible)` | 是否显示 Classic 与 Modern 样式切换。 |
| `setShowDarkmodeBtn(bool visible)` | 是否显示标题栏的主题切换按钮。 |
| `leftContent()` | 左侧内容容器或布局。 |
| `rightContent()` | 右侧内容容器或布局。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTitleBar {
    title: qsTr("Editor")
    showDarkmodeBtn: true
    showStyleSwitch: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTitleBar(parent);
control->setShowDarkmodeBtn(true);
control->setShowStyleSwitch(true);
```

RibbonWindow 会创建标题栏。原生窗口的标题使用窗口的 setWindowTitle() 设置。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTitleBar.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
