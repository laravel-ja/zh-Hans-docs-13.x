# 搜索

- [简介](#introduction)
    - [全文搜索](#introduction-full-text-search)
    - [语义 / 向量搜索](#introduction-semantic-vector-search)
    - [重排序](#introduction-reranking)
    - [Scout 搜索引擎](#introduction-scout-search-engines)
- [全文搜索](#full-text-search)
    - [添加全文索引](#adding-full-text-indexes)
    - [运行全文查询](#running-full-text-queries)
- [语义 / 向量搜索](#semantic-vector-search)
    - [生成嵌入](#generating-embeddings)
    - [存储和索引向量](#storing-and-indexing-vectors)
    - [按相似度查询](#querying-by-similarity)
- [重排序结果](#reranking-results)
- [Laravel Scout](#laravel-scout)
    - [数据库引擎](#database-engine)
    - [第三方引擎](#third-party-engines)
- [组合使用这些技术](#combining-techniques)

<a name="introduction"></a>
## 简介

几乎每个应用程序都需要搜索。无论你的用户是在知识库中搜索相关文章、浏览产品目录，还是针对文档语料库提出自然语言问题，Laravel 都提供了内置工具来处理这些场景——而且你通常不需要任何外部服务就能实现。

大多数应用程序会发现，Laravel 提供的内置数据库驱动选项已经绰绰有余——只有当你需要在超大规模场景下的分面过滤或地理搜索等功能时，才需要外部搜索服务。

<a name="introduction-full-text-search"></a>
#### 全文搜索

当你需要按关键词相关性进行排序时——即数据库根据结果与搜索词的匹配程度对结果进行评分和排序——Laravel 的 `whereFullText` 查询构造器方法会利用 MariaDB、MySQL 和 PostgreSQL 上的原生全文索引。全文搜索能够理解词边界和词干提取，因此搜索 "running" 可以匹配包含 "run" 的记录。无需任何外部服务。

<a name="introduction-semantic-vector-search"></a>
#### 语义 / 向量搜索

对于按*含义*而非精确关键词匹配结果的 AI 驱动语义搜索，`whereVectorSimilarTo` 查询构造器方法会使用存储在 PostgreSQL（配合 `pgvector` 扩展）或 MariaDB 中的向量嵌入。例如，搜索 "best wineries in Napa Valley" 可以找出标题为 "Top Vineyards to Visit" 的文章——尽管两者的词语完全没有重叠。向量搜索需要安装了 `pgvector` 扩展的 PostgreSQL 或 MariaDB 11.7 及更高版本，以及 [Laravel AI SDK](/docs/{{version}}/ai-sdk)。

<a name="introduction-reranking"></a>
#### 重排序

Laravel 的 [AI SDK](/docs/{{version}}/ai-sdk) 提供了重排序能力，它使用 AI 模型根据结果与查询的语义相关性对任意一组结果重新排序。作为全文搜索这类快速初步检索之后的第二阶段，重排序尤为强大——让你同时获得速度和语义准确性。

<a name="introduction-scout-search-engines"></a>
#### Laravel Scout 搜索

对于希望拥有一个能自动保持搜索索引与 Eloquent 模型同步的 `Searchable` trait 的应用程序，[Laravel Scout](/docs/{{version}}/scout) 既提供了内置的数据库引擎，也提供了用于 Algolia、Meilisearch、Typesense 和 Turbopuffer 等第三方服务的驱动程序。

<a name="full-text-search"></a>
## 全文搜索

虽然 `LIKE` 查询在简单的子字符串匹配上表现良好，但它们并不理解语言。对 "running" 的 `LIKE` 搜索找不到包含 "run" 的记录，而且结果不会按相关性排序——它们只是按数据库找到的任意顺序返回。全文搜索通过使用能够理解词边界、词干提取和相关度评分的专用索引解决了这两个问题，让数据库可以先返回最相关的结果。

MariaDB、MySQL 和 PostgreSQL 内置了快速的全文搜索——无需任何外部搜索服务。你只需为想要搜索的列添加全文索引，然后使用 `whereFullText` 查询构造器方法对它们进行搜索。

> [!WARNING]
> 目前 MariaDB、MySQL 和 PostgreSQL 支持全文搜索。

<a name="adding-full-text-indexes"></a>
### 添加全文索引

要使用全文搜索，首先为想要搜索的列添加全文索引。你可以将索引添加到单个列，也可以传入列数组来创建能同时跨多个字段进行搜索的复合索引：

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();

    $table->fullText(['title', 'body']);
});
```

在 PostgreSQL 上，你可以为索引指定语言配置，它控制词语的词干提取方式：

```php
$table->fullText('body')->language('english');
```

有关创建索引的更多信息，请查阅 [迁移文档](/docs/{{version}}/migrations#available-index-types)。

<a name="running-full-text-queries"></a>
### 运行全文查询

索引就绪后，使用 `whereFullText` 查询构造器方法对其进行搜索。Laravel 会为你的数据库驱动程序生成相应的 SQL——例如 MariaDB 和 MySQL 上的 `MATCH(...) AGAINST(...)`，以及 PostgreSQL 上的 `to_tsvector(...) @@ plainto_tsquery(...)`：

```php
$articles = Article::whereFullText('body', 'web developer')->get();
```

使用 MariaDB 和 MySQL 时，结果会自动按相关性得分排序。在 PostgreSQL 上，`whereFullText` 会筛选出匹配的记录，但不会按相关性对它们排序——如果你需要在 PostgreSQL 上自动按相关性排序，可以考虑使用 [Scout 的数据库引擎](#database-engine)，它会为你处理这一点。

如果你跨多个列创建了复合全文索引，可以通过将相同的列数组传入 `whereFullText` 来搜索所有这些列：

```php
$articles = Article::whereFullText(
    ['title', 'body'], 'web developer'
)->get();
```

`orWhereFullText` 方法可用于将全文搜索子句作为 "or" 条件添加。完整细节请查阅 [查询构造器文档](/docs/{{version}}/queries#full-text-where-clauses)。

<a name="semantic-vector-search"></a>
## 语义 / 向量搜索

全文搜索依赖于匹配关键词——查询中的词语必须以某种形式出现在数据中。语义搜索采用了根本不同的方法：它使用 AI 生成的向量嵌入将文本的*含义*表示为数字数组，然后找出含义与查询最相似的结果。例如，搜索 "best wineries in Napa Valley" 可以找出标题为 "Top Vineyards to Visit" 的文章——尽管两者的词语完全没有重叠。

向量搜索的基本工作流程是：为每条内容生成一个嵌入（数字数组）并将其与数据一起存储，然后在搜索时为用户查询生成一个嵌入，并找出在向量空间中与其最接近的已存储嵌入。

> [!NOTE]
> 向量搜索需要 [Laravel AI SDK](/docs/{{version}}/ai-sdk)，并得到 PostgreSQL（需要 `pgvector` 扩展）、MariaDB 11.7 及更高版本以及 MongoDB（需要 [Laravel MongoDB 软件包](https://laravel.com/docs/13.x/mongodb)）的支持。[Laravel Cloud](https://laravel.com/cloud) 上的所有 Postgres 数据库都已安装 `pgvector`。

<a name="generating-embeddings"></a>
### 生成嵌入

嵌入是一个高维数字数组（通常包含数百或数千个数字），它表示一段文本的语义含义。你可以使用 `toEmbeddings` 方法为字符串生成嵌入，该方法由 Laravel 的 `Stringable` 类提供：

```php
use Illuminate\Support\Str;

$embedding = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

要一次为多个输入生成嵌入——这比逐个生成更高效，因为只需向嵌入服务提供者发出一次 API 调用——请使用 `Embeddings` 类：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

有关配置嵌入服务提供者、自定义维度和缓存的更多细节，请查阅 [AI SDK 文档](/docs/{{version}}/ai-sdk#embeddings)。

<a name="storing-and-indexing-vectors"></a>
### 存储和索引向量

要存储向量嵌入，请在迁移中定义一个 `vector` 列，并指定与你的嵌入服务提供者输出相匹配的维度数量（例如 OpenAI 的 `text-embedding-3-small` 模型为 1536）。你还应对该列调用 `index` 来创建 HNSW（Hierarchical Navigable Small World，分层可导航小世界）索引，它能极大地加快大型数据集上的相似度搜索：

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536)->index();
    $table->timestamps();
});
```

`Schema::ensureVectorExtensionExists` 方法会在创建表之前确保你的 PostgreSQL 数据库已启用 `pgvector` 扩展。

在你的 Eloquent 模型上，使用 `AsVector` 类型转换，让 Laravel 自动处理 PHP 数组与数据库向量格式之间的转换：

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

有关向量列和索引的更多细节，请查阅 [迁移文档](/docs/{{version}}/migrations#available-column-types)。

<a name="querying-by-similarity"></a>
### 按相似度查询

为内容存储嵌入后，你可以使用 `whereVectorSimilarTo` 方法搜索相似的记录。该方法使用余弦相似度将给定的嵌入与已存储的向量进行比较，过滤掉低于 `minSimilarity` 阈值的结果，并自动按相关性对结果排序——最相似的记录排在前面。阈值应为 `0.0` 与 `1.0` 之间的值，其中 `1.0` 表示向量完全相同：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

为了方便起见，当传入的是普通字符串而非嵌入数组时，Laravel 会使用你配置的嵌入服务提供者自动为你生成嵌入。这意味着你可以直接传入用户的搜索查询，而无需先手动将其转换为嵌入：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

如需对向量查询进行更底层的控制，还可以使用 `whereVectorDistanceLessThan`、`selectVectorDistance` 和 `orderByVectorDistance` 方法。这些方法让你可以直接处理距离值而非相似度得分、选择将计算出的距离作为结果中的列，或手动控制排序。完整细节请查阅 [查询构造器文档](/docs/{{version}}/queries#vector-similarity-clauses) 和 [AI SDK 文档](/docs/{{version}}/ai-sdk#querying-embeddings)。

<a name="reranking-results"></a>
## 重排序结果

重排序是一种技术，AI 模型会根据每个结果与给定查询的语义相关程度对一组结果重新排序。与需要预先计算并存储嵌入的向量搜索不同，重排序可作用于任何文本集合——它以原始内容和查询作为输入，返回按相关性排序的项。

作为快速初步检索之后的第二阶段，重排序尤其强大。例如，你可以使用全文搜索快速将数千条记录缩小为前 50 个候选，然后使用重排序将最相关的结果排在最前面。这种 "先检索再重排序" 的模式让你同时获得速度和语义准确性。

你可以使用 `Reranking` 类对字符串数组进行重排序：

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

$response->first()->document; // "Laravel is a PHP web application framework."
```

Laravel 集合也有一个 `rerank` 宏，它接受字段名（或闭包）和查询，使得对 Eloquent 结果进行重排序变得简单：

```php
$articles = Article::all()
    ->rerank('body', 'Laravel tutorials');
```

有关配置重排序提供者和可用选项的完整细节，请查阅 [AI SDK 文档](/docs/{{version}}/ai-sdk#reranking)。

<a name="laravel-scout"></a>
## Laravel Scout

上面介绍的搜索技术都是你在代码中直接调用的查询构造器方法。[Laravel Scout](/docs/{{version}}/scout) 采用了不同的方式：它提供了一个 `Searchable` trait，你将其添加到 Eloquent 模型中，Scout 便会在记录被创建、更新和删除时自动保持搜索索引同步。当你希望模型始终可搜索而无需手动管理索引更新时，这尤其方便。

<a name="database-engine"></a>
### 数据库引擎

Scout 内置的数据库引擎会针对你现有的数据库执行全文搜索和 `LIKE` 搜索——无需外部服务或额外的基础设施。只需将 `Searchable` trait 添加到模型，并定义一个 `toSearchableArray` 方法来返回你希望可搜索的列。

你可以使用 PHP 属性来控制每一列的搜索策略。`SearchUsingFullText` 将使用数据库的全文索引，`SearchUsingPrefix` 只从字符串开头进行匹配（`example%`），而任何没有属性的列使用默认的 `LIKE` 策略，两侧都带通配符（`%example%`）：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;
use Laravel\Scout\Searchable;

class Article extends Model
{
    use Searchable;

    #[SearchUsingPrefix(['id'])]
    #[SearchUsingFullText(['title', 'body'])]
    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
        ];
    }
}
```

> [!WARNING]
> 在指定某列应使用全文查询约束之前，请确保该列已创建 [全文索引](/docs/{{version}}/migrations#available-index-types)。

添加 trait 后，你可以使用 Scout 的 `search` 方法搜索模型。Scout 的数据库引擎会自动按相关性对结果排序，即使在 PostgreSQL 上也是如此：

```php
$articles = Article::search('Laravel')->get();
```

当你的搜索需求适中，并且希望获得 Scout 自动同步索引的便利而无需部署外部服务时，数据库引擎是一个很好的选择。它能很好地处理最常见的搜索用例，包括过滤、分页和软删除记录的处理。完整细节请查阅 [Scout 文档](/docs/{{version}}/scout#database-engine)。

在 PostgreSQL 上，Scout 还支持使用存储的 `tsvector` 列和 `pg_trgm` 扩展的[加权全文搜索和错别字容忍](/docs/{{version}}/scout#postgresql-full-text-search)。

<a name="third-party-engines"></a>
### 第三方引擎

Scout 还支持第三方搜索引擎，例如 [Algolia](https://www.algolia.com/)、[Meilisearch](https://www.meilisearch.com) 和 [Typesense](https://typesense.org)。这些专用的搜索服务提供错别字容忍、分面过滤、地理搜索和自定义排序规则等高级功能——在超大规模场景下，或需要高度完善的边输入边搜索体验时，这些功能变得很重要。

由于 Scout 为其所有驱动程序提供了统一的 API，日后从数据库引擎切换到第三方引擎所需的代码改动非常少。你可以先使用数据库引擎，只有在应用程序的需求超出数据库所能提供的范围时，再迁移到第三方服务。

有关配置第三方引擎的完整细节，请查阅 [Scout 文档](/docs/{{version}}/scout)。

> [!NOTE]
> 许多应用程序永远不需要外部搜索引擎。本页介绍的内置技术涵盖了绝大多数用例。

<a name="combining-techniques"></a>
## 组合使用这些技术

本页介绍的搜索技术并非互斥——将它们组合起来往往能获得最佳结果。下面是演示这些工具如何协同工作的两个常见模式。

**全文检索 + 重排序**

使用全文搜索快速将大型数据集缩小为一个候选集，然后应用重排序按语义相关性对这些候选排序。这样既能获得数据库原生全文搜索的速度，又能获得 AI 驱动相关性评分的准确性：

```php
$articles = Article::query()
    ->whereFullText('body', $request->input('query'))
    ->limit(50)
    ->get()
    ->rerank('body', $request->input('query'), limit: 10);
```

**向量搜索 + 传统过滤器**

将向量相似度与标准的 `where` 子句结合，可将语义搜索限定在记录的子集范围内。当你希望进行基于含义的搜索，但又需要按所有权、分类或任何其他属性限制结果时，这很有用：

```php
$documents = Document::query()
    ->where('team_id', $user->team_id)
    ->whereVectorSimilarTo('embedding', $request->input('query'))
    ->limit(10)
    ->get();
```
