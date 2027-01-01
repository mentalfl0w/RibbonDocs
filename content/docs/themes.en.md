---
title: Themes
weight: 40
---

Classic and Modern styles can each use a light or dark palette. Common roles include `ribbon`, `field`, `accent`, `selection` and `windowBorder`. The restored Modern window can draw a border, which is suppressed when maximized or fullscreen.

## Qt Quick

Use [`RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) to expose theme settings. Read `RibbonTheme.palette` for the active palette or `lightPalette` and `darkPalette` for explicitly themed controls. Call `RibbonTheme.applyAccent("#007E83")` to apply an accent or `RibbonTheme.resetColors()` to restore defaults. On `configurationChanged` your app can persist `customAccent`, `accentColor` and `borderFollowsAccent`.

## Qt Widgets

Call `RibbonUIWidget::setWidgetTheme(&window, dark, modern, accent)` for a window or subtree and use `widgetPalette(widget)` to read its colors. See [`RibbonUIWidget::RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) for an embeddable editor. The application can persist its settings and apply them to each window and each QML engine as appropriate.
