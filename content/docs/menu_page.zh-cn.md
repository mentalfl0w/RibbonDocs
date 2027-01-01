---
title: 组件索引
weight: 20
---

浏览 Qt Quick 和原生 Qt Widgets 共有的 **59 个组件类型**。QML 端导入 `RibbonUI`，C++ 端使用 `RibbonUIWidget::` 命名空间。

[快速接入]({{< relref "getting-started" >}}) · [设计工具]({{< relref "design-tools" >}}) · [项目模板]({{< relref "template" >}})

点击组件可查看 QML 属性与信号、原生 Widgets 接口和两端示例。QML 示例使用 Qt 6 的导入写法，Qt 5.15 请按[接入指南]({{< relref "getting-started" >}})使用带版本号的导入。C++ 示例把头文件放在文件顶部，其余语句放在函数内，`parent` 代表你的现有控件。

## 窗口与功能区 {#window-and-ribbon}

| 组件 | C++ 基类 |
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

## 按钮与输入 {#buttons-and-input}

| 组件 | C++ 基类 |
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

## 进度与分页 {#progress-and-pagination}

| 组件 | C++ 基类 |
| --- | --- |
| [`RibbonProgressBar`]({{< relref "/docs/progress/progressbar" >}}) | `RibbonAnimation` |
| [`RibbonProgressRing`]({{< relref "/docs/progress/progressring" >}}) | `RibbonProgressBar` |
| [`RibbonBusyBar`]({{< relref "/docs/progress/busybar" >}}) | `RibbonAnimation` |
| [`RibbonBusyRing`]({{< relref "/docs/progress/busyring" >}}) | `RibbonAnimation` |
| [`RibbonPageIndicator`]({{< relref "/docs/progress/pageindicator" >}}) | `QWidget` |

## 表格与视图 {#tables-and-views}

| 组件 | C++ 基类 |
| --- | --- |
| [`RibbonTableView`]({{< relref "/docs/views/tableview" >}}) | `QTableView` |
| [`RibbonDelegateChoice`]({{< relref "/docs/views/delegatechoice" >}}) | `QStyledItemDelegate` |
| [`RibbonPaperView`]({{< relref "/docs/views/paperview" >}}) | `RibbonView` |
| [`RibbonMessageListView`]({{< relref "/docs/views/messagelistview" >}}) | `QScrollArea` |

## 通知与弹层 {#notifications-and-overlays}

| 组件 | C++ 基类 |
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

## 主题与特效 {#themes-and-effects}

| 组件 | C++ 基类 |
| --- | --- |
| [`RibbonThemeCenter`]({{< relref "/docs/visuals/themecenter" >}}) | `QWidget` |
| [`RibbonBlur`]({{< relref "/docs/visuals/blur" >}}) | `RibbonRectangle` |
| [`RibbonShadow`]({{< relref "/docs/visuals/shadow" >}}) | `QGraphicsDropShadowEffect` |
| [`RibbonIcon`]({{< relref "/docs/visuals/icon" >}}) | `QWidget` |
| [`RibbonText`]({{< relref "/docs/visuals/text" >}}) | `QTextEdit` |
| [`RibbonSurface`]({{< relref "/docs/visuals/surface" >}}) | `QWidget` |
| [`RibbonRectangle`]({{< relref "/docs/visuals/rectangle" >}}) | `RibbonSurface` |
| [`RibbonObject`]({{< relref "/docs/visuals/object" >}}) | `QObject` |
