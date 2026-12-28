# 电子邮件验证

- [简介](#introduction)
    - [模型准备](#model-preparation)
    - [数据库准备](#database-preparation)
- [路由](#verification-routing)
    - [电子邮件验证通知](#the-email-verification-notice)
    - [电子邮件验证处理器](#the-email-verification-handler)
    - [重新发送验证电子邮件](#resending-the-verification-email)
    - [保护路由](#protecting-routes)
- [自定义](#customization)
- [事件](#events)

<a name="introduction"></a>
## 简介

许多 Web 应用程序要求用户在使用应用程序之前验证其电子邮件地址。与其强制您为创建的每个应用程序手动重新实现此功能，Laravel 提供了便捷的内置服务，用于发送和验证电子邮件验证请求。

> [!NOTE]
> 想要快速开始吗？在一个全新的 Laravel 应用程序中安装其中一个 [Laravel 应用程序入门套件](/docs/{{version}}/starter-kits)。入门套件将负责为您构建整个认证系统的脚手架，包括电子邮件验证支持。

<a name="model-preparation"></a>
### 模型准备

在开始之前，请验证您的 `App\Models\User` 模型实现了 `Illuminate\Contracts\Auth\MustVerifyEmail` 契约：

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;

    // ...
}
```

一旦将此接口添加到您的模型，新注册的用户将自动收到一封包含电子邮件验证链接的电子邮件。这一过程无缝完成，因为 Laravel 会自动为 `Illuminate\Auth\Events\Registered` 事件注册 `Illuminate\Auth\Listeners\SendEmailVerificationNotification` [监听器](/docs/{{version}}/events)。

如果您在应用程序中手动实现注册，而不是使用[入门套件](/docs/{{version}}/starter-kits)，则应确保在用户注册成功后分发 `Illuminate\Auth\Events\Registered` 事件：

```php
use Illuminate\Auth\Events\Registered;

event(new Registered($user));
```

<a name="database-preparation"></a>
### 数据库准备

接下来，您的 `users` 表必须包含一个 `email_verified_at` 列，用于存储用户电子邮件地址被验证的日期和时间。通常，Laravel 默认的 `0001_01_01_000000_create_users_table.php` 数据库迁移中已经包含该列。

<a name="verification-routing"></a>
## 路由

为了正确实现电子邮件验证，需要定义三个路由。首先，需要一个路由来向用户显示通知，告知他们应点击 Laravel 在注册后发送给他们的验证电子邮件中的电子邮件验证链接。

其次，需要一个路由来处理用户点击电子邮件中的电子邮件验证链接时生成的请求。

第三，如果用户意外丢失了第一封验证链接，需要一个路由来重新发送验证链接。

<a name="the-email-verification-notice"></a>
### 电子邮件验证通知

如前所述，应该定义一个路由，返回一个视图，指示用户点击 Laravel 在注册后通过电子邮件发送给他们的电子邮件验证链接。当用户在未先验证其电子邮件地址的情况下尝试访问应用程序的其他部分时，将向用户显示此视图。请记住，只要您的 `App\Models\User` 模型实现了 `MustVerifyEmail` 接口，该链接就会自动通过电子邮件发送给用户：

```php
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');
```

返回电子邮件验证通知的路由应命名为 `verification.notice`。重要的是，该路由必须被分配这个确切的名称，因为如果用户尚未验证其电子邮件地址，[Laravel 自带](#protecting-routes)的 `verified` 中间件将自动重定向到此路由名称。

> [!NOTE]
> 当手动实现电子邮件验证时，您需要自己定义验证通知视图的内容。如果您希望获得包含所有必要认证和验证视图的脚手架，请查看 [Laravel 应用程序入门套件](/docs/{{version}}/starter-kits)。

<a name="the-email-verification-handler"></a>
### 电子邮件验证处理器

接下来，我们需要定义一个路由，用于处理用户点击通过电子邮件发送给他们的电子邮件验证链接时生成的请求。此路由应命名为 `verification.verify`，并分配 `auth` 和 `signed` 中间件：

```php
use Illuminate\Foundation\Auth\EmailVerificationRequest;

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();

    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');
```

在继续之前，让我们仔细看看这个路由。首先，您会注意到我们使用的是 `EmailVerificationRequest` 请求类型，而不是典型的 `Illuminate\Http\Request` 实例。`EmailVerificationRequest` 是 Laravel 内置的[表单请求](/docs/{{version}}/validation#form-request-validation)。此请求将自动负责验证请求的 `id` 和 `hash` 参数。

接下来，我们可以直接调用请求上的 `fulfill` 方法。此方法将在已认证的用户上调用 `markEmailAsVerified` 方法，并分发 `Illuminate\Auth\Events\Verified` 事件。默认的 `App\Models\User` 模型通过 `Illuminate\Foundation\Auth\User` 基类可以使用 `markEmailAsVerified` 方法。一旦用户的电子邮件地址已被验证，您可以将其重定向到任何您希望的位置。

<a name="resending-the-verification-email"></a>
### 重新发送验证电子邮件

有时用户可能会放错位置或意外删除电子邮件地址验证电子邮件。为了满足这种情况，您可能希望定义一个路由，允许用户请求重新发送验证电子邮件。然后，您可以在[验证通知视图](#the-email-verification-notice)中放置一个简单的表单提交按钮，向此路由发出请求：

```php
use Illuminate\Http\Request;

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();

    return back()->with('message', 'Verification link sent!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');
```

<a name="protecting-routes"></a>
### 保护路由

[路由中间件](/docs/{{version}}/middleware)可用于仅允许已验证的用户访问给定路由。Laravel 包含一个 `verified` [中间件别名](/docs/{{version}}/middleware#middleware-aliases)，它是 `Illuminate\Auth\Middleware\EnsureEmailIsVerified` 中间件类的别名。由于此别名已由 Laravel 自动注册，您只需将 `verified` 中间件附加到路由定义即可。通常，此中间件与 `auth` 中间件配合使用：

```php
Route::get('/profile', function () {
    // Only verified users may access this route...
})->middleware(['auth', 'verified']);
```

如果未验证的用户尝试访问已分配此中间件的路由，他们将自动重定向到 `verification.notice` [命名路由](/docs/{{version}}/routing#named-routes)。

<a name="customization"></a>
## 自定义

<a name="verification-email-customization"></a>
#### 自定义验证电子邮件

尽管默认的电子邮件验证通知应该能满足大多数应用程序的要求，但 Laravel 允许您自定义电子邮件验证邮件消息的构建方式。

要开始，请将一个闭包传递给 `Illuminate\Auth\Notifications\VerifyEmail` 通知提供的 `toMailUsing` 方法。该闭包将接收正在接收通知的可通知模型实例，以及用户必须访问以验证其电子邮件地址的签名电子邮件验证 URL。该闭包应返回 `Illuminate\Notifications\Messages\MailMessage` 的实例。通常，您应该从应用程序的 `AppServiceProvider` 类的 `boot` 方法中调用 `toMailUsing` 方法：

```php
use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Notifications\Messages\MailMessage;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // ...

    VerifyEmail::toMailUsing(function (object $notifiable, string $url) {
        return (new MailMessage)
            ->subject('Verify Email Address')
            ->line('Click the button below to verify your email address.')
            ->action('Verify Email Address', $url);
    });
}
```

> [!NOTE]
> 要了解更多关于邮件通知的信息，请查阅[邮件通知文档](/docs/{{version}}/notifications#mail-notifications)。

<a name="events"></a>
## 事件

使用 [Laravel 应用程序入门套件](/docs/{{version}}/starter-kits)时，Laravel 会在电子邮件验证过程中分发 `Illuminate\Auth\Events\Verified` [事件](/docs/{{version}}/events)。如果您是为应用程序手动处理电子邮件验证，您可能希望在验证完成后手动分发这些事件。
