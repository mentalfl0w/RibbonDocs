---
linkTitle: RibbonTour
title: 操作引导
type: docs
weight: 130
---

## 1 概述

按步骤引导用户，并突出当前目标控件。

- 父类：QML 为 `Popup`，Widgets 为 `RibbonPopup`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `targetList` | `var` | 按顺序保存引导步骤数据。 |
| `currentIndex` | `int` | 当前项的索引，从 0 开始。 |
| `preferShowAbove` | `bool` | 是否优先把引导卡片放在目标上方。 |
| `useHighlightOrRect` | `bool` | 选择挖空或描边的目标高亮方式。 |
| `alwaysNotAutoPopup` | `alias` | 记录下次是否跳过自动打开引导。 |
| `refresh()` | `function` | 变化后刷新位置或绘制。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `addItem(RibbonTourItem *item)` | 向容器注册一项。 |
| `setCurrentIndex(int index)` | 当前项的索引，从 0 开始。 |
| `preferShowAbove` | 是否优先把引导卡片放在目标上方。 |
| `useHighlightOrRect` | 选择挖空或描边的目标高亮方式。 |
| `open()` | 打开浮层、菜单、引导或视图。 |
| `next()` | 切换到下一步骤。 |
| `previous()` | 切换到上一步骤。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    RibbonButton {
        id: saveButton
        text: qsTr("Save")
    }
    RibbonButton {
        anchors.left: saveButton.right
        text: qsTr("Start tour")
        onClicked: tour.open()
    }
    RibbonTour {
        id: tour
        preferShowAbove: true
        RibbonTourItem {
            title: qsTr("Save")
            text: qsTr("Save your changes here.")
            target: saveButton
        }
    }
}
```

### 3.2 Widgets

把 setTarget() 中的 parent 换成要高亮的控件。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTour(parent);
auto *step = new RibbonUIWidget::RibbonTourItem(control);
step->setTitle(QObject::tr("Save"));
step->setText(QObject::tr("Save your changes."));
step->setTarget(parent);
control->addItem(step);
```

打开引导前，为每个步骤设置目标。布局明显变化后可调用 refresh。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTour.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

相关组件 · [`RibbonTourItem`]({{< relref "/docs/overlays/touritem" >}}) · [`RibbonTourContent`]({{< relref "/docs/overlays/tourcontent" >}})
