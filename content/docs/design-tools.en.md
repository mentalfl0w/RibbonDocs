---
title: Design tools
weight: 30
---

Use the same Qt version, architecture, compiler and compatible build configuration as the host design tool. Run the examples below from RibbonUI's source directory. The Designer launch example uses a Linux single-config generator.

## Qt Widgets Designer {#qt-widgets-designer}

```sh
cmake -S . -B build/designer -DCMAKE_PREFIX_PATH="$QT_ROOT"   -DRIBBONUI_BUILD_QUICK=OFF -DRIBBONUI_BUILD_DESIGNER=ON
cmake --build build/designer --config Release
QT_PLUGIN_PATH="$PWD/build/designer/plugins" "$QT_ROOT/bin/designer"   "$PWD/tests/designer/RibbonDesignerPreview.ui"
```

Find the controls under **RibbonUIWidget** in the Widget Box. Drag individual controls into your form or use **Form → Preview** (`Ctrl+R`) on the six-tab sample. The `RibbonUIWidgetPreview` executable opens the same form independently.

## Qt Creator and Qt Design Studio {#qt-creator}

```sh
cmake -S . -B build/quick-design -DCMAKE_PREFIX_PATH="$QT_ROOT"   -DRIBBONUI_BUILD_QML_DESIGN_PREVIEW=ON
cmake --build build/quick-design --config Release
ctest --test-dir build/quick-design -C Release -R ribbon_qml_design_preview --output-on-failure
```

Open `build/quick-design/design/RibbonUIQML/RibbonDesignPreview.qmlproject` in Qt Creator with the matching Desktop Kit. Open **Design → Form Editor** to inspect the QML form. For Qt 6, start with `RibbonGalleryPreviewForm.ui.qml`. Qt 5.15 also provides individual canvas forms, from `RibbonBasicPreview.ui.qml` through `RibbonOthersPreview.ui.qml`.

Use **Run** (`Ctrl+R`) to switch tabs, play animations and interact with views and popups. Animated indicators show a still state on the Qt 5.15 canvas.

Both previews have **Basic**, **Input**, **Progress**, **Indicator**, **Views** and **Others**. In Progress, drag the slider to update the progress indicators. In Others, open menus and dialogs and add or clear notifications.

[Component catalog]({{< relref "menu_page" >}}) · [Project template]({{< relref "template" >}})
