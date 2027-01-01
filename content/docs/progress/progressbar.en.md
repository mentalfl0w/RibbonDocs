---
linkTitle: RibbonProgressBar
title: Progress bar
type: docs
weight: 10
---

## 1 Overview

Displays task completion along a horizontal track.

- Parent classes: QML `Item`, Widgets `RibbonAnimation`.

[Gallery preview for this group]({{< relref "/docs/progress#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `value` | `alias` | Current numeric value; use the range described in the example. |
| `indeterminate` | `alias` | Runs the progress animation without a known completion fraction. |
| `barWidth` | `int` | Width of the progress or busy track in pixels. |
| `barHeight` | `int` | Height of the progress or busy track in pixels. |
| `showText` | `bool` | Shows a label alongside or inside the indicator. |
| `text` | `string` | Visible label or text content. |
| `textLabelPosition` | `int` | Selects the label's placement relative to the progress track. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setValue(qreal value)` | Current numeric value; use the range described in the example. |
| `setIndeterminate(bool value)` | Runs the progress animation without a known completion fraction. |
| `setBarWidth(int value)` | Width of the progress or busy track in pixels. |
| `setBarHeight(int value)` | Height of the progress or busy track in pixels. |
| `setShowText(bool value)` | Shows a label alongside or inside the indicator. |
| `setText(const QString &value)` | Visible label or text content. |
| `valueChanged(qreal)` | Emitted when the stored value changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonProgressBar {
    barWidth: 180
    value: 0.65
    showText: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonProgressBar(parent);
control->setBarWidth(180);
control->setValue(0.65);
control->setShowText(true);
```

Use 0–1 for known progress. Set indeterminate when you cannot calculate the fraction.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonProgressBar.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
