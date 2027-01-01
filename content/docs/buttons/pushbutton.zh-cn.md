---
linkTitle: RibbonPushButton
title: 按压按钮
type: docs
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

## 原生 Widgets

创建 `RibbonUIWidget::RibbonPushButton`，连接继承的 `clicked` 信号，通过 `ribbonMenu()->addAction(...)` 添加菜单操作。
