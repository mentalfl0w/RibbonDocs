---
title: Get started
weight: 10
---

Use CMake 3.21 or newer, a C++17 toolchain and the Qt 6.12.1 LTS desktop kit for new applications. Qt 5.15 remains available for compatibility. Qt 5.15 Quick requires Qt Graphical Effects. For Qt 6 Quick, install Qt 5 Compatibility, Shader Tools and Image Formats, plus the matching private development headers if your SDK packages them separately for QWindowKit. Widgets-only builds need Qt Core, Gui and Widgets.

## Qt Quick

Run these commands from your RibbonUI 1.3 source checkout. `QT_ROOT` points to the Qt kit.

```sh
git submodule update --init --recursive
cmake -S . -B build -DCMAKE_PREFIX_PATH="$QT_ROOT" -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Link your launcher to `RibbonUI::QML`. Include `<RibbonUIQML/ribbonqml.h>`, call `RibbonUIQML::initialize()` before constructing `QGuiApplication`, then call `RibbonUIQML::registerWindowTypes()` before loading your scene. Add the build directory's `qml` folder to the engine import path for the shared module.

Use `import RibbonUI` with Qt 6 and `import RibbonUI 1.3` with Qt 5.15. Existing versioned imports such as `import RibbonUI 1.0` still work.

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

## Native Qt Widgets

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

For complete launchers and separate build directories for each frontend, see [RibbonTemplate]({{< relref "template" >}}).
