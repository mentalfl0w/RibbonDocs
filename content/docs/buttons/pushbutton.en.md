---
linkTitle: RibbonPushButton
title: Push Button
type: docs
---

## 1 Overview
+ Parent class: Item
+ Demonstrate:
<div align="center">
    <div align="center">
        <img src="/imgs/RibbonPushButton/RPB-light.png" alt="RibbonPushButton Light Style" style="width:30%; height:auto;">
        <img src="/imgs/RibbonPushButton/RPB-dark.png" alt="RibbonPushButton Dark Style" style="width:30%; height:auto;">
    </div>
    <p align="center">RibbonPushButton Light/Dark Style</p>
</div>

## 2 Properties

| QML API | Purpose |
| --- | --- |
| `text`, `iconSource`, `iconSourceFilled` | Label and icon glyphs |
| `showTooltip`, `tipText` | Control the tooltip and its text |
| `hoverColor`, `pressedColor`, `buddyHoverColor` | Override the theme colors for the two button areas |
| `content` | The menu entries added to the secondary button |
| `clicked()` | Emitted by the primary action |

Add a `RibbonMenuItem` to show the secondary menu button. With keyboard focus, **Space** and **Enter** trigger the primary action. **Down**, **Alt+Down**, and **F4** open the menu.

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

## Native Widgets

Create a `RibbonUIWidget::RibbonPushButton`, connect its inherited `clicked` signal, and add secondary actions using `ribbonMenu()->addAction(...)`.
