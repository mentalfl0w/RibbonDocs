---
linkTitle: RibbonPushButton
title: 按压按钮
type: docs
weight: 20
---

## 1 概述
+ 父类：Item
+ 展示：
<div align="center">
    <div align="center">
        <img src="/imgs/RibbonPushButton/RPB-light.png" alt="RibbonPushButton Light Style" style="width:30%; height:auto;">
        <img src="/imgs/RibbonPushButton/RPB-dark.png" alt="RibbonPushButton Dark Style" style="width:30%; height:auto;">
    </div>
    <p align="center">RibbonPushButton Light/Dark Style</p>
</div>

## 2 属性

| QML API | 用途 |
| --- | --- |
| `text`、`iconSource`、`iconSourceFilled` | 标签和图标字形 |
| `showTooltip`、`tipText` | 控制提示框和提示文字 |
| `hoverColor`、`pressedColor`、`buddyHoverColor` | 为两侧按钮覆盖主题交互色 |
| `content` | 添加到次要按钮的菜单条目 |
| `clicked()` | 触发主操作时发出 |

添加 `RibbonMenuItem` 后显示菜单按钮。获得键盘焦点时，用 **Space** 或 **Enter** 触发主操作，用 **↓**、**Alt+↓** 或 **F4** 打开菜单。

## 3 示例代码

```qml
import RibbonUI

RibbonPushButton {
    text: qsTr("Export")
    onClicked: console.log("Export")

    RibbonMenuItem {
        text: qsTr("Export as PDF")
        onClicked: console.log("Export PDF")
    }
}
```

## 4 原生 Widgets

父类：`RibbonButton`。

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `ribbonMenu()` | 返回承载次要操作的原生菜单。 |
| `openMenu()` | 打开次要操作的菜单。 |
| `clicked(bool)` | 点击控件时发出。 |

[查看两端基础控件的设计预览]({{< relref "/docs/buttons#preview" >}})

### Widgets 示例

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPushButton(parent);
control->setText(QObject::tr("Export"));
control->ribbonMenu()->addAction(QObject::tr("Export as PDF"));
```

主操作与菜单操作分别连接各自的信号。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPushButton.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
