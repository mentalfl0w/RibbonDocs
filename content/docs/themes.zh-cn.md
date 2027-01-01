---
title: 主题
weight: 40
---

经典和现代样式都可搭配浅色或深色调色板。常用角色有 `ribbon`、`field`、`accent`、`selection` 和 `windowBorder`。普通现代窗口可绘制边框，最大化和全屏时隐藏。

## Qt Quick

用 [`RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) 提供主题设置。从 `RibbonTheme.palette` 读取当前颜色，需显式指定明暗时使用 `lightPalette` 或 `darkPalette`。用 `RibbonTheme.applyAccent("#007E83")` 应用强调色，用 `RibbonTheme.resetColors()` 恢复默认色。应用可监听 `configurationChanged`，自行保存 `customAccent`、`accentColor` 和 `borderFollowsAccent`。

## Qt Widgets

用 `RibbonUIWidget::setWidgetTheme(&window, dark, modern, accent)` 为窗口或子树设置主题，调用 `widgetPalette(widget)` 读取颜色。可嵌入 [`RibbonUIWidget::RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) 作为设置界面。应用可自行持久化设置，并按需应用到各窗口和 QML 引擎。
