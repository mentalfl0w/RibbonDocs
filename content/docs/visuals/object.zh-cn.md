---
linkTitle: RibbonObject
title: 属性集合对象
type: docs
weight: 80
---

## 1 概述

把指定的对象属性整理成映射，供菜单、引导等组件读取。

- 父类：QML 为 `QtObject`，Widgets 为 `QObject`。

[查看本组组件的展示]({{< relref "/docs/visuals#preview" >}})

## 2 属性、方法与信号

### 2.1 QML

| 接口 | 类型 | 说明 |
| --- | --- | --- |
| `property_names` | `var` | 要读入映射的 QML 属性名列表。 |
| `properties` | `var` | 从指定属性最近一次采集得到的映射。 |
| `getPropertiesReady()` | `function` | 按属性名单和当前取值重建映射。 |

### 2.2 Widgets

| 接口 | 说明 |
| --- | --- |
| `setPropertyNames(const QStringList &value)` | 要读入映射的原生属性名列表。 |
| `properties()` | 从指定属性最近一次采集得到的映射。 |
| `getPropertiesReady()` | 按属性名单和当前取值重建映射。 |
| `propertiesChanged()` | 原生属性映射刷新后发出。 |

## 3 示例代码

### 3.1 QML

```qml
import QtQuick
import QtQuick.Controls
import RibbonUI

RibbonObject {
    property string caption: qsTr("Settings")
    property_names: ["caption"]
    Component.onCompleted: getPropertiesReady()
}
```

### 3.2 Widgets

```cpp
#include <RibbonUIWidget/ribbonwidgets.h>

auto *control = new RibbonUIWidget::RibbonObject(parent);
control->setProperty("caption", QObject::tr("Settings"));
control->setPropertyNames({QStringLiteral("caption")});
control->getPropertiesReady();
```

属性名单在 QML 叫 property_names，在 Widgets 叫 propertyNames。更新属性值后可重新生成快照。

[QML 源码](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIQML/qml/Qt6/RibbonObject.qml) · [Widgets 头文件](https://github.com/mentalfl0w/RibbonUI/blob/v1.3.0/src/RibbonUIWidget/include/RibbonUIWidget/ribbonvisuals.h)
