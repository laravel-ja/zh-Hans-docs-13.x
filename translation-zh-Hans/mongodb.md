# MongoDB

- [简介](#introduction)
- [安装](#installation)
    - [MongoDB 驱动程序](#mongodb-driver)
    - [启动 MongoDB 服务器](#starting-a-mongodb-server)
    - [安装 Laravel MongoDB 软件包](#install-the-laravel-mongodb-package)
- [配置](#configuration)
- [功能](#features)

<a name="introduction"></a>
## 简介

[MongoDB](https://www.mongodb.com/resources/products/fundamentals/why-use-mongodb) 是最流行的面向文档的 NoSQL 数据库之一，以其高写入负载（适用于分析或物联网）和高可用性（易于设置具有自动故障转移的副本集）而著称。它还可以轻松地对数据库进行分片以实现水平可扩展性，并拥有强大的查询语言，可用于聚合、文本搜索或地理空间查询。

与 SQL 数据库使用由行和列组成的表存储数据不同，MongoDB 数据库中的每条记录都是一个用 BSON 描述的文档，BSON 是数据的二进制表示形式。应用程序随后可以以 JSON 格式检索这些信息。它支持多种数据类型，包括文档、数组、嵌入式文档和二进制数据。

在将 MongoDB 与 Laravel 一起使用之前，我们建议通过 Composer 安装并使用 `mongodb/laravel-mongodb` 软件包。`laravel-mongodb` 软件包由 MongoDB 官方维护，尽管 PHP 通过 MongoDB 驱动程序原生支持 MongoDB，但 [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) 软件包提供了与 Eloquent 及其他 Laravel 功能更深入的集成：

```shell
composer require mongodb/laravel-mongodb
```

<a name="installation"></a>
## 安装

<a name="mongodb-driver"></a>
### MongoDB 驱动程序

要连接到 MongoDB 数据库，需要使用 `mongodb` PHP 扩展。如果你使用 [Laravel Herd](https://herd.laravel.com) 在本地开发，或通过 `php.new` 安装了 PHP，那么你的系统上已经安装了此扩展。但是，如果你需要手动安装该扩展，可以通过 PECL 进行安装：

```shell
pecl install mongodb
```

或者，你可以使用官方 PHP 扩展安装器 [PIE](https://github.com/php/pie) 来安装该扩展：

```shell
pie install mongodb/mongodb-extension
```

有关安装 MongoDB PHP 扩展的更多信息，请查看 [MongoDB PHP 扩展安装说明](https://www.php.net/manual/en/mongodb.installation.php)。

<a name="starting-a-mongodb-server"></a>
### 启动 MongoDB 服务器

MongoDB 社区服务器可用于在本地运行 MongoDB，可在 Windows、macOS、Linux 上安装，也可作为 Docker 容器使用。要了解如何安装 MongoDB，请参阅 [MongoDB 官方社区版安装指南](https://docs.mongodb.com/manual/administration/install-community/)。

MongoDB 服务器的连接字符串可以在 `.env` 文件中设置：

```ini
MONGODB_URI="mongodb://localhost:27017"
MONGODB_DATABASE="laravel_app"
```

要将 MongoDB 托管在云端，可以考虑使用 [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)。
要从应用程序在本地访问 MongoDB Atlas 集群，你需要[在集群的网络设置中添加你自己的 IP 地址](https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/)，将其加入项目的 IP 访问列表。

MongoDB Atlas 的连接字符串也可以在 `.env` 文件中设置：

```ini
MONGODB_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority"
MONGODB_DATABASE="laravel_app"
```

<a name="install-the-laravel-mongodb-package"></a>
### 安装 Laravel MongoDB 软件包

最后，使用 Composer 安装 Laravel MongoDB 软件包：

```shell
composer require mongodb/laravel-mongodb
```

> [!NOTE]
> 如果未安装 `mongodb` PHP 扩展，此软件包的安装将失败。CLI 和 Web 服务器之间的 PHP 配置可能不同，因此请确保在这两种配置中都启用了该扩展。

<a name="configuration"></a>
## 配置

你可以通过应用程序的 `config/database.php` 配置文件配置 MongoDB 连接。在该文件中，添加一个使用 `mongodb` 驱动程序的 `mongodb` 连接：

```php
'connections' => [
    'mongodb' => [
        'driver' => 'mongodb',
        'dsn' => env('MONGODB_URI', 'mongodb://localhost:27017'),
        'database' => env('MONGODB_DATABASE', 'laravel_app'),
    ],
],
```

<a name="features"></a>
## 功能

配置完成后，你可以在应用程序中使用 `mongodb` 软件包和数据库连接，以利用各种强大的功能：

- [使用 Eloquent](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/eloquent-models/)，模型可以存储在 MongoDB 集合中。除了标准的 Eloquent 功能外，Laravel MongoDB 软件包还提供嵌入式关系等额外功能。该软件包还提供对 MongoDB 驱动程序的直接访问，可用于执行原始查询和聚合管道等操作。
- 使用查询构造器[编写复杂查询](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/query-builder/)。
- 使用向量嵌入和 `vectorSearch` Eloquent 方法进行[相似度 / 向量搜索](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/fundamentals/vector-search/)。
- `mongodb` [缓存驱动程序](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/)经过优化，可使用 TTL 索引等 MongoDB 功能自动清除过期的缓存条目。
- 使用 `mongodb` 队列驱动程序[分发和处理队列任务](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/)。
- [将文件存储在 GridFS 中](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/filesystems/)，可通过 [Flysystem 的 GridFS 适配器](https://flysystem.thephpleague.com/docs/adapter/gridfs/) 实现。
- 使用 `mongodb` Scout 引擎进行[全文搜索](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/scout/)。
- 大多数使用数据库连接或 Eloquent 的第三方软件包都可以与 MongoDB 一起使用。

要继续学习如何使用 MongoDB 和 Laravel，请参阅 MongoDB 的[快速入门指南](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/quick-start/)。
