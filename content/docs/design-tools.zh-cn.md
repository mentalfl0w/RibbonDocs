---
title: 设计工具
weight: 30
---

使用与设计工具匹配的 Qt 版本、架构、编译器及构建配置。以下命令从 RibbonUI 源码目录运行。Designer 启动命令以 Linux 单配置生成器为例。

## Qt Widgets Designer {#qt-widgets-designer}

```sh
cmake -S . -B build/designer -DCMAKE_PREFIX_PATH="$QT_ROOT"   -DRIBBONUI_BUILD_QUICK=OFF -DRIBBONUI_BUILD_DESIGNER=ON
cmake --build build/designer --config Release
QT_PLUGIN_PATH="$PWD/build/designer/plugins" "$QT_ROOT/bin/designer"   "$PWD/tests/designer/RibbonDesignerPreview.ui"
```

在 Widget Box 的 **RibbonUIWidget** 分类里拖入独立控件，或打开六页示例后使用 **Form → Preview**（`Ctrl+R`）。也可以直接运行 `RibbonUIWidgetPreview` 打开同一表单。

## Qt Creator 与 Qt Design Studio {#qt-creator}

```sh
cmake -S . -B build/quick-design -DCMAKE_PREFIX_PATH="$QT_ROOT"   -DRIBBONUI_BUILD_QML_DESIGN_PREVIEW=ON
cmake --build build/quick-design --config Release
ctest --test-dir build/quick-design -C Release -R ribbon_qml_design_preview --output-on-failure
```

在 Qt Creator 中选择匹配的 Desktop Kit，打开 `build/quick-design/design/RibbonUIQML/RibbonDesignPreview.qmlproject`，进入 **Design → Form Editor** 查看表单。Qt 6 可从 `RibbonGalleryPreviewForm.ui.qml` 开始。Qt 5.15 还提供逐页画布表单，从 `RibbonBasicPreview.ui.qml` 到 `RibbonOthersPreview.ui.qml`。

通过 **Run**（`Ctrl+R`）切换页签、播放动画并操作视图与弹窗。Qt 5.15 画布上的动画指示器显示静态状态。

两种预览都包含 **Basic**、**Input**、**Progress**、**Indicator**、**Views**、**Others**。在 Progress 拖动滑块可以联动进度控件，在 Others 可以打开菜单和弹窗、添加或清空通知。

[组件索引]({{< relref "menu_page" >}}) · [项目模板]({{< relref "template" >}})
