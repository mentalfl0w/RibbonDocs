---
title: Component catalog
weight: 20
---

Browse the **59 component types** shared by Qt Quick and native Qt Widgets. Import `RibbonUI` in QML or use the `RibbonUIWidget::` namespace in C++.

[Getting started]({{< relref "getting-started" >}}) · [Design tools]({{< relref "design-tools" >}}) · [Project template]({{< relref "template" >}})

## Window and ribbon {#window-and-ribbon}

| Component | C++ base class |
| --- | --- |
| `RibbonTabButton` | `QAbstractButton` |
| `RibbonTabGroup` | `QWidget` |
| `RibbonTabPage` | `QScrollArea` |
| `RibbonTabBar` | `QWidget` |
| `RibbonView` | `QWidget` |
| `RibbonTitleBar` | `QWidget` |
| `RibbonBottomBar` | `QWidget` |
| `RibbonWindow` | `QWidget` |
| `RibbonBackStageGroup` | `QWidget` |
| `RibbonBackStagePage` | `RibbonBackStageGroup` |
| `RibbonBackStageMenuItem` | `QAbstractButton` |
| `RibbonBackStageView` | `QWidget` |

## Buttons and input {#buttons-and-input}

| Component | C++ base class |
| --- | --- |
| [`RibbonButton`]({{< relref "buttons/button" >}}) | `QToolButton` |
| [`RibbonPushButton`]({{< relref "buttons/pushbutton" >}}) | `RibbonButton` |
| [`RibbonSwitchButton`]({{< relref "buttons/switchbutton" >}}) | `QCheckBox` |
| `RibbonCheckBox` | `QCheckBox` |
| `RibbonRadioButton` | `QRadioButton` |
| `RibbonLineEdit` | `QLineEdit` |
| `RibbonTextEdit` | `QPlainTextEdit` |
| `RibbonComboBox` | `QComboBox` |
| `RibbonSpinBox` | `QSpinBox` |
| `RibbonSlider` | `QSlider` |
| `RibbonScrollBar` | `QScrollBar` |
| `RibbonScrollIndicator` | `QWidget` |
| `RibbonSwatchColorPicker` | `QWidget` |
| `RibbonColorPicker` | `QWidget` |
| `RibbonDatePicker` | `QWidget` |

## Progress and pagination {#progress-and-pagination}

| Component | C++ base class |
| --- | --- |
| `RibbonProgressBar` | `RibbonAnimation` |
| `RibbonProgressRing` | `RibbonProgressBar` |
| `RibbonBusyBar` | `RibbonAnimation` |
| `RibbonBusyRing` | `RibbonAnimation` |
| `RibbonPageIndicator` | `QWidget` |

## Tables and views {#tables-and-views}

| Component | C++ base class |
| --- | --- |
| `RibbonTableView` | `QTableView` |
| `RibbonDelegateChoice` | `QStyledItemDelegate` |
| `RibbonPaperView` | `RibbonView` |
| `RibbonMessageListView` | `QScrollArea` |

## Notifications and overlays {#notifications-and-overlays}

| Component | C++ base class |
| --- | --- |
| `RibbonMessage` | `QWidget` |
| `RibbonMessageBar` | `QWidget` |
| `RibbonMessageBarGroup` | `QWidget` |
| `RibbonMenu` | `QMenu` |
| `RibbonMenuItem` | `RibbonButton` |
| `RibbonMenuSeparator` | `QWidget` |
| `RibbonTextBoxMenu` | `RibbonMenu` |
| `RibbonToolTip` | `QLabel` |
| `RibbonPopup` | `QWidget` |
| `RibbonPopupDialog` | `RibbonPopup` |
| `RibbonTourContent` | `QWidget` |
| `RibbonTourItem` | `QObject` |
| `RibbonTour` | `RibbonPopup` |
| `RibbonSplashScreenContent` | `QWidget` |
| `RibbonSplashScreen` | `QWidget` |

## Themes and effects {#themes-and-effects}

| Component | C++ base class |
| --- | --- |
| [`RibbonThemeCenter`]({{< relref "themes" >}}) | `QWidget` |
| `RibbonBlur` | `RibbonRectangle` |
| `RibbonShadow` | `QGraphicsDropShadowEffect` |
| `RibbonIcon` | `QWidget` |
| `RibbonText` | `QTextEdit` |
| `RibbonSurface` | `QWidget` |
| `RibbonRectangle` | `RibbonSurface` |
| `RibbonObject` | `QObject` |
