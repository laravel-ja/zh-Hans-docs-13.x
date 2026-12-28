# Laravel Sanctum

- [简介](#introduction)
    - [工作原理](#how-it-works)
- [安装](#installation)
- [配置](#configuration)
    - [覆盖默认模型](#overriding-default-models)
- [API 令牌认证](#api-token-authentication)
    - [签发 API 令牌](#issuing-api-tokens)
    - [令牌能力](#token-abilities)
    - [保护路由](#protecting-routes)
    - [撤销令牌](#revoking-tokens)
    - [令牌过期](#token-expiration)
- [SPA 认证](#spa-authentication)
    - [配置](#spa-configuration)
    - [认证](#spa-authenticating)
    - [保护路由](#protecting-spa-routes)
    - [授权私有广播频道](#authorizing-private-broadcast-channels)
- [移动应用程序认证](#mobile-application-authentication)
    - [签发 API 令牌](#issuing-mobile-api-tokens)
    - [保护路由](#protecting-mobile-api-routes)
    - [撤销令牌](#revoking-mobile-api-tokens)
- [测试](#testing)

<a name="introduction"></a>
## 简介

[Laravel Sanctum](https://github.com/laravel/sanctum) 为 SPA（单页应用程序）、移动应用程序以及简单的基于令牌的 API 提供了一套轻量级的认证系统。Sanctum 允许您应用程序中的每个用户为其账户生成多个 API 令牌。这些令牌可以被授予能力 / 作用域，用于指定令牌被允许执行哪些操作。

<a name="how-it-works"></a>
### 工作原理

Laravel Sanctum 存在的目的是解决两个独立的问题。在深入探讨这个库之前，我们先逐个讨论这些问题。

<a name="how-it-works-api-tokens"></a>
#### API 令牌

首先，Sanctum 是一个简单的包，您可以用它向用户签发 API 令牌，而无需应对 OAuth 的复杂性。此功能的灵感来自 GitHub 以及其他签发“个人访问令牌”的应用程序。例如，假设您的应用程序的“账户设置”中有一个屏幕，用户可以在其中为其账户生成 API 令牌。您可以使用 Sanctum 来生成和管理这些令牌。这些令牌通常具有非常长的过期时间（数年），但用户可以随时手动撤销它们。

Laravel Sanctum 通过将用户 API 令牌存储在单个数据库表中，并借助 `Authorization` 标头（其中应包含有效的 API 令牌）对传入的 HTTP 请求进行认证，从而实现此功能。

<a name="how-it-works-spa-authentication"></a>
#### SPA 认证

其次，Sanctum 旨在提供一种简单的方式来认证需要与 Laravel 驱动的 API 通信的单页应用程序（SPA）。这些 SPA 可能与您的 Laravel 应用程序位于同一个仓库中，也可能位于完全独立的仓库中，例如使用 Next.js 或 Nuxt 创建的 SPA。

对于此功能，Sanctum 不使用任何类型的令牌。相反，Sanctum 使用 Laravel 内置的基于 cookie 的会话认证服务。通常，Sanctum 会利用 Laravel 的 `web` 认证守卫来实现这一点。这带来了 CSRF 保护、会话认证的好处，同时还能防止认证凭据通过 XSS 泄露。

仅当传入请求来自您自己的 SPA 前端时，Sanctum 才会尝试使用 cookie 进行认证。当 Sanctum 检查传入的 HTTP 请求时，它会首先检查认证 cookie，如果不存在，Sanctum 随后会检查 `Authorization` 标头中是否有有效的 API 令牌。

> [!NOTE]
> 仅将 Sanctum 用于 API 令牌认证或仅用于 SPA 认证是完全可以的。使用了 Sanctum 并不意味着您必须使用它提供的两项功能。

<a name="installation"></a>
## 安装

您可以通过 `install:api` Artisan 命令安装 Laravel Sanctum：

```shell
php artisan install:api
```

接下来，如果您计划利用 Sanctum 来认证 SPA，请参阅本文档的 [SPA 认证](#spa-authentication) 部分。

<a name="configuration"></a>
## 配置

<a name="overriding-default-models"></a>
### 覆盖默认模型

虽然通常不需要，但您可以自由扩展 Sanctum 内部使用的 `PersonalAccessToken` 模型：

```php
use Laravel\Sanctum\PersonalAccessToken as SanctumPersonalAccessToken;

class PersonalAccessToken extends SanctumPersonalAccessToken
{
    // ...
}
```

然后，您可以通过 Sanctum 提供的 `usePersonalAccessTokenModel` 方法指示 Sanctum 使用您的自定义模型。通常，您应该在应用程序的 `AppServiceProvider` 文件的 `boot` 方法中调用此方法：

```php
use App\Models\Sanctum\PersonalAccessToken;
use Laravel\Sanctum\Sanctum;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Sanctum::usePersonalAccessTokenModel(PersonalAccessToken::class);
}
```

<a name="api-token-authentication"></a>
## API 令牌认证

> [!NOTE]
> 您不应使用 API 令牌来认证您自己的第一方 SPA。相反，请使用 Sanctum 内置的 [SPA 认证功能](#spa-authentication)。

<a name="issuing-api-tokens"></a>
### 签发 API 令牌

Sanctum 允许您签发 API 令牌 / 个人访问令牌，这些令牌可用于认证发送到您应用程序的 API 请求。使用 API 令牌发出请求时，令牌应作为 `Bearer` 令牌包含在 `Authorization` 标头中。

要开始为用户签发令牌，您的 User 模型应使用 `Laravel\Sanctum\HasApiTokens` trait：

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

要签发令牌，您可以使用 `createToken` 方法。`createToken` 方法返回一个 `Laravel\Sanctum\NewAccessToken` 实例。API 令牌在存入数据库之前会使用 SHA-256 哈希进行哈希处理，但您可以使用 `NewAccessToken` 实例的 `plainTextToken` 属性访问令牌的纯文本值。您应该在令牌创建后立即向用户显示此值：

```php
use Illuminate\Http\Request;

Route::post('/tokens/create', function (Request $request) {
    $token = $request->user()->createToken($request->token_name);

    return ['token' => $token->plainTextToken];
});
```

您可以使用 `HasApiTokens` trait 提供的 `tokens` Eloquent 关系访问该用户的所有令牌：

```php
foreach ($user->tokens as $token) {
    // ...
}
```

<a name="token-abilities"></a>
### 令牌能力

Sanctum 允许您为令牌分配“能力”。能力的作用类似于 OAuth 的“作用域”。您可以将字符串能力数组作为第二个参数传递给 `createToken` 方法：

```php
return $user->createToken('token-name', ['server:update'])->plainTextToken;
```

在处理由 Sanctum 认证的传入请求时，您可以使用 `tokenCan` 或 `tokenCant` 方法判断令牌是否具有给定能力：

```php
if ($user->tokenCan('server:update')) {
    // ...
}

if ($user->tokenCant('server:update')) {
    // ...
}
```

<a name="token-ability-middleware"></a>
#### 令牌能力中间件

Sanctum 还包含两个中间件，可用于验证传入请求是否由已被授予给定能力的令牌进行认证。首先，在您应用程序的 `bootstrap/app.php` 文件中定义以下中间件别名：

```php
use Laravel\Sanctum\Http\Middleware\CheckAbilities;
use Laravel\Sanctum\Http\Middleware\CheckForAnyAbility;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'abilities' => CheckAbilities::class,
        'ability' => CheckForAnyAbility::class,
    ]);
})
```

可以将 `abilities` 中间件分配给路由，以验证传入请求的令牌具有列表中列出的所有能力：

```php
Route::get('/orders', function () {
    // Token has both "check-status" and "place-orders" abilities...
})->middleware(['auth:sanctum', 'abilities:check-status,place-orders']);
```

可以将 `ability` 中间件分配给路由，以验证传入请求的令牌具有列表中列出的*至少一个*能力：

```php
Route::get('/orders', function () {
    // Token has the "check-status" or "place-orders" ability...
})->middleware(['auth:sanctum', 'ability:check-status,place-orders']);
```

<a name="first-party-ui-initiated-requests"></a>
#### 第一方 UI 发起的请求

为方便起见，如果传入的已认证请求来自您的第一方 SPA，并且您正在使用 Sanctum 内置的 [SPA 认证](#spa-authentication)，`tokenCan` 方法将始终返回 `true`。

然而，这并不一定意味着您的应用程序必须允许用户执行该操作。通常，您应用程序的 [授权策略](/docs/{{version}}/authorization#creating-policies) 将确定令牌是否已被授予执行这些能力的权限，并检查用户实例本身是否应被允许执行该操作。

例如，假设有一个管理服务器的应用程序，这可能意味着检查令牌是否有权更新服务器**并且**该服务器属于该用户：

```php
return $request->user()->id === $server->user_id &&
       $request->user()->tokenCan('server:update');
```

起初，允许调用 `tokenCan` 方法并让它对第一方 UI 发起的请求始终返回 `true` 可能看起来很奇怪；然而，能够始终假设存在可用的 API 令牌并可通过 `tokenCan` 方法进行检查是很方便的。采用这种方法，您可以在应用程序的授权策略中始终调用 `tokenCan` 方法，而无需担心请求是由您的应用程序 UI 触发的，还是由您的 API 的第三方消费者发起的。

<a name="protecting-routes"></a>
### 保护路由

要保护路由，使所有传入请求都必须通过认证，您应在 `routes/web.php` 和 `routes/api.php` 路由文件中将 `sanctum` 认证守卫附加到受保护的路由上。该守卫将确保传入请求要么被认证为有状态、基于 cookie 认证的请求，要么在请求来自第三方时包含有效的 API 令牌标头。

您可能会疑惑为什么我们建议您在应用程序的 `routes/web.php` 文件中使用 `sanctum` 守卫来认证路由。请记住，Sanctum 会首先尝试使用 Laravel 典型的会话认证 cookie 来认证传入请求。如果该 cookie 不存在，Sanctum 将尝试使用请求 `Authorization` 标头中的令牌来认证请求。此外，使用 Sanctum 认证所有请求可以确保我们始终能在当前已认证的用户实例上调用 `tokenCan` 方法：

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-tokens"></a>
### 撤销令牌

您可以通过使用 `Laravel\Sanctum\HasApiTokens` trait 提供的 `tokens` 关系从数据库中删除令牌来“撤销”令牌：

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revoke the token that was used to authenticate the current request...
$request->user()->currentAccessToken()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="token-expiration"></a>
### 令牌过期

默认情况下，Sanctum 令牌永不过期，只能通过[撤销令牌](#revoking-tokens)来使其失效。但是，如果您想为应用程序的 API 令牌配置过期时间，可以通过应用程序 `sanctum` 配置文件中定义的 `expiration` 配置选项来实现。此配置选项定义了已签发令牌被视为过期之前的分钟数：

```php
'expiration' => 525600,
```

如果您想分别指定每个令牌的过期时间，可以将过期时间作为第三个参数传递给 `createToken` 方法：

```php
return $user->createToken(
    'token-name', ['*'], now()->plus(weeks: 1)
)->plainTextToken;
```

如果您已为应用程序配置了令牌过期时间，您可能还希望[调度一个任务](/docs/{{version}}/scheduling)来修剪应用程序中已过期的令牌。幸运的是，Sanctum 包含一个 `sanctum:prune-expired` Artisan 命令，您可以使用它来完成此操作。例如，您可以配置一个计划任务，删除所有已过期至少 24 小时的过期令牌数据库记录：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('sanctum:prune-expired --hours=24')->daily();
```

<a name="spa-authentication"></a>
## SPA 认证

Sanctum 的存在也是为了提供一种简单的方法来认证需要与 Laravel 驱动的 API 通信的单页应用程序（SPA）。这些 SPA 可能与您的 Laravel 应用程序位于同一个仓库中，也可能位于完全独立的仓库中。

对于此功能，Sanctum 不使用任何类型的令牌。相反，Sanctum 使用 Laravel 内置的基于 cookie 的会话认证服务。这种认证方式带来了 CSRF 保护、会话认证的好处，同时还能防止认证凭据通过 XSS 泄露。

> [!WARNING]
> 为了进行认证，您的 SPA 和 API 必须共享相同的顶级域名。不过，它们可以放置在不同的子域上。此外，您应确保请求中发送 `Accept: application/json` 标头以及 `Referer` 或 `Origin` 标头。

<a name="spa-configuration"></a>
### 配置

<a name="configuring-your-first-party-domains"></a>
#### 配置第一方域

首先，您应该配置您的 SPA 将从哪些域发出请求。您可以使用 `sanctum` 配置文件中的 `stateful` 配置选项来配置这些域。此配置设置决定了在向您的 API 发出请求时，哪些域将使用 Laravel 会话 cookie 维持“有状态”认证。

为了帮助您设置第一方有状态域，Sanctum 提供了两个辅助函数，您可以将其包含在配置中。首先，`Sanctum::currentApplicationUrlWithPort()` 将返回来自 `APP_URL` 环境变量的当前应用程序 URL，而 `Sanctum::currentRequestHost()` 将在有状态域列表中注入一个占位符，该占位符在运行时会替换为当前请求的主机，以便同一域的所有请求都被视为有状态的。

> [!WARNING]
> 如果您通过包含端口的 URL（`127.0.0.1:8000`）访问应用程序，您应确保将端口号包含在域中。

<a name="sanctum-middleware"></a>
#### Sanctum 中间件

接下来，您应该指示 Laravel，来自您 SPA 的传入请求可以使用 Laravel 的会话 cookie 进行认证，同时仍允许来自第三方或移动应用程序的请求使用 API 令牌进行认证。这可以通过在应用程序的 `bootstrap/app.php` 文件中调用 `statefulApi` 中间件方法轻松实现：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
```

<a name="cors-and-cookies"></a>
#### CORS 和 Cookie

如果您在从运行于单独子域的 SPA 认证您的应用程序时遇到问题，您可能错误地配置了 CORS（跨域资源共享）或会话 cookie 设置。

`config/cors.php` 配置文件默认不会发布。如果您需要自定义 Laravel 的 CORS 选项，您应使用 `config:publish` Artisan 命令发布完整的 `cors` 配置文件：

```shell
php artisan config:publish cors
```

接下来，您应确保应用程序的 CORS 配置返回值为 `True` 的 `Access-Control-Allow-Credentials` 标头。这可以通过将应用程序 `config/cors.php` 配置文件中的 `supports_credentials` 选项设置为 `true` 来实现。

此外，您应在应用程序的全局 `axios` 实例上启用 `withCredentials` 和 `withXSRFToken` 选项。这可以在您的 `resources/js/app.js` 文件中完成。如果您不使用 Axios 从前端发出 HTTP 请求，您应在自己的 HTTP 客户端上执行等效配置：

```js
axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;
```

最后，您应确保应用程序的会话 cookie 域配置支持根域的任何子域。您可以通过在应用程序的 `config/session.php` 配置文件中为域添加前导 `.` 来实现这一点：

```php
'domain' => '.domain.com',
```

<a name="spa-authenticating"></a>
### 认证

<a name="csrf-protection"></a>
#### CSRF 保护

要认证您的 SPA，您的 SPA 的“登录”页面应首先向 `/sanctum/csrf-cookie` 端点发出请求，以初始化应用程序的 CSRF 保护：

```js
axios.get('/sanctum/csrf-cookie').then(response => {
    // Login...
});
```

在此请求期间，Laravel 会设置一个包含当前 CSRF 令牌的 `XSRF-TOKEN` cookie。然后，该令牌应进行 URL 解码，并在后续请求中通过 `X-XSRF-TOKEN` 标头传递，某些 HTTP 客户端库（如 Axios 和 Angular HttpClient）会自动为您完成此操作。如果您的 JavaScript HTTP 库未为您设置该值，您将需要手动设置 `X-XSRF-TOKEN` 标头，使其与本路由设置的 `XSRF-TOKEN` cookie 的 URL 解码值相匹配。

<a name="logging-in"></a>
#### 登录

一旦初始化了 CSRF 保护，您应该向 Laravel 应用程序的 `/login` 路由发出 `POST` 请求。此 `/login` 路由可以[手动实现](/docs/{{version}}/authentication#authenticating-users)，也可以使用无头认证包（如 [Laravel Fortify](/docs/{{version}}/fortify)）来实现。

如果登录请求成功，您将通过认证，并且之后向您的应用程序路由发出的请求将自动通过 Laravel 应用程序发给您客户端的会话 cookie 进行认证。此外，由于您的应用程序已经向 `/sanctum/csrf-cookie` 路由发出了请求，只要您的 JavaScript HTTP 客户端在 `X-XSRF-TOKEN` 标头中发送 `XSRF-TOKEN` cookie 的值，后续请求应自动获得 CSRF 保护。

当然，如果由于缺乏活动导致用户会话过期，后续对 Laravel 应用程序的请求可能会收到 401 或 419 HTTP 错误响应。在这种情况下，您应该将用户重定向到您 SPA 的登录页面。

由于这种 SPA 认证方法基于会话，您可以使用 Laravel 的标准认证服务，包括[“记住我”](/docs/{{version}}/authentication#remembering-users)功能。

> [!WARNING]
> 您可以自由编写自己的 `/login` 端点；但是，您应确保它使用 Laravel 提供的标准、[基于会话的认证服务](/docs/{{version}}/authentication#authenticating-users)来认证用户。通常，这意味着使用 `web` 认证守卫。

<a name="protecting-spa-routes"></a>
### 保护路由

要保护路由，使所有传入请求都必须通过认证，您应在 `routes/api.php` 文件中将 `sanctum` 认证守卫附加到您的 API 路由上。该守卫将确保传入请求被认证为来自您 SPA 的有状态认证请求，或者在请求来自第三方时包含有效的 API 令牌标头：

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="authorizing-private-broadcast-channels"></a>
### 授权私有广播频道

如果您的 SPA 需要向[私有 / 存在广播频道](/docs/{{version}}/broadcasting#authorizing-channels)进行认证，您应从应用程序的 `bootstrap/app.php` 文件中包含的 `withRouting` 方法中移除 `channels` 条目。相反，您应该调用 `withBroadcasting` 方法，以便可以为应用程序的广播路由指定正确的中间件：

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        // ...
    )
    ->withBroadcasting(
        __DIR__.'/../routes/channels.php',
        ['prefix' => 'api', 'middleware' => ['api', 'auth:sanctum']],
    )
    ->create();
```

接下来，为了使 Pusher 的授权请求成功，您需要在初始化 [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation) 时提供自定义的 Pusher `authorizer`。这允许您的应用程序配置 Pusher 使用[已为跨域请求正确配置](#cors-and-cookies)的 `axios` 实例：

```js
window.Echo = new Echo({
    broadcaster: "pusher",
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    encrypted: true,
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    authorizer: (channel, options) => {
        return {
            authorize: (socketId, callback) => {
                axios.post('/api/broadcasting/auth', {
                    socket_id: socketId,
                    channel_name: channel.name
                })
                .then(response => {
                    callback(false, response.data);
                })
                .catch(error => {
                    callback(true, error);
                });
            }
        };
    },
})
```

<a name="mobile-application-authentication"></a>
## 移动应用程序认证

您还可以使用 Sanctum 令牌来认证移动应用程序向您的 API 发出的请求。认证移动应用程序请求的过程与认证第三方 API 请求的过程类似；但是，在如何签发 API 令牌方面存在一些细微差别。

<a name="issuing-mobile-api-tokens"></a>
### 签发 API 令牌

首先，创建一个路由，接受用户的电子邮件 / 用户名、密码和设备名称，然后使用这些凭据交换新的 Sanctum 令牌。提供给此端点的“设备名称”仅用于提供信息，可以是您希望的任何值。通常，设备名称值应是用户能够识别的名称，例如“Nuno 的 iPhone 17”。

通常，您会从移动应用程序的“登录”屏幕向令牌端点发出请求。该端点将返回纯文本 API 令牌，之后可以将其存储在移动设备上，并用于发出其他 API 请求：

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

Route::post('/sanctum/token', function (Request $request) {
    $request->validate([
        'email' => 'required|email',
        'password' => 'required',
        'device_name' => 'required',
    ]);

    $user = User::where('email', $request->email)->first();

    if (! $user || ! Hash::check($request->password, $user->password)) {
        throw ValidationException::withMessages([
            'email' => ['The provided credentials are incorrect.'],
        ]);
    }

    return $user->createToken($request->device_name)->plainTextToken;
});
```

当移动应用程序使用令牌向您的应用程序发出 API 请求时，它应将令牌作为 `Bearer` 令牌传递到 `Authorization` 标头中。

> [!NOTE]
> 为移动应用程序签发令牌时，您也可以自由指定[令牌能力](#token-abilities)。

<a name="protecting-mobile-api-routes"></a>
### 保护路由

如前文所述，您可以通过将 `sanctum` 认证守卫附加到路由上来保护路由，使所有传入请求都必须通过认证：

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-mobile-api-tokens"></a>
### 撤销令牌

为了让用户能够撤销签发给移动设备的 API 令牌，您可以在 Web 应用程序 UI 的“账户设置”部分中按名称列出这些令牌，并配有一个“撤销”按钮。当用户点击“撤销”按钮时，您可以从数据库中删除该令牌。请记住，您可以通过 `Laravel\Sanctum\HasApiTokens` trait 提供的 `tokens` 关系访问用户的 API 令牌：

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="testing"></a>
## 测试

在测试时，可以使用 `Sanctum::actingAs` 方法来认证用户，并指定应授予其令牌的能力：

```php tab=Pest
use App\Models\User;
use Laravel\Sanctum\Sanctum;

test('task list can be retrieved', function () {
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Sanctum\Sanctum;

public function test_task_list_can_be_retrieved(): void
{
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
}
```

如果您希望将所有权能授予令牌，应在传递给 `actingAs` 方法的能力列表中包含 `*`：

```php
Sanctum::actingAs(
    User::factory()->create(),
    ['*']
);
```
