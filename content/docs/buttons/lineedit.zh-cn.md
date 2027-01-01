---
linkTitle: RibbonLineEdit
title: 单行输入框
type: docs
weight: 60
---

## 1 概述

编辑单行文字，可显示前缀图标和清空按钮。

- 父类：QML 为 `TextField`，Widgets 为 `QLineEdit`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `string` | 界面显示的文字或正文。 |
| `placeholderText` | `string` | 输入为空时显示的提示。 |
| `iconSource` | `int` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `showClearBtn` | `bool` | 是否显示清空当前内容的按钮。 |
| `commit()` | `signal` | 触发控件的确认操作时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setText(const QString &)` | 界面显示的文字或正文。 |
| `setPlaceholderText(const QString &)` | 输入为空时显示的提示。 |
| `setIconSource(int value)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `setShowClearBtn(bool enabled)` | 是否显示清空当前内容的按钮。 |
| `commit()` | 触发控件的确认操作时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonLineEdit {
    placeholderText: qsTr("Search")
    showClearBtn: true
    onCommit: console.log(text)
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonLineEdit(parent);
control->setPlaceholderText(QObject::tr("Search"));
control->setShowClearBtn(true);
```

需要提交后的值时监听 commit，需要边输入边更新时监听 textChanged。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonLineEdit.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboncontrols.h)
