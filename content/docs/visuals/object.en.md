---
linkTitle: RibbonObject
title: Property snapshot object
type: docs
weight: 80
---

## 1 Overview

Collects selected object properties into a map for consumers such as menus or tours.

- Parent classes: QML `QtObject`, Widgets `QObject`.

[Gallery preview for this group]({{< relref "/docs/visuals#preview" >}})

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `property_names` | `var` | List of QML property names to read into the map. |
| `properties` | `var` | The map last collected from the named properties. |
| `getPropertiesReady()` | `function` | Rebuilds the map from the selected property names and current values. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setPropertyNames(const QStringList &value)` | List of native property names to read into the map. |
| `properties()` | The map last collected from the named properties. |
| `getPropertiesReady()` | Rebuilds the map from the selected property names and current values. |
| `propertiesChanged()` | Emitted after the native property map is refreshed. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonObject {
    property string caption: qsTr("Settings")
    property_names: ["caption"]
    Component.onCompleted: getPropertiesReady()
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonObject(parent);
control->setProperty("caption", QObject::tr("Settings"));
control->setPropertyNames({QStringLiteral("caption")});
control->getPropertiesReady();
```

The property list is called property_names in QML and propertyNames in Widgets. Refresh the snapshot after updating the values.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonObject.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
