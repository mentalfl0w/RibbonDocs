---
linkTitle: RibbonBackStagePage
title: Backstage page
type: docs
weight: 100
---

## 1 Overview

Provides the content area for a page in backstage navigation.

- Parent classes: QML `Item`, Widgets `RibbonBackStageGroup`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `pageName` | `string` | Caption for the backstage page. |
| `margins` | `int` | Outer spacing around the backstage page content. |
| `titleFontSize` | `int` | Pixel size for the caption. |
| `contentItem` | `alias` | Container for the component's child content. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPageName(const QString &text)` | Caption for the backstage page. |
| `setMargins(int size)` | Outer spacing around the backstage page content. |
| `contentLayout()` | The native layout used to add child controls. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStagePage {
    pageName: qsTr("Settings")
    margins: 12
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStagePage(parent);
control->setPageName(QObject::tr("Settings"));
control->setMargins(12);
```

Provide the page to the matching menu entry through sourceComponent or addPage().

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStagePage.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
