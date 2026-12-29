# 配置

- [简介](#introduction)
- [环境配置](#environment-configuration)
    - [环境变量类型](#environment-variable-types)
    - [获取环境配置](#retrieving-environment-configuration)
    - [确定当前环境](#determining-the-current-environment)
    - [加密环境文件](#encrypting-environment-files)
- [访问配置值](#accessing-configuration-values)
- [配置缓存](#configuration-caching)
- [配置发布](#configuration-publishing)
- [调试模式](#debug-mode)
- [维护模式](#maintenance-mode)

<a name="introduction"></a>
## 简介

Laravel 框架的所有配置文件都存储在 `config` 目录中。每个选项都有文档说明，因此请随意查看这些文件，熟悉你可用的选项。

这些配置文件允许你配置数据库连接信息、邮件服务器信息，以及各种其他核心配置值，例如应用程序 URL 和加密密钥。

<a name="the-about-command"></a>
#### `about` 命令

Laravel 可以通过 `about` Artisan 命令显示应用程序的配置、驱动程序和环境的概览。

```shell
php artisan about
```

如果你只对应用程序概览输出中的特定部分感兴趣，可以使用 `--only` 选项筛选该部分：

```shell
php artisan about --only=environment
```

或者，要详细查看特定配置文件的值，你可以使用 `config:show` Artisan 命令：

```shell
php artisan config:show database
```

<a name="environment-configuration"></a>
## 环境配置

根据应用程序运行的环境使用不同的配置值通常很有帮助。例如，你可能希望在本地使用与生产服务器上不同的缓存驱动程序。

为了让这变得轻而易举，Laravel 使用了 [DotEnv](https://github.com/vlucas/phpdotenv) PHP 库。在全新的 Laravel 安装中，应用程序的根目录将包含一个 `.env.example` 文件，该文件定义了许多常见的环境变量。在 Laravel 安装过程中，此文件会自动复制到 `.env`。

Laravel 默认的 `.env` 文件包含一些常见配置值，这些值可能因应用程序是在本地还是在生产 Web 服务器上运行而有所不同。然后，`config` 目录中的配置文件会使用 Laravel 的 `env` 函数读取这些值。

如果你与团队一起开发，你可能希望继续在应用程序中包含并更新 `.env.example` 文件。通过在示例配置文件中放置占位符值，团队中的其他开发人员可以清楚地看到运行应用程序所需的环境变量。

> [!NOTE]
> `.env` 文件中的任何变量都可以被外部环境变量（例如服务器级或系统级环境变量）覆盖。

<a name="environment-file-security"></a>
#### 环境文件安全

你的 `.env` 文件不应提交到应用程序的源代码管理中，因为使用你的应用程序的每个开发人员 / 服务器可能需要不同的环境配置。此外，如果入侵者获得对源代码管理仓库的访问权限，这将带来安全风险，因为任何敏感凭据都会暴露。

但是，可以使用 Laravel 内置的[环境加密](#encrypting-environment-files)来加密你的环境文件。加密后的环境文件可以安全地放入源代码管理。

<a name="additional-environment-files"></a>
#### 附加环境文件

在加载应用程序的环境变量之前，Laravel 会判断是否从外部提供了 `APP_ENV` 环境变量，或者是否指定了 `--env` CLI 参数。如果是这样，Laravel 将尝试加载 `.env.[APP_ENV]` 文件（如果存在）。如果不存在，则将加载默认的 `.env` 文件。

<a name="environment-variable-types"></a>
### 环境变量类型

`.env` 文件中的所有变量通常都被解析为字符串，因此创建了一些保留值，使 `env()` 函数能够返回更多种类的类型：

<div class="overflow-auto">

| `.env` 值 | `env()` 值 |
| ------------ | ------------- |
| true         | (bool) true   |
| (true)       | (bool) true   |
| false        | (bool) false  |
| (false)      | (bool) false  |
| empty        | (string) ''   |
| (empty)      | (string) ''   |
| null         | (null) null   |
| (null)       | (null) null   |

</div>

如果你需要定义包含空格的环境变量值，可以用双引号将值括起来：

```ini
APP_NAME="My Application"
```

<a name="retrieving-environment-configuration"></a>
### 获取环境配置

当你的应用程序收到请求时，`.env` 文件中列出的所有变量都会被加载到 `$_ENV` PHP 超全局变量中。但是，你可以在配置文件中使用 `env` 函数从这些变量中获取值。事实上，如果你查看 Laravel 配置文件，你会注意到许多选项已经使用了此函数：

```php
'debug' => (bool) env('APP_DEBUG', false),
```

传递给 `env` 函数的第二个值是“默认值”。如果给定键不存在环境变量，则将返回此值。

<a name="determining-the-current-environment"></a>
### 确定当前环境

当前应用程序环境通过 `.env` 文件中的 `APP_ENV` 变量确定。你可以通过 `App` [门面](/docs/{{version}}/facades)上的 `environment` 方法访问此值：

```php
use Illuminate\Support\Facades\App;

$environment = App::environment();
```

你还可以向 `environment` 方法传递参数，以判断环境是否与给定值匹配。如果环境匹配任何给定值，该方法将返回 `true`：

```php
if (App::environment('local')) {
    // The environment is local
}

if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging...
}
```

> [!NOTE]
> 当前应用程序环境检测可以通过定义服务器级 `APP_ENV` 环境变量来覆盖。

<a name="encrypting-environment-files"></a>
### 加密环境文件

未加密的环境文件绝不应存储在源代码管理中。但是，Laravel 允许你加密环境文件，以便它们可以安全地与应用程序的其余部分一起添加到源代码管理。

<a name="encryption"></a>
#### 加密

要加密环境文件，你可以使用 `env:encrypt` 命令：

```shell
php artisan env:encrypt
```

运行 `env:encrypt` 命令将加密你的 `.env` 文件，并将加密内容放入 `.env.encrypted` 文件中。解密密钥会在命令输出中显示，应将其存储在安全的密码管理器中。如果你想提供自己的加密密钥，可以在调用命令时使用 `--key` 选项：

```shell
php artisan env:encrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

> [!NOTE]
> 提供的密钥长度应与所使用的加密密码算法所需的密钥长度匹配。默认情况下，Laravel 将使用 `AES-256-CBC` 密码算法，它需要 32 个字符的密钥。你可以在调用命令时传递 `--cipher` 选项，自由使用 Laravel [加密器](/docs/{{version}}/encryption)支持的任何密码算法。

如果你的应用程序有多个环境文件，例如 `.env` 和 `.env.staging`，你可以通过 `--env` 选项提供环境名称，指定要加密的环境文件：

```shell
php artisan env:encrypt --env=staging
```

<a name="readable-variable-names"></a>
#### 可读的变量名

加密环境文件时，你可以使用 `--readable` 选项在加密变量值的同时保留可见的变量名：

```shell
php artisan env:encrypt --readable
```

这将生成以下格式的加密文件：

```ini
APP_NAME=eyJpdiI6...
APP_ENV=eyJpdiI6...
APP_KEY=eyJpdiI6...
APP_DEBUG=eyJpdiI6...
APP_URL=eyJpdiI6...
```

使用可读格式可以让你查看存在哪些环境变量，而不会暴露敏感数据。它还使审查拉取请求变得更加容易，因为你可以看到添加、删除或重命名了哪些变量，而无需解密文件。

解密环境文件时，Laravel 会自动检测使用了哪种格式，因此 `env:decrypt` 命令不需要额外选项。

> [!NOTE]
> 使用 `--readable` 选项时，原始环境文件中的注释和空行不会包含在加密输出中。

<a name="updating-readable-environment-files"></a>
#### 更新可读环境文件

更新可读的加密环境文件时，Laravel 会保留未更改的值，并移除源环境文件中不再存在的变量：

```shell
php artisan env:encrypt --readable --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

如果加密文件不存在，则会创建它。更新现有文件时，请提供创建它时所用的相同加密密钥和密码算法。如果无法解密该文件，命令将失败而不会覆盖它。

要再次加密所有值，请使用 `--force` 选项。这允许你更改加密密钥或替换无效的加密文件：

```shell
php artisan env:encrypt --readable --force --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

<a name="decryption"></a>
#### 解密

要解密环境文件，你可以使用 `env:decrypt` 命令。此命令需要一个解密密钥，Laravel 将从 `LARAVEL_ENV_ENCRYPTION_KEY` 环境变量中获取它：

```shell
php artisan env:decrypt
```

或者，可以通过 `--key` 选项将密钥直接提供给命令：

```shell
php artisan env:decrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

调用 `env:decrypt` 命令时，Laravel 将解密 `.env.encrypted` 文件的内容，并将解密后的内容放入 `.env` 文件中。

可以向 `env:decrypt` 命令提供 `--cipher` 选项，以使用自定义加密密码算法：

```shell
php artisan env:decrypt --key=qUWuNRdfuImXcKxZ --cipher=AES-128-CBC
```

如果你的应用程序有多个环境文件，例如 `.env` 和 `.env.staging`，你可以通过 `--env` 选项提供环境名称，指定要解密的环境文件：

```shell
php artisan env:decrypt --env=staging
```

为了覆盖现有的环境文件，你可以向 `env:decrypt` 命令提供 `--force` 选项：

```shell
php artisan env:decrypt --force
```

<a name="accessing-configuration-values"></a>
## 访问配置值

你可以使用 `Config` 门面或全局 `config` 函数从应用程序中的任何位置轻松访问配置值。可以使用“点”语法访问配置值，该语法包括你要访问的文件名和选项名。也可以指定默认值，如果配置选项不存在，将返回该默认值：

```php
use Illuminate\Support\Facades\Config;

$value = Config::get('app.timezone');

$value = config('app.timezone');

// Retrieve a default value if the configuration value does not exist...
$value = config('app.timezone', 'Asia/Seoul');
```

要在运行时设置配置值，你可以调用 `Config` 门面的 `set` 方法，或向 `config` 函数传递数组：

```php
Config::set('app.timezone', 'America/Chicago');

config(['app.timezone' => 'America/Chicago']);
```

为了协助静态分析，`Config` 门面还提供了类型化的配置检索方法。如果检索到的配置值与预期类型不匹配，将抛出异常：

```php
Config::string('config-key');
Config::integer('config-key');
Config::float('config-key');
Config::boolean('config-key');
Config::array('config-key');
Config::collection('config-key');
```

<a name="configuration-caching"></a>
## 配置缓存

为了给你的应用程序提速，你应该使用 `config:cache` Artisan 命令将所有配置文件缓存到单个文件中。这将把应用程序的所有配置选项合并到一个文件中，框架可以快速加载该文件。

通常，你应该将 `php artisan config:cache` 命令作为生产部署过程的一部分运行。该命令不应在本地开发期间运行，因为在应用程序开发过程中经常需要更改配置选项。

一旦配置被缓存，框架在请求或 Artisan 命令期间将不会加载应用程序的 `.env` 文件；因此，`env` 函数将只返回外部的、系统级的环境变量。

因此，你应确保只在应用程序的配置（`config`）文件中调用 `env` 函数。你可以查看 Laravel 的默认配置文件来了解许多示例。可以使用[上述](#accessing-configuration-values)的 `config` 函数从应用程序中的任何位置访问配置值。

`config:clear` 命令可用于清除已缓存的配置：

```shell
php artisan config:clear
```

> [!WARNING]
> 如果你在部署过程中执行 `config:cache` 命令，应确保只在配置文件中调用 `env` 函数。一旦配置被缓存，`.env` 文件将不会被加载；因此，`env` 函数将只返回外部的、系统级的环境变量。

<a name="configuration-publishing"></a>
## 配置发布

Laravel 的大多数配置文件已经在应用程序的 `config` 目录中发布；但是，某些配置文件（如 `cors.php` 和 `view.php`）默认未发布，因为大多数应用程序永远不需要修改它们。

但是，你可以使用 `config:publish` Artisan 命令发布任何默认未发布的配置文件：

```shell
php artisan config:publish

php artisan config:publish --all
```

<a name="debug-mode"></a>
## 调试模式

`config/app.php` 配置文件中的 `debug` 选项决定了向用户实际显示多少关于错误的信息。默认情况下，此选项设置为遵循 `APP_DEBUG` 环境变量的值，该变量存储在你的 `.env` 文件中。

> [!WARNING]
> 对于本地开发，你应将 `APP_DEBUG` 环境变量设置为 `true`。**在生产环境中，此值应始终为 `false`。如果该变量在生产环境中设置为 `true`，你可能会将敏感配置值暴露给应用程序的最终用户。**

<a name="maintenance-mode"></a>
## 维护模式

当你的应用程序处于维护模式时，将针对进入应用程序的所有请求显示自定义视图。这使得在更新或执行维护时“禁用”应用程序变得容易。默认的中间件栈中包含维护模式检查。如果应用程序处于维护模式，将抛出 `Symfony\Component\HttpKernel\Exception\HttpException` 实例，状态码为 503。

要启用维护模式，请执行 `down` Artisan 命令：

```shell
php artisan down
```

如果你希望所有维护模式响应都发送 `Refresh` HTTP 标头，可以在调用 `down` 命令时提供 `refresh` 选项。`Refresh` 标头将指示浏览器在指定的秒数后自动刷新页面：

```shell
php artisan down --refresh=15
```

你还可以向 `down` 命令提供 `retry` 选项，该值将设置为 `Retry-After` HTTP 标头的值，尽管浏览器通常会忽略此标头：

```shell
php artisan down --retry=60
```

<a name="bypassing-maintenance-mode"></a>
#### 绕过维护模式

要允许使用秘密令牌绕过维护模式，你可以使用 `secret` 选项指定维护模式绕过令牌：

```shell
php artisan down --secret="1630542a-246b-4b66-afa1-dd72a4c43515"
```

将应用程序置于维护模式后，你可以导航到与此令牌匹配的应用程序 URL，Laravel 将向你的浏览器发放一个维护模式绕过 Cookie：

```shell
https://example.com/1630542a-246b-4b66-afa1-dd72a4c43515
```

如果你希望 Laravel 为你生成秘密令牌，可以使用 `with-secret` 选项。应用程序进入维护模式后，秘密值将显示给你：

```shell
php artisan down --with-secret
```

访问此隐藏路由后，你将被重定向到应用程序的 `/` 路由。一旦 Cookie 已发放给你的浏览器，你就可以像未处于维护模式一样正常浏览应用程序。

> [!NOTE]
> 你的维护模式秘密值通常应由字母数字字符组成，并可选择包含连字符。你应避免使用在 URL 中具有特殊含义的字符，例如 `?` 或 `&`。

<a name="maintenance-mode-on-multiple-servers"></a>
#### 多服务器上的维护模式

默认情况下，Laravel 使用基于文件的系统来判断应用程序是否处于维护模式。这意味着要激活维护模式，必须在承载应用程序的每台服务器上执行 `php artisan down` 命令。

或者，Laravel 提供了一种基于缓存的方法来处理维护模式。该方法只需要在一台服务器上运行 `php artisan down` 命令。要使用此方法，请修改应用程序 `.env` 文件中的维护模式变量。你应选择一个所有服务器均可访问的缓存 `store`。这可以确保维护模式状态在每台服务器上保持一致：

```ini
APP_MAINTENANCE_DRIVER=cache
APP_MAINTENANCE_STORE=database
```

<a name="pre-rendering-the-maintenance-mode-view"></a>
#### 预渲染维护模式视图

如果你在部署期间使用 `php artisan down` 命令，当你的 Composer 依赖项或其他基础设施组件正在更新时，用户访问应用程序仍可能偶尔遇到错误。这是因为 Laravel 框架的很大一部分必须启动，才能判断你的应用程序处于维护模式，并使用模板引擎渲染维护模式视图。

因此，Laravel 允许你预渲染一个维护模式视图，该视图将在请求周期的最开始返回。此视图在你的应用程序的任何依赖项加载之前渲染。你可以使用 `down` 命令的 `render` 选项预渲染你选择的模板：

```shell
php artisan down --render="errors::503"
```

<a name="redirecting-maintenance-mode-requests"></a>
#### 重定向维护模式请求

在维护模式下，Laravel 将为用户尝试访问的所有应用程序 URL 显示维护模式视图。如果需要，你可以指示 Laravel 将所有请求重定向到特定 URL。这可以使用 `redirect` 选项来完成。例如，你可能希望将所有请求重定向到 `/` URI：

```shell
php artisan down --redirect=/
```

<a name="disabling-maintenance-mode"></a>
#### 禁用维护模式

要禁用维护模式，请使用 `up` 命令：

```shell
php artisan up
```

> [!NOTE]
> 你可以通过在 `resources/views/errors/503.blade.php` 定义自己的模板来定制默认的维护模式模板。

<a name="maintenance-mode-queues"></a>
#### 维护模式与队列

当你的应用程序处于维护模式时，不会处理任何[队列任务](/docs/{{version}}/queues)。一旦应用程序退出维护模式，这些任务将继续正常处理。

<a name="alternatives-to-maintenance-mode"></a>
#### 维护模式的替代方案

由于维护模式需要应用程序有几秒钟的停机时间，你可以考虑在 [Laravel Cloud](https://cloud.laravel.com) 这样的全托管平台上运行应用程序，以实现 Laravel 的零停机部署。
