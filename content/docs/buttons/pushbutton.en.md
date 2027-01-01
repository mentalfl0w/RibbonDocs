---
linkTitle: RibbonPushButton
title: Push Button
type: docs
weight: 20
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

## 3 Example code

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

## 4 Native Widgets

Parent class: `RibbonButton`.

| API | Purpose |
| --- | --- |
| `setText(const QString &)` | Visible label or text content. |
| `ribbonMenu()` | Returns the native menu for secondary actions. |
| `openMenu()` | Opens the secondary actions menu. |
| `clicked(bool)` | Emitted when the control is clicked. |

[Basic controls in both design previews]({{< relref "/docs/buttons#preview" >}})

### Widget example

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPushButton(parent);
control->setText(QObject::tr("Export"));
control->ribbonMenu()->addAction(QObject::tr("Export as PDF"));
```

The primary action and menu actions have separate signal connections.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPushButton.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
