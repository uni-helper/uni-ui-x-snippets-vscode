# @uni-helper/uni-ui-x-snippets-vscode

<p align="center">
  <img
    src="https://cdn.jsdelivr.net/gh/uni-helper/uni-ui-x-snippets-vscode@main/logo.png"
    alt="logo"
    width="256"
    height="256"
  >
</p>

<p align="center">
  <a
    href="https://github.com/uni-helper/uni-ui-x-snippets-vscode/blob/main/LICENSE"
    ><img
      src="https://img.shields.io/github/license/uni-helper/uni-ui-x-snippets-vscode?labelColor=005947&color=eee&style=for-the-badge"
      alt="License"
    ></a
  >
  <a href="https://github.com/uni-helper/uni-ui-x-snippets-vscode/stargazers"
    ><img
      src="https://img.shields.io/github/stars/uni-helper/uni-ui-x-snippets-vscode?labelColor=005947&color=eee&style=for-the-badge"
      alt="GitHub Stars"
    ></a
  >
  <a
    href="https://marketplace.visualstudio.com/items?itemName=uni-helper.uni-ui-x-snippets-vscode"
    ><img
      src="https://vsmarketplacebadges.dev/version-short/uni-helper.uni-ui-x-snippets-vscode.svg?labelColor=005947&color=eee&style=for-the-badge"
      alt="VSCode version"
    ></a
  >
  <a
    href="https://marketplace.visualstudio.com/items?itemName=uni-helper.uni-ui-x-snippets-vscode"
    ><img
      src="https://vsmarketplacebadges.dev/downloads-short/uni-helper.uni-ui-x-snippets-vscode.svg?labelColor=005947&color=eee&style=for-the-badge"
      alt="VSCode downloads"
    ></a
  >
</p>
<p align="center">
  <a href="https://github.com/ModyQyW"
    ><img
      src="https://img.shields.io/badge/Author%20%26%20Maintainer-ModyQyW-blue?style=for-the-badge"
      alt="Author & Maintainer"
    ></a
  >
</p>

为 [uni-app x](https://doc.dcloud.net.cn/uni-app-x/) 的 [uni-ui x](https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/) 提供基本能力代码片段。

> **请考虑持续[赞助](https://github.com/ModyQyW/sponsors)以维持该项目的持续健康发展，非常感谢！🙏**

[改动日志](https://github.com/uni-helper/uni-ui-x-snippets-vscode/blob/main/CHANGELOG.md)

想让 `uni-app` 开发变得更直观、高效？想要更好的 `uni-app` 开发体验？不妨看看 [uni-helper 主页](https://uni-helper.js.org) 和 [uni-helper GitHub Organization](https://github.com/uni-helper)！

## 插件特性

- uni-ui x 基本能力代码片段
- 支持在 uni-app x 的 `.uvue` 文件中使用
- 参考 [uni-ui x 官方组件文档](https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/)
- 参考 [Vue.js 3 风格指南](https://cn.vuejs.org/style-guide/)

**插件和文档的冲突之处，请以文档为准。**

## 使用

安装插件后重启 VSCode 即可。

## UVUE

| API                           | Prefix                                                                                                           | Description                                                                                                                                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<uni-badge-view>`            | `uni-badge-view`, `<uni-badge-view>`, `UniBadgeView`, `<UniBadgeView>`                                           | uni-ui x 数字角标组件，用于显示红点、数字或文字提醒。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-badge-view>。                          |
| `<uni-backarrow-circle>`      | `uni-backarrow-circle`, `<uni-backarrow-circle>`, `UniBackarrowCircle`, `<UniBackarrowCircle>`                   | uni-ui x 带圆形背景的返回箭头组件，开启 auto-back 后自动返回上一页。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-backarrow-circle>。     |
| `<uni-calendar-picker>`       | `uni-calendar-picker`, `<uni-calendar-picker>`, `UniCalendarPicker`, `<UniCalendarPicker>`                       | uni-ui x 日期选择器，点击触发区弹出日历弹层，支持单日选择与日期范围选择。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-calendar-picker>。 |
| `<uni-calendar-view>`         | `uni-calendar-view`, `<uni-calendar-view>`, `UniCalendarView`, `<UniCalendarView>`                               | uni-ui x 内嵌在页面中的日历视图组件，支持月份切换、日期选择与范围限制。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-calendar-view>。     |
| `<uni-collapse>`              | `uni-collapse`, `<uni-collapse>`, `UniCollapse`, `<UniCollapse>`                                                 | uni-ui x 折叠面板容器，包含多个 uni-collapse-item，支持手风琴模式。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-collapse>。              |
| `<uni-collapse-item>`         | `uni-collapse-item`, `<uni-collapse-item>`, `UniCollapseItem`, `<UniCollapseItem>`                               | uni-ui x 折叠面板项，包含标题栏和内容区，支持自定义标题插槽。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-collapse>。                    |
| `<uni-combobox>`              | `uni-combobox`, `<uni-combobox>`, `UniCombobox`, `<UniCombobox>`                                                 | uni-ui x 组合框组件，支持单选选择，也可通过 input 插槽切换为可输入组合框。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-combobox>。       |
| `<uni-data-checkbox>`         | `uni-data-checkbox`, `<uni-data-checkbox>`, `UniDataCheckbox`, `<UniDataCheckbox>`                               | uni-ui x 枚举类平铺型选择组件，支持单选、多选和多种展示模式。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-data-checkbox>。               |
| `<uni-data-picker>`           | `uni-data-picker`, `<uni-data-picker>`, `UniDataPicker`, `<UniDataPicker>`                                       | uni-ui x 级联选择器，支持单列和多列级联选择，数据可来自本地或 uniCloud。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-data-picker>。      |
| `<uni-data-picker-view>`      | `uni-data-picker-view`, `<uni-data-picker-view>`, `UniDataPickerView`, `<UniDataPickerView>`                     | uni-ui x 内嵌在页面中的级联选择面板，支持本地与 uniCloud 数据。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-data-picker>。               |
| `<uni-data-vertical-marquee>` | `uni-data-vertical-marquee`, `<uni-data-vertical-marquee>`, `UniDataVerticalMarquee`, `<UniDataVerticalMarquee>` | uni-ui x 上下滚动文字组件，绑定数组数据并定时上下轮播。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-data-vertical-marquee>。             |
| `<uni-drag-cell>`             | `uni-drag-cell`, `<uni-drag-cell>`, `UniDragCell`, `<UniDragCell>`                                               | uni-ui x 可拖拽单元格组件，通过 v-model 绑定数组并支持拖拽排序与删除。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-drag-cell>。          |
| `<uni-easyinput>`             | `uni-easyinput`, `<uni-easyinput>`, `UniEasyinput`, `<UniEasyinput>`                                             | uni-ui x 增强输入框，包装原生 input 和 textarea，提供清空、密码显隐和左右插槽。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-easyinput>。 |
| `<uni-expandable-text>`       | `uni-expandable-text`, `<uni-expandable-text>`, `UniExpandableText`, `<UniExpandableText>`                       | uni-ui x 折叠文本组件，按指定行数截断文本并显示展开或收起触发器。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-expandable-text>。         |
| `<uni-fab-button>`            | `uni-fab-button`, `<uni-fab-button>`, `UniFabButton`, `<UniFabButton>`                                           | uni-ui x 悬浮加号按钮组件，常用于页面右下角的悬浮操作入口。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-fab-button>。                    |
| `<uni-file-picker>`           | `uni-file-picker`, `<uni-file-picker>`, `UniFilePicker`, `<UniFilePicker>`                                       | uni-ui x 文件选择上传组件，可选择图片、视频等文件并上传到当前服务空间。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-file-picker>。       |
| `<uni-forms>`                 | `uni-forms`, `<uni-forms>`, `UniForms`, `<UniForms>`                                                             | uni-ui x 表单容器，通过 v-model 收集字段值并提供字段校验和重置能力。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-forms>。                |
| `<uni-forms-item>`            | `uni-forms-item`, `<uni-forms-item>`, `UniFormsItem`, `<UniFormsItem>`                                           | uni-ui x 表单项，包裹输入控件并显示标签、说明和校验错误信息。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-forms>。                       |
| `<uni-icons>`                 | `uni-icons`, `<uni-icons>`, `UniIcons`, `<UniIcons>`                                                             | uni-ui x 适用于 uni-app x 蒸汽模式的字体图标组件。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-icons>。                                  |
| `<uni-index-bar>`             | `uni-index-bar`, `<uni-index-bar>`, `UniIndexBar`, `<UniIndexBar>`                                               | uni-ui x 索引条组件，配合 list-view 展示字母索引并抛出选择事件。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-index-bar>。                |
| `<uni-link>`                  | `uni-link`, `<uni-link>`, `UniLink`, `<UniLink>`                                                                 | uni-ui x 链接组件，点击后通过内置或外部浏览器打开链接。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-link>。                              |
| `<uni-nav-bar>`               | `uni-nav-bar`, `<uni-nav-bar>`, `UniNavBar`, `<UniNavBar>`                                                       | uni-ui x 自定义导航栏组件，用于页面顶部导航并支持左右插槽。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-nav-bar>。                       |
| `<uni-number-box>`            | `uni-number-box`, `<uni-number-box>`, `UniNumberBox`, `<UniNumberBox>`                                           | uni-ui x 带加减按钮的数字输入框，常用于购物车商品数量选择。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-number-box>。                    |
| `<uni-rate>`                  | `uni-rate`, `<uni-rate>`, `UniRate`, `<UniRate>`                                                                 | uni-ui x 评分组件，支持只读展示与点击评分。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-rate>。                                          |
| `<uni-refresh-box>`           | `uni-refresh-box`, `<uni-refresh-box>`, `UniRefreshBox`, `<UniRefreshBox>`                                       | uni-ui x 自定义下拉刷新组件，配合 scroll-view 或 list-view 使用。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-refresh-box>。             |
| `<uni-sidebar>`               | `uni-sidebar`, `<uni-sidebar>`, `UniSidebar`, `<UniSidebar>`                                                     | uni-ui x 侧边滚动导航组件，基于 list-view / list-item 实现并抛出交互事件。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-sidebar>。        |
| `<uni-tab>`                   | `uni-tab`, `<uni-tab>`, `UniTab`, `<UniTab>`                                                                     | uni-ui x 选项卡容器组件，配合 uni-tab-content 和 uni-tab-bar 使用。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-tab>。                   |
| `<uni-tab-bar>`               | `uni-tab-bar`, `<uni-tab-bar>`, `UniTabBar`, `<UniTabBar>`                                                       | uni-ui x 底部选项卡栏组件，作为 uni-tab 的底部栏容器。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-tab>。                                |
| `<uni-tab-item>`              | `uni-tab-item`, `<uni-tab-item>`, `UniTabItem`, `<UniTabItem>`                                                   | uni-ui x 选项卡项组件，支持角标显示并由 uni-tab 统一处理切换。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-tab>。                        |
| `<uni-tab-content>`           | `uni-tab-content`, `<uni-tab-content>`, `UniTabContent`, `<UniTabContent>`                                       | uni-ui x 选项卡内容组件，负责内容注册、懒渲染和显示切换。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-tab>。                             |
| `<uni-tab-midbutton>`         | `uni-tab-midbutton`, `<uni-tab-midbutton>`, `UniTabMidbutton`, `<UniTabMidbutton>`                               | uni-ui x 选项卡中间悬浮按钮组件，为中间按钮预留位置。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-tab>。                                 |
| `<uni-time-format>`           | `uni-time-format`, `<uni-time-format>`, `UniTimeFormat`, `<UniTimeFormat>`                                       | uni-ui x 时间格式化展示组件，支持绝对时间与相对时间。更多信息查看 <https://doc.dcloud.net.cn/uni-app-x/component/uni-ui-x/uni-time-format>。                         |

## 参与贡献

欢迎通过 Issue 或 Pull Request 参与改进本项目。开始前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)，了解项目结构、本地开发流程、测试方式与提交规范。

## 许可证

[MIT](https://github.com/uni-helper/uni-ui-x-snippets-vscode/blob/main/LICENSE) © 2020-present [uni-helper](https://github.com/uni-helper) & Collaborators
