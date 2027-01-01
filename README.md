# RibbonDocs

Documentation for the [RibbonUI](https://github.com/mentalfl0w/RibbonUI) Qt component library and [RibbonTemplate](https://github.com/mentalfl0w/RibbonTemplate). English and Simplified Chinese pages live in `content/docs/`. The guides cover both Qt Quick and native Qt Widgets.

RibbonUI 组件库及应用模板的文档仓库。中英文页面位于 `content/docs/`，包含接入、组件索引、设计预览、主题和模板迁移。

## Build locally · 本地构建

Use Hugo Extended 0.134.0 or later with the pinned Hextra theme.

```sh
git submodule update --init --recursive
hugo --panicOnWarning
```

The generated site is in `public/`. Keep the `.en.md` and `.zh-cn.md` pages in sync whenever the public API changes.
