---
linkTitle: RibbonDatePicker
title: Date picker
type: docs
weight: 150
---

## 1 Overview

Edits year, month and day directly or selects a date from the calendar popup.

- Parent classes: QML `Row`, Widgets `QWidget`.

![Date picker in RibbonUIAPP, QML left and Widgets right](/imgs/components/date-picker.webp)

## 2 Properties, methods and signals

### 2.1 QML

| API | Type | Purpose |
| --- | --- | --- |
| `currentDate` | `date` | The selected calendar date. |
| `activated(date)` | `signal` | Emitted when the user selects or activates a value. |

### 2.2 Widgets

| API | Purpose |
| --- | --- |
| `setCurrentDate(QDate date)` | The selected calendar date. |
| `currentDateChanged(QDate)` | Emitted when the selected date changes. |
| `activated(QDate)` | Emitted when the user selects or activates a value. |

## 3 Example code

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonDatePicker {
    currentDate: new Date(2026, 0, 15)
    onActivated: function(date) { console.log(date) }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonDatePicker(parent);
control->setCurrentDate(QDate(2026, 1, 15));
```

JavaScript Date uses zero-based months when constructed from numbers. QDate takes months starting at 1.

[QML source](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/RibbonDatePicker.qml) · [Widgets header](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonpickers.h)

Related components · [`RibbonSpinBox`]({{< relref "/docs/buttons/spinbox" >}})
