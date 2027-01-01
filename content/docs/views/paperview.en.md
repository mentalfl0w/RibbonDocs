---
linkTitle: RibbonPaperView
title: Paper view
type: docs
weight: 30
---

## 1 Overview

Places the content on a paper-like page of a defined size.

- Parent classes: QML `RibbonView`, Widgets `RibbonView`.

[Gallery preview for this group]({{< relref "/docs/views#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `pageWidth` | `int` | Paper width in pixels. |
| `pageHeight` | `int` | Paper height in pixels. |
| `pageMargin` | `int` | Space around the page content. |
| `pageRadius` | `int` | Corner radius of the page surface. |
| `content` | `alias` | The child items or content definition hosted by the component. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPageWidth(int value)` | Paper width in pixels. |
| `setPageHeight(int value)` | Paper height in pixels. |
| `setPageMargin(int value)` | Space around the page content. |
| `setPageRadius(int value)` | Corner radius of the page surface. |
| `pageLayout()` | The layout for adding widgets inside the paper. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonPaperView {
    pageWidth: 760
    pageHeight: 980
    pageMargin: 24
    RibbonText { text: qsTr("Document"); viewOnly: true }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPaperView(parent);
control->setPageWidth(760);
control->setPageHeight(980);
control->setPageMargin(24);
```

Place document items inside the page, and keep toolbars in the surrounding window.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPaperView.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpaper.h)
