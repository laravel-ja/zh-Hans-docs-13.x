# 中间件

- [介绍](#introduction)
- [定义中间件](#defining-middleware)
- [注册中间件](#registering-middleware)
    - [全局中间件](#global-middleware)
    - [将中间件分配给路由](#assigning-middleware-to-routes)
    - [中间件组](#middleware-groups)
    - [中间件别名](#middleware-aliases)
    - [中间件排序](#sorting-middleware)
- [中间件参数](#middleware-parameters)
- [可终止中间件](#terminable-middleware)

<a name="introduction"></a>
## 介绍

中间件提供了一种便捷的机制，用于检查并过滤进入你应用程序的 HTTP 请求。例如，Laravel 包含一个中间件，用于验证你应用程序的用户是否已通过认证。如果用户未通过认证，该中间件会将用户重定向到你应用程序的登录屏幕。然而，如果用户已通过认证，该中间件将允许请求继续深入应用程序。

除了认证之外，还可以编写额外的中间件来执行各种任务。例如，一个日志中间件可以记录所有传入你应用程序的请求。Laravel 内置了多种中间件，包括用于认证和 CSRF 保护的中间件；不过，所有用户自定义的中间件通常位于你应用程序的 `app/Http/Middleware` 目录中。

<a name="defining-middleware"></a>
## 定义中间件

要创建新的中间件，请使用 `make:middleware` Artisan 命令：

```shell
php artisan make:middleware EnsureTokenIsValid
```

该命令会在你的 `app/Http/Middleware` 目录中生成一个新的 `EnsureTokenIsValid` 类。在这个中间件中，我们仅当提供的 `token` 输入与指定值匹配时才允许访问该路由。否则，我们会将用户重定向回 `/home` URI：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureTokenIsValid
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->input('token') !== 'my-secret-token') {
            return redirect('/home');
        }

        return $next($request);
    }
}
```

如你所见，如果给定的 `token` 不匹配我们的秘密令牌，中间件将向客户端返回 HTTP 重定向；否则，请求将被继续传递到应用程序中。要将请求传递到应用程序更深处（即允许中间件“通过”），你应该调用 `$next` 回调并传入 `$request`。

最好将中间件设想为 HTTP 请求在到达你的应用程序之前必须穿过的一系列“层”。每一层都可以检查请求，甚至可以完全拒绝它。

> [!NOTE]
> 所有中间件都通过[服务容器](/docs/{{version}}/container)解析，因此你可以在中间件的构造函数中对所需的任何依赖进行类型提示。

<a name="middleware-and-responses"></a>
#### 中间件与响应

当然，中间件可以在将请求更深入地传递到应用程序之前或之后执行任务。例如，以下中间件将在请求被应用程序处理**之前**执行某项任务：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class BeforeMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        // Perform action

        return $next($request);
    }
}
```

然而，这个中间件将在请求被应用程序处理**之后**执行其任务：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class AfterMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        // Perform action

        return $response;
    }
}
```

<a name="registering-middleware"></a>
## 注册中间件

<a name="global-middleware"></a>
### 全局中间件

如果你希望中间件在每次 HTTP 请求到达你的应用程序时都运行，可以将其追加到应用程序 `bootstrap/app.php` 文件的全局中间件栈中：

```php
use App\Http\Middleware\EnsureTokenIsValid;

->withMiddleware(function (Middleware $middleware): void {
     $middleware->append(EnsureTokenIsValid::class);
})
```

提供给 `withMiddleware` 闭包的 `$middleware` 对象是 `Illuminate\Foundation\Configuration\Middleware` 的实例，负责管理分配给应用程序路由的中间件。`append` 方法将中间件添加到全局中间件列表的末尾。如果你希望将中间件添加到列表的开头，则应使用 `prepend` 方法。

如果某个中间件需要在 Laravel 默认全局中间件栈的特定位置运行，你可以使用 `insertBefore` 和 `insertAfter` 方法。这两个方法都接受两个参数：第一个是作为定位参照的、栈中已有的中间件，第二个是要插入的中间件：

```php
use App\Http\Middleware\SanitizeInput;
use App\Http\Middleware\StripCrossOriginReferer;
use Illuminate\Foundation\Http\Middleware\TrimStrings;
use Illuminate\Http\Middleware\TrustProxies;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->insertAfter(TrustProxies::class, StripCrossOriginReferer::class);

    $middleware->insertBefore(TrimStrings::class, SanitizeInput::class);
})
```

你也可以将中间件数组作为第二个参数传递给这两个方法中的任意一个。

> [!WARNING]
> 如果你用于定位的中间件不属于全局中间件栈，则不会插入任何内容。

<a name="manually-managing-laravels-default-global-middleware"></a>
#### 手动管理 Laravel 的默认全局中间件

如果你希望手动管理 Laravel 的全局中间件栈，可以将 Laravel 的默认全局中间件栈提供给 `use` 方法。然后，你可以按需调整默认中间件栈：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->use([
        \Illuminate\Http\Middleware\ValidatePathEncoding::class,
        \Illuminate\Foundation\Http\Middleware\InvokeDeferredCallbacks::class,
        // \Illuminate\Http\Middleware\TrustHosts::class,
        \Illuminate\Http\Middleware\TrustProxies::class,
        \Illuminate\Http\Middleware\HandleCors::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance::class,
        \Illuminate\Http\Middleware\ValidatePostSize::class,
        \Illuminate\Foundation\Http\Middleware\TrimStrings::class,
        \Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull::class,
    ]);
})
```

<a name="assigning-middleware-to-routes"></a>
### 将中间件分配给路由

如果你希望将中间件分配给特定路由，可以在定义路由时调用 `middleware` 方法：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::get('/profile', function () {
    // ...
})->middleware(EnsureTokenIsValid::class);
```

你可以通过将中间件名称数组传递给 `middleware` 方法，为路由分配多个中间件：

```php
Route::get('/', function () {
    // ...
})->middleware([First::class, Second::class]);
```

<a name="excluding-middleware"></a>
#### 排除中间件

当为路由组分配中间件时，你有时可能需要阻止该中间件应用于组内的某个单独路由。你可以使用 `withoutMiddleware` 方法来实现：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::middleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/', function () {
        // ...
    });

    Route::get('/profile', function () {
        // ...
    })->withoutMiddleware([EnsureTokenIsValid::class]);
});
```

你也可以从整个[路由组](/docs/{{version}}/routing#route-groups)的路由定义中排除给定的一组中间件：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::withoutMiddleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/profile', function () {
        // ...
    });
});
```

`withoutMiddleware` 方法只能移除路由中间件，不适用于[全局中间件](#global-middleware)。

<a name="middleware-groups"></a>
### 中间件组

有时你可能希望将多个中间件归组到单个键下，使它们更容易分配给路由。你可以在应用程序的 `bootstrap/app.php` 文件中使用 `appendToGroup` 方法来实现：

```php
use App\Http\Middleware\First;
use App\Http\Middleware\Second;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->appendToGroup('group-name', [
        First::class,
        Second::class,
    ]);

    $middleware->prependToGroup('group-name', [
        First::class,
        Second::class,
    ]);
})
```

中间件组可以使用与单个中间件相同的语法分配给路由和控制器动作：

```php
Route::get('/', function () {
    // ...
})->middleware('group-name');

Route::middleware(['group-name'])->group(function () {
    // ...
});
```

<a name="laravels-default-middleware-groups"></a>
#### Laravel 的默认中间件组

Laravel 包含预定义的 `web` 和 `api` 中间件组，其中包含你可能希望应用于 Web 和 API 路由的常用中间件。请记住，Laravel 会自动将这些中间件组应用于相应的 `routes/web.php` 和 `routes/api.php` 文件：

<div class="overflow-auto">

| `web` 中间件组                                           |
| --------------------------------------------------------- |
| `Illuminate\Cookie\Middleware\EncryptCookies`             |
| `Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse` |
| `Illuminate\Session\Middleware\StartSession`              |
| `Illuminate\View\Middleware\ShareErrorsFromSession`       |
| `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` |
| `Illuminate\Routing\Middleware\SubstituteBindings`        |

</div>

<div class="overflow-auto">

| `api` 中间件组                                    |
| -------------------------------------------------- |
| `Illuminate\Routing\Middleware\SubstituteBindings` |

</div>

如果你想向这些组追加中间件或将其加到组的开头，可以在应用程序的 `bootstrap/app.php` 文件中使用 `web` 和 `api` 方法。`web` 和 `api` 方法是 `appendToGroup` 方法的便捷替代方案：

```php
use App\Http\Middleware\EnsureTokenIsValid;
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        EnsureUserIsSubscribed::class,
    ]);

    $middleware->api(prepend: [
        EnsureTokenIsValid::class,
    ]);
})
```

你甚至可以用自己的自定义中间件替换 Laravel 默认中间件组中的某个条目：

```php
use App\Http\Middleware\StartCustomSession;
use Illuminate\Session\Middleware\StartSession;

$middleware->web(replace: [
    StartSession::class => StartCustomSession::class,
]);
```

或者，你可以完全移除某个中间件：

```php
$middleware->web(remove: [
    StartSession::class,
]);
```

如果你需要中间件在组内特定位置运行，可以使用 `insertBeforeInGroup` 和 `insertAfterInGroup` 方法：

```php
use App\Http\Middleware\EnsureUserIsSubscribed;
use Illuminate\Session\Middleware\StartSession;

$middleware->insertAfterInGroup('web', StartSession::class, EnsureUserIsSubscribed::class);
```

<a name="manually-managing-laravels-default-middleware-groups"></a>
#### 手动管理 Laravel 的默认中间件组

如果你希望手动管理 Laravel 默认 `web` 和 `api` 中间件组中的所有中间件，你可以完全重新定义这些组。下面的示例将定义 `web` 和 `api` 中间件组及其默认中间件，并允许你按需自定义它们：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->group('web', [
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        // \Illuminate\Session\Middleware\AuthenticateSession::class,
    ]);

    $middleware->group('api', [
        // \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        // 'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ]);
})
```

> [!NOTE]
> 默认情况下，`web` 和 `api` 中间件组会由 `bootstrap/app.php` 文件自动应用于应用程序中相应的 `routes/web.php` 和 `routes/api.php` 文件。

<a name="middleware-aliases"></a>
### 中间件别名

你可以在应用程序的 `bootstrap/app.php` 文件中为中间件分配别名。中间件别名允许你为给定的中间件类定义一个简短的别名，这对于类名较长的中间件尤其有用：

```php
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'subscribed' => EnsureUserIsSubscribed::class
    ]);
})
```

在应用程序的 `bootstrap/app.php` 文件中定义中间件别名后，你可以在将中间件分配给路由时使用该别名：

```php
Route::get('/profile', function () {
    // ...
})->middleware('subscribed');
```

为方便起见，Laravel 内置的一些中间件默认带有别名。例如，`auth` 中间件是 `Illuminate\Auth\Middleware\Authenticate` 中间件的别名。以下是默认中间件别名的列表：

<div class="overflow-auto">

| 别名               | 中间件                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `auth`             | `Illuminate\Auth\Middleware\Authenticate`                                                                     |
| `auth.basic`       | `Illuminate\Auth\Middleware\AuthenticateWithBasicAuth`                                                        |
| `auth.session`     | `Illuminate\Session\Middleware\AuthenticateSession`                                                           |
| `cache.headers`    | `Illuminate\Http\Middleware\SetCacheHeaders`                                                                  |
| `can`              | `Illuminate\Auth\Middleware\Authorize`                                                                        |
| `guest`            | `Illuminate\Auth\Middleware\RedirectIfAuthenticated`                                                          |
| `password.confirm` | `Illuminate\Auth\Middleware\RequirePassword`                                                                  |
| `precognitive`     | `Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests`                                            |
| `signed`           | `Illuminate\Routing\Middleware\ValidateSignature`                                                             |
| `subscribed`       | `\Spark\Http\Middleware\VerifyBillableIsSubscribed`                                                           |
| `throttle`         | `Illuminate\Routing\Middleware\ThrottleRequests` 或 `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis` |
| `verified`         | `Illuminate\Auth\Middleware\EnsureEmailIsVerified`                                                            |

</div>

<a name="sorting-middleware"></a>
### 中间件排序

在极少数情况下，你可能需要中间件以特定顺序执行，但又无法控制它们被分配给路由时的顺序。在这些情况下，你可以在应用程序的 `bootstrap/app.php` 文件中使用 `priority` 方法指定中间件优先级：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->priority([
        \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        \Illuminate\Routing\Middleware\ThrottleRequests::class,
        \Illuminate\Routing\Middleware\ThrottleRequestsWithRedis::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests::class,
        \Illuminate\Auth\Middleware\Authorize::class,
    ]);
})
```

如果你希望在不替换现有优先级列表的情况下向其添加中间件，可以使用 `prependToPriorityList` 或 `appendToPriorityList` 方法。`prependToPriorityList` 方法将给定的中间件插入到另一个中间件之前，而 `appendToPriorityList` 方法将其插入到另一个中间件之后：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\EnsureTokenIsValid::class,
    );

    $middleware->appendToPriorityList(
        after: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        append: \App\Http\Middleware\EnsureUserIsSubscribed::class,
    );
})
```

`before` 和 `after` 参数也可以是中间件类的数组。

<a name="middleware-parameters"></a>
## 中间件参数

中间件还可以接收额外的参数。例如，如果你的应用程序需要在执行某个给定动作之前验证已认证的用户是否具有给定的“角色”，你可以创建一个 `EnsureUserHasRole` 中间件，它接收角色名称作为额外参数。

额外的中间件参数将在 `$next` 参数之后传递给中间件：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserHasRole
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string $role): Response
    {
        if (! $request->user()->hasRole($role)) {
            // Redirect...
        }

        return $next($request);
    }
}
```

可以在定义路由时指定中间件参数，使用 `:` 分隔中间件名称和参数：

```php
use App\Http\Middleware\EnsureUserHasRole;

Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor');
```

多个参数可以用逗号分隔：

```php
Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor,publisher');
```

<a name="terminable-middleware"></a>
## 可终止中间件

有时中间件可能需要在 HTTP 响应已发送到浏览器之后执行一些工作。如果你在中间件上定义了 `terminate` 方法，并且你的 Web 服务器使用 [FastCGI](https://www.php.net/manual/en/install.fpm.php)，那么在响应发送到浏览器之后，`terminate` 方法将被自动调用：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TerminatingMiddleware
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return $next($request);
    }

    /**
     * Handle tasks after the response has been sent to the browser.
     */
    public function terminate(Request $request, Response $response): void
    {
        // ...
    }
}
```

`terminate` 方法应同时接收请求和响应。定义了可终止中间件后，你应该将其添加到应用程序 `bootstrap/app.php` 文件中的路由或全局中间件列表中。

在中间件上调用 `terminate` 方法时，Laravel 将从[服务容器](/docs/{{version}}/container)中解析一个全新的中间件实例。如果你希望在调用 `handle` 和 `terminate` 方法时使用同一个中间件实例，请使用容器的 `singleton` 方法将该中间件注册到容器中。通常，这应该在 `AppServiceProvider` 的 `register` 方法中完成：

```php
use App\Http\Middleware\TerminatingMiddleware;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(TerminatingMiddleware::class);
}
```
