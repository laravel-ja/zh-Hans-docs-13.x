# 软件包开发

- [简介](#introduction)
    - [创建软件包](#creating-a-package)
    - [关于门面的说明](#a-note-on-facades)
- [软件包发现](#package-discovery)
- [服务提供者](#service-providers)
- [资源](#resources)
    - [配置](#configuration)
    - [路由](#routes)
    - [迁移](#migrations)
    - [语言文件](#language-files)
    - [视图](#views)
    - [视图组件](#view-components)
    - ["About" Artisan 命令](#about-artisan-command)
- [命令](#commands)
    - [优化命令](#optimize-commands)
    - [重载命令](#reload-commands)
- [公共资源](#public-assets)
- [发布文件组](#publishing-file-groups)

<a name="introduction"></a>
## 简介

软件包是向 Laravel 添加功能的主要方式。软件包可以多种多样，比如像 [Carbon](https://github.com/briannesbitt/Carbon) 这样处理日期的出色方式，也可以是像 Spatie 的 [Laravel Media Library](https://github.com/spatie/laravel-medialibrary) 那样允许你将文件与 Eloquent 模型关联起来的软件包。

软件包有不同的类型。有些软件包是独立的，这意味着它们可以与任何 PHP 框架一起使用。Carbon 和 Pest 就是独立软件包的例子。这些软件包中的任何一个都可以通过在你的 `composer.json` 文件中引入它而在 Laravel 中使用。

另一方面，其他软件包是专门为配合 Laravel 使用而设计的。这些软件包可能包含专门用于增强 Laravel 应用程序的路由、控制器、视图和配置。本指南主要涵盖这些特定于 Laravel 的软件包的开发。

<a name="creating-a-package"></a>
### 创建软件包

开始构建新的 Laravel 软件包最简单的方法是使用官方的 [Laravel 软件包骨架](https://github.com/laravel/package-skeleton)。该骨架提供了构建 Laravel 软件包所需的一切，包括服务提供者、通过 Pest 进行测试、通过 Larastan 进行静态分析、通过 Pint 进行代码格式化，以及用于端到端软件包开发的 workbench 应用程序。你可以使用 [Laravel 安装器 CLI](/docs/{{version}}/installation#creating-a-laravel-project) 的 `package` 命令创建一个新软件包：

```shell
laravel package my-package
```

交互式配置脚本会根据你的软件包对骨架进行个性化设置，配置你的命名空间、服务提供者，以及只保留你需要的功能，例如配置文件、路由、视图、翻译、迁移、资源、命令和门面。

<a name="a-note-on-facades"></a>
### 关于门面的说明

在编写 Laravel 应用程序时，使用契约还是门面通常无关紧要，因为两者提供的可测试性基本相同。然而，在编写软件包时，你的软件包通常无法访问 Laravel 的所有测试辅助函数。如果你希望像软件包安装在典型的 Laravel 应用程序中那样编写软件包的测试，可以使用 [Orchestral Testbench](https://github.com/orchestral/testbench) 软件包。

<a name="package-discovery"></a>
## 软件包发现

Laravel 应用程序的 `bootstrap/providers.php` 文件包含应由 Laravel 加载的服务提供者列表。但是，你无需让用户手动将你的服务提供者添加到列表中，而是可以在软件包的 `composer.json` 文件的 `extra` 部分定义你的服务提供者，以便 Laravel 自动加载它。除了服务提供者之外，你还可以列出任何希望注册的[门面](/docs/{{version}}/facades)：

```json
"extra": {
    "laravel": {
        "providers": [
            "Barryvdh\\Debugbar\\ServiceProvider"
        ],
        "aliases": {
            "Debugbar": "Barryvdh\\Debugbar\\Facade"
        }
    }
},
```

一旦你的软件包已配置为可被发现，Laravel 将在安装该软件包时自动注册其服务提供者和门面，为你的软件包用户带来便捷的安装体验。

<a name="opting-out-of-package-discovery"></a>
#### 退出软件包发现

如果你是软件包的使用者，并且希望为某个软件包禁用软件包发现，可以在你的应用程序的 `composer.json` 文件的 `extra` 部分列出该软件包的名称：

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "barryvdh/laravel-debugbar"
        ]
    }
},
```

你可以使用应用程序的 `dont-discover` 指令中的 `*` 字符为所有软件包禁用软件包发现：

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "*"
        ]
    }
},
```

<a name="service-providers"></a>
## 服务提供者

[服务提供者](/docs/{{version}}/providers)是你的软件包与 Laravel 之间的连接点。服务提供者负责将事物绑定到 Laravel 的[服务容器](/docs/{{version}}/container)中，并告知 Laravel 从哪里加载软件包资源，例如视图、配置和语言文件。

服务提供者扩展了 `Illuminate\Support\ServiceProvider` 类，并包含两个方法：`register` 和 `boot`。基类 `ServiceProvider` 位于 `illuminate/support` Composer 软件包中，你应该将其添加到自己软件包的依赖中。要了解有关服务提供者结构及用途的更多信息，请查看[它们的文档](/docs/{{version}}/providers)。

<a name="resources"></a>
## 资源

<a name="configuration"></a>
### 配置

通常，你需要将你的软件包的配置文件发布到应用程序的 `config` 目录。这将允许你的软件包的用户轻松覆盖你的默认配置选项。要允许你的配置文件被发布，请从服务提供者的 `boot` 方法中调用 `publishes` 方法：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/courier.php' => config_path('courier.php'),
    ]);
}
```

现在，当你的软件包的用户执行 Laravel 的 `vendor:publish` 命令时，你的文件将被复制到指定的发布位置。一旦你的配置被发布，其值就可以像任何其他配置文件一样被访问：

```php
$value = config('courier.option');
```

> [!WARNING]
> 你不应该在配置文件中定义闭包。当用户执行 `config:cache` Artisan 命令时，它们无法被正确地序列化。

<a name="default-package-configuration"></a>
#### 默认软件包配置

你还可以将自己的软件包配置文件与应用程序发布的副本合并。这将允许你的用户只定义他们真正想要在配置文件的发布副本中覆盖的选项。要合并配置文件的值，请在服务提供者的 `register` 方法中使用 `mergeConfigFrom` 方法。

`mergeConfigFrom` 方法接受你的软件包的配置文件路径作为第一个参数，以及应用程序配置文件副本的名称作为第二个参数：

```php
/**
 * Register any package services.
 */
public function register(): void
{
    $this->mergeConfigFrom(
        __DIR__.'/../config/courier.php', 'courier'
    );
}
```

> [!WARNING]
> 此方法只合并配置数组的第一层。如果你的用户只定义了多维配置数组的一部分，缺失的选项将不会被合并。

<a name="routes"></a>
### 路由

如果你的软件包包含路由，你可以使用 `loadRoutesFrom` 方法加载它们。此方法会自动判断应用程序的路由是否已缓存，如果路由已经被缓存，则不会加载你的路由文件：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
}
```

<a name="migrations"></a>
### 迁移

如果你的软件包包含[数据库迁移](/docs/{{version}}/migrations)，你可以使用 `publishesMigrations` 方法告知 Laravel 给定的目录或文件包含迁移。当 Laravel 发布迁移时，它会自动更新其文件名中的时间戳，以反映当前的日期和时间：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishesMigrations([
        __DIR__.'/../database/migrations' => database_path('migrations'),
    ]);
}
```

<a name="language-files"></a>
### 语言文件

如果你的软件包包含[语言文件](/docs/{{version}}/localization)，你可以使用 `loadTranslationsFrom` 方法告知 Laravel 如何加载它们。例如，如果你的软件包名为 `courier`，你应该将以下内容添加到服务提供者的 `boot` 方法中：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');
}
```

软件包的翻译条目使用 `package::file.line` 语法约定进行引用。因此，你可以像这样从 `messages` 文件中加载 `courier` 软件包的 `welcome` 条目：

```php
echo trans('courier::messages.welcome');
```

你可以使用 `loadJsonTranslationsFrom` 方法为你的软件包注册 JSON 翻译文件。该方法接受包含你的软件包的 JSON 翻译文件的目录路径：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadJsonTranslationsFrom(__DIR__.'/../lang');
}
```

<a name="publishing-language-files"></a>
#### 发布语言文件

如果你希望将你的软件包的语言文件发布到应用程序的 `lang/vendor` 目录，可以使用服务提供者的 `publishes` 方法。`publishes` 方法接受一个包含软件包路径及其期望发布位置的数组。例如，要发布 `courier` 软件包的语言文件，你可以这样做：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');

    $this->publishes([
        __DIR__.'/../lang' => $this->app->langPath('vendor/courier'),
    ]);
}
```

现在，当你的软件包的用户执行 Laravel 的 `vendor:publish` Artisan 命令时，你的软件包的语言文件将被发布到指定的发布位置。

<a name="views"></a>
### 视图

要将你的软件包的[视图](/docs/{{version}}/views)注册到 Laravel，你需要告知 Laravel 视图所在的位置。你可以使用服务提供者的 `loadViewsFrom` 方法来实现这一点。`loadViewsFrom` 方法接受两个参数：你的视图模板路径和你的软件包名称。例如，如果你的软件包名称为 `courier`，你可以将以下内容添加到服务提供者的 `boot` 方法中：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');
}
```

软件包视图使用 `package::view` 语法约定进行引用。因此，一旦你的视图路径在服务提供者中注册，你就可以像这样从 `courier` 软件包加载 `dashboard` 视图：

```php
Route::get('/dashboard', function () {
    return view('courier::dashboard');
});
```

<a name="overriding-package-views"></a>
#### 覆盖软件包视图

当你使用 `loadViewsFrom` 方法时，Laravel 实际上会为你的视图注册两个位置：应用程序的 `resources/views/vendor` 目录和你指定的目录。因此，以 `courier` 软件包为例，Laravel 会首先检查开发者是否已将自定义版本的视图放在 `resources/views/vendor/courier` 目录中。然后，如果视图未被自定义，Laravel 将搜索你在调用 `loadViewsFrom` 时指定的软件包视图目录。这使得软件包用户可以轻松地自定义 / 覆盖你的软件包的视图。

<a name="publishing-views"></a>
#### 发布视图

如果你希望让你的视图可以发布到应用程序的 `resources/views/vendor` 目录，可以使用服务提供者的 `publishes` 方法。`publishes` 方法接受一个包含软件包视图路径及其期望发布位置的数组：

```php
/**
 * Bootstrap the package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');

    $this->publishes([
        __DIR__.'/../resources/views' => resource_path('views/vendor/courier'),
    ]);
}
```

现在，当你的软件包的用户执行 Laravel 的 `vendor:publish` Artisan 命令时，你的软件包的视图将被复制到指定的发布位置。

<a name="view-components"></a>
### 视图组件

如果你正在构建使用 Blade 组件或将组件放在非常规目录中的软件包，你将需要手动注册你的组件类及其 HTML 标签别名，以便 Laravel 知道在哪里找到该组件。通常，你应该在软件包的服务提供者的 `boot` 方法中注册你的组件：

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

一旦你的组件注册完成，就可以使用其标签别名进行渲染：

```blade
<x-package-alert/>
```

<a name="autoloading-package-components"></a>
#### 自动加载软件包组件

或者，你可以使用 `componentNamespace` 方法按约定自动加载组件类。例如，`Nightshade` 软件包可能有 `Calendar` 和 `ColorPicker` 组件，它们位于 `Nightshade\Views\Components` 命名空间内：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

这样你就可以借助 `package-name::` 语法，通过组件的供应商命名空间来使用软件包组件：

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade 会通过对组件名称进行 pascal 大小写转换，自动检测与该组件关联的类。子目录也支持使用“点”记法。

<a name="anonymous-components"></a>
#### 匿名组件

如果你的软件包包含匿名组件，它们必须放在你的软件包的“views”目录内的 `components` 目录中（如 [loadViewsFrom 方法](#views)所指明的）。然后，你可以通过在组件名称前加上软件包的视图命名空间来渲染它们：

```blade
<x-courier::alert />
```

<a name="about-artisan-command"></a>
### "About" Artisan 命令

Laravel 内置的 `about` Artisan 命令提供应用程序环境和配置的概览。软件包可以通过 `AboutCommand` 类向该命令的输出推送额外信息。通常，这些信息可以从你的软件包服务提供者的 `boot` 方法中添加：

```php
use Illuminate\Foundation\Console\AboutCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    AboutCommand::add('My Package', fn () => ['Version' => '1.0.0']);
}
```

<a name="commands"></a>
## 命令

要将你的软件包的 Artisan 命令注册到 Laravel，你可以使用 `commands` 方法。该方法接受一个包含命令类名的数组。一旦命令注册完成，你就可以使用 [Artisan CLI](/docs/{{version}}/artisan) 执行它们：

```php
use Courier\Console\Commands\InstallCommand;
use Courier\Console\Commands\NetworkCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->commands([
            InstallCommand::class,
            NetworkCommand::class,
        ]);
    }
}
```

<a name="optimize-commands"></a>
### 优化命令

Laravel 的[优化命令](/docs/{{version}}/deployment#optimization)会缓存应用程序的配置、事件、路由和视图。使用 `optimizes` 方法，你可以注册自己软件包的 Artisan 命令，这些命令应在执行 `optimize` 和 `optimize:clear` 命令时被调用：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->optimizes(
            optimize: 'package:optimize',
            clear: 'package:clear-optimizations',
        );
    }
}
```

<a name="reload-commands"></a>
### 重载命令

Laravel 的[重载命令](/docs/{{version}}/deployment#reloading-services)会终止任何正在运行的服务，以便它们可以由系统进程监视器自动重启。使用 `reloads` 方法，你可以注册自己软件包的 Artisan 命令，这些命令应在执行 `reload` 命令时被调用：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->reloads('package:reload');
    }
}
```

<a name="public-assets"></a>
## 公共资源

你的软件包可能包含 JavaScript、CSS 和图像等资源。要将这些资源发布到应用程序的 `public` 目录，请使用服务提供者的 `publishes` 方法。在此示例中，我们还会添加一个 `public` 资源组标签，它可用于轻松发布一组相关的资源：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../public' => public_path('vendor/courier'),
    ], 'public');
}
```

现在，当你的软件包的用户执行 `vendor:publish` 命令时，你的资源将被复制到指定的发布位置。由于用户通常需要在每次更新软件包时覆盖这些资源，他们可以使用 `--force` 标志：

```shell
php artisan vendor:publish --tag=public --force
```

<a name="publishing-file-groups"></a>
## 发布文件组

你可能希望将软件包的资源分组、分别发布。例如，你可能希望允许你的用户发布你的软件包的配置文件，而不必被迫发布你的软件包的资源。你可以在从软件包的服务提供者调用 `publishes` 方法时为它们“打标签”来实现这一点。例如，让我们使用标签在软件包服务提供者的 `boot` 方法中为 `courier` 软件包定义两个发布组（`courier-config` 和 `courier-migrations`）：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/package.php' => config_path('package.php')
    ], 'courier-config');

    $this->publishesMigrations([
        __DIR__.'/../database/migrations/' => database_path('migrations')
    ], 'courier-migrations');
}
```

现在，你的用户可以在执行 `vendor:publish` 命令时通过引用其标签来分别发布这些组：

```shell
php artisan vendor:publish --tag=courier-config
```

你的用户还可以使用 `--provider` 标志发布你的软件包服务提供者定义的所有可发布文件：

```shell
php artisan vendor:publish --provider="Your\Package\ServiceProvider"
```
