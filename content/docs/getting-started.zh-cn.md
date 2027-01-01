---
title: 快速接入
weight: 10
---

准备 CMake 3.21 或更新版本、C++17 工具链和 Qt 6.12.1 LTS Desktop Kit。既有项目仍可使用 Qt 5.15 兼容构建。Qt 5.15 Quick 需要 Qt Graphical Effects。Qt 6 Quick 需要 Qt 5 Compatibility、Shader Tools 和 Image Formats。如果 SDK 将 Qt 私有开发头文件单独打包，也要安装与 QWindowKit 构建匹配的开发包。仅构建 Widgets 时需要 Qt Core、Gui 和 Widgets。

## Qt Quick

在 RibbonUI 1.3 源码目录执行下列命令，`QT_ROOT` 指向 Qt Kit。

```sh
git submodule update --init --recursive
cmake -S . -B build -DCMAKE_PREFIX_PATH="$QT_ROOT" -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

启动程序链接 `RibbonUI::QML`。引入 `<RibbonUIQML/ribbonqml.h>`，创建 `QGuiApplication` 前调用 `RibbonUIQML::initialize()`，加载场景前调用 `RibbonUIQML::registerWindowTypes()`。使用共享模块时，把构建目录下的 `qml` 加入引擎导入路径。

Qt 6 使用 `import RibbonUI`，Qt 5.15 使用 `import RibbonUI 1.3`。既有项目的 `import RibbonUI 1.0` 仍可使用。

```qml
import QtQuick 2.15
import RibbonUI

RibbonWindow {
    width: 960
    height: 640
    visible: true
    title: "RibbonUI"
}
```

## 原生 Qt Widgets

```cmake
set(RIBBONUI_BUILD_QUICK OFF)
set(RIBBONUI_BUILD_WIDGETS ON)
add_subdirectory(path/to/RibbonUI)
target_link_libraries(myapp PRIVATE RibbonUI::Widget)
```

```cpp
#include <QApplication>
#include <RibbonUIWidget/ribbonwidgets.h>

int main(int argc, char **argv)
{
    QApplication app(argc, argv);
    RibbonUIWidget::RibbonWindow window;
    window.resize(960, 640);
    window.show();
    return app.exec();
}
```

完整启动代码和两种前端的独立构建方式见 [RibbonTemplate]({{< relref "template" >}})。
