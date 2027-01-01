---
linkTitle: RibbonSplashScreen
title: Splash screen
type: docs
weight: 150
---

## 1 Overview

Displays startup progress until the main window is ready.

- Parent classes: QML `Window`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `homeUrl` | `string` | QML URL of the main window to load after startup. |
| `homeArgs` | `var` | Initial properties passed to the main window. |
| `contentArgs` | `alias` | Initial properties passed to the splash content. |
| `delayMS` | `real` | Startup delay in milliseconds. |
| `releaseContentOnFinish` | `bool` | Releases splash content after startup completes. |
| `showLoadingLog()` | `function` | Updates the loading status message. |
| `finished()` | `signal` | Emitted when the startup presentation completes. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setContentWidget(QWidget *content)` | Installs the native widget hosted inside the popup. |
| `start(QWidget *homeWindow)` | Begins the splash sequence with the supplied main window. |
| `delayMS` | Startup delay in milliseconds. |
| `releaseContentOnFinish` | Releases splash content after startup completes. |
| `showLoadingLog(const QString &message, const QVariant &details = {})` | Updates the loading status message. |
| `finished()` | Emitted when the startup presentation completes. |

## 3 Example code

### 3.1 QML

Supply a MainWindow.qml file in the same directory.

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonSplashScreen {
    homeUrl: Qt.resolvedUrl("MainWindow.qml")
    delayMS: 500
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonSplashScreen(parent);
control->delayMS = 500;
control->setContentWidget(new RibbonUIWidget::RibbonSplashScreenContent);
```

The QML homeUrl should resolve to the main window component. In C++, call start(mainWindow) to begin.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSplashScreen.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

Related components · [`RibbonSplashScreenContent`]({{< relref "/docs/overlays/splashscreencontent" >}})
