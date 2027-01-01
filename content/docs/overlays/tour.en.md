---
linkTitle: RibbonTour
title: Guided tour
type: docs
weight: 130
---

## 1 Overview

Steps through controls and highlights the current target.

- Parent classes: QML `Popup`, Widgets `RibbonPopup`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `targetList` | `var` | Ordered list of the tour's step data. |
| `currentIndex` | `int` | Zero-based index of the current item. |
| `preferShowAbove` | `bool` | Prefers placing the callout above the target. |
| `useHighlightOrRect` | `bool` | Chooses between a cutout and an outlined target highlight. |
| `alwaysNotAutoPopup` | `alias` | Records whether the tour should skip automatic opening. |
| `refresh()` | `function` | Updates the position or rendering after a change. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `addItem(RibbonTourItem *item)` | Registers an item in the container. |
| `setCurrentIndex(int index)` | Zero-based index of the current item. |
| `preferShowAbove` | Prefers placing the callout above the target. |
| `useHighlightOrRect` | Chooses between a cutout and an outlined target highlight. |
| `open()` | Opens the popup, menu, tour or view. |
| `next()` | Moves to the next tour step. |
| `previous()` | Moves to the previous tour step. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    RibbonButton {
        id: saveButton
        text: qsTr("Save")
    }
    RibbonButton {
        anchors.left: saveButton.right
        text: qsTr("Start tour")
        onClicked: tour.open()
    }
    RibbonTour {
        id: tour
        preferShowAbove: true
        RibbonTourItem {
            title: qsTr("Save")
            text: qsTr("Save your changes here.")
            target: saveButton
        }
    }
}
```

### 3.2 Widgets

Replace parent in setTarget() with the control to highlight.

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTour(parent);
auto *step = new RibbonUIWidget::RibbonTourItem(control);
step->setTitle(QObject::tr("Save"));
step->setText(QObject::tr("Save your changes."));
step->setTarget(parent);
control->addItem(step);
```

Set each step's target before opening the tour. Use refresh after a significant layout change.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTour.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

Related components · [`RibbonTourItem`]({{< relref "/docs/overlays/touritem" >}}) · [`RibbonTourContent`]({{< relref "/docs/overlays/tourcontent" >}})
