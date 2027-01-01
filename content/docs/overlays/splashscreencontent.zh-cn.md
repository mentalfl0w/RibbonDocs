---
linkTitle: RibbonSplashScreenContent
title: 启动页内容
type: docs
weight: 140
---

## 1 概述

在启动页展示应用标识、标题和加载信息。

- 父类：QML 为 `Rectangle`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `picSource` | `string` | 启动页标识图片的来源。 |
| `labelText` | `var` | 启动页上较小的辅助标签。 |
| `titleText` | `var` | 启动页的产品标题。 |
| `subTitleText` | `var` | 产品标题下方的副标题。 |
| `logText` | `var` | 启动阶段显示的状态文字。 |
| `dealWithLog` | `var` | 用于把加载日志更新到内容区的回调。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPicSource(const QString &source)` | 启动页标识图片的来源。 |
| `setLabelText(const QString &text)` | 启动页上较小的辅助标签。 |
| `setTitleText(const QString &text)` | 启动页的产品标题。 |
| `setSubTitleText(const QString &text)` | 产品标题下方的副标题。 |
| `setLogText(const QString &text)` | 启动阶段显示的状态文字。 |

## 3 示例代码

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

可独立修改文字和图片，无需改动主窗口的启动方式。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSplashScreenContent.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)
