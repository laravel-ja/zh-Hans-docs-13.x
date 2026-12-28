# Laravel Folio

- [简介](#introduction)
- [安装](#installation)
    - [页面路径 / URI](#page-paths-uris)
    - [子域名路由](#subdomain-routing)
- [创建路由](#creating-routes)
    - [嵌套路由](#nested-routes)
    - [索引路由](#index-routes)
- [路由参数](#route-parameters)
- [路由模型绑定](#route-model-binding)
    - [软删除模型](#soft-deleted-models)
- [渲染钩子](#render-hooks)
- [命名路由](#named-routes)
- [中间件](#middleware)
- [路由缓存](#route-caching)

<a name="introduction"></a>
## 简介

[Laravel Folio](https://github.com/laravel/folio) 是一个功能强大的基于页面的路由器，旨在简化 Laravel 应用程序中的路由。使用 Laravel Folio，生成一个路由就像在应用程序的 `resources/views/pages` 目录中创建一个 Blade 模板一样轻松。

例如，要创建一个可通过 `/greeting` URL 访问的页面，只需在应用程序的 `resources/views/pages` 目录中创建一个 `greeting.blade.php` 文件：

```blade
<div>
    Hello World
</div>
```

<a name="installation"></a>
## 安装

首先，请使用 Composer 包管理器将 Folio 安装到你的项目中：

```shell
composer require laravel/folio
```

安装 Folio 后，你可以执行 `folio:install` Artisan 命令，该命令会将 Folio 的服务提供者安装到你的应用程序中。此服务提供者注册了 Folio 将用于搜索路由 / 页面的目录：

```shell
php artisan folio:install
```

<a name="page-paths-uris"></a>
### 页面路径 / URI

默认情况下，Folio 从应用程序的 `resources/views/pages` 目录提供页面，但你可以在 Folio 服务提供者的 `boot` 方法中自定义这些目录。

例如，有时在同一个 Laravel 应用程序中指定多个 Folio 路径可能会很方便。你可能希望为应用程序的“admin”区域使用单独的 Folio 页面目录，同时将另一个目录用于应用程序的其余页面。

你可以使用 `Folio::path` 和 `Folio::uri` 方法来实现这一点。`path` 方法注册一个目录，Folio 在路由传入的 HTTP 请求时会扫描该目录中的页面，而 `uri` 方法则指定该页面目录的“基础 URI”：

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages/guest'))->uri('/');

Folio::path(resource_path('views/pages/admin'))
    ->uri('/admin')
    ->middleware([
        '*' => [
            'auth',
            'verified',

            // ...
        ],
    ]);
```

<a name="subdomain-routing"></a>
### 子域名路由

你还可以根据传入请求的子域名路由到页面。例如，你可能希望将来自 `admin.example.com` 的请求路由到与其余 Folio 页面不同的页面目录。你可以在调用 `Folio::path` 方法之后调用 `domain` 方法来实现这一点：

```php
use Laravel\Folio\Folio;

Folio::domain('admin.example.com')
    ->path(resource_path('views/pages/admin'));
```

`domain` 方法还允许你将域名或子域名的部分捕获为参数。这些参数将被注入到你的页面模板中：

```php
use Laravel\Folio\Folio;

Folio::domain('{account}.example.com')
    ->path(resource_path('views/pages/admin'));
```

<a name="creating-routes"></a>
## 创建路由

你可以通过将 Blade 模板放置在任何 Folio 挂载目录中来创建 Folio 路由。默认情况下，Folio 挂载 `resources/views/pages` 目录，但你可以在 Folio 服务提供者的 `boot` 方法中自定义这些目录。

一旦 Blade 模板被放置在 Folio 挂载目录中，你就可以立即通过浏览器访问它。例如，放置在 `pages/schedule.blade.php` 中的页面可以在浏览器中通过 `http://example.com/schedule` 访问。

要快速查看所有 Folio 页面 / 路由的列表，你可以调用 `folio:list` Artisan 命令：

```shell
php artisan folio:list
```

<a name="nested-routes"></a>
### 嵌套路由

你可以通过在 Folio 的某个目录中创建一个或多个目录来创建嵌套路由。例如，要创建一个可通过 `/user/profile` 访问的页面，请在 `pages/user` 目录中创建一个 `profile.blade.php` 模板：

```shell
php artisan folio:page user/profile

# pages/user/profile.blade.php → /user/profile
```

<a name="index-routes"></a>
### 索引路由

有时，你可能希望将某个页面设为目录的“索引”。通过在 Folio 目录中放置 `index.blade.php` 模板，对该目录根路径的任何请求都将被路由到该页面：

```shell
php artisan folio:page index
# pages/index.blade.php → /

php artisan folio:page users/index
# pages/users/index.blade.php → /users
```

<a name="route-parameters"></a>
## 路由参数

通常，你需要将传入请求 URL 的各个段注入到页面中，以便与它们交互。例如，你可能需要访问正在显示其个人资料的用户的“ID”。为此，你可以用方括号将页面文件名中的某个段包裹起来：

```shell
php artisan folio:page "users/[id]"

# pages/users/[id].blade.php → /users/1
```

捕获的段可以在 Blade 模板中作为变量访问：

```html
<div>
    User {{ $id }}
</div>
```

要捕获多个段，你可以在被包裹的段前面加上三个点 `...`：

```shell
php artisan folio:page "users/[...ids]"

# pages/users/[...ids].blade.php → /users/1/2/3
```

捕获多个段时，捕获的段将作为数组注入到页面中：

```html
<ul>
    @foreach ($ids as $id)
        <li>User {{ $id }}</li>
    @endforeach
</ul>
```

<a name="route-model-binding"></a>
## 路由模型绑定

如果页面模板的文件名中的通配符段与你的某个应用程序的 Eloquent 模型相对应，Folio 将自动利用 Laravel 的路由模型绑定功能，并尝试将解析后的模型实例注入到你的页面中：

```shell
php artisan folio:page "users/[User]"

# pages/users/[User].blade.php → /users/1
```

捕获的模型可以在 Blade 模板中作为变量访问。模型的变量名将被转换为“驼峰式”：

```html
<div>
    User {{ $user->id }}
</div>
```

#### 自定义键

有时你可能希望使用除 `id` 之外的列来解析绑定的 Eloquent 模型。为此，你可以在页面的文件名中指定该列。例如，文件名为 `[Post:slug].blade.php` 的页面将尝试通过 `slug` 列而不是 `id` 列来解析绑定模型。

在 Windows 上，你应使用 `-` 来分隔模型名与键：`[Post-slug].blade.php`。

#### 模型位置

默认情况下，Folio 会在应用程序的 `app/Models` 目录中搜索你的模型。但是，如有需要，你可以在模板的文件名中指定完全限定的模型类名：

```shell
php artisan folio:page "users/[.App.Models.User]"

# pages/users/[.App.Models.User].blade.php → /users/1
```

<a name="soft-deleted-models"></a>
### 软删除模型

默认情况下，解析隐式模型绑定时不会检索已被软删除的模型。但是，如果你愿意，可以通过在页面模板中调用 `withTrashed` 函数来指示 Folio 检索软删除的模型：

```php
<?php

use function Laravel\Folio\{withTrashed};

withTrashed();

?>

<div>
    User {{ $user->id }}
</div>
```

<a name="render-hooks"></a>
## 渲染钩子

默认情况下，Folio 将返回页面 Blade 模板的内容作为传入请求的响应。但是，你可以通过在页面模板中调用 `render` 函数来自定义响应。

`render` 函数接受一个闭包，该闭包将接收 Folio 正在渲染的 `View` 实例，允许你向视图添加额外的数据或自定义整个响应。除了接收 `View` 实例外，任何额外的路由参数或模型绑定也会被提供给 `render` 闭包：

```php
<?php

use App\Models\Post;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

use function Laravel\Folio\render;

render(function (View $view, Post $post) {
    if (! Auth::user()->can('view', $post)) {
        return response('Unauthorized', 403);
    }

    return $view->with('photos', $post->author->photos);
}); ?>

<div>
    {{ $post->content }}
</div>

<div>
    This author has also taken {{ count($photos) }} photos.
</div>
```

<a name="named-routes"></a>
## 命名路由

你可以使用 `name` 函数为给定页面的路由指定名称：

```php
<?php

use function Laravel\Folio\name;

name('users.index');
```

就像 Laravel 的命名路由一样，你可以使用 `route` 函数为已分配名称的 Folio 页面生成 URL：

```blade
<a href="{{ route('users.index') }}">
    All Users
</a>
```

如果页面有参数，你只需将其值传递给 `route` 函数：

```php
route('users.show', ['user' => $user]);
```

<a name="middleware"></a>
## 中间件

你可以通过在页面模板中调用 `middleware` 函数来将中间件应用于特定页面：

```php
<?php

use function Laravel\Folio\{middleware};

middleware(['auth', 'verified']);

?>

<div>
    Dashboard
</div>
```

或者，要将中间件分配给一组页面，你可以在调用 `Folio::path` 方法之后链式调用 `middleware` 方法。

要指定中间件应应用于哪些页面，中间件数组可以使用其应应用于页面的相应 URL 模式作为键。`*` 字符可用作通配符：

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        // ...
    ],
]);
```

你可以在中间件数组中包含闭包，以定义内联的匿名中间件：

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        function (Request $request, Closure $next) {
            // ...

            return $next($request);
        },
    ],
]);
```

<a name="route-caching"></a>
## 路由缓存

使用 Folio 时，你应始终利用 [Laravel 的路由缓存功能](/docs/{{version}}/routing#route-caching)。Folio 会监听 `route:cache` Artisan 命令，以确保 Folio 页面定义和路由名称被正确缓存，从而获得最大性能。
