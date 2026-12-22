# Laravel Passport

- [简介](#introduction)
    - [Passport 还是 Sanctum？](#passport-or-sanctum)
- [安装](#installation)
    - [部署 Passport](#deploying-passport)
    - [升级 Passport](#upgrading-passport)
- [配置](#configuration)
    - [令牌有效期](#token-lifetimes)
    - [覆盖默认模型](#overriding-default-models)
    - [覆盖路由](#overriding-routes)
- [授权码授权](#authorization-code-grant)
    - [管理客户端](#managing-clients)
    - [请求令牌](#requesting-tokens)
    - [管理令牌](#managing-tokens)
    - [刷新令牌](#refreshing-tokens)
    - [撤销令牌](#revoking-tokens)
    - [清除令牌](#purging-tokens)
- [带 PKCE 的授权码授权](#code-grant-pkce)
    - [创建客户端](#creating-a-auth-pkce-grant-client)
    - [请求令牌](#requesting-auth-pkce-grant-tokens)
- [设备授权许可](#device-authorization-grant)
    - [创建设备授权许可客户端](#creating-a-device-authorization-grant-client)
    - [请求令牌](#requesting-device-authorization-grant-tokens)
- [密码授权](#password-grant)
    - [创建密码授权客户端](#creating-a-password-grant-client)
    - [请求令牌](#requesting-password-grant-tokens)
    - [请求所有作用域](#requesting-all-scopes)
    - [自定义用户提供者](#customizing-the-user-provider)
    - [自定义用户名字段](#customizing-the-username-field)
    - [自定义密码验证](#customizing-the-password-validation)
- [隐式授权](#implicit-grant)
- [客户端凭据授权](#client-credentials-grant)
    - [获取令牌](#retrieving-tokens)
- [个人访问令牌](#personal-access-tokens)
    - [创建个人访问客户端](#creating-a-personal-access-client)
    - [自定义用户提供者](#customizing-the-user-provider-for-pat)
    - [管理个人访问令牌](#managing-personal-access-tokens)
- [保护路由](#protecting-routes)
    - [通过中间件](#via-middleware)
    - [传递访问令牌](#passing-the-access-token)
- [令牌作用域](#token-scopes)
    - [定义作用域](#defining-scopes)
    - [默认作用域](#default-scope)
    - [为令牌分配作用域](#assigning-scopes-to-tokens)
    - [检查作用域](#checking-scopes)
- [SPA 认证](#spa-authentication)
- [事件](#events)
- [测试](#testing)

<a name="introduction"></a>
## 简介

[Laravel Passport](https://github.com/laravel/passport) 可以在几分钟内为您的 Laravel 应用提供完整的 OAuth2 服务器实现。Passport 构建于 [League OAuth2 server](https://github.com/thephpleague/oauth2-server) 之上，该服务器由 Andy Millington 和 Simon Hamp 维护。

> [!NOTE]
> 本文档假定您已经熟悉 OAuth2。如果您对 OAuth2 一无所知，建议在继续之前先熟悉 OAuth2 的一般[术语](https://oauth2.thephpleague.com/terminology/)和功能。

<a name="passport-or-sanctum"></a>
### Passport 还是 Sanctum？

在开始之前，您可能希望确定您的应用更适合使用 Laravel Passport 还是 [Laravel Sanctum](/docs/{{version}}/sanctum)。如果您的应用确实需要支持 OAuth2，那么您应该使用 Laravel Passport。

但是，如果您要认证单页应用、移动应用，或者签发 API 令牌，则应该使用 [Laravel Sanctum](/docs/{{version}}/sanctum)。Laravel Sanctum 不支持 OAuth2；不过，它提供了简单得多的 API 认证开发体验。

<a name="installation"></a>
## 安装

您可以通过 `install:api` Artisan 命令安装 Laravel Passport：

```shell
php artisan install:api --passport
```

该命令将发布并运行必要的数据库迁移，以创建您的应用存储 OAuth2 客户端和访问令牌所需的表。该命令还会创建生成安全访问令牌所需的加密密钥。

运行 `install:api` 命令后，将 `Laravel\Passport\HasApiTokens` trait 和 `Laravel\Passport\Contracts\OAuthenticatable` 接口添加到您的 `App\Models\User` 模型。该 trait 将为您的模型提供几个辅助方法，使您能够检查已认证用户的令牌和作用域：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

最后，在应用的 `config/auth.php` 配置文件中，您应该定义一个 `api` 认证守卫，并将 `driver` 选项设置为 `passport`。这将指示您的应用在认证传入的 API 请求时使用 Passport 的 `TokenGuard`：

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],
```

<a name="deploying-passport"></a>
### 部署 Passport

首次将 Passport 部署到应用服务器时，您可能需要运行 `passport:keys` 命令。该命令会生成 Passport 生成访问令牌所需的加密密钥。生成的密钥通常不会保存在源代码管理中：

```shell
php artisan passport:keys
```

如有必要，您可以定义应从中加载 Passport 密钥的路径。您可以使用 `Passport::loadKeysFrom` 方法来做到这一点。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用此方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::loadKeysFrom(__DIR__.'/../secrets/oauth');
}
```

<a name="loading-keys-from-the-environment"></a>
#### 从环境加载密钥

或者，您可以使用 `vendor:publish` Artisan 命令发布 Passport 的配置文件：

```shell
php artisan vendor:publish --tag=passport-config
```

配置文件发布后，您可以将其定义为环境变量来加载应用的加密密钥：

```ini
PASSPORT_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
<private key here>
-----END RSA PRIVATE KEY-----"

PASSPORT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----
<public key here>
-----END PUBLIC KEY-----"
```

<a name="upgrading-passport"></a>
### 升级 Passport

升级到 Passport 的新主版本时，务必仔细阅读[升级指南](https://github.com/laravel/passport/blob/master/UPGRADE.md)。

<a name="configuration"></a>
## 配置

<a name="token-lifetimes"></a>
### 令牌有效期

默认情况下，Passport 签发有效期为一年后过期的长期访问令牌。如果您想配置更长或更短的令牌有效期，可以使用 `tokensExpireIn`、`refreshTokensExpireIn` 和 `personalAccessTokensExpireIn` 方法。这些方法应在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用：

```php
use Carbon\CarbonInterval;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::tokensExpireIn(CarbonInterval::days(15));
    Passport::refreshTokensExpireIn(CarbonInterval::days(30));
    Passport::personalAccessTokensExpireIn(CarbonInterval::months(6));
}
```

> [!WARNING]
> Passport 数据库表上的 `expires_at` 列是只读的，仅用于显示。签发令牌时，Passport 会将过期信息存储在签名并加密的令牌中。如果您需要使令牌失效，应该[撤销它](#revoking-tokens)。

<a name="overriding-default-models"></a>
### 覆盖默认模型

您可以自由地扩展 Passport 内部使用的模型，只需定义自己的模型并继承对应的 Passport 模型：

```php
use Laravel\Passport\Client as PassportClient;

class Client extends PassportClient
{
    // ...
}
```

定义模型后，您可以通过 `Laravel\Passport\Passport` 类指示 Passport 使用您的自定义模型。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中告知 Passport 您的自定义模型：

```php
use App\Models\Passport\AuthCode;
use App\Models\Passport\Client;
use App\Models\Passport\DeviceCode;
use App\Models\Passport\RefreshToken;
use App\Models\Passport\Token;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::useTokenModel(Token::class);
    Passport::useRefreshTokenModel(RefreshToken::class);
    Passport::useAuthCodeModel(AuthCode::class);
    Passport::useClientModel(Client::class);
    Passport::useDeviceCodeModel(DeviceCode::class);
}
```

<a name="overriding-routes"></a>
### 覆盖路由

有时您可能希望自定义 Passport 定义的路由。为此，首先需要通过将 `Passport::ignoreRoutes` 添加到应用的 `AppServiceProvider` 的 `register` 方法来忽略 Passport 注册的路由：

```php
use Laravel\Passport\Passport;

/**
 * Register any application services.
 */
public function register(): void
{
    Passport::ignoreRoutes();
}
```

然后，您可以将 [Passport 的路由文件](https://github.com/laravel/passport/blob/master/routes/web.php)中定义的路由复制到应用的 `routes/web.php` 文件，并根据需要修改：

```php
Route::group([
    'as' => 'passport.',
    'prefix' => config('passport.path', 'oauth'),
    'namespace' => '\Laravel\Passport\Http\Controllers',
], function () {
    // Passport routes...
});
```

<a name="authorization-code-grant"></a>
## 授权码授权

通过授权码使用 OAuth2 是大多数开发者最熟悉的 OAuth2 使用方式。使用授权码时，客户端应用会将用户重定向到您的服务器，用户将在那里批准或拒绝向客户端签发访问令牌的请求。

首先，我们需要告知 Passport 如何返回我们的“授权”视图。

授权视图的所有渲染逻辑都可以通过 `Laravel\Passport\Passport` 类提供的相应方法进行自定义。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // By providing a view name...
    Passport::authorizationView('auth.oauth.authorize');

    // By providing a closure...
    Passport::authorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );
}
```

Passport 会自动定义返回此视图的 `/oauth/authorize` 路由。您的 `auth.oauth.authorize` 模板应包含一个向 `passport.authorizations.approve` 路由发送 POST 请求以批准授权的表单，以及一个向 `passport.authorizations.deny` 路由发送 DELETE 请求以拒绝授权的表单。`passport.authorizations.approve` 和 `passport.authorizations.deny` 路由需要 `state`、`client_id` 和 `auth_token` 字段。

<a name="managing-clients"></a>
### 管理客户端

构建需要与您的应用 API 交互的应用的开发者，需要通过创建“客户端”将其应用注册到您的应用。通常，这包括提供其应用的名称，以及用户批准其授权请求后您的应用可以重定向到的 URI。

<a name="managing-first-party-clients"></a>
#### 第一方客户端

创建客户端最简单的方法是使用 `passport:client` Artisan 命令。该命令可用于创建第一方客户端或测试您的 OAuth2 功能。运行 `passport:client` 命令时，Passport 会提示您输入有关客户端的更多信息，并向您提供客户端 ID 和密钥：

```shell
php artisan passport:client
```

如果您希望为客户端允许多个重定向 URI，可以在 `passport:client` 命令提示输入 URI 时使用逗号分隔的列表指定它们。任何包含逗号的 URI 都应进行 URI 编码：

```shell
https://third-party-app.com/callback,https://example.com/oauth/redirect
```

<a name="managing-third-party-clients"></a>
#### 第三方客户端

由于您应用的用户将无法使用 `passport:client` 命令，您可以使用 `Laravel\Passport\ClientRepository` 类的 `createAuthorizationCodeGrantClient` 方法为给定用户注册客户端：

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

// Creating an OAuth app client that belongs to the given user...
$client = app(ClientRepository::class)->createAuthorizationCodeGrantClient(
    user: $user,
    name: 'Example App',
    redirectUris: ['https://third-party-app.com/callback'],
    confidential: false,
    enableDeviceFlow: true
);

// Retrieving all the OAuth app clients that belong to the user...
$clients = $user->oauthApps()->get();
```

`createAuthorizationCodeGrantClient` 方法返回 `Laravel\Passport\Client` 的实例。您可以将 `$client->id` 作为客户端 ID、将 `$client->plainSecret` 作为客户端密钥显示给用户。

<a name="requesting-tokens"></a>
### 请求令牌

<a name="requesting-tokens-redirecting-for-authorization"></a>
#### 重定向以进行授权

创建客户端后，开发者可以使用其客户端 ID 和密钥从您的应用请求授权码和访问令牌。首先，消费方应用应向您的应用的 `/oauth/authorize` 路由发出重定向请求，如下所示：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

`prompt` 参数可用于指定 Passport 应用的认证行为。

如果 `prompt` 值为 `none`，那么当用户尚未在 Passport 应用中通过认证时，Passport 将始终抛出认证错误。如果值为 `consent`，即使之前已将所有作用域授予消费方应用，Passport 也会始终显示授权批准屏幕。当值为 `login` 时，即使用户已有会话，Passport 应用也会始终提示用户重新登录应用。

如果未提供 `prompt` 值，则仅当用户之前未针对所请求的作用域授权访问消费方应用时，才会提示用户进行授权。

> [!NOTE]
> 请记住，`/oauth/authorize` 路由已由 Passport 定义。您无需手动定义此路由。

<a name="approving-the-request"></a>
#### 批准请求

收到授权请求时，Passport 会根据 `prompt` 参数的值（如果存在）自动响应，并可能向用户显示一个模板，允许他们批准或拒绝授权请求。如果他们批准请求，将被重定向回消费方应用指定的 `redirect_uri`。`redirect_uri` 必须与创建客户端时指定的 `redirect` URL 匹配。

有时您可能希望跳过授权提示，例如在授权第一方客户端时。您可以通过[扩展 `Client` 模型](#overriding-default-models)并定义 `skipsAuthorization` 方法来实现。如果 `skipsAuthorization` 返回 `true`，客户端将被批准，用户将立即被重定向回 `redirect_uri`，除非消费方应用在重定向以进行授权时显式设置了 `prompt` 参数：

```php
<?php

namespace App\Models\Passport;

use Illuminate\Contracts\Auth\Authenticatable;
use Laravel\Passport\Client as BaseClient;

class Client extends BaseClient
{
    /**
     * Determine if the client should skip the authorization prompt.
     *
     * @param  \Laravel\Passport\Scope[]  $scopes
     */
    public function skipsAuthorization(Authenticatable $user, array $scopes): bool
    {
        return $this->firstParty();
    }
}
```

<a name="requesting-tokens-converting-authorization-codes-to-access-tokens"></a>
#### 将授权码转换为访问令牌

如果用户批准授权请求，他们将被重定向回消费方应用。消费方应首先将 `state` 参数与重定向前存储的值进行核对。如果 state 参数匹配，则消费方应向您的应用发出 `POST` 请求以请求访问令牌。该请求应包含用户批准授权请求时您的应用签发的授权码：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class,
        'Invalid state value.'
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code' => $request->code,
    ]);

    return $response->json();
});
```

此 `/oauth/token` 路由将返回一个 JSON 响应，其中包含 `access_token`、`refresh_token` 和 `expires_in` 属性。`expires_in` 属性包含访问令牌过期前的秒数。

> [!NOTE]
> 与 `/oauth/authorize` 路由一样，`/oauth/token` 路由已由 Passport 为您定义。无需手动定义此路由。

<a name="managing-tokens"></a>
### 管理令牌

您可以使用 `Laravel\Passport\HasApiTokens` trait 的 `tokens` 方法获取用户已授权的令牌。例如，这可以用来为用户提供一个仪表板，以便跟踪他们与第三方应用的连接：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Retrieving all of the valid tokens for the user...
$tokens = $user->tokens()
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get();

// Retrieving all the user's connections to third-party OAuth app clients...
$connections = $tokens->load('client')
    ->reject(fn (Token $token) => $token->client->firstParty())
    ->groupBy('client_id')
    ->map(fn (Collection $tokens) => [
        'client' => $tokens->first()->client,
        'scopes' => $tokens->pluck('scopes')->flatten()->unique()->values()->all(),
        'tokens_count' => $tokens->count(),
    ])
    ->values();
```

<a name="refreshing-tokens"></a>
### 刷新令牌

如果您的应用签发短期访问令牌，用户将需要通过签发访问令牌时提供给他们的刷新令牌来刷新访问令牌：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'refresh_token',
    'refresh_token' => 'the-refresh-token',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

此 `/oauth/token` 路由将返回一个 JSON 响应，其中包含 `access_token`、`refresh_token` 和 `expires_in` 属性。`expires_in` 属性包含访问令牌过期前的秒数。

<a name="revoking-tokens"></a>
### 撤销令牌

您可以使用 `Laravel\Passport\Token` 模型上的 `revoke` 方法撤销令牌。您可以使用 `Laravel\Passport\RefreshToken` 模型上的 `revoke` 方法撤销令牌的刷新令牌：

```php
use Laravel\Passport\Passport;
use Laravel\Passport\Token;

$token = Passport::token()->find($tokenId);

// Revoke an access token...
$token->revoke();

// Revoke the token's refresh token...
$token->refreshToken?->revoke();

// Revoke all of the user's tokens...
User::find($userId)->tokens()->each(function (Token $token) {
    $token->revoke();
    $token->refreshToken?->revoke();
});
```

<a name="purging-tokens"></a>
### 清除令牌

当令牌已被撤销或过期时，您可能希望从数据库中清除它们。Passport 内置的 `passport:purge` Artisan 命令可以为您完成此操作：

```shell
# Purge revoked and expired tokens, auth codes, and device codes...
php artisan passport:purge

# Only purge tokens expired for more than 6 hours...
php artisan passport:purge --expired --hours=6

# Only purge revoked tokens, auth codes, and device codes...
php artisan passport:purge --revoked

# Only purge expired tokens, auth codes, and device codes...
php artisan passport:purge --expired
```

您还可以在应用的 `routes/console.php` 文件中配置一个[定时任务](/docs/{{version}}/scheduling)，以按计划自动修剪令牌：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('passport:purge')->hourly();
```

<a name="code-grant-pkce"></a>
## 带 PKCE 的授权码授权

带“代码交换证明密钥”（PKCE）的授权码授权是一种安全的方式，用于认证单页应用或移动应用以访问您的 API。当您无法保证客户端密钥会被保密存储时，或为了降低授权码被攻击者截获的风险时，应使用此授权。在用授权码交换访问令牌时，由“代码验证器”和“代码挑战”的组合取代客户端密钥。

<a name="creating-a-auth-pkce-grant-client"></a>
### 创建客户端

在您的应用通过带 PKCE 的授权码授权签发令牌之前，您需要创建一个启用 PKCE 的客户端。您可以使用带 `--public` 选项的 `passport:client` Artisan 命令来完成：

```shell
php artisan passport:client --public
```

<a name="requesting-auth-pkce-grant-tokens"></a>
### 请求令牌

<a name="code-verifier-code-challenge"></a>
#### 代码验证器和代码挑战

由于此授权不提供客户端密钥，开发者需要生成代码验证器和代码挑战的组合来请求令牌。

代码验证器应是一个长度在 43 到 128 个字符之间的随机字符串，包含字母、数字以及 `"-"`、`"."`、`"_"`、`"~"` 字符，如 [RFC 7636 规范](https://tools.ietf.org/html/rfc7636)所定义。

代码挑战应是一个使用 URL 和文件名安全字符的 Base64 编码字符串。应移除末尾的 `'='` 字符，并且不应存在换行、空白或其他额外字符。

```php
$encoded = base64_encode(hash('sha256', $codeVerifier, true));

$codeChallenge = strtr(rtrim($encoded, '='), '+/', '-_');
```

<a name="code-grant-pkce-redirecting-for-authorization"></a>
#### 重定向以进行授权

创建客户端后，您可以使用客户端 ID 以及生成的代码验证器和代码挑战，从您的应用请求授权码和访问令牌。首先，消费方应用应向您的应用的 `/oauth/authorize` 路由发出重定向请求：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $request->session()->put(
        'code_verifier', $codeVerifier = Str::random(128)
    );

    $codeChallenge = strtr(rtrim(
        base64_encode(hash('sha256', $codeVerifier, true))
    , '='), '+/', '-_');

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        'code_challenge' => $codeChallenge,
        'code_challenge_method' => 'S256',
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="code-grant-pkce-converting-authorization-codes-to-access-tokens"></a>
#### 将授权码转换为访问令牌

如果用户批准授权请求，他们将被重定向回消费方应用。与标准授权码授权一样，消费方应将 `state` 参数与重定向前存储的值进行核对。

如果 state 参数匹配，消费方应向您的应用发出 `POST` 请求以请求访问令牌。该请求应包含用户批准授权请求时您的应用签发的授权码，以及最初生成的代码验证器：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    $codeVerifier = $request->session()->pull('code_verifier');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code_verifier' => $codeVerifier,
        'code' => $request->code,
    ]);

    return $response->json();
});
```

<a name="device-authorization-grant"></a>
## 设备授权许可

OAuth2 设备授权许可允许无浏览器或输入受限的设备（例如电视和游戏主机）通过交换“设备码”来获取访问令牌。使用设备流程时，设备客户端会指示用户使用辅助设备（例如计算机或智能手机）连接到您的服务器，在那里输入提供的“用户码”，然后批准或拒绝访问请求。

首先，我们需要告知 Passport 如何返回我们的“用户码”和“授权”视图。

授权视图的所有渲染逻辑都可以通过 `Laravel\Passport\Passport` 类提供的相应方法进行自定义。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用此方法。

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // By providing a view name...
    Passport::deviceUserCodeView('auth.oauth.device.user-code');
    Passport::deviceAuthorizationView('auth.oauth.device.authorize');

    // By providing a closure...
    Passport::deviceUserCodeView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/UserCode')
    );

    Passport::deviceAuthorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );

    // ...
}
```

Passport 会自动定义返回这些视图的路由。您的 `auth.oauth.device.user-code` 模板应包含一个向 `passport.device.authorizations.authorize` 路由发送 GET 请求的表单。`passport.device.authorizations.authorize` 路由需要 `user_code` 查询参数。

您的 `auth.oauth.device.authorize` 模板应包含一个向 `passport.device.authorizations.approve` 路由发送 POST 请求以批准授权的表单，以及一个向 `passport.device.authorizations.deny` 路由发送 DELETE 请求以拒绝授权的表单。`passport.device.authorizations.approve` 和 `passport.device.authorizations.deny` 路由需要 `state`、`client_id` 和 `auth_token` 字段。

<a name="creating-a-device-authorization-grant-client"></a>
### 创建设备授权许可客户端

在您的应用通过设备授权许可签发令牌之前，您需要创建一个启用设备流程的客户端。您可以使用带 `--device` 选项的 `passport:client` Artisan 命令来完成。该命令将创建一个启用设备流程的第一方客户端，并向您提供客户端 ID 和密钥：

```shell
php artisan passport:client --device
```

此外，您可以使用 `ClientRepository` 类上的 `createDeviceAuthorizationGrantClient` 方法注册属于给定用户的第三方客户端：

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

$client = app(ClientRepository::class)->createDeviceAuthorizationGrantClient(
    user: $user,
    name: 'Example Device',
    confidential: false,
);
```

<a name="requesting-device-authorization-grant-tokens"></a>
### 请求令牌

<a name="device-code"></a>
#### 请求设备码

创建客户端后，开发者可以使用其客户端 ID 从您的应用请求设备码。首先，消费方设备应向您的应用的 `/oauth/device/code` 路由发出 `POST` 请求以请求设备码：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/device/code', [
    'client_id' => 'your-client-id',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

这将返回一个 JSON 响应，其中包含 `device_code`、`user_code`、`verification_uri`、`interval` 和 `expires_in` 属性。`expires_in` 属性包含设备码过期前的秒数。`interval` 属性包含消费方设备在轮询 `/oauth/token` 路由时两次请求之间应等待的秒数，以避免速率限制错误。

> [!NOTE]
> 请记住，`/oauth/device/code` 路由已由 Passport 定义。您无需手动定义此路由。

<a name="user-code"></a>
#### 显示验证 URI 和用户码

获取设备码请求后，消费方设备应指示用户使用另一台设备访问提供的 `verification_uri` 并输入 `user_code`，以批准授权请求。

<a name="polling-token-request"></a>
#### 轮询令牌请求

由于用户将使用单独的设备来授予（或拒绝）访问，消费方设备应轮询您应用的 `/oauth/token` 路由，以确定用户何时响应了请求。消费方设备在请求设备码时应使用 JSON 响应中提供的最小轮询 `interval`，以避免速率限制错误：

```php
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Sleep;

$interval = 5;

do {
    Sleep::for($interval)->seconds();

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'urn:ietf:params:oauth:grant-type:device_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret', // Required for confidential clients only...
        'device_code' => 'the-device-code',
    ]);

    if ($response->json('error') === 'slow_down') {
        $interval += 5;
    }
} while (in_array($response->json('error'), ['authorization_pending', 'slow_down']));

return $response->json();
```

如果用户已批准授权请求，这将返回一个 JSON 响应，其中包含 `access_token`、`refresh_token` 和 `expires_in` 属性。`expires_in` 属性包含访问令牌过期前的秒数。

<a name="password-grant"></a>
## 密码授权

> [!WARNING]
> 我们不再推荐使用密码授权令牌。相反，您应该选择 [OAuth2 Server 目前推荐的授权类型](https://oauth2.thephpleague.com/authorization-server/which-grant/)。

OAuth2 密码授权允许您的其他第一方客户端（例如移动应用）使用电子邮件地址/用户名和密码获取访问令牌。这使您能够安全地向第一方客户端签发访问令牌，而无需让用户经过完整的 OAuth2 授权码重定向流程。

要启用密码授权，请在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用 `enablePasswordGrant` 方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enablePasswordGrant();
}
```

<a name="creating-a-password-grant-client"></a>
### 创建密码授权客户端

在您的应用通过密码授权签发令牌之前，您需要创建一个密码授权客户端。您可以使用带 `--password` 选项的 `passport:client` Artisan 命令来完成。

```shell
php artisan passport:client --password
```

<a name="requesting-password-grant-tokens"></a>
### 请求令牌

启用授权并创建密码授权客户端后，您可以通过向 `/oauth/token` 路由发出 `POST` 请求，并携带用户的电子邮件地址和密码，来请求访问令牌。请记住，此路由已由 Passport 注册，因此无需手动定义。如果请求成功，您将在服务器的 JSON 响应中收到 `access_token` 和 `refresh_token`：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

> [!NOTE]
> 请记住，访问令牌默认是长期有效的。不过，如有需要，您可以自由地[配置访问令牌的最大有效期](#configuration)。

<a name="requesting-all-scopes"></a>
### 请求所有作用域

使用密码授权或客户端凭据授权时，您可能希望为令牌授权您的应用支持的所有作用域。您可以通过请求 `*` 作用域来实现。如果请求 `*` 作用域，令牌实例上的 `can` 方法将始终返回 `true`。此作用域只能分配给使用 `password` 或 `client_credentials` 授权签发的令牌：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => '*',
]);
```

<a name="customizing-the-user-provider"></a>
### 自定义用户提供者

如果您的应用使用多个[认证用户提供者](/docs/{{version}}/authentication#introduction)，您可以在通过 `artisan passport:client --password` 命令创建客户端时提供 `--provider` 选项，以指定密码授权客户端使用哪个用户提供者。给定的提供者名称应与应用的 `config/auth.php` 配置文件中定义的有效提供者匹配。然后，您可以[使用中间件保护路由](#multiple-authentication-guards)，以确保只有来自该守卫所指定提供者的用户才能通过授权。

<a name="customizing-the-username-field"></a>
### 自定义用户名字段

使用密码授权进行认证时，Passport 将使用可认证模型的 `email` 属性作为“用户名”。不过，您可以通过在模型上定义 `findForPassport` 方法来自定义此行为：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Bridge\Client;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Find the user instance for the given username.
     */
    public function findForPassport(string $username, Client $client): User
    {
        return $this->where('username', $username)->first();
    }
}
```

<a name="customizing-the-password-validation"></a>
### 自定义密码验证

使用密码授权进行认证时，Passport 将使用模型的 `password` 属性来验证给定的密码。如果您的模型没有 `password` 属性，或者您希望自定义密码验证逻辑，可以在模型上定义 `validateForPassportPasswordGrant` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Support\Facades\Hash;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Validate the password of the user for the Passport password grant.
     */
    public function validateForPassportPasswordGrant(string $password): bool
    {
        return Hash::check($password, $this->password);
    }
}
```

<a name="implicit-grant"></a>
## 隐式授权

> [!WARNING]
> 我们不再推荐使用隐式授权令牌。相反，您应该选择 [OAuth2 Server 目前推荐的授权类型](https://oauth2.thephpleague.com/authorization-server/which-grant/)。

隐式授权类似于授权码授权；不过，令牌会直接返回给客户端，而无需交换授权码。此授权最常用于客户端凭据无法安全存储的 JavaScript 或移动应用。要启用该授权，请在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用 `enableImplicitGrant` 方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enableImplicitGrant();
}
```

在您的应用通过隐式授权签发令牌之前，您需要创建一个隐式授权客户端。您可以使用带 `--implicit` 选项的 `passport:client` Artisan 命令来完成。

```shell
php artisan passport:client --implicit
```

启用该授权并创建隐式客户端后，开发者可以使用其客户端 ID 从您的应用请求访问令牌。消费方应用应向您的应用的 `/oauth/authorize` 路由发出重定向请求，如下所示：

```php
use Illuminate\Http\Request;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'token',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

> [!NOTE]
> 请记住，`/oauth/authorize` 路由已由 Passport 定义。您无需手动定义此路由。

<a name="client-credentials-grant"></a>
## 客户端凭据授权

客户端凭据授权适用于机器对机器认证。例如，您可以在通过 API 执行维护任务的定时任务中使用此授权。

在您的应用通过客户端凭据授权签发令牌之前，您需要创建一个客户端凭据授权客户端。您可以使用 `passport:client` Artisan 命令的 `--client` 选项来完成：

```shell
php artisan passport:client --client
```

接下来，将 `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` 中间件分配给路由：

```php
use Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner;

Route::get('/orders', function (Request $request) {
    // Access token is valid and the client is resource owner...
})->middleware(EnsureClientIsResourceOwner::class);
```

要将对路由的访问限制为特定的作用域，您可以向 `using` 方法` 提供所需作用域的列表：

```php
Route::get('/orders', function (Request $request) {
    // Access token is valid, the client is resource owner, and has both "servers:read" and "servers:create" scopes...
})->middleware(EnsureClientIsResourceOwner::using('servers:read', 'servers:create'));
```

> [!WARNING]
> [底层 OAuth2 服务器](https://oauth2.thephpleague.com/database-setup/#:~:text=Please%20note%20that,the%20bearer%20token.) 会将客户端凭据令牌的 `sub` 声明设置为客户端的标识符。默认情况下，Passport 为客户端使用 UUID，因此不会与用户的整数主键冲突。但是，如果您将 `Passport::$clientUuids` 设置为 `false`，客户端凭据令牌可能会意外解析到 ID 与客户端 ID 匹配的用户。在这种情况下，使用此中间件无法保证传入的令牌是客户端凭据令牌。

<a name="retrieving-tokens"></a>
### 获取令牌

要使用此授权类型获取令牌，请向 `oauth/token` 端点发出请求：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'client_credentials',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret',
    'scope' => 'servers:read servers:create',
]);

return $response->json()['access_token'];
```

<a name="personal-access-tokens"></a>
## 个人访问令牌

有时，您的用户可能希望跳过典型的授权码重定向流程，自行签发访问令牌。允许用户通过您应用的 UI 为自己签发令牌，可以方便用户试用您的 API，或者作为一种更简单的通用访问令牌签发方式。

> [!NOTE]
> 如果您的应用主要使用 Passport 来签发个人访问令牌，请考虑使用 [Laravel Sanctum](/docs/{{version}}/sanctum)——Laravel 轻量级的第一方库，用于签发 API 访问令牌。

<a name="creating-a-personal-access-client"></a>
### 创建个人访问客户端

在您的应用可以签发个人访问令牌之前，您需要创建一个个人访问客户端。您可以通过执行带 `--personal` 选项的 `passport:client` Artisan 命令来完成。如果您已经运行过 `passport:install` 命令，则无需再运行此命令：

```shell
php artisan passport:client --personal
```

<a name="customizing-the-user-provider-for-pat"></a>
### 自定义用户提供者

如果您的应用使用多个[认证用户提供者](/docs/{{version}}/authentication#introduction)，您可以在通过 `artisan passport:client --personal` 命令创建客户端时提供 `--provider` 选项，以指定个人访问授权客户端使用哪个用户提供者。给定的提供者名称应与应用的 `config/auth.php` 配置文件中定义的有效提供者匹配。然后，您可以[使用中间件保护路由](#multiple-authentication-guards)，以确保只有来自该守卫所指定提供者的用户才能通过授权。

<a name="managing-personal-access-tokens"></a>
### 管理个人访问令牌

创建个人访问客户端后，您可以使用 `App\Models\User` 模型实例上的 `createToken` 方法为给定用户签发令牌。`createToken` 方法接受令牌名称作为第一个参数，并接受一个可选的[作用域](#token-scopes)数组作为第二个参数：

```php
use App\Models\User;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Creating a token without scopes...
$token = $user->createToken('My Token')->accessToken;

// Creating a token with scopes...
$token = $user->createToken('My Token', ['user:read', 'orders:create'])->accessToken;

// Creating a token with all scopes...
$token = $user->createToken('My Token', ['*'])->accessToken;

// Retrieving all the valid personal access tokens that belong to the user...
$tokens = $user->tokens()
    ->with('client')
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get()
    ->filter(fn (Token $token) => $token->client->hasGrantType('personal_access'));
```

<a name="protecting-routes"></a>
## 保护路由

<a name="via-middleware"></a>
### 通过中间件

Passport 包含一个[认证守卫](/docs/{{version}}/authentication#adding-custom-guards)，用于验证传入请求中的访问令牌。将 `api` 守卫配置为使用 `passport` 驱动后，您只需在需要有效访问令牌的路由上指定 `auth:api` 中间件即可：

```php
Route::get('/user', function () {
    // Only API authenticated users may access this route...
})->middleware('auth:api');
```

> [!WARNING]
> 如果您使用的是[客户端凭据授权](#client-credentials-grant)，则应使用 [`Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` 中间件](#client-credentials-grant)来保护路由，而不是 `auth:api` 中间件。

<a name="multiple-authentication-guards"></a>
#### 多个认证守卫

如果您的应用认证不同类型的用户，而这些用户可能使用完全不同的 Eloquent 模型，您很可能需要为应用中的每种用户提供者类型定义一个守卫配置。这使您能够保护针对特定用户提供者的请求。例如，给定 `config/auth.php` 配置文件中的以下守卫配置：

```php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],

    'api-customers' => [
        'driver' => 'passport',
        'provider' => 'customers',
    ],
],
```

以下路由将使用 `api-customers` 守卫（该守卫使用 `customers` 用户提供者）来认证传入的请求：

```php
Route::get('/customer', function () {
    // ...
})->middleware('auth:api-customers');
```

> [!NOTE]
> 有关在 Passport 中使用多个用户提供者的更多信息，请参阅[个人访问令牌文档](#customizing-the-user-provider-for-pat)和[密码授权文档](#customizing-the-user-provider)。

<a name="passing-the-access-token"></a>
### 传递访问令牌

调用受 Passport 保护的路由时，您应用的 API 消费方应将其访问令牌作为 `Bearer` 令牌，放在请求的 `Authorization` 标头中。例如，使用 `Http` 门面时：

```php
use Illuminate\Support\Facades\Http;

$response = Http::withHeaders([
    'Accept' => 'application/json',
    'Authorization' => "Bearer $accessToken",
])->get('https://passport-app.test/api/user');

return $response->json();
```

<a name="token-scopes"></a>
## 令牌作用域

作用域允许您的 API 客户端在请求授权访问账户时请求一组特定的权限。例如，如果您正在构建电子商务应用，并非所有 API 消费方都需要下单能力。相反，您可以只允许消费方请求授权访问订单发货状态。换句话说，作用域允许您应用的用户限制第三方应用代表他们执行的操作。

<a name="defining-scopes"></a>
### 定义作用域

您可以在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中使用 `Passport::tokensCan` 方法定义 API 的作用域。`tokensCan` 方法接受由作用域名称和作用域描述组成的数组。作用域描述可以是您想要的任何内容，并将显示在授权批准屏幕上给用户：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::tokensCan([
        'user:read' => 'Retrieve the user info',
        'orders:create' => 'Place orders',
        'orders:read:status' => 'Check order status',
    ]);
}
```

<a name="default-scope"></a>
### 默认作用域

如果客户端未请求任何特定作用域，您可以使用 `defaultScopes` 方法配置 Passport 服务器，将默认作用域附加到令牌。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Passport\Passport;

Passport::tokensCan([
    'user:read' => 'Retrieve the user info',
    'orders:create' => 'Place orders',
    'orders:read:status' => 'Check order status',
]);

Passport::defaultScopes([
    'user:read',
    'orders:create',
]);
```

<a name="assigning-scopes-to-tokens"></a>
### 为令牌分配作用域

<a name="when-requesting-authorization-codes"></a>
#### 请求授权码时

使用授权码授权请求访问令牌时，消费方应将所需的作用域指定为 `scope` 查询字符串参数。`scope` 参数应是以空格分隔的作用域列表：

```php
Route::get('/redirect', function () {
    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="when-issuing-personal-access-tokens"></a>
#### 签发个人访问令牌时

如果您使用 `App\Models\User` 模型的 `createToken` 方法签发个人访问令牌，可以将所需作用域的数组作为第二个参数传递给该方法：

```php
$token = $user->createToken('My Token', ['orders:create'])->accessToken;
```

<a name="checking-scopes"></a>
### 检查作用域

Passport 包含两个中间件，可用于验证传入请求是否使用已授予给定作用域的令牌进行认证。

<a name="check-for-all-scopes"></a>
#### 检查所有作用域

`Laravel\Passport\Http\Middleware\CheckToken` 中间件可以分配给路由，以验证传入请求的访问令牌具有列出的所有作用域：

```php
use Laravel\Passport\Http\Middleware\CheckToken;

Route::get('/orders', function () {
    // Access token has both "orders:read" and "orders:create" scopes...
})->middleware(['auth:api', CheckToken::using('orders:read', 'orders:create')]);
```

<a name="check-for-any-scopes"></a>
#### 检查任意作用域

`Laravel\Passport\Http\Middleware\CheckTokenForAnyScope` 中间件可以分配给路由，以验证传入请求的访问令牌具有列出的作用域中的*至少一个*：

```php
use Laravel\Passport\Http\Middleware\CheckTokenForAnyScope;

Route::get('/orders', function () {
    // Access token has either "orders:read" or "orders:create" scope...
})->middleware(['auth:api', CheckTokenForAnyScope::using('orders:read', 'orders:create')]);
```

<a name="scope-attributes"></a>
#### 作用域属性

如果您的应用使用[控制器中间件属性](/docs/{{version}}/controllers#middleware-attributes)，您可以使用 `Laravel\Passport\Attributes\AuthorizeToken` 属性作为 Passport 作用域中间件的便捷快捷方式：

```php
<?php

namespace App\Http\Controllers;

use Laravel\Passport\Attributes\AuthorizeToken;

#[AuthorizeToken('orders:read')]
#[AuthorizeToken('orders:create', only: ['store'])]
class OrderController
{
    #[AuthorizeToken(['orders:read', 'orders:create'], anyScope: true)]
    public function index()
    {
        // Access token has either "orders:read" or "orders:create" scope...
    }

    public function store()
    {
        // Access token has both "orders:read" and "orders:create" scopes...
    }
}
```

默认情况下，`AuthorizeToken` 属性要求具有所有给定作用域。如果您传入 `anyScope: true`，则当令牌具有至少一个给定作用域时，请求即通过授权。

<a name="checking-scopes-on-a-token-instance"></a>
#### 在令牌实例上检查作用域

当使用访问令牌认证的请求进入您的应用后，您仍然可以使用已认证的 `App\Models\User` 实例上的 `tokenCan` 方法来检查令牌是否具有给定作用域：

```php
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    if ($request->user()->tokenCan('orders:create')) {
        // ...
    }
});
```

<a name="additional-scope-methods"></a>
#### 其他作用域方法

`scopeIds` 方法将返回所有已定义 ID/名称的数组：

```php
use Laravel\Passport\Passport;

Passport::scopeIds();
```

`scopes` 方法将返回所有已定义作用域的数组，元素为 `Laravel\Passport\Scope` 的实例：

```php
Passport::scopes();
```

`scopesFor` 方法将返回与给定 ID/名称匹配的 `Laravel\Passport\Scope` 实例数组：

```php
Passport::scopesFor(['user:read', 'orders:create']);
```

您可以使用 `hasScope` 方法确定给定作用域是否已定义：

```php
Passport::hasScope('orders:create');
```

<a name="spa-authentication"></a>
## SPA 认证

构建 API 时，能够从您的 JavaScript 应用中使用自己的 API 可能非常有用。这种 API 开发方式允许您自己的应用使用您与外界共享的同一个 API。同一个 API 可以由您的 Web 应用、移动应用、第三方应用以及您发布到各种包管理器上的任何 SDK 使用。

通常，如果您想从 JavaScript 应用使用自己的 API，需要手动将访问令牌发送到应用，并在每次向应用发送请求时携带它。不过，Passport 包含一个可以为您处理此事的中间件。您只需将 `CreateFreshApiToken` 中间件追加到应用的 `bootstrap/app.php` 文件中的 `web` 中间件组：

```php
use Laravel\Passport\Http\Middleware\CreateFreshApiToken;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        CreateFreshApiToken::class,
    ]);
})
```

> [!WARNING]
> 您应确保 `CreateFreshApiToken` 中间件是中间件栈中最后列出的中间件。

此中间件将向您的出站响应附加一个 `laravel_token` cookie。该 cookie 包含一个加密的 JWT，Passport 将使用它来认证来自您 JavaScript 应用的 API 请求。该 JWT 的生存期等于您的 `session.lifetime` 配置值。现在，由于浏览器会在所有后续请求中自动发送该 cookie，您可以向应用的 API 发出请求，而无需显式传递访问令牌：

```js
axios.get('/api/user')
    .then(response => {
        console.log(response.data);
    });
```

<a name="customizing-the-cookie-name"></a>
#### 自定义 Cookie 名称

如有需要，您可以使用 `Passport::cookie` 方法自定义 `laravel_token` cookie 的名称。通常，您应该在应用的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用此方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::cookie('custom_name');
}
```

<a name="csrf-protection"></a>
#### CSRF 保护

使用此认证方法时，您需要确保请求中包含有效的 CSRF 令牌标头。骨架应用和所有入门套件附带的默认 Laravel JavaScript 脚手架包含一个 [Axios](https://github.com/axios/axios) 实例，它会自动使用加密的 `XSRF-TOKEN` cookie 值，在同源请求中发送 `X-XSRF-TOKEN` 标头。

> [!NOTE]
> 如果您选择发送 `X-CSRF-TOKEN` 标头而不是 `X-XSRF-TOKEN`，则需要使用由 `csrf_token()` 提供的未加密令牌。

<a name="events"></a>
## 事件

Passport 在签发访问令牌和刷新令牌时会触发事件。您可以[监听这些事件](/docs/{{version}}/events)，以修剪或撤销数据库中的其他访问令牌：

<div class="overflow-auto">

| 事件名称                                       |
| --------------------------------------------- |
| `Laravel\Passport\Events\AccessTokenCreated`  |
| `Laravel\Passport\Events\AccessTokenRevoked`  |
| `Laravel\Passport\Events\RefreshTokenCreated` |

</div>

<a name="testing"></a>
## 测试

Passport 的 `actingAs` 方法可用于指定当前已认证的用户及其作用域。传递给 `actingAs` 方法的第一个参数是用户实例，第二个参数是应授予用户令牌的作用域数组：

```php tab=Pest
use App\Models\User;
use Laravel\Passport\Passport;

test('orders can be created', function () {
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Passport\Passport;

public function test_orders_can_be_created(): void
{
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
}
```

Passport 的 `actingAsClient` 方法可用于指定当前已认证的客户端及其作用域。传递给 `actingAsClient` 方法的第一个参数是客户端实例，第二个参数是应授予客户端令牌的作用域数组：

```php tab=Pest
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

test('servers can be retrieved', function () {
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

public function test_servers_can_be_retrieved(): void
{
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
}
```
