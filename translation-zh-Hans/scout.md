# Laravel Scout

- [简介](#introduction)
- [安装](#installation)
    - [队列化](#queueing)
- [驱动前提条件](#driver-prerequisites)
    - [Algolia](#algolia)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
    - [Turbopuffer](#turbopuffer)
- [配置](#configuration)
    - [配置可搜索数据](#configuring-searchable-data)
- [数据库 / 集合引擎](#database-and-collection-engines)
    - [数据库引擎](#database-engine)
    - [集合引擎](#collection-engine)
- [第三方引擎配置](#third-party-engine-configuration)
    - [配置模型索引](#configuring-model-indexes)
    - [Algolia](#algolia-configuration)
    - [Meilisearch](#meilisearch-configuration)
    - [Typesense](#typesense-configuration)
    - [Turbopuffer](#turbopuffer-configuration)
- [第三方引擎索引](#indexing)
    - [批量导入](#batch-import)
    - [添加记录](#adding-records)
    - [更新记录](#updating-records)
    - [移除记录](#removing-records)
    - [暂停索引](#pausing-indexing)
    - [有条件可搜索的模型实例](#conditionally-searchable-model-instances)
- [搜索](#searching)
    - [Where 子句](#where-clauses)
    - [语义搜索](#semantic-search)
    - [分页](#pagination)
    - [软删除](#soft-deleting)
    - [自定义引擎搜索](#customizing-engine-searches)
- [自定义引擎](#custom-engines)

<a name="introduction"></a>
## 简介

[Laravel Scout](https://github.com/laravel/scout) 提供了一个简单、基于驱动程序的解决方案，用于为你的 [Eloquent 模型](/docs/{{version}}/eloquent)添加全文搜索。通过模型观察者，Scout 会自动保持你的搜索索引与你的 Eloquent 记录同步。

Scout 内置了一个 `database` 引擎，它使用 MySQL / PostgreSQL 全文索引和 `LIKE` 子句来搜索你现有的数据库——无需外部服务。对于大多数应用程序，这就是你所需的全部内容。有关 Laravel 中所有可用搜索选项的概述，请查阅[搜索文档](/docs/{{version}}/search)。

当你需要错别字容忍、分面过滤、向量搜索或大规模地理搜索等功能时，Scout 还包含 [Algolia](https://www.algolia.com/)、[Meilisearch](https://www.meilisearch.com)、[Typesense](https://typesense.org) 和 [Turbopuffer](https://turbopuffer.com) 的驱动。此外还提供了用于本地开发的 “collection” 驱动，你也可以自由编写[自定义引擎](#custom-engines)。

<a name="installation"></a>
## 安装

首先，通过 Composer 包管理器安装 Scout：

```shell
composer require laravel/scout
```

安装 Scout 后，你应该使用 `vendor:publish` Artisan 命令发布 Scout 配置文件。该命令会将 `scout.php` 配置文件发布到你应用程序的 `config` 目录中：

```shell
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
```

最后，将 `Laravel\Scout\Searchable` trait 添加到你想要设为可搜索的模型中。该 trait 会注册一个模型观察者，它会自动保持模型与你的搜索驱动同步：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;
}
```

<a name="queueing"></a>
### 队列化

当使用的引擎不是 `database` 或 `collection` 引擎时，强烈建议你在使用该库之前配置一个[队列驱动](/docs/{{version}}/queues)。运行队列 worker 将使 Scout 能够将模型信息同步到搜索索引的所有操作加入队列，从而为你应用程序的 Web 界面提供更好的响应时间。

配置队列驱动后，将 `config/scout.php` 配置文件中的 `queue` 选项的值设置为 `true`：

```php
'queue' => true,
```

即使 `queue` 选项设置为 `false`，也要记住某些 Scout 驱动（如 Algolia 和 Meilisearch）始终异步索引记录。换句话说，即使索引操作在你的 Laravel 应用程序中已完成，搜索引擎本身也可能不会立即反映新增和更新的记录。

要指定你的 Scout 任务所使用的连接和队列，你可以将 `queue` 配置选项定义为数组：

```php
'queue' => [
    'connection' => 'redis',
    'queue' => 'scout'
],
```

当然，如果你自定义了 Scout 任务所使用的连接和队列，你应该运行一个队列 worker 来处理该连接和队列上的任务：

```shell
php artisan queue:work redis --queue=scout
```

<a name="unique-jobs"></a>
#### 唯一任务

在写入密集的应用程序中，你可能希望防止 Scout 为相同的模型记录排队重复的任务。你可以通过注册 `MakeSearchableUniquely` 和 `RemoveFromSearchUniquely` 任务类来选择启用唯一索引任务，通常是在服务提供者的 `boot` 方法中：

```php
use Laravel\Scout\Jobs\MakeSearchableUniquely;
use Laravel\Scout\Jobs\RemoveFromSearchUniquely;
use Laravel\Scout\Scout;

Scout::makeSearchableUsing(MakeSearchableUniquely::class);
Scout::removeFromSearchUsing(RemoveFromSearchUniquely::class);
```

这些任务使用 Laravel 的[唯一任务锁](/docs/{{version}}/queues#unique-jobs)，避免在匹配的任务已经排队时为相同的可搜索模型记录分发重复的排队索引操作。

<a name="job-attempts-and-backoff"></a>
#### 任务尝试与退避

某些搜索引擎偶尔可能不可用或响应缓慢，导致 Scout 的索引任务失败。为了让搜索引擎有时间恢复，你可以通过在 `config/scout.php` 配置文件中添加 `jobs` 选项，来配置 `MakeSearchable` 和 `RemoveFromSearch` 任务的[最大尝试次数](/docs/{{version}}/queues#max-attempts)、[退避](/docs/{{version}}/queues#dealing-with-failed-jobs)和[最大异常数](/docs/{{version}}/queues#max-exceptions)：

```php
'jobs' => [
    'tries' => 3,
    'backoff' => [1, 5, 10],
    'max_exceptions' => 2,
],
```

如果你使用 `Scout::makeSearchableUsing` 或 `Scout::removeFromSearchUsing` 方法注册了自定义任务类，这些类定义的任何 `tries`、`backoff` 或 `maxExceptions` 值将优先于这些选项。

<a name="driver-prerequisites"></a>
## 驱动前提条件

<a name="algolia"></a>
### Algolia

使用 Algolia 驱动时，你应该在 `config/scout.php` 配置文件中配置你的 Algolia `id` 和 `secret` 凭据。配置凭据后，你还需要通过 Composer 包管理器安装 Algolia PHP SDK：

```shell
composer require algolia/algoliasearch-client-php
```

<a name="meilisearch"></a>
### Meilisearch

[Meilisearch](https://www.meilisearch.com) 是一个快速的开源搜索引擎，支持全文搜索、语义搜索和混合搜索。如果你不确定如何在本地机器上安装 Meilisearch，可以使用 [Laravel Sail](/docs/{{version}}/sail#meilisearch)，这是 Laravel 官方支持的 Docker 开发环境。在生产环境中，你可以[自托管](https://www.meilisearch.com/docs/learn/self_hosted/getting_started_with_self_hosted_meilisearch) Meilisearch 或使用 [Meilisearch Cloud](https://www.meilisearch.com/cloud)。

使用 Meilisearch 驱动时，你需要通过 Composer 包管理器安装 Meilisearch PHP SDK：

```shell
composer require meilisearch/meilisearch-php http-interop/http-factory-guzzle
```

然后，在你应用程序的 `.env` 文件中设置 `SCOUT_DRIVER` 环境变量以及你的 Meilisearch `host` 和 `key` 凭据：

```ini
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

有关 Meilisearch 的更多信息，请查阅 [Meilisearch 文档](https://www.meilisearch.com/docs/getting_started/overview)。

<a name="typesense"></a>
### Typesense

[Typesense](https://typesense.org) 是一个极快的开源搜索引擎，支持关键词搜索、语义搜索、地理搜索和向量搜索。

你可以[自托管](https://typesense.org/docs/guide/install-typesense.html#option-2-local-machine-self-hosting) Typesense 或使用 [Typesense Cloud](https://cloud.typesense.org)。

要开始在 Scout 中使用 Typesense，请通过 Composer 包管理器安装 Typesense PHP SDK：

```shell
composer require typesense/typesense-php
```

然后，在你应用程序的 .env 文件中设置 `SCOUT_DRIVER` 环境变量以及你的 Typesense 主机和 API 密钥凭据：

```ini
SCOUT_DRIVER=typesense
TYPESENSE_API_KEY=masterKey
TYPESENSE_HOST=localhost
```

如果你使用 [Laravel Sail](/docs/{{version}}/sail)，你可能需要调整 `TYPESENSE_HOST` 环境变量以匹配 Docker 容器名称。你还可以根据需要指定安装的端口、路径和协议：

```ini
TYPESENSE_PORT=8108
TYPESENSE_PATH=
TYPESENSE_PROTOCOL=http
```

你的 Typesense 集合的其他设置和 schema 定义可以在你应用程序的 `config/scout.php` 配置文件中找到。有关 Typesense 的更多信息，请查阅 [Typesense 文档](https://typesense.org/docs/guide/#quick-start)。

<a name="turbopuffer"></a>
### Turbopuffer

[Turbopuffer](https://turbopuffer.com) 是一个支持全文搜索、语义搜索和混合搜索的搜索引擎。要使用 Turbopuffer 驱动，请设置 `SCOUT_DRIVER` 环境变量并提供你的 Turbopuffer API 密钥：

```ini
SCOUT_DRIVER=turbopuffer
TURBOPUFFER_API_KEY=tpuf_...
TURBOPUFFER_REGION=gcp-us-central1
```

`TURBOPUFFER_REGION` 环境变量是可选的，默认为 `gcp-us-central1`。

<a name="configuration"></a>
## 配置

<a name="configuring-searchable-data"></a>
### 配置可搜索数据

默认情况下，给定模型的完整 `toArray` 结果将被持久化到其搜索索引中。如果你想自定义同步到搜索索引的数据，可以在模型上覆盖 `toSearchableArray` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Get the indexable data array for the model.
     *
     * @return array<string, mixed>
     */
    public function toSearchableArray(): array
    {
        $array = $this->toArray();

        // Customize the data array...

        return $array;
    }
}
```

或者，你可以使用 `SearchUsing` 属性列出模型的可搜索字段。Scout 将根据这些字段构建模型的可搜索数组，因此你不需要定义 `toSearchableArray` 方法。你可以使用“点”表示法包含关联模型的属性，并使用 `->` 运算符包含 JSON 列中的值：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Searchable;

#[SearchUsing(['title', 'body', 'meta->subtitle', 'author.name', 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

该模型的可搜索数组将包含文章的 `title` 和 `body`、其 `meta` JSON 列中的 `subtitle`、作者名称以及其标签名称列表。Scout 会在模型被索引之前预加载 `author` 和 `tags` 关系。当使用[数据库引擎](#database-engine)时，相关字段会使用针对关联模型表的“where exists”查询来进行搜索。

`SearchUsing` 属性是可继承的，因此扩展 `Post` 的模型将使用相同的字段进行搜索。

关联字段和 JSON 字段被索引为嵌套对象，因此上面的可搜索数组包含一个带有 `name` 键的 `author` 对象。如果你希望改用扁平名称来索引字段，请使用字符串键为其指定别名：

```php
#[SearchUsing(['title', 'body', 'subtitle' => 'meta->subtitle', 'author' => 'author.name', 'tags' => 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

别名字段会以其别名进行索引，因此该模型的可搜索数组包含 `subtitle`、`author` 和 `tags` 键。你可以在每个引擎的 [where 子句](#where-clauses)中使用该别名，以及在任何接受该字段路径的地方使用它，例如 `SearchUsingPrefix` 属性。当使用数据库或集合引擎时，Scout 会将针对别名的 where 子句转换为针对关联模型或 JSON 列的查询：

```php
$posts = Post::search('Laravel')->where('author', 'Taylor Otwell')->get();
```

> [!NOTE]
> 第三方引擎只能根据模型可搜索数组中的字段进行过滤，因此你过滤的任何字段都必须列在 `SearchUsing` 属性中。

<a name="configuring-search-engines-per-model"></a>
#### 配置模型引擎

搜索时，Scout 通常会使用你应用程序的 `scout` 配置文件中指定的默认搜索引擎。但是，可以通过覆盖模型上的 `searchableUsing` 方法来更改特定模型的搜索引擎：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Engines\Engine;
use Laravel\Scout\Scout;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Get the engine used to index the model.
     */
    public function searchableUsing(): Engine
    {
        return Scout::engine('meilisearch');
    }
}
```

<a name="database-and-collection-engines"></a>
## 数据库 / 集合引擎

<a name="database-engine"></a>
### 数据库引擎

> [!WARNING]
> 数据库引擎目前支持 MySQL 和 PostgreSQL，两者都支持快速的全文列索引。

`database` 引擎使用 MySQL / PostgreSQL 全文索引和 `LIKE` 子句直接搜索你现有的数据库。对于许多应用程序来说，这是添加搜索最简单、最实用的方式——无需外部服务或额外的基础设施。

要使用数据库引擎，请将 `SCOUT_DRIVER` 环境变量设置为 `database`：

```ini
SCOUT_DRIVER=database
```

配置完成后，你可以[定义可搜索数据](#configuring-searchable-data)并开始针对你的模型[执行搜索查询](#searching)。与第三方引擎不同，数据库引擎不需要单独的索引步骤——它直接搜索你的数据库表。

<a name="database-semantic-and-hybrid-search"></a>
#### 语义与混合搜索

当使用带有 `pgvector` 扩展的 PostgreSQL 时，数据库引擎支持语义和混合搜索。要开始使用，请为模型的表添加一个可空的向量列和一个全文索引。向量列必须可空，因为 Scout 会在模型被持久化之后存储嵌入：

```php
Schema::ensureVectorExtensionExists();

Schema::table('articles', function (Blueprint $table) {
    // ...

    $table->vector('embedding', dimensions: 1536)->nullable();
    $table->vectorIndex('embedding');
    $table->fullText(['title', 'body']);
});
```

接下来，在模型上定义 `toSearchableEmbedding` 方法。该方法可以返回 Scout 应嵌入的源文本或预计算的嵌入数组。默认情况下，Scout 将嵌入存储在 `embedding` 列中；要使用其他列，请在模型上定义 `searchableEmbeddingColumn` 方法。

#### 自定义数据库搜索策略

默认情况下，数据库引擎会对你[配置为可搜索](#configuring-searchable-data)的每个模型属性执行 `LIKE` 查询。但是，你可以为特定列分配更高效的搜索策略。`SearchUsingFullText` 属性将对该列使用数据库的全文索引，而 `SearchUsingPrefix` 只匹配字符串的开头（`example%`），而不是在整个字符串内搜索（`%example%`）。

要定义此行为，请为模型的 `toSearchableArray` 方法分配 PHP 属性。未分配属性的任何列将继续使用默认的 `LIKE` 策略：

```php
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingPrefix(['id', 'email'])]
#[SearchUsingFullText(['bio'])]
public function toSearchableArray(): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'bio' => $this->bio,
    ];
}
```

这些属性也可以分配在模型类上，与 [SearchUsing](#configuring-searchable-data) 属性并列。当 `toSearchableArray` 方法被分配了相同的属性时，方法上的属性优先：

```php
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

#[SearchUsing(['id', 'name', 'email', 'bio', 'company.name'])]
#[SearchUsingPrefix(['id', 'email', 'company.name'])]
#[SearchUsingFullText(['bio'])]
class User extends Model
{
    use Searchable;
}
```

当搜索关联字段（如 `company.name`）时，Scout 使用关联模型的搜索策略。例如，如果 `Company` 模型将其 `name` 列分配了 `SearchUsingFullText` 属性，那么 `company.name` 字段将使用全文索引进行搜索。你也可以直接将 `SearchUsingPrefix` 属性分配给关联字段。

> [!WARNING]
> 在指定某列应使用全文查询约束之前，请确保该列已被分配了[全文索引](/docs/{{version}}/migrations#available-index-types)。

<a name="postgresql-full-text-search"></a>
#### PostgreSQL 全文搜索

使用 PostgreSQL 时，Scout 可以搜索存储的 `tsvector` 列以进行带索引、带权重的全文搜索。要开始使用，请在迁移中使用 `searchable` 方法添加一个生成的 `search_vector` 列及其 GIN 索引：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->searchable(['title' => 'A', 'body' => 'D']);
});
```

列权重范围从 `A`（最高）到 `D`（最低）。你也可以传递不带权重的列名列表，例如 `['title', 'body']`，将每列的默认权重指定为 `D`。当源列发生变化时，PostgreSQL 会自动更新生成列。

接下来，将 `SearchUsingFullText` 属性应用于模型的 `toSearchableArray` 方法，并将 `vector` 选项设置为 `true`：

```php
use Laravel\Scout\Attributes\SearchUsingFullText;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingFullText(['search_vector'], ['vector' => true])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

只需要列名；Scout 直接搜索存储的值。仅返回向量列，以避免为其他属性添加 `LIKE` 子句，这可能会阻止 PostgreSQL 使用 GIN 索引。

`searchable` 方法还接受文本搜索配置、用于三元组索引的列以及自定义向量列名：

```php
$table->searchable(
    columns: ['title' => 'A', 'body' => 'D'],
    language: 'english',
    trigram: ['title'],
    tsvector: 'search_vector',
);
```

在回滚迁移时，要移除生成的列及其索引，请使用 `dropSearchable` 方法，并传入相同的三元组列和向量列名：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropSearchable(trigram: ['title'], tsvector: 'search_vector');
});
```

#### PostgreSQL 搜索选项

你可以使用 `SearchUsingFullText` 属性的第二个参数来自定义 PostgreSQL 全文搜索：

| 选项 | 描述 | 默认值 |
| --- | --- | --- |
| `vector` | 全文列是否为存储的 `tsvector` 列。 | `false` |
| `language` | 文本搜索配置，例如 `english` 或 `public.english_unaccent`。 | `english` |
| `mode` | 查询语法：`plain`、`phrase`、`websearch` 或 `raw`。 | `plain` |
| `rank` | 排序函数：`ts_rank` 或 `ts_rank_cd`。 | `ts_rank` |
| `trigram` | 用于错别字容忍匹配的列名或列数组。 | 无 |
| `trigram_mode` | 三元组匹配是作为 `fallback` 使用，还是使用 `blend` 与全文匹配混合。 | `fallback` |

`plain` 模式搜索所有查询词，而 `phrase` 按顺序匹配词项。`websearch` 模式支持 Web 搜索语法，例如带引号的短语和排除词，而 `raw` 接受 PostgreSQL `tsquery` 语法。搜索存储的向量列时，`language` 必须与生成该列时使用的文本搜索配置匹配。

要启用错别字容忍，请在迁移和属性选项中同时指定三元组列：

```php
#[SearchUsingFullText(['search_vector'], ['vector' => true, 'trigram' => ['title']])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

默认情况下，只有当初始搜索未返回结果时，Scout 才会使用三元组匹配重试搜索。将 `trigram_mode` 设置为 `blend`，以在全文匹配之外包含三元组匹配，并将三元组相似度纳入相关性排序。

> [!WARNING]
> 三元组匹配要求 `pg_trgm` 扩展在连接的搜索路径上可用。当提供三元组列时，`searchable` 迁移方法会创建该扩展，因此运行迁移的数据库用户必须具有创建它的权限。

你可以使用 `options` 方法为单次搜索覆盖 `mode`、`language`、`rank`、`trigram` 和 `trigram_mode` 选项：

```php
$posts = Post::search('"laravel scout"')->options(['mode' => 'websearch'])->get();
```

<a name="collection-engine"></a>
### 集合引擎

“collection”引擎适用于快速原型、极小的数据集（几百条记录）或运行测试。它从数据库中检索所有可能的记录，并使用 Laravel 的 `Str::is` 辅助函数在 PHP 中进行过滤，因此不需要任何索引或数据库特定功能。对于任何超出简单用例的场景，你应该改用[数据库引擎](#database-engine)。

要使用集合引擎，你只需将 `SCOUT_DRIVER` 环境变量的值设置为 `collection`，或直接在你应用程序的 `scout` 配置文件中指定 `collection` 驱动：

```ini
SCOUT_DRIVER=collection
```

一旦你将集合驱动指定为首选驱动，你就可以开始针对你的模型[执行搜索查询](#searching)。使用集合引擎时，不需要搜索引擎索引（例如为填充 Algolia、Meilisearch 或 Typesense 索引所需的索引）。

#### 与数据库引擎的区别

数据库引擎使用全文索引和 `LIKE` 子句高效地查找匹配的记录，而集合引擎会拉取所有记录并在 PHP 中进行过滤。集合引擎是最具可移植性的选项，因为它适用于 Laravel 支持的所有关系数据库（包括 SQLite 和 SQL Server）；然而，它的效率远低于数据库引擎，不应在大型数据集上使用。

<a name="third-party-engine-configuration"></a>
## 第三方引擎配置

以下配置选项仅在使用第三方搜索引擎（如 Algolia、Meilisearch 或 Typesense）时才相关。如果你使用的是[数据库引擎](#database-engine)，可以跳过本节。

<a name="configuring-model-indexes"></a>
### 配置模型索引

使用第三方引擎时，每个 Eloquent 模型都会与一个给定的搜索“索引”同步，该索引包含该模型的所有可搜索记录。默认情况下，每个模型将被持久化到与其典型“表”名称匹配的索引。通常，这是模型名称的复数形式；但是，你可以通过覆盖模型上的 `searchableAs` 方法自定义模型的索引：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Get the name of the index associated with the model.
     */
    public function searchableAs(): string
    {
        return 'posts_index';
    }
}
```

或者，你可以使用 `SearchableAs` 属性指定模型的索引。使用此属性时，你应用程序的 `scout` 配置文件中定义的 `prefix` 仍会添加到索引名称前面：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchableAs;
use Laravel\Scout\Searchable;

#[SearchableAs('posts_index')]
class Post extends Model
{
    use Searchable;
}
```

> [!NOTE]
> 使用数据库引擎时，`searchableAs` 方法和 `SearchableAs` 属性不起作用，数据库引擎总是直接搜索模型的数据库表。

<a name="configuring-the-model-id"></a>
#### 配置模型 ID

默认情况下，Scout 将使用模型的主键作为存储在搜索索引中的模型唯一 ID / 键。如果你在使用第三方引擎时需要自定义此行为，可以覆盖模型上的 `getScoutKey`、`getScoutKeyName` 和 `getScoutKeyType` 方法。`getScoutKeyType` 方法告诉 Scout 如何查询与搜索结果匹配的模型，因此当你的自定义键不是整数时，它应该返回 `string`：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Get the value used to index the model.
     */
    public function getScoutKey(): mixed
    {
        return $this->email;
    }

    /**
     * Get the key name used to index the model.
     */
    public function getScoutKeyName(): mixed
    {
        return 'email';
    }

    /**
     * Get the key type used to query the model.
     */
    public function getScoutKeyType(): string
    {
        return 'string';
    }
}
```

<a name="algolia-configuration"></a>
### Algolia

<a name="algolia-index-settings"></a>
#### 索引设置

有时你可能希望在你的 Algolia 索引上配置额外的设置。虽然你可以通过 Algolia UI 管理这些设置，但有时直接从你应用程序的 `config/scout.php` 配置文件管理索引配置的期望状态会更高效。

这种方法允许你通过应用程序的自动化部署管道部署这些设置，避免手动配置并确保多个环境之间的一致性。你可以配置可过滤属性、排名、分面或[任何其他支持的设置](https://www.algolia.com/doc/rest-api/search/#tag/Indices/operation/setSettings)。

要开始使用，请在你应用程序的 `config/scout.php` 配置文件中为每个索引添加设置：

```php
use App\Models\User;
use App\Models\Flight;

'algolia' => [
    'id' => env('ALGOLIA_APP_ID', ''),
    'secret' => env('ALGOLIA_SECRET', ''),
    'index-settings' => [
        User::class => [
            'searchableAttributes' => ['id', 'name', 'email'],
            'attributesForFaceting'=> ['filterOnly(email)'],
            // Other settings fields...
        ],
        Flight::class => [
            'searchableAttributes'=> ['id', 'destination'],
        ],
    ],
],
```

如果给定索引底层的模型是可软删除的，并且包含在 `index-settings` 数组中，Scout 将自动在该索引上包含对软删除模型进行分面的支持。如果你没有其他要为软删除模型的索引定义的分面属性，只需为该模型在 `index-settings` 数组中添加一个空条目：

```php
'index-settings' => [
    Flight::class => []
],
```

配置完你应用程序的索引设置后，你必须调用 `scout:sync-index-settings` Artisan 命令。该命令会将你当前配置的索引设置告知 Algolia。为方便起见，你可能希望将此命令纳入你的部署流程：

```shell
php artisan scout:sync-index-settings
```

<a name="algolia-identifying-users"></a>
#### 识别用户

Scout 允许你在使用 Algolia 时自动识别用户。在 Algolia 仪表板中查看搜索分析时，将经过认证的用户与搜索操作关联起来可能会有所帮助。你可以通过在你应用程序的 `.env` 文件中将 `SCOUT_IDENTIFY` 环境变量定义为 `true` 来启用用户识别：

```ini
SCOUT_IDENTIFY=true
```

启用此功能还会将请求的 IP 地址以及已认证用户的主要标识符传递给 Algolia，以便这些数据与该用户发出的任何搜索请求相关联。

<a name="meilisearch-configuration"></a>
### Meilisearch

<a name="meilisearch-index-settings"></a>
#### 索引设置

Meilisearch 要求你预先定义索引搜索设置，例如可过滤属性、可排序属性以及[其他支持的设置字段](https://docs.meilisearch.com/reference/api/settings.html)。

可过滤属性是你打算在调用 Scout 的 `where` 方法时过滤的任何属性，而可排序属性是你打算在调用 Scout 的 `orderBy` 方法时排序的任何属性。要定义索引设置，请调整你应用程序的 `scout` 配置文件中 `meilisearch` 配置条目的 `index-settings` 部分：

```php
use App\Models\User;
use App\Models\Flight;

'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY', null),
    'index-settings' => [
        User::class => [
            'filterableAttributes'=> ['id', 'name', 'email'],
            'sortableAttributes' => ['created_at'],
            // Other settings fields...
        ],
        Flight::class => [
            'filterableAttributes'=> ['id', 'destination'],
            'sortableAttributes' => ['updated_at'],
        ],
    ],
],
```

如果给定索引底层的模型是可软删除的，并且包含在 `index-settings` 数组中，Scout 将自动在该索引上包含对软删除模型进行过滤的支持。如果你没有其他要为软删除模型的索引定义的可过滤或可排序属性，只需为该模型在 `index-settings` 数组中添加一个空条目：

```php
'index-settings' => [
    Flight::class => []
],
```

配置完你应用程序的索引设置后，你必须调用 `scout:sync-index-settings` Artisan 命令。该命令会将你当前配置的索引设置告知 Meilisearch。为方便起见，你可能希望将此命令纳入你的部署流程：

```shell
php artisan scout:sync-index-settings
```

<a name="meilisearch-semantic-and-hybrid-search"></a>
#### 语义与混合搜索

要在 Meilisearch 中使用语义或混合搜索，请在索引设置中配置嵌入器，并为每个可搜索模型配置嵌入设置：

```php
'meilisearch' => [
    // ...
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'userProvided',
                    'dimensions' => 1536,
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'dimensions' => 1536,
            ],
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法可以返回源文本（Scout 使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 对其进行嵌入）或预计算的嵌入数组。更新配置后，运行 `scout:sync-index-settings` 命令。

或者，你可以通过将嵌入 `driver` 设置为 `meilisearch` 来使用 Meilisearch 的原生嵌入。在此模式下，Meilisearch 使用配置的嵌入器生成文档和查询嵌入，因此不需要 `dimensions` 选项和 `toSearchableEmbedding` 方法：

```php
'meilisearch' => [
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'openAi',
                    'apiKey' => env('OPENAI_API_KEY'),
                    'model' => 'text-embedding-3-small',
                    'documentTemplate' => 'An article titled {{ doc.title }}: {{ doc.body }}',
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'driver' => 'meilisearch',
            ],
        ],
    ],
],
```

使用原生嵌入时，Scout 不会为已索引的文档生成或添加向量。你仍然可以使用 `vector` 搜索选项提供预计算的查询向量。与其他索引设置一样，在更新嵌入器配置后运行 `scout:sync-index-settings` 命令。

有关可用嵌入器来源及其选项的更多信息，请查阅 [Meilisearch 混合搜索文档](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started)。

<a name="meilisearch-data-types"></a>
#### 可搜索数据类型

Meilisearch 只会对正确类型的数据执行过滤操作（`>`、`<` 等）。在自定义可搜索数据时，你应该确保将数值转换为正确的类型：

```php
public function toSearchableArray()
{
    return [
        'id' => (int) $this->id,
        'name' => $this->name,
        'price' => (float) $this->price,
    ];
}
```

<a name="typesense-configuration"></a>
### Typesense

<a name="typesense-searchable-data"></a>
#### 准备可搜索数据

使用 Typesense 时，你的可搜索模型必须定义一个 `toSearchableArray` 方法，将模型的主键转换为字符串，并将创建日期转换为 UNIX 时间戳：

```php
/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
public function toSearchableArray(): array
{
    return array_merge($this->toArray(),[
        'id' => (string) $this->id,
        'created_at' => $this->created_at->timestamp,
    ]);
}
```

你还应该在你的应用程序的 `config/scout.php` 文件中定义 Typesense 集合 schema。集合 schema 描述了可通过 Typesense 搜索的每个字段的数据类型。有关所有可用 schema 选项的更多信息，请查阅 [Typesense 文档](https://typesense.org/docs/latest/api/collections.html#schema-parameters)。

如果你需要在定义 Typesense 集合的 schema 后更改它，可以运行 `scout:flush` 和 `scout:import`，这将删除所有现有的索引数据并重新创建 schema。或者，你可以使用 Typesense 的 API 修改集合的 schema，而不移除任何索引数据。

如果你的可搜索模型是可软删除的，你应该在你的应用程序的 `config/scout.php` 配置文件中为该模型对应的 Typesense schema 定义一个 `__soft_deleted` 字段：

```php
User::class => [
    'collection-schema' => [
        'fields' => [
            // ...
            [
                'name' => '__soft_deleted',
                'type' => 'int32',
                'optional' => true,
            ],
        ],
    ],
],
```

<a name="typesense-embeddings"></a>
#### 嵌入

要启用语义和混合搜索，请在模型的 Typesense 配置中定义一个 `embedding` 设置和向量字段。默认情况下，Scout 使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 生成嵌入：

```php
use App\Models\Article;

'model-settings' => [
    Article::class => [
        'collection-schema' => [
            'fields' => [
                ['name' => 'title', 'type' => 'string'],
                ['name' => 'embedding', 'type' => 'float[]', 'num_dim' => 1536],
            ],
        ],
        'search-parameters' => ['query_by' => 'title'],
        'embedding' => [
            'attribute' => 'embedding',
            'dimensions' => 1536,
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法应返回 Scout 应嵌入的源文本或预计算的嵌入数组：

```php
public function toSearchableEmbedding(): string|array
{
    return $this->title.' '.$this->body;
}
```

<a name="typesense-dynamic-search-parameters"></a>
#### 动态搜索参数

Typesense 允许你在通过 `options` 方法执行搜索操作时动态修改你的[搜索参数](https://typesense.org/docs/latest/api/search.html#search-parameters)：

```php
use App\Models\Todo;

Todo::search('Groceries')->options([
    'query_by' => 'title, description'
])->get();
```

<a name="turbopuffer-configuration"></a>
### Turbopuffer

Turbopuffer 需要为每个模型提供一个 schema 和可搜索属性。请在 `scout` 配置文件中的 `turbopuffer` 配置的 `model-settings` 数组里定义它们：

```php
use App\Models\Article;

'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'status' => ['type' => 'string'],
            ],
        ],
    ],
],
```

分配给 `searchable-attributes` 的数值是相对 BM25 权重。在上面的示例中，文章标题中的匹配贡献的分数是正文中匹配的三倍。

要启用语义和混合搜索，请在模型的配置中添加一个 `embedding` 设置和向量 schema：

```php
'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'embedding' => [
                'attribute' => 'embedding',
                'dimensions' => 1536,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'embedding' => ['type' => '[1536]f32', 'ann' => true],
            ],
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法应返回 Scout 应嵌入的源文本或预计算的嵌入数组。Scout 使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 生成源文本嵌入。

或者，你可以使用 Turbopuffer 的原生嵌入，而无需安装 Laravel AI SDK 或定义 `toSearchableEmbedding` 方法。将嵌入驱动设置为 `turbopuffer`，并在可搜索源属性上配置一个 `embed` schema：

```php
'embedding' => [
    'driver' => 'turbopuffer',
    'attribute' => 'embedding_text',
],

'schema' => [
    // ...
    'embedding_text' => [
        'type' => 'string',
        'embed' => [
            'model' => 'voyage/voyage-4',
            'dimensions' => 1024,
            'attribute' => 'embedding',
        ],
    ],
],
```

源属性必须包含在模型的 `toSearchableArray` 输出中。

<a name="indexing"></a>
## 第三方引擎索引

> [!NOTE]
> 本节描述的索引功能主要与第三方引擎（Algolia、Meilisearch、Typesense 或 Turbopuffer）的使用相关。数据库引擎直接搜索你的数据库表，因此不需要手动管理索引。

<a name="batch-import"></a>
### 批量导入

如果你要将 Scout 安装到现有项目中，你可能已经有一些需要导入到索引中的数据库记录。Scout 提供了一个 `scout:import` Artisan 命令，你可以使用该命令将所有现有记录导入到搜索索引中：

```shell
php artisan scout:import "App\Models\Post"
```

`scout:queue-import` 命令可用于通过[队列任务](/docs/{{version}}/queues)导入所有现有记录：

```shell
php artisan scout:queue-import "App\Models\Post" --chunk=500
```

`flush` 命令可用于从搜索索引中移除某个模型的所有记录：

```shell
php artisan scout:flush "App\Models\Post"
```

<a name="modifying-the-import-query"></a>
#### 修改导入查询

如果你想修改用于检索模型以进行批量导入的查询，可以在模型上定义 `makeAllSearchableUsing` 方法。这是在导入模型之前添加可能需要的任何预加载关系的绝佳位置：

```php
use Illuminate\Database\Eloquent\Builder;

/**
 * Modify the query used to retrieve models when making all of the models searchable.
 */
protected function makeAllSearchableUsing(Builder $query): Builder
{
    return $query->with('author');
}
```

> [!WARNING]
> 当使用队列批量导入模型时，由 `makeAllSearchableUsing` 方法预加载的关系在任务处理时会[被完整地重新检索](/docs/{{version}}/queues#handling-relationships)，因此应用于它们的任何约束都会丢失。如果你需要约束关系，请改为在 [`makeSearchableUsing`](#modifying-records-before-importing) 方法中预加载它，该方法在任务内运行。

<a name="adding-records"></a>
### 添加记录

一旦你将 `Laravel\Scout\Searchable` trait 添加到模型，你只需 `save` 或 `create` 一个模型实例，它就会自动添加到你的搜索索引中。如果你已将 Scout 配置为[使用队列](#queueing)，此操作将在后台由你的队列 worker 执行：

```php
use App\Models\Order;

$order = new Order;

// ...

$order->save();
```

<a name="adding-records-via-query"></a>
#### 通过查询添加记录

如果你想通过 Eloquent 查询将一组模型添加到搜索索引中，可以在 Eloquent 查询上链式调用 `searchable` 方法。`searchable` 方法会[对查询结果进行分块](/docs/{{version}}/eloquent#chunking-results)并将记录添加到你的搜索索引中。同样，如果你已将 Scout 配置为使用队列，所有分块将在后台由你的队列 worker 导入：

```php
use App\Models\Order;

Order::where('price', '>', 100)->searchable();
```

你也可以在 Eloquent 关系实例上调用 `searchable` 方法：

```php
$user->orders()->searchable();
```

或者，如果你内存中已有一组 Eloquent 模型，可以在集合实例上调用 `searchable` 方法，将模型实例添加到其对应的索引中：

```php
$orders->searchable();
```

> [!NOTE]
> `searchable` 方法可以被视为“upsert”操作。换句话说，如果模型记录已在你的索引中，它将被更新。如果它不存在于搜索索引中，它将被添加到索引中。

<a name="updating-records"></a>
### 更新记录

要更新可搜索模型，你只需要更新模型实例的属性并将模型 `save` 到数据库中。Scout 会自动将更改持久化到你的搜索索引中：

```php
use App\Models\Order;

$order = Order::find(1);

// Update the order...

$order->save();
```

你也可以在 Eloquent 查询实例上调用 `searchable` 方法来更新一组模型。如果这些模型不存在于你的搜索索引中，它们将被创建：

```php
Order::where('price', '>', 100)->searchable();
```

如果你想更新某个关系中所有模型的搜索索引记录，可以在关系实例上调用 `searchable`：

```php
$user->orders()->searchable();
```

或者，如果你内存中已有一组 Eloquent 模型，可以在集合实例上调用 `searchable` 方法，以更新其对应索引中的模型实例：

```php
$orders->searchable();
```

<a name="modifying-records-before-importing"></a>
#### 导入前修改记录

有时你可能需要在模型被设为可搜索之前准备模型集合。例如，你可能希望预加载一个关系，以便关系数据可以高效地添加到搜索索引中。要完成此操作，请在相应的模型上定义 `makeSearchableUsing` 方法：

```php
use Illuminate\Database\Eloquent\Collection;

/**
 * Modify the collection of models being made searchable.
 */
public function makeSearchableUsing(Collection $models): Collection
{
    return $models->load('author');
}
```

<a name="conditionally-updating-the-search-index"></a>
#### 有条件地更新搜索索引

默认情况下，无论修改了哪些属性，Scout 都会重新索引已更新的模型。如果你想自定义此行为，可以在模型上定义 `searchIndexShouldBeUpdated` 方法：

```php
/**
 * Determine if the search index should be updated.
 */
public function searchIndexShouldBeUpdated(): bool
{
    return $this->wasRecentlyCreated || $this->wasChanged(['title', 'body']);
}
```

<a name="removing-records"></a>
### 移除记录

要从索引中移除记录，你只需从数据库中 `delete` 模型。即使你使用的是[软删除](/docs/{{version}}/eloquent#soft-deleting)模型，也可以这样做：

```php
use App\Models\Order;

$order = Order::find(1);

$order->delete();
```

如果你不想在删除记录之前检索模型，可以在 Eloquent 查询实例上使用 `unsearchable` 方法：

```php
Order::where('price', '>', 100)->unsearchable();
```

如果你想移除某个关系中所有模型的搜索索引记录，可以在关系实例上调用 `unsearchable`：

```php
$user->orders()->unsearchable();
```

或者，如果你内存中已有一组 Eloquent 模型，可以在集合实例上调用 `unsearchable` 方法，以从其对应索引中移除模型实例：

```php
$orders->unsearchable();
```

要从其对应索引中移除所有模型记录，可以调用 `removeAllFromSearch` 方法：

```php
Order::removeAllFromSearch();
```

<a name="pausing-indexing"></a>
### 暂停索引

有时你可能需要对模型执行一批 Eloquent 操作，而不将模型数据同步到搜索索引中。你可以使用 `withoutSyncingToSearch` 方法来实现此目的。该方法接受一个闭包，该闭包会被立即执行。闭包内发生的任何模型操作都不会同步到模型的索引中：

```php
use App\Models\Order;

Order::withoutSyncingToSearch(function () {
    // Perform model actions...
});
```

<a name="conditionally-searchable-model-instances"></a>
### 有条件可搜索的模型实例

有时你可能只需要在特定条件下使模型可搜索。例如，假设你有一个 `App\Models\Post` 模型，它可能处于两种状态之一：“draft”和“published”。你可能只想允许“published”的文章可搜索。要完成此操作，可以在模型上定义 `shouldBeSearchable` 方法：

```php
/**
 * Determine if the model should be searchable.
 */
public function shouldBeSearchable(): bool
{
    return $this->isPublished();
}
```

`shouldBeSearchable` 方法仅在通过 `save` 和 `create` 方法、查询或关系操作模型时应用。使用 `searchable` 方法直接将模型或集合设为可搜索将覆盖 `shouldBeSearchable` 方法的结果。

> [!WARNING]
> 使用 Scout 的“database”引擎时，`shouldBeSearchable` 方法不适用，因为所有可搜索数据始终存储在数据库中。要在使用数据库引擎时实现类似行为，你应该改用 [where 子句](#where-clauses)。

<a name="searching"></a>
## 搜索

你可以使用 `search` 方法开始搜索模型。search 方法接受一个字符串，用于搜索你的模型。然后，你应该将 `get` 方法链式调用到搜索查询上，以检索与给定搜索查询匹配的 Eloquent 模型：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->get();
```

由于 Scout 搜索返回的是一个 Eloquent 模型集合，你甚至可以直接从路由或控制器返回结果，它们将自动转换为 JSON：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/search', function (Request $request) {
    return Order::search($request->search)->get();
});
```

如果你想在搜索结果转换为 Eloquent 模型之前获取原始搜索结果，可以使用 `raw` 方法：

```php
$orders = Order::search('Star Trek')->raw();
```

<a name="semantic-search"></a>
### 语义搜索

数据库、Meilisearch、Typesense 和 Turbopuffer 引擎支持语义搜索，它根据查询的含义来匹配记录。当 Scout 生成嵌入时，语义搜索和混合搜索需要 [Laravel AI SDK](/docs/{{version}}/ai-sdk)。[Typesense 的原生嵌入](#typesense-embeddings)、[Turbopuffer 的原生嵌入](#turbopuffer-configuration)以及预计算的查询向量不需要 Laravel AI SDK。

为所选引擎配置嵌入后，在搜索查询上调用 `semantic` 方法：

```php
$articles = Article::search('staying cool in the summer')
    ->semantic()
    ->get();
```

如果所选引擎支持，你可以提供最小相似度阈值：

```php
$articles = Article::search('renewable energy storage')
    ->semantic(minSimilarity: 0.6)
    ->get();
```

要结合全文搜索和语义搜索，请使用 `hybrid` 方法。其前两个参数控制文本结果和语义结果的相对权重：

```php
$articles = Article::search('renewable energy storage')
    ->hybrid(textWeight: 1, semanticWeight: 2)
    ->get();
```

<a name="custom-indexes"></a>
#### 自定义索引

使用第三方引擎搜索时，搜索查询通常会在模型 [searchableAs](#configuring-model-indexes) 方法指定的索引上执行。但是，你可以使用 `within` 方法指定应改为搜索的自定义索引：

```php
$orders = Order::search('Star Trek')
    ->within('tv_shows_popularity_desc')
    ->get();
```

<a name="where-clauses"></a>
### Where 子句

Scout 允许你为搜索查询添加“where”子句。例如，基本的相等性检查对于按所有者 ID 对搜索查询进行作用域限定很有用：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->where('user_id', 1)->get();
```

你也可以使用 `=`、`!=`、`<`、`>`、`>=`、`<=` 比较运算符来构建更高级的查询：

```php
Order::search('Star Trek')
  ->where('status', '=', 'completed')
  ->where('is_refunded', '!=', true)
  ->where('total_price', '>', 100)
  ->where('shipping_cost', '<', 20)
  ->where('discount_percent', '>=', 10)
  ->where('item_count', '<=', 5)
  ->get();
```

此外，`whereIn` 方法可用于验证给定列的值是否包含在给定数组中：

```php
$orders = Order::search('Star Trek')->whereIn(
    'status', ['open', 'paid']
)->get();
```

`whereNotIn` 方法验证给定列的值不包含在给定数组中：

```php
$orders = Order::search('Star Trek')->whereNotIn(
    'status', ['closed']
)->get();
```

> [!WARNING]
> 如果你的应用程序使用 Meilisearch，在利用 Scout 的“where”子句之前，你必须配置你应用程序的[可过滤属性](#meilisearch-index-settings)。

<a name="customizing-the-eloquent-results-query"></a>
#### 自定义 Eloquent 结果查询

在 Scout 从你的应用程序的搜索引擎检索到匹配的 Eloquent 模型列表后，Eloquent 用于按其主键检索所有匹配的模型。你可以通过调用 `query` 方法来自定义此查询。`query` 方法接受一个闭包，该闭包将接收 Eloquent 查询构造器实例作为参数：

```php
use App\Models\Order;
use Illuminate\Database\Eloquent\Builder;

$orders = Order::search('Star Trek')
    ->query(fn (Builder $query) => $query->with('invoices'))
    ->get();
```

使用第三方引擎时，此回调会在相关模型已经从搜索引擎检索出来之后被调用，因此它不应用于“过滤”结果——请改用 [Scout where 子句](#where-clauses)。但是，当使用数据库引擎时，`query` 方法的约束会直接应用于数据库查询，因此你也可以将其用于过滤。

<a name="pagination"></a>
### 分页

除了检索模型集合外，你还可以使用 `paginate` 方法对搜索结果进行分页。该方法将返回一个 `Illuminate\Pagination\LengthAwarePaginator` 实例，就像你[对传统 Eloquent 查询进行分页](/docs/{{version}}/pagination)一样：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->paginate();
```

你可以通过将数量作为第一个参数传递给 `paginate` 方法来指定每页检索多少个模型：

```php
$orders = Order::search('Star Trek')->paginate(15);
```

使用数据库引擎时，你还可以使用 `simplePaginate` 方法。与 `paginate` 检索匹配记录总数以便显示页码不同，`simplePaginate` 只确定当前页之后是否还有更多结果——这使其在只需要“上一页”和“下一页”链接的大型数据集上更高效：

```php
$orders = Order::search('Star Trek')->simplePaginate(15);
```

检索到结果后，你可以使用 [Blade](/docs/{{version}}/blade) 显示结果并渲染页面链接，就像你对传统 Eloquent 查询进行分页一样：

```html
<div class="container">
    @foreach ($orders as $order)
        {{ $order->price }}
    @endforeach
</div>

{{ $orders->links() }}
```

当然，如果你想以 JSON 形式检索分页结果，可以直接从路由或控制器返回分页器实例：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    return Order::search($request->input('query'))->paginate(15);
});
```

> [!WARNING]
> 由于搜索引擎不了解你的 Eloquent 模型的全局作用域定义，在使用 Scout 分页的应用程序中不应使用全局作用域。或者，你应该在通过 Scout 搜索时重新创建全局作用域的约束。

<a name="soft-deleting"></a>
### 软删除

如果你的已索引模型[启用了软删除](/docs/{{version}}/eloquent#soft-deleting)并且你需要搜索软删除的模型，请将 `config/scout.php` 配置文件的 `soft_delete` 选项设置为 `true`：

```php
'soft_delete' => true,
```

当此配置选项为 `true` 时，Scout 不会从搜索索引中移除软删除的模型。相反，它会在已索引的记录上设置一个隐藏的 `__soft_deleted` 属性。然后，你可以在搜索时使用 `withTrashed` 或 `onlyTrashed` 方法检索软删除的记录：

```php
use App\Models\Order;

// Include trashed records when retrieving results...
$orders = Order::search('Star Trek')->withTrashed()->get();

// Only include trashed records when retrieving results...
$orders = Order::search('Star Trek')->onlyTrashed()->get();
```

> [!NOTE]
> 当软删除的模型使用 `forceDelete` 被永久删除时，Scout 会自动将其从搜索索引中移除。

<a name="customizing-engine-searches"></a>
### 自定义引擎搜索

如果你需要对引擎的搜索行为进行高级自定义，可以将闭包作为第二个参数传递给 `search` 方法。例如，你可以使用此回调在搜索查询传递给 Algolia 之前向搜索选项中添加地理位置数据：

```php
use Algolia\AlgoliaSearch\SearchIndex;
use App\Models\Order;

Order::search(
    'Star Trek',
    function (SearchIndex $algolia, string $query, array $options) {
        $options['body']['query']['bool']['filter']['geo_distance'] = [
            'distance' => '1000km',
            'location' => ['lat' => 36, 'lon' => 111],
        ];

        return $algolia->search($query, $options);
    }
)->get();
```

<a name="custom-engines"></a>
## 自定义引擎

<a name="writing-the-engine"></a>
#### 编写引擎

如果 Scout 内置的搜索引擎之一不符合你的需求，你可以编写自己的自定义引擎并将其注册到 Scout。你的引擎应继承 `Laravel\Scout\Engines\Engine` 抽象类。该抽象类包含你的自定义引擎必须实现的八个方法：

```php
use Laravel\Scout\Builder;

abstract public function update($models);
abstract public function delete($models);
abstract public function search(Builder $builder);
abstract public function paginate(Builder $builder, $perPage, $page);
abstract public function mapIds($results);
abstract public function map(Builder $builder, $results, $model);
abstract public function getTotalCount($results);
abstract public function flush($model);
```

你可能会发现查看 `Laravel\Scout\Engines\AlgoliaEngine` 类中这些方法的实现很有帮助。该类将为你学习如何在你自己的引擎中实现这些方法提供一个良好的起点。

<a name="registering-the-engine"></a>
#### 注册引擎

编写自定义引擎后，你可以使用 Scout 引擎管理器的 `extend` 方法将其注册到 Scout。Scout 的引擎管理器可以从 Laravel 服务容器中解析。你应该在 `App\Providers\AppServiceProvider` 类的 `boot` 方法或你的应用程序使用的任何其他服务提供者中调用 `extend` 方法：

```php
use App\ScoutExtensions\MySqlSearchEngine;
use Laravel\Scout\EngineManager;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    resolve(EngineManager::class)->extend('mysql', function () {
        return new MySqlSearchEngine;
    });
}
```

引擎注册后，你可以在你的应用程序的 `config/scout.php` 配置文件中将其指定为默认的 Scout `driver`：

```php
'driver' => 'mysql',
```
