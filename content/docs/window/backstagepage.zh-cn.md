---
linkTitle: RibbonBackStagePage
title: 后台页面
type: docs
weight: 100
---

## 1 概述

提供后台导航中某一页的内容区域。

- 父类：QML 为 `Item`，Widgets 为 `RibbonBackStageGroup`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `pageName` | `string` | 后台页面标题。 |
| `margins` | `int` | 后台页面内容四周的留白。 |
| `titleFontSize` | `int` | 标题字号，单位为像素。 |
| `contentItem` | `alias` | 承载组件子内容的容器。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPageName(const QString &text)` | 后台页面标题。 |
| `setMargins(int size)` | 后台页面内容四周的留白。 |
| `contentLayout()` | 用于添加原生子控件的布局。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonBackStagePage {
    pageName: qsTr("Settings")
    margins: 12
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonBackStagePage(parent);
control->setPageName(QObject::tr("Settings"));
control->setMargins(12);
```

通过 sourceComponent 或 addPage() 把页面关联到对应的菜单入口。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonBackStagePage.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
