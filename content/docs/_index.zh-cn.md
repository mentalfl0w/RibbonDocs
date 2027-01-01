---
title: RibbonUI 1.3 文档
weight: 1
---

QML 应用使用 Qt Quick 前端，C++ 桌面应用可使用原生 Qt Widgets 前端。两者共享 Core。独立的 Widgets 构建无需 Qt Quick 和 QWindowKit。


| 模块 | 接入方式 |
| --- | --- |
| `RibbonUICore` | 通过 `RibbonUI::Core` 使用 C++17 公共类型、调色板、尺寸和图标编号 |
| `RibbonUIQML` | `import RibbonUI`，CMake 目标为 `RibbonUI::QML` |
| `RibbonUIWidget` | 链接 `RibbonUI::Widget` 并引入 `<RibbonUIWidget/ribbonwidgets.h>` 使用原生控件 |


- [快速接入]({{< relref "getting-started" >}})
- [组件索引]({{< relref "menu_page" >}})
- [设计工具]({{< relref "design-tools" >}})
- [主题]({{< relref "themes" >}})
- [项目模板与迁移]({{< relref "template" >}})

[RibbonTemplate](https://github.com/mentalfl0w/RibbonTemplate) 提供两种前端的应用起点。[RibbonUIAPP](https://github.com/mentalfl0w/RibbonUI/tree/HEAD/apps/RibbonUIAPP) 用于浏览库的组件与交互。
