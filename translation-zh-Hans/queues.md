# 队列

- [简介](#introduction)
    - [连接与队列的区别](#connections-vs-queues)
    - [驱动说明与先决条件](#driver-prerequisites)
- [创建任务](#creating-jobs)
    - [生成任务类](#generating-job-classes)
    - [类结构](#class-structure)
    - [唯一任务](#unique-jobs)
    - [防抖任务](#debounced-jobs)
    - [加密任务](#encrypted-jobs)
- [任务中间件](#job-middleware)
    - [速率限制](#rate-limiting)
    - [防止任务重叠](#preventing-job-overlaps)
    - [节流异常](#throttling-exceptions)
    - [释放任务](#releasing-jobs)
    - [跳过任务](#skipping-jobs)
- [分发任务](#dispatching-jobs)
    - [延迟分发](#delayed-dispatching)
    - [同步分发](#synchronous-dispatching)
    - [批量分发](#bulk-dispatching)
    - [分发前准备任务](#preparing-jobs-before-dispatch)
    - [任务与数据库事务](#jobs-and-database-transactions)
    - [任务链](#job-chaining)
    - [自定义队列与连接](#customizing-the-queue-and-connection)
    - [指定最大任务尝试次数/超时值](#max-job-attempts-and-timeout)
    - [SQS FIFO 与公平队列](#sqs-fifo-and-fair-queues)
    - [队列故障转移](#queue-failover)
    - [错误处理](#error-handling)
- [任务批处理](#job-batching)
    - [定义可批处理任务](#defining-batchable-jobs)
    - [分发批次](#dispatching-batches)
    - [链与批次](#chains-and-batches)
    - [向批次添加任务](#adding-jobs-to-batches)
    - [检查批次](#inspecting-batches)
    - [取消批次](#cancelling-batches)
    - [批次失败](#batch-failures)
    - [修剪批次](#pruning-batches)
    - [将批次存储在 DynamoDB 中](#storing-batches-in-dynamodb)
- [将闭包加入队列](#queueing-closures)
- [运行队列 worker](#running-the-queue-worker)
    - [`queue:work` 命令](#the-queue-work-command)
    - [队列优先级](#queue-priorities)
    - [队列 worker 与部署](#queue-workers-and-deployment)
    - [响应 worker 信号](#reacting-to-worker-signals)
    - [任务过期与超时](#job-expirations-and-timeouts)
    - [暂停与恢复队列 worker](#pausing-and-resuming-queue-workers)
- [Supervisor 配置](#supervisor-configuration)
- [处理失败任务](#dealing-with-failed-jobs)
    - [失败任务后的清理](#cleaning-up-after-failed-jobs)
    - [重试失败任务](#retrying-failed-jobs)
    - [忽略缺失的模型](#ignoring-missing-models)
    - [修剪失败任务](#pruning-failed-jobs)
    - [将失败任务存储在 DynamoDB 中](#storing-failed-jobs-in-dynamodb)
    - [禁用失败任务存储](#disabling-failed-job-storage)
    - [失败任务事件](#failed-job-events)
- [清空队列中的任务](#clearing-jobs-from-queues)
- [监控队列](#monitoring-your-queues)
- [测试](#testing)
    - [伪造部分任务](#faking-a-subset-of-jobs)
    - [测试任务链](#testing-job-chains)
    - [测试任务批次](#testing-job-batches)
    - [测试任务/队列交互](#testing-job-queue-interactions)
- [任务事件](#job-events)

<a name="introduction"></a>
## 简介

在构建 Web 应用程序时，你可能会有一些耗时过长的任务（例如解析并存储上传的 CSV 文件），无法在典型的 Web 请求期间完成。好在 Laravel 允许你轻松创建可在后台处理的队列任务。通过将耗时的任务移至队列，你的应用程序可以极快地响应 Web 请求，并为你的客户提供更好的用户体验。

Laravel 队列为多种不同的队列后端提供了统一的队列 API，例如 [Amazon SQS](https://aws.amazon.com/sqs/)、[Redis](https://redis.io) 甚至关系型数据库。

Laravel 的队列配置选项存储在应用程序的 `config/queue.php` 配置文件中。在该文件里，你可以找到框架内置的每个队列驱动的连接配置，包括 database、[Amazon SQS](https://aws.amazon.com/sqs/)、[Redis](https://redis.io) 和 [Beanstalkd](https://beanstalkd.github.io/) 驱动，以及一个会立即执行任务的同步驱动（用于开发或测试期间）。此外还包括一个会丢弃队列任务的 `null` 队列驱动。

> [!NOTE]
> Laravel Horizon 是为基于 Redis 的队列提供的一个精美仪表板和配置系统。请查阅完整的 [Horizon 文档](/docs/{{version}}/horizon) 了解更多信息。

<a name="connections-vs-queues"></a>
### 连接与队列的区别

在开始使用 Laravel 队列之前，理解“连接”与“队列”之间的区别非常重要。在 `config/queue.php` 配置文件中，有一个 `connections` 配置数组。该选项定义了到后端队列服务（如 Amazon SQS、Beanstalk 或 Redis）的连接。不过，任意给定的队列连接都可以拥有多个“队列”，这些“队列”可以看作是排队任务的不同堆栈或堆。

请注意，`queue` 配置文件中的每个连接配置示例都包含一个 `queue` 属性。这是当任务被发送到某个连接时默认分发到的队列。换言之，如果你分发任务时没有显式指定应将其分发到哪个队列，该任务将被放入连接配置的 `queue` 属性所定义的队列中：

```php
use App\Jobs\ProcessPodcast;

// This job is sent to the default connection's default queue...
ProcessPodcast::dispatch();

// This job is sent to the default connection's "emails" queue...
ProcessPodcast::dispatch()->onQueue('emails');
```

某些应用程序可能永远不需要将任务推入多个队列，而是更倾向于使用一个简单的队列。然而，对于希望按优先级划分或分段处理任务的应用程序，将任务推入多个队列尤其有用，因为 Laravel 队列 worker 允许你按优先级指定它应处理哪些队列。例如，如果你将任务推入 `high` 队列，就可以运行一个为这些任务赋予更高处理优先级的 worker：

```shell
php artisan queue:work --queue=high,default
```

<a name="driver-prerequisites"></a>
### 驱动说明与先决条件

<a name="database"></a>
#### 数据库

要使用 `database` 队列驱动，你需要一个用于存放任务的数据库表。通常，这已包含在 Laravel 默认的 `0001_01_01_000002_create_jobs_table.php` [数据库迁移](/docs/{{version}}/migrations) 中；不过，如果你的应用程序不包含此迁移，可以使用 `make:queue-table` Artisan 命令来创建它：

```shell
php artisan make:queue-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

要使用 `redis` 队列驱动，你应在 `config/database.php` 配置文件中配置一个 Redis 数据库连接。

如果你的应用程序的多个实例共享一个 Redis 服务器，每个实例都应使用各自独立的 [键前缀](/docs/{{version}}/redis#key-prefixes) 或 Redis 数据库。否则，一个实例的队列 worker 可能会处理另一个实例分发的任务。

> [!WARNING]
> `redis` 队列驱动不支持 `serializer` 和 `compression` Redis 选项。

<a name="redis-cluster"></a>
##### Redis 集群

如果你的 Redis 队列连接使用 [Redis 集群](https://redis.io/docs/latest/operate/rs/databases/durability-ha/clustering)，则队列名称必须包含 [键哈希标签](https://redis.io/docs/latest/develop/using-commands/keyspace/#hashtags)。这是确保给定队列的所有 Redis 键都放入同一个哈希槽所必需的：

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', '{default}'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => null,
    'after_commit' => false,
],
```

<a name="blocking"></a>
##### 阻塞

使用 Redis 队列时，你可以使用 `block_for` 配置选项来指定驱动在遍历 worker 循环并重新轮询 Redis 数据库之前应等待任务变为可用的时长。

根据队列负载调整此值可能比持续轮询 Redis 数据库以获取新任务更高效。例如，你可以将值设为 `5`，表示驱动应阻塞五秒并等待任务可用：

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', 'default'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => 5,
    'after_commit' => false,
],
```

> [!WARNING]
> 将 `block_for` 设置为 `0` 会导致队列 worker 无限期阻塞，直到有任务可用。这还会导致 `SIGTERM` 等信号直到下一个任务处理完毕后才被处理。

<a name="sqs-overflow-storage"></a>
#### SQS 溢出存储

Amazon SQS 限制了队列消息载荷的最大大小。如果你需要分发载荷可能超过此限制的任务，可以配置 Laravel 将超大的 SQS 载荷存储在缓存存储中，并改为通过 SQS 发送一个指针。要启用此功能，请将 `overflow` 数组添加到 SQS 队列连接配置中：

```php
'sqs' => [
    'driver' => 'sqs',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
    'queue' => env('SQS_QUEUE', 'default'),
    'suffix' => env('SQS_SUFFIX'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'after_commit' => false,
    'overflow' => [
        'enabled' => env('SQS_OVERFLOW_ENABLED', false),
        'store' => env('SQS_OVERFLOW_STORE'),
        'always' => false,
        'delete_after_processing' => true,
        'flush_on_clear' => env('SQS_OVERFLOW_FLUSH_ON_CLEAR', false),
    ],
],
```

启用溢出存储后，Laravel 会将至少 1 MB 的载荷存储到已配置的缓存存储中。如果 `always` 选项为 `true`，则无论大小如何，每个 SQS 载荷都会存储到缓存存储中。由于队列任务在处理时需要从缓存存储中检索其载荷，你应选择一个能够在 worker 处理完之前保留这些载荷的存储。默认情况下，已存储的载荷在对应任务成功处理并从 SQS 中删除后会被删除。

如果 `flush_on_clear` 选项为 `true`，则当 `queue:clear` 命令清空 SQS 队列时，已配置的溢出缓存存储会被清空。由于清空缓存存储可能会移除该存储中的所有项，因此在启用此选项时，你应配置 SQS 溢出存储使用专用的缓存存储。

<a name="other-driver-prerequisites"></a>
#### 其他驱动先决条件

以下列出的队列驱动需要以下依赖项。这些依赖项可以通过 Composer 包管理器安装：

<div class="content-list" markdown="1">

- Amazon SQS: `aws/aws-sdk-php ~3.0`
- Beanstalkd: `pda/pheanstalk ^7.0|^8.0`
- Redis: `predis/predis ~3.0` 或 phpredis PHP 扩展
- [MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/): `mongodb/laravel-mongodb`

</div>

<a name="creating-jobs"></a>
## 创建任务

<a name="generating-job-classes"></a>
### 生成任务类

默认情况下，应用程序中所有可队列化的任务都存储在 `app/Jobs` 目录中。如果 `app/Jobs` 目录不存在，运行 `make:job` Artisan 命令时会自动创建它：

```shell
php artisan make:job ProcessPodcast
```

生成的类将实现 `Illuminate\Contracts\Queue\ShouldQueue` 接口，向 Laravel 表明该任务应被推入队列以异步运行。

> [!NOTE]
> 任务存根可以通过 [存根发布](/docs/{{version}}/artisan#stub-customization) 进行自定义。

<a name="class-structure"></a>
### 类结构

任务类非常简单，通常只包含一个 `handle` 方法，当队列处理该任务时调用。首先，让我们看一个示例任务类。在这个例子中，假设我们管理一个播客发布服务，需要在播客文件发布之前先处理上传的播客文件：

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Process uploaded podcast...
    }
}
```

在这个例子中，请注意我们可以将 [Eloquent 模型](/docs/{{version}}/eloquent) 直接传入队列任务的构造函数。由于该任务使用了 `Queueable` trait，Eloquent 模型及其已加载的关联在任务处理时会优雅地被序列化和反序列化。

如果你的队列任务在其构造函数中接受一个 Eloquent 模型，则只有该模型的标识符会被序列化到队列中。当任务实际被处理时，队列系统会自动从数据库中重新检索完整的模型实例及其已加载的关联。这种模型序列化方式允许向队列驱动发送更小的任务载荷。

<a name="handle-method-dependency-injection"></a>
#### `handle` 方法依赖注入

`handle` 方法在队列处理任务时被调用。请注意，我们可以在任务的 `handle` 方法上对依赖项进行类型提示。Laravel [服务容器](/docs/{{version}}/container) 会自动注入这些依赖项。

如果你想完全控制容器如何将依赖项注入 `handle` 方法，可以使用容器的 `bindMethod` 方法。`bindMethod` 方法接受一个回调，该回调接收任务和容器。在回调中，你可以随意调用 `handle` 方法。通常，你应该在 `App\Providers\AppServiceProvider` [服务提供者](/docs/{{version}}/providers) 的 `boot` 方法中调用此方法：

```php
use App\Jobs\ProcessPodcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Foundation\Application;

$this->app->bindMethod([ProcessPodcast::class, 'handle'], function (ProcessPodcast $job, Application $app) {
    return $job->handle($app->make(AudioProcessor::class));
});
```

> [!WARNING]
> 二进制数据（例如原始图像内容）在传递给队列任务之前，应通过 `base64_encode` 函数处理。否则，当任务被放入队列时，可能无法正确地序列化为 JSON。

<a name="handling-relationships"></a>
#### 队列化关联

由于所有已加载的 Eloquent 模型关联在任务入队时也会被序列化，因此序列化后的任务字符串有时会变得相当大。此外，当任务被反序列化并从数据库重新检索模型关联时，它们会被完整检索。任务入队过程中模型序列化之前应用的任何关联约束都不会在任务反序列化时应用。因此，如果你希望处理给定关联的子集，应在队列任务内重新对该关联施加约束。

或者，为防止关联被序列化，你可以在设置属性值时调用模型上的 `withoutRelations` 方法。此方法将返回不带已加载关联的模型实例：

```php
/**
 * Create a new job instance.
 */
public function __construct(
    Podcast $podcast,
) {
    $this->podcast = $podcast->withoutRelations();
}
```

如果你只想移除特定关联而保留其余关联，可以使用 `withoutRelation` 方法：

```php
$this->podcast = $podcast->withoutRelation('comments');
```

如果你使用 [PHP 构造函数属性提升](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion)，并希望指明某个 Eloquent 模型不应序列化其关联，可以使用 `WithoutRelations` 属性：

```php
use Illuminate\Queue\Attributes\WithoutRelations;

/**
 * Create a new job instance.
 */
public function __construct(
    #[WithoutRelations]
    public Podcast $podcast,
) {}
```

为方便起见，如果你希望序列化所有模型时不带关联，可以将 `WithoutRelations` 属性应用于整个类，而不是逐个模型应用该属性：

```php
<?php

namespace App\Jobs;

use App\Models\DistributionPlatform;
use App\Models\Podcast;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\WithoutRelations;

#[WithoutRelations]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
        public DistributionPlatform $platform,
    ) {}
}
```

如果任务接收的是 Eloquent 模型的集合或数组，而不是单个模型，则当任务被反序列化并执行时，该集合中的模型不会恢复其关联。这是为了防止在处理大量模型的任务时过度使用资源。

<a name="unique-jobs"></a>
### 唯一任务

> [!WARNING]
> 唯一任务需要支持 [锁](/docs/{{version}}/cache#atomic-locks) 的缓存驱动。目前，`memcached`、`redis`、`dynamodb`、`database`、`file` 和 `array` 缓存驱动支持原子锁。

> [!WARNING]
> 唯一任务约束不适用于批次中的任务。

有时，你可能希望确保在任意时刻队列中只有一个特定任务的实例。可以通过在任务类上实现 `ShouldBeUnique` 接口来做到这一点。此接口不需要你在类上定义任何额外的方法：

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...
}
```

在上面的例子中，`UpdateSearchIndex` 任务是唯一的。因此，如果该任务的另一个实例已在队列中且尚未完成处理，则该任务不会被分发。

在某些情况下，你可能希望定义一个特定的“键”来使任务唯一，或者希望指定一个超时时间，超过该时间后该任务不再保持唯一。为此，你可以使用 `UniqueFor` 属性，并在任务类上定义一个 `uniqueId` 方法：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Queue\Attributes\UniqueFor;

#[UniqueFor(3600)]
class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    /**
     * The product instance.
     *
     * @var \App\Models\Product
     */
    public $product;

    /**
     * Get the unique ID for the job.
     */
    public function uniqueId(): string
    {
        return $this->product->id;
    }
}
```
在上面的例子中，`UpdateSearchIndex` 任务按产品 ID 保持唯一。因此，在现有任务完成处理之前，任何使用相同产品 ID 的新任务分发都会被忽略。此外，如果现有任务在一小时内未被处理，唯一锁将被释放，另一个具有相同唯一键的任务可以分发到队列中。

> [!WARNING]
> 如果你的应用程序从多个 Web 服务器或容器分发任务，你应确保所有服务器都与同一个中央缓存服务器通信，以便 Laravel 能够准确判断任务是否唯一。

<a name="keeping-jobs-unique-until-processing-begins"></a>
#### 保持任务唯一直到开始处理

默认情况下，唯一任务在任务完成处理或所有重试尝试均失败后才会“解锁”。然而，有时你可能希望任务在处理之前立即解锁。为此，你的任务应实现 `ShouldBeUniqueUntilProcessing` 契约，而不是 `ShouldBeUnique` 契约：

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-job-locks"></a>
#### 唯一任务锁

在幕后，当分发一个 `ShouldBeUnique` 任务时，Laravel 会尝试使用 `uniqueId` 键获取一个 [锁](/docs/{{version}}/cache#atomic-locks)。如果该锁已被持有，则任务不会被分发。该锁会在任务完成处理或所有重试尝试均失败时被释放。默认情况下，Laravel 会使用默认缓存驱动来获取此锁。不过，如果你希望使用其他驱动来获取锁，可以定义一个 `uniqueVia` 方法，返回应使用的缓存驱动：

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Get the cache driver for the unique job lock.
     */
    public function uniqueVia(): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> 如果你只需要限制任务的并发处理，请改用 [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps) 任务中间件。

<a name="debounced-jobs"></a>
### 防抖任务

有时，你可能希望确保当同一个任务在短时间窗口内被分发多次时，只有最新的一次分发实际执行。你可以通过向任务添加 `DebounceFor` 属性来实现这一点：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(public int $productId)
    {
    }

    /**
     * Get the debounce ID for the job.
     */
    public function debounceId(): string
    {
        return (string) $this->productId;
    }
}
```

在上面的例子中，在 `30` 秒内为同一产品重复分发 `UpdateSearchIndex` 会对任务进行防抖，从而只运行最新的一次分发。

如果你希望限制频繁重新分发的任务可以被延迟的最长时间，可以为 `DebounceFor` 属性提供 `maxWait` 参数：

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    // ...
}
```

你可以通过在任务上定义 `debounceVia` 方法来自定义用于防抖跟踪的缓存存储：

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(): Repository
{
    return Cache::driver('redis');
}
```

如果防抖任务被较新的分发取代，Laravel 会分发 `Illuminate\Queue\Events\JobDebounced` 事件，并将被取代的任务从队列中移除。

> [!WARNING]
> 防抖任务与唯一任务互斥。使用 `DebounceFor` 属性的任务不应实现 `ShouldBeUnique`。

> [!WARNING]
> 如果你的应用程序从多个 Web 服务器或容器分发防抖任务，你应确保所有服务器都与同一个中央缓存服务器通信。

<a name="encrypted-jobs"></a>
### 加密任务

Laravel 允许你通过 [加密](/docs/{{version}}/encryption) 确保任务数据的隐私性和完整性。要开始使用，只需将 `ShouldBeEncrypted` 接口添加到任务类。一旦该接口被添加到类中，Laravel 会在将任务推入队列之前自动对其进行加密：

```php
<?php

use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class UpdateSearchIndex implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="job-middleware"></a>
## 任务中间件

任务中间件允许你将自定义逻辑包裹在队列任务的执行过程中，从而减少任务本身的样板代码。例如，考虑以下 `handle` 方法，它利用 Laravel 的 Redis 速率限制功能，每五秒只允许处理一个任务：

```php
use Illuminate\Support\Facades\Redis;

/**
 * Execute the job.
 */
public function handle(): void
{
    Redis::throttle('key')->block(0)->allow(1)->every(5)->then(function () {
        info('Lock obtained...');

        // Handle job...
    }, function () {
        // Could not obtain lock...

        return $this->release(5);
    });
}
```

虽然这段代码是有效的，但 `handle` 方法的实现会变得杂乱，因为它充斥着 Redis 速率限制逻辑。此外，对于任何其他想要进行速率限制的任务，都必须重复这段速率限制逻辑。与其在 handle 方法中进行速率限制，不如定义一个处理速率限制的任务中间件：

```php
<?php

namespace App\Jobs\Middleware;

use Closure;
use Illuminate\Support\Facades\Redis;

class RateLimited
{
    /**
     * Process the queued job.
     *
     * @param  \Closure(object): void  $next
     */
    public function handle(object $job, Closure $next): void
    {
        Redis::throttle('key')
            ->block(0)->allow(1)->every(5)
            ->then(function () use ($job, $next) {
                // Lock obtained...

                $next($job);
            }, function () use ($job) {
                // Could not obtain lock...

                $job->release(5);
            });
    }
}
```

如你所见，与 [路由中间件](/docs/{{version}}/middleware) 类似，任务中间件接收正在处理的任务以及一个应该被调用以继续处理该任务的回调。

你可以使用 `make:job-middleware` Artisan 命令生成新的任务中间件类。创建任务中间件后，可以通过从任务的 `middleware` 方法返回它们来将其附加到任务。由 `make:job` Artisan 命令生成的任务并不包含此方法，因此你需要手动将其添加到任务类中：

```php
use App\Jobs\Middleware\RateLimited;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited];
}
```

> [!NOTE]
> 任务中间件也可以分配给 [可队列化的事件监听器](/docs/{{version}}/events#queued-event-listeners)、[邮件](/docs/{{version}}/mail#queueing-mail) 和 [通知](/docs/{{version}}/notifications#queueing-notifications)。

<a name="rate-limiting"></a>
### 速率限制

虽然我们刚刚演示了如何编写自己的速率限制任务中间件，但 Laravel 实际上包含了一个可用于限制任务速率的速率限制中间件。与 [路由速率限制器](/docs/{{version}}/routing#defining-rate-limiters) 类似，任务速率限制器是使用 `RateLimiter` 门面的 `for` 方法定义的。

例如，你可能希望允许用户每小时备份一次数据，而对高级客户不施加此类限制。为此，你可以在 `AppServiceProvider` 的 `boot` 方法中定义一个 `RateLimiter`：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    RateLimiter::for('backups', function (object $job) {
        return $job->user->vipCustomer()
            ? Limit::none()
            : Limit::perHour(1)->by($job->user->id);
    });
}
```

在上面的例子中，我们定义了一个每小时限速；不过，你可以很容易地使用 `perMinute` 方法基于分钟定义速率限制。此外，你可以将任意值传递给速率限制的 `by` 方法；不过，该值最常用于按客户对速率限制进行分段：

```php
return Limit::perMinute(50)->by($job->user->id);
```

定义速率限制后，你可以使用 `Illuminate\Queue\Middleware\RateLimited` 中间件将速率限制器附加到任务。每次任务超过速率限制时，该中间件都会将任务以基于速率限制时长的适当延迟释放回队列：

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited('backups')];
}
```

将受限速的任务释放回队列仍会增加任务的 `attempts` 总数。你可能希望相应地调整任务类上的 `Tries` 和 `MaxExceptions` 属性。或者，你可能希望使用 [retryUntil 方法](#time-based-attempts) 来定义任务不应再被尝试的时间长度。

使用 `releaseAfter` 方法，你还可以指定释放的任务再次被尝试之前必须经过的秒数：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->releaseAfter(60)];
}
```

如果你不希望在任务被限速时重试该任务，可以使用 `dontRelease` 方法：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->dontRelease()];
}
```

<a name="rate-limiting-with-redis"></a>
#### 使用 Redis 进行速率限制

如果你使用 Redis，可以使用 `Illuminate\Queue\Middleware\RateLimitedWithRedis` 中间件，该中间件针对 Redis 进行了专门优化，比基本的速率限制中间件更高效：

```php
use Illuminate\Queue\Middleware\RateLimitedWithRedis;

public function middleware(): array
{
    return [new RateLimitedWithRedis('backups')];
}
```

`connection` 方法可用于指定中间件应使用的 Redis 连接：

```php
return [(new RateLimitedWithRedis('backups'))->connection('limiter')];
```

<a name="preventing-job-overlaps"></a>
### 防止任务重叠

Laravel 包含一个 `Illuminate\Queue\Middleware\WithoutOverlapping` 中间件，允许你根据任意键防止任务重叠。当队列任务正在修改同一时间只应由一个任务修改的资源时，这会很有帮助。

例如，假设你有一个更新用户信用评分的队列任务，并且希望防止针对同一用户 ID 的信用评分更新任务重叠。为此，你可以从任务的 `middleware` 方法返回 `WithoutOverlapping` 中间件：

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new WithoutOverlapping($this->user->id)];
}
```

将重叠的任务释放回队列仍会增加任务的总尝试次数。你可能希望相应地调整任务类上的 `Tries` 和 `MaxExceptions` 属性。例如，将 `Tries` 保持为默认的 1 会阻止任何重叠任务稍后被重试。

任何同类型的重叠任务都会被释放回队列。你还可以指定释放的任务再次被尝试之前必须经过的秒数：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->releaseAfter(60)];
}
```

如果你希望立即删除任何重叠的任务以免它们被重试，可以使用 `dontRelease` 方法：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->dontRelease()];
}
```

`WithoutOverlapping` 中间件由 Laravel 的原子锁功能提供支持。有时，你的任务可能会意外失败或超时，导致锁未被释放。因此，你可以使用 `expireAfter` 方法显式定义锁的过期时间。例如，下面的示例将指示 Laravel 在任务开始处理三分钟后释放 `WithoutOverlapping` 锁：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->expireAfter(180)];
}
```

> [!WARNING]
> `WithoutOverlapping` 中间件需要支持 [锁](/docs/{{version}}/cache#atomic-locks) 的缓存驱动。目前，`memcached`、`redis`、`dynamodb`、`database`、`file` 和 `array` 缓存驱动支持原子锁。

<a name="sharing-lock-keys"></a>
#### 跨任务类共享锁键

默认情况下，`WithoutOverlapping` 中间件只会防止同一个类的任务重叠。因此，尽管两个不同的任务类可能使用相同的锁键，但它们之间的重叠也不会被阻止。不过，你可以使用 `shared` 方法指示 Laravel 跨任务类应用该键：

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

class ProviderIsDown
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}

class ProviderIsUp
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}
```

<a name="throttling-exceptions"></a>
### 节流异常

Laravel 包含一个 `Illuminate\Queue\Middleware\ThrottlesExceptions` 中间件，允许你对异常进行节流。一旦任务抛出给定数量的异常，所有对该任务的进一步尝试执行都会被延迟，直到经过指定的时间间隔。此中间件对于与不稳定的第三方服务交互的任务特别有用。

例如，假设有一个与第三方 API 交互的队列任务开始抛出异常。要对异常进行节流，你可以从任务的 `middleware` 方法返回 `ThrottlesExceptions` 中间件。通常，此中间件应与实现 [基于时间的尝试](#time-based-attempts) 的任务配合使用：

```php
use DateTime;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new ThrottlesExceptions(10, 5 * 60)];
}

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 30);
}
```

该中间件接受的第一个构造函数参数是任务在被节流之前可以抛出的异常数量，而第二个构造函数参数是任务被节流后再次被尝试之前应经过的秒数。在上面的代码示例中，如果任务连续抛出 10 个异常，我们将在再次尝试该任务之前等待 5 分钟，并受 30 分钟时间限制的约束。

当任务抛出异常但尚未达到异常阈值时，任务通常会被立即重试。不过，你可以在将中间件附加到任务时调用 `backoff` 方法，指定此类任务应延迟的分钟数：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(5)];
}
```

`backoff` 方法还接受一个闭包，该闭包接收抛出的异常，从而允许动态确定延迟：

```php
use App\Exceptions\RateLimitedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;
use Throwable;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(
        fn (Throwable $throwable) => $throwable instanceof RateLimitedException
            ? $throwable->retryAfterMinutes()
            : 5
    )];
}
```

在内部，此中间件使用 Laravel 的缓存系统来实现速率限制，而任务的类名被用作缓存“键”。你可以在将中间件附加到任务时调用 `by` 方法来覆盖此键。如果你有多个任务与同一个第三方服务交互，并且希望它们共享一个公共的节流“桶”以确保遵守单一的共享限制，这会很有用：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->by('key')];
}
```

默认情况下，此中间件会对每个异常进行节流。你可以在将中间件附加到任务时调用 `when` 方法来修改此行为。此时，只有当提供给 `when` 方法的闭包返回 `true` 时，异常才会被节流：

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->when(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

与 `when` 方法（它会将任务释放回队列或抛出异常）不同，`deleteWhen` 方法允许你在发生给定异常时完全删除任务：

```php
use App\Exceptions\CustomerDeletedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(2, 10 * 60))->deleteWhen(CustomerDeletedException::class)];
}
```

如果你希望将节流的异常报告给应用程序的异常处理程序，可以在将中间件附加到任务时调用 `report` 方法。你还可以选择向 `report` 方法提供一个闭包，只有当给定闭包返回 `true` 时，异常才会被报告：

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->report(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

<a name="throttling-exceptions-with-redis"></a>
#### 使用 Redis 进行异常节流

如果你使用 Redis，可以使用 `Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis` 中间件，它是针对 Redis 进行微调的，比基本的异常节流中间件更高效：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis;

public function middleware(): array
{
    return [new ThrottlesExceptionsWithRedis(10, 10 * 60)];
}
```

`connection` 方法可用于指定中间件应使用的 Redis 连接：

```php
return [(new ThrottlesExceptionsWithRedis(10, 10 * 60))->connection('limiter')];
```

<a name="releasing-jobs"></a>
### 释放任务

`Release` 中间件允许你将任务释放回队列而不执行它。`Release::when` 方法将在给定条件求值为 `true` 时释放任务，而 `Release::unless` 方法将在条件求值为 `false` 时释放任务：

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when($condition, releaseAfter: 60),
    ];
}
```

将任务释放回队列仍会增加任务的总尝试次数。你可能希望相应地调整任务类上的 `Tries` 和 `MaxExceptions` 属性。

你还可以向 `when` 和 `unless` 方法传递一个 `Closure`，以实现更复杂的条件求值：

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when(function (): bool {
            return ! $this->order->isPaid();
        }, releaseAfter: 60),
    ];
}
```

<a name="skipping-jobs"></a>
### 跳过任务

`Skip` 中间件允许你指定某个任务应被跳过/删除，而无需修改任务的逻辑。`Skip::when` 方法将在给定条件求值为 `true` 时删除任务，而 `Skip::unless` 方法将在条件求值为 `false` 时删除任务：

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Skip::when($condition),
    ];
}
```

你还可以向 `when` 和 `unless` 方法传递一个 `Closure`，以实现更复杂的条件求值：

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Skip::when(function (): bool {
            return $this->shouldSkip();
        }),
    ];
}
```

<a name="dispatching-jobs"></a>
## 分发任务

编写完任务类后，你可以使用任务本身的 `dispatch` 方法来分发它。传递给 `dispatch` 方法的参数将交给任务的构造函数：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast);

        return redirect('/podcasts');
    }
}
```

如果你希望有条件地分发任务，可以使用 `dispatchIf` 和 `dispatchUnless` 方法：

```php
ProcessPodcast::dispatchIf($accountActive, $podcast);

ProcessPodcast::dispatchUnless($accountSuspended, $podcast);
```

在新的 Laravel 应用程序中，`database` 连接被定义为默认队列。你可以通过更改应用程序 `.env` 文件中的 `QUEUE_CONNECTION` 环境变量来指定不同的默认队列连接。

<a name="delayed-dispatching"></a>
### 延迟分发

如果你希望指定某个任务不应立即可供队列 worker 处理，可以在分发任务时使用 `delay` 方法。例如，假设我们指定某个任务在分发 10 分钟后才可供处理：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast)
            ->delay(now()->plus(minutes: 10));

        return redirect('/podcasts');
    }
}
```

在某些情况下，任务可能配置了默认延迟。如果你需要绕过此延迟并分发任务以立即处理，可以使用 `withoutDelay` 方法：

```php
ProcessPodcast::dispatch($podcast)->withoutDelay();
```

> [!WARNING]
> Amazon SQS 队列服务的最大延迟时间为 15 分钟。

<a name="synchronous-dispatching"></a>
### 同步分发

如果你希望立即（同步）分发任务，可以使用 `dispatchSync` 方法。使用此方法时，任务不会入队，而会在当前进程内立即执行：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatchSync($podcast);

        return redirect('/podcasts');
    }
}
```

<a name="deferred-dispatching"></a>
#### 延迟分发

使用延迟同步分发，你可以分发一个在当前进程内处理、但在 HTTP 响应已发送给用户之后才执行的任务。这使你能够同步处理“已入队”的任务，而不会拖慢用户的应用程序体验。要延迟同步任务的执行，请将任务分发到 `deferred` 连接：

```php
RecordDelivery::dispatch($order)->onConnection('deferred');
```

`deferred` 连接同时充当默认的 [故障转移队列](#queue-failover)。

类似地，`background` 连接会在 HTTP 响应已发送给用户之后处理任务；不过，任务是在单独启动的 PHP 进程中处理的，这使 PHP-FPM 或应用程序 worker 可以腾出来处理另一个传入的 HTTP 请求：

```php
RecordDelivery::dispatch($order)->onConnection('background');
```

<a name="bulk-dispatching"></a>
### 批量分发

如果你需要一次分发许多独立的任务，并且不需要 [批次](#job-batching) 跟踪或回调，可以使用 `Bus` 门面的 `bulk` 方法。Laravel 会按配置的队列连接和队列名称对任务进行分组，并将每组批量推送到相应的队列：

```php
use App\Jobs\ProcessUser;
use Illuminate\Support\Facades\Bus;

Bus::bulk(
    $users->map(fn ($user) => new ProcessUser($user))
);
```

<a name="preparing-jobs-before-dispatch"></a>
### 分发前准备任务

如果任务在推入队列之前需要准备或检查其状态，该任务可以实现 `Illuminate\Contracts\Queue\PreparesForDispatch` 接口。Laravel 会在分发任务之前调用任务的 `prepareForDispatch` 方法。如果该方法返回 `false`，则该任务不会被分发：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\PreparesForDispatch;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Cache;

class SyncPodcasts implements PreparesForDispatch, ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public array $podcastIds,
    ) {}

    /**
     * Prepare the job before dispatching.
     */
    public function prepareForDispatch(): bool
    {
        return collect($this->podcastIds)
            ->reject(fn (int $id) => Cache::has("podcast-syncing:{$id}"))
            ->isNotEmpty();
    }
}
```

<a name="jobs-and-database-transactions"></a>
### 任务与数据库事务

虽然在数据库事务内分发任务完全没有问题，但你应特别注意确保任务实际上能够成功执行。在事务内分发任务时，任务可能会在父事务提交之前就被 worker 处理。发生这种情况时，你在数据库事务期间对模型或数据库记录所做的任何更新可能尚未反映到数据库中。此外，在事务内创建的任何模型或数据库记录可能在数据库中尚不存在。

好在 Laravel 提供了几种解决此问题的方法。首先，你可以在队列连接的配置数组中设置 `after_commit` 连接选项：

```php
'redis' => [
    'driver' => 'redis',
    // ...
    'after_commit' => true,
],
```

当 `after_commit` 选项为 `true` 时，你可以在数据库事务内分发任务；不过，Laravel 会等到已打开的父数据库事务提交后才会实际分发该任务。当然，如果当前没有打开的数据库事务，任务会立即被分发。

如果由于事务期间发生的异常导致事务回滚，那么在该事务期间分发的任务将被丢弃。

> [!NOTE]
> 将 `after_commit` 配置选项设置为 `true` 还会导致任何队列化的事件监听器、mailable、通知和广播事件在所有已打开的数据库事务提交后才被分发。

<a name="specifying-commit-dispatch-behavior-inline"></a>
#### 以内联方式指定提交时的分发行为

如果你没有将 `after_commit` 队列连接配置选项设置为 `true`，你仍然可以指明某个特定任务应在所有已打开的数据库事务提交后才分发。为此，你可以在分发操作上链式调用 `afterCommit` 方法：

```php
use App\Jobs\ProcessPodcast;

ProcessPodcast::dispatch($podcast)->afterCommit();
```

同样，如果 `after_commit` 配置选项设置为 `true`，你可以指明某个特定任务应立即分发，而无需等待任何已打开的数据库事务提交：

```php
ProcessPodcast::dispatch($podcast)->beforeCommit();
```

<a name="job-chaining"></a>
### 任务链

任务链允许你指定一组队列任务，这些任务应在主任务成功执行后按顺序运行。如果链中的某个任务失败，其余任务将不会运行。要执行队列任务链，你可以使用 `Bus` 门面提供的 `chain` 方法。Laravel 的命令总线是一个更底层的组件，队列任务分发便构建于其之上：

```php
use App\Jobs\OptimizePodcast;
use App\Jobs\ProcessPodcast;
use App\Jobs\ReleasePodcast;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->dispatch();
```

除了将任务类实例加入链中外，你还可以将闭包加入链中：

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    function () {
        Podcast::update(/* ... */);
    },
])->dispatch();
```

> [!WARNING]
> 在任务内使用 `$this->delete()` 方法删除任务不会阻止链式任务继续处理。只有链中的某个任务失败时，链才会停止执行。

<a name="chain-connection-queue"></a>
#### 链的连接与队列

如果你希望为链式任务指定应使用的连接和队列，可以使用 `onConnection` 和 `onQueue` 方法。这些方法指定应使用的队列连接和队列名称，除非队列任务被显式分配了不同的连接 / 队列：

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->onConnection('redis')->onQueue('podcasts')->dispatch();
```

<a name="adding-jobs-to-the-chain"></a>
#### 向链中添加任务

有时，你可能需要从链中的另一个任务内部，在现有任务链的开头或末尾添加一个任务。你可以使用 `prependToChain` 和 `appendToChain` 方法来实现这一点：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    // Prepend to the current chain, run job immediately after current job...
    $this->prependToChain(new TranscribePodcast);

    // Append to the current chain, run job at end of chain...
    $this->appendToChain(new TranscribePodcast);
}
```

<a name="chain-failures"></a>
#### 任务链失败

在链式调用任务时，你可以使用 `catch` 方法指定一个闭包，当链中的某个任务失败时应调用该闭包。给定的回调将接收导致任务失败的 `Throwable` 实例：

```php
use Illuminate\Support\Facades\Bus;
use Throwable;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->catch(function (Throwable $e) {
    // A job within the chain has failed...
})->dispatch();
```

> [!WARNING]
> 由于链回调会被序列化并由 Laravel 队列在稍后执行，因此你不应在链回调中使用 `$this` 变量。

<a name="customizing-the-queue-and-connection"></a>
### 自定义队列与连接

<a name="dispatching-to-a-particular-queue"></a>
#### 分发到特定队列

通过将任务推入不同的队列，你可以对队列任务进行“分类”，甚至可以为各个队列分配不同的 worker 数量以设定优先级。请记住，这并不会将任务推入队列配置文件所定义的不同队列“连接”，而只是推入单个连接内的特定队列。要指定队列，请在分发任务时使用 `onQueue` 方法：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onQueue('processing');

        return redirect('/podcasts');
    }
}
```

或者，你可以在任务的构造函数中调用 `onQueue` 方法来指定任务的队列：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct()
    {
        $this->onQueue('processing');
    }
}
```

<a name="dispatching-to-a-particular-connection"></a>
#### 分发到特定连接

如果你的应用程序与多个队列连接交互，你可以使用 `onConnection` 方法指定要将任务推入哪个连接：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onConnection('sqs');

        return redirect('/podcasts');
    }
}
```

你可以将 `onConnection` 和 `onQueue` 方法链式调用，以指定任务的连接和队列：

```php
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs')
    ->onQueue('processing');
```

或者，你可以在任务的构造函数中调用 `onConnection` 方法来指定任务的连接：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct()
    {
        $this->onConnection('sqs');
    }
}
```

<a name="queue-routing"></a>
#### 队列路由

你可以使用 `Queue` 门面的 `route` 方法为特定任务类定义默认连接和队列。当你希望确保某些任务始终使用特定队列，而不需要在任务上指定连接或队列时，这会很有用。

除了为特定任务类路由外，你还可以向 `route` 方法传递接口、trait 或父类。这样做时，任何实现该接口、使用该 trait 或继承该父类的任务都会自动使用已配置的连接和队列。

通常，你应该在服务提供者的 `boot` 方法中调用 `route` 方法：

```php
use App\Concerns\RequiresVideo;
use App\Jobs\ProcessPodcast;
use App\Jobs\ProcessVideo;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Support\Facades\Queue;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
    Queue::route(RequiresVideo::class, queue: 'video');
    Queue::route(ShouldBroadcast::class, queue: 'events');
}
```

当指定了连接但没有指定队列时，任务将被发送到默认队列：

```php
Queue::route(ProcessPodcast::class, connection: 'redis');
```

你还可以通过向 `route` 方法传递数组来一次路由多个任务类：

```php
Queue::route([
    ProcessPodcast::class => ['redis', 'podcasts'], // Connection and queue
    ProcessVideo::class => 'videos', // Queue only (uses default connection)
]);
```

> [!NOTE]
> 队列路由仍然可以被单个任务逐一覆盖。

你可以使用 `forward` 方法将任务从一个队列转发到另一个队列和/或连接。当你需要更改队列基础设施而不修改单个任务或分发位置时，这会很有用：

```php
Queue::forward('reports', 'reports.fifo', 'sqs');
Queue::forward('payments', connection: 'sqs');
Queue::forward('updates', 'notifications');
```

你还可以通过传递数组一次转发多个队列：

```php
Queue::forward([
    'reports' => 'reports.fifo',
    'emails' => 'emails.fifo',
], connection: 'sqs');
```

在任务上显式配置的连接优先于转发的连接。

<a name="max-job-attempts-and-timeout"></a>
### 指定最大任务尝试次数/超时值

<a name="max-attempts"></a>
#### 最大尝试次数

任务尝试是 Laravel 队列系统的核心概念，并为许多高级功能提供支持。虽然它们乍看之下可能令人困惑，但在修改默认配置之前理解它们的工作方式很重要。

当任务被分发时，它会被推入队列。随后 worker 会取走它并尝试执行它。这就是一次任务尝试。

然而，一次尝试并不一定意味着任务的 `handle` 方法已被执行。尝试还可以通过以下几种方式被“消耗”：

<div class="content-list" markdown="1">

- 任务在执行期间遇到未处理的异常。
- 任务使用 `$this->release()` 被手动释放回队列。
- `WithoutOverlapping` 或 `RateLimited` 等中间件无法获取锁并释放任务。
- 任务超时。
- 任务的 `handle` 方法运行并完成且未抛出异常。

</div>

你可能不希望无限期地不断尝试某个任务。因此，Laravel 提供了多种方式来指定任务可以被尝试多少次或多长时间。

> [!NOTE]
> 默认情况下，Laravel 只会尝试任务一次。如果你的任务使用了 `WithoutOverlapping` 或 `RateLimited` 之类的中间件，或者你手动释放任务，则很可能需要通过 `tries` 选项增加允许的尝试次数。

指定任务可被尝试的最大次数的一种方法是通过 Artisan 命令行上的 `--tries` 开关。这将应用于 worker 处理的所有任务，除非正在处理的任务指定了其可被尝试的次数：

```shell
php artisan queue:work --tries=3
```

如果任务超过其最大尝试次数，它将被视为“失败”任务。有关处理失败任务的更多信息，请参阅 [失败任务文档](#dealing-with-failed-jobs)。如果向 `queue:work` 命令提供 `--tries=0`，任务将被无限期重试。

你可以采取更细粒度的方式，使用 `Tries` 属性在任务类本身上定义任务可被尝试的最大次数。如果在任务上指定了最大尝试次数，它将优先于命令行上提供的 `--tries` 值：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

如果你需要对特定任务的最大尝试次数进行动态控制，可以在任务上定义一个 `tries` 方法：

```php
/**
 * Determine number of times the job may be attempted.
 */
public function tries(): int
{
    return 5;
}
```

<a name="time-based-attempts"></a>
#### 基于时间的尝试

作为定义任务在失败前可被尝试多少次的一种替代方案，你可以定义任务不应再被尝试的时间。这允许任务在给定时间范围内被尝试任意次数。要定义任务不应再被尝试的时间，请在任务类中添加 `retryUntil` 方法。该方法应返回一个 `DateTime` 实例：

```php
use DateTime;

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 10);
}
```

如果同时定义了 `retryUntil` 和 `tries`，Laravel 会优先使用 `retryUntil` 方法。

或者，你可以使用任务类上的 `RetryFor` 属性定义一个相对的重试窗口：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(hours: 1)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;
}
```

第一个参数指定以秒为单位的时长，或者你可以传递命名的 `minutes` 和 `hours` 参数：

```php
#[RetryFor(90)]
#[RetryFor(minutes: 10)]
#[RetryFor(hours: 4)]
#[RetryFor(hours: 1, minutes: 30)]
```

如果任务类上定义了 `retryUntil` 方法或属性，它将优先于 `RetryFor` 属性。

> [!NOTE]
> 你还可以在 [队列事件监听器](/docs/{{version}}/events#queued-event-listeners) 和 [队列通知](/docs/{{version}}/notifications#queueing-notifications) 上定义 `Tries` 或 `RetryFor` 属性或 `retryUntil` 方法。

<a name="max-exceptions"></a>
#### 最大异常数

有时，你可能希望指定某个任务可以被尝试多次，但如果重试是由给定数量的未处理异常触发的（而不是直接通过 `release` 方法释放的），则该任务应失败。为此，你可以在任务类上使用 `Tries` 和 `MaxExceptions` 属性：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Support\Facades\Redis;

#[Tries(25)]
#[MaxExceptions(3)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        Redis::throttle('key')->allow(10)->every(60)->then(function () {
            // Lock obtained, process the podcast...
        }, function () {
            // Unable to obtain lock...
            return $this->release(10);
        });
    }
}
```

在这个例子中，如果应用程序无法获取 Redis 锁，任务会被释放十秒，并将继续重试最多 25 次。然而，如果任务抛出三个未处理的异常，该任务将失败。

默认情况下，因 worker 进程崩溃或被终止（例如内存耗尽）而结束的尝试不计入任务的最大异常数。如果你希望这些尝试计为异常，可以在任务类上添加 `CountCrashesAsExceptions` 属性：

```php
use Illuminate\Queue\Attributes\CountCrashesAsExceptions;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;

#[Tries(25)]
#[MaxExceptions(3)]
#[CountCrashesAsExceptions]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

当存在此属性时，worker 会在任务处理期间在应用程序的缓存中存储一个标记。如果下次尝试该任务时该标记仍然存在，则上一次尝试将被计为一次异常。

<a name="stopping-retries-by-exception"></a>
#### 遇到异常时停止重试

有时，某个异常表明队列任务应立即失败，而不是被释放以进行另一次尝试。你可以使用应用程序 `bootstrap/app.php` 文件中的 `dontRetry` 异常方法配置应停止任务重试的异常类型：

```php
use App\Exceptions\InvalidPodcastSourceException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetry([
        InvalidPodcastSourceException::class,
    ]);
})
```

如果你需要更精细地控制何时停止重试，可以向 `dontRetryWhen` 方法提供一个闭包。当闭包返回 `true` 时，任务将被标记为失败且不会被重试：

```php
use App\Exceptions\PodcastProcessingException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetryWhen(function (PodcastProcessingException $e) {
        return $e->reason() === 'Subscription expired';
    });
})
```

<a name="timeout"></a>
#### 超时

通常，你大致知道队列任务需要多长时间。因此，Laravel 允许你指定一个“超时”值。默认情况下，超时值为 60 秒。如果任务处理时间超过超时值指定的秒数，处理该任务的 worker 将以错误退出。通常，worker 会由 [服务器上配置的进程管理器](#supervisor-configuration) 自动重启。

任务可以运行的最大秒数可以使用 Artisan 命令行上的 `--timeout` 开关指定：

```shell
php artisan queue:work --timeout=30
```

如果任务因持续超时而超过其最大尝试次数，它将被标记为失败。

你还可以使用任务类上的 `Timeout` 属性定义任务应被允许运行的最大秒数。如果在任务上指定了超时，它将优先于命令行上指定的任何超时：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

有时，诸如套接字或传出的 HTTP 连接之类的 IO 阻塞进程可能不遵守你指定的超时。因此，在使用这些功能时，你应始终尝试通过它们的 API 也指定超时。例如，在使用 [Guzzle](https://docs.guzzlephp.org) 时，你应始终指定连接超时和请求超时值。

> [!WARNING]
> 必须安装 [PCNTL](https://www.php.net/manual/en/book.pcntl.php) PHP 扩展才能指定任务超时。此外，任务的“超时”值应始终小于其 [“重试延迟”](#job-expiration) 值。否则，任务可能会在实际完成执行或超时之前被重新尝试。当使用 `--once` 选项调用 `queue:work` 命令时，`--timeout` 选项无效。

<a name="failing-on-timeout"></a>
#### 超时失败

如果你希望指明任务在超时时应被标记为 [失败](#dealing-with-failed-jobs)，可以在任务类上使用 `FailOnTimeout` 属性：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> 默认情况下，当任务超时时，它会消耗一次尝试并被释放回队列（如果允许重试）。然而，如果你配置任务在超时时失败，则无论 tries 设置的值如何，它都不会被重试。

<a name="sqs-fifo-and-fair-queues"></a>
### SQS FIFO 与公平队列

Laravel 支持 [Amazon SQS FIFO（先进先出）](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html) 和 [公平](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fair-queues.html) 队列。FIFO 队列允许你按照任务发送的确切顺序处理任务，同时通过消息去重确保恰好一次处理。

FIFO 队列需要消息组 ID 来确定哪些任务可以并行处理。具有相同组 ID 的任务按顺序处理，而具有不同组 ID 的消息可以并发处理。

Laravel 提供了一个流畅的 `onGroup` 方法，用于在分发任务时指定消息组 ID：

```php
ProcessOrder::dispatch($order)
    ->onGroup("customer-{$order->customer_id}");
```

如果你将任务分发到 SQS FIFO 队列而没有指定消息组，Laravel 将使用队列名称作为消息组 ID。

SQS FIFO 队列支持消息去重以确保恰好一次处理。在任务类中实现 `deduplicationId` 方法以提供自定义去重 ID：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessSubscriptionRenewal implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Get the job's deduplication ID.
     */
    public function deduplicationId(): string
    {
        return "renewal-{$this->subscription->id}";
    }
}
```

<a name="fair-queues"></a>
#### 公平队列

如果你使用的是 SQS 标准队列，设置消息组即可启用公平队列。换言之，一旦分配了组，SQS 将使用这些组在租户 / 工作负载之间保持公平的投递。无需额外的 Laravel 配置。

除了在分发时调用 `onGroup` 外，你还可以直接在任务上定义 `messageGroup` 方法：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessOrder implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Get the job's message group.
     */
    public function messageGroup(): string
    {
        return "customer-{$this->order->customer_id}";
    }
}
```

<a name="fifo-listeners-mail-and-notifications"></a>
#### FIFO 监听器、邮件和通知

使用 FIFO 队列时，你还需要在监听器、邮件和通知上定义消息组。或者，你可以将这些对象的队列化实例分发到非 FIFO 队列。

要为 [队列事件监听器](/docs/{{version}}/events#queued-event-listeners) 定义消息组，请在监听器上定义 `messageGroup` 方法。你还可以选择定义一个 `deduplicator` 方法，该方法接收事件并应返回一个生成去重 ID 的闭包：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Closure;

class SendShipmentNotification
{
    // ...

    /**
     * Get the job's message group.
     */
    public function messageGroup(): string
    {
        return 'shipments';
    }

    /**
     * Get the job's deduplicator.
     */
    public function deduplicator(OrderShipped $event): Closure
    {
        return fn () => "shipment-notification-{$event->order->id}";
    }
}
```

当发送将在 FIFO 队列上入队的 [邮件消息](/docs/{{version}}/mail) 时，你应在发送通知时调用 `onGroup` 方法，并可选择调用 `withDeduplicator` 方法：

```php
use App\Mail\InvoicePaid;
use Illuminate\Support\Facades\Mail;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

Mail::to($request->user())->send($invoicePaid);
```

当发送将在 FIFO 队列上入队的 [通知](/docs/{{version}}/notifications) 时，你应在发送通知时调用 `onGroup` 方法，并可选择调用 `withDeduplicator` 方法：

```php
use App\Notifications\InvoicePaid;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

$user->notify($invoicePaid);
```

<a name="queue-failover"></a>
### 队列故障转移

`failover` 队列驱动在将任务推入队列时提供自动故障转移功能。如果 `failover` 配置的主队列连接因任何原因失败，Laravel 会自动尝试将任务推入列表中的下一个已配置连接。这对于在队列可靠性至关重要的生产环境中确保高可用性特别有用。

要配置故障转移队列连接，请指定 `failover` 驱动并提供要按顺序尝试的连接名称数组。默认情况下，Laravel 会在应用程序的 `config/queue.php` 配置文件中包含一个示例故障转移配置：

```php
'failover' => [
    'driver' => 'failover',
    'connections' => [
        'redis',
        'database',
        'sync',
    ],
],
```

一旦你配置了使用 `failover` 驱动的连接，你需要在应用程序的 `.env` 文件中将故障转移连接设置为默认队列连接，以使用故障转移功能：

```ini
QUEUE_CONNECTION=failover
```

接下来，为故障转移连接列表中的每个连接启动至少一个 worker：

```shell
php artisan queue:work redis
php artisan queue:work database
```

> [!NOTE]
> 使用 `sync`、`background` 或 `deferred` 队列驱动的连接不需要运行 worker，因为这些驱动在当前 PHP 进程内处理任务。

当队列连接操作失败并激活故障转移时，Laravel 会分发 `Illuminate\Queue\Events\QueueFailedOver` 事件，让你可以报告或记录某个队列连接已失败。

> [!NOTE]
> 如果你使用 Laravel Horizon，请记住 Horizon 仅管理 Redis 队列。如果你的故障转移列表包含 `database`，你应在 Horizon 之外同时运行常规的 `php artisan queue:work database` 进程。

<a name="error-handling"></a>
### 错误处理

如果任务处理期间抛出异常，任务会自动被释放回队列，以便可以再次尝试。任务会继续被释放，直到被尝试了应用程序允许的最大次数。最大尝试次数由在 `queue:work` Artisan 命令上使用的 `--tries` 开关定义。或者，也可以在任务类本身上定义最大尝试次数。有关运行队列 worker 的更多信息 [可以在下面找到](#running-the-queue-worker)。

<a name="manually-releasing-a-job"></a>
#### 手动释放任务

有时，你可能希望手动将任务释放回队列，以便它可以在稍后再次被尝试。你可以通过调用 `release` 方法来实现这一点：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->release();
}
```

默认情况下，`release` 方法会将任务释放回队列以立即处理。不过，你可以通过向 `release` 方法传递整数或日期实例，指示队列在经过给定秒数之前不要让该任务可供处理：

```php
$this->release(10);

$this->release(now()->plus(seconds: 10));
```

如果你的任务定义了 [退避](#dealing-with-failed-jobs)，你可以使用 `releaseUsingBackoff` 方法，按退避为当前尝试指定的延迟来释放任务。当退避是一个数组且任务尝试次数超过数组中值的个数时，将使用最后一个值。如果任务未定义退避，则会被立即释放处理：

```php
use Illuminate\Queue\Attributes\Backoff;

#[Backoff([10, 30, 60])]
class CheckPaymentStatus implements ShouldQueue
{
    /**
     * Execute the job.
     */
    public function handle(): void
    {
        if ($this->payment->isPending()) {
            $this->releaseUsingBackoff();

            return;
        }

        // ...
    }
}
```

<a name="manually-failing-a-job"></a>
#### 手动使任务失败

有时，你可能需要手动将任务标记为“失败”。为此，可以调用 `fail` 方法：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->fail();
}
```

如果你希望因捕获的异常而将任务标记为失败，可以将该异常传递给 `fail` 方法。或者，为方便起见，你可以传递一个字符串错误消息，它会被自动转换为异常：

```php
$this->fail($exception);

$this->fail('Something went wrong.');
```

> [!NOTE]
> 有关失败任务的更多信息，请查看 [处理任务失败的文档](#dealing-with-failed-jobs)。

<a name="fail-jobs-on-exceptions"></a>
#### 遇到特定异常时使任务失败

`FailOnException` [任务中间件](#job-middleware) 允许你在抛出特定异常时短路重试。这允许对暂时性异常（例如外部 API 错误）进行重试，但在出现持久性异常（例如用户权限被撤销）时使任务永久失败：

```php
<?php

namespace App\Jobs;

use App\Models\User;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\FailOnException;
use Illuminate\Support\Facades\Http;

#[Tries(3)]
class SyncChatHistory implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        $this->user->authorize('sync-chat-history');

        $response = Http::throw()->get(
            "https://chat.laravel.test/?user={$this->user->uuid}"
        );

        // ...
    }

    /**
     * Get the middleware the job should pass through.
     */
    public function middleware(): array
    {
        return [
            new FailOnException([AuthorizationException::class])
        ];
    }
}
```

<a name="job-batching"></a>
## 任务批处理

Laravel 的任务批处理功能允许你轻松地并行执行一组任务，然后在这批任务执行完毕后执行某些操作。

在开始之前，你应创建一个数据库迁移来构建一个表，用于存放有关任务批次的元信息，例如其完成百分比。该迁移可以使用 `make:queue-batches-table` Artisan 命令生成：

```shell
php artisan make:queue-batches-table

php artisan migrate
```

<a name="defining-batchable-jobs"></a>
### 定义可批处理任务

要定义可批处理的任务，你应像平常一样 [创建一个可队列化的任务](#creating-jobs)；不过，你还应将 `Illuminate\Bus\Batchable` trait 添加到任务类。此 trait 提供了对 `batch` 方法的访问，该方法可用于检索任务当前正在其中执行的批次：

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportCsv implements ShouldQueue
{
    use Batchable, Queueable;

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        if ($this->batch()->cancelled()) {
            // Determine if the batch has been cancelled...

            return;
        }

        // Import a portion of the CSV file...
    }
}
```

<a name="dispatching-batches"></a>
### 分发批次

要分发一批任务，你应使用 `Bus` 门面的 `batch` 方法。当然，批处理主要在与完成回调结合使用时才有用。因此，你可以使用 `then`、`catch` 和 `finally` 方法为批次定义完成回调。当这些回调被调用时，每个回调都会接收一个 `Illuminate\Bus\Batch` 实例。

当运行多个队列 worker 时，批次中的任务将并行处理。因此，任务完成的顺序可能与它们被添加到批次的顺序不同。有关如何按顺序运行一系列任务的信息，请参阅我们关于 [任务链与批次](#chains-and-batches) 的文档。

在这个例子中，假设我们正在将一批任务加入队列，每个任务处理 CSV 文件中的一定数量的行：

```php
use App\Jobs\ImportCsv;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

$batch = Bus::batch([
    new ImportCsv(1, 100),
    new ImportCsv(101, 200),
    new ImportCsv(201, 300),
    new ImportCsv(301, 400),
    new ImportCsv(401, 500),
])->before(function (Batch $batch) {
    // The batch has been created but no jobs have been added...
})->progress(function (Batch $batch) {
    // A single job has completed successfully...
})->then(function (Batch $batch) {
    // All jobs completed successfully...
})->catch(function (Batch $batch, Throwable $e) {
    // Batch job failure detected...
})->finally(function (Batch $batch) {
    // The batch has finished executing...
})->dispatch();

return $batch->id;
```

批次的 ID 可以通过 `$batch->id` 属性访问，用于在批次分发后 [查询 Laravel 命令总线](#inspecting-batches) 以获取有关该批次的信息。

> [!WARNING]
> 由于批次回调会被序列化并由 Laravel 队列在稍后执行，因此你不应在回调中使用 `$this` 变量。此外，由于批处理任务被包装在数据库事务中，因此不应在任务内执行会触发隐式提交的数据库语句。

<a name="naming-batches"></a>
#### 命名批次

如果批次被命名，[Laravel Horizon](/docs/{{version}}/horizon) 和 [Laravel Telescope](/docs/{{version}}/telescope) 等工具可能会为批次提供更友好的调试信息。要为批次分配任意名称，你可以在定义批次时调用 `name` 方法：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->name('Import CSV')->dispatch();
```

<a name="batch-connection-queue"></a>
#### 批次的连接与队列

如果你希望为批处理任务指定应使用的连接和队列，可以使用 `onConnection` 和 `onQueue` 方法。所有批处理任务都必须在同一个连接和队列内执行：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->onConnection('redis')->onQueue('imports')->dispatch();
```

<a name="chains-and-batches"></a>
### 链与批次

你可以通过将链式任务放入数组，在批次中定义一组 [链式任务](#job-chaining)。例如，我们可以并行执行两个任务链，并在两个任务链都处理完毕后执行一个回调：

```php
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

Bus::batch([
    [
        new ReleasePodcast(1),
        new SendPodcastReleaseNotification(1),
    ],
    [
        new ReleasePodcast(2),
        new SendPodcastReleaseNotification(2),
    ],
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->dispatch();
```

反过来，你可以通过在 [链](#job-chaining) 中定义批次来在链内运行任务批次。例如，你可以先运行一批任务来发布多个播客，然后运行一批任务来发送发布通知：

```php
use App\Jobs\FlushPodcastCache;
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new FlushPodcastCache,
    Bus::batch([
        new ReleasePodcast(1),
        new ReleasePodcast(2),
    ]),
    Bus::batch([
        new SendPodcastReleaseNotification(1),
        new SendPodcastReleaseNotification(2),
    ]),
])->dispatch();
```

<a name="adding-jobs-to-batches"></a>
### 向批次添加任务

有时，从批处理任务内部向批次添加额外任务可能很有用。当你需要批处理数千个任务而这些任务在 Web 请求期间分发可能耗时过长时，这种模式会很有用。因此，你可能希望分发初始的一批“加载器”任务，这些任务会向批次中水合更多任务：

```php
$batch = Bus::batch([
    new LoadImportBatch,
    new LoadImportBatch,
    new LoadImportBatch,
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->name('Import Contacts')->dispatch();
```

在这个例子中，我们将使用 `LoadImportBatch` 任务向批次中水合额外的任务。为此，我们可以在批次实例上使用 `add` 方法，该实例可以通过任务的 `batch` 方法访问：

```php
use App\Jobs\ImportContacts;
use Illuminate\Support\Collection;

/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->batch()->cancelled()) {
        return;
    }

    $this->batch()->add(Collection::times(1000, function () {
        return new ImportContacts;
    }));
}
```

> [!WARNING]
> 你只能从属于同一批次的任务内部向该批次添加任务。

<a name="inspecting-batches"></a>
### 检查批次

提供给批次完成回调的 `Illuminate\Bus\Batch` 实例具有多种属性和方法，可帮助你与给定任务批次进行交互并检查它：

```php
// The UUID of the batch...
$batch->id;

// The name of the batch (if applicable)...
$batch->name;

// The number of jobs assigned to the batch...
$batch->totalJobs;

// The number of jobs that have not been processed by the queue...
$batch->pendingJobs;

// The number of jobs that have failed...
$batch->failedJobs;

// The number of jobs that have been processed thus far...
$batch->processedJobs();

// The completion percentage of the batch (0-100)...
$batch->progress();

// Indicates if the batch has finished executing...
$batch->finished();

// Cancel the execution of the batch...
$batch->cancel();

// Indicates if the batch has been cancelled...
$batch->cancelled();
```

<a name="returning-batches-from-routes"></a>
#### 从路由返回批次

所有 `Illuminate\Bus\Batch` 实例都是可 JSON 序列化的，这意味着你可以直接从应用程序的某个路由返回它们，以获取包含批次信息（包括其完成进度）的 JSON 载荷。这使得在应用程序的 UI 中显示批次的完成进度信息变得很方便。

要通过 ID 检索批次，可以使用 `Bus` 门面的 `findBatch` 方法：

```php
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Route;

Route::get('/batch/{batchId}', function (string $batchId) {
    return Bus::findBatch($batchId);
});
```

<a name="cancelling-batches"></a>
### 取消批次

有时，你可能需要取消给定批次的执行。这可以通过在 `Illuminate\Bus\Batch` 实例上调用 `cancel` 方法来实现：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->user->exceedsImportLimit()) {
        $this->batch()->cancel();

        return;
    }

    if ($this->batch()->cancelled()) {
        return;
    }
}
```

正如你在前面的示例中可能注意到的，批处理任务通常应在继续执行之前确定其对应的批次是否已被取消。不过，为方便起见，你可以改为给任务分配 `SkipIfBatchCancelled` [中间件](#job-middleware)。如其名称所示，此中间件将指示 Laravel 在任务对应的批次已被取消时不处理该任务：

```php
use Illuminate\Queue\Middleware\SkipIfBatchCancelled;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [new SkipIfBatchCancelled];
}
```

<a name="batch-failures"></a>
### 批次失败

当批处理任务失败时，`catch` 回调（如果已分配）将被调用。此回调仅针对批次中第一个失败的任务被调用。

<a name="allowing-failures"></a>
#### 允许失败

当批次中的某个任务失败时，Laravel 会自动将批次标记为“已取消”。如果你愿意，可以禁用此行为，使任务失败不会自动将批次标记为已取消。这可以通过在分发批次时调用 `allowFailures` 方法来实现：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->allowFailures()->dispatch();
```

你还可以选择向 `allowFailures` 方法提供一个闭包，该闭包将在每次任务失败时执行：

```php
$batch = Bus::batch([
    // ...
])->allowFailures(function (Batch $batch, $exception) {
    // Handle individual job failures...
})->dispatch();
```

<a name="retrying-failed-batch-jobs"></a>
#### 重试失败的批处理任务

为方便起见，Laravel 提供了一个 `queue:retry-batch` Artisan 命令，允许你轻松重试给定批次中所有失败的任务。此命令接受应重试其失败任务的批次的 UUID：

```shell
php artisan queue:retry-batch 32dbc76c-4f82-4749-b610-a639fe0099b5
```

<a name="pruning-batches"></a>
### 修剪批次

如果不进行修剪，`job_batches` 表可能会很快积累大量记录。为缓解此问题，你应 [调度](/docs/{{version}}/scheduling) `queue:prune-batches` Artisan 命令每天运行：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches')->daily();
```

默认情况下，所有完成超过 24 小时的批次都会被修剪。你可以在调用命令时使用 `hours` 选项来决定保留批次数据多长时间。例如，以下命令将删除所有完成超过 48 小时的批次：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48')->daily();
```

有时，你的 `job_batches` 表可能会积累从未成功完成的批次的记录，例如某个任务失败且该任务从未成功重试的批次。你可以使用 `unfinished` 选项指示 `queue:prune-batches` 命令修剪这些未完成的批次记录：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --unfinished=72')->daily();
```

同样，你的 `job_batches` 表也可能积累已取消批次的批次记录。你可以使用 `cancelled` 选项指示 `queue:prune-batches` 命令修剪这些已取消的批次记录：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --cancelled=72')->daily();
```

<a name="storing-batches-in-dynamodb"></a>
### 将批次存储在 DynamoDB 中

Laravel 还支持将批次元信息存储在 [DynamoDB](https://aws.amazon.com/dynamodb) 中，而不是关系型数据库中。不过，你需要手动创建一个 DynamoDB 表来存储所有批次记录。

通常，该表应命名为 `job_batches`，但你应根据应用程序的 `queue` 配置文件中 `queue.batching.table` 配置项的值来命名该表。

<a name="dynamodb-batch-table-configuration"></a>
#### DynamoDB 批次表配置

`job_batches` 表应具有一个名为 `application` 的字符串主分区键和一个名为 `id` 的字符串主排序键。键的 `application` 部分将包含应用程序的名称，该名称由应用程序的 `app` 配置文件中的 `name` 配置值定义。由于应用程序名称是 DynamoDB 表键的一部分，你可以使用同一个表为多个 Laravel 应用程序存储任务批次。

此外，如果你希望利用 [自动批次修剪](#pruning-batches-in-dynamodb)，可以为表定义 `ttl` 属性。

<a name="dynamodb-configuration"></a>
#### DynamoDB 配置

接下来，安装 AWS SDK，以便你的 Laravel 应用程序能够与 Amazon DynamoDB 通信：

```shell
composer require aws/aws-sdk-php
```

然后，将 `queue.batching.driver` 配置选项的值设置为 `dynamodb`。此外，你应在 `batching` 配置数组中定义 `key`、`secret` 和 `region` 配置选项。这些选项将用于向 AWS 进行认证。使用 `dynamodb` 驱动时，不需要 `queue.batching.database` 配置选项：

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
],
```

<a name="pruning-batches-in-dynamodb"></a>
#### 在 DynamoDB 中修剪批次

当使用 [DynamoDB](https://aws.amazon.com/dynamodb) 存储任务批次信息时，用于修剪存储在关系型数据库中的批次的常规修剪命令将不起作用。取而代之，你可以使用 [DynamoDB 的原生 TTL 功能](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) 来自动删除旧批次的记录。

如果你为 DynamoDB 表定义了 `ttl` 属性，可以定义配置参数来指示 Laravel 如何修剪批次记录。`queue.batching.ttl_attribute` 配置值定义保存 TTL 的属性的名称，而 `queue.batching.ttl` 配置值定义从 DynamoDB 表中移除批次记录之前经过的秒数（相对于该记录最后一次更新的时间）：

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
    'ttl_attribute' => 'ttl',
    'ttl' => 60 * 60 * 24 * 7, // 7 days...
],
```

<a name="queueing-closures"></a>
## 将闭包加入队列

除了将任务类分发到队列外，你还可以分发闭包。这对于需要在当前请求周期之外执行的快速、简单的任务非常合适。当将闭包分发到队列时，闭包的代码内容会经过加密签名，以防其在传输过程中被修改：

```php
use App\Models\Podcast;

$podcast = Podcast::find(1);

dispatch(function () use ($podcast) {
    $podcast->publish();
});
```

要为队列化闭包指定名称（可供队列报告仪表板使用，也可由 `queue:work` 命令显示），你可以使用 `name` 方法：

```php
dispatch(function () {
    // ...
})->name('Publish Podcast');
```

使用 `catch` 方法，你可以提供一个闭包，当队列化闭包在耗尽队列的 [已配置重试尝试次数](#max-job-attempts-and-timeout) 后仍未成功完成时应执行该闭包：

```php
use Throwable;

dispatch(function () use ($podcast) {
    $podcast->publish();
})->catch(function (Throwable $e) {
    // This job has failed...
});
```

> [!WARNING]
> 由于 `catch` 回调会被序列化并由 Laravel 队列在稍后执行，因此你不应在 `catch` 回调中使用 `$this` 变量。

<a name="running-the-queue-worker"></a>
## 运行队列 worker

<a name="the-queue-work-command"></a>
### `queue:work` 命令

Laravel 包含一个 Artisan 命令，它会启动队列 worker 并在新任务被推入队列时处理这些任务。你可以使用 `queue:work` Artisan 命令运行 worker。请注意，一旦 `queue:work` 命令启动，它将持续运行，直到你手动停止它或关闭终端：

```shell
php artisan queue:work
```

> [!NOTE]
> 要让 `queue:work` 进程永久在后台运行，你应使用 [Supervisor](#supervisor-configuration) 之类的进程监视器来确保队列 worker 不会停止运行。

如果你希望命令的输出中包含已处理任务的 ID、连接名称和队列名称，可以在调用 `queue:work` 命令时加上 `-v` 标志：

```shell
php artisan queue:work -v
```

请记住，队列 worker 是长生命周期的进程，会将启动后的应用程序状态存储在内存中。因此，它们在启动后不会察觉到代码库中的更改。所以，在部署过程中，请务必 [重启队列 worker](#queue-workers-and-deployment)。此外，请记住，你的应用程序创建或修改的任何静态状态在任务之间都不会自动重置。

或者，你可以运行 `queue:listen` 命令。使用 `queue:listen` 命令时，当你想重新加载更新后的代码或重置应用程序状态时，不必手动重启 worker；不过，此命令的效率明显低于 `queue:work` 命令：

```shell
php artisan queue:listen
```

<a name="running-multiple-queue-workers"></a>
#### 运行多个队列 worker

要为队列分配多个 worker 并并发处理任务，只需启动多个 `queue:work` 进程即可。这既可以在本地通过终端的多个标签页来完成，也可以在生产环境中使用进程管理器的配置设置来完成。[使用 Supervisor 时](#supervisor-configuration)，你可以使用 `numprocs` 配置值。

<a name="specifying-the-connection-queue"></a>
#### 指定连接和队列

你还可以指定 worker 应使用哪个队列连接。传递给 `work` 命令的连接名称应对应于 `config/queue.php` 配置文件中定义的其中一个连接：

```shell
php artisan queue:work redis
```

默认情况下，`queue:work` 命令仅处理给定连接上的默认队列中的任务。不过，你可以通过仅处理给定连接的特定队列来进一步自定义队列 worker。例如，如果你的所有电子邮件都在 `redis` 队列连接上的 `emails` 队列中处理，你可以发出以下命令来启动仅处理该队列的 worker：

```shell
php artisan queue:work redis --queue=emails
```

<a name="processing-a-specified-number-of-jobs"></a>
#### 处理指定数量的任务

`--once` 选项可用于指示 worker 仅处理队列中的单个任务：

```shell
php artisan queue:work --once
```

`--max-jobs` 选项可用于指示 worker 处理给定数量的任务然后退出。当与 [Supervisor](#supervisor-configuration) 结合使用时，此选项可能很有用，这样你的 worker 在处理给定数量的任务后会自动重启，从而释放它们可能积累的内存：

```shell
php artisan queue:work --max-jobs=1000
```

<a name="processing-all-queued-jobs-then-exiting"></a>
#### 处理所有队列任务然后退出

`--stop-when-empty` 选项可用于指示 worker 处理所有任务然后优雅退出。如果你希望在队列为空后关闭 Docker 容器，则在 Docker 容器内处理 Laravel 队列时此选项可能很有用：

```shell
php artisan queue:work --stop-when-empty
```

<a name="processing-jobs-for-a-given-number-of-seconds"></a>
#### 按给定秒数处理任务

`--max-time` 选项可用于指示 worker 在给定的秒数内处理任务然后退出。当与 [Supervisor](#supervisor-configuration) 结合使用时，此选项可能很有用，这样你的 worker 在处理任务达到指定时长后会自动重启，从而释放它们可能积累的内存：

```shell
# Process jobs for one hour and then exit...
php artisan queue:work --max-time=3600
```

<a name="worker-sleep-duration"></a>
#### Worker 休眠时长

当队列中有可用任务时，worker 会持续处理任务，任务之间没有延迟。不过，`sleep` 选项决定在没有可用任务时 worker 将“休眠”多少秒。当然，在休眠期间，worker 不会处理任何新任务：

```shell
php artisan queue:work --sleep=3
```

<a name="maintenance-mode-queues"></a>
#### 维护模式与队列

当你的应用程序处于 [维护模式](/docs/{{version}}/configuration#maintenance-mode) 时，不会处理任何队列任务。一旦应用程序退出维护模式，任务将照常继续处理。

要强制队列 worker 即使在启用维护模式时也处理任务，可以使用 `--force` 选项：

```shell
php artisan queue:work --force
```

<a name="resource-considerations"></a>
#### 资源注意事项

`--memory` 选项指定 worker 应退出时的内存限制（以兆字节为单位）。默认情况下，此限制为 128 兆字节。你也可以指定 PHP 已配置的 `memory_limit` 的百分比：

```shell
php artisan queue:work --memory=60%
```

基于百分比的限制需要 PHP `memory_limit` 为有限值。如果 PHP 的内存限制为无限制（`-1`），请改用兆字节为单位的限制。[Supervisor](#supervisor-configuration) 之类的进程监视器可以在 worker 退出后自动重启它。

守护进程式的队列 worker 在每次处理任务之前不会“重新启动”框架。因此，你应在每个任务完成后释放任何重型资源。例如，如果你正在使用 [GD 库](https://www.php.net/manual/en/book.image.php) 进行 [图像操作](/docs/{{version}}/images)，则应在处理完图像后使用 `imagedestroy` 释放内存。

<a name="queue-priorities"></a>
### 队列优先级

有时，你可能希望对队列的处理方式进行优先级排序。例如，在 `config/queue.php` 配置文件中，你可以将 `redis` 连接的默认 `queue` 设置为 `low`。不过，有时你可能希望像这样将任务推入 `high` 优先级队列：

```php
dispatch((new Job)->onQueue('high'));
```

要启动一个 worker，使其在处理 `low` 队列上的任何任务之前先确认所有 `high` 队列任务都已处理，请向 `work` 命令传递以逗号分隔的队列名称列表：

```shell
php artisan queue:work --queue=high,low
```

<a name="queue-workers-and-deployment"></a>
### 队列 worker 与部署

由于队列 worker 是长生命周期的进程，如果不重启，它们不会察觉到代码的更改。因此，部署使用队列 worker 的应用程序最简单的方法是在部署过程中重启 worker。你可以通过发出 `queue:restart` 命令来优雅地重启所有 worker：

```shell
php artisan queue:restart
```

此命令将指示所有队列 worker 在完成当前任务处理后优雅退出，从而不会丢失任何现有任务。由于执行 `queue:restart` 命令时队列 worker 会退出，因此你应运行 [Supervisor](#supervisor-configuration) 之类的进程管理器来自动重启队列 worker。

> [!NOTE]
> 队列使用 [缓存](/docs/{{version}}/cache) 来存储重启信号，因此在使用此功能之前，你应确认已为应用程序正确配置缓存驱动。

<a name="reacting-to-worker-signals"></a>
### 响应 worker 信号

当队列 worker 在处理任务时收到诸如 `SIGQUIT`、`SIGTERM` 或 `SIGINT` 之类的终止信号时，worker 会在退出之前完成其当前任务。不过，你的任务可能需要在进程被服务器或容器编排器停止之前对该信号作出响应。例如，长时间运行的导入任务可能需要停止拉取新记录并保存当前进度。

要从任务内部响应 worker 信号，请实现 `Illuminate\Contracts\Queue\Interruptible` 接口，并在任务上定义一个 `interrupted` 方法。worker 收到的信号编号将传递给 `interrupted` 方法：

```php
<?php

namespace App\Jobs;

use App\Models\Import;
use Illuminate\Contracts\Queue\Interruptible;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportProducts implements ShouldQueue, Interruptible
{
    use Queueable;

    protected bool $shouldStop = false;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Import $import,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        foreach ($this->import->pendingRows() as $row) {
            if ($this->shouldStop) {
                break;
            }

            // Import the product row...
        }

        $this->import->saveProgress();
    }

    /**
     * Handle a signal received by the queue worker.
     */
    public function interrupted(int $signal): void
    {
        $this->shouldStop = true;
    }
}
```

`interrupted` 方法只在 worker 于任务运行期间收到进程信号时才会被调用。它不能替代 [超时](#worker-timeouts) 或任务的 [`failed` 方法](#cleaning-up-after-failed-jobs)。

<a name="job-expirations-and-timeouts"></a>
### 任务过期与超时

<a name="job-expiration"></a>
#### 任务过期

在 `config/queue.php` 配置文件中，每个队列连接都定义了一个 `retry_after` 选项。此选项指定队列连接在重试正在处理的任务之前应等待多少秒。例如，如果 `retry_after` 的值设置为 `90`，则任务在已处理 90 秒且未被释放或删除时将被释放回队列。通常，你应将 `retry_after` 值设置为你的任务合理完成处理所需的最大秒数。

> [!WARNING]
> 唯一不包含 `retry_after` 值的队列连接是 Amazon SQS。SQS 将根据在 AWS 控制台中管理的 [默认可见性超时](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html) 来重试任务。

<a name="worker-timeouts"></a>
#### Worker 超时

`queue:work` Artisan 命令提供了一个 `--timeout` 选项。默认情况下，`--timeout` 值为 60 秒。如果任务处理时间超过超时值指定的秒数，处理该任务的 worker 将以错误退出。通常，worker 会由 [服务器上配置的进程管理器](#supervisor-configuration) 自动重启：

```shell
php artisan queue:work --timeout=60
```

`retry_after` 配置选项和 `--timeout` CLI 选项是不同的，但它们协同工作以确保任务不会丢失，并且任务只会被成功处理一次。

> [!WARNING]
> `--timeout` 值应始终比你的 `retry_after` 配置值至少短几秒。这将确保处理卡死任务的 worker 始终在该任务被重试之前终止。如果你的 `--timeout` 选项长于 `retry_after` 配置值，你的任务可能会被处理两次。

<a name="pausing-and-resuming-queue-workers"></a>
### 暂停与恢复队列 worker

有时，你可能需要在不完全停止 worker 的情况下临时阻止队列 worker 处理新任务。例如，你可能希望在系统维护期间暂停任务处理。Laravel 提供了 `queue:pause` 和 `queue:continue` Artisan 命令来暂停和恢复队列 worker。

要暂停特定队列，请提供队列连接名称和队列名称：

```shell
php artisan queue:pause database:default
```

在这个例子中，`database` 是队列连接名称，`default` 是队列名称。一旦队列被暂停，任何处理该队列任务的 worker 都会继续完成其当前任务，但在队列恢复之前不会获取任何新任务。

要暂停每个连接上每个队列的任务处理，请使用 `--all` 选项：

```shell
php artisan queue:pause --all
```

要恢复已暂停队列的任务处理，请使用 `queue:continue` 命令：

```shell
php artisan queue:continue database:default
```

要恢复每个连接上每个队列的任务处理，请使用 `queue:resume` 命令并加上 `--all` 选项：

```shell
php artisan queue:resume --all
```

恢复队列后，worker 会立即开始处理该队列中的新任务。恢复所有队列不会恢复那些被单独暂停的队列。请注意，暂停队列并不会停止 worker 进程本身——它只是阻止 worker 处理指定队列中的新任务。

<a name="worker-restart-and-pause-signals"></a>
#### Worker 重启与暂停信号

默认情况下，队列 worker 在每次任务迭代时都会轮询缓存驱动以获取重启和暂停信号。虽然这种轮询对于响应 `queue:restart` 和 `queue:pause` 命令至关重要，但它确实会带来少量性能开销。

如果你需要优化性能并且不需要这些中断功能，可以通过调用 `Queue` 门面上的 `withoutInterruptionPolling` 方法全局禁用此轮询。通常，这应在 `AppServiceProvider` 的 `boot` 方法中完成：

```php
use Illuminate\Support\Facades\Queue;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Queue::withoutInterruptionPolling();
}
```

或者，你可以通过在 `Illuminate\Queue\Worker` 类上设置静态的 `$restartable` 或 `$pausable` 属性来分别禁用重启轮询或暂停轮询：

```php
use Illuminate\Queue\Worker;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Worker::$restartable = false;
    Worker::$pausable = false;
}
```

> [!WARNING]
> 当禁用中断轮询时，worker 将不会响应 `queue:restart` 或 `queue:pause` 命令（取决于禁用了哪些功能）。

<a name="supervisor-configuration"></a>
## Supervisor 配置

在生产环境中，你需要一种方法来保持 `queue:work` 进程持续运行。`queue:work` 进程可能因各种原因停止运行，例如超出 worker 超时时间或执行了 `queue:restart` 命令。

因此，你需要配置一个进程监视器，能够检测 `queue:work` 进程何时退出并自动重启它们。此外，进程监视器还允许你指定希望同时运行多少个 `queue:work` 进程。Supervisor 是 Linux 环境中常用的进程监视器，我们将在以下文档中讨论如何配置它。

<a name="installing-supervisor"></a>
#### 安装 Supervisor

Supervisor 是面向 Linux 操作系统的进程监视器，会在你的 `queue:work` 进程失败时自动重启它们。要在 Ubuntu 上安装 Supervisor，可以使用以下命令：

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> 如果你觉得自行配置和管理 Supervisor 太过繁琐，可以考虑使用 [Laravel Cloud](https://cloud.laravel.com)，它提供了一个用于运行 Laravel 队列 worker 的全托管平台。

<a name="configuring-supervisor"></a>
#### 配置 Supervisor

Supervisor 配置文件通常存储在 `/etc/supervisor/conf.d` 目录中。在此目录中，你可以创建任意数量的配置文件，用于指示 supervisor 应如何监视你的进程。例如，让我们创建一个 `laravel-worker.conf` 文件，用于启动并监视 `queue:work` 进程：

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/app.com/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/home/forge/app.com/worker.log
stopwaitsecs=3600
```

在这个例子中，`numprocs` 指令将指示 Supervisor 运行八个 `queue:work` 进程并监视全部进程，在它们失败时自动重启。你应更改配置中的 `command` 指令，以反映你所需的队列连接和 worker 选项。

> [!WARNING]
> 你应确保 `stopwaitsecs` 的值大于最长运行任务所消耗的秒数。否则，Supervisor 可能会在任务完成处理之前将其终止。

<a name="starting-supervisor"></a>
#### 启动 Supervisor

创建配置文件后，你可以使用以下命令更新 Supervisor 配置并启动进程：

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start "laravel-worker:*"
```

有关 Supervisor 的更多信息，请查阅 [Supervisor 文档](http://supervisord.org/index.html)。

<a name="dealing-with-failed-jobs"></a>
## 处理失败任务

有时，你的队列任务会失败。别担心，事情并不总是按计划进行！Laravel 包含一种便捷的方式来 [指定任务应被尝试的最大次数](#max-job-attempts-and-timeout)。异步任务超过此尝试次数后，将被插入 `failed_jobs` 数据库表。[同步分发的任务](/docs/{{version}}/queues#synchronous-dispatching) 如果失败，不会存储在此表中，其异常会立即由应用程序处理。

用于创建 `failed_jobs` 表的迁移通常已经存在于新的 Laravel 应用程序中。不过，如果你的应用程序不包含此表的迁移，你可以使用 `make:queue-failed-table` 命令来创建迁移：

```shell
php artisan make:queue-failed-table

php artisan migrate
```

在运行 [队列 worker](#running-the-queue-worker) 进程时，你可以使用 `queue:work` 命令上的 `--tries` 开关指定任务应被尝试的最大次数。如果你没有为 `--tries` 选项指定值，任务将只被尝试一次，或按任务类的 `Tries` 属性指定的次数尝试：

```shell
php artisan queue:work redis --tries=3
```

使用 `--backoff` 选项，你可以指定 Laravel 在重试遇到异常的任务之前应等待多少秒。默认情况下，任务会被立即释放回队列，以便可以再次尝试：

```shell
php artisan queue:work redis --tries=3 --backoff=3
```

如果你希望按任务配置 Laravel 在重试遇到异常的任务之前应等待多少秒，可以在任务类上使用 `Backoff` 属性：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

如果你需要更复杂的逻辑来确定任务的退避时间，可以在任务类上定义一个 `backoff` 方法：

```php
/**
 * Calculate the number of seconds to wait before retrying the job.
 */
public function backoff(): int
{
    return 3;
}
```

你可以通过定义退避值数组来轻松配置“指数”退避。在这个例子中，第一次重试的延迟为 1 秒，第二次重试为 5 秒，第三次重试为 10 秒，如果还有剩余尝试次数，之后每次重试均为 10 秒：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff([1, 5, 10])]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> 使用 Amazon SQS 时，任务的退避时间最长可达 12 小时。

<a name="cleaning-up-after-failed-jobs"></a>
### 失败任务后的清理

当某个任务失败时，你可能希望向用户发送警报，或回滚任务已部分完成的任何操作。为此，你可以在任务类上定义一个 `failed` 方法。导致任务失败的 `Throwable` 实例将传递给 `failed` 方法：

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Throwable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Process uploaded podcast...
    }

    /**
     * Handle a job failure.
     */
    public function failed(?Throwable $exception): void
    {
        // Send user notification of failure, etc...
    }
}
```

> [!WARNING]
> 在调用 `failed` 方法之前会实例化一个新的任务实例；因此，在 `handle` 方法中可能发生的任何类属性修改都将丢失。

失败的任务不一定就是遇到未处理异常的任务。当任务已耗尽所有允许的尝试次数时，也可能被视为失败。这些尝试可以通过以下几种方式被消耗：

<div class="content-list" markdown="1">

- 任务超时。
- 任务在执行期间遇到未处理的异常。
- 任务被手动释放回队列，或被中间件释放回队列。

</div>

如果最后一次尝试因任务执行期间抛出的异常而失败，该异常将传递给任务的 `failed` 方法。然而，如果任务因达到最大允许尝试次数而失败，`$exception` 将是 `Illuminate\Queue\MaxAttemptsExceededException` 的实例。同样，如果任务因超出配置的超时而失败，`$exception` 将是 `Illuminate\Queue\TimeoutExceededException` 的实例。

<a name="retrying-failed-jobs"></a>
### 重试失败任务

要查看所有已插入 `failed_jobs` 数据库表的失败任务，你可以使用 `queue:failed` Artisan 命令：

```shell
php artisan queue:failed
```

`queue:failed` 命令将列出任务 ID、连接、队列、失败时间以及其他有关任务的信息。任务 ID 可用于重试失败的任务。例如，要重试 ID 为 `ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece` 的失败任务，请运行以下命令：

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece
```

如有必要，你可以向命令传递多个 ID：

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece 91401d2c-0784-4f43-824c-34f94a33c24d
```

你还可以重试特定队列的所有失败任务：

```shell
php artisan queue:retry --queue=name
```

要重试所有失败任务，请执行 `queue:retry` 命令并传递 `all` 作为 ID：

```shell
php artisan queue:retry all
```

如果你想删除失败任务，可以使用 `queue:forget` 命令：

```shell
php artisan queue:forget 91401d2c-0784-4f43-824c-34f94a33c24d
```

> [!NOTE]
> 使用 [Horizon](/docs/{{version}}/horizon) 时，你应使用 `horizon:forget` 命令删除失败任务，而不是 `queue:forget` 命令。

要从 `failed_jobs` 表中删除所有失败任务，可以使用 `queue:flush` 命令：

```shell
php artisan queue:flush
```

`queue:flush` 命令会从队列中移除所有失败任务记录，无论失败任务有多旧。你可以使用 `--hours` 选项只删除失败时间超过指定小时数的任务：

```shell
php artisan queue:flush --hours=48
```

<a name="ignoring-missing-models"></a>
### 忽略缺失的模型

当将 Eloquent 模型注入任务时，模型会在被放入队列之前自动序列化，并在任务被处理时从数据库中重新检索。然而，如果模型在任务等待 worker 处理期间已被删除，你的任务可能会因 `ModelNotFoundException` 而失败。

为方便起见，你可以选择使用任务类上的 `DeleteWhenMissingModels` 属性自动删除缺少模型的任务。当存在此属性时，Laravel 会静默丢弃该任务而不抛出异常：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\DeleteWhenMissingModels;

#[DeleteWhenMissingModels]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

<a name="pruning-failed-jobs"></a>
### 修剪失败任务

你可以通过调用 `queue:prune-failed` Artisan 命令来修剪应用程序 `failed_jobs` 表中的记录：

```shell
php artisan queue:prune-failed
```

默认情况下，所有超过 24 小时的失败任务记录都会被修剪。如果你向命令提供 `--hours` 选项，则只保留在最近 N 小时内插入的失败任务记录。例如，以下命令将删除所有插入时间超过 48 小时的失败任务记录：

```shell
php artisan queue:prune-failed --hours=48
```

<a name="storing-failed-jobs-in-dynamodb"></a>
### 将失败任务存储在 DynamoDB 中

Laravel 还支持将失败任务记录存储在 [DynamoDB](https://aws.amazon.com/dynamodb) 中，而不是关系型数据库表中。不过，你必须手动创建一个 DynamoDB 表来存储所有失败任务记录。通常，该表应命名为 `failed_jobs`，但你应根据应用程序的 `queue` 配置文件中 `queue.failed.table` 配置项的值来命名该表。

`failed_jobs` 表应具有一个名为 `application` 的字符串主分区键和一个名为 `uuid` 的字符串主排序键。键的 `application` 部分将包含应用程序的名称，该名称由应用程序的 `app` 配置文件中的 `name` 配置值定义。由于应用程序名称是 DynamoDB 表键的一部分，你可以使用同一个表为多个 Laravel 应用程序存储失败任务。

此外，请确保安装 AWS SDK，以便你的 Laravel 应用程序能够与 Amazon DynamoDB 通信：

```shell
composer require aws/aws-sdk-php
```

接下来，将 `queue.failed.driver` 配置选项的值设置为 `dynamodb`。此外，你应在失败任务配置数组中定义 `key`、`secret` 和 `region` 配置选项。这些选项将用于向 AWS 进行认证。使用 `dynamodb` 驱动时，不需要 `queue.failed.database` 配置选项：

```php
'failed' => [
    'driver' => env('QUEUE_FAILED_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'failed_jobs',
],
```

<a name="disabling-failed-job-storage"></a>
### 禁用失败任务存储

你可以通过将 `queue.failed.driver` 配置选项的值设置为 `null`，指示 Laravel 丢弃失败任务而不存储它们。通常，这可以通过 `QUEUE_FAILED_DRIVER` 环境变量来完成：

```ini
QUEUE_FAILED_DRIVER=null
```

<a name="failed-job-events"></a>
### 失败任务事件

如果你想注册一个在任务失败时被调用的事件监听器，可以使用 `Queue` 门面的 `failing` 方法。例如，我们可以从 Laravel 自带的 `AppServiceProvider` 的 `boot` 方法中为该事件附加一个闭包：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobFailed;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Queue::failing(function (JobFailed $event) {
            // $event->connectionName
            // $event->job
            // $event->exception
        });
    }
}
```

<a name="clearing-jobs-from-queues"></a>
## 清空队列中的任务

> [!NOTE]
> 使用 [Horizon](/docs/{{version}}/horizon) 时，你应使用 `horizon:clear` 命令清空队列中的任务，而不是 `queue:clear` 命令。

如果你想从默认连接的默认队列中删除所有任务，可以使用 `queue:clear` Artisan 命令：

```shell
php artisan queue:clear
```

你还可以提供 `connection` 参数和 `queue` 选项，以删除特定连接和队列中的任务：

```shell
php artisan queue:clear redis --queue=emails
```

> [!WARNING]
> 清空队列中的任务仅适用于 SQS、Redis 和数据库队列驱动。此外，SQS 消息删除过程最多需要 60 秒，因此在你清空队列后最多 60 秒内发送到 SQS 队列的任务也可能被删除。

<a name="monitoring-your-queues"></a>
## 监控队列

如果你的队列突然涌入大量任务，可能会不堪重负，导致任务要等待很久才能完成。如果你愿意，Laravel 可以在队列任务数量超过指定阈值时提醒你。

要开始使用，你应调度 `queue:monitor` 命令，使其 [每分钟运行](/docs/{{version}}/scheduling)。该命令接受你希望监控的队列名称以及所需的任务数量阈值：

```shell
php artisan queue:monitor redis:default,redis:deployments --max=100
```

仅调度此命令还不足以触发提醒你队列已不堪重负的通知。当命令遇到任务数量超过阈值的队列时，会分发一个 `Illuminate\Queue\Events\QueueBusy` 事件。你可以在应用程序的 `AppServiceProvider` 中监听此事件，以便向你或你的开发团队发送通知：

```php
use App\Notifications\QueueHasLongWaitTime;
use Illuminate\Queue\Events\QueueBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (QueueBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new QueueHasLongWaitTime(
                $event->connectionName,
                $event->queue,
                $event->size
            ));
    });
}
```

<a name="testing"></a>
## 测试

在测试分发任务的代码时，你可能希望指示 Laravel 不要实际执行任务本身，因为任务的代码可以直接测试，与分发它的代码相互独立。当然，要测试任务本身，你可以在测试中实例化任务实例并直接调用 `handle` 方法。

你可以使用 `Queue` 门面的 `fake` 方法，防止队列任务实际被推入队列。在调用 `Queue` 门面的 `fake` 方法后，你可以断言应用程序尝试将任务推入了队列：

```php tab=Pest
<?php

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;

test('orders can be shipped', function () {
    Queue::fake();

    // Perform order shipping...

    // Assert that no jobs were pushed...
    Queue::assertNothingPushed();

    // Assert a job was pushed to a given queue...
    Queue::assertPushedOn('queue-name', ShipOrder::class);

    // Assert a job was pushed
    Queue::assertPushed(ShipOrder::class);

    // Assert a job was pushed exactly once...
    Queue::assertPushedOnce(ShipOrder::class);

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);

    // Assert a job was not pushed...
    Queue::assertNotPushed(AnotherJob::class);

    // Assert that a closure was pushed to the queue...
    Queue::assertClosurePushed();

    // Assert that a closure was not pushed...
    Queue::assertClosureNotPushed();

    // Assert the total number of jobs that were pushed...
    Queue::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Queue::fake();

        // Perform order shipping...

        // Assert that no jobs were pushed...
        Queue::assertNothingPushed();

        // Assert a job was pushed to a given queue...
        Queue::assertPushedOn('queue-name', ShipOrder::class);

        // Assert a job was pushed
        Queue::assertPushed(ShipOrder::class);

        // Assert a job was pushed exactly once...
        Queue::assertPushedOnce(ShipOrder::class);

        // Assert a job was pushed twice...
        Queue::assertPushedTimes(ShipOrder::class, 2);

        // Assert a job was not pushed...
        Queue::assertNotPushed(AnotherJob::class);

        // Assert that a closure was pushed to the queue...
        Queue::assertClosurePushed();

        // Assert that a closure was not pushed...
        Queue::assertClosureNotPushed();

        // Assert the total number of jobs that were pushed...
        Queue::assertCount(3);
    }
}
```

你可以将闭包传递给 `assertPushed`、`assertNotPushed`、`assertClosurePushed` 或 `assertClosureNotPushed` 方法，以断言推送了通过给定“真值测试”的任务。如果至少有一个推送的任务通过了给定的真值测试，则断言将成功：

```php
use Illuminate\Queue\CallQueuedClosure;

Queue::assertPushed(function (ShipOrder $job) use ($order) {
    return $job->order->id === $order->id;
});

Queue::assertClosurePushed(function (CallQueuedClosure $job) {
    return $job->name === 'validate-order';
});
```

或者，你可以将期望属性值的数组作为第二个参数传递给 `assertPushed` 或 `assertNotPushed`，或作为第三个参数传递给 `assertPushedOn`：

```php
Queue::assertPushed(ShipOrder::class, ['order' => $order]);

Queue::assertPushedOn('shipping', ShipOrder::class, ['order' => $order]);
```

所有指定的属性都必须匹配。值使用严格相等进行比较，而 Eloquent 模型则使用其 `is` 方法进行比较。`Bus` 门面的 `assertDispatched`、`assertNotDispatched`、`assertDispatchedSync` 和 `assertDispatchedAfterResponse` 方法也接受期望属性值的数组作为第二个参数。

<a name="faking-a-subset-of-jobs"></a>
### 伪造部分任务

如果你只需要伪造特定任务，而允许其他任务正常执行，可以将应被伪造的任务的类名传递给 `fake` 方法：

```php tab=Pest
test('orders can be shipped', function () {
    Queue::fake([
        ShipOrder::class,
    ]);

    // Perform order shipping...

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);
});
```

```php tab=PHPUnit
public function test_orders_can_be_shipped(): void
{
    Queue::fake([
        ShipOrder::class,
    ]);

    // Perform order shipping...

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);
}
```

你可以使用 `except` 方法伪造除一组指定任务之外的所有任务：

```php
Queue::fake()->except([
    ShipOrder::class,
]);
```

<a name="testing-job-chains"></a>
### 测试任务链

要测试任务链，你需要使用 `Bus` 门面的伪造功能。`Bus` 门面的 `assertChained` 方法可用于断言已分发 [任务链](/docs/{{version}}/queues#job-chaining)。`assertChained` 方法接受链式任务数组作为其第一个参数：

```php
use App\Jobs\RecordShipment;
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertChained([
    ShipOrder::class,
    RecordShipment::class,
    UpdateInventory::class
]);
```

如你在上面的示例中所见，链式任务数组可以是任务类名的数组。不过，你也可以提供实际任务实例的数组。这样做时，Laravel 将确保这些任务实例属于相同的类，并且其属性值与你应用程序分发的链式任务相同：

```php
Bus::assertChained([
    new ShipOrder,
    new RecordShipment,
    new UpdateInventory,
]);
```

你可以使用 `assertDispatchedWithoutChain` 方法断言任务是在没有任务链的情况下推送的：

```php
Bus::assertDispatchedWithoutChain(ShipOrder::class);
```

<a name="testing-chain-modifications"></a>
#### 测试链修改

如果链式任务 [向现有链的前端或末尾添加任务](#adding-jobs-to-the-chain)，你可以使用任务的 `assertHasChain` 方法断言该任务具有预期的剩余任务链：

```php
$job = new ProcessPodcast;

$job->handle();

$job->assertHasChain([
    new TranscribePodcast,
    new OptimizePodcast,
    new ReleasePodcast,
]);
```

`assertDoesntHaveChain` 方法可用于断言任务的剩余链为空：

```php
$job->assertDoesntHaveChain();
```

<a name="testing-chained-batches"></a>
#### 测试链式批次

如果你的任务链 [包含一批任务](#chains-and-batches)，你可以在链断言中插入一个 `Bus::chainedBatch` 定义，以断言链式批次符合你的预期：

```php
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::assertChained([
    new ShipOrder,
    Bus::chainedBatch(function (PendingBatch $batch) {
        return $batch->jobs->count() === 3;
    }),
    new UpdateInventory,
]);
```

<a name="testing-job-batches"></a>
### 测试任务批次

`Bus` 门面的 `assertBatched` 方法可用于断言已分发 [一批任务](/docs/{{version}}/queues#job-batching)。传递给 `assertBatched` 方法的闭包接收一个 `Illuminate\Bus\PendingBatch` 实例，可用于检查批次中的任务：

```php
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->name == 'Import CSV' &&
           $batch->jobs->count() === 10;
});
```

`hasJobs` 方法可以在待处理批次上使用，以验证批次包含预期的任务。该方法接受任务实例、类名或闭包组成的数组：

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        new ProcessCsvRow(row: 1),
        new ProcessCsvRow(row: 2),
        new ProcessCsvRow(row: 3),
    ]);
});
```

使用闭包时，闭包将接收任务实例。预期的任务类型将从闭包的类型提示中推断：

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        fn (ProcessCsvRow $job) => $job->row === 1,
        fn (ProcessCsvRow $job) => $job->row === 2,
        fn (ProcessCsvRow $job) => $job->row === 3,
    ]);
});
```

如果你只需要断言某个给定任务是在批次中分发的，可以使用 `assertBatchedJob` 方法。此方法会搜索每个已分发批次中的任务，包括链中的任务。与 `assertDispatched` 方法类似，你可以传递一个整数以断言该任务被批处理了给定次数，传递期望属性值的数组，或传递一个接收任务实例的闭包：

```php
Bus::assertBatchedJob(ProcessCsvRow::class, 3);

Bus::assertBatchedJob(ProcessCsvRow::class, ['row' => 1]);

Bus::assertBatchedJob(fn (ProcessCsvRow $job) => $job->row === 2);
```

你可以使用 `assertBatchCount` 方法断言已分发给定数量的批次：

```php
Bus::assertBatchCount(3);
```

你可以使用 `assertNothingBatched` 断言没有分发任何批次：

```php
Bus::assertNothingBatched();
```

<a name="testing-job-batch-interaction"></a>
#### 测试任务 / 批次交互

此外，你有时可能需要测试单个任务与其底层批次的交互。例如，你可能需要测试任务是否取消了其批次的进一步处理。为此，你需要通过 `withFakeBatch` 方法将伪造批次分配给任务。`withFakeBatch` 方法返回一个包含任务实例和伪造批次的元组：

```php
[$job, $batch] = (new ShipOrder)->withFakeBatch();

$job->handle();

$this->assertTrue($batch->cancelled());
$this->assertEmpty($batch->added);
```

<a name="testing-job-queue-interactions"></a>
### 测试任务 / 队列交互

有时，你可能需要测试队列任务 [是否将自身释放回队列](#manually-releasing-a-job)。或者，你可能需要测试任务是否删除了自身。你可以通过实例化任务并调用 `withFakeQueueInteractions` 方法来测试这些队列交互。

任务的队列交互被伪造后，你可以在任务上调用 `handle` 方法。调用任务后，有多种断言方法可用于验证任务的队列交互：

```php
use App\Exceptions\CorruptedAudioException;
use App\Jobs\ProcessPodcast;

$job = (new ProcessPodcast)->withFakeQueueInteractions();

$job->handle();

$job->assertReleased(delay: 30);
$job->assertDeleted();
$job->assertNotDeleted();
$job->assertFailed();
$job->assertFailedWith(CorruptedAudioException::class);
$job->assertNotFailed();
```

<a name="job-events"></a>
## 任务事件

使用 `Queue` [门面](/docs/{{version}}/facades) 上的 `before` 和 `after` 方法，你可以指定在队列任务被处理之前或之后执行的回调。这些回调是执行额外日志记录或为仪表板增加统计数据的绝佳机会。通常，你应从 [服务提供者](/docs/{{version}}/providers) 的 `boot` 方法中调用这些方法。例如，我们可以使用 Laravel 自带的 `AppServiceProvider`：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobProcessed;
use Illuminate\Queue\Events\JobProcessing;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Queue::before(function (JobProcessing $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });

        Queue::after(function (JobProcessed $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });
    }
}
```

使用 `Queue` [门面](/docs/{{version}}/facades) 上的 `looping` 方法，你可以指定在 worker 尝试从队列获取任务之前执行的回调。例如，你可以注册一个闭包来回滚先前失败任务留下的任何未关闭事务：

```php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;

Queue::looping(function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack();
    }
});
```

当队列 worker 无法从队列中检索任务时，Laravel 还会分发一个 `Illuminate\Queue\Events\WorkerIdle` 事件：

```php
use Illuminate\Queue\Events\WorkerIdle;
use Illuminate\Support\Facades\Event;

Event::listen(function (WorkerIdle $event) {
    // $event->connectionName
    // $event->queue
    // $event->workerOptions
});
```
