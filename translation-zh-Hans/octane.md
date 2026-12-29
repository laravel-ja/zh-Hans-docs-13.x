# Laravel Octane

- [简介](#introduction)
- [安装](#installation)
- [服务器前提条件](#server-prerequisites)
    - [FrankenPHP](#frankenphp)
    - [RoadRunner](#roadrunner)
    - [Swoole](#swoole)
- [为你的应用程序提供服务](#serving-your-application)
    - [通过 HTTPS 为你的应用程序提供服务](#serving-your-application-via-https)
    - [通过 Nginx 为你的应用程序提供服务](#serving-your-application-via-nginx)
    - [监视文件更改](#watching-for-file-changes)
    - [指定 worker 数量](#specifying-the-worker-count)
    - [指定最大请求数](#specifying-the-max-request-count)
    - [指定最大执行时间](#specifying-the-max-execution-time)
    - [重新加载 worker](#reloading-the-workers)
    - [停止服务器](#stopping-the-server)
- [依赖注入与 Octane](#dependency-injection-and-octane)
    - [容器注入](#container-injection)
    - [请求注入](#request-injection)
    - [配置仓库注入](#configuration-repository-injection)
- [管理内存泄漏](#managing-memory-leaks)
- [并发任务](#concurrent-tasks)
- [Tick 与间隔](#ticks-and-intervals)
- [Octane 缓存](#the-octane-cache)
    - [缓存间隔](#cache-intervals)
- [表](#tables)

<a name="introduction"></a>
## 简介

[Laravel Octane](https://github.com/laravel/octane) 通过使用高性能应用服务器来为你的应用程序提供服务，从而大幅提升应用程序的性能，这些服务器包括 [FrankenPHP](https://frankenphp.dev/)、[Open Swoole](https://openswoole.com/)、[Swoole](https://github.com/swoole/swoole-src) 和 [RoadRunner](https://roadrunner.dev)。Octane 会一次性启动你的应用程序，将其保留在内存中，然后以超音速的速度向其投递请求。

<a name="installation"></a>
## 安装

Octane 可以通过 Composer 包管理器安装：

```shell
composer require laravel/octane
```

安装 Octane 后，你可以执行 `octane:install` Artisan 命令，该命令会将 Octane 的配置文件安装到你的应用程序中：

```shell
php artisan octane:install
```

<a name="server-prerequisites"></a>
## 服务器前提条件

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev) 是一个用 Go 编写的 PHP 应用服务器，支持 early hints、Brotli 和 Zstandard 压缩等现代 Web 特性。当你安装 Octane 并选择 FrankenPHP 作为服务器时，Octane 会自动为你下载并安装 FrankenPHP 二进制文件。

> [!WARNING]
> FrankenPHP 静态二进制文件包含其自带的 PHP 副本，因此更新系统的 PHP 安装不会更新 Octane 使用的 PHP 版本。你可以使用 `./frankenphp version` 命令查看捆绑的 PHP 版本。要应用 PHP 安全更新，请从项目根目录中删除 `frankenphp` 二进制文件，并运行 `php artisan octane:install --server=frankenphp` Artisan 命令以下载最新版本，然后重启 Octane。如果 FrankenPHP 是全局安装的，请使用安装它时所用的方法进行更新。

<a name="frankenphp-via-laravel-sail"></a>
#### 通过 Laravel Sail 使用 FrankenPHP

如果你计划使用 [Laravel Sail](/docs/{{version}}/sail) 开发你的应用程序，则应该运行以下命令来安装 Octane 和 FrankenPHP：

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane
```

接下来，你应使用 `octane:install` Artisan 命令来安装 FrankenPHP 二进制文件：

```shell
./vendor/bin/sail artisan octane:install --server=frankenphp
```

最后，将 `SUPERVISOR_PHP_COMMAND` 环境变量添加到你应用程序 `docker-compose.yml` 文件中 `laravel.test` 服务的定义中。该环境变量将包含 Sail 使用 Octane 而不是 PHP 开发服务器为你的应用程序提供服务的命令：

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=frankenphp --host=0.0.0.0 --admin-port=2019 --port='${APP_PORT:-80}'" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

要启用 HTTPS、HTTP/2 和 HTTP/3，请改为应用以下修改：

```yaml
services:
  laravel.test:
    ports:
        - '${APP_PORT:-80}:80'
        - '${VITE_PORT:-5173}:${VITE_PORT:-5173}'
        - '443:443' # [tl! add]
        - '443:443/udp' # [tl! add]
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --host=localhost --port=443 --admin-port=2019 --https" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

通常，你应通过 `https://localhost` 访问你的 FrankenPHP Sail 应用程序，因为使用 `https://127.0.0.1` 需要额外配置，而且这种做法是[不推荐](https://frankenphp.dev/docs/known-issues/#using-https127001-with-docker)的。

<a name="frankenphp-via-docker"></a>
#### 通过 Docker 使用 FrankenPHP

使用 FrankenPHP 的官方 Docker 镜像可以获得更好的性能，并能够使用 FrankenPHP 静态安装版所不包含的额外扩展。此外，官方 Docker 镜像还支持在不原生支持 FrankenPHP 的平台上运行 FrankenPHP，例如 Windows。FrankenPHP 的官方 Docker 镜像既适用于本地开发，也适用于生产环境。

你可以将以下 Dockerfile 作为将基于 FrankenPHP 的 Laravel 应用程序容器化的起点：

```dockerfile
FROM dunglas/frankenphp

RUN install-php-extensions \
    pcntl
    # Add other PHP extensions here...

COPY . /app

ENTRYPOINT ["php", "artisan", "octane:frankenphp"]
```

然后，在开发期间，你可以使用以下 Docker Compose 文件来运行你的应用程序：

```yaml
# compose.yaml
services:
  frankenphp:
    build:
      context: .
    entrypoint: php artisan octane:frankenphp --workers=1 --max-requests=1
    ports:
      - "8000:8000"
    volumes:
      - .:/app
```

如果向 `php artisan octane:start` 命令显式传递了 `--log-level` 选项，Octane 将使用 FrankenPHP 的原生日志记录器，并且除非另有配置，否则将生成结构化的 JSON 日志。

你可以查阅 [FrankenPHP 官方文档](https://frankenphp.dev/docs/docker/)，了解有关使用 Docker 运行 FrankenPHP 的更多信息。

<a name="frankenphp-caddyfile"></a>
#### 自定义 Caddyfile 配置

使用 FrankenPHP 时，你可以在启动 Octane 时使用 `--caddyfile` 选项指定自定义的 Caddyfile：

```shell
php artisan octane:start --server=frankenphp --caddyfile=/path/to/your/Caddyfile
```

这允许你在默认设置之外自定义 FrankenPHP 的配置，例如添加自定义中间件、配置高级路由或设置自定义指令。你可以查阅 [Caddy 官方文档](https://caddyserver.com/docs/caddyfile)，了解有关 Caddyfile 语法和配置选项的更多信息。

<a name="roadrunner"></a>
### RoadRunner

[RoadRunner](https://roadrunner.dev) 由使用 Go 构建的 RoadRunner 二进制文件提供支持。首次启动基于 RoadRunner 的 Octane 服务器时，Octane 会主动为你下载并安装 RoadRunner 二进制文件。

<a name="roadrunner-via-laravel-sail"></a>
#### 通过 Laravel Sail 使用 RoadRunner

如果你计划使用 [Laravel Sail](/docs/{{version}}/sail) 开发你的应用程序，则应该运行以下命令来安装 Octane 和 RoadRunner：

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane spiral/roadrunner-cli spiral/roadrunner-http
```

接下来，你应启动 Sail shell，并使用 `rr` 可执行文件来获取基于 Linux 构建的最新版 RoadRunner 二进制文件：

```shell
./vendor/bin/sail shell

# Within the Sail shell...
./vendor/bin/rr get-binary
```

然后，将 `SUPERVISOR_PHP_COMMAND` 环境变量添加到你应用程序 `docker-compose.yml` 文件中 `laravel.test` 服务的定义中。该环境变量将包含 Sail 使用 Octane 而不是 PHP 开发服务器为你的应用程序提供服务的命令：

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=roadrunner --host=0.0.0.0 --rpc-port=6001 --port='${APP_PORT:-80}'" # [tl! add]
```

最后，确保 `rr` 二进制文件可执行，并构建你的 Sail 镜像：

```shell
chmod +x ./rr

./vendor/bin/sail build --no-cache
```

<a name="swoole"></a>
### Swoole

如果你计划使用 Swoole 应用服务器为你的 Laravel Octane 应用程序提供服务，则必须安装 Swoole PHP 扩展。通常，这可以通过 PECL 完成：

```shell
pecl install swoole
```

<a name="openswoole"></a>
#### Open Swoole

如果你想使用 Open Swoole 应用服务器为你的 Laravel Octane 应用程序提供服务，则必须安装 Open Swoole PHP 扩展。通常，这可以通过 PECL 完成：

```shell
pecl install openswoole
```

将 Laravel Octane 与 Open Swoole 一起使用可获得 Swoole 提供的相同功能，例如并发任务、tick 和间隔。

<a name="swoole-via-laravel-sail"></a>
#### 通过 Laravel Sail 使用 Swoole

> [!WARNING]
> 通过 Sail 为 Octane 应用程序提供服务之前，请确保你拥有最新版本的 Laravel Sail，并在应用程序的根目录中执行 `./vendor/bin/sail build --no-cache`。

或者，你可以使用 [Laravel Sail](/docs/{{version}}/sail)（Laravel 官方的基于 Docker 的开发环境）来开发基于 Swoole 的 Octane 应用程序。Laravel Sail 默认包含 Swoole 扩展。但是，你仍然需要调整 Sail 所使用的 `docker-compose.yml` 文件。

首先，将 `SUPERVISOR_PHP_COMMAND` 环境变量添加到你应用程序 `docker-compose.yml` 文件中 `laravel.test` 服务的定义中。该环境变量将包含 Sail 使用 Octane 而不是 PHP 开发服务器为你的应用程序提供服务的命令：

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=swoole --host=0.0.0.0 --port='${APP_PORT:-80}'" # [tl! add]
```

最后，构建你的 Sail 镜像：

```shell
./vendor/bin/sail build --no-cache
```

<a name="swoole-configuration"></a>
#### Swoole 配置

Swoole 支持一些额外的配置选项，如有必要，你可以将其添加到 `octane` 配置文件中。由于这些选项很少需要修改，因此未包含在默认配置文件中：

```php
'swoole' => [
    'options' => [
        'log_file' => storage_path('logs/swoole_http.log'),
        'package_max_length' => 10 * 1024 * 1024,
    ],
],
```

<a name="serving-your-application"></a>
## 为你的应用程序提供服务

Octane 服务器可以通过 `octane:start` Artisan 命令启动。默认情况下，此命令将使用你应用程序 `octane` 配置文件中 `server` 配置选项所指定的服务器：

```shell
php artisan octane:start
```

默认情况下，Octane 将在 8000 端口启动服务器，因此你可以通过 `http://localhost:8000` 在 Web 浏览器中访问你的应用程序。

<a name="keeping-octane-running-in-production"></a>
#### 在生产环境中保持 Octane 运行

如果你要将 Octane 应用程序部署到生产环境，则应使用诸如 Supervisor 之类的进程监视器来确保 Octane 服务器保持运行。Octane 的 Supervisor 配置文件示例可能如下所示：

```ini
[program:octane]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/example.com/artisan octane:start --server=frankenphp --host=127.0.0.1 --port=8000
autostart=true
autorestart=true
user=forge
redirect_stderr=true
stdout_logfile=/home/forge/example.com/storage/logs/octane.log
stopwaitsecs=3600
```

<a name="serving-your-application-via-https"></a>
### 通过 HTTPS 为你的应用程序提供服务

默认情况下，通过 Octane 运行的应用程序生成的链接以 `http://` 为前缀。在通过 HTTPS 为你的应用程序提供服务时，可以将应用程序 `config/octane.php` 配置文件中使用的 `OCTANE_HTTPS` 环境变量设置为 `true`。当此配置值设置为 `true` 时，Octane 将指示 Laravel 为所有生成的链接加上 `https://` 前缀：

```php
'https' => env('OCTANE_HTTPS', false),
```

<a name="serving-your-application-via-nginx"></a>
### 通过 Nginx 为你的应用程序提供服务

> [!NOTE]
> 如果你还没有准备好管理自己的服务器配置，或者不熟悉如何配置运行健壮的 Laravel Octane 应用程序所需的各种服务，请查看 [Laravel Cloud](https://cloud.laravel.com)，它提供完全托管的 Laravel Octane 支持。

在生产环境中，你应在诸如 Nginx 或 Apache 之类的传统 Web 服务器后面为你的 Octane 应用程序提供服务。这样做可以让 Web 服务器提供图像和样式表等静态资源，并管理 SSL 证书的终止。

在下面的 Nginx 配置示例中，Nginx 将提供站点的静态资源，并将请求代理到运行在 8000 端口上的 Octane 服务器：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name domain.com;
    server_tokens off;
    root /home/forge/domain.com/public;

    index index.php;

    charset utf-8;

    location /index.php {
        try_files /not_exists @octane;
    }

    location / {
        try_files $uri $uri/ @octane;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/domain.com-error.log error;

    error_page 404 /index.php;

    location @octane {
        set $suffix "";

        if ($uri = /index.php) {
            set $suffix ?$query_string;
        }

        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Scheme $scheme;
        proxy_set_header SERVER_PORT $server_port;
        proxy_set_header REMOTE_ADDR $remote_addr;
        proxy_set_header HTTPS $https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_pass http://127.0.0.1:8000$suffix;
    }
}
```

<a name="watching-for-file-changes"></a>
### 监视文件更改

由于 Octane 服务器启动时你的应用程序只会加载到内存一次，因此当你刷新浏览器时，对应用程序文件的任何更改都不会反映出来。例如，添加到 `routes/web.php` 文件中的路由定义只有在服务器重启后才会反映出来。为方便起见，你可以使用 `--watch` 标志指示 Octane 在应用程序内任何文件发生更改时自动重启服务器：

```shell
php artisan octane:start --watch
```

在使用此功能之前，你应确保本地开发环境中已安装 [Node](https://nodejs.org)。此外，你还应在项目中安装 [Chokidar](https://github.com/paulmillr/chokidar) 文件监视库：

```shell
npm install --save-dev chokidar
```

你可以使用应用程序 `config/octane.php` 配置文件中的 `watch` 配置选项来配置应监视的目录和文件。

<a name="specifying-the-worker-count"></a>
### 指定 worker 数量

默认情况下，Octane 将为你的机器提供的每个 CPU 核心启动一个应用程序请求 worker。这些 worker 随后将用于处理进入应用程序的传入 HTTP 请求。你可以在调用 `octane:start` 命令时使用 `--workers` 选项手动指定要启动的 worker 数量：

```shell
php artisan octane:start --workers=4
```

如果你使用的是 Swoole 应用服务器，你还可以指定希望启动多少个["task worker"](#concurrent-tasks)：

```shell
php artisan octane:start --workers=4 --task-workers=6
```

<a name="specifying-the-max-request-count"></a>
### 指定最大请求数

为了帮助防止游离的内存泄漏，Octane 会在任何 worker 处理完 500 个请求后优雅地重启该 worker。要调整此数字，你可以使用 `--max-requests` 选项：

```shell
php artisan octane:start --max-requests=250
```

<a name="specifying-the-max-execution-time"></a>
### 指定最大执行时间

默认情况下，Laravel Octane 通过应用程序 `config/octane.php` 配置文件中的 `max_execution_time` 选项，为传入请求设置 30 秒的最大执行时间：

```php
'max_execution_time' => 30,
```

此设置定义了传入请求在被终止之前允许执行的最大秒数。将此值设置为 `0` 将完全禁用执行时间限制。此配置选项对于处理长时间运行请求的应用程序特别有用，例如文件上传、数据处理或对外部服务的 API 调用。

> [!WARNING]
> 当你修改 `max_execution_time` 配置时，必须重启 Octane 服务器才能使更改生效。

<a name="reloading-the-workers"></a>
### 重新加载 worker

你可以使用 `octane:reload` 命令优雅地重启 Octane 服务器的应用程序 worker。通常，这应在部署之后执行，以便你新部署的代码加载到内存中并用于为后续请求提供服务：

```shell
php artisan octane:reload
```

<a name="stopping-the-server"></a>
### 停止服务器

你可以使用 `octane:stop` Artisan 命令停止 Octane 服务器：

```shell
php artisan octane:stop
```

<a name="checking-the-server-status"></a>
#### 检查服务器状态

你可以使用 `octane:status` Artisan 命令检查 Octane 服务器的当前状态：

```shell
php artisan octane:status
```

<a name="dependency-injection-and-octane"></a>
## 依赖注入与 Octane

由于 Octane 会一次性启动你的应用程序并在处理请求期间将其保留在内存中，因此在构建应用程序时有一些注意事项需要考虑。例如，应用程序服务提供者的 `register` 和 `boot` 方法只会在请求 worker 首次启动时执行一次。在后续请求中，将重用同一个应用程序实例。

鉴于此，在将应用程序服务容器或请求注入任何对象的构造函数时应格外小心。如果这样做，该对象在后续请求中可能会持有过时的容器或请求版本。

Octane 会自动处理在请求之间重置任何第一方框架状态。但是，Octane 并非总是知道如何重置由你的应用程序创建的全局状态。因此，你应了解如何以对 Octane 友好的方式构建你的应用程序。下面，我们将讨论在使用 Octane 时可能导致问题的最常见情况。

<a name="container-injection"></a>
### 容器注入

通常，你应避免将应用程序服务容器或 HTTP 请求实例注入其他对象的构造函数中。例如，以下绑定将整个应用程序服务容器注入到一个绑定为单例的对象中：

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app);
    });
}
```

在此示例中，如果 `Service` 实例在应用程序启动过程中被解析，则容器将被注入到该服务中，并且该 `Service` 实例在后续请求中将持有同一个容器。对于你的特定应用程序，这**可能**不会造成问题；但是，它可能导致容器意外缺少在启动周期后期或由后续请求添加的绑定。

作为一种变通方法，你可以停止将该绑定注册为单例，或者将容器解析器闭包注入到服务中，该闭包始终解析当前的容器实例：

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app);
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance());
});
```

全局 `app` 辅助函数和 `Container::getInstance()` 方法将始终返回最新版本的应用程序容器。

<a name="request-injection"></a>
### 请求注入

通常，你应避免将应用程序服务容器或 HTTP 请求实例注入其他对象的构造函数中。例如，以下绑定将整个请求实例注入到一个绑定为单例的对象中：

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app['request']);
    });
}
```

在此示例中，如果 `Service` 实例在应用程序启动过程中被解析，则 HTTP 请求将被注入到该服务中，并且该 `Service` 实例在后续请求中将持有同一个请求。因此，所有标头、输入和查询字符串数据以及所有其他请求数据都将是不正确的。

作为一种变通方法，你可以停止将该绑定注册为单例，或者将请求解析器闭包注入到服务中，该闭包始终解析当前的请求实例。或者，最推荐的做法是仅在运行时将对象所需的特定请求信息传递给该对象的某个方法：

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app['request']);
});

$this->app->singleton(Service::class, function (Application $app) {
    return new Service(fn () => $app['request']);
});

// Or...

$service->method($request->input('name'));
```

全局 `request` 辅助函数将始终返回应用程序当前正在处理的请求，因此在你的应用程序中使用是安全的。

> [!NOTE]
> 在控制器方法和路由闭包上对 `Illuminate\Http\Request` 实例进行类型提示是可以接受的。

<a name="configuration-repository-injection"></a>
### 配置仓储对象注入

通常，你应避免将配置仓储对象实例注入其他对象的构造函数中。例如，以下绑定将配置仓储对象注入到一个绑定为单例的对象中：

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app->make('config'));
    });
}
```

在此示例中，如果配置值在请求之间发生变化，该服务将无法访问新值，因为它依赖的是原始的仓储对象实例。

作为一种变通方法，你可以停止将该绑定注册为单例，或者将配置仓储对象解析器闭包注入到该类中：

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app->make('config'));
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance()->make('config'));
});
```

全局 `config` 将始终返回最新版本的配置仓储对象，因此在你的应用程序中使用是安全的。

<a name="managing-memory-leaks"></a>
### 管理内存泄漏

请记住，Octane 在请求之间将你的应用程序保留在内存中；因此，向静态维护的数组添加数据将导致内存泄漏。例如，以下控制器存在内存泄漏，因为每次对应用程序的请求都会继续向静态 `$data` 数组添加数据：

```php
use App\Service;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

/**
 * Handle an incoming request.
 */
public function index(Request $request): array
{
    Service::$data[] = Str::random(10);

    return [
        // ...
    ];
}
```

在构建应用程序时，你应格外小心避免创建这些类型的内存泄漏。建议你在本地开发期间监视应用程序的内存使用情况，以确保不会向应用程序引入新的内存泄漏。

<a name="concurrent-tasks"></a>
## 并发任务

> [!WARNING]
> 此功能需要 [Swoole](#swoole)。

使用 Swoole 时，你可以通过轻量级的后台任务并发执行操作。你可以使用 Octane 的 `concurrently` 方法来实现这一点。你可以将此方法与 PHP 数组解构结合使用，以获取每个操作的结果：

```php
use App\Models\User;
use App\Models\Server;
use Laravel\Octane\Facades\Octane;

[$users, $servers] = Octane::concurrently([
    fn () => User::all(),
    fn () => Server::all(),
]);
```

由 Octane 处理的并发任务利用 Swoole 的 "task worker"，并在与传入请求完全不同的进程中执行。可用于处理并发任务的 worker 数量由 `octane:start` 命令上的 `--task-workers` 指令决定：

```shell
php artisan octane:start --workers=4 --task-workers=6
```

在调用 `concurrently` 方法时，由于 Swoole 任务系统的限制，你提供的任务数不应超过 1024 个。

<a name="ticks-and-intervals"></a>
## Tick 与间隔

> [!WARNING]
> 此功能需要 [Swoole](#swoole)。

使用 Swoole 时，你可以注册每隔指定秒数执行的 "tick" 操作。你可以通过 `tick` 方法注册 "tick" 回调。提供给 `tick` 方法的第一个参数应该是表示 ticker 名称的字符串。第二个参数应该是在指定间隔调用的可调用对象。

在此示例中，我们将注册一个每 10 秒调用一次的闭包。通常，`tick` 方法应在应用程序某个服务提供者的 `boot` 方法中调用：

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10);
```

使用 `immediate` 方法，你可以指示 Octane 在 Octane 服务器最初启动时立即调用 tick 回调，并在之后每隔 N 秒调用：

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10)
    ->immediate();
```

<a name="the-octane-cache"></a>
## Octane 缓存

> [!WARNING]
> 此功能需要 [Swoole](#swoole)。

使用 Swoole 时，你可以利用 Octane 缓存驱动，它提供高达每秒 200 万次操作的读写速度。因此，对于需要缓存层提供极高读写速度的应用程序来说，此缓存驱动是一个绝佳的选择。

此缓存驱动由 [Swoole 表](https://www.swoole.co.uk/docs/modules/swoole-table) 提供支持。缓存中存储的所有数据都可供服务器上的所有 worker 使用。但是，当服务器重启时，缓存的数据将被清空：

```php
Cache::store('octane')->put('framework', 'Laravel', 30);
```

> [!NOTE]
> Octane 缓存中允许的最大条目数可以在应用程序的 `octane` 配置文件中定义。

<a name="cache-intervals"></a>
### 缓存间隔

除了 Laravel 缓存系统提供的常规方法之外，Octane 缓存驱动还提供基于间隔的缓存。这些缓存会按指定间隔自动刷新，并且应在应用程序某个服务提供者的 `boot` 方法中注册。例如，以下缓存将每五秒刷新一次：

```php
use Illuminate\Support\Str;

Cache::store('octane')->interval('random', function () {
    return Str::random(10);
}, seconds: 5);
```

<a name="tables"></a>
## 表

> [!WARNING]
> 此功能需要 [Swoole](#swoole)。

使用 Swoole 时，你可以定义并操作你自己的任意 [Swoole 表](https://www.swoole.co.uk/docs/modules/swoole-table)。Swoole 表提供极高的性能吞吐量，并且这些表中的数据可供服务器上的所有 worker 访问。但是，当服务器重启时，其中的数据将丢失。

表应在应用程序 `octane` 配置文件的 `tables` 配置数组中定义。一个最多允许 1000 行的示例表已经为你配置好了。如下所示，可以通过在列类型之后指定列大小来配置字符串列的最大大小：

```php
'tables' => [
    'example:1000' => [
        'name' => 'string:1000',
        'votes' => 'int',
    ],
],
```

要访问表，你可以使用 `Octane::table` 方法：

```php
use Laravel\Octane\Facades\Octane;

Octane::table('example')->set('uuid', [
    'name' => 'Nuno Maduro',
    'votes' => 1000,
]);

return Octane::table('example')->get('uuid');
```

> [!WARNING]
> Swoole 表支持的列类型有：`string`、`int` 和 `float`。
