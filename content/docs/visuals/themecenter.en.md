---
linkTitle: RibbonThemeCenter
title: Theme center
type: docs
weight: 10
---

## 1 Overview

Provides a panel for editing theme colors and the window border.

- Parent classes: QML `Column`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `showWindowBorder` | `bool` | Shows the window border setting in the theme editor. |
| `colors` | `var` | Theme color fields shown by the QML editor. |
| `hex` | `string` | Hexadecimal color text used by the editor field. |
| `presets` | `var` | Preset colors offered by the theme editor. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setShowWindowBorder(bool visible)` | Shows the window border setting in the theme editor. |
| `resetColors()` | Resets custom theme colors. |
| `configurationChanged()` | Emitted when the native theme editor changes its configuration. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonThemeCenter {
    showWindowBorder: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonThemeCenter(parent);
control->setShowWindowBorder(true);
```

Place the editor in application settings. Theme changes affect other controls sharing the same theme scope.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonThemeCenter.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonwidgettheme.h)
