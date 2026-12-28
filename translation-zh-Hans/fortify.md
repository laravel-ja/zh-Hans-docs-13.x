# Laravel Fortify

- [简介](#introduction)
    - [什么是 Fortify？](#what-is-fortify)
    - [何时应该使用 Fortify？](#when-should-i-use-fortify)
- [安装](#installation)
    - [Fortify 功能](#fortify-features)
    - [禁用视图](#disabling-views)
- [认证](#authentication)
    - [自定义用户认证](#customizing-user-authentication)
    - [自定义认证管道](#customizing-the-authentication-pipeline)
    - [自定义重定向](#customizing-authentication-redirects)
- [双因素认证](#two-factor-authentication)
    - [启用双因素认证](#enabling-two-factor-authentication)
    - [使用双因素认证进行认证](#authenticating-with-two-factor-authentication)
    - [禁用双因素认证](#disabling-two-factor-authentication)
- [通行密钥](#passkeys)
    - [启用通行密钥](#enabling-passkeys)
    - [JavaScript 客户端](#passkeys-javascript-client)
    - [使用通行密钥进行认证](#authenticating-with-passkeys)
    - [使用通行密钥确认密码](#confirming-password-with-passkeys)
    - [注册通行密钥](#registering-passkeys)
    - [删除通行密钥](#deleting-passkeys)
- [注册](#registration)
    - [自定义注册](#customizing-registration)
- [密码重置](#password-reset)
    - [请求密码重置链接](#requesting-a-password-reset-link)
    - [重置密码](#resetting-the-password)
    - [自定义密码重置](#customizing-password-resets)
- [电子邮件验证](#email-verification)
    - [保护路由](#protecting-routes)
- [密码确认](#password-confirmation)

<a name="introduction"></a>
## 简介

[Laravel Fortify](https://github.com/laravel/fortify) 是一个与前端无关的 Laravel 认证后端实现。Fortify 注册实现 Laravel 所有认证功能所需的路由和控制器，包括登录、注册、密码重置、电子邮件验证等。安装 Fortify 后，您可以运行 `route:list` Artisan 命令来查看 Fortify 已注册的路由。

由于 Fortify 不提供自己的用户界面，它旨在与您自己的用户界面配合使用，由您的用户界面向其注册的路由发出请求。在本文档的其余部分中，我们将详细讨论如何向这些路由发出请求。

> [!NOTE]
> 请记住，Fortify 是一个旨在帮助您快速开始实现 Laravel 认证功能的软件包。**您并不被要求必须使用它。** 您始终可以自由地按照[认证](/docs/{{version}}/authentication)、[密码重置](/docs/{{version}}/passwords) 和[电子邮件验证](/docs/{{version}}/verification) 文档中提供的说明，手动与 Laravel 的认证服务进行交互。

<a name="what-is-fortify"></a>
### 什么是 Fortify？

如前所述，Laravel Fortify 是一个与前端无关的 Laravel 认证后端实现。Fortify 注册实现 Laravel 所有认证功能所需的路由和控制器，包括登录、注册、密码重置、电子邮件验证等。

**要使用 Laravel 的认证功能，并不要求您使用 Fortify。** 您始终可以自由地按照[认证](/docs/{{version}}/authentication)、[密码重置](/docs/{{version}}/passwords) 和[电子邮件验证](/docs/{{version}}/verification) 文档中提供的说明，手动与 Laravel 的认证服务进行交互。

如果您是 Laravel 新手，您可能希望探索[我们的应用程序入门套件](/docs/{{version}}/starter-kits)。Laravel 的应用程序入门套件在内部使用 Fortify 为您的应用程序提供认证脚手架，其中包括使用 [Tailwind CSS](https://tailwindcss.com) 构建的用户界面。这使您可以学习并熟悉 Laravel 的认证功能。

Laravel Fortify 本质上是将我们应用程序入门套件的路由和控制器作为一个不包含用户界面的软件包提供出来。这使您仍然可以快速地为应用程序的认证层搭建后端实现的脚手架，而不必受制于任何特定的前端主张。

<a name="when-should-i-use-fortify"></a>
### 何时应该使用 Fortify？

您可能想知道什么时候适合使用 Laravel Fortify。首先，如果您正在使用 Laravel 的某个[应用程序入门套件](/docs/{{version}}/starter-kits)，则无需安装 Laravel Fortify，因为 Laravel 的所有应用程序入门套件都使用 Fortify，并且已经提供了完整的认证实现。

如果您没有使用应用程序入门套件，而您的应用程序需要认证功能，您有两种选择：手动实现应用程序的认证功能，或者使用 Laravel Fortify 来提供这些功能的后端实现。

如果您选择安装 Fortify，您的用户界面将向本文档中详述的 Fortify 认证路由发出请求，以便对用户进行认证和注册。

如果您选择手动与 Laravel 的认证服务进行交互而不是使用 Fortify，您可以按照[认证](/docs/{{version}}/authentication)、[密码重置](/docs/{{version}}/passwords) 和[电子邮件验证](/docs/{{version}}/verification) 文档中提供的说明进行操作。

<a name="laravel-fortify-and-laravel-sanctum"></a>
#### Laravel Fortify 与 Laravel Sanctum

有些开发者会对 [Laravel Sanctum](/docs/{{version}}/sanctum) 与 Laravel Fortify 之间的区别感到困惑。由于这两个软件包解决的是两个不同但相关的问题，因此 Laravel Fortify 和 Laravel Sanctum 并不是互斥或相互竞争的软件包。

Laravel Sanctum 只关注管理 API 令牌，以及使用会话 Cookie 或令牌对现有用户进行认证。Sanctum 不提供任何处理用户注册、密码重置等的路由。

如果您试图为一个提供 API 或作为单页应用后端的应用程序手动构建认证层，您完全可能同时使用 Laravel Fortify（用于用户注册、密码重置等）和 Laravel Sanctum（API 令牌管理、会话认证）。

<a name="installation"></a>
## 安装

首先，使用 Composer 包管理器安装 Fortify：

```shell
composer require laravel/fortify
```

接下来，使用 `fortify:install` Artisan 命令发布 Fortify 的资源：

```shell
php artisan fortify:install
```

该命令将把 Fortify 的操作发布到您的 `app/Actions` 目录，如果该目录不存在，将会创建它。此外，`FortifyServiceProvider`、配置文件和所有必要的数据库迁移也将被发布。

接下来，您应该迁移您的数据库：

```shell
php artisan migrate
```

<a name="fortify-features"></a>
### Fortify 功能

`fortify` 配置文件包含一个 `features` 配置数组。该数组定义了 Fortify 默认将公开哪些后端路由/功能。我们建议您只启用以下功能，这些是大多数 Laravel 应用程序提供的基本认证功能：

```php
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
],
```

<a name="disabling-views"></a>
### 禁用视图

默认情况下，Fortify 定义了旨在返回视图的路由，例如登录屏幕或注册屏幕。然而，如果您正在构建一个由 JavaScript 驱动的单页应用，您可能不需要这些路由。因此，您可以通过将应用程序的 `config/fortify.php` 配置文件中的 `views` 配置值设置为 `false` 来完全禁用这些路由：

```php
'views' => false,
```

<a name="disabling-views-and-password-reset"></a>
#### 禁用视图与密码重置

如果您选择禁用 Fortify 的视图，并且将为您的应用程序实现密码重置功能，您仍然应该定义一个名为 `password.reset` 的路由，负责显示应用程序的“重置密码”视图。这是必需的，因为 Laravel 的 `Illuminate\Auth\Notifications\ResetPassword` 通知将通过 `password.reset` 命名路由生成密码重置 URL。

<a name="authentication"></a>
## 认证

要开始使用，我们需要告诉 Fortify 如何返回我们的“登录”视图。请记住，Fortify 是一个无头认证库。如果您想要一个已经为您完成的 Laravel 认证功能的前端实现，您应该使用[应用程序入门套件](/docs/{{version}}/starter-kits)。

所有认证视图的渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法。Fortify 将负责定义返回此视图的 `/login` 路由：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::loginView(function () {
        return view('auth.login');
    });

    // ...
}
```

您的登录模板应包含一个向 `/login` 发出 POST 请求的表单。`/login` 端点期望一个字符串 `email`/`username` 和一个 `password`。电子邮件/用户名字段的名称应与 `config/fortify.php` 配置文件中的 `username` 值匹配。此外，可以提供一个布尔值 `remember` 字段，用于指示用户希望使用 Laravel 提供的“记住我”功能。

如果登录尝试成功，Fortify 将把您重定向到通过应用程序的 `fortify` 配置文件中的 `home` 配置选项所配置的 URI。如果登录请求是 XHR 请求，则会返回 200 HTTP 响应。

如果请求未成功，用户将被重定向回登录屏幕，您可以通过共享的 `$errors` [Blade 模板变量](/docs/{{version}}/validation#quick-displaying-the-validation-errors) 访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。

<a name="customizing-user-authentication"></a>
### 自定义用户认证

Fortify 将根据提供的凭据以及为您的应用程序配置的认证守卫自动检索并认证用户。然而，您有时可能希望对登录凭据的认证方式以及用户的检索方式进行完全自定义。幸运的是，Fortify 允许您使用 `Fortify::authenticateUsing` 方法轻松实现这一点。

该方法接受一个闭包，该闭包接收传入的 HTTP 请求。闭包负责验证附加到请求上的登录凭据并返回关联的用户实例。如果凭据无效或找不到用户，闭包应返回 `null` 或 `false`。通常，您应该从 `FortifyServiceProvider` 的 `boot` 方法中调用此方法：

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::authenticateUsing(function (Request $request) {
        $user = User::where('email', $request->email)->first();

        if ($user &&
            Hash::check($request->password, $user->password)) {
            return $user;
        }
    });

    // ...
}
```

<a name="authentication-guard"></a>
#### 认证守卫

您可以在应用程序的 `fortify` 配置文件中自定义 Fortify 使用的认证守卫。但是，您应确保所配置的守卫是 `Illuminate\Contracts\Auth\StatefulGuard` 的实现。如果您试图使用 Laravel Fortify 对 SPA 进行认证，您应该将 Laravel 默认的 `web` 守卫与 [Laravel Sanctum](https://laravel.com/docs/sanctum) 结合使用。

<a name="customizing-the-authentication-pipeline"></a>
### 自定义认证管道

Laravel Fortify 通过一个由可调用类组成的管道来认证登录请求。如果您愿意，您可以定义一个自定义的类管道，登录请求应通过该管道传递。每个类都应该有一个 `__invoke` 方法，该方法接收传入的 `Illuminate\Http\Request` 实例，以及与[中间件](/docs/{{version}}/middleware)一样的一个 `$next` 变量，调用该变量以便将请求传递给管道中的下一个类。

要定义您的自定义管道，您可以使用 `Fortify::authenticateThrough` 方法。该方法接受一个闭包，该闭包应返回用于处理登录请求的类数组。通常，您应该从 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法。

下面的示例包含默认的管道定义，您可以将其作为进行自定义修改时的起点：

```php
use Laravel\Fortify\Actions\AttemptToAuthenticate;
use Laravel\Fortify\Actions\CanonicalizeUsername;
use Laravel\Fortify\Actions\EnsureLoginIsNotThrottled;
use Laravel\Fortify\Actions\PrepareAuthenticatedSession;
use Laravel\Fortify\Actions\RedirectIfTwoFactorAuthenticatable;
use Laravel\Fortify\Features;
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

Fortify::authenticateThrough(function (Request $request) {
    return array_filter([
            config('fortify.limiters.login') ? null : EnsureLoginIsNotThrottled::class,
            config('fortify.lowercase_usernames') ? CanonicalizeUsername::class : null,
            Features::enabled(Features::twoFactorAuthentication()) ? RedirectIfTwoFactorAuthenticatable::class : null,
            AttemptToAuthenticate::class,
            PrepareAuthenticatedSession::class,
    ]);
});
```

#### 认证节流

默认情况下，Fortify 将使用 `EnsureLoginIsNotThrottled` 中间件对认证尝试进行节流。该中间件对以用户名和 IP 地址组合为单位的尝试进行节流。

某些应用程序可能需要不同的认证尝试节流方式，例如仅按 IP 地址进行节流。因此，Fortify 允许您通过 `fortify.limiters.login` 配置选项指定您自己的[速率限制器](/docs/{{version}}/routing#rate-limiting)。

当配置了自定义的登录速率限制器时，Fortify 会自动将相应的 `throttle` 中间件应用到其登录路由，因此您无需手动附加该中间件。

此配置选项位于应用程序的 `config/fortify.php` 配置文件中。

> [!NOTE]
> 结合使用节流、[双因素认证](/docs/{{version}}/fortify#two-factor-authentication)以及外部 Web 应用程序防火墙（WAF），将为您的合法应用程序用户提供最强大的防御。

<a name="customizing-authentication-redirects"></a>
### 自定义重定向

如果登录尝试成功，Fortify 将把您重定向到通过应用程序的 `fortify` 配置文件中的 `home` 配置选项所配置的 URI。如果登录请求是 XHR 请求，则会返回 200 HTTP 响应。用户注销应用程序后，将被重定向到 `/` URI。

如果您需要对此行为进行高级自定义，您可以将 `LoginResponse` 和 `LogoutResponse` 契约的实现绑定到 Laravel [服务容器](/docs/{{version}}/container)中。通常，这应该在应用程序的 `App\Providers\FortifyServiceProvider` 类的 `register` 方法中完成：

```php
use Laravel\Fortify\Contracts\LogoutResponse;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->instance(LogoutResponse::class, new class implements LogoutResponse {
        public function toResponse($request)
        {
            return redirect('/');
        }
    });
}
```

<a name="two-factor-authentication"></a>
## 双因素认证

当启用 Fortify 的双因素认证功能时，用户在认证过程中需要输入一个六位数字令牌。该令牌使用基于时间的一次性密码（TOTP）生成，可以从任何兼容 TOTP 的移动身份验证器应用程序（例如 Google Authenticator）中获取。

在开始之前，您应该首先确保应用程序的 `App\Models\User` 模型使用了 `Laravel\Fortify\TwoFactorAuthenticatable` trait：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\TwoFactorAuthenticatable;

class User extends Authenticatable
{
    use Notifiable, TwoFactorAuthenticatable;
}
```

接下来，您应该在应用程序中构建一个屏幕，用户可以在其中管理他们的双因素认证设置。该屏幕应允许用户启用和禁用双因素认证，以及重新生成他们的双因素认证恢复码。

> 默认情况下，`fortify` 配置文件的 `features` 数组指示 Fortify 的双因素认证设置在修改之前需要密码确认。因此，在继续之前，您的应用程序应该实现 Fortify 的[密码确认](#password-confirmation)功能。

<a name="enabling-two-factor-authentication"></a>
### 启用双因素认证

要开始启用双因素认证，您的应用程序应向 Fortify 定义的 `/user/two-factor-authentication` 端点发出 POST 请求。如果请求成功，用户将被重定向回先前的 URL，并且 `status` 会话变量将被设置为 `two-factor-authentication-enabled`。您可以在模板中检测这个 `status` 会话变量以显示相应的成功消息。如果请求是 XHR 请求，则将返回 `200` HTTP 响应。

在选择启用双因素认证后，用户仍然必须通过提供有效的双因素认证码来“确认”其双因素认证配置。因此，您的“成功”消息应指示用户仍然需要确认双因素认证：

```html
@if (session('status') == 'two-factor-authentication-enabled')
    <div class="mb-4 font-medium text-sm">
        Please finish configuring two-factor authentication below.
    </div>
@endif
```

接下来，您应该显示双因素认证二维码，供用户扫描到他们的身份验证器应用程序中。如果您使用 Blade 渲染应用程序的前端，您可以使用用户实例上可用的 `twoFactorQrCodeSvg` 方法检索二维码 SVG：

```php
$request->user()->twoFactorQrCodeSvg();
```

如果您正在构建由 JavaScript 驱动的前端，您可以向 `/user/two-factor-qr-code` 端点发出 XHR GET 请求，以检索用户的双因素认证二维码。该端点将返回一个包含 `svg` 键的 JSON 对象。

<a name="confirming-two-factor-authentication"></a>
#### 确认双因素认证

除了显示用户的双因素认证二维码之外，您还应该提供一个文本输入框，用户可以在其中提供有效的认证码来“确认”其双因素认证配置。该代码应通过向 Fortify 定义的 `/user/confirmed-two-factor-authentication` 端点发出 POST 请求来提供给 Laravel 应用程序。

如果请求成功，用户将被重定向回先前的 URL，并且 `status` 会话变量将被设置为 `two-factor-authentication-confirmed`：

```html
@if (session('status') == 'two-factor-authentication-confirmed')
    <div class="mb-4 font-medium text-sm">
        Two-factor authentication confirmed and enabled successfully.
    </div>
@endif
```

如果向双因素认证确认端点发出的请求是通过 XHR 请求进行的，则将返回 `200` HTTP 响应。

<a name="displaying-the-recovery-codes"></a>
#### 显示恢复码

您还应该显示用户的双因素恢复码。这些恢复码允许用户在失去对移动设备的访问权限时进行认证。如果您使用 Blade 渲染应用程序的前端，您可以通过已认证的用户实例访问恢复码：

```php
(array) $request->user()->recoveryCodes();
```

如果您正在构建由 JavaScript 驱动的前端，您可以向 `/user/two-factor-recovery-codes` 端点发出 XHR GET 请求。该端点将返回一个包含用户恢复码的 JSON 数组。

要重新生成用户的恢复码，您的应用程序应向 `/user/two-factor-recovery-codes` 端点发出 POST 请求。

<a name="authenticating-with-two-factor-authentication"></a>
### 使用双因素认证进行认证

在认证过程中，Fortify 会自动将用户重定向到应用程序的双因素认证挑战屏幕。但是，如果您的应用程序正在发出 XHR 登录请求，则在成功认证尝试后返回的 JSON 响应将包含一个具有 `two_factor` 布尔属性的 JSON 对象。您应该检查此值，以了解是否应该重定向到应用程序的双因素认证挑战屏幕。

要开始实现双因素认证功能，我们需要告诉 Fortify 如何返回我们的双因素认证挑战视图。Fortify 的所有认证视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::twoFactorChallengeView(function () {
        return view('auth.two-factor-challenge');
    });

    // ...
}
```

Fortify 将负责定义返回此视图的 `/two-factor-challenge` 路由。您的 `two-factor-challenge` 模板应包含一个向 `/two-factor-challenge` 端点发出 POST 请求的表单。`/two-factor-challenge` 操作期望一个包含有效 TOTP 令牌的 `code` 字段，或者一个包含用户某个恢复码的 `recovery_code` 字段。

如果登录尝试成功，Fortify 将把用户重定向到通过应用程序的 `fortify` 配置文件中的 `home` 配置选项所配置的 URI。如果登录请求是 XHR 请求，则将返回 204 HTTP 响应。

如果请求未成功，用户将被重定向回双因素挑战屏幕，您可以通过共享的 `$errors` [Blade 模板变量](/docs/{{version}}/validation#quick-displaying-the-validation-errors) 访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。

<a name="disabling-two-factor-authentication"></a>
### 禁用双因素认证

要禁用双因素认证，您的应用程序应向 `/user/two-factor-authentication` 端点发出 DELETE 请求。请记住，Fortify 的双因素认证端点在被调用之前需要[密码确认](#password-confirmation)。

<a name="passkeys"></a>
## 通行密钥

Fortify 使用 WebAuthn 支持通行密钥认证。通行密钥允许用户使用平台身份验证器（例如 Face ID、Touch ID、Windows Hello 或硬件安全密钥）在没有密码的情况下进行认证。

<a name="enabling-passkeys"></a>
### 启用通行密钥

要开始使用，请确保在应用程序的 `fortify` 配置文件中启用了 `passkeys` 功能：

```php
use Laravel\Fortify\Features;

'features' => [
    // ...
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

`confirmPassword` 选项决定了 Fortify 在注册或删除通行密钥之前是否需要[密码确认](#password-confirmation)。

接下来，请确保应用程序的 `App\Models\User` 模型实现了 `Laravel\Fortify\Contracts\PasskeyUser` 并使用 `Laravel\Fortify\PasskeyAuthenticatable` trait：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\Contracts\PasskeyUser;
use Laravel\Fortify\PasskeyAuthenticatable;

class User extends Authenticatable implements PasskeyUser
{
    use Notifiable, PasskeyAuthenticatable;
}
```

Fortify 的通行密钥配置选项可以使用应用程序的 `config/fortify.php` 文件中的 `passkeys` 配置数组进行自定义：

```php
'passkeys' => [
    'relying_party_id' => parse_url(config('app.url'), PHP_URL_HOST),
    'allowed_origins' => [config('app.url')],
    'user_handle_secret' => config('app.key'),
    'timeout' => 60000,
],
```

> [!NOTE]
> Fortify 封装了 `laravel/passkeys` Composer 包并为您进行了配置。如果您使用 Fortify 的通行密钥功能，您应该使用应用程序的 `config/fortify.php` 文件配置通行密钥。您无需发布 `laravel/passkeys` 配置文件，其中定义的任何值都将被 Fortify 覆盖。

`relying_party_id` 应与应用程序的域匹配。`allowed_origins` 数组列出了可以完成通行密钥注册和认证的浏览器源。`user_handle_secret` 用于派生不透明的用户标识符，确保在多次通行密钥注册中识别出同一个用户。`timeout` 选项控制通行密钥注册和认证操作可以保持活动的时长。

Fortify 为其通行密钥登录、确认和注册路由应用了专用的通行密钥速率限制器。如有需要，您可以使用 `fortify.limiters.passkeys` 配置选项以及相应的 `RateLimiter::for(...)` 定义进行自定义。

<a name="passkeys-javascript-client"></a>
### JavaScript 客户端

如果您正在构建自定义前端，包括带有浏览器端脚本的 Blade 应用程序，您可以使用官方的 [`@laravel/passkeys`](https://www.npmjs.com/package/@laravel/passkeys) 软件包。该软件包处理浏览器端的 WebAuthn 仪式，并向 Fortify 的通行密钥端点发送请求。

通过 npm 安装该软件包：

```shell
npm install @laravel/passkeys
```

然后，您可以从您的前端发起通行密钥注册和验证：

```js
import { Passkeys } from "@laravel/passkeys";

await Passkeys.register({ name: "MacBook Pro" });
await Passkeys.verify();
```

如果您的应用程序使用自定义的通行密钥端点 URI，您可以按调用覆盖路由：

```js
await Passkeys.verify({
    routes: {
        options: "/passkeys/confirm/options",
        submit: "/passkeys/confirm",
    },
});

await Passkeys.register({
    name: "MacBook Pro",
    routes: {
        options: "/user/passkeys/options",
        submit: "/user/passkeys",
    },
});
```

该软件包还通过 `@laravel/passkeys/react`、`@laravel/passkeys/vue` 和 `@laravel/passkeys/svelte` 提供 React、Vue 和 Svelte 辅助函数。

<a name="authenticating-with-passkeys"></a>
### 使用通行密钥进行认证

要使用通行密钥对用户进行认证，您的应用程序应首先向 `/passkeys/login/options` 端点发出 GET 请求。该端点返回 WebAuthn 挑战选项，您的前端应将这些选项传递给 `navigator.credentials.get(...)`。

在浏览器返回凭据后，您的应用程序应携带该凭据载荷向 `/passkeys/login` 发出 POST 请求。您还可以包含一个布尔值 `remember` 字段。

如果请求成功，Fortify 将把用户登录到所配置的守卫，并返回以下之一：

<div class="content-list" markdown="1">

- 对于标准请求，重定向到您的预期目的地。
- 对于 XHR 请求，返回包含 `redirect` 键的 JSON 载荷的 `200` HTTP 响应。

</div>

<a name="confirming-password-with-passkeys"></a>
### 使用通行密钥确认密码

对于已认证的会话，Fortify 提供了通行密钥确认端点，以满足 Laravel 对当前会话的密码确认要求。

要使用通行密钥进行确认，您的应用程序应首先向 `/passkeys/confirm/options` 发出 GET 请求。该端点返回 WebAuthn 挑战选项，您的前端应将这些选项传递给 `navigator.credentials.get(...)`。

在浏览器返回凭据后，您的应用程序应携带该凭据载荷向 `/passkeys/confirm` 发出 POST 请求。

如果请求成功，Fortify 会将当前会话标记为密码已确认，并返回以下之一：

<div class="content-list" markdown="1">

- 对于标准请求，重定向到您的预期目的地。
- 对于 XHR 请求，返回包含 `redirect` 键的 JSON 载荷的 `200` HTTP 响应。

</div>

<a name="registering-passkeys"></a>
### 注册通行密钥

要为已认证的用户注册通行密钥，您的应用程序应首先向 `/user/passkeys/options` 发出 GET 请求。该端点返回 WebAuthn 创建选项，您的前端应将这些选项传递给 `navigator.credentials.create(...)`。

在浏览器返回凭据后，您的应用程序应向 `/user/passkeys` 发出 POST 请求，并携带一个 `name` 字段和一个 `credential` 字段，该字段包含由 `navigator.credentials.create(...)` 返回的序列化 [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) 对象。

如果请求成功，Fortify 将返回以下之一：

<div class="content-list" markdown="1">

- 对于标准请求，返回重定向回先前页面的响应，并在会话中带有 `passkey-registered` 状态。
- 返回 `200` HTTP 响应，其中包含带有 `status` 键的 JSON 载荷，以及新注册的通行密钥的 `id` 和 `name`。

</div>

<a name="deleting-passkeys"></a>
### 删除通行密钥

要删除通行密钥，您的应用程序应向 `/user/passkeys/{passkey}` 发出 DELETE 请求。

如果请求成功，Fortify 将返回以下之一：

<div class="content-list" markdown="1">

- 对于标准请求，返回重定向回先前页面的响应，并在会话中带有 `passkey-deleted` 状态。
- 对于 XHR 请求，返回包含 `status` 键的 JSON 载荷的 `200` HTTP 响应。

</div>

<a name="registration"></a>
## 注册

要开始实现我们应用程序的注册功能，我们需要告诉 Fortify 如何返回我们的“注册”视图。请记住，Fortify 是一个无头认证库。如果您想要一个已经为您完成的 Laravel 认证功能的前端实现，您应该使用[应用程序入门套件](/docs/{{version}}/starter-kits)。

Fortify 的所有视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::registerView(function () {
        return view('auth.register');
    });

    // ...
}
```

Fortify 将负责定义返回此视图的 `/register` 路由。您的 `register` 模板应包含一个向 Fortify 定义的 `/register` 端点发出 POST 请求的表单。

`/register` 端点期望一个字符串 `name`、字符串电子邮件地址/用户名、`password` 和 `password_confirmation` 字段。电子邮件/用户名字段的名称应与应用程序的 `fortify` 配置文件中定义的 `username` 配置值匹配。

如果注册尝试成功，Fortify 将把用户重定向到通过应用程序的 `fortify` 配置文件中的 `home` 配置选项所配置的 URI。如果请求是 XHR 请求，则将返回 201 HTTP 响应。

如果请求未成功，用户将被重定向回注册屏幕，您可以通过共享的 `$errors` [Blade 模板变量](/docs/{{version}}/validation#quick-displaying-the-validation-errors) 访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。

<a name="customizing-registration"></a>
### 自定义注册

用户验证和创建过程可以通过修改 `App\Actions\Fortify\CreateNewUser` 操作进行自定义，该操作是在您安装 Laravel Fortify 时生成的。

<a name="password-reset"></a>
## 密码重置

<a name="requesting-a-password-reset-link"></a>
### 请求密码重置链接

要开始实现我们应用程序的密码重置功能，我们需要告诉 Fortify 如何返回我们的“忘记密码”视图。请记住，Fortify 是一个无头认证库。如果您想要一个已经为您完成的 Laravel 认证功能的前端实现，您应该使用[应用程序入门套件](/docs/{{version}}/starter-kits)。

Fortify 的所有视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::requestPasswordResetLinkView(function () {
        return view('auth.forgot-password');
    });

    // ...
}
```

Fortify 将负责定义返回此视图的 `/forgot-password` 端点。您的 `forgot-password` 模板应包含一个向 `/forgot-password` 端点发出 POST 请求的表单。

`/forgot-password` 端点期望一个字符串 `email` 字段。该字段/数据库列的名称应与应用程序的 `fortify` 配置文件中的 `email` 配置值匹配。

<a name="handling-the-password-reset-link-request-response"></a>
#### 处理密码重置链接请求响应

如果密码重置链接请求成功，Fortify 将把用户重定向回 `/forgot-password` 端点，并向用户发送一封包含可用于重置其密码的安全链接的电子邮件。如果请求是 XHR 请求，则将返回 200 HTTP 响应。

在成功请求后重定向回 `/forgot-password` 端点后，`status` 会话变量可用于显示密码重置链接请求尝试的状态。

`$status` 会话变量的值将与应用程序的 `passwords` [语言文件](/docs/{{version}}/localization)中定义的某个翻译字符串匹配。如果您想自定义此值，并且尚未发布 Laravel 的语言文件，您可以通过 `lang:publish` Artisan 命令进行发布：

```html
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

如果请求未成功，用户将被重定向回请求密码重置链接屏幕，您可以通过共享的 `$errors` [Blade 模板变量](/docs/{{version}}/validation#quick-displaying-the-validation-errors) 访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。

<a name="resetting-the-password"></a>
### 重置密码

要完成我们应用程序的密码重置功能实现，我们需要告诉 Fortify 如何返回我们的“重置密码”视图。

Fortify 的所有视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::resetPasswordView(function (Request $request) {
        return view('auth.reset-password', ['request' => $request]);
    });

    // ...
}
```

Fortify 将负责定义显示此视图的路由。您的 `reset-password` 模板应包含一个向 `/reset-password` 发出 POST 请求的表单。

`/reset-password` 端点期望一个字符串 `email` 字段、一个 `password` 字段、一个 `password_confirmation` 字段，以及一个名为 `token` 的隐藏字段，其中包含 `request()->route('token')` 的值。“email”字段/数据库列的名称应与应用程序的 `fortify` 配置文件中定义的 `email` 配置值匹配。

<a name="handling-the-password-reset-response"></a>
#### 处理密码重置响应

如果密码重置请求成功，Fortify 将重定向回 `/login` 路由，以便用户使用新密码登录。此外，将设置一个 `status` 会话变量，以便您可以在登录屏幕上显示重置的成功状态：

```blade
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

如果请求是 XHR 请求，则将返回 200 HTTP 响应。

如果请求未成功，用户将被重定向回重置密码屏幕，您可以通过共享的 `$errors` [Blade 模板变量](/docs/{{version}}/validation#quick-displaying-the-validation-errors) 访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。

<a name="customizing-password-resets"></a>
### 自定义密码重置

密码重置过程可以通过修改 `App\Actions\Fortify\ResetUserPassword` 操作进行自定义，该操作是在您安装 Laravel Fortify 时生成的。

<a name="email-verification"></a>
## 电子邮件验证

注册后，您可能希望用户在继续访问您的应用程序之前验证其电子邮件地址。要开始使用，请确保您的 `fortify` 配置文件的 `features` 数组中启用了 `emailVerification` 功能。接下来，您应确保 `App\Models\User` 类实现了 `Illuminate\Contracts\Auth\MustVerifyEmail` 接口。

完成这两个设置步骤后，新注册的用户将收到一封提示他们验证其电子邮件地址归属的电子邮件。但是，我们需要告知 Fortify 如何显示电子邮件验证屏幕，该屏幕通知用户需要点击电子邮件中的验证链接。

Fortify 的所有视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::verifyEmailView(function () {
        return view('auth.verify-email');
    });

    // ...
}
```

Fortify 将负责定义当用户被 Laravel 内置的 `verified` 中间件重定向到 `/email/verify` 端点时显示此视图的路由。

您的 `verify-email` 模板应包含一条信息性消息，指示用户点击发送到其电子邮件地址的电子邮件验证链接。

<a name="resending-email-verification-links"></a>
#### 重新发送电子邮件验证链接

如果您愿意，您可以向应用程序的 `verify-email` 模板添加一个按钮，用于触发向 `/email/verification-notification` 端点的 POST 请求。当该端点收到请求时，将向用户发送一封新的验证电子邮件链接，允许用户在之前的链接被意外删除或丢失时获取新的验证链接。

如果重新发送验证链接电子邮件的请求成功，Fortify 将把用户重定向回 `/email/verify` 端点，并带有一个 `status` 会话变量，允许您向用户显示一条信息性消息，告知他们操作成功。如果请求是 XHR 请求，则将返回 202 HTTP 响应：

```blade
@if (session('status') == 'verification-link-sent')
    <div class="mb-4 font-medium text-sm text-green-600">
        A new email verification link has been emailed to you!
    </div>
@endif
```

<a name="protecting-routes"></a>
### 保护路由

要指定某个路由或路由组要求用户已验证其电子邮件地址，您应该将 Laravel 内置的 `verified` 中间件附加到该路由。`verified` 中间件别名由 Laravel 自动注册，并作为 `Illuminate\Auth\Middleware\EnsureEmailIsVerified` 中间件的别名：

```php
Route::get('/dashboard', function () {
    // ...
})->middleware(['verified']);
```

<a name="password-confirmation"></a>
## 密码确认

在构建应用程序时，您偶尔会有一些操作需要在执行之前要求用户确认其密码。通常，这些路由由 Laravel 内置的 `password.confirm` 中间件保护。

要开始实现密码确认功能，我们需要告诉 Fortify 如何返回我们的应用程序的“密码确认”视图。请记住，Fortify 是一个无头认证库。如果您想要一个已经为您完成的 Laravel 认证功能的前端实现，您应该使用[应用程序入门套件](/docs/{{version}}/starter-kits)。

Fortify 的所有视图渲染逻辑都可以使用 `Laravel\Fortify\Fortify` 类提供的相应方法进行自定义。通常，您应该从应用程序的 `App\Providers\FortifyServiceProvider` 类的 `boot` 方法中调用此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::confirmPasswordView(function () {
        return view('auth.confirm-password');
    });

    // ...
}
```

Fortify 将负责定义返回此视图的 `/user/confirm-password` 端点。您的 `confirm-password` 模板应包含一个向 `/user/confirm-password` 端点发出 POST 请求的表单。`/user/confirm-password` 端点期望一个包含用户当前密码的 `password` 字段。

如果密码与用户的当前密码匹配，Fortify 将把用户重定向到他们试图访问的路由。如果请求是 XHR 请求，则将返回 201 HTTP 响应。

如果请求未成功，用户将被重定向回确认密码屏幕，您可以通过共享的 `$errors` Blade 模板变量访问验证错误。或者，如果是 XHR 请求，验证错误将随 422 HTTP 响应一起返回。
