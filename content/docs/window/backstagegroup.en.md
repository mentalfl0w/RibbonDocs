---
linkTitle: RibbonBackStageGroup
title: Backstage group
type: docs
weight: 90
---

## 1 Overview

Groups settings or file commands on a backstage page.

- Parent classes: QML `Item`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/window#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `groupName` | `string` | Caption of the backstage group. |
| `titleFontSize` | `int` | Pixel size for the caption. |
| `bgColor` | `string` | Background fill color. |
| `bgRadius` | `real` | Corner radius of the background in pixels. |
| `contentItem` | `alias` | Container for the component's child content. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setGroupName(const QString &text)` | Caption of the backstage group. |
| `setTitleFontSize(int size)` | Pixel size for the caption. |
| `setBackground(QColor color, int radius = 0)` | Sets the native background color and optional corner radius. |
| `contentLayout()` | The native layout used to add child controls. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStageGroup {
    groupName: qsTr("Appearance")
    titleFontSize: 16
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStageGroup(parent);
control->setGroupName(QObject::tr("Appearance"));
control->setTitleFontSize(16);
```

Give the group a short caption that describes the settings inside it.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStageGroup.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
