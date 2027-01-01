---
linkTitle: RibbonIcon
title: Ribbon icon
type: docs
weight: 40
---

## 1 Overview

Renders a glyph from the Ribbon icon set.

- Parent classes: QML `Text`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `iconSource` | `int` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `iconSourceFilled` | `int` | Alternate glyph used when a filled icon is requested. |
| `iconSize` | `int` | Icon size in pixels. |
| `filled` | `bool` | Uses the filled glyph when available. |
| `color` | `color` | The color used to draw this item's foreground, fill or effect. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setIconSource(int value)` | Regular icon glyph; APIs typed as var may also accept an image URL. |
| `setIconSourceFilled(int value)` | Alternate glyph used when a filled icon is requested. |
| `setIconSize(int value)` | Icon size in pixels. |
| `setFilled(bool value)` | Uses the filled glyph when available. |
| `setColor(QColor value)` | The color used to draw this item's foreground, fill or effect. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonIcon {
    iconSource: RibbonIcons.Save
    iconSize: 20
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>
#include <RibbonUICore/ribbonicons.h>

auto *control = new RibbonUIWidget::RibbonIcon(parent);
control->setIconSource(RibbonUICore::codepoint(RibbonUICore::Icon::Save));
control->setIconSize(20);
```

Provide the filled glyph explicitly when an icon has distinct regular and filled code points.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonIcon.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
