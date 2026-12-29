# 前端

- [介绍](#introduction)
- [使用 PHP](#using-php)
    - [PHP 与 Blade](#php-and-blade)
    - [Livewire](#livewire)
    - [入门套件](#php-starter-kits)
- [使用 React、Svelte 或 Vue](#using-react-svelte-or-vue)
    - [Inertia](#inertia)
    - [入门套件](#inertia-starter-kits)
- [打包资源](#bundling-assets)

<a name="introduction"></a>
## 介绍

Laravel 是一个后端框架，提供构建现代 Web 应用程序所需的全部功能，例如[路由](/docs/{{version}}/routing)、[验证](/docs/{{version}}/validation)、[缓存](/docs/{{version}}/cache)、[队列](/docs/{{version}}/queues)、[文件存储](/docs/{{version}}/filesystem)等。然而，我们认为为开发者提供完整而优美的全栈体验非常重要，其中包括构建应用程序前端的各种强大方式。

使用 Laravel 构建应用程序时，有两种主要方式来处理前端开发，你选择哪种方式取决于你希望利用 PHP 构建前端，还是使用 React、Svelte 和 Vue 等 JavaScript 框架来构建前端。我们将在下面讨论这两种选择，以便你能就应用程序的最佳前端开发方式做出明智的决定。

<a name="using-php"></a>
## 使用 PHP

<a name="php-and-blade"></a>
### PHP 与 Blade

在过去，大多数 PHP 应用程序使用简单的 HTML 模板来将 HTML 渲染到浏览器，这些模板中穿插着 PHP `echo` 语句，用于渲染在请求期间从数据库检索到的数据：

```blade
<div>
    <?php foreach ($users as $user): ?>
        Hello, <?php echo $user->name; ?> <br />
    <?php endforeach; ?>
</div>
```

在 Laravel 中，仍然可以使用[视图](/docs/{{version}}/views)和 [Blade](/docs/{{version}}/blade) 实现这种渲染 HTML 的方式。Blade 是一种极其轻量的模板语言，它为显示数据、遍历数据等提供了便捷、简短的语法：

```blade
<div>
    @foreach ($users as $user)
        Hello, {{ $user->name }} <br />
    @endforeach
</div>
```

以这种方式构建应用程序时，表单提交和其他页面交互通常会从服务器接收一个全新的 HTML 文档，浏览器会重新渲染整个页面。即使在今天，许多应用程序也非常适合使用简单的 Blade 模板以这种方式构建其前端。

<a name="growing-expectations"></a>
#### 不断提高的期望

然而，随着用户对 Web 应用程序的期望日趋成熟，许多开发者发现需要构建更具动态性的前端，其交互感觉更加精致。鉴于此，一些开发者选择开始使用 React、Svelte 和 Vue 等 JavaScript 框架来构建应用程序的前端。

另一些人则更愿意坚持使用自己熟悉的后端语言，他们开发了一些解决方案，使得在主要使用自己首选的后端语言的同时，也能构建现代 Web 应用程序的 UI。例如，在 [Rails](https://rubyonrails.org/) 生态系统中，这促成了 [Turbo](https://turbo.hotwired.dev/) [Hotwire](https://hotwired.dev/) 和 [Stimulus](https://stimulus.hotwired.dev/) 等库的创建。

在 Laravel 生态系统中，正是为了满足主要使用 PHP 构建现代、动态前端的需求，[Laravel Livewire](https://livewire.laravel.com) 和 [Alpine.js](https://alpinejs.dev/) 才得以诞生。

<a name="livewire"></a>
### Livewire

[Laravel Livewire](https://livewire.laravel.com) 是一个用于构建由 Laravel 驱动的前端的框架，这些前端就像使用 React、Svelte 和 Vue 等现代 JavaScript 框架构建的前端一样，动态、现代且充满活力。

使用 Livewire 时，你将创建 Livewire“组件”，它们渲染 UI 的一个独立部分，并暴露可从应用程序前端调用和交互的方法和数据。例如，一个简单的“计数器”组件可能如下所示：

```php
<?php

use Livewire\Component;

new class extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
};
?>

<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>

```

如你所见，Livewire 使你能够编写新的 HTML 属性（例如 `wire:click`），将 Laravel 应用程序的前端和后端连接起来。此外，你可以使用简单的 Blade 表达式渲染组件的当前状态。

对许多人来说，Livewire 彻底改变了使用 Laravel 进行前端开发的方式，使他们能够在构建现代、动态 Web 应用程序的同时，保持在 Laravel 的舒适区之内。通常，使用 Livewire 的开发者还会利用 [Alpine.js](https://alpinejs.dev/) 仅在需要的地方将 JavaScript“撒”到前端上，例如为了渲染对话框窗口。

如果你是 Laravel 新手，我们建议你先熟悉[视图](/docs/{{version}}/views)和 [Blade](/docs/{{version}}/blade) 的基本用法。然后，查阅官方的 [Laravel Livewire 文档](https://livewire.laravel.com/docs)，了解如何借助交互式 Livewire 组件让你的应用程序更上一层楼。

<a name="php-starter-kits"></a>
### 入门套件

如果你想使用 PHP 和 Livewire 构建前端，你可以利用我们的 [Livewire 入门套件](/docs/{{version}}/starter-kits)来快速启动应用程序的开发。

<a name="using-react-svelte-or-vue"></a>
## 使用 React、Svelte 或 Vue

尽管使用 Laravel 和 Livewire 构建现代前端是可行的，但许多开发者仍然更愿意利用 React、Svelte 或 Vue 等 JavaScript 框架的强大能力。这使开发者能够利用通过 NPM 提供的丰富的 JavaScript 软件包和工具生态系统。

然而，如果没有额外的工具，将 Laravel 与 React、Svelte 或 Vue 搭配将使我们面临需要解决的各种复杂问题，例如客户端路由、数据水合和认证。客户端路由通常可以通过使用有主见的 React / Svelte / Vue 框架（如 [Next](https://nextjs.org/) 和 [Nuxt](https://nuxt.com/)）来简化；然而，当将 Laravel 这样的后端框架与这些前端框架搭配时，数据水合和认证仍然是复杂且繁琐的问题。

此外，开发者还需要维护两个独立的代码仓库，常常需要在两个仓库之间协调维护、发布和部署。虽然这些问题并非无法克服，但我们认为这不是一种高效或有乐趣的开发应用程序的方式。

<a name="inertia"></a>
### Inertia

幸运的是，Laravel 提供了两全其美的方案。[Inertia](https://inertiajs.com) 弥合了你的 Laravel 应用程序与现代 React、Svelte 或 Vue 前端之间的差距，让你可以使用 React、Svelte 或 Vue 构建完整的现代前端，同时利用 Laravel 的路由和控制器来进行路由、数据水合和认证——所有这些都在单个代码仓库中完成。采用这种方式，你可以享受 Laravel 和 React / Svelte / Vue 的全部能力，而又不削弱任一工具的功能。

在将 Inertia 安装到你的 Laravel 应用程序之后，你将像往常一样编写路由和控制器。但是，你不再从控制器返回 Blade 模板，而是返回一个 Inertia 页面：

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    /**
     * Show the profile for a given user.
     */
    public function show(string $id): Response
    {
        return Inertia::render('users/show', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Inertia 页面对应于 React、Svelte 或 Vue 组件，通常存储在应用程序的 `resources/js/pages` 目录中。通过 `Inertia::render` 方法传递给页面的数据将用于水合页面组件的“props”：

```jsx
import Layout from '@/layouts/authenticated';
import { Head } from '@inertiajs/react';

export default function Show({ user }) {
    return (
        <Layout>
            <Head title="Welcome" />
            <h1>Welcome</h1>
            <p>Hello {user.name}, welcome to Inertia.</p>
        </Layout>
    )
}
```

如你所见，Inertia 让你在构建前端时能够充分利用 React、Svelte 或 Vue 的强大能力，同时在 Laravel 驱动的后端与 JavaScript 驱动的前端之间提供轻量级的桥梁。

#### 服务器端渲染

如果你因为应用程序需要服务器端渲染而对深入 Inertia 有所顾虑，请不要担心。Inertia 提供了[服务器端渲染支持](https://inertiajs.com/server-side-rendering)。而且，当通过 [Laravel Cloud](https://cloud.laravel.com) 或 [Laravel Forge](https://forge.laravel.com) 部署应用程序时，确保 Inertia 的服务器端渲染进程始终运行是轻而易举的。

<a name="inertia-starter-kits"></a>
### 入门套件

如果你想使用 Inertia 和 React / Svelte / Vue 构建前端，你可以利用我们的 [React、Svelte 或 Vue 应用程序入门套件](/docs/{{version}}/starter-kits)来快速启动应用程序的开发。所有这些入门套件都会使用 Inertia、React / Svelte / Vue、[Tailwind](https://tailwindcss.com) 和 [Vite](https://vitejs.dev) 来为应用程序的后端和前端认证流程搭建脚手架，以便你可以着手实现下一个大创意。

<a name="bundling-assets"></a>
## 打包资源

无论你选择使用 Blade 和 Livewire 还是 React / Svelte / Vue 和 Inertia 来开发前端，你都可能需要将应用程序的 CSS 打包为可用于生产环境的资源。当然，如果你选择使用 React、Svelte 或 Vue 构建应用程序的前端，你还需要将组件打包为可供浏览器使用的 JavaScript 资源。

默认情况下，Laravel 使用 [Vite](https://vitejs.dev) 来打包你的资源。Vite 的构建速度极快，并且在本地开发期间提供近乎即时的热模块替换（HMR）。在所有新的 Laravel 应用程序中，包括使用我们的[入门套件](/docs/{{version}}/starter-kits)的应用程序，你都会发现一个 `vite.config.js` 文件，它加载了我们轻量级的 Laravel Vite 插件，让你在 Laravel 应用程序中使用 Vite 时倍感轻松愉快。

开始使用 Laravel 和 Vite 的最快方式，是通过[我们的应用程序入门套件](/docs/{{version}}/starter-kits)来开始应用程序的开发，它通过提供前端和后端认证脚手架来快速启动你的应用程序。

> [!NOTE]
> 有关将 Vite 与 Laravel 配合使用的更详细文档，请参阅我们[关于打包和编译资源的专门文档](/docs/{{version}}/vite)。
