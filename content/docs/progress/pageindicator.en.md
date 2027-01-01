---
linkTitle: RibbonPageIndicator
title: Page indicator
type: docs
weight: 50
---

## 1 Overview

Displays the current page with either dots or page numbers.

- Parent classes: QML `PageIndicator`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/progress#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `count` | `int` | Number of pages. |
| `currentIndex` | `int` | Zero-based index of the current item. |
| `showPagination` | `bool` | Shows numbered pagination labels. |
| `startWithZero` | `bool` | Makes the visible labels begin at 0. |
| `headCount` | `int` | Number of leading pages retained in abbreviated pagination. |
| `tailCount` | `int` | Number of trailing pages retained in abbreviated pagination. |
| `previewWindow` | `int` | Size of the visible neighbourhood around the current page. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setCount(int value)` | Number of pages. |
| `setCurrentIndex(int value)` | Zero-based index of the current item. |
| `setShowPagination(bool value)` | Shows numbered pagination labels. |
| `setStartWithZero(bool value)` | Makes the visible labels begin at 0. |
| `setPageWindow(int headCount, int previewWindow, int tailCount)` | Configures the head, current-page neighbourhood and tail of abbreviated pagination. |
| `currentIndexChanged(int)` | Emitted when the selected index changes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonPageIndicator {
    count: 10
    currentIndex: 2
    showPagination: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPageIndicator(parent);
control->setCount(10);
control->setCurrentIndex(2);
control->setShowPagination(true);
```

currentIndex is zero-based even when the visible page labels start at one.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPageIndicator.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonprogress.h)
