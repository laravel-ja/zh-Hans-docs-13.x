# Laravel Homestead

- [简介](#introduction)
- [安装与设置](#installation-and-setup)
    - [初始步骤](#first-steps)
    - [配置 Homestead](#configuring-homestead)
    - [配置 Nginx 站点](#configuring-nginx-sites)
    - [配置服务](#configuring-services)
    - [启动 Vagrant Box](#launching-the-vagrant-box)
    - [按项目安装](#per-project-installation)
    - [安装可选功能](#installing-optional-features)
    - [别名](#aliases)
- [更新 Homestead](#updating-homestead)
- [日常使用](#daily-usage)
    - [通过 SSH 连接](#connecting-via-ssh)
    - [添加额外站点](#adding-additional-sites)
    - [环境变量](#environment-variables)
    - [端口](#ports)
    - [PHP 版本](#php-versions)
    - [连接数据库](#connecting-to-databases)
    - [数据库备份](#database-backups)
    - [配置 Cron 计划任务](#configuring-cron-schedules)
    - [配置 Mailpit](#configuring-mailpit)
    - [配置 Minio](#configuring-minio)
    - [Laravel Dusk](#laravel-dusk)
    - [共享您的环境](#sharing-your-environment)
- [调试与性能分析](#debugging-and-profiling)
    - [使用 Xdebug 调试 Web 请求](#debugging-web-requests)
    - [调试 CLI 应用程序](#debugging-cli-applications)
    - [使用 Blackfire 分析应用程序](#profiling-applications-with-blackfire)
- [网络接口](#network-interfaces)
- [扩展 Homestead](#extending-homestead)
- [特定提供者的设置](#provider-specific-settings)
    - [VirtualBox](#provider-specific-virtualbox)

<a name="introduction"></a>
## 简介

> [!WARNING]
> Laravel Homestead 是一个遗留软件包，已不再积极维护。您可以使用 [Laravel Sail](/docs/{{version}}/sail) 作为现代替代方案。

Laravel 致力于让整个 PHP 开发体验都令人愉悦，包括您的本地开发环境。[Laravel Homestead](https://github.com/laravel/homestead) 是一个官方的、预先打包的 Vagrant box，它为您提供出色的开发环境，而无需在本地机器上安装 PHP、Web 服务器或任何其他服务器软件。

[Vagrant](https://www.vagrantup.com) 提供了一种简单、优雅的方式来管理和配置虚拟机。Vagrant box 完全是一次性的。如果出现问题，您可以在几分钟内销毁并重新创建 box！

Homestead 可在任何 Windows、macOS 或 Linux 系统上运行，并包含 Nginx、PHP、MySQL、PostgreSQL、Redis、Memcached、Node 以及您开发出色 Laravel 应用程序所需的所有其他软件。

> [!WARNING]
> 如果您使用的是 Windows，可能需要启用硬件虚拟化（VT-x）。通常可以通过 BIOS 启用。如果您在 UEFI 系统上使用 Hyper-V，可能还需要禁用 Hyper-V 才能访问 VT-x。

<a name="included-software"></a>
### 包含的软件

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Ubuntu 22.04
- Git
- PHP 8.3
- PHP 8.2
- PHP 8.1
- PHP 8.0
- PHP 7.4
- PHP 7.3
- PHP 7.2
- PHP 7.1
- PHP 7.0
- PHP 5.6
- Nginx
- MySQL 8.0
- lmm
- Sqlite3
- PostgreSQL 15
- Composer
- Docker
- Node（含 Yarn、Bower、Grunt 和 Gulp）
- Redis
- Memcached
- Beanstalkd
- Mailpit
- avahi
- ngrok
- Xdebug
- XHProf / Tideways / XHGui
- wp-cli

</div>

<a name="optional-software"></a>
### 可选软件

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Apache
- Blackfire
- Cassandra
- Chronograf
- CouchDB
- Crystal & Lucky Framework
- Elasticsearch
- EventStoreDB
- Flyway
- Gearman
- Go
- Grafana
- InfluxDB
- Logstash
- MariaDB
- Meilisearch
- MinIO
- MongoDB
- Neo4j
- Oh My Zsh
- Open Resty
- PM2
- Python
- R
- RabbitMQ
- Rust
- RVM（Ruby 版本管理器）
- Solr
- TimescaleDB
- Trader <small>(PHP 扩展)</small>
- Webdriver 和 Laravel Dusk 实用工具

</div>

<a name="installation-and-setup"></a>
## 安装与设置

<a name="first-steps"></a>
### 初始步骤

在启动 Homestead 环境之前，您必须安装 [Vagrant](https://developer.hashicorp.com/vagrant/downloads) 以及以下受支持提供者之一：

- [VirtualBox 6.1.x](https://www.virtualbox.org/wiki/Download_Old_Builds_6_1)
- [Parallels](https://www.parallels.com/products/desktop/)

所有这些软件包都为所有主流操作系统提供了易于使用的图形安装程序。

要使用 Parallels 提供者，您需要安装 [Parallels Vagrant 插件](https://github.com/Parallels/vagrant-parallels)。它是免费的。

<a name="installing-homestead"></a>
#### 安装 Homestead

您可以通过将 Homestead 仓库克隆到宿主机上来安装 Homestead。建议将仓库克隆到您主目录中的 `Homestead` 文件夹，因为 Homestead 虚拟机会作为您所有 Laravel 应用程序的宿主机。在整个文档中，我们会把这个目录称为您的“Homestead 目录”：

```shell
git clone https://github.com/laravel/homestead.git ~/Homestead
```

克隆 Laravel Homestead 仓库后，您应该检出 `release` 分支。该分支始终包含 Homestead 的最新稳定版本：

```shell
cd ~/Homestead

git checkout release
```

接下来，在 Homestead 目录中执行 `bash init.sh` 命令来创建 `Homestead.yaml` 配置文件。您将在 `Homestead.yaml` 文件中配置 Homestead 安装的所有设置。该文件会被放置在 Homestead 目录中：

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

<a name="configuring-homestead"></a>
### 配置 Homestead

<a name="setting-your-provider"></a>
#### 设置您的提供者

`Homestead.yaml` 文件中的 `provider` 键表示应使用哪个 Vagrant 提供者：`virtualbox` 或 `parallels`：

    provider: virtualbox

> [!WARNING]
> 如果您使用的是 Apple Silicon，则必须使用 Parallels 提供者。

<a name="configuring-shared-folders"></a>
#### 配置共享文件夹

`Homestead.yaml` 文件的 `folders` 属性列出了您希望与 Homestead 环境共享的所有文件夹。当这些文件夹中的文件发生变化时，它们会在您的本地机器和 Homestead 虚拟环境之间保持同步。您可以根据需要配置任意数量的共享文件夹：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
```

> [!WARNING]
> Windows 用户不应使用 `~/` 路径语法，而应使用项目的完整路径，例如 `C:\Users\user\Code\project1`。

您应该始终将各个应用程序映射到各自的文件夹映射，而不是映射包含所有应用程序的单个大目录。当您映射一个文件夹时，虚拟机必须跟踪该文件夹中*每个*文件的所有磁盘 IO。如果文件夹中包含大量文件，您可能会遇到性能下降：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
    - map: ~/code/project2
      to: /home/vagrant/project2
```

> [!WARNING]
> 在使用 Homestead 时，绝不应挂载 `.`（当前目录）。这会导致 Vagrant 不将当前文件夹映射到 `/vagrant`，并会破坏可选功能，同时在配置期间产生意外结果。

要启用 [NFS](https://developer.hashicorp.com/vagrant/docs/synced-folders/nfs)，您可以在文件夹映射中添加 `type` 选项：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "nfs"
```

> [!WARNING]
> 在 Windows 上使用 NFS 时，您应考虑安装 [vagrant-winnfsd](https://github.com/winnfsd/vagrant-winnfsd) 插件。该插件将为 Homestead 虚拟机中的文件和目录维护正确的用户/组权限。

您还可以通过将它们列在 `options` 键下来传递 Vagrant 的 [同步文件夹](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage) 所支持的任何选项：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "rsync"
      options:
          rsync__args: ["--verbose", "--archive", "--delete", "-zz"]
          rsync__exclude: ["node_modules"]
```

<a name="configuring-nginx-sites"></a>
### 配置 Nginx 站点

不熟悉 Nginx？没问题。`Homestead.yaml` 文件的 `sites` 属性让您可以轻松地将“域名”映射到 Homestead 环境中的文件夹。`Homestead.yaml` 文件中包含了一个示例站点配置。同样，您可以根据需要向 Homestead 环境添加任意数量的站点。Homestead 可以作为您正在处理的每个 Laravel 应用程序的便捷虚拟化环境：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
```

如果在配置 Homestead 虚拟机后更改了 `sites` 属性，您应该在终端中执行 `vagrant reload --provision` 命令，以更新虚拟机上的 Nginx 配置。

> [!WARNING]
> Homestead 脚本被设计为尽可能幂等。但是，如果您在配置过程中遇到问题，应该通过执行 `vagrant destroy && vagrant up` 命令来销毁并重建机器。

<a name="hostname-resolution"></a>
#### 主机名解析

Homestead 使用 `mDNS` 发布主机名，以实现自动主机解析。如果在 `Homestead.yaml` 文件中设置 `hostname: homestead`，则主机将可通过 `homestead.local` 访问。macOS、iOS 和 Linux 桌面发行版默认包含 `mDNS` 支持。如果您使用的是 Windows，则必须安装 [Bonjour Print Services for Windows](https://support.apple.com/kb/DL999?viewlocale=en_US&locale=en_US)。

使用自动主机名最适合 Homestead 的[按项目安装](#per-project-installation)。如果您在单个 Homestead 实例上托管多个站点，可以将网站的“域名”添加到本机的 `hosts` 文件中。`hosts` 文件会将您 Homestead 站点的请求重定向到 Homestead 虚拟机。在 macOS 和 Linux 上，该文件位于 `/etc/hosts`。在 Windows 上，它位于 `C:\Windows\System32\drivers\etc\hosts`。您添加到此文件中的行将如下所示：

```text
192.168.56.56  homestead.test
```

确保列出的 IP 地址与您 `Homestead.yaml` 文件中设置的一致。将域名添加到 `hosts` 文件并启动 Vagrant box 后，您就可以通过 Web 浏览器访问该站点：

```shell
http://homestead.test
```

<a name="configuring-services"></a>
### 配置服务

Homestead 默认启动若干服务；不过，您可以自定义在配置期间启用或禁用哪些服务。例如，您可以通过修改 `Homestead.yaml` 文件中的 `services` 选项来启用 PostgreSQL 并禁用 MySQL：

```yaml
services:
    - enabled:
        - "postgresql"
    - disabled:
        - "mysql"
```

指定的服务将根据它们在 `enabled` 和 `disabled` 指令中的顺序启动或停止。

<a name="launching-the-vagrant-box"></a>
### 启动 Vagrant Box

将 `Homestead.yaml` 编辑到您满意的程度后，从 Homestead 目录运行 `vagrant up` 命令。Vagrant 将启动虚拟机，并自动配置您的共享文件夹和 Nginx 站点。

要销毁机器，您可以使用 `vagrant destroy` 命令。

<a name="per-project-installation"></a>
### 按项目安装

您不必全局安装 Homestead 并在所有项目之间共享同一个 Homestead 虚拟机，而是可以为每个您管理的项目配置一个 Homestead 实例。如果您希望将 `Vagrantfile` 随项目一起发布，按项目安装 Homestead 可能会很有益，这样其他参与该项目的人可以在克隆项目仓库后立即运行 `vagrant up`。

您可以使用 Composer 包管理器将 Homestead 安装到您的项目中：

```shell
composer require laravel/homestead --dev
```

Homestead 安装完成后，调用 Homestead 的 `make` 命令为您的项目生成 `Vagrantfile` 和 `Homestead.yaml` 文件。这些文件将被放置在项目的根目录中。`make` 命令会自动配置 `Homestead.yaml` 文件中的 `sites` 和 `folders` 指令：

```shell
# macOS / Linux...
php vendor/bin/homestead make

# Windows...
vendor\\bin\\homestead make
```

接下来，在终端中运行 `vagrant up` 命令，并在浏览器中通过 `http://homestead.test` 访问您的项目。请记住，如果您没有使用自动[主机名解析](#hostname-resolution)，您仍然需要为 `homestead.test` 或您选择的域名添加 `/etc/hosts` 文件条目。

<a name="installing-optional-features"></a>
### 安装可选功能

可选软件通过 `Homestead.yaml` 文件中的 `features` 选项进行安装。大多数功能可以使用布尔值启用或禁用，而某些功能允许多个配置选项：

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
    - cassandra: true
    - chronograf: true
    - couchdb: true
    - crystal: true
    - dragonflydb: true
    - elasticsearch:
        version: 7.9.0
    - eventstore: true
        version: 21.2.0
    - flyway: true
    - gearman: true
    - golang: true
    - grafana: true
    - influxdb: true
    - logstash: true
    - mariadb: true
    - meilisearch: true
    - minio: true
    - mongodb: true
    - neo4j: true
    - ohmyzsh: true
    - openresty: true
    - pm2: true
    - python: true
    - r-base: true
    - rabbitmq: true
    - rustc: true
    - rvm: true
    - solr: true
    - timescaledb: true
    - trader: true
    - webdriver: true
```

<a name="elasticsearch"></a>
#### Elasticsearch

您可以指定受支持的 Elasticsearch 版本，它必须是精确的版本号（major.minor.patch）。默认安装会创建一个名为 'homestead' 的集群。绝不应为 Elasticsearch 分配超过操作系统内存一半的内存，因此请确保您的 Homestead 虚拟机至少拥有 Elasticsearch 分配内存量的两倍。

> [!NOTE]
> 请查看 [Elasticsearch 文档](https://www.elastic.co/guide/en/elasticsearch/reference/current) 以了解如何自定义配置。

<a name="mariadb"></a>
#### MariaDB

启用 MariaDB 将移除 MySQL 并安装 MariaDB。您的应用程序应使用 `mariadb` 数据库驱动，而不是 `mysql`：两者都能连接，但只有 `mariadb` 驱动会发出 MariaDB 特有的 SQL，例如向量距离查询。

<a name="mongodb"></a>
#### MongoDB

默认的 MongoDB 安装会将数据库用户名设置为 `homestead`，相应密码设置为 `secret`。

<a name="neo4j"></a>
#### Neo4j

默认的 Neo4j 安装会将数据库用户名设置为 `homestead`，相应密码设置为 `secret`。要访问 Neo4j 浏览器，请通过 Web 浏览器访问 `http://homestead.test:7474`。端口 `7687`（Bolt）、`7474`（HTTP）和 `7473`（HTTPS）已准备好为来自 Neo4j 客户端的请求提供服务。

<a name="aliases"></a>
### 别名

您可以通过修改 Homestead 目录中的 `aliases` 文件，向 Homestead 虚拟机添加 Bash 别名：

```shell
alias c='clear'
alias ..='cd ..'
```

更新 `aliases` 文件后，您应该使用 `vagrant reload --provision` 命令重新配置 Homestead 虚拟机。这将确保新别名在机器上可用。

<a name="updating-homestead"></a>
## 更新 Homestead

在开始更新 Homestead 之前，您应确保已通过在 Homestead 目录中运行以下命令来移除当前的虚拟机：

```shell
vagrant destroy
```

接下来，您需要更新 Homestead 源代码。如果您克隆了仓库，可以在最初克隆仓库的位置执行以下命令：

```shell
git fetch

git pull origin release
```

这些命令会从 GitHub 仓库拉取最新的 Homestead 代码，获取最新的标签，然后检出最新的带标签发布版本。您可以在 Homestead 的 [GitHub 发布页面](https://github.com/laravel/homestead/releases) 上找到最新的稳定版本。

如果您是通过项目的 `composer.json` 文件安装 Homestead 的，应确保您的 `composer.json` 文件包含 `"laravel/homestead": "^12"` 并更新依赖：

```shell
composer update
```

接下来，您应使用 `vagrant box update` 命令更新 Vagrant box：

```shell
vagrant box update
```

更新 Vagrant box 后，您应该从 Homestead 目录运行 `bash init.sh` 命令，以更新 Homestead 的附加配置文件。系统会询问您是否希望覆盖现有的 `Homestead.yaml`、`after.sh` 和 `aliases` 文件：

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

最后，您需要重新生成 Homestead 虚拟机以使用最新的 Vagrant 安装：

```shell
vagrant up
```

<a name="daily-usage"></a>
## 日常使用

<a name="connecting-via-ssh"></a>
### 通过 SSH 连接

您可以通过在 Homestead 目录中执行 `vagrant ssh` 终端命令来 SSH 进入虚拟机。

<a name="adding-additional-sites"></a>
### 添加额外站点

一旦您的 Homestead 环境完成配置并正在运行，您可能想为其他 Laravel 项目添加额外的 Nginx 站点。您可以在单个 Homestead 环境中运行任意数量的 Laravel 项目。要添加额外站点，请将该站点添加到您的 `Homestead.yaml` 文件中。

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
    - map: another.test
      to: /home/vagrant/project2/public
```

> [!WARNING]
> 在添加站点之前，您应确保已为项目目录配置了[文件夹映射](#configuring-shared-folders)。

如果 Vagrant 没有自动管理您的 "hosts" 文件，您可能还需要将新站点添加到该文件中。在 macOS 和 Linux 上，该文件位于 `/etc/hosts`。在 Windows 上，它位于 `C:\Windows\System32\drivers\etc\hosts`：

```text
192.168.56.56  homestead.test
192.168.56.56  another.test
```

添加站点后，请从 Homestead 目录执行 `vagrant reload --provision` 终端命令。

<a name="site-types"></a>
#### 站点类型

Homestead 支持多种站点“类型”，使您可以轻松运行非基于 Laravel 的项目。例如，我们可以使用 `statamic` 站点类型轻松地将 Statamic 应用程序添加到 Homestead：

```yaml
sites:
    - map: statamic.test
      to: /home/vagrant/my-symfony-project/web
      type: "statamic"
```

可用的站点类型有：`apache`、`apache-proxy`、`apigility`、`expressive`、`laravel`（默认）、`proxy`（用于 nginx）、`silverstripe`、`statamic`、`symfony2`、`symfony4` 和 `zf`。

<a name="site-parameters"></a>
#### 站点参数

您可以通过 `params` 站点指令向站点添加额外的 Nginx `fastcgi_param` 值：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      params:
          - key: FOO
            value: BAR
```

<a name="environment-variables"></a>
### 环境变量

您可以通过将全局环境变量添加到 `Homestead.yaml` 文件来定义它们：

```yaml
variables:
    - key: APP_ENV
      value: local
    - key: FOO
      value: bar
```

更新 `Homestead.yaml` 文件后，请确保通过执行 `vagrant reload --provision` 命令重新配置机器。这将更新所有已安装 PHP 版本的 PHP-FPM 配置，并更新 `vagrant` 用户的环境。

<a name="ports"></a>
### 端口

默认情况下，以下端口被转发到您的 Homestead 环境：

<div class="content-list" markdown="1">

- **HTTP:** 8000 &rarr; 转发到 80
- **HTTPS:** 44300 &rarr; 转发到 443

</div>

<a name="forwarding-additional-ports"></a>
#### 转发额外端口

如有需要，您可以通过在 `Homestead.yaml` 文件中定义 `ports` 配置条目来向 Vagrant box 转发额外端口。更新 `Homestead.yaml` 文件后，请确保通过执行 `vagrant reload --provision` 命令重新配置机器：

```yaml
ports:
    - send: 50000
      to: 5000
    - send: 7777
      to: 777
      protocol: udp
```

以下是您可能希望从宿主机映射到 Vagrant box 的其他 Homestead 服务端口列表：

<div class="content-list" markdown="1">

- **SSH:** 2222 &rarr; 到 22
- **ngrok UI:** 4040 &rarr; 到 4040
- **MySQL:** 33060 &rarr; 到 3306
- **PostgreSQL:** 54320 &rarr; 到 5432
- **MongoDB:** 27017 &rarr; 到 27017
- **Mailpit:** 8025 &rarr; 到 8025
- **Minio:** 9600 &rarr; 到 9600

</div>

<a name="php-versions"></a>
### PHP 版本

Homestead 支持在同一台虚拟机上运行多个 PHP 版本。您可以在 `Homestead.yaml` 文件中为给定站点指定要使用的 PHP 版本。可用的 PHP 版本有："5.6"、"7.0"、"7.1"、"7.2"、"7.3"、"7.4"、"8.0"、"8.1"、"8.2" 和 "8.3"（默认）：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      php: "7.1"
```

[在您的 Homestead 虚拟机内](#connecting-via-ssh)，您可以通过 CLI 使用任何受支持的 PHP 版本：

```shell
php5.6 artisan list
php7.0 artisan list
php7.1 artisan list
php7.2 artisan list
php7.3 artisan list
php7.4 artisan list
php8.0 artisan list
php8.1 artisan list
php8.2 artisan list
php8.3 artisan list
```

您可以通过在 Homestead 虚拟机内发出以下命令来更改 CLI 使用的默认 PHP 版本：

```shell
php56
php70
php71
php72
php73
php74
php80
php81
php82
php83
```

<a name="connecting-to-databases"></a>
### 连接数据库

开箱即用地为 MySQL 和 PostgreSQL 都配置了一个 `homestead` 数据库。要从宿主机的数据库客户端连接 MySQL 或 PostgreSQL 数据库，您应连接到 `127.0.0.1` 的 `33060` 端口（MySQL）或 `54320` 端口（PostgreSQL）。两个数据库的用户名和密码均为 `homestead` / `secret`。

> [!WARNING]
> 从宿主机连接数据库时，您只应使用这些非标准端口。您的 Laravel 应用程序的 `database` 配置文件应使用默认的 3306 和 5432 端口，因为 Laravel 运行在虚拟机*内部*。

<a name="database-backups"></a>
### 数据库备份

当 Homestead 虚拟机被销毁时，Homestead 可以自动备份您的数据库。要使用此功能，您必须使用 Vagrant 2.1.0 或更高版本。或者，如果您使用的是较旧版本的 Vagrant，则必须安装 `vagrant-triggers` 插件。要启用自动数据库备份，请将以下行添加到您的 `Homestead.yaml` 文件中：

```yaml
backup: true
```

配置完成后，当执行 `vagrant destroy` 命令时，Homestead 会将您的数据库导出到 `.backup/mysql_backup` 和 `.backup/postgres_backup` 目录。这些目录位于您安装 Homestead 的文件夹中，或者如果您使用[按项目安装](#per-project-installation)方法，则位于项目的根目录中。

<a name="configuring-cron-schedules"></a>
### 配置 Cron 计划任务

Laravel 提供了一种便捷的方式来[计划 cron 任务](/docs/{{version}}/scheduling)：安排单个 `schedule:run` Artisan 命令每分钟运行。`schedule:run` 命令将检查 `routes/console.php` 文件中定义的任务计划，以确定要运行哪些计划任务。

如果您希望为某个 Homestead 站点运行 `schedule:run` 命令，可以在定义站点时将 `schedule` 选项设置为 `true`：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      schedule: true
```

该站点的 cron 任务将定义在 Homestead 虚拟机的 `/etc/cron.d` 目录中。

<a name="configuring-mailpit"></a>
### 配置 Mailpit

[Mailpit](https://github.com/axllent/mailpit) 允许您拦截发出的电子邮件并检查它们，而无需实际将邮件发送给收件人。要开始使用，请更新应用程序的 `.env` 文件以使用以下邮件设置：

```ini
MAIL_MAILER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

配置 Mailpit 后，您可以在 `http://localhost:8025` 访问 Mailpit 仪表板。

<a name="configuring-minio"></a>
### 配置 Minio

[Minio](https://github.com/minio/minio) 是一个开源的对象存储服务器，提供与 Amazon S3 兼容的 API。要安装 Minio，请在 [features](#installing-optional-features) 部分更新您的 `Homestead.yaml` 文件，添加以下配置选项：

    minio: true

默认情况下，Minio 在端口 9600 上可用。您可以通过访问 `http://localhost:9600` 来访问 Minio 控制面板。默认访问密钥为 `homestead`，默认私有密钥为 `secretkey`。访问 Minio 时，您应始终使用区域 `us-east-1`。

要使用 Minio，请确保您的 `.env` 文件包含以下选项：

```ini
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_ENDPOINT=http://localhost:9600
AWS_ACCESS_KEY_ID=homestead
AWS_SECRET_ACCESS_KEY=secretkey
AWS_DEFAULT_REGION=us-east-1
```

要配置由 Minio 驱动的 "S3" 存储桶，请向 `Homestead.yaml` 文件中添加 `buckets` 指令。定义存储桶后，您应在终端中执行 `vagrant reload --provision` 命令：

```yaml
buckets:
    - name: your-bucket
      policy: public
    - name: your-private-bucket
      policy: none
```

支持的 `policy` 值包括：`none`、`download`、`upload` 和 `public`。

<a name="laravel-dusk"></a>
### Laravel Dusk

要在 Homestead 内运行 [Laravel Dusk](/docs/{{version}}/dusk) 测试，您应在 Homestead 配置中启用 [webdriver 功能](#installing-optional-features)：

```yaml
features:
    - webdriver: true
```

启用 `webdriver` 功能后，您应在终端中执行 `vagrant reload --provision` 命令。

<a name="sharing-your-environment"></a>
### 共享您的环境

有时您可能希望与同事或客户分享您当前正在进行的工作。Vagrant 通过 `vagrant share` 命令内置了对此的支持；但是，如果您的 `Homestead.yaml` 文件中配置了多个站点，这将无法工作。

为解决此问题，Homestead 包含了自己的 `share` 命令。要开始使用，请[通过 `vagrant ssh` SSH 进入您的 Homestead 虚拟机](#connecting-via-ssh)并执行 `share homestead.test` 命令。该命令将共享您 `Homestead.yaml` 配置文件中的 `homestead.test` 站点。您可以将 `homestead.test` 替换为您配置的其他任何站点：

```shell
share homestead.test
```

运行命令后，您会看到出现一个 Ngrok 屏幕，其中包含活动日志以及共享站点的可公开访问 URL。如果您想指定自定义区域、子域名或其他 Ngrok 运行时选项，可以将它们添加到您的 `share` 命令中：

```shell
share homestead.test -region=eu -subdomain=laravel
```

如果您需要通过 HTTPS 而不是 HTTP 共享内容，使用 `sshare` 命令代替 `share` 即可实现。

> [!WARNING]
> 请记住，Vagrant 本质上是不安全的，运行 `share` 命令时您正在将虚拟机暴露到互联网。

<a name="debugging-and-profiling"></a>
## 调试与性能分析

<a name="debugging-web-requests"></a>
### 使用 Xdebug 调试 Web 请求

Homestead 包含使用 [Xdebug](https://xdebug.org) 进行步进调试的支持。例如，您可以在浏览器中访问一个页面，PHP 将连接到您的 IDE，以允许检查和修改正在运行的代码。

默认情况下，Xdebug 已在运行并准备好接受连接。如果您需要在 CLI 上启用 Xdebug，请在 Homestead 虚拟机内执行 `sudo phpenmod xdebug` 命令。接下来，按照您的 IDE 的说明启用调试。最后，配置您的浏览器以通过扩展或[书签小工具](https://www.jetbrains.com/phpstorm/marklets/)触发 Xdebug。

> [!WARNING]
> Xdebug 会导致 PHP 运行速度显著变慢。要禁用 Xdebug，请在 Homestead 虚拟机内运行 `sudo phpdismod xdebug` 并重启 FPM 服务。

<a name="autostarting-xdebug"></a>
#### 自动启动 Xdebug

调试向 Web 服务器发出请求的功能测试时，自动启动调试比修改测试以传递自定义标头或 cookie 来触发调试更容易。要强制 Xdebug 自动启动，请修改 Homestead 虚拟机内的 `/etc/php/7.x/fpm/conf.d/20-xdebug.ini` 文件并添加以下配置：

```ini
; If Homestead.yaml contains a different subnet for the IP address, this address may be different...
xdebug.client_host = 192.168.10.1
xdebug.mode = debug
xdebug.start_with_request = yes
```

<a name="debugging-cli-applications"></a>
### 调试 CLI 应用程序

要调试 PHP CLI 应用程序，请在 Homestead 虚拟机内使用 `xphp` shell 别名：

```shell
xphp /path/to/script
```

<a name="profiling-applications-with-blackfire"></a>
### 使用 Blackfire 分析应用程序

[Blackfire](https://blackfire.io/docs/introduction) 是一项用于分析 Web 请求和 CLI 应用程序的服务。它提供了一个交互式用户界面，以调用图和实时间线显示分析数据。它专为在开发、预发布和生产环境中使用而构建，对最终用户没有额外开销。此外，Blackfire 还提供对代码和 `php.ini` 配置设置的安全性、质量和性能检查。

[Blackfire Player](https://blackfire.io/docs/player/index) 是一个开源的 Web 爬取、Web 测试和 Web 抓取应用程序，可以与 Blackfire 协同工作以脚本化分析场景。

要启用 Blackfire，请使用 Homestead 配置文件中的 "features" 设置：

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
```

Blackfire 服务器凭据和客户端凭据[需要 Blackfire 账户](https://blackfire.io/signup)。Blackfire 提供多种分析应用程序的选项，包括 CLI 工具和浏览器扩展。请[查看 Blackfire 文档以了解更多详细信息](https://blackfire.io/docs/php/integrations/laravel/index)。

<a name="network-interfaces"></a>
## 网络接口

`Homestead.yaml` 文件的 `networks` 属性为您的 Homestead 虚拟机配置网络接口。您可以根据需要配置任意数量的接口：

```yaml
networks:
    - type: "private_network"
      ip: "192.168.10.20"
```

要启用[桥接](https://developer.hashicorp.com/vagrant/docs/networking/public_network)接口，请为网络配置 `bridge` 设置并将网络类型更改为 `public_network`：

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
```

要启用 [DHCP](https://developer.hashicorp.com/vagrant/docs/networking/public_network#dhcp)，只需从配置中移除 `ip` 选项：

```yaml
networks:
    - type: "public_network"
      bridge: "en1: Wi-Fi (AirPort)"
```

要更新网络所使用的设备，您可以向网络配置中添加 `dev` 选项。默认的 `dev` 值为 `eth0`：

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
      dev: "enp2s0"
```

<a name="extending-homestead"></a>
## 扩展 Homestead

您可以使用 Homestead 目录根部的 `after.sh` 脚本扩展 Homestead。在该文件中，您可以添加任何必要的 shell 命令，以正确配置和自定义您的虚拟机。

在自定义 Homestead 时，Ubuntu 可能会询问您是希望保留软件包的原始配置还是用新配置文件覆盖它。为避免这种情况，您在安装软件包时应使用以下命令，以避免覆盖之前由 Homestead 编写的任何配置：

```shell
sudo apt-get -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    install package-name
```

<a name="user-customizations"></a>
### 用户自定义

与团队一起使用 Homestead 时，您可能希望调整 Homestead 以更好地适应您的个人开发风格。为此，您可以在 Homestead 目录（与 `Homestead.yaml` 文件相同的目录）的根部创建一个 `user-customizations.sh` 文件。在此文件中，您可进行任何想要的自定义；不过，`user-customizations.sh` 不应受版本控制。

<a name="provider-specific-settings"></a>
## 特定提供者的设置

<a name="provider-specific-virtualbox"></a>
### VirtualBox

<a name="natdnshostresolver"></a>
#### `natdnshostresolver`

默认情况下，Homestead 将 `natdnshostresolver` 设置配置为 `on`。这允许 Homestead 使用宿主机操作系统的 DNS 设置。如果您想覆盖此行为，请将以下配置选项添加到您的 `Homestead.yaml` 文件中：

```yaml
provider: virtualbox
natdnshostresolver: 'off'
```
