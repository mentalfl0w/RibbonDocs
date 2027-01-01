---
linkTitle: RibbonMenuItem
title: 菜单项
type: docs
weight: 50
---

## 1 概述

表示菜单中的一条命令，可设置文字、图标与选中状态。

- 父类：QML 为 `MenuItem`，Widgets 为 `RibbonButton`。

[查看本组组件的展示]({{< relref "/docs/overlays#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `iconSource` | `var` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `iconSourceFilled` | `var` | 使用实心样式时所取的备用字形。 |
| `checkable` | `bool` | 是否允许激活时切换选中状态。 |
| `showHighlight` | `bool` | 是否为悬停或选中的菜单项显示高亮。 |
| `triggered()` | `signal` | 菜单操作被触发时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setIconSource(int glyph)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `setIconSourceFilled(int glyph)` | 使用实心样式时所取的备用字形。 |
| `setCheckable(bool)` | 是否允许激活时切换选中状态。 |
| `triggered(bool)` | 菜单操作被触发时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonMenuItem {
    text: qsTr("Show grid")
    checkable: true
    checked: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonMenuItem(parent);
control->setText(QObject::tr("Show grid"));
control->setCheckable(true);
control->setChecked(true);
```

以 QAction 表达命令时使用 RibbonMenu::addAction()，需复用原生按钮形态时使用 RibbonMenuItem。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonMenuItem.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
