<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

本仓库为 Vue 2 示例项目，使用单文件组件（.vue）。
- 根组件管理所有书籍数据（data.books）作为唯一数据源。
- 子组件通过 props 传递数据，通过 $emit 发送事件到父组件。
- 使用 v-for 渲染列表，v-if 显示空列表提示。
- 使用 localStorage 持久化数据。
