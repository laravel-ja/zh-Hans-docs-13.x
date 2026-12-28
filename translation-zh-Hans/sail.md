# Laravel Sail

- [介绍](#introduction)
- [安装与设置](#installation)
    - [重新构建 Sail 镜像](#rebuilding-sail-images)
    - [配置 Shell 别名](#configuring-a-shell-alias)
- [启动和停止 Sail](#starting-and-stopping-sail)
- [执行命令](#executing-sail-commands)
    - [执行 PHP 命令](#executing-php-commands)
    - [执行 Composer 命令](#executing-composer-commands)
    - [执行 Artisan 命令](#executing-artisan-commands)
    - [执行 Node / NPM 命令](#executing-node-npm-commands)
- [与数据库交互](#interacting-with-sail-databases)
    - [MySQL](#mysql)
    - [MongoDB](#mongodb)
    - [Redis](#redis)
    - [Valkey](#valkey)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
- [文件存储](#file-storage)
- [运行测试](#running-tests)
    - [Laravel Dusk](#laravel-dusk)
- [预览电子邮件](#previewing-emails)
- [容器 CLI](#sail-container-cli)
- [PHP 版本](#sail-php-versions)
    - [额外的 PHP 扩展](#sail-php-extensions)
- [Node 版本](#sail-node-versions)
- [共享您的站点](#sharing-your-site)
- [使用 Xdebug 进行调试](#debugging-with-xdebug)
    - [Xdebug CLI 用法](#xdebug-cli-usage)
    - [Xdebug 浏览器用法](#xdebug-browser-usage)
- [自定义](#sail-customization)

<a name="introduction"></a>
## 介绍

[Laravel Sail](https://github.com/laravel/sail) 是一个轻量级命令行接口，用于与 Laravel 默认的 Docker 开发环境进行交互。Sail 提供了一个很好的起点，让您无需事先具备 Docker 经验，就能使用 PHP、MySQL 和 Redis 构建 Laravel 应用程序。

从本质上讲，Sail 就是存储在项目根目录下的 `compose.yaml` 文件和 `sail` 脚本。`sail` 脚本提供了一个 CLI，其中包含便捷的方法，用于与 `compose.yaml` 文件定义的 Docker 容器进行交互。

Laravel Sail 支持 macOS、Linux 和 Windows（通过 [WSL2](https://docs.microsoft.com/en-us/windows/wsl/about)）。

<a name="installation"></a>
## 安装与设置

您可以使用 Composer 包管理器安装 Sail：

```shell
composer require laravel/sail --dev
```

安装 Sail 后，您可以运行 `sail:install` Artisan 命令。该命令会将 Sail 的 `compose.yaml` 文件发布到应用程序的根目录，并修改您的 `.env` 文件，加入连接 Docker 服务所需的环境变量：

```shell
php artisan sail:install
```

最后，您可以启动 Sail。要继续了解如何使用 Sail，请继续阅读本文档的其余部分：

```shell
./vendor/bin/sail up
```

> [!WARNING]
> 如果您在 Linux 上使用 Docker Desktop，应该通过执行以下命令来使用 `default` Docker 上下文：`docker context use default`。此外，如果您在容器内遇到文件权限错误，可能需要将 `SUPERVISOR_PHP_USER` 环境变量设置为 `root`。

<a name="adding-additional-services"></a>
#### 添加额外服务

如果您想向现有的 Sail 安装添加额外服务，可以运行 `sail:add` Artisan 命令：

```shell
php artisan sail:add
```

<a name="using-devcontainers"></a>
#### 使用 Devcontainers

如果您希望在 [Devcontainer](https://code.visualstudio.com/docs/remote/containers) 中开发，可以向 `sail:install` 命令提供 `--devcontainer` 选项。`--devcontainer` 选项会指示 `sail:install` 命令将默认的 `.devcontainer/devcontainer.json ` 文件发布到应用程序的根目录：

```shell
php artisan sail:install --devcontainer
```

<a name="rebuilding-sail-images"></a>
### 重新构建 Sail 镜像

有时您可能希望完全重新构建 Sail 镜像，以确保镜像中的所有软件包和软件都是最新的。您可以使用 `build` 命令来完成此操作：

```shell
docker compose down -v

sail build --no-cache

sail up
```

<a name="configuring-a-shell-alias"></a>
### 配置 Shell 别名

默认情况下，Sail 命令是通过所有新 Laravel 应用程序中都包含的 `vendor/bin/sail` 脚本来调用的：

```shell
./vendor/bin/sail up
```

不过，与其反复输入 `vendor/bin/sail` 来执行 Sail 命令，您可能希望配置一个 shell 别名，让您可以更轻松地执行 Sail 的命令：

```shell
alias sail='sh $([ -f sail ] && echo sail || echo vendor/bin/sail)'
```

为了确保它始终可用，您可以将其添加到主目录中的 shell 配置文件（例如 `~/.zshrc` 或 `~/.bashrc`）中，然后重新启动 shell。

配置好 shell 别名后，您只需输入 `sail` 即可执行 Sail 命令。本文档其余部分的示例将假设您已经配置了这个别名：

```shell
sail up
```

<a name="starting-and-stopping-sail"></a>
## 启动和停止 Sail

Laravel Sail 的 `compose.yaml` 文件定义了多种 Docker 容器，它们协同工作以帮助您构建 Laravel 应用程序。其中每个容器都是 `compose.yaml` 文件的 `services` 配置中的一个条目。`laravel.test` 容器是主要的应用程序容器，将用于为您的应用程序提供服务。

在启动 Sail 之前，您应确保本地计算机上没有运行其他 Web 服务器或数据库。要启动应用程序的 `compose.yaml` 文件中定义的所有 Docker 容器，您应执行 `up` 命令：

```shell
sail up
```

要让所有 Docker 容器在后台启动，可以以 "分离" 模式启动 Sail：

```shell
sail up -d
```

应用程序的容器启动后，您可以在 Web 浏览器中通过以下地址访问项目：http://localhost。

要停止所有容器，您只需按 Control + C 来停止容器的执行。或者，如果容器在后台运行，您可以使用 `stop` 命令：

```shell
sail stop
```

<a name="executing-sail-commands"></a>
## 执行命令

使用 Laravel Sail 时，您的应用程序在 Docker 容器内执行，与本地计算机相互隔离。不过，Sail 提供了一种便捷的方式，可针对您的应用程序运行各种命令，例如任意的 PHP 命令、Artisan 命令、Composer 命令以及 Node / NPM 命令。

**在阅读 Laravel 文档时，您经常会看到未提及 Sail 的 Composer、Artisan 和 Node / NPM 命令。** 这些示例假设这些工具已安装在您的本地计算机上。如果您使用 Sail 作为本地 Laravel 开发环境，则应该使用 Sail 来执行这些命令：

```shell
# Running Artisan commands locally...
php artisan queue:work

# Running Artisan commands within Laravel Sail...
sail artisan queue:work
```

<a name="executing-php-commands"></a>
### 执行 PHP 命令

PHP 命令可以使用 `php` 命令来执行。当然，这些命令将使用为您的应用程序配置的 PHP 版本执行。要详细了解 Laravel Sail 可用的 PHP 版本，请参阅 [PHP 版本文档](#sail-php-versions)：

```shell
sail php --version

sail php script.php
```

<a name="executing-composer-commands"></a>
### 执行 Composer 命令

Composer 命令可以使用 `composer` 命令来执行。Laravel Sail 的应用程序容器包含了 Composer 安装：

```shell
sail composer require laravel/sanctum
```

<a name="executing-artisan-commands"></a>
### 执行 Artisan 命令

Laravel Artisan 命令可以使用 `artisan` 命令来执行：

```shell
sail artisan queue:work
```

<a name="executing-node-npm-commands"></a>
### 执行 Node / NPM 命令

Node 命令可以使用 `node` 命令来执行，而 NPM 命令可以使用 `npm` 命令来执行：

```shell
sail node --version

sail npm run dev
```

如果您愿意，可以使用 Yarn 代替 NPM：

```shell
sail yarn
```

<a name="interacting-with-sail-databases"></a>
## 与数据库交互

<a name="mysql"></a>
### MySQL

您可能已经注意到，应用程序的 `compose.yaml` 文件包含一个 MySQL 容器的条目。该容器使用 [Docker 卷](https://docs.docker.com/storage/volumes/)，因此即使停止并重新启动容器，存储在数据库中的数据也会被持久化。

此外，MySQL 容器首次启动时，会为您创建两个数据库。第一个数据库使用 `DB_DATABASE` 环境变量的值命名，用于本地开发。第二个是名为 `testing` 的专用测试数据库，可确保您的测试不会干扰开发数据。

容器启动后，您可以通过将应用程序 `.env` 文件中的 `DB_HOST` 环境变量设置为 `mysql`，来连接到应用程序内的 MySQL 实例。

要从本地计算机连接到应用程序的 MySQL 数据库，您可以使用图形化数据库管理应用程序，例如 [TablePlus](https://tableplus.com)。默认情况下，MySQL 数据库可通过 `localhost` 的 3306 端口访问，访问凭据对应于 `DB_USERNAME` 和 `DB_PASSWORD` 环境变量的值。或者，您也可以使用 `root` 用户连接，该用户同样使用 `DB_PASSWORD` 环境变量的值作为密码。

<a name="mongodb"></a>
### MongoDB

如果您在安装 Sail 时选择安装 [MongoDB](https://www.mongodb.com/) 服务，则应用程序的 `compose.yaml` 文件会包含一个 [MongoDB Atlas Local](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-local-cloud/) 容器的条目，它提供带有 Atlas 功能（如[搜索索引](https://www.mongodb.com/docs/atlas/atlas-search/)）的 MongoDB 文档数据库。该容器使用 [Docker 卷](https://docs.docker.com/storage/volumes/)，因此即使停止并重新启动容器，存储在数据库中的数据也会被持久化。

容器启动后，您可以通过将应用程序 `.env` 文件中的 `MONGODB_URI` 环境变量设置为 `mongodb://mongodb:27017`，来连接到应用程序内的 MongoDB 实例。默认情况下禁用认证，但您可以在启动 `mongodb` 容器之前设置 `MONGODB_USERNAME` 和 `MONGODB_PASSWORD` 环境变量以启用认证。然后，将凭据添加到连接字符串中：

```ini
MONGODB_USERNAME=user
MONGODB_PASSWORD=laravel
MONGODB_URI=mongodb://${MONGODB_USERNAME}:${MONGODB_PASSWORD}@mongodb:27017
```

为了将 MongoDB 与您的应用程序无缝集成，您可以安装 [MongoDB 维护的官方软件包](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/)。

要从本地计算机连接到应用程序的 MongoDB 数据库，您可以使用图形界面，例如 [Compass](https://www.mongodb.com/products/tools/compass)。默认情况下，MongoDB 数据库可通过 `localhost` 的 `27017` 端口访问。

<a name="redis"></a>
### Redis

应用程序的 `compose.yaml` 文件还包含一个 [Redis](https://redis.io) 容器的条目。该容器使用 [Docker 卷](https://docs.docker.com/storage/volumes/)，因此即使停止并重新启动容器，存储在 Redis 实例中的数据也会被持久化。容器启动后，您可以通过将应用程序 `.env` 文件中的 `REDIS_HOST` 环境变量设置为 `redis`，来连接到应用程序内的 Redis 实例。

要从本地计算机连接到应用程序的 Redis 数据库，您可以使用图形化数据库管理应用程序，例如 [TablePlus](https://tableplus.com)。默认情况下，Redis 数据库可通过 `localhost` 的 6379 端口访问。

<a name="valkey"></a>
### Valkey

如果您在安装 Sail 时选择安装 Valkey 服务，应用程序的 `compose.yaml` 文件将包含一个 [Valkey](https://valkey.io/) 的条目。该容器使用 [Docker 卷](https://docs.docker.com/storage/volumes/)，因此即使停止并重新启动容器，存储在 Valkey 实例中的数据也会被持久化。您可以通过将应用程序 `.env` 文件中的 `REDIS_HOST` 环境变量设置为 `valkey`，来在应用程序中连接到此容器。

要从本地计算机连接到应用程序的 Valkey 数据库，您可以使用图形化数据库管理应用程序，例如 [TablePlus](https://tableplus.com)。默认情况下，Valkey 数据库可通过 `localhost` 的 6379 端口访问。

<a name="meilisearch"></a>
### Meilisearch

如果您在安装 Sail 时选择安装 [Meilisearch](https://www.meilisearch.com) 服务，应用程序的 `compose.yaml` 文件将包含这个强大搜索引擎的条目，它与 [Laravel Scout](/docs/{{version}}/scout) 集成。容器启动后，您可以通过将 `MEILISEARCH_HOST` 环境变量设置为 `http://meilisearch:7700`，来连接到应用程序内的 Meilisearch 实例。

在本地计算机上，您可以在 Web 浏览器中导航到 `http://localhost:7700`，访问 Meilisearch 的基于 Web 的管理面板。

<a name="typesense"></a>
### Typesense

如果您在安装 Sail 时选择安装 [Typesense](https://typesense.org) 服务，应用程序的 `compose.yaml` 文件将包含这个极速开源搜索引擎的条目，它与 [Laravel Scout](/docs/{{version}}/scout#typesense) 原生集成。容器启动后，您可以通过设置以下环境变量来连接到应用程序内的 Typesense 实例：

```ini
TYPESENSE_HOST=typesense
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

在本地计算机上，您可以通过 `http://localhost:8108` 访问 Typesense 的 API。

<a name="file-storage"></a>
## 文件存储

如果您计划在生产环境中运行应用程序时使用 Amazon S3 存储文件，您可能希望在安装 Sail 时安装 [RustFS](https://rustfs.com) 服务。RustFS 提供与 S3 兼容的 API，您可以使用 Laravel 的 `s3` 文件存储驱动程序在本地进行开发，而无需在生产 S3 环境中创建 "test" 存储桶。如果您在安装 Sail 时选择安装 RustFS，应用程序的 `compose.yaml` 文件中将添加一个 RustFS 配置部分。

默认情况下，应用程序的 `filesystems` 配置文件已经包含针对 `s3` 磁盘的磁盘配置。除了使用该磁盘与 Amazon S3 交互外，您还可以通过简单地修改控制其配置的相关环境变量，将其用于与任何 S3 兼容的文件存储服务（例如 RustFS）交互。例如，使用 RustFS 时，您的文件系统环境变量配置应定义如下：

```ini
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=sail
AWS_SECRET_ACCESS_KEY=password
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=local
AWS_ENDPOINT=http://rustfs:9000
AWS_USE_PATH_STYLE_ENDPOINT=true
```

<a name="running-tests"></a>
## 运行测试

Laravel 开箱即用地提供了出色的测试支持，您可以使用 Sail 的 `test` 命令来运行应用程序的[功能测试和单元测试](/docs/{{version}}/testing)。Pest / PHPUnit 接受的任何 CLI 选项也可以传递给 `test` 命令：

```shell
sail test

sail test --group orders
```

Sail 的 `test` 命令等同于运行 `test` Artisan 命令：

```shell
sail artisan test
```

默认情况下，Sail 会创建一个专用的 `testing` 数据库，以确保测试不会干扰数据库的当前状态。在默认的 Laravel 安装中，Sail 还会配置您的 `phpunit.xml` 文件，使其在执行测试时使用该数据库：

```xml
<env name="DB_DATABASE" value="testing"/>
```

<a name="laravel-dusk"></a>
### Laravel Dusk

[Laravel Dusk](/docs/{{version}}/dusk) 提供了富有表现力且易于使用的浏览器自动化与测试 API。借助 Sail，您无需在本地计算机上安装 Selenium 或其他工具即可运行这些测试。要开始使用，请在应用程序的 `compose.yaml` 文件中取消注释 Selenium 服务：

```yaml
selenium:
    image: 'selenium/standalone-chrome'
    extra_hosts:
      - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

接下来，确保应用程序 `compose.yaml` 文件中的 `laravel.test` 服务包含针对 `selenium` 的 `depends_on` 条目：

```yaml
depends_on:
    - mysql
    - redis
    - selenium
```

最后，您可以启动 Sail 并运行 `dusk` 命令来执行 Dusk 测试套件：

```shell
sail dusk
```

<a name="selenium-on-apple-silicon"></a>
#### Apple Silicon 上的 Selenium

如果本地计算机配备 Apple Silicon 芯片，您的 `selenium` 服务必须使用 `selenium/standalone-chromium` 镜像：

```yaml
selenium:
    image: 'selenium/standalone-chromium'
    extra_hosts:
        - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

<a name="previewing-emails"></a>
## 预览电子邮件

Laravel Sail 默认的 `compose.yaml` 文件包含 [Mailpit](https://github.com/axllent/mailpit) 的服务条目。Mailpit 会拦截应用程序在本地开发期间发送的电子邮件，并提供一个便捷的 Web 界面，让您可以在浏览器中预览邮件内容。使用 Sail 时，Mailpit 的默认主机是 `mailpit`，可通过 1025 端口访问：

```ini
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_ENCRYPTION=null
```

当 Sail 运行时，您可以通过以下地址访问 Mailpit Web 界面：http://localhost:8025

如果您在安装 Sail 时选择安装 [Mailtrap Local](https://github.com/mailtrap/mailtrap-local) 服务，或者稍后使用 `sail:add` Artisan 命令添加了该服务，那么应用程序的 `compose.yaml` 文件将改为包含这个邮件捕获器的条目。Mailtrap Local 的默认主机是 `mailtrap-local`，可通过 3535 端口访问：

```ini
MAIL_HOST=mailtrap-local
MAIL_PORT=3535
```

当 Sail 运行时，您可以通过以下地址访问 Mailtrap Local Web 界面：http://localhost:3550

<a name="sail-container-cli"></a>
## 容器 CLI

有时您可能希望在应用程序的容器内启动一个 Bash 会话。您可以使用 `shell` 命令连接到应用程序的容器，从而检查其文件和已安装的服务，并在容器内执行任意 shell 命令：

```shell
sail shell

sail root-shell
```

要启动新的 [Laravel Tinker](https://github.com/laravel/tinker) 会话，可以执行 `tinker` 命令：

```shell
sail tinker
```

<a name="sail-php-versions"></a>
## PHP 版本

Sail 目前支持通过 PHP 8.5、8.4、8.3、8.2、8.1 或 PHP 8.0 为应用程序提供服务。Sail 当前使用的默认 PHP 版本是 PHP 8.5。要更改用于为应用程序提供服务的 PHP 版本，您应该更新应用程序 `compose.yaml` 文件中 `laravel.test` 容器的 `build` 定义：

```yaml
# PHP 8.5
context: ./vendor/laravel/sail/runtimes/8.5

# PHP 8.4
context: ./vendor/laravel/sail/runtimes/8.4

# PHP 8.3
context: ./vendor/laravel/sail/runtimes/8.3

# PHP 8.2
context: ./vendor/laravel/sail/runtimes/8.2

# PHP 8.1
context: ./vendor/laravel/sail/runtimes/8.1

# PHP 8.0
context: ./vendor/laravel/sail/runtimes/8.0
```

此外，您可能希望更新 `image` 名称，以反映应用程序所使用的 PHP 版本。该选项同样在应用程序的 `compose.yaml` 文件中定义：

```yaml
image: sail-8.2/app
```

更新应用程序的 `compose.yaml` 文件后，您应重新构建容器镜像：

```shell
sail build --no-cache

sail up
```

<a name="sail-php-extensions"></a>
### 额外的 PHP 扩展

Sail 的运行时镜像包含一组常见的 PHP 扩展。如果您的应用程序需要额外的扩展，可以在构建镜像时，通过向应用程序 `compose.yaml` 文件中的 `laravel.test` 服务添加以空格分隔的 `PHP_EXTENSIONS` 构建参数来安装这些扩展：

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        PHP_EXTENSIONS: 'gmp imagick'
```

更新应用程序的 `compose.yaml` 文件后，您应重新构建容器镜像。

<a name="sail-node-versions"></a>
## Node 版本

Sail 默认安装 Node 24。要更改构建镜像时安装的 Node 版本，您可以更新应用程序 `compose.yaml` 文件中 `laravel.test` 服务的 `build.args` 定义：

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        NODE_VERSION: '18'
```

更新应用程序的 `compose.yaml` 文件后，您应重新构建容器镜像：

```shell
sail build --no-cache

sail up
```

<a name="sharing-your-site"></a>
## 共享您的站点

有时您可能需要公开共享您的站点，以便向同事预览您的站点，或测试与应用程序的 Webhook 集成。要共享您的站点，可以使用 `share` 命令。执行该命令后，您将获得一个随机的 `laravel-sail.site` URL，可用于访问您的应用程序：

```shell
sail share
```

通过 `share` 命令共享站点时，您应该在应用程序的 `bootstrap/app.php` 文件中使用 `trustProxies` 中间件方法配置应用程序的可信代理。否则，诸如 `url` 和 `route` 之类的 URL 生成辅助函数将无法确定 URL 生成期间应使用的正确 HTTP 主机：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

如果您想为共享的站点选择子域名，可以在执行 `share` 命令时提供 `subdomain` 选项：

```shell
sail share --subdomain=my-sail-site
```

> [!NOTE]
> `share` 命令由 [Expose](https://github.com/beyondcode/expose) 提供支持，它是 [BeyondCode](https://beyondco.de) 提供的开源隧道服务。

<a name="debugging-with-xdebug"></a>
## 使用 Xdebug 进行调试

Laravel Sail 的 Docker 配置包含对 [Xdebug](https://xdebug.org/) 的支持，它是一个流行且强大的 PHP 调试器。要启用 Xdebug，请确保您已[发布 Sail 配置](#sail-customization)。然后，将以下变量添加到应用程序的 `.env` 文件中以配置 Xdebug：

```ini
SAIL_XDEBUG_MODE=develop,debug,coverage
```

接下来，确保您发布的 `php.ini` 文件包含以下配置，以便 Xdebug 以指定的模式激活：

```ini
[xdebug]
xdebug.mode=${XDEBUG_MODE}
```

修改 `php.ini` 文件后，请记住重新构建 Docker 镜像，以便对 `php.ini` 文件的更改生效：

```shell
sail build --no-cache
```

#### Linux 主机 IP 配置

在内部，`XDEBUG_CONFIG` 环境变量被定义为 `client_host=host.docker.internal`，以便针对 Mac 和 Windows（WSL2）正确配置 Xdebug。如果您的本地计算机运行 Linux 且使用 Docker 20.10+，则 `host.docker.internal` 可用，无需手动配置。

对于早于 20.10 的 Docker 版本，Linux 不支持 `host.docker.internal`，您需要手动定义主机 IP。要做到这一点，请通过在 `compose.yaml` 文件中定义自定义网络，为容器配置静态 IP：

```yaml
networks:
  custom_network:
    ipam:
      config:
        - subnet: 172.20.0.0/16

services:
  laravel.test:
    networks:
      custom_network:
        ipv4_address: 172.20.0.2
```

设置静态 IP 后，请在应用程序的 .env 文件中定义 SAIL_XDEBUG_CONFIG 变量：

```ini
SAIL_XDEBUG_CONFIG="client_host=172.20.0.2"
```

<a name="xdebug-cli-usage"></a>
### Xdebug CLI 用法

可以使用 `sail debug` 命令在运行 Artisan 命令时启动调试会话：

```shell
# Run an Artisan command without Xdebug...
sail artisan migrate

# Run an Artisan command with Xdebug...
sail debug migrate
```

<a name="xdebug-browser-usage"></a>
### Xdebug 浏览器用法

要在通过 Web 浏览器与应用程序交互的同时调试应用程序，请按照 [Xdebug 提供的说明](https://xdebug.org/docs/step_debug#web-application)从 Web 浏览器启动 Xdebug 会话。

如果您使用 PhpStorm，请查阅 JetBrains 关于[零配置调试](https://www.jetbrains.com/help/phpstorm/zero-configuration-debugging.html)的文档。

> [!WARNING]
> Laravel Sail 依赖 `artisan serve` 来为您的应用程序提供服务。从 Laravel 8.53.0 版本开始，`artisan serve` 命令才接受 `XDEBUG_CONFIG` 和 `XDEBUG_MODE` 变量。较旧的 Laravel 版本（8.52.0 及以下）不支持这些变量，也不会接受调试连接。

<a name="sail-customization"></a>
## 自定义

由于 Sail 本质上就是 Docker，您可以自由地自定义它几乎所有的内容。要发布 Sail 自有的 Dockerfile，可以执行 `sail:publish` 命令：

```shell
sail artisan sail:publish
```

运行此命令后，Laravel Sail 使用的 Dockerfile 和其他配置文件将被放置到应用程序根目录下的 `docker` 目录中。自定义 Sail 安装后，您可能希望更改应用程序 `compose.yaml` 文件中应用程序容器的镜像名称。完成更改后，使用 `build` 命令重新构建应用程序的容器。如果您使用 Sail 在单台机器上开发多个 Laravel 应用程序，为应用程序镜像分配唯一名称尤为重要：

```shell
sail build --no-cache
```
