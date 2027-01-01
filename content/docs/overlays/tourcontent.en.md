---
linkTitle: RibbonTourContent
title: Tour step content
type: docs
weight: 110
---

## 1 Overview

Renders the title and body of the active step inside a guided tour.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `contentMargins` | `real` | Insets around the tour content. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setTitle(const QString &title)` | Title shown for this item. |
| `setText(const QString &text)` | Visible label or text content. |

## 3 Example code

### 3.1 QML

Use this component within the tour’s content context, where the popup ID and the active step data are available.

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTourContent {
    contentMargins: 18
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTourContent(parent);
control->setTitle(QObject::tr("Save"));
control->setText(QObject::tr("Use this command to save your work."));
```

The supplied QML content reads the active step from the tour context. Use it inside RibbonTour.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTourContent.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
