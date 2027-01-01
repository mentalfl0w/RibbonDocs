---
linkTitle: RibbonSplashScreenContent
title: Splash screen content
type: docs
weight: 140
---

## 1 Overview

Shows product artwork, a heading and a loading message on the splash screen.

- Parent classes: QML `Rectangle`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `picSource` | `string` | Image source for the startup identity. |
| `labelText` | `var` | Small secondary label on the splash screen. |
| `titleText` | `var` | Product heading on the splash screen. |
| `subTitleText` | `var` | Subtitle below the product heading. |
| `logText` | `var` | Status text shown during startup. |
| `dealWithLog` | `var` | Callback used to apply loading log messages to the content. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPicSource(const QString &source)` | Image source for the startup identity. |
| `setLabelText(const QString &text)` | Small secondary label on the splash screen. |
| `setTitleText(const QString &text)` | Product heading on the splash screen. |
| `setSubTitleText(const QString &text)` | Subtitle below the product heading. |
| `setLogText(const QString &text)` | Status text shown during startup. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSplashScreenContent {
    titleText: qsTr("Editor")
    subTitleText: qsTr("Preparing workspace")
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSplashScreenContent(parent);
control->setTitleText(QObject::tr("Editor"));
control->setSubTitleText(QObject::tr("Preparing workspace"));
```

Change the heading and artwork independently of how the main window starts.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSplashScreenContent.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
