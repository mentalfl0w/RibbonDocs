---
linkTitle: RibbonSplashScreen
title: 启动页
type: docs
weight: 150
---

## 1 概述

在主窗口就绪前显示启动阶段的信息。

- 父类：QML 为 `Window`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `homeUrl` | `string` | 启动后要加载的主窗口 QML URL。 |
| `homeArgs` | `var` | 传给主窗口的初始属性。 |
| `contentArgs` | `alias` | 传给启动页内容的初始属性。 |
| `delayMS` | `real` | 启动等待时间，单位为毫秒。 |
| `releaseContentOnFinish` | `bool` | 启动完成后是否释放启动页内容。 |
| `showLoadingLog()` | `function` | 更新加载状态。 |
| `finished()` | `signal` | 启动页流程完成后发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setContentWidget(QWidget *content)` | 设置随原生浮层展示的内容控件。 |
| `start(QWidget *homeWindow)` | 使用传入的主窗口启动启动页流程。 |
| `delayMS` | 启动等待时间，单位为毫秒。 |
| `releaseContentOnFinish` | 启动完成后是否释放启动页内容。 |
| `showLoadingLog(const QString &message, const QVariant &details = {})` | 更新加载状态。 |
| `finished()` | 启动页流程完成后发出。 |

## 3 示例代码

### 3.1 QML

在同一目录放置 MainWindow.qml。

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

QML 的 homeUrl 应指向主窗口组件。C++ 中通过 start(mainWindow) 开始启动流程。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonSplashScreen.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonoverlays.h)

相关组件 · [`RibbonSplashScreenContent`]({{< relref "/docs/overlays/splashscreencontent" >}})
