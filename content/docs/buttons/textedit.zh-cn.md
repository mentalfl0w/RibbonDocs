---
linkTitle: RibbonTextEdit
title: 多行输入框
type: docs
weight: 70
---

## 1 概述

在可滚动的输入框中编辑多行纯文本。

- 父类：QML 为 `Item`，Widgets 为 `QPlainTextEdit`。

[查看本组组件的展示]({{< relref "/docs/buttons#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `text` | `alias` | 界面显示的文字或正文。 |
| `placeholderText` | `alias` | 输入为空时显示的提示。 |
| `readOnly` | `alias` | 是否禁止编辑当前文字或数值。 |
| `showClearBtn` | `alias` | 是否显示清空当前内容的按钮。 |
| `iconSource` | `alias` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `maxHeight` | `int` | 多行输入框的最大高度。 |
| `commit()` | `signal` | 触发控件的确认操作时发出。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPlainText(const QString &)` | 编辑器持有的纯文本。 |
| `setPlaceholderText(const QString &)` | 输入为空时显示的提示。 |
| `setReadOnly(bool)` | 是否禁止编辑当前文字或数值。 |
| `setShowClearBtn(bool show)` | 是否显示清空当前内容的按钮。 |
| `setIconSource(int code)` | 常规图标字形，var 类型的接口还可能接受图片 URL。 |
| `commit()` | 触发控件的确认操作时发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonTextEdit {
    width: 240
    placeholderText: qsTr("Add a note")
    showClearBtn: true
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonTextEdit(parent);
control->setPlaceholderText(QObject::tr("Add a note"));
control->setShowClearBtn(true);
```

QML 直接使用 text。原生端沿用 QPlainTextEdit 的纯文本接口。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonTextEdit.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribboninputs.h)
