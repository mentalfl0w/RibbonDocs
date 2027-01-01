---
title: 项目模板与迁移
weight: 50
---

[RibbonTemplate](https://github.com/mentalfl0w/RibbonTemplate) 提供 Qt Quick 和原生 Qt Widgets 两种起步项目，通过 `RIBBON_TEMPLATE_BACKEND` 选择 `QML` 或 `Widgets`。递归克隆模板及其固定的 RibbonUI 依赖，`QT_ROOT` 指向 Qt 6.12.1 LTS Desktop Kit。从 Qt 6.8 迁移时，使用新的构建目录，并用新 Kit 重新编译应用和设计器插件。

```sh
git clone --recursive https://github.com/mentalfl0w/RibbonTemplate.git
cd RibbonTemplate

cmake -S . -B build/quick -DCMAKE_PREFIX_PATH="$QT_ROOT" -DCMAKE_BUILD_TYPE=Release -DRIBBON_TEMPLATE_BACKEND=QML
cmake --build build/quick --config Release
ctest --test-dir build/quick -C Release --output-on-failure

cmake -S . -B build/widgets -DCMAKE_PREFIX_PATH="$QT_ROOT" -DCMAKE_BUILD_TYPE=Release -DRIBBON_TEMPLATE_BACKEND=Widgets
cmake --build build/widgets --config Release
ctest --test-dir build/widgets -C Release --output-on-failure
```

可执行程序位于对应构建目录下的 `output/release` 或 `output/debug`。Quick 版从 `qml/Qt5/template.qml` 或 `qml/Qt6/template.qml` 和 `source/main.cpp` 修改。原生版从 `source/widgets_main.cpp` 修改。

## 迁移既有程序

- QML 文件导入 `RibbonUI` 模块，Qt 5.15 模板使用带版本的 `import RibbonUI 1.3`。库资源 URL 沿用 `qrc:/qt/qml/RibbonUI/` 前缀。
- Quick 启动程序链接 `RibbonUI::QML`，使用 `RibbonUIQML` 初始化 API。Qt 6 静态构建还链接 `RibbonUIQMLplugin`，Qt 5 使用 `qml_static_register_types_RibbonUI()`。可直接参考模板的启动代码。
- C++ 公共类型使用 `RibbonUICore::`，原生控件使用 `RibbonUIWidget::`。升级头文件后重新编译依赖的程序和插件。
- 共享 QML 模块的导入根目录须包含 `RibbonUI/qmldir`。打包时一并部署模块，并使用同一 SDK 提供的 Qt 部署工具。
- 每种 Qt Kit、前端和链接模式分别使用独立构建目录。Quick 所需的 QWindowKit 由 RibbonUI 的源码依赖管理。

[组件索引]({{< relref "menu_page" >}}) · [设计工具]({{< relref "design-tools" >}})
