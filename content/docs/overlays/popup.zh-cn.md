---
linkTitle: RibbonPopup
title: 内容浮层
type: docs
weight: 90
---

## 1 概述

以 Ribbon 样式的浮层容器显示应用内容。

- 父类：QML 为 `Popup`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `showCloseBtn` | `bool` | 是否显示浮层的关闭按钮。 |
| `blurEnabled` | `bool` | 在表面支持时启用背景模糊。 |
| `destroyAfterClose` | `bool` | 浮层关闭后是否释放内容。 |
| `showContent()` | `function` | 装入内容并打开浮层。 |
| `closeContent()` | `function` | 关闭内容浮层。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setContentWidget(QWidget *widget)` | 设置随原生浮层展示的内容控件。 |
| `setShowCloseBtn(bool visible)` | 是否显示浮层的关闭按钮。 |
| `setBlurEnabled(bool enabled)` | 在表面支持时启用背景模糊。 |
| `showContent(QWidget *widget, const QVariantMap &args = {})` | 装入内容并打开浮层。 |
| `closeContent()` | 关闭内容浮层。 |
| `closed()` | 浮层关闭后发出。 |

## 3 示例代码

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

用 showContent() 打开 QML Component 或 URL，原生端传入 QWidget。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonPopup.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
