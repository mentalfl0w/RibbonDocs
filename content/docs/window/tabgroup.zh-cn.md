---
linkTitle: RibbonTabGroup
title: 功能区分组
type: docs
weight: 20
---

## 1 概述

在同一标题下组合相关命令，并可显示扩展入口。

- 父类：QML 为 `Item`，Widgets 为 `QWidget`。

[查看本组组件的展示]({{< relref "/docs/window#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `alias` | 界面显示的文字或正文。 |
| `showBorder` | `alias` | 是否显示分组边界。 |
| `showOpenExternal` | `bool` | 是否显示更多命令的入口。 |
| `externalToolTipText` | `alias` | 更多命令入口的提示文字。 |
| `openExternal()` | `signal` | 触发更多命令入口时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &text)` | 界面显示的文字或正文。 |
| `setShowBorder(bool value)` | 是否显示分组边界。 |
| `setShowOpenExternal(bool value)` | 是否显示更多命令的入口。 |
| `setExternalToolTipText(const QString &text)` | 更多命令入口的提示文字。 |
| `addWidget(QWidget *widget)` | 向分组布局加入子控件。 |
| `openExternal()` | 触发更多命令入口时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTabGroup {
    width: 150
    text: qsTr("Editing")
    RibbonButton { text: qsTr("Find") }
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTabGroup(parent);
control->setText(QObject::tr("Editing"));
auto *find = new RibbonUIWidget::RibbonButton(control);
find->setText(QObject::tr("Find"));
control->addWidget(find);
```

可在 openExternal 中打开这一组的更多设置。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTabGroup.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonshell.h)
