---
linkTitle: RibbonPopup
title: Content popup
type: docs
weight: 90
---

## 1 Overview

Shows application content in a ribbon-styled overlay.

- Parent classes: QML `Popup`, Widgets `QWidget`.

[Gallery preview for this group]({{< relref "/docs/overlays#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `showCloseBtn` | `bool` | Shows the popup's close button. |
| `blurEnabled` | `bool` | Enables background blur if supported for the surface. |
| `destroyAfterClose` | `bool` | Releases the popup content after closing. |
| `showContent()` | `function` | Loads the content and presents the popup. |
| `closeContent()` | `function` | Closes the content popup. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setContentWidget(QWidget *widget)` | Installs the native widget hosted inside the popup. |
| `setShowCloseBtn(bool visible)` | Shows the popup's close button. |
| `setBlurEnabled(bool enabled)` | Enables background blur if supported for the surface. |
| `showContent(QWidget *widget, const QVariantMap &args = {})` | Loads the content and presents the popup. |
| `closeContent()` | Closes the content popup. |
| `closed()` | Emitted after the popup closes. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    RibbonButton {
        text: qsTr("Show details")
        onClicked: details.showContent(detailsBody)
    }
    Component {
        id: detailsBody
        RibbonText {
            width: 260
            height: 90
            text: qsTr("Document details")
            viewOnly: true
        }
    }
    RibbonPopup {
        id: details
        showCloseBtn: true
    }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonPopup(parent);
auto *label = new RibbonUIWidget::RibbonText;
label->setText(QObject::tr("Details"));
control->showContent(label);
```

Call showContent() with a QML Component or URL, or a QWidget on the native side.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPopup.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
