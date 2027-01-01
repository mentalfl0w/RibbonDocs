---
title: RibbonUI 1.3 documentation
weight: 1
---

Choose Qt Quick for a QML application or Qt Widgets for a C++ desktop application. Both use the shared Core. The native Widgets build can run independently of Qt Quick and QWindowKit.


| Module | Integration |
| --- | --- |
| `RibbonUICore` | C++17 types, palettes, metrics and icon identifiers via `RibbonUI::Core` |
| `RibbonUIQML` | `import RibbonUI` and CMake target `RibbonUI::QML` |
| `RibbonUIWidget` | Native controls via `RibbonUI::Widget` and `<RibbonUIWidget/ribbonwidgets.h>` |


- [Get started]({{< relref "getting-started" >}})
- [Component catalog]({{< relref "menu_page" >}})
- [Design tools]({{< relref "design-tools" >}})
- [Themes]({{< relref "themes" >}})
- [Template and migration]({{< relref "template" >}})

[RibbonTemplate](https://github.com/mentalfl0w/RibbonTemplate) provides a starter application for either frontend. [RibbonUIAPP](https://github.com/mentalfl0w/RibbonUI/tree/HEAD/apps/RibbonUIAPP) is the library's component gallery.
