---
title: 组件索引
weight: 20
---

浏览 Qt Quick 和原生 Qt Widgets 共有的 **59 个组件类型**。QML 端导入 `RibbonUI`，C++ 端使用 `RibbonUIWidget::` 命名空间。

[快速接入]({{< relref "getting-started" >}}) · [设计工具]({{< relref "design-tools" >}}) · [项目模板]({{< relref "template" >}})

## 窗口与功能区 {#window-and-ribbon}

| 组件 | C++ 基类 |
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

## 按钮与输入 {#buttons-and-input}

| 组件 | C++ 基类 |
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

## 进度与分页 {#progress-and-pagination}

| 组件 | C++ 基类 |
| --- | --- |
| `RibbonProgressBar` | `RibbonAnimation` |
| `RibbonProgressRing` | `RibbonProgressBar` |
| `RibbonBusyBar` | `RibbonAnimation` |
| `RibbonBusyRing` | `RibbonAnimation` |
| `RibbonPageIndicator` | `QWidget` |

## 表格与视图 {#tables-and-views}

| 组件 | C++ 基类 |
| --- | --- |
| `RibbonTableView` | `QTableView` |
| `RibbonDelegateChoice` | `QStyledItemDelegate` |
| `RibbonPaperView` | `RibbonView` |
| `RibbonMessageListView` | `QScrollArea` |

## 通知与弹层 {#notifications-and-overlays}

| 组件 | C++ 基类 |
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

## 主题与特效 {#themes-and-effects}

| 组件 | C++ 基类 |
| --- | --- |
| [`RibbonThemeCenter`]({{< relref "themes" >}}) | `QWidget` |
| `RibbonBlur` | `RibbonRectangle` |
| `RibbonShadow` | `QGraphicsDropShadowEffect` |
| `RibbonIcon` | `QWidget` |
| `RibbonText` | `QTextEdit` |
| `RibbonSurface` | `QWidget` |
| `RibbonRectangle` | `RibbonSurface` |
| `RibbonObject` | `QObject` |
