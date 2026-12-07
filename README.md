# React Todo List · 待办清单

在 **New Item** 输入任务后按回车或点 **Add**。勾选任务可以标记完成，再点一次可恢复待办，点 **Delete** 可移除该项。清单自动保存在当前浏览器的 `localStorage`，刷新页面后可以继续使用。

![待办清单中有三项任务，前两项已勾选，Buy flowers 仍待完成](docs/screenshots/todo-list.png)

## 本地运行

在仓库根目录执行以下命令，打开终端输出的本地地址，通常是 <http://localhost:5173>。

```sh
npm ci
npm run dev
```

`npm run build` 生成 `dist/`，`npm run preview` 可在本地预览构建结果。

## 实现与参考

`NewTodoForm` 接收输入，`TodoList` 和 `TodoItem` 渲染列表与复选框。`App` 使用 React Hooks 更新任务并将变化写入浏览器存储。开发环境使用 Vite 和 React SWC 插件。

- [项目参考的 B 站教程](https://www.bilibili.com/video/BV1kH4y117yr)
- [Vite React SWC 插件](https://github.com/vitejs/vite-plugin-react/tree/main/packages/plugin-react-swc)
