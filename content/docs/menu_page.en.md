---
title: Component catalog
weight: 20
---

Browse the **59 component types** shared by Qt Quick and native Qt Widgets. Import `RibbonUI` in QML or use the `RibbonUIWidget::` namespace in C++.

[Getting started]({{< relref "getting-started" >}}) · [Design tools]({{< relref "design-tools" >}}) · [Project template]({{< relref "template" >}})

Browse each component for its QML properties and signals, native Widgets API, and examples. The QML examples use the Qt 6 imports. On Qt 5.15 use the versioned imports in the [getting started guide]({{< relref "getting-started" >}}). For the C++ examples, put the includes at file scope and run the statements inside a function with `parent` set to an existing widget.

## Window and ribbon {#window-and-ribbon}

| Component | C++ base class |
| --- | --- |
| [`RibbonTabButton`]({{< relref "/docs/window/tabbutton" >}}) | `QAbstractButton` |
| [`RibbonTabGroup`]({{< relref "/docs/window/tabgroup" >}}) | `QWidget` |
| [`RibbonTabPage`]({{< relref "/docs/window/tabpage" >}}) | `QScrollArea` |
| [`RibbonTabBar`]({{< relref "/docs/window/tabbar" >}}) | `QWidget` |
| [`RibbonView`]({{< relref "/docs/window/view" >}}) | `QWidget` |
| [`RibbonTitleBar`]({{< relref "/docs/window/titlebar" >}}) | `QWidget` |
| [`RibbonBottomBar`]({{< relref "/docs/window/bottombar" >}}) | `QWidget` |
| [`RibbonWindow`]({{< relref "/docs/window/window" >}}) | `QWidget` |
| [`RibbonBackStageGroup`]({{< relref "/docs/window/backstagegroup" >}}) | `QWidget` |
| [`RibbonBackStagePage`]({{< relref "/docs/window/backstagepage" >}}) | `RibbonBackStageGroup` |
| [`RibbonBackStageMenuItem`]({{< relref "/docs/window/backstagemenuitem" >}}) | `QAbstractButton` |
| [`RibbonBackStageView`]({{< relref "/docs/window/backstageview" >}}) | `QWidget` |

## Buttons and input {#buttons-and-input}

| Component | C++ base class |
| --- | --- |
| [`RibbonButton`]({{< relref "/docs/buttons/button" >}}) | `QToolButton` |
| [`RibbonPushButton`]({{< relref "/docs/buttons/pushbutton" >}}) | `RibbonButton` |
| [`RibbonSwitchButton`]({{< relref "/docs/buttons/switchbutton" >}}) | `QCheckBox` |
| [`RibbonCheckBox`]({{< relref "/docs/buttons/checkbox" >}}) | `QCheckBox` |
| [`RibbonRadioButton`]({{< relref "/docs/buttons/radiobutton" >}}) | `QRadioButton` |
| [`RibbonLineEdit`]({{< relref "/docs/buttons/lineedit" >}}) | `QLineEdit` |
| [`RibbonTextEdit`]({{< relref "/docs/buttons/textedit" >}}) | `QPlainTextEdit` |
| [`RibbonComboBox`]({{< relref "/docs/buttons/combobox" >}}) | `QComboBox` |
| [`RibbonSpinBox`]({{< relref "/docs/buttons/spinbox" >}}) | `QSpinBox` |
| [`RibbonSlider`]({{< relref "/docs/buttons/slider" >}}) | `QSlider` |
| [`RibbonScrollBar`]({{< relref "/docs/buttons/scrollbar" >}}) | `QScrollBar` |
| [`RibbonScrollIndicator`]({{< relref "/docs/buttons/scrollindicator" >}}) | `QWidget` |
| [`RibbonSwatchColorPicker`]({{< relref "/docs/buttons/swatchcolorpicker" >}}) | `QWidget` |
| [`RibbonColorPicker`]({{< relref "/docs/buttons/colorpicker" >}}) | `QWidget` |
| [`RibbonDatePicker`]({{< relref "/docs/buttons/datepicker" >}}) | `QWidget` |

## Progress and pagination {#progress-and-pagination}

| Component | C++ base class |
| --- | --- |
| [`RibbonProgressBar`]({{< relref "/docs/progress/progressbar" >}}) | `RibbonAnimation` |
| [`RibbonProgressRing`]({{< relref "/docs/progress/progressring" >}}) | `RibbonProgressBar` |
| [`RibbonBusyBar`]({{< relref "/docs/progress/busybar" >}}) | `RibbonAnimation` |
| [`RibbonBusyRing`]({{< relref "/docs/progress/busyring" >}}) | `RibbonAnimation` |
| [`RibbonPageIndicator`]({{< relref "/docs/progress/pageindicator" >}}) | `QWidget` |

## Tables and views {#tables-and-views}

| Component | C++ base class |
| --- | --- |
| [`RibbonTableView`]({{< relref "/docs/views/tableview" >}}) | `QTableView` |
| [`RibbonDelegateChoice`]({{< relref "/docs/views/delegatechoice" >}}) | `QStyledItemDelegate` |
| [`RibbonPaperView`]({{< relref "/docs/views/paperview" >}}) | `RibbonView` |
| [`RibbonMessageListView`]({{< relref "/docs/views/messagelistview" >}}) | `QScrollArea` |

## Notifications and overlays {#notifications-and-overlays}

| Component | C++ base class |
| --- | --- |
| [`RibbonMessage`]({{< relref "/docs/overlays/message" >}}) | `QWidget` |
| [`RibbonMessageBar`]({{< relref "/docs/overlays/messagebar" >}}) | `QWidget` |
| [`RibbonMessageBarGroup`]({{< relref "/docs/overlays/messagebargroup" >}}) | `QWidget` |
| [`RibbonMenu`]({{< relref "/docs/overlays/menu" >}}) | `QMenu` |
| [`RibbonMenuItem`]({{< relref "/docs/overlays/menuitem" >}}) | `RibbonButton` |
| [`RibbonMenuSeparator`]({{< relref "/docs/overlays/menuseparator" >}}) | `QWidget` |
| [`RibbonTextBoxMenu`]({{< relref "/docs/overlays/textboxmenu" >}}) | `RibbonMenu` |
| [`RibbonToolTip`]({{< relref "/docs/overlays/tooltip" >}}) | `QLabel` |
| [`RibbonPopup`]({{< relref "/docs/overlays/popup" >}}) | `QWidget` |
| [`RibbonPopupDialog`]({{< relref "/docs/overlays/popupdialog" >}}) | `RibbonPopup` |
| [`RibbonTourContent`]({{< relref "/docs/overlays/tourcontent" >}}) | `QWidget` |
| [`RibbonTourItem`]({{< relref "/docs/overlays/touritem" >}}) | `QObject` |
| [`RibbonTour`]({{< relref "/docs/overlays/tour" >}}) | `RibbonPopup` |
| [`RibbonSplashScreenContent`]({{< relref "/docs/overlays/splashscreencontent" >}}) | `QWidget` |
| [`RibbonSplashScreen`]({{< relref "/docs/overlays/splashscreen" >}}) | `QWidget` |

## Themes and effects {#themes-and-effects}

| Component | C++ base class |
| --- | --- |
| [`RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) | `QWidget` |
| [`RibbonBlur`]({{< relref "/docs/visuals/blur" >}}) | `RibbonRectangle` |
| [`RibbonShadow`]({{< relref "/docs/visuals/shadow" >}}) | `QGraphicsDropShadowEffect` |
| [`RibbonIcon`]({{< relref "/docs/visuals/icon" >}}) | `QWidget` |
| [`RibbonText`]({{< relref "/docs/visuals/text" >}}) | `QTextEdit` |
| [`RibbonSurface`]({{< relref "/docs/visuals/surface" >}}) | `QWidget` |
| [`RibbonRectangle`]({{< relref "/docs/visuals/rectangle" >}}) | `RibbonSurface` |
| [`RibbonObject`]({{< relref "/docs/visuals/object" >}}) | `QObject` |
