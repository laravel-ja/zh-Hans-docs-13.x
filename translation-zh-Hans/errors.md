# 错误处理

- [介绍](#introduction)
- [配置](#configuration)
- [处理异常](#handling-exceptions)
    - [报告异常](#reporting-exceptions)
    - [异常日志级别](#exception-log-levels)
    - [按类型忽略异常](#ignoring-exceptions-by-type)
    - [渲染异常](#rendering-exceptions)
    - [可报告与可渲染的异常](#renderable-exceptions)
- [对已报告的异常进行节流](#throttling-reported-exceptions)
- [HTTP 异常](#http-exceptions)
    - [自定义 HTTP 错误页面](#custom-http-error-pages)

<a name="introduction"></a>
## 介绍

当你开始一个新的 Laravel 项目时，错误和异常处理已经为你配置好了；不过，在任何时候，你都可以使用应用程序的 `bootstrap/app.php` 中的 `withExceptions` 方法来管理应用程序如何报告和渲染异常。

传递给 `withExceptions` 闭包的 `$exceptions` 对象是 `Illuminate\Foundation\Configuration\Exceptions` 的实例，负责管理你的应用程序中的异常处理。我们将在本文档中更深入地探讨这个对象。

<a name="configuration"></a>
## 配置

`config/app.php` 配置文件中的 `debug` 选项决定了实际向用户显示多少错误信息。默认情况下，该选项被设置为遵循存储在你的 `.env` 文件中的 `APP_DEBUG` 环境变量的值。

在本地开发期间，你应该将 `APP_DEBUG` 环境变量设置为 `true`。

> [!WARNING]
> 在生产环境中，`APP_DEBUG` 的值应始终为 `false`。如果该值在生产环境中被设为 `true`，你就有将敏感配置值暴露给应用程序最终用户的风险。

<a name="handling-exceptions"></a>
## 处理异常

<a name="reporting-exceptions"></a>
### 报告异常

在 Laravel 中，异常报告用于记录异常，或将异常发送到外部服务，例如 [Laravel Nightwatch](https://nightwatch.laravel.com)、[Sentry](https://github.com/getsentry/sentry-laravel) 或 [Flare](https://flareapp.io)。默认情况下，Laravel 会根据你的[日志](/docs/{{version}}/logging)配置记录异常。不过，你可以自由地以任何方式记录异常。

如果你需要以不同方式报告不同类型的异常，可以使用应用程序的 `bootstrap/app.php` 中的 `report` 异常方法来注册一个闭包，当需要报告给定类型的异常时，就会执行该闭包。Laravel 会通过检查闭包的类型提示来确定该闭包报告的是哪种类型的异常：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    });
})
```

当你使用 `report` 方法注册自定义异常报告回调时，Laravel 仍会使用应用程序的默认日志配置来记录该异常。如果你希望停止将异常传播到默认的日志堆栈，可以在定义报告回调时使用 `stop` 方法，或从回调中返回 `false`：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    })->stop();

    $exceptions->report(function (InvalidOrderException $e) {
        return false;
    });
})
```

> [!NOTE]
> 要自定义给定异常的报告方式，你也可以使用[可报告异常](/docs/{{version}}/errors#renderable-exceptions)。

<a name="global-log-context"></a>
#### 全局日志上下文

如果可用，Laravel 会自动将当前用户的 ID 作为上下文数据添加到每条异常的日志消息中。你可以使用应用程序的 `bootstrap/app.php` 文件中的 `context` 异常方法定义自己的全局上下文数据。此信息将被包含在你的应用程序写入的每条异常日志消息中：

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->context(fn () => [
        'foo' => 'bar',
    ]);
})
```

<a name="exception-log-context"></a>
#### 异常日志上下文

虽然为每条日志消息添加上下文可能很有用，但有时某个特定异常可能具有你希望包含在日志中的独有上下文。通过在应用程序的某个异常上定义 `context` 方法，你可以指定与该异常相关的任何数据，这些数据应被添加到该异常的日志条目中：

```php
<?php

namespace App\Exceptions;

use Exception;

class InvalidOrderException extends Exception
{
    // ...

    /**
     * Get the exception's context information.
     *
     * @return array<string, mixed>
     */
    public function context(): array
    {
        return ['order_id' => $this->orderId];
    }
}
```

<a name="the-report-helper"></a>
#### `report` 辅助函数

有时你可能需要报告一个异常，但继续处理当前请求。`report` 辅助函数允许你快速报告一个异常，而不向用户渲染错误页面：

```php
public function isValid(string $value): bool
{
    try {
        // Validate the value...
    } catch (Throwable $e) {
        report($e);

        return false;
    }
}
```

<a name="deduplicating-reported-exceptions"></a>
#### 对已报告的异常去重

如果你在应用程序中各处使用 `report` 函数，你可能会偶尔多次报告同一个异常，从而在日志中产生重复的条目。

如果你希望确保异常的单个实例只被报告一次，可以使用应用程序的 `bootstrap/app.php` 文件中的 `dontReportDuplicates` 异常方法：

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportDuplicates();
})
```

现在，当使用同一个异常实例调用 `report` 辅助函数时，只有第一次调用会被报告：

```php
$original = new RuntimeException('Whoops!');

report($original); // reported

try {
    throw $original;
} catch (Throwable $caught) {
    report($caught); // ignored
}

report($original); // ignored
report($caught); // ignored
```

<a name="exception-log-levels"></a>
### 异常日志级别

当消息被写入应用程序的[日志](/docs/{{version}}/logging)时，这些消息会以指定的[日志级别](/docs/{{version}}/logging#log-levels)写入，该级别表示所记录消息的严重程度或重要性。

如上所述，即使你使用 `report` 方法注册了自定义异常报告回调，Laravel 仍会使用应用程序的默认日志配置来记录该异常；不过，由于日志级别有时会影响消息被记录到哪些通道，你可能希望配置某些异常记录时所使用的日志级别。

为此，你可以使用应用程序的 `bootstrap/app.php` 文件中的 `level` 异常方法。该方法接收异常类型作为第一个参数，日志级别作为第二个参数：

```php
use PDOException;
use Psr\Log\LogLevel;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->level(PDOException::class, LogLevel::CRITICAL);
})
```

<a name="ignoring-exceptions-by-type"></a>
### 按类型忽略异常

在构建应用程序时，会有一些类型的异常是你永远不想报告的。要忽略这些异常，可以使用应用程序的 `bootstrap/app.php` 文件中的 `dontReport` 异常方法。传递给该方法的任何类都将永远不会被报告；不过，它们仍然可以拥有自定义的渲染逻辑：

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReport([
        InvalidOrderException::class,
    ]);
})
```

或者，你可以简单地用 `Illuminate\Contracts\Debug\ShouldntReport` 接口来“标记”一个异常类。当异常被该接口标记后，Laravel 的异常处理器将永远不会报告它：

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Contracts\Debug\ShouldntReport;

class PodcastProcessingException extends Exception implements ShouldntReport
{
    //
}
```

如果你需要更精细地控制何时忽略特定类型的异常，可以向 `dontReportWhen` 方法提供一个闭包：

```php
use App\Exceptions\InvalidOrderException;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportWhen(function (Throwable $e) {
        return $e instanceof PodcastProcessingException &&
               $e->reason() === 'Subscription expired';
    });
})
```

在内部，Laravel 已经为你忽略了一些类型的错误，例如由 404 HTTP 错误产生的异常、由来源不匹配生成的 403 HTTP 响应，或由无效 CSRF 令牌生成的 419 HTTP 响应。如果你想指示 Laravel 停止忽略给定类型的异常，可以使用应用程序的 `bootstrap/app.php` 文件中的 `stopIgnoring` 异常方法：

```php
use Symfony\Component\HttpKernel\Exception\HttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->stopIgnoring(HttpException::class);
})
```

<a name="rendering-exceptions"></a>
### 渲染异常

默认情况下，Laravel 异常处理器会为你将异常转换为 HTTP 响应。不过，你可以自由地为给定类型的异常注册自定义渲染闭包。你可以通过使用应用程序的 `bootstrap/app.php` 文件中的 `render` 异常方法来实现这一点。

传递给 `render` 方法的闭包应返回 `Illuminate\Http\Response` 的实例，该实例可以通过 `response` 辅助函数生成。Laravel 会通过检查闭包的类型提示来确定该闭包渲染的是哪种类型的异常：

```php
use App\Exceptions\InvalidOrderException;
use Illuminate\Http\Request;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidOrderException $e, Request $request) {
        return response()->view('errors.invalid-order', status: 500);
    });
})
```

你也可以使用 `render` 方法覆盖内置的 Laravel 或 Symfony 异常（如 `NotFoundHttpException`）的渲染行为。如果传递给 `render` 方法的闭包不返回任何值，则将使用 Laravel 的默认异常渲染：

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (NotFoundHttpException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Record not found.'
            ], 404);
        }
    });
})
```

<a name="rendering-exceptions-as-json"></a>
#### 将异常渲染为 JSON

在渲染异常时，Laravel 会根据请求的 `Accept` 标头自动判断该异常应渲染为 HTML 还是 JSON 响应。如果你希望自定义 Laravel 判断是否渲染 HTML 或 JSON 异常响应的方式，可以使用 `shouldRenderJsonWhen` 方法：

```php
use Illuminate\Http\Request;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->shouldRenderJsonWhen(function (Request $request, Throwable $e) {
        if ($request->is('admin/*')) {
            return true;
        }

        return $request->expectsJson();
    });
})
```

<a name="customizing-the-exception-response"></a>
#### 自定义异常响应

在极少数情况下，你可能需要自定义 Laravel 异常处理器渲染的整个 HTTP 响应。为此，可以使用 `respond` 方法注册一个用于自定义响应的闭包：

```php
use Symfony\Component\HttpFoundation\Response;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->respond(function (Response $response) {
        if ($response->getStatusCode() === 419) {
            return back()->with([
                'message' => 'The page expired, please try again.',
            ]);
        }

        return $response;
    });
})
```

<a name="renderable-exceptions"></a>
### 可报告与可渲染的异常

除了在应用程序的 `bootstrap/app.php` 文件中定义自定义的报告和渲染行为之外，你还可以直接在应用程序的异常上定义 `report` 和 `render` 方法。当这些方法存在时，框架将自动调用它们：

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class InvalidOrderException extends Exception
{
    /**
     * Report the exception.
     */
    public function report(): void
    {
        // ...
    }

    /**
     * Render the exception as an HTTP response.
     */
    public function render(Request $request): Response
    {
        return response(/* ... */);
    }
}
```

如果你的异常继承了一个已经可渲染的异常（例如内置的 Laravel 或 Symfony 异常），你可以从该异常的 `render` 方法返回 `false`，以渲染该异常的默认 HTTP 响应：

```php
/**
 * Render the exception as an HTTP response.
 */
public function render(Request $request): Response|bool
{
    if (/** Determine if the exception needs custom rendering */) {

        return response(/* ... */);
    }

    return false;
}
```

如果你的异常包含仅在满足某些条件时才需要的自定义报告逻辑，你可能需要指示 Laravel 有时使用默认的异常处理配置来报告该异常。为此，你可以从该异常的 `report` 方法返回 `false`：

```php
/**
 * Report the exception.
 */
public function report(): bool
{
    if (/** Determine if the exception needs custom reporting */) {

        // ...

        return true;
    }

    return false;
}
```

> [!NOTE]
> 你可以为 `report` 方法的任何所需依赖指定类型提示，Laravel 的[服务容器](/docs/{{version}}/container)将自动把它们注入到该方法中。

<a name="throttling-reported-exceptions"></a>
### 对已报告的异常进行节流

如果你的应用程序报告了非常大量的异常，你可能希望对实际记录或发送到应用程序外部错误跟踪服务的异常数量进行节流。

要对异常进行随机抽样，可以使用应用程序的 `bootstrap/app.php` 文件中的 `throttle` 异常方法。`throttle` 方法接收一个应返回 `Lottery` 实例的闭包：

```php
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return Lottery::odds(1, 1000);
    });
})
```

也可以基于异常类型进行条件抽样。如果你只想对特定异常类的实例进行抽样，可以只为该类返回 `Lottery` 实例：

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof ApiMonitoringException) {
            return Lottery::odds(1, 1000);
        }
    });
})
```

你也可以通过返回 `Limit` 实例而不是 `Lottery` 来对记录或发送到外部错误跟踪服务的异常进行速率限制。如果你想防止异常突然大量涌入日志，这会很有用，例如当应用程序使用的第三方服务宕机时：

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300);
        }
    });
})
```

默认情况下，限制将使用异常的类作为速率限制键。你可以通过在 `Limit` 上使用 `by` 方法指定自己的键来覆盖这一默认行为：

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300)->by($e->getMessage());
        }
    });
})
```

当然，你可以为不同的异常混合返回 `Lottery` 和 `Limit` 实例：

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return match (true) {
            $e instanceof BroadcastException => Limit::perMinute(300),
            $e instanceof ApiMonitoringException => Lottery::odds(1, 1000),
            default => Limit::none(),
        };
    });
})
```

<a name="http-exceptions"></a>
## HTTP 异常

有些异常对应来自服务器的 HTTP 错误码。例如，可能是“页面未找到”错误（404）、“未授权”错误（401），甚至是开发者生成的 500 错误。要在应用程序的任何位置生成这样的响应，你可以使用 `abort` 辅助函数：

```php
abort(404);
```

<a name="custom-http-error-pages"></a>
### 自定义 HTTP 错误页面

Laravel 让你可以轻松地为各种 HTTP 状态码显示自定义错误页面。例如，要自定义 404 HTTP 状态码的错误页面，请创建一个 `resources/views/errors/404.blade.php` 视图模板。对于应用程序生成的所有 404 错误，都会渲染此视图。此目录中的视图应以其所对应的 HTTP 状态码命名。由 `abort` 函数抛出的 `Symfony\Component\HttpKernel\Exception\HttpException` 实例将作为 `$exception` 变量传递给视图：

```blade
<h2>{{ $exception->getMessage() }}</h2>
```

你可以使用 `vendor:publish` Artisan 命令发布 Laravel 的默认错误页面模板。模板发布后，你可以按自己的喜好自定义它们：

```shell
php artisan vendor:publish --tag=laravel-errors
```

<a name="fallback-http-error-pages"></a>
#### 回退 HTTP 错误页面

你也可以针对一组给定的 HTTP 状态码定义一个“回退”错误页面。如果发生的特定 HTTP 状态码没有对应的页面，则会渲染此页面。为此，请在应用程序的 `resources/views/errors` 目录中定义 `4xx.blade.php` 模板和 `5xx.blade.php` 模板。

定义回退错误页面时，回退页面不会影响 `401`、`402`、`403`、`404`、`419`、`429`、`500` 和 `503` 错误响应，因为 Laravel 为这些状态码提供了内部的专用页面。要为这些状态码自定义所渲染的页面，你应该分别为它们每一个定义自定义错误页面。
