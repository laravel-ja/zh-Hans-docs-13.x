# Laravel Valet

- [简介](#introduction)
- [安装](#installation)
    - [升级 Valet](#upgrading-valet)
- [服务站点](#serving-sites)
    - [“park” 命令](#the-park-command)
    - [“link” 命令](#the-link-command)
    - [使用 TLS 保护站点](#securing-sites)
    - [服务默认站点](#serving-a-default-site)
    - [按站点设置 PHP 版本](#per-site-php-versions)
- [共享站点](#sharing-sites)
    - [在本地网络上共享站点](#sharing-sites-on-your-local-network)
- [站点特定环境变量](#site-specific-environment-variables)
- [代理服务](#proxying-services)
- [自定义 Valet 驱动程序](#custom-valet-drivers)
    - [本地驱动程序](#local-drivers)
- [其他 Valet 命令](#other-valet-commands)
- [Valet 目录与文件](#valet-directories-and-files)
    - [磁盘访问](#disk-access)

<a name="introduction"></a>
## 简介

> [!NOTE]
> 想要在 macOS 或 Windows 上开发 Laravel 应用程序的更简单方法吗？查看 [Laravel Herd](https://herd.laravel.com)。Herd 包含开始 Laravel 开发所需的一切，包括 Valet、PHP 和 Composer。

[Laravel Valet](https://github.com/laravel/valet) 是一个为 macOS 极简主义者设计的开发环境。Laravel Valet 将你的 Mac 配置为在机器启动时始终在后台运行 [Nginx](https://www.nginx.com/)。然后，使用 [DnsMasq](https://en.wikipedia.org/wiki/Dnsmasq)，Valet 将所有对 `*.test` 域的请求代理到本地机器上安装的站点。

换句话说，Valet 是一个非常快速的 Laravel 开发环境，大约使用 7 MB 的 RAM。Valet 并不能完全替代 [Sail](/docs/{{version}}/sail) 或 [Homestead](/docs/{{version}}/homestead)，但如果你想要灵活的基础功能、追求极致速度，或者在一台内存有限的机器上工作，它提供了一个很好的选择。

开箱即用，Valet 的支持包括但不限于：

<style>
    #valet-support > ul {
        column-count: 3; -moz-column-count: 3; -webkit-column-count: 3;
        line-height: 1.9;
    }
</style>

<div id="valet-support" markdown="1">

- [Laravel](https://laravel.com)
- [Bedrock](https://roots.io/bedrock/)
- [CakePHP 3](https://cakephp.org)
- [ConcreteCMS](https://www.concretecms.com/)
- [Contao](https://contao.org/en/)
- [Craft](https://craftcms.com)
- [Drupal](https://www.drupal.org/)
- [ExpressionEngine](https://www.expressionengine.com/)
- [Jigsaw](https://jigsaw.tighten.co)
- [Joomla](https://www.joomla.org/)
- [Katana](https://github.com/themsaid/katana)
- [Kirby](https://getkirby.com/)
- [Magento](https://magento.com/)
- [OctoberCMS](https://octobercms.com/)
- [Sculpin](https://sculpin.io/)
- [Slim](https://www.slimframework.com)
- [Statamic](https://statamic.com)
- Static HTML
- [Symfony](https://symfony.com)
- [WordPress](https://wordpress.org)
- [Zend](https://framework.zend.com)

</div>

但是，你可以使用自己的[自定义驱动程序](#custom-valet-drivers)来扩展 Valet。

<a name="installation"></a>
## 安装

> [!WARNING]
> Valet 需要 macOS 和 [Homebrew](https://brew.sh/)。在安装之前，你应确保没有其他程序（如 Apache 或 Nginx）占用本地机器的 80 端口。

首先，你需要使用 `update` 命令确保 Homebrew 是最新的：

```shell
brew update
```

接下来，你应该使用 Homebrew 安装 PHP：

```shell
brew install php
```

安装 PHP 后，你就可以安装 [Composer 包管理器](https://getcomposer.org)了。此外，你应确保 `$HOME/.composer/vendor/bin` 目录位于系统的“PATH”中。安装 Composer 后，你可以将 Laravel Valet 安装为全局 Composer 包：

```shell
composer global require laravel/valet
```

最后，你可以执行 Valet 的 `install` 命令。这将配置并安装 Valet 和 DnsMasq。此外，Valet 依赖的守护进程将被配置为在系统启动时启动：

```shell
valet install
```

安装 Valet 后，尝试在终端中使用类似 `ping foobar.test` 的命令 ping 任何 `*.test` 域。如果 Valet 安装正确，你应该看到该域在 `127.0.0.1` 上响应。

每次机器启动时，Valet 都会自动启动其所需的服务。

<a name="php-versions"></a>
#### PHP 版本

> [!NOTE]
> 你可以不修改全局 PHP 版本，而是通过 `isolate` [命令](#per-site-php-versions)让 Valet 为各站点使用各自的 PHP 版本。

Valet 允许你使用 `valet use php@version` 命令切换 PHP 版本。如果尚未安装指定的 PHP 版本，Valet 将通过 Homebrew 安装它：

```shell
valet use php@8.2

valet use php
```

你还可以在项目根目录中创建 `.valetrc` 文件。`.valetrc` 文件应包含站点应使用的 PHP 版本：

```shell
php=php@8.2
```

创建此文件后，你只需执行 `valet use` 命令，该命令将通过读取文件来确定站点的首选 PHP 版本。

> [!WARNING]
> 即使你安装了多个 PHP 版本，Valet 一次也只能使用一个 PHP 版本来服务站点。

<a name="database"></a>
#### 数据库

如果你的应用程序需要数据库，请查看 [DBngin](https://dbngin.com)，它提供免费的一体化数据库管理工具，包括 MySQL、PostgreSQL 和 Redis。安装 DBngin 后，你可以使用 `root` 用户名和空字符串作为密码连接到位于 `127.0.0.1` 的数据库。

<a name="resetting-your-installation"></a>
#### 重置你的安装

如果你的 Valet 安装无法正常运行，执行 `composer global require laravel/valet` 命令后跟 `valet install` 将重置你的安装，并可解决各种问题。在极少数情况下，可能需要通过执行 `valet uninstall --force` 后跟 `valet install` 来“硬重置”Valet。

<a name="upgrading-valet"></a>
### 升级 Valet

你可以通过在终端中执行 `composer global require laravel/valet` 命令来更新 Valet 安装。升级后，建议运行 `valet install` 命令，以便 Valet 在必要时对配置文件进行额外的升级。

<a name="upgrading-to-valet-4"></a>
#### 升级到 Valet 4

如果你从 Valet 3 升级到 Valet 4，请采取以下步骤正确升级你的 Valet 安装：

<div class="content-list" markdown="1">

- 如果你已添加 `.valetphprc` 文件来自定义站点的 PHP 版本，请将每个 `.valetphprc` 文件重命名为 `.valetrc`。然后，在 `.valetrc` 文件的现有内容前加上 `php=`。
- 更新任何自定义驱动程序，使其与新的驱动程序系统的命名空间、扩展名、类型提示和返回类型提示匹配。你可以参考 Valet 的 [SampleValetDriver](https://github.com/laravel/valet/blob/d7787c025e60abc24a5195dc7d4c5c6f2d984339/cli/stubs/SampleValetDriver.php) 作为示例。
- 如果你使用 PHP 7.1 - 7.4 来为站点提供服务，请确保仍使用 Homebrew 安装 8.0 或更高版本的 PHP，因为 Valet 会使用该版本（即使它不是你的主链接版本）来运行部分脚本。

</div>

<a name="serving-sites"></a>
## 服务站点

安装 Valet 后，你就可以开始为你的 Laravel 应用程序提供服务了。Valet 提供两个命令来帮助你为应用程序提供服务：`park` 和 `link`。

<a name="the-park-command"></a>
### `park` 命令

`park` 命令注册你机器上包含应用程序的目录。一旦该目录通过 Valet 被“停放”，该目录内的所有目录都可以在 Web 浏览器中通过 `http://<directory-name>.test` 访问：

```shell
cd ~/Sites

valet park
```

就是这样。现在，你在“停放的”目录中创建的任何应用程序都将自动使用 `http://<directory-name>.test` 约定进行服务。因此，如果你停放的目录包含名为“laravel”的目录，则该目录中的应用程序可通过 `http://laravel.test` 访问。此外，Valet 自动允许你使用通配符子域（`http://foo.laravel.test`）访问站点。

<a name="the-link-command"></a>
### `link` 命令

`link` 命令也可用于服务你的 Laravel 应用程序。如果你想服务单个目录中的单个站点而不是整个目录，此命令很有用：

```shell
cd ~/Sites/laravel

valet link
```

一旦应用程序使用 `link` 命令链接到 Valet，你就可以使用其目录名称访问该应用程序。因此，上面示例中链接的站点可以通过 `http://laravel.test` 访问。此外，Valet 自动允许你使用通配符子域（`http://foo.laravel.test`）访问站点。

如果你希望在另一个主机名上服务该应用程序，可以将主机名传递给 `link` 命令。例如，你可以运行以下命令使应用程序在 `http://application.test` 可用：

```shell
cd ~/Sites/laravel

valet link application
```

当然，你也可以使用 `link` 命令在子域上服务应用程序：

```shell
valet link api.application
```

你可以执行 `links` 命令来显示所有链接的目录列表：

```shell
valet links
```

`unlink` 命令可用于删除站点的符号链接：

```shell
cd ~/Sites/laravel

valet unlink
```

<a name="securing-sites"></a>
### 使用 TLS 保护站点

默认情况下，Valet 通过 HTTP 为站点提供服务。但是，如果你想使用 HTTP/2 通过加密的 TLS 为站点提供服务，可以使用 `secure` 命令。例如，如果你的站点由 Valet 在 `laravel.test` 域上提供服务，你应该运行以下命令来为它启用保护：

```shell
valet secure laravel
```

要“取消保护”站点并恢复为通过明文 HTTP 提供流量，请使用 `unsecure` 命令。与 `secure` 命令一样，此命令接受你希望取消保护的主机名：

```shell
valet unsecure laravel
```

<a name="serving-a-default-site"></a>
### 服务默认站点

有时，你可能希望配置 Valet 在访问未知的 `test` 域时服务“默认”站点而不是 `404`。为此，你可以向 `~/.config/valet/config.json` 配置文件添加 `default` 选项，其中包含应作为默认站点的站点路径：

    "default": "/Users/Sally/Sites/example-site",

<a name="per-site-php-versions"></a>
### 按站点设置 PHP 版本

默认情况下，Valet 使用你的全局 PHP 安装来服务站点。但是，如果你需要在多个站点之间支持多个 PHP 版本，你可以使用 `isolate` 命令指定特定站点应使用的 PHP 版本。`isolate` 命令配置 Valet 对位于当前工作目录中的站点使用指定的 PHP 版本：

```shell
cd ~/Sites/example-site

valet isolate php@8.0
```

如果你的站点名称与其所在目录的名称不匹配，你可以使用 `--site` 选项指定站点名称：

```shell
valet isolate php@8.0 --site="site-name"
```

为方便起见，你可以使用 `valet php`、`composer` 和 `which-php` 命令，根据站点配置的 PHP 版本将调用代理到适当的 PHP CLI 或工具：

```shell
valet php
valet composer
valet which-php
```

你可以执行 `isolated` 命令来显示所有隔离的站点及其 PHP 版本列表：

```shell
valet isolated
```

要将站点恢复为 Valet 全局安装的 PHP 版本，你可以从站点根目录调用 `unisolate` 命令：

```shell
valet unisolate
```

<a name="sharing-sites"></a>
## 共享站点

Valet 包含一个命令，用于与世界共享你的本地站点，提供了一种在移动设备上测试站点或与团队成员和客户共享站点的简便方法。

开箱即用，Valet 支持通过 ngrok 或 Expose 共享你的站点。在共享站点之前，你应使用 `share-tool` 命令更新 Valet 配置，指定 `ngrok`、`expose` 或 `cloudflared`：

```shell
valet share-tool ngrok
```

如果你选择的工具尚未通过 Homebrew（对于 ngrok 和 cloudflared）或 Composer（对于 Expose）安装，Valet 会自动提示你安装它。当然，这两个工具都需要你在开始共享站点之前认证你的 ngrok 或 Expose 账户。

要共享站点，请在终端中导航到站点的目录并运行 Valet 的 `share` 命令。公开可访问的 URL 将被放入你的剪贴板，可以直接粘贴到浏览器中或与你的团队共享：

```shell
cd ~/Sites/laravel

valet share
```

要停止共享你的站点，你可以按 `Control + C`。

> [!WARNING]
> 如果你使用自定义 DNS 服务器（如 `1.1.1.1`），ngrok 共享可能无法正常工作。如果你的机器上出现这种情况，请打开 Mac 的系统设置，转到网络设置，打开高级设置，然后转到 DNS 选项卡并将 `127.0.0.1` 添加为你的第一个 DNS 服务器。

<a name="sharing-sites-via-ngrok"></a>
#### 通过 Ngrok 共享站点

使用 ngrok 共享你的站点需要你[创建 ngrok 账户](https://dashboard.ngrok.com/signup)并[设置身份验证令牌](https://dashboard.ngrok.com/get-started/your-authtoken)。获得身份验证令牌后，你可以使用该令牌更新你的 Valet 配置：

```shell
valet set-ngrok-token YOUR_TOKEN_HERE
```

> [!NOTE]
> 你可以将额外的 ngrok 参数传递给 share 命令，例如 `valet share --region=eu`。有关更多信息，请查阅 [ngrok 文档](https://ngrok.com/docs)。

<a name="sharing-sites-via-expose"></a>
#### 通过 Expose 共享站点

使用 Expose 共享你的站点需要你[创建 Expose 账户](https://expose.dev/register)并[通过你的身份验证令牌与 Expose 进行身份验证](https://expose.dev/docs/getting-started/authentication)。

你可以查阅 [Expose 文档](https://expose.dev/docs)以获取有关其支持的其他命令行参数的信息。

<a name="sharing-sites-on-your-local-network"></a>
### 在本地网络上共享站点

默认情况下，Valet 将传入流量限制在内部 `127.0.0.1` 接口上，以免你的开发机器暴露在来自互联网的安全风险中。

如果你希望允许本地网络上的其他设备通过你机器的 IP 地址（例如：`192.168.1.10/application.test`）访问你机器上的 Valet 站点，你需要手动编辑该站点的相应 Nginx 配置文件，以移除 `listen` 指令上的限制。你应该移除 80 和 443 端口的 `listen` 指令上的 `127.0.0.1:` 前缀。

如果你尚未对项目运行 `valet secure`，你可以通过编辑 `/usr/local/etc/nginx/valet/valet.conf` 文件来为所有非 HTTPS 站点开放网络访问。但是，如果你通过 HTTPS 服务项目站点（你已经对该站点运行了 `valet secure`），那么你应该编辑 `~/.config/valet/Nginx/app-name.test` 文件。

更新 Nginx 配置后，运行 `valet restart` 命令以应用配置更改。

<a name="site-specific-environment-variables"></a>
## 站点特定环境变量

使用其他框架的一些应用程序可能依赖服务器环境变量，但不提供在项目内配置这些变量的方法。Valet 允许你通过在项目根目录中添加 `.valet-env.php` 文件来配置站点特定的环境变量。此文件应返回一个由站点 / 环境变量对组成的数组，其中的键值对会被添加到该数组中指定的每个站点的全局 `$_SERVER` 数组：

```php
<?php

return [
    // Set $_SERVER['key'] to "value" for the laravel.test site...
    'laravel' => [
        'key' => 'value',
    ],

    // Set $_SERVER['key'] to "value" for all sites...
    '*' => [
        'key' => 'value',
    ],
];
```

<a name="proxying-services"></a>
## 代理服务

有时你可能希望将 Valet 域代理到本地机器上的另一个服务。例如，你可能偶尔需要在运行 Valet 的同时在 Docker 中运行一个单独的站点；但是，Valet 和 Docker 不能同时绑定到 80 端口。

要解决这个问题，你可以使用 `proxy` 命令生成代理。例如，你可以将来自 `http://elasticsearch.test` 的所有流量代理到 `http://127.0.0.1:9200`：

```shell
# Proxy over HTTP...
valet proxy elasticsearch http://127.0.0.1:9200

# Proxy over TLS + HTTP/2...
valet proxy elasticsearch http://127.0.0.1:9200 --secure
```

你可以使用 `unproxy` 命令移除代理：

```shell
valet unproxy elasticsearch
```

你可以使用 `proxies` 命令列出所有被代理的站点配置：

```shell
valet proxies
```

<a name="custom-valet-drivers"></a>
## 自定义 Valet 驱动程序

你可以编写自己的 Valet“驱动程序”来服务运行在 Valet 原生不支持的框架或 CMS 上的 PHP 应用程序。安装 Valet 时，会创建一个 `~/.config/valet/Drivers` 目录，其中包含一个 `SampleValetDriver.php` 文件。此文件包含一个示例驱动程序实现，用于演示如何编写自定义驱动程序。编写驱动程序只需要你实现三个方法：`serves`、`isStaticFile` 和 `frontControllerPath`。

这三个方法都接收 `$sitePath`、`$siteName` 和 `$uri` 值作为参数。`$sitePath` 是你机器上正在服务的站点的完全限定路径，例如 `/Users/Lisa/Sites/my-project`。`$siteName` 是域的“主机”/“站点名称”部分（`my-project`）。`$uri` 是传入请求的 URI（`/foo/bar`）。

完成自定义 Valet 驱动程序后，请使用 `FrameworkValetDriver.php` 命名约定将其放置在 `~/.config/valet/Drivers` 目录中。例如，如果你正在为 WordPress 编写自定义 Valet 驱动程序，你的文件名应为 `WordPressValetDriver.php`。

下面我们来看一下自定义 Valet 驱动程序需要实现的各个方法的示例。

<a name="the-serves-method"></a>
#### `serves` 方法

如果你的驱动程序需要处理传入请求，`serves` 方法就应返回 `true`。否则，该方法应返回 `false`。因此，在此方法内，你应尝试确定给定的 `$sitePath` 是否包含你要服务的类型的项目。

例如，假设我们正在编写一个 `WordPressValetDriver`。我们的 `serves` 方法可能如下所示：

```php
/**
 * Determine if the driver serves the request.
 */
public function serves(string $sitePath, string $siteName, string $uri): bool
{
    return is_dir($sitePath.'/wp-admin');
}
```

<a name="the-isstaticfile-method"></a>
#### `isStaticFile` 方法

`isStaticFile` 应确定传入请求是否针对“静态”文件，例如图像或样式表。如果文件是静态的，该方法应返回磁盘上静态文件的完全限定路径。如果传入请求不是针对静态文件，该方法应返回 `false`：

```php
/**
 * Determine if the incoming request is for a static file.
 *
 * @return string|false
 */
public function isStaticFile(string $sitePath, string $siteName, string $uri)
{
    if (file_exists($staticFilePath = $sitePath.'/public/'.$uri)) {
        return $staticFilePath;
    }

    return false;
}
```

> [!WARNING]
> `isStaticFile` 方法仅在 `serves` 方法针对传入请求返回 `true` 且请求 URI 不为 `/` 时才会被调用。

<a name="the-frontcontrollerpath-method"></a>
#### `frontControllerPath` 方法

`frontControllerPath` 方法应返回你的应用程序“前端控制器”的完全限定路径，通常是一个“index.php”文件或等效文件：

```php
/**
 * Get the fully resolved path to the application's front controller.
 */
public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
{
    return $sitePath.'/public/index.php';
}
```

<a name="local-drivers"></a>
### 本地驱动程序

如果你想为单个应用程序定义自定义 Valet 驱动程序，请在应用程序根目录中创建 `LocalValetDriver.php` 文件。你的自定义驱动程序可以扩展基类 `ValetDriver`，或扩展现有的特定于应用程序的驱动程序，例如 `LaravelValetDriver`：

```php
use Valet\Drivers\LaravelValetDriver;

class LocalValetDriver extends LaravelValetDriver
{
    /**
     * Determine if the driver serves the request.
     */
    public function serves(string $sitePath, string $siteName, string $uri): bool
    {
        return true;
    }

    /**
     * Get the fully resolved path to the application's front controller.
     */
    public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
    {
        return $sitePath.'/public_html/index.php';
    }
}
```

<a name="other-valet-commands"></a>
## 其他 Valet 命令

<div class="overflow-auto">

| 命令 | 描述 |
| --- | --- |
| `valet list` | 显示所有 Valet 命令的列表。 |
| `valet diagnose` | 输出诊断信息以帮助调试 Valet。 |
| `valet directory-listing` | 确定目录列表行为。默认为“关闭”，这会为目录渲染 404 页面。 |
| `valet forget` | 从“停放的”目录中运行此命令以将其从停放的目录列表中移除。 |
| `valet log` | 查看由 Valet 的服务写入的日志列表。 |
| `valet paths` | 查看所有“停放的”路径。 |
| `valet restart` | 重启 Valet 守护进程。 |
| `valet start` | 启动 Valet 守护进程。 |
| `valet stop` | 停止 Valet 守护进程。 |
| `valet trust` | 为 Brew 和 Valet 添加 sudoers 文件，以允许运行 Valet 命令而无需提示输入密码。 |
| `valet uninstall` | 卸载 Valet：显示手动卸载的说明。传递 `--force` 选项以彻底删除 Valet 的所有资源。 |

</div>

<a name="valet-directories-and-files"></a>
## Valet 目录与文件

在排查 Valet 环境问题时，以下目录和文件信息可能会对你有所帮助：

#### `~/.config/valet`

包含 Valet 的所有配置。你可能希望保留此目录的备份。

#### `~/.config/valet/dnsmasq.d/`

此目录包含 DNSMasq 的配置。

#### `~/.config/valet/Drivers/`

此目录包含 Valet 的驱动程序。驱动程序决定特定框架 / CMS 的服务方式。

#### `~/.config/valet/Nginx/`

此目录包含 Valet 的所有 Nginx 站点配置。运行 `install` 和 `secure` 命令时会重新构建这些文件。

#### `~/.config/valet/Sites/`

此目录包含所有已[链接项目](#the-link-command)的符号链接。

#### `~/.config/valet/config.json`

此文件是 Valet 的主配置文件。

#### `~/.config/valet/valet.sock`

此文件是 Valet 的 Nginx 安装使用的 PHP-FPM 套接字。仅在 PHP 正常运行的情况下才会存在。

#### `~/.config/valet/Log/fpm-php.www.log`

此文件是 PHP 错误的用户日志。

#### `~/.config/valet/Log/nginx-error.log`

此文件是 Nginx 错误的用户日志。

#### `/usr/local/var/log/php-fpm.log`

此文件是 PHP-FPM 错误的系统日志。

#### `/usr/local/var/log/nginx`

此目录包含 Nginx 的访问和错误日志。

#### `/usr/local/etc/php/X.X/conf.d`

此目录包含用于各种 PHP 配置设置的 `*.ini` 文件。

#### `/usr/local/etc/php/X.X/php-fpm.d/valet-fpm.conf`

此文件是 PHP-FPM 池配置文件。

#### `~/.composer/vendor/laravel/valet/cli/stubs/secure.valet.conf`

此文件是用于为你的站点构建 SSL 证书的默认 Nginx 配置。

<a name="disk-access"></a>
### 磁盘访问

自 macOS 10.14 起，[默认情况下对某些文件和目录的访问受到限制](https://manuals.info.apple.com/MANUALS/1000/MA1902/en_US/apple-platform-security-guide.pdf)。这些限制包括桌面、文稿和下载目录。此外，网络卷和可移动卷的访问也受到限制。因此，Valet 建议你的站点文件夹位于这些受保护位置之外。

但是，如果你希望从其中一个位置服务站点，你需要为 Nginx 授予“完全磁盘访问权限”。否则，你可能会遇到服务器错误或 Nginx 的其他不可预测行为，尤其是在服务静态资源时。通常，macOS 会自动提示你授予 Nginx 对这些位置的完全访问权限。或者，你可以通过 `System Preferences` > `Security & Privacy` > `Privacy` 手动执行此操作并选择 `Full Disk Access`。接下来，在主窗口窗格中启用任何 `nginx` 条目。
