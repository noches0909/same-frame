# Svelte And Solid

前端框架的变化很快，即使是同一个框架，不同大版本之间也可能调整核心写法和心智模型。因为我已经比较熟悉 Vue 和 React，所以这里选择用 Svelte 和 Solid 做一次对照学习，重点看它们在语法、响应式、组件组织和项目开发体验上的异同。

这两个框架都不走传统虚拟 DOM 的更新路线，但原因和实现方式并不相同：

- **Svelte** 更像 Vue：使用 `.svelte` 单文件组件，把模板、逻辑和样式组织在同一个组件文件中；Svelte 5 之后通过 runes（如 `$state`、`$derived`、`$effect`）表达响应式。
- **Solid** 更像 React：使用 JSX 和函数组件；但它不是 React 的重渲染模型，而是基于 fine-grained reactivity，只更新真正依赖变化的 DOM 位置。

所以更准确的理解不是“它们一定更快”，而是：它们都试图减少传统虚拟 DOM diff 和组件重渲染带来的额外工作。实际性能仍然取决于项目规模、代码写法、编译结果和运行场景。

> 本文不会重复 Vue、React、HTML、CSS、JSX 等基础概念，主要记录我从已有经验迁移到 Svelte 和 Solid 时需要注意的差异。

## 目录

- [1. 初始印象](#1-初始印象)
- [2. 项目结构](#2-项目结构)
- [3. 安装和启动](#3-安装和启动)
- [4. 后续记录](#4-后续记录)
- [参考资料](#参考资料)

## 1. 初始印象

### Svelte

- 无传统虚拟 DOM，核心能力更依赖编译器在构建阶段生成更新代码。
- 组件写在 `.svelte` 文件中，天然接近 Vue 的单文件组件体验。
- Svelte 5 引入 runes，响应式写法相比早期版本有明显变化。
- 更像“HTML/CSS/JS 增强语法 + 编译器”的使用体验。

### Solid

- 无传统虚拟 DOM，依靠细粒度响应式追踪依赖并直接更新 DOM。
- 使用 JSX 和函数组件，表层写法接近 React。
- 状态通常通过 signals 表达，读取和写入是分离的。
- 组件函数不会像 React 函数组件那样因为状态变化整体反复执行。

## 2. 项目结构

当前目录下放了两个最小示例项目：

```text
svelte-and-solid/
├── svelte-app/
└── solid-app/
```

- [svelte-app](svelte-app/README.md)：基于 Vite 的 Svelte 示例项目。
- [solid-app](solid-app/README.md)：基于 Vite 的 Solid 示例项目。

## 3. 安装和启动

项目使用 Bun 创建和安装依赖。当前两个子项目都已经生成了 `bun.lock`。

创建命令：

```bash
bun create vite svelte-app --template svelte
bun create vite solid-app --template solid
```

安装依赖：

```bash
cd svelte-app
bun install

cd solid-app
bun install
```

启动开发环境：

```bash
cd svelte-app
bun dev
```

```bash
cd solid-app
bun dev
```

构建检查：

```bash
bun run build
```

## 4. 后续记录

后面可以按同一套功能分别实现一遍，再对比两边的写法：

- 组件和 props
- 状态和响应式
- 条件渲染与列表渲染
- 事件处理
- 表单绑定
- 路由
- 数据请求
- 构建和部署

## 参考资料

- [Svelte: .svelte files](https://svelte.dev/docs/svelte/svelte-files)
- [Svelte: What are runes?](https://svelte.dev/docs/svelte/what-are-runes)
- [Svelte: Virtual DOM is pure overhead](https://svelte.dev/blog/virtual-dom-is-pure-overhead)
- [Solid: Fine-grained reactivity](https://docs.solidjs.com/advanced-concepts/fine-grained-reactivity)
- [Solid: Understanding JSX](https://docs.solidjs.com/concepts/understanding-jsx)
