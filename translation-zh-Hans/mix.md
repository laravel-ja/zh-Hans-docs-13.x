# Laravel Mix

- [简介](#introduction)

<a name="introduction"></a>
## 简介

> [!WARNING]
> Laravel Mix 是一个遗留软件包，已不再积极维护。[Vite](/docs/{{version}}/vite) 可用作现代替代方案。

[Laravel Mix](https://github.com/laravel-mix/laravel-mix) 是由 [Laracasts](https://laracasts.com) 创始人 Jeffrey Way 开发的软件包，它提供流畅的 API，让你可以使用几种常见的 CSS 和 JavaScript 预处理器，为你的 Laravel 应用程序定义 [webpack](https://webpack.js.org) 构建步骤。

换句话说，Mix 让你轻松编译和压缩应用程序的 CSS 和 JavaScript 文件。通过简单的方法链，你可以流畅地定义资源管道。例如：

```js
mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css');
```

如果你曾经对开始使用 webpack 和资源编译感到困惑和不知所措，你一定会喜欢 Laravel Mix。不过，在开发应用程序时你并不必须使用它；你可以自由选择任何资源管道工具，甚至完全不用。

> [!NOTE]
> 在新的 Laravel 安装中，Vite 已取代 Laravel Mix。有关 Mix 文档，请访问 [Laravel Mix 官方网站](https://laravel-mix.com/)。如果你想切换到 Vite，请参阅我们的 [Vite 迁移指南](https://github.com/laravel/vite-plugin/blob/main/UPGRADE.md#migrating-from-laravel-mix-to-vite)。
