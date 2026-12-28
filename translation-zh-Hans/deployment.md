# 部署

- [简介](#introduction)
- [服务器要求](#server-requirements)
    - [Laravel PHP 要求](#laravel-php-requirements)
- [服务器配置](#server-configuration)
    - [Nginx](#nginx)
    - [FrankenPHP](#frankenphp)
    - [目录权限](#directory-permissions)
- [优化](#optimization)
    - [缓存配置](#optimizing-configuration-loading)
    - [缓存事件](#caching-events)
    - [缓存路由](#optimizing-route-loading)
    - [缓存视图](#optimizing-view-loading)
- [重新加载服务](#reloading-services)
- [调试模式](#debug-mode)
- [健康检查路由](#the-health-route)
- [使用 Laravel Cloud 或 Forge 部署](#deploying-with-cloud-or-forge)

<a name="introduction"></a>
## 简介

当你准备好将 Laravel 应用部署到生产环境时，有一些重要的事情可以做，以确保你的应用尽可能高效地运行。在本文档中，我们将介绍一些很好的起点，帮助你确保 Laravel 应用得到正确部署。

<a name="server-requirements"></a>
## 服务器要求

<a name="laravel-php-requirements"></a>
### Laravel PHP 要求

Laravel 13 需要 PHP 8.3 或更高版本。你的服务器必须运行受支持的 PHP 版本，并具备 Laravel 框架所需的 PHP 扩展。

对于 Laravel 13，最低 PHP 要求是：

<div class="content-list" markdown="1">

- PHP >= 8.3

</div>

Laravel 还需要以下 PHP 扩展：

<div class="content-list" markdown="1">

- Ctype PHP 扩展
- cURL PHP 扩展
- DOM PHP 扩展
- Fileinfo PHP 扩展
- Filter PHP 扩展
- Hash PHP 扩展
- Mbstring PHP 扩展
- OpenSSL PHP 扩展
- PCRE PHP 扩展
- PDO PHP 扩展
- Session PHP 扩展
- Tokenizer PHP 扩展
- XML PHP 扩展

</div>

你可以使用以下命令检查服务器上安装的 PHP 版本：

```shell
php -v
```

运行 Laravel 13 时，你的 PHP 版本必须为 8.3 或更高。

<a name="server-configuration"></a>
## 服务器配置

<a name="nginx"></a>
### Nginx

如果你要将应用部署到运行 Nginx 的服务器，可以使用以下配置文件作为配置 Web 服务器的起点。很可能需要根据你的服务器配置对该文件进行自定义。**如果你希望在管理服务器方面获得帮助，可以考虑使用像 [Laravel Cloud](https://cloud.laravel.com) 这样全托管的 Laravel 平台。**

请确保像下面的配置一样，你的 Web 服务器将所有请求都定向到应用的 `public/index.php` 文件。绝不要尝试将 `index.php` 文件移动到项目根目录，因为从项目根目录提供服务会将许多敏感的配置文件暴露给公共互联网：

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /srv/example.com/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev/) 也可以用于为你的 Laravel 应用提供服务。FrankenPHP 是一个用 Go 编写的现代 PHP 应用服务器。要使用 FrankenPHP 为 Laravel PHP 应用提供服务，你只需调用其 `php-server` 命令：

```shell
frankenphp php-server -r public/
```

要利用 FrankenPHP 支持的更强大功能，例如它提供的 [Laravel Octane](/docs/{{version}}/octane) 集成、HTTP/3、现代压缩，或将 Laravel 应用打包为独立二进制文件的能力，请查阅 FrankenPHP 的 [Laravel 文档](https://frankenphp.dev/docs/laravel/)。

<a name="directory-permissions"></a>
### 目录权限

Laravel 需要向 `bootstrap/cache` 和 `storage` 目录写入，因此你应确保 Web 服务器进程的所有者拥有写入这些目录的权限。

<a name="optimization"></a>
## 优化

将应用部署到生产环境时，有多种文件应当被缓存，包括你的配置、事件、路由和视图。Laravel 提供了一个单一且便捷的 `optimize` Artisan 命令，可以缓存所有这些文件。该命令通常应作为应用部署过程的一部分来调用：

```shell
php artisan optimize
```

`optimize:clear` 方法可用于移除由 `optimize` 命令生成的所有缓存文件，以及默认缓存驱动程序中的所有键：

```shell
php artisan optimize:clear
```

在接下来的文档中，我们将讨论由 `optimize` 命令执行的每个细粒度优化命令。

<a name="optimizing-configuration-loading"></a>
### 缓存配置

将应用部署到生产环境时，你应确保在部署过程中运行 `config:cache` Artisan 命令：

```shell
php artisan config:cache
```

该命令会将 Laravel 的所有配置文件合并为一个缓存文件，这大大减少了框架在加载配置值时对文件系统的访问次数。

> [!WARNING]
> 如果你在部署过程中执行 `config:cache` 命令，应确保只在配置文件内部调用 `env` 函数。一旦配置被缓存，`.env` 文件将不会被加载，所有对 `env` 函数的调用（用于读取 `.env` 变量）都将返回 `null`。

<a name="caching-events"></a>
### 缓存事件

在部署过程中，你应该缓存应用的自动发现的事件到监听器的映射。这可以通过在部署期间调用 `event:cache` Artisan 命令来完成：

```shell
php artisan event:cache
```

<a name="optimizing-route-loading"></a>
### 缓存路由

如果你正在构建一个拥有许多路由的大型应用，应确保在部署过程中运行 `route:cache` Artisan 命令：

```shell
php artisan route:cache
```

该命令会将你的所有路由注册缩减为缓存文件中的单个方法调用，从而在注册数百条路由时提升路由注册的性能。

<a name="optimizing-view-loading"></a>
### 缓存视图

将应用部署到生产环境时，你应确保在部署过程中运行 `view:cache` Artisan 命令：

```shell
php artisan view:cache
```

该命令会预编译你的所有 Blade 视图，使它们不会按需编译，从而提升每个返回视图的请求的性能。

<a name="reloading-services"></a>
## 重新加载服务

> [!NOTE]
> 部署到 [Laravel Cloud](https://cloud.laravel.com) 时，没有必要使用 `reload` 命令，因为所有服务的优雅重新加载会自动处理。

在部署应用的新版本之后，任何长运行的服务（例如队列 worker、Laravel Reverb 或 Laravel Octane）都应重新加载 / 重启，以使用新代码。Laravel 提供了一个单一的 `reload` Artisan 命令，它将终止这些服务：

```shell
php artisan reload
```

如果你未使用 [Laravel Cloud](https://cloud.laravel.com)，你应手动配置一个进程监视器，用于检测可重新加载的进程何时退出，并自动重启它们。

<a name="debug-mode"></a>
## 调试模式

`config/app.php` 配置文件中的 debug 选项决定了实际向用户显示多少关于错误的信息。默认情况下，该选项被设置为遵循 `APP_DEBUG` 环境变量的值，该变量存储在应用的 `.env` 文件中。

> [!WARNING]
> **在生产环境中，该值应始终为 `false`。如果 `APP_DEBUG` 变量在生产环境中被设置为 `true`，你将面临向应用最终用户暴露敏感配置值的风险。**

<a name="the-health-route"></a>
## 健康检查路由

Laravel 包含一个内置的健康检查路由，可用于监控应用的状态。在生产环境中，该路由可用于向正常运行时间监视器、负载均衡器或 Kubernetes 等编排系统报告应用的状态。

默认情况下，健康检查路由在 `/up` 提供服务，如果应用启动时没有异常，将返回 200 HTTP 响应。否则，将返回 500 HTTP 响应。你可以在应用的 `bootstrap/app` 文件中配置该路由的 URI：

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up', // [tl! remove]
    health: '/status', // [tl! add]
)
```

当向该路由发起 HTTP 请求时，Laravel 还会分发一个 `Illuminate\Foundation\Events\DiagnosingHealth` 事件，使你能够执行与你的应用相关的额外健康检查。在该事件的 [监听器](/docs/{{version}}/events) 中，你可以检查应用的数据库或缓存状态。如果你检测到应用存在问题，只需从监听器中抛出异常即可。

<a name="deploying-with-cloud-or-forge"></a>
## 使用 Laravel Cloud 或 Forge 部署

<a name="laravel-cloud"></a>
#### Laravel Cloud

如果你希望获得一个为 Laravel 调优的全托管、自动扩缩容部署平台，请查看 [Laravel Cloud](https://cloud.laravel.com)。Laravel Cloud 是一个面向 Laravel 的健壮部署平台，提供托管计算、数据库、缓存和对象存储。

在 Cloud 上启动你的 Laravel 应用，爱上可扩展的简洁性。Laravel Cloud 由 Laravel 的创造者精心调优，可与框架无缝协作，让你可以像往常一样编写你的 Laravel 应用。

<a name="laravel-forge"></a>
#### Laravel Forge

如果你更愿意管理自己的服务器，但又不太熟悉为运行一个健壮的 Laravel 应用所需的各种服务的配置，[Laravel Forge](https://forge.laravel.com) 是一个面向 Laravel 应用的 VPS 服务器管理平台。

Laravel Forge 可以在各种基础设施提供者（如 DigitalOcean、Linode、AWS 等）上创建服务器。此外，Forge 会安装并管理构建健壮 Laravel 应用所需的所有工具，例如 Nginx、MySQL、Redis、Memcached、Beanstalk 等等。
