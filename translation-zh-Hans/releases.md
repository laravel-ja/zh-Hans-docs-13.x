# 发行说明

- [版本方案](#versioning-scheme)
- [支持政策](#support-policy)
- [Laravel 13](#laravel-13)

<a name="versioning-scheme"></a>
## 版本方案

Laravel 及其其他第一方软件包遵循 [语义化版本控制](https://semver.org)。框架的主要版本每年发布一次（约第一季度），而次要版本和补丁版本可能每周发布一次。次要版本和补丁版本**绝不应**包含破坏性变更。

当在你的应用程序或软件包中引用 Laravel 框架或其组件时，你应始终使用诸如 `^13.0` 的版本约束，因为 Laravel 的主要版本确实包含破坏性变更。不过，我们始终致力于确保你能在一天或更短的时间内更新到新的主要版本。

<a name="named-arguments"></a>
#### 命名参数

[命名参数](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments) 不在 Laravel 的向后兼容性指南的覆盖范围内。在必要时，我们可能会为了改进 Laravel 代码库而选择重命名函数参数。因此，在调用 Laravel 方法时使用命名参数应格外谨慎，并且要理解参数名称将来可能会发生变化。

<a name="support-policy"></a>
## 支持政策

对于所有 Laravel 发行版本，Bug 修复提供 18 个月，安全修复提供 2 年。对于所有附加库，只有最新的主要版本才会获得 Bug 修复。此外，请查看 [Laravel 支持的](/docs/{{version}}/database#introduction) 数据库版本。

<div class="overflow-auto">

| 版本 | PHP (*)   | 发布日期             | Bug 修复截止日期     | 安全修复截止日期 |
| ------- |-----------| ------------------- | ------------------- | -------------------- |
| 10      | 8.1 - 8.3 | 2023 年 2 月 14 日 | 2024 年 8 月 6 日    | 2025 年 2 月 4 日   |
| 11      | 8.2 - 8.4 | 2024 年 3 月 12 日    | 2025 年 9 月 3 日 | 2026 年 3 月 12 日     |
| 12      | 8.2 - 8.5 | 2025 年 2 月 24 日 | 2026 年 8 月 13 日   | 2027 年 2 月 24 日  |
| 13      | 8.3 - 8.6 | 2026 年 3 月 17 日    | 2027 年第三季度             | 2028 年 3 月 17 日     |

</div>

<div class="version-colors">
    <div class="end-of-life">
        <div class="color-box"></div>
        <div>End of life</div>
    </div>
    <div class="security-fixes">
        <div class="color-box"></div>
        <div>Security fixes only</div>
    </div>
</div>

(*) 支持的 PHP 版本

<a name="laravel-13"></a>
## Laravel 13

Laravel 13 延续了 Laravel 的年度发布节奏，重点关注 AI 原生工作流、更强大的默认配置以及更具表现力的开发者 API。此版本包含第一方 AI 原语、JSON:API 资源、语义 / 向量搜索能力，以及在队列、缓存和安全方面的渐进式改进。

<a name="minimal-breaking-changes"></a>
### 最少的破坏性变更

在此发布周期中，我们的大部分精力都用于尽量减少破坏性变更。相反，我们始终致力于全年持续交付不会破坏现有应用程序的体验改进。

因此，就所需投入的精力而言，Laravel 13 版本是一次相对较小的升级，同时仍然带来了大量新能力。有鉴于此，大多数 Laravel 应用程序都可以升级到 Laravel 13，而无需更改太多应用程序代码。

<a name="php-8"></a>
### PHP 8.3

Laravel 13.x 要求最低 PHP 版本为 8.3。

<a name="ai-sdk"></a>
### Laravel AI SDK

Laravel 13 引入了第一方 [Laravel AI SDK](https://laravel.com/ai)，为文本生成、工具调用智能体、嵌入、音频、图像以及向量存储集成提供统一的 API。

借助 AI SDK，你可以构建与提供商无关的 AI 功能，同时保持一致的、Laravel 原生的开发者体验。

例如，只需一次调用即可为基本的智能体发送提示：

```php
use App\Ai\Agents\SalesCoach;

$response = SalesCoach::make()->prompt('Analyze this sales transcript...');

return (string) $response;
```

Laravel AI SDK 还可以生成图像、音频和嵌入：

对于视觉生成用例，SDK 提供了简洁的 API，可根据自然语言提示创建图像：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

对于语音体验，你可以由文本合成听起来自然的音频，用于助手、旁白和无障碍功能：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

而对于语义搜索和检索工作流，你可以直接从字符串生成嵌入：

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

<a name="json-api"></a>
### JSON:API 资源

Laravel 现在包含第一方 [JSON:API 资源](/docs/{{version}}/eloquent-resources#jsonapi-resources)，使返回符合 JSON:API 规范的响应变得简单直接。

JSON:API 资源处理资源对象序列化、关系包含、稀疏字段集、链接以及符合 JSON:API 规范的响应标头。

<a name="request-forgery-protection"></a>
### 请求伪造防护

为了安全，Laravel 的 [请求伪造防护](/docs/{{version}}/csrf#preventing-csrf-requests) 中间件已经过增强，并正式确立为 `PreventRequestForgery`，它增加了能够识别来源的请求验证，同时保持与基于令牌的 CSRF 防护的兼容性。

<a name="queue-routing"></a>
### 队列路由

Laravel 13 通过 `Queue::route(...)` 新增了[按类进行队列路由](/docs/{{version}}/queues#queue-routing)，允许你在一个中心位置为特定任务定义默认的队列 / 连接路由规则：

```php
Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
```

<a name="php-attributes"></a>
### 扩展的 PHP 属性

Laravel 13 继续在整个框架中扩展第一方 PHP 属性支持，使常见的配置和行为关注点更具声明性，并与你的类和方法就近放置。

值得注意的新增内容包括控制器和授权属性，例如 [`#[Middleware]`](/docs/{{version}}/controllers#controller-middleware) 和 [`#[Authorize]`](/docs/{{version}}/controllers#authorization-attributes)，以及面向队列的任务控制，例如 [`#[Tries]`](/docs/{{version}}/queues#max-job-attempts-and-timeout)、[`#[Backoff]`](/docs/{{version}}/queues#dealing-with-failed-jobs)、[`#[Timeout]`](/docs/{{version}}/queues#max-job-attempts-and-timeout) 和 [`#[FailOnTimeout]`](/docs/{{version}}/queues#failing-on-timeout)。

例如，控制器中间件和策略检查现在可以直接在类和方法上声明：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class CommentController
{
    #[Middleware('subscribed')]
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }
}
```

此外，还在 Eloquent、事件、通知、验证、测试以及资源序列化 API 中引入了更多属性，从而在框架的更多领域为你提供一致的属性优先选项。

<a name="cache-touch"></a>
### 缓存 TTL 扩展

Laravel 现在包含 [`Cache::touch(...)`](/docs/{{version}}/cache)，它允许你延长现有缓存项的 TTL，而无需检索并重新存储其值。

<a name="semantic-search"></a>
### 语义 / 向量搜索

Laravel 13 深化了它的语义搜索体系，提供原生向量查询支持、嵌入工作流以及相关 API，这些内容记录在[搜索](/docs/{{version}}/search#semantic-vector-search)、[查询](/docs/{{version}}/queries#vector-similarity-clauses) 和 [AI SDK](/docs/{{version}}/ai-sdk#embeddings) 中。

这些功能使构建使用 PostgreSQL + `pgvector` 的 AI 驱动搜索体验变得简单直接，包括对直接从字符串生成的嵌入进行相似度搜索。

例如，你可以直接从查询构造器运行语义相似度搜索：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```
