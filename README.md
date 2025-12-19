# Vue 2 阅读清单管理器

示例 Vue 2 单页应用，用于管理个人阅读清单。

主要功能：添加书籍、切换已读/未读、删除、置顶、过滤（全部/已读/未读）、localStorage 持久化。

启动：
1. 安装依赖：npm install
2. 运行开发服务器：npm run dev

实现要点：
- 使用 Vue 2 和单文件组件（.vue）。
- 根组件 App.vue 管理所有书籍数据（data.books），作为唯一数据源。
- 子组件通过 props 传递数据，使用 $emit 向父传递操作事件。
- 使用 v-for 渲染书籍列表，使用 v-if 显示无数据提示。
- 使用 localStorage 持久化数据。
