# 升级指南

- [从 12.x 升级到 13.0](#upgrade-13.0)
    - [使用 AI 升级](#upgrading-using-ai)

<a name="high-impact-changes"></a>
## 高影响变更

<div class="content-list" markdown="1">

- [更新依赖项](#updating-dependencies)
- [更新 Laravel 安装程序](#updating-the-laravel-installer)
- [请求伪造防护](#request-forgery-protection)

</div>

<a name="medium-impact-changes"></a>
## 中等影响变更

<div class="content-list" markdown="1">

- [缓存 `serializable_classes` 配置](#cache-serializable_classes-configuration)
- [在 MySQL 或 MariaDB 中使用数据库 `upsert`](#database-upsert-mariadb-mysql)

</div>

<a name="low-impact-changes"></a>
## 低影响变更

<div class="content-list" markdown="1">

- [缓存前缀与会话 Cookie 名称](#cache-prefixes-and-session-cookie-names)
- [集合模型序列化恢复预加载关系](#collection-model-serialization-restores-eager-loaded-relations)
- [`Container::call` 与可空类默认值](#containercall-and-nullable-class-defaults)
- [域名路由注册优先级](#domain-route-registration-precedence)
- [嵌套 Where 条件中的全局作用域移除](#global-scope-removal-in-nested-where-conditions)
- [`JobAttempted` 事件的异常载荷](#jobattempted-event-exception-payload)
- [管理器 `extend` 回调绑定](#manager-extend-callback-binding)
- [带 `JOIN`、`ORDER BY` 和 `LIMIT` 的 MySQL `DELETE` 查询](#mysql-delete-queries-with-join-order-by-and-limit)
- [分页 Bootstrap 视图名称](#pagination-bootstrap-view-names)
- [多态中间表名称生成](#polymorphic-pivot-table-name-generation)
- [`QueueBusy` 事件属性重命名](#queuebusy-event-property-rename)
- [会话 `serialization` 配置](#session-serialization-configuration)
- [`Str` 工厂在测试之间重置](#str-factories-reset-between-tests)

</div>

<a name="upgrade-13.0"></a>
## 从 12.x 升级到 13.0

#### 预计升级时间：10 分钟

> [!NOTE]
> 我们尝试记录所有可能的破坏性变更。由于其中一些破坏性变更位于框架中不常使用的部分，实际上可能只有部分变更会影响你的应用程序。为节省时间，你可以使用 [Shift](https://laravelshift.com)。Shift 是一个社区维护的服务，可自动化执行 Laravel 升级。

<a name="upgrading-using-ai"></a>
### 使用 AI 升级

你可以借助 [Laravel Boost](https://github.com/laravel/boost) 自动完成升级。Boost 是第一方 MCP 服务器，可为你的 AI 助手提供引导式升级提示——一旦安装在任何 Laravel 12 应用程序中，即可在 Claude Code、Cursor、OpenCode、Gemini 或 VS Code 中使用 `/upgrade-laravel-v13` 斜杠命令开始升级到 Laravel 13。该命令需要 Laravel Boost `^2.0`。

<a name="updating-dependencies"></a>
### 更新依赖项

**影响可能性：高**

你应该更新应用程序的 `composer.json` 文件中的以下依赖项：

<div class="content-list" markdown="1">

- `laravel/framework` 更新到 `^13.0`
- `laravel/boost` 更新到 `^2.0`
- `laravel/tinker` 更新到 `^3.0`
- `phpunit/phpunit` 更新到 `^12.0`
- `pestphp/pest` 更新到 `^4.0`

</div>

<a name="updating-the-laravel-installer"></a>
### 更新 Laravel 安装程序

如果你使用 Laravel 安装程序 CLI 工具来创建新的 Laravel 应用程序，你应该更新已安装的安装程序，以兼容 Laravel 13.x。

如果你通过 `composer global require` 安装了 Laravel 安装程序，可以使用 `composer global update` 更新它：

```shell
composer global update laravel/installer
```

或者，如果你使用的是 [Laravel Herd](https://herd.laravel.com) 随附的 Laravel 安装程序副本，你应该将 Herd 更新到最新版本。

<a name="cache"></a>
### 缓存

<a name="cache-prefixes-and-session-cookie-names"></a>
#### 缓存前缀与会话 Cookie 名称

**影响可能性：低**

Laravel 默认的缓存和 Redis 键前缀现在使用带连字符的后缀。

在大多数应用程序中，此变更并不适用，因为应用程序级别的配置文件已经定义了这些值。这主要影响那些在缺少相应应用程序配置值时依赖框架级回退配置的应用程序。

如果你的应用程序依赖这些生成的默认值，升级后缓存键和会话 Cookie 名称可能会发生变化：

```php
// Laravel <= 12.x
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_cache_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_database_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_session';

// Laravel >= 13.x
Str::slug((string) env('APP_NAME', 'laravel')).'-cache-';
Str::slug((string) env('APP_NAME', 'laravel')).'-database-';
Str::slug((string) env('APP_NAME', 'laravel')).'-session';
```

要保留之前的行为，请在环境中显式配置 `CACHE_PREFIX`、`REDIS_PREFIX` 和 `SESSION_COOKIE`。

<a name="store-and-repository-contracts-touch"></a>
#### `Store` 与 `Repository` 契约：`touch`

**影响可能性：极低**

缓存契约现在包含一个 `touch` 方法，用于延长缓存项的 TTL。如果你维护自定义的缓存存储实现，应该添加此方法：

```php
// Illuminate\Contracts\Cache\Store
public function touch($key, $seconds);
```

<a name="cache-serializable_classes-configuration"></a>
#### 缓存 `serializable_classes` 配置

**影响可能性：中**

应用程序默认的 `cache` 配置现在包含一个设置为 `false` 的 `serializable_classes` 选项。这会强化缓存反序列化行为，有助于在应用程序的 `APP_KEY` 泄露时防止 PHP 反序列化 gadget 链攻击。如果你的应用程序有意在缓存中存储 PHP 对象，你应该显式列出可能被反序列化的类：

```php
'serializable_classes' => [
    App\Data\CachedDashboardStats::class,
    App\Support\CachedPricingSnapshot::class,
],
```

如果你的应用程序之前依赖反序列化任意缓存对象，你需要将该用法迁移到显式的类允许列表，或迁移到非对象的缓存载荷（例如数组）。

<a name="container"></a>
### 容器

<a name="containercall-and-nullable-class-defaults"></a>
#### `Container::call` 与可空类默认值

**影响可能性：低**

`Container::call` 现在在不存在绑定时会遵循可空类参数的默认值，与 Laravel 12 引入的构造函数注入行为保持一致：

```php
$container->call(function (?Carbon $date = null) {
    return $date;
});

// Laravel <= 12.x: Carbon instance
// Laravel >= 13.x: null
```

如果你的方法调用注入逻辑依赖之前的行为，可能需要更新它。

<a name="contracts"></a>
### 契约

<a name="dispatcher-contract-dispatchafterresponse"></a>
#### `Dispatcher` 契约：`dispatchAfterResponse`

**影响可能性：极低**

`Illuminate\Contracts\Bus\Dispatcher` 契约现在包含 `dispatchAfterResponse($command, $handler = null)` 方法。

如果你维护自定义的分发器实现，请将该方法添加到你的类中。

<a name="responsefactory-contract-eventstream"></a>
#### `ResponseFactory` 契约：`eventStream`

**影响可能性：极低**

`Illuminate\Contracts\Routing\ResponseFactory` 契约现在包含 `eventStream` 签名。

如果你维护此契约的自定义实现，应该添加此方法。

<a name="mustverifyemail-contract-markemailasunverified"></a>
#### `MustVerifyEmail` 契约：`markEmailAsUnverified`

**影响可能性：极低**

`Illuminate\Contracts\Auth\MustVerifyEmail` 契约现在包含 `markEmailAsUnverified()`。

如果你提供此契约的自定义实现，请添加此方法以保持兼容。

<a name="database"></a>
### 数据库

<a name="database-upsert-mariadb-mysql"></a>
#### 在 MySQL 或 MariaDB 中使用数据库 `upsert`

**影响可能性：中**

Laravel 现在会验证调用方是否为 `uniqueBy` 提供了非空值，并且会抛出 `InvalidArgumentException`，而不是生成无效的 SQL。

尽管 MariaDB 和 MySQL 数据库驱动程序会忽略 `uniqueBy` 值，并始终使用表的主索引和唯一索引来检测已存在的记录，但该验证仍然适用。如果 `uniqueBy` 为空，将抛出 `InvalidArgumentException`。

<a name="mysql-delete-queries-with-join-order-by-and-limit"></a>
#### 带 `JOIN`、`ORDER BY` 和 `LIMIT` 的 MySQL `DELETE` 查询

**影响可能性：低**

Laravel 现在会针对 MySQL 语法编译完整的 `DELETE ... JOIN` 查询，包括 `ORDER BY` 和 `LIMIT`。

在之前的版本中，`ORDER BY` / `LIMIT` 子句在带连接的删除操作中可能被静默忽略。在 Laravel 13 中，这些子句会被包含在生成的 SQL 中。因此，不支持此语法的数据库引擎（MySQL 以及 11.8.1 之前的 MariaDB）现在可能会抛出 `QueryException`，而不再执行无限制的删除。

<a name="eloquent"></a>
### Eloquent

<a name="model-booting-and-nested-instantiation"></a>
#### 模型启动与嵌套实例化

**影响可能性：极低**

在模型仍处于启动过程中时创建该模型的新实例现在被禁止，并会抛出 `LogicException`。

这会影响在模型的 `boot` 方法或 trait 的 `boot*` 方法内部实例化模型的代码：

```php
protected static function boot()
{
    parent::boot();

    // No longer allowed during booting...
    (new static())->getTable();
}
```

请将此逻辑移到启动周期之外，以避免嵌套启动。

<a name="polymorphic-pivot-table-name-generation"></a>
#### 多态中间表名称生成

**影响可能性：低**

当使用自定义 pivot 模型类为多态 pivot 模型推断表名时，Laravel 现在会生成复数形式的名称。

如果你的应用程序依赖多态 pivot 表之前推断出的单数名称，并且使用了自定义 pivot 类，你应该在 pivot 模型上显式定义表名。

<a name="collection-model-serialization-restores-eager-loaded-relations"></a>
#### 集合模型序列化恢复预加载关系

**影响可能性：低**

当 Eloquent 模型集合被序列化并恢复时（例如在队列任务中），现在会恢复集合中模型的预加载关系。

如果你的代码依赖于反序列化后不包含这些关系，你可能需要调整该逻辑。

<a name="http-client"></a>
### HTTP 客户端

<a name="http-client-response-throw-and-throwif-signatures"></a>
#### HTTP 客户端 `Response::throw` 与 `throwIf` 签名

**影响可能性：极低**

HTTP 客户端响应方法现在在方法签名中声明它们的回调参数：

```php
public function throw($callback = null);
public function throwIf($condition, $callback = null);
```

如果你在自定义响应类中重写了这些方法，请确保方法签名兼容。

<a name="notifications"></a>
### 通知

<a name="default-password-reset-subject"></a>
#### 默认的密码重置主题

**影响可能性：极低**

Laravel 默认的密码重置邮件主题已更改：

```text
// Laravel <= 12.x
Reset Password Notification

// Laravel >= 13.x
Reset your password
```

如果你的测试、断言或翻译覆盖依赖之前的默认字符串，请相应更新。

<a name="queued-notifications-and-missing-models"></a>
#### 队列化通知与缺失模型

**影响可能性：极低**

队列化通知现在会遵循通知类上定义的 `#[DeleteWhenMissingModels]` 属性和 `$deleteWhenMissingModels` 成员属性。

在之前的版本中，在你预期这些任务会被删除的情况下，缺失的模型仍可能导致队列化通知任务失败。

<a name="queue"></a>
### 队列

<a name="jobattempted-event-exception-payload"></a>
#### `JobAttempted` 事件异常载荷

**影响可能性：低**

`Illuminate\Queue\Events\JobAttempted` 事件现在通过 `$exception` 暴露异常对象（或 `null`），取代了之前的布尔属性 `$exceptionOccurred`：

```php
// Laravel <= 12.x
$event->exceptionOccurred;

// Laravel >= 13.x
$event->exception;
```

如果你监听此事件，请相应更新监听器代码。

<a name="queuebusy-event-property-rename"></a>
#### `QueueBusy` 事件属性重命名

**影响可能性：低**

`Illuminate\Queue\Events\QueueBusy` 事件属性 `$connection` 已重命名为 `$connectionName`，以与其他队列事件保持一致。

如果你的监听器引用了 `$connection`，请将其更新为 `$connectionName`。

<a name="queue-contract-method-additions"></a>
#### `Queue` 契约方法新增

**影响可能性：极低**

`Illuminate\Contracts\Queue\Queue` 契约现在包含队列大小检查方法，这些方法之前仅在文档注释中声明。

如果你维护此契约的自定义队列驱动程序实现，请为以下方法添加实现：

<div class="content-list" markdown="1">

- `pendingSize`
- `delayedSize`
- `reservedSize`
- `creationTimeOfOldestPendingJob`

</div>

<a name="routing"></a>
### 路由

<a name="domain-route-registration-precedence"></a>
#### 域名路由注册优先级

**影响可能性：低**

在路由匹配中，带有显式域名的路由现在会优先于非域名路由。

这使得通配所有子域名的路由即使非域名路由更早注册也能保持一致的行为。如果你的应用程序依赖之前域名路由与非域名路由之间的注册优先级，请检查路由匹配行为。

<a name="session"></a>
### 会话

<a name="session-serialization-configuration"></a>
#### 会话 `serialization` 配置

**影响可能性：低**

为了帮助防止 PHP 反序列化 gadget 链攻击，默认的应用程序骨架现在在 `config/session.php` 文件中将会话 `serialization` 选项设置为 `json`。

如果你正在升级现有应用程序并将配置文件与 Laravel 13 骨架同步，将此值从 `php` 更新为 `json` 将使所有活跃的用户会话失效。

如果你希望在升级期间无缝保留活跃会话，应确保此值保持为 `php`。但是，如果你的应用程序不在会话中存储 PHP 对象，并且你可以接受要求用户重新认证，我们建议将此值更新为 `json` 以提高安全性。

<a name="scheduling"></a>
### 调度

<a name="withscheduling-registration-timing"></a>
#### `withScheduling` 注册时机

**影响可能性：极低**

通过 `ApplicationBuilder::withScheduling()` 注册的调度现在会延迟注册，直到 `Schedule` 被解析。

如果你的应用程序依赖引导期间立即注册调度的时机，你可能需要调整该逻辑。

<a name="security"></a>
### 安全性

<a name="request-forgery-protection"></a>
#### 请求伪造防护

**影响可能性：高**

Laravel 的 CSRF 中间件已从 `VerifyCsrfToken` 重命名为 `PreventRequestForgery`，并且现在包含使用 `Sec-Fetch-Site` 标头的请求来源验证。

`VerifyCsrfToken` 和 `ValidateCsrfToken` 仍作为已弃用的别名保留，但直接引用应更新为 `PreventRequestForgery`，特别是在测试或路由定义中排除中间件时：

```php
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;

// Laravel <= 12.x
->withoutMiddleware([VerifyCsrfToken::class]);

// Laravel >= 13.x
->withoutMiddleware([PreventRequestForgery::class]);
```

中间件配置 API 现在还提供 `preventRequestForgery(...)`。

<a name="support"></a>
### 支持

<a name="manager-extend-callback-binding"></a>
#### 管理器 `extend` 回调绑定

**影响可能性：低**

通过管理器 `extend` 方法注册的自定义驱动程序闭包现在会绑定到管理器实例。

如果你之前在这些回调中依赖另一个绑定对象（例如服务提供者实例）作为 `$this`，你应该通过 `use (...)` 让闭包捕获这些值。

<a name="str-factories-reset-between-tests"></a>
#### `Str` 工厂在测试之间重置

**影响可能性：低**

Laravel 现在会在测试清理期间重置自定义的 `Str` 工厂。

如果你的测试依赖自定义的 UUID / ULID / 随机字符串工厂在测试方法之间保持存在，你应该在每个相关的测试或设置钩子中设置它们。

<a name="jsfrom-uses-unescaped-unicode-by-default"></a>
#### `Js::from` 默认使用未转义的 Unicode

**影响可能性：极低**

`Illuminate\Support\Js::from` 现在默认使用 `JSON_UNESCAPED_UNICODE`。

如果你的测试或前端输出比较依赖转义的 Unicode 序列（例如 `\u00e8`），请更新你的预期。

<a name="utilities"></a>
### 实用工具

<a name="symfony-polyfill"></a>
#### Symfony PHP 8.5 polyfill 与全局函数冲突

**影响可能性：低**

Laravel 13 引入了对 `symfony/polyfill-php85` 的依赖。在低于 8.5 的 PHP 版本上，此 polyfill 会定义 `array_first()` 和 `array_last()` 等全局函数，除非它们在引导期间更早地已被定义。

这些函数可能会与遗留的辅助函数包（如 `laravel/helpers`）或使用相同名称的自定义全局辅助函数冲突。例如，历史上的 `array_first()` 辅助函数接受一个回调来返回第一个匹配的元素，而 polyfill 版本只返回数组的第一个元素。

为避免冲突并确保跨 PHP 版本的一致行为，你应该优先使用 `Illuminate\Support\Arr` 方法：

```php
use Illuminate\Support\Arr;

Arr::first($array, function ($value) {
  return /* condition */;
});
```

<a name="views"></a>
### 视图

<a name="pagination-bootstrap-view-names"></a>
#### 分页 Bootstrap 视图名称

**影响可能性：低**

Bootstrap 3 默认分页视图的内部名称现已明确：

```text
// Laravel <= 12.x
pagination::default
pagination::simple-default

// Laravel >= 13.x
pagination::bootstrap-3
pagination::simple-bootstrap-3
```

如果你的应用程序直接引用了旧的分页视图名称，请更新这些引用。

<a name="eloquent-global-scopes"></a>
### Eloquent 全局作用域

<a name="global-scope-removal-in-nested-where-conditions"></a>
#### 嵌套 Where 条件中的全局作用域移除

**影响可能性：低**

在嵌套的 `where` 闭包内部移除的全局作用域现在会应用于整个查询。在之前的版本中，Laravel 会静默忽略它们，并仍然将该作用域应用于外层查询。这会影响传递给 `where`、`orWhere`、`whereNot` 和 `orWhereNot` 的闭包，这些闭包调用了 `withoutGlobalScope`、`withoutGlobalScopes` 或移除了全局作用域的局部作用域（例如 `onlyTrashed`）：

```php
User::where(function ($query) {
    $query->withoutGlobalScope('active');
})->get();

// Laravel <= 12.x: the "active" scope is still applied
// Laravel >= 13.x: the "active" scope is removed from the entire query
```

由于作用域不再应用于外层查询，这些查询现在可能会返回之前被排除的记录。如果你的应用程序依赖旧行为，请移除嵌套闭包中移除作用域的调用。如果你确实打算移除作用域，请改为在外层构建器上调用，例如 `User::withoutGlobalScope('active')->where(...)`。

<a name="miscellaneous"></a>
### 其他

我们还建议你查看 `laravel/laravel` [GitHub 仓库](https://github.com/laravel/laravel)中的变更。虽然这些变更中有许多不是必需的，但你可能希望将这些文件与你的应用程序保持同步。本升级指南将涵盖其中一些变更，但其他变更（例如配置文件或注释的变更）则不会涵盖。你可以使用 [GitHub 比较工具](https://github.com/laravel/laravel/compare/12.x...13.x)轻松查看这些变更，并选择对你重要的更新。
