---
linkTitle: RibbonProgressRing
title: Progress ring
type: docs
weight: 20
---

## 1 Overview

Shows completion on a circular track and can display a label in the middle.

- Parent classes: QML `RibbonProgressBar`, Widgets `RibbonProgressBar`.

[Gallery preview for this group]({{< relref "/docs/progress#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `value` | `real` | Current numeric value; use the range described in the example. |
| `indeterminate` | `bool` | Runs the progress animation without a known completion fraction. |
| `ringWidth` | `real` | Width used for the ring's drawing. |
| `showText` | `bool` | Shows a label alongside or inside the indicator. |
| `centerInTextLabel` | `bool` | Places the text label at the center of the ring. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setValue(qreal value)` | Current numeric value; use the range described in the example. |
| `setIndeterminate(bool value)` | Runs the progress animation without a known completion fraction. |
| `setRingWidth(qreal value)` | Width used for the ring's drawing. |
| `setShowText(bool value)` | Shows a label alongside or inside the indicator. |
| `setCenterInTextLabel(bool value)` | Places the text label at the center of the ring. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonProgressRing {
    value: 0.7
    ringWidth: 4
    showText: true
    centerInTextLabel: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonProgressRing(parent);
control->setValue(0.7);
control->setRingWidth(4);
control->setShowText(true);
control->setCenterInTextLabel(true);
```

Use the ring when horizontal space is limited or a numeric label needs to sit within the indicator.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonProgressRing.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
