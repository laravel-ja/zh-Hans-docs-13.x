# 速率限制

- [简介](#introduction)
    - [缓存配置](#cache-configuration)
- [基本用法](#basic-usage)
    - [手动增加尝试次数](#manually-incrementing-attempts)
    - [清除尝试次数](#clearing-attempts)

<a name="introduction"></a>
## 简介

Laravel 提供了一个简单易用的速率限制抽象，它与应用程序的[缓存](cache)结合，可以轻松地限制指定时间窗口内的任何操作。

> [!NOTE]
> 如果你对限制传入 HTTP 请求的速率感兴趣，请查阅[速率限制器中间件文档](/docs/{{version}}/routing#rate-limiting)。

<a name="cache-configuration"></a>
### 缓存配置

通常，速率限制器使用应用程序 `cache` 配置文件中 `default` 键定义的默认应用程序缓存。不过，你可以通过在应用程序的 `cache` 配置文件中定义 `limiter` 键，来指定速率限制器应使用哪个缓存驱动程序：

```php
'default' => env('CACHE_STORE', 'database'),

'limiter' => 'redis', // [tl! add]
```

<a name="basic-usage"></a>
## 基本用法

可以使用 `Illuminate\Support\Facades\RateLimiter` 门面与速率限制器进行交互。速率限制器提供的最简单的方法是 `attempt` 方法，它会在给定的秒数内对给定的回调进行速率限制。

当回调没有剩余的尝试次数时，`attempt` 方法会返回 `false`；否则，`attempt` 方法将返回回调的结果或 `true`。`attempt` 方法接受的第一个参数是速率限制器的“键”，它可以是你选择的、代表正在被限制的操作的任何字符串：

```php
use Illuminate\Support\Facades\RateLimiter;

$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perMinute = 5,
    function() {
        // Send message...
    }
);

if (! $executed) {
    return 'Too many messages sent!';
}
```

如有必要，你可以向 `attempt` 方法提供第四个参数，即“衰减率”，也就是可用尝试次数重置之前的秒数。例如，我们可以修改上面的示例，允许每两分钟进行五次尝试：

```php
$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perTwoMinutes = 5,
    function() {
        // Send message...
    },
    $decayRate = 120,
);
```

<a name="manually-incrementing-attempts"></a>
### 手动增加尝试次数

如果你想手动与速率限制器交互，还有许多其他方法可用。例如，你可以调用 `tooManyAttempts` 方法，判断给定的速率限制器键是否已超过每分钟允许的最大尝试次数：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    return 'Too many attempts!';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

在对可能接收大量并发请求的端点进行速率限制时，你可能希望检查 `increment` 方法返回的值，而不是将 `tooManyAttempts` 和 `increment` 作为两个独立操作使用。在使用 `redis`、`memcached` 或 `database` 缓存存储时，该值会以原子方式递增，确保每个并发请求获得唯一的计数：

```php
use Illuminate\Support\Facades\RateLimiter;

$perMinute = 5;

if (RateLimiter::increment('send-message:'.$user->id) > $perMinute) {
    return 'Too many attempts!';
}

// Send message...
```

或者，你可以使用 `remaining` 方法获取给定键剩余的尝试次数。如果给定键还有剩余的重试次数，你可以调用 `increment` 方法来增加总尝试次数：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::remaining('send-message:'.$user->id, $perMinute = 5)) {
    RateLimiter::increment('send-message:'.$user->id);

    // Send message...
}
```

如果你想将给定速率限制器键的值一次增加超过 1，可以向 `increment` 方法提供所需的增量：

```php
RateLimiter::increment('send-message:'.$user->id, amount: 5);
```

<a name="determining-limiter-availability"></a>
#### 确定限制器的可用性

当某个键没有剩余的尝试次数时，`availableIn` 方法会返回还需等待多少秒才能再次获得可用的尝试次数：

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    $seconds = RateLimiter::availableIn('send-message:'.$user->id);

    return 'You may try again in '.$seconds.' seconds.';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

<a name="clearing-attempts"></a>
### 清除尝试次数

你可以使用 `clear` 方法重置给定速率限制器键的尝试次数。例如，当某条消息被接收者读取时，你可以重置其尝试次数：

```php
use App\Models\Message;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Mark the message as read.
 */
public function read(Message $message): Message
{
    $message->markAsRead();

    RateLimiter::clear('send-message:'.$message->user_id);

    return $message;
}
```
