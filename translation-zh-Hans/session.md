# HTTP 会话

- [简介](#introduction)
    - [配置](#configuration)
    - [驱动程序前提条件](#driver-prerequisites)
- [与会话交互](#interacting-with-the-session)
    - [检索数据](#retrieving-data)
    - [存储数据](#storing-data)
    - [闪存数据](#flash-data)
    - [删除数据](#deleting-data)
    - [重新生成会话 ID](#regenerating-the-session-id)
- [会话缓存](#session-cache)
- [会话阻塞](#session-blocking)
- [添加自定义会话驱动程序](#adding-custom-session-drivers)
    - [实现驱动程序](#implementing-the-driver)
    - [注册驱动程序](#registering-the-driver)

<a name="introduction"></a>
## 简介

由于 HTTP 驱动的应用程序是无状态的，会话提供了一种在多个请求之间存储用户信息的方法。该用户信息通常存储在一个持久存储 / 后端中，后续请求可以访问它。

Laravel 附带了多种会话后端，可以通过富有表现力的统一 API 进行访问。其中包括对 [Memcached](https://memcached.org)、[Redis](https://redis.io) 和数据库等流行后端的支持。

<a name="configuration"></a>
### 配置

应用程序的会话配置文件位于 `config/session.php`。请务必查看此文件中可用的选项。默认情况下，Laravel 配置为使用 `database` 会话驱动程序。

会话的 `driver` 配置选项定义了每次请求的会话数据将存储在何处。Laravel 包含多种驱动程序：

<div class="content-list" markdown="1">

- `file` - 会话存储在 `storage/framework/sessions` 中。
- `cookie` - 会话存储在安全的加密 Cookie 中。
- `database` - 会话存储在关系数据库中。
- `memcached` / `redis` - 会话存储在这些快速、基于缓存的存储之一中。
- `dynamodb` - 会话存储在 AWS DynamoDB 中。
- `array` - 会话存储在 PHP 数组中，不会被持久化。

</div>

> [!NOTE]
> 数组驱动程序主要用于[测试](/docs/{{version}}/testing)，并阻止会话中存储的数据被持久化。

<a name="driver-prerequisites"></a>
### 驱动程序前提条件

<a name="database"></a>
#### 数据库

使用 `database` 会话驱动程序时，需要确保有一个用于保存会话数据的数据库表。通常，这包含在 Laravel 默认的 `0001_01_01_000000_create_users_table.php` [数据库迁移](/docs/{{version}}/migrations)中；但是，如果由于任何原因没有 `sessions` 表，可以使用 `make:session-table` Artisan 命令生成此迁移：

```shell
php artisan make:session-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

在 Laravel 中使用 Redis 会话之前，你需要通过 PECL 安装 PhpRedis PHP 扩展，或通过 Composer 安装 `predis/predis` 包。有关配置 Redis 的更多信息，请参阅 Laravel 的 [Redis 文档](/docs/{{version}}/redis#configuration)。

> [!NOTE]
> `SESSION_CONNECTION` 环境变量，或 `connection` 选项（位于 `session.php` 配置文件中），可用于指定会话存储使用哪个 Redis 连接。

<a name="interacting-with-the-session"></a>
## 与会话交互

<a name="retrieving-data"></a>
### 检索数据

在 Laravel 中处理会话数据主要有两种方式：全局 `session` 辅助函数，以及通过 `Request` 实例。首先，我们来看看如何通过 `Request` 实例访问会话，你可以在路由闭包或控制器方法中通过类型提示声明该实例。请记住，控制器方法的依赖项会通过 Laravel [服务容器](/docs/{{version}}/container)自动注入：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(Request $request, string $id): View
    {
        $value = $request->session()->get('key');

        // ...

        $user = $this->users->find($id);

        return view('user.profile', ['user' => $user]);
    }
}
```

当你从会话中检索某项时，也可以将默认值作为第二个参数传递给 `get` 方法。如果指定键在会话中不存在，则将返回此默认值。如果将闭包作为默认值传递给 `get` 方法，且请求的键不存在，则该闭包将被执行并返回其结果：

```php
$value = $request->session()->get('key', 'default');

$value = $request->session()->get('key', function () {
    return 'default';
});
```

<a name="the-global-session-helper"></a>
#### 全局 Session 辅助函数

你也可以使用全局 `session` PHP 函数来检索和存储会话中的数据。当 `session` 辅助函数以单个字符串参数调用时，它将返回该会话键的值。当以键 / 值对数组调用该辅助函数时，这些值将被存储到会话中：

```php
Route::get('/home', function () {
    // Retrieve a piece of data from the session...
    $value = session('key');

    // Specifying a default value...
    $value = session('key', 'default');

    // Store a piece of data in the session...
    session(['key' => 'value']);
});
```

> [!NOTE]
> 通过 HTTP 请求实例使用会话与使用全局 `session` 辅助函数之间几乎没有实际区别。两种方法都可以通过所有测试用例中可用的 `assertSessionHas` 方法进行[测试](/docs/{{version}}/testing)。

<a name="retrieving-all-session-data"></a>
#### 检索所有会话数据

如果希望检索会话中的所有数据，可以使用 `all` 方法：

```php
$data = $request->session()->all();
```

<a name="retrieving-a-portion-of-the-session-data"></a>
#### 检索部分会话数据

`only` 和 `except` 方法可用于检索会话数据的子集：

```php
$data = $request->session()->only(['username', 'email']);

$data = $request->session()->except(['username', 'email']);
```

<a name="determining-if-an-item-exists-in-the-session"></a>
#### 判断会话中是否存在某项

要判断会话中是否存在某项，可以使用 `has` 方法。如果该项存在且不为 `null`，`has` 方法返回 `true`：

```php
if ($request->session()->has('users')) {
    // ...
}
```

要判断会话中是否存在某项（即使其值为 `null`），可以使用 `exists` 方法：

```php
if ($request->session()->exists('users')) {
    // ...
}
```

要判断会话中是否不存在某项，可以使用 `missing` 方法。如果该项不存在，`missing` 方法返回 `true`：

```php
if ($request->session()->missing('users')) {
    // ...
}
```

<a name="storing-data"></a>
### 存储数据

要将数据存储到会话中，通常使用请求实例的 `put` 方法或全局 `session` 辅助函数：

```php
// Via a request instance...
$request->session()->put('key', 'value');

// Via the global "session" helper...
session(['key' => 'value']);
```

<a name="pushing-to-array-session-values"></a>
#### 推送到数组类型的会话值

`push` 方法可用于向作为数组的会话值追加新值。例如，如果 `user.teams` 键包含一个团队名称数组，你可以像这样向该数组追加新值：

```php
$request->session()->push('user.teams', 'developers');
```

<a name="retrieving-deleting-an-item"></a>
#### 检索并删除某项

`pull` 方法将在一条语句中从会话中检索并删除某项：

```php
$value = $request->session()->pull('key', 'default');
```

<a name="incrementing-and-decrementing-session-values"></a>
#### 递增和递减会话值

如果会话数据包含一个你希望递增或递减的整数，可以使用 `increment` 和 `decrement` 方法：

```php
$request->session()->increment('count');

$request->session()->increment('count', $incrementBy = 2);

$request->session()->decrement('count');

$request->session()->decrement('count', $decrementBy = 2);
```

<a name="flash-data"></a>
### 闪存数据

有时你可能希望在会话中存储一些数据项以供下一个请求使用。你可以使用 `flash` 方法来实现。使用此方法存储在会话中的数据将立即可用，并在后续 HTTP 请求期间也可用。在后续 HTTP 请求之后，闪存的数据将被删除。闪存数据主要用于短期的状态消息：

```php
$request->session()->flash('status', 'Task was successful!');
```

如果你需要将闪存数据保留多个请求，可以使用 `reflash` 方法，该方法会将所有闪存数据再保留一个请求。如果只需要保留特定的闪存数据，可以使用 `keep` 方法：

```php
$request->session()->reflash();

$request->session()->keep(['username', 'email']);
```

如果只需要在当前请求中保留闪存数据，可以使用 `now` 方法：

```php
$request->session()->now('status', 'Task was successful!');
```

<a name="deleting-data"></a>
### 删除数据

`forget` 方法将从会话中删除一项数据。如果要删除会话中的所有数据，可以使用 `flush` 方法：

```php
// Forget a single key...
$request->session()->forget('name');

// Forget multiple keys...
$request->session()->forget(['name', 'status']);

$request->session()->flush();
```

<a name="regenerating-the-session-id"></a>
### 重新生成会话 ID

重新生成会话 ID 通常是为了防止恶意用户利用[会话固定](https://owasp.org/www-community/attacks/Session_fixation)攻击你的应用程序。

如果你使用的是 Laravel [应用程序入门套件](/docs/{{version}}/starter-kits)或 [Laravel Fortify](/docs/{{version}}/fortify) 之一，Laravel 会在认证期间自动重新生成会话 ID；但是，如果你需要手动重新生成会话 ID，可以使用 `regenerate` 方法：

```php
$request->session()->regenerate();
```

如果你需要重新生成会话 ID 并在一条语句中删除会话中的所有数据，可以使用 `invalidate` 方法：

```php
$request->session()->invalidate();
```

<a name="session-cache"></a>
## 会话缓存

Laravel 的会话缓存提供了一种便捷的方式来缓存限定于单个用户会话的数据。与全局应用程序缓存不同，会话缓存数据会自动按会话隔离，并在会话过期或销毁时被清理。会话缓存支持所有熟悉的 [Laravel 缓存方法](/docs/{{version}}/cache)，如 `get`、`put`、`remember`、`forget` 等，但作用域限定于当前会话。

会话缓存非常适合存储临时的、特定于用户的数据，这些数据你希望在同一会话内的多个请求之间持久保存，但不需要永久存储。这包括表单数据、临时计算、API 响应，或任何其他应绑定到特定用户会话的临时数据。

你可以通过会话上的 `cache` 方法访问会话缓存：

```php
$discount = $request->session()->cache()->get('discount');

$request->session()->cache()->put(
    'discount', 10, now()->plus(minutes: 5)
);
```

有关 Laravel 缓存方法的更多信息，请参阅[缓存文档](/docs/{{version}}/cache)。

<a name="session-blocking"></a>
## 会话阻塞

> [!WARNING]
> 要使用会话阻塞，你的应用程序必须使用支持[原子锁](/docs/{{version}}/cache#atomic-locks)的缓存驱动程序。目前，这些缓存驱动程序包括 `memcached`、`dynamodb`、`redis`、`mongodb`（包含在官方 `mongodb/laravel-mongodb` 包中）、`database`、`file` 和 `array` 驱动程序。此外，你不能使用 `cookie` 会话驱动程序。

默认情况下，Laravel 允许使用相同会话的请求并发执行。因此，例如，如果你使用 JavaScript HTTP 库向你的应用程序发出两个 HTTP 请求，它们将同时执行。对许多应用程序来说这不是问题；但是，在少数向两个不同的应用程序端点发出并发请求且两者都写入会话的应用程序中，可能会发生会话数据丢失。

为了缓解此问题，Laravel 提供了限制给定会话并发请求的功能。要开始使用，你只需在路由定义上链式调用 `block` 方法。在此示例中，传入的 `/profile` 端点请求将获取一个会话锁。在此锁被持有期间，任何共享相同会话 ID 的传入 `/profile` 或 `/order` 端点请求都将等待第一个请求执行完成后再继续执行：

```php
Route::post('/profile', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);

Route::post('/order', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);
```

`block` 方法接受两个可选参数。`block` 方法接受的第一个参数是会话锁在被释放之前应持有的最大秒数。当然，如果请求在此时间之前执行完成，锁将被提前释放。

`block` 方法接受的第二个参数是请求在尝试获取会话锁时应等待的秒数。如果请求无法在给定的秒数内获取会话锁，将抛出 `Illuminate\Contracts\Cache\LockTimeoutException`。

如果这两个参数都未传递，锁的持有时间最长为 10 秒，请求在尝试获取锁时最多等待 10 秒：

```php
Route::post('/profile', function () {
    // ...
})->block();
```

<a name="adding-custom-session-drivers"></a>
## 添加自定义会话驱动程序

<a name="implementing-the-driver"></a>
### 实现驱动程序

如果现有的会话驱动程序都不符合你的应用程序需求，Laravel 允许你编写自己的会话处理器。你的自定义会话驱动程序应实现 PHP 内置的 `SessionHandlerInterface`。此接口只包含几个简单的方法。一个 MongoDB 存根实现如下所示：

```php
<?php

namespace App\Extensions;

class MongoSessionHandler implements \SessionHandlerInterface
{
    public function open($savePath, $sessionName) {}
    public function close() {}
    public function read($sessionId) {}
    public function write($sessionId, $data) {}
    public function destroy($sessionId) {}
    public function gc($lifetime) {}
}
```

由于 Laravel 没有包含用于存放你的扩展的默认目录，你可以将它们自由放置在任意位置。在此示例中，我们创建了一个 `Extensions` 目录来存放 `MongoSessionHandler`。

由于这些方法的用途不太容易理解，以下是每个方法用途的概述：

<div class="content-list" markdown="1">

- `open` 方法通常用于基于文件的会话存储系统。由于 Laravel 附带了 `file` 会话驱动程序，你很少需要在此方法中放置任何内容。你只需将此方法留空即可。
- `close` 方法与 `open` 方法一样，通常也可以忽略。对于大多数驱动程序，并不需要它。
- `read` 方法应返回与给定 `$sessionId` 关联的会话数据的字符串版本。在你的驱动程序中检索或存储会话数据时，无需进行任何序列化或其他编码，因为 Laravel 会为你执行序列化。
- `write` 方法应将给定的 `$data` 字符串写入与 `$sessionId` 关联的某个持久存储系统，例如 MongoDB 或你选择的其他存储系统。同样，你不应执行任何序列化 —— Laravel 已经为你处理好了。
- `destroy` 方法应从持久存储中移除与 `$sessionId` 关联的数据。
- `gc` 方法应销毁所有存在时间超过给定 `$lifetime`（一个秒数）的会话数据。对于像 Memcached 和 Redis 这样的自动过期系统，此方法可以留空。

</div>

<a name="registering-the-driver"></a>
### 注册驱动程序

驱动程序实现后，你就可以将其注册到 Laravel。要向 Laravel 的会话后端添加其他驱动程序，可以使用 `Session` [门面](/docs/{{version}}/facades)提供的 `extend` 方法。你应该在[服务提供者](/docs/{{version}}/providers)的 `boot` 方法中调用 `extend` 方法。你可以在现有的 `App\Providers\AppServiceProvider` 中执行此操作，也可以创建一个全新的服务提供者：

```php
<?php

namespace App\Providers;

use App\Extensions\MongoSessionHandler;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Session;
use Illuminate\Support\ServiceProvider;

class SessionServiceProvider extends ServiceProvider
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
        Session::extend('mongo', function (Application $app) {
            // Return an implementation of SessionHandlerInterface...
            return new MongoSessionHandler;
        });
    }
}
```

会话驱动程序注册后，你可以使用 `SESSION_DRIVER` 环境变量或在应用程序的 `config/session.php` 配置文件中，将 `mongo` 驱动程序指定为应用程序的会话驱动程序。
