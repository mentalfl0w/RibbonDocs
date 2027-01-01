---
linkTitle: RibbonBlur
title: Backdrop blur
type: docs
weight: 20
---

## 1 Overview

Samples another surface and shows a tinted blur over it.

- Parent classes: QML `RibbonRectangle`, Widgets `RibbonRectangle`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `target` | `Item` | The control or surface used as the target. |
| `targetRect` | `rect` | Optional region of the target to sample. |
| `enableEffect` | `bool` | Turns on sampling and rendering the blur effect. |
| `blurRadius` | `int` | Size of the blur kernel or effect. |
| `maskColor` | `color` | Tint laid over the sampled background. |
| `maskOpacity` | `real` | Opacity of the tint between 0 and 1. |
| `useSolidBg` | `bool` | Uses a solid background instead of displaying the sampled blur. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTarget(QWidget *widget)` | The control or surface used as the target. |
| `setTargetRect(QRect region)` | Optional region of the target to sample. |
| `setEnableEffect(bool value)` | Turns on sampling and rendering the blur effect. |
| `setBlurRadius(int value)` | Size of the blur kernel or effect. |
| `setMaskColor(QColor color)` | Tint laid over the sampled background. |
| `setMaskOpacity(qreal value)` | Opacity of the tint between 0 and 1. |
| `setUseSolidBg(bool value)` | Uses a solid background instead of displaying the sampled blur. |

## 3 Example code

### 3.1 QML

Bind target to the ID of the separate background item to blur.

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    width: 240
    height: 100
    Rectangle {
        id: backdrop
        anchors.fill: parent
        color: "#156082"
        Text { anchors.centerIn: parent; text: qsTr("Background"); color: "white" }
    }
    RibbonBlur {
        anchors.fill: parent
        anchors.margins: 12
        target: backdrop
        enableEffect: true
        blurRadius: 24
        maskOpacity: 0.65
    }
}
```

### 3.2 Widgets

For a visible blur, add setTarget() using a separate background widget before showing the overlay.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBlur(parent);
control->setEnableEffect(true);
control->setBlurRadius(24);
control->setMaskOpacity(0.65);
```

Set target to the background surface that should be sampled. Keep the blur item outside the subtree it captures.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBlur.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)

Related components · [`RibbonRectangle`]({{< relref "/docs/visuals/rectangle" >}}) · [`RibbonShadow`]({{< relref "/docs/visuals/shadow" >}})
