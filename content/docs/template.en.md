---
title: Template and migration
weight: 50
---

[RibbonTemplate](https://github.com/mentalfl0w/RibbonTemplate) provides Qt Quick and native Qt Widgets starters. Choose `QML` or `Widgets` with `RIBBON_TEMPLATE_BACKEND`. Clone the template with its pinned RibbonUI dependency. Set `QT_ROOT` to the Qt 6.12.1 LTS desktop kit. When migrating from Qt 6.8, use fresh build directories and rebuild your application and any design plugins against the new kit.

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

The executable is under `output/release` or `output/debug` within the chosen build directory. In Quick, change `qml/Qt5/template.qml` or `qml/Qt6/template.qml` and `source/main.cpp`. The native starter begins in `source/widgets_main.cpp`.

## Migrating existing apps

- QML files import the `RibbonUI` module. The Qt 5.15 starter uses the versioned form `import RibbonUI 1.3`. Library resource URLs use the `qrc:/qt/qml/RibbonUI/` prefix.
- C++ Quick launchers use the `RibbonUI::QML` CMake target and the `RibbonUIQML` initialization API. Static Qt 6 builds also link `RibbonUIQMLplugin`, while Qt 5 uses `qml_static_register_types_RibbonUI()`. Use the template launcher as a reference.
- Use `RibbonUICore::` for shared C++ types and `RibbonUIWidget::` for native controls. Rebuild all applications and plugins that use the updated headers.
- For shared QML modules, configure the import root that contains `RibbonUI/qmldir`. During deployment keep this module with the app and use the Qt deployment tools from the same SDK.
- Use a separate build directory for each Qt kit, frontend and linkage mode. RibbonUI's checkout manages QWindowKit for Quick.

[Component catalog]({{< relref "menu_page" >}}) · [Design tools]({{< relref "design-tools" >}})
