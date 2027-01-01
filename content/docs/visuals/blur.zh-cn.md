---
linkTitle: RibbonBlur
title: 背景模糊
type: docs
weight: 20
---

## 1 概述

采样另一个表面，在其上显示带蒙层颜色的模糊效果。

- 父类：QML 为 `RibbonRectangle`，Widgets 为 `RibbonRectangle`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `target` | `Item` | 该组件关联的目标控件或表面。 |
| `targetRect` | `rect` | 目标表面中可选的采样区域。 |
| `enableEffect` | `bool` | 是否启用模糊采样和绘制。 |
| `blurRadius` | `int` | 模糊效果的半径。 |
| `maskColor` | `color` | 覆盖在采样背景上的蒙层颜色。 |
| `maskOpacity` | `real` | 蒙层的不透明度，取值 0–1。 |
| `useSolidBg` | `bool` | 使用实色背景显示后备状态。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setTarget(QWidget *widget)` | 该组件关联的目标控件或表面。 |
| `setTargetRect(QRect region)` | 目标表面中可选的采样区域。 |
| `setEnableEffect(bool value)` | 是否启用模糊采样和绘制。 |
| `setBlurRadius(int value)` | 模糊效果的半径。 |
| `setMaskColor(QColor color)` | 覆盖在采样背景上的蒙层颜色。 |
| `setMaskOpacity(qreal value)` | 蒙层的不透明度，取值 0–1。 |
| `setUseSolidBg(bool value)` | 使用实色背景显示后备状态。 |

## 3 示例代码

### 3.1 QML

将 target 绑定到需要模糊的独立背景项的 ID。

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

Item {
    width: 240
    height: 100
    Rectangle {
        id: backdrop
        anchors.fill: parent
        color: "#156082"
        Text { anchors.centerIn: parent; text: qsTr("Background"); color: "white" }
    }
    RibbonBlur {
        anchors.fill: parent
        anchors.margins: 12
        target: backdrop
        enableEffect: true
        blurRadius: 24
        maskOpacity: 0.65
    }
}
```

### 3.2 Widgets

要看到模糊效果，显示浮层前还需用 setTarget() 指向单独的背景控件。

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBlur(parent);
control->setEnableEffect(true);
control->setBlurRadius(24);
control->setMaskOpacity(0.65);
```

把 target 指向要采样的背景，模糊控件应放在被采样的子树之外。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBlur.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)

相关组件 · [`RibbonRectangle`]({{< relref "/docs/visuals/rectangle" >}}) · [`RibbonShadow`]({{< relref "/docs/visuals/shadow" >}})
