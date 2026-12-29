# CSRF 保护

- [简介](#csrf-introduction)
- [防止 CSRF 请求](#preventing-csrf-requests)
    - [来源验证](#origin-verification)
    - [排除 URI](#csrf-excluding-uris)
- [X-CSRF-Token](#csrf-x-csrf-token)
- [X-XSRF-Token](#csrf-x-xsrf-token)

<a name="csrf-introduction"></a>
## 简介

跨站请求伪造是一种恶意利用方式，攻击者借此以已认证用户的身份执行未经授权的命令。幸运的是，Laravel 使保护你的应用程序免受[跨站请求伪造](https://en.wikipedia.org/wiki/Cross-site_request_forgery)（CSRF）攻击变得非常简单。

<a name="csrf-explanation"></a>
#### 漏洞说明

如果你不熟悉跨站请求伪造，我们来讨论一个该漏洞如何被利用的例子。假设你的应用程序有一个 `/user/email` 路由，它接受 `POST` 请求以更改已认证用户的电子邮件地址。该路由很可能期望一个 `email` 输入字段包含用户希望开始使用的电子邮件地址。

在没有 CSRF 保护的情况下，恶意网站可以创建一个指向你的应用程序 `/user/email` 路由的 HTML 表单，并提交恶意用户自己的电子邮件地址：

```blade
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

如果恶意网站在页面加载时自动提交表单，恶意用户只需诱使你的应用程序中毫无防备的用户访问其网站，该用户的电子邮件地址就会在你的应用程序中被更改。

为了防止此漏洞，我们需要检查每个传入的 `POST`、`PUT`、`PATCH`、`DELETE` 或 `QUERY` 请求，查找恶意应用程序无法访问的会话秘密值。

<a name="preventing-csrf-requests"></a>
## 防止 CSRF 请求

`Illuminate\Foundation\Http\Middleware\PreventRequestForgery` [中间件](/docs/{{version}}/middleware) 默认包含在 `web` 中间件组中，它使用两层方法来保护你的应用程序免受跨站请求伪造。

首先，中间件检查浏览器的 `Sec-Fetch-Site` 标头。现代浏览器会在每次请求时自动设置此标头，指示该请求是源自同一来源、同一站点还是跨站来源。如果标头指示请求来自同一来源，则该请求会立即被允许，无需任何令牌验证。

如果来源验证未通过——例如，因为请求来自不发送 `Sec-Fetch-Site` 标头的旧版浏览器，或者因为连接不安全——中间件会回退到传统的 CSRF 令牌验证。

Laravel 会为应用程序管理的每个活动[用户会话](/docs/{{version}}/session)自动生成一个 CSRF“令牌”。此令牌用于验证已认证的用户确实是向应用程序发出请求的人。由于此令牌存储在用户的会话中，并且每次会话重新生成时都会发生变化，因此恶意应用程序无法访问它。

当前会话的 CSRF 令牌可以通过请求的会话访问，也可以通过 `csrf_token` 辅助函数访问：

```php
use Illuminate\Http\Request;

Route::get('/token', function (Request $request) {
    $token = $request->session()->token();

    $token = csrf_token();

    // ...
});
```

每当你在应用程序中定义“POST”、“PUT”、“PATCH”或“DELETE”HTML 表单时，都应在表单中包含一个隐藏的 CSRF `_token` 字段，以便 CSRF 保护中间件可以验证该请求。为方便起见，你可以使用 `@csrf` Blade 指令来生成隐藏的令牌输入字段：

```blade
<form method="POST" action="/profile">
    @csrf

    <!-- Equivalent to... -->
    <input type="hidden" name="_token" value="{{ csrf_token() }}" />
</form>
```

<a name="csrf-tokens-and-spas"></a>
#### CSRF 令牌与 SPA

如果你正在构建一个将 Laravel 用作 API 后端的 SPA，你应查阅 [Laravel Sanctum 文档](/docs/{{version}}/sanctum)，了解有关使用 API 进行认证以及防范 CSRF 漏洞的信息。

<a name="origin-verification"></a>
### 来源验证

如前所述，Laravel 的请求伪造中间件首先检查 `Sec-Fetch-Site` 标头，以确定请求是否来自同一来源。默认情况下，如果此检查未通过，中间件会回退到 CSRF 令牌验证。

不过，如果你希望仅依赖来源验证并完全禁用 CSRF 令牌回退，你可以使用应用程序的 `bootstrap/app.php` 文件中的 `preventRequestForgery` 方法来实现：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(originOnly: true);
})
```

使用仅来源模式时，未通过来源验证的请求将收到 `403` HTTP 响应，而不是通常与 CSRF 令牌不匹配关联的 `419` 响应。

> [!WARNING]
> `Sec-Fetch-Site` 标头仅在安全（HTTPS）连接下由浏览器发送。如果你的应用程序未通过 HTTPS 提供服务，来源验证将不可用，中间件会回退到 CSRF 令牌验证。

如果你的应用程序需要接受来自子域名的请求（例如，`dashboard.example.com` 接受来自 `example.com` 的请求），除了同一来源请求之外，你还可以允许同一站点请求：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(allowSameSite: true);
})
```

<a name="csrf-excluding-uris"></a>
### 从 CSRF 保护中排除 URI

有时你可能希望将一组 URI 排除在 CSRF 保护之外。例如，如果你正在使用 [Stripe](https://stripe.com) 处理付款并使用其 webhook 系统，你需要将 Stripe webhook 处理器路由排除在 CSRF 保护之外，因为 Stripe 不会知道要向你的路由发送什么 CSRF 令牌。

通常，你应该将此类路由放在 Laravel 应用于 `routes/web.php` 文件中所有路由的 `web` 中间件组之外。不过，你也可以通过将特定路由的 URI 提供给应用程序的 `bootstrap/app.php` 文件中的 `preventRequestForgery` 方法来排除特定路由：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
        'http://example.com/foo/bar',
        'http://example.com/foo/*',
    ]);
})
```

> [!NOTE]
> 为方便起见，[运行测试](/docs/{{version}}/testing)时，CSRF 中间件会对所有路由自动禁用。

<a name="csrf-x-csrf-token"></a>
## X-CSRF-TOKEN

除了将 CSRF 令牌作为 POST 参数进行检查之外，`PreventRequestForgery` 中间件还会检查 `X-CSRF-TOKEN` 请求标头。例如，你可以将令牌存储在 HTML `meta` 标签中：

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

然后，你可以让类似 jQuery 的库自动将令牌添加到所有请求标头。这为使用遗留 JavaScript 技术的基于 AJAX 的应用程序提供了简单、便捷的 CSRF 保护：

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

<a name="csrf-x-xsrf-token"></a>
## X-XSRF-TOKEN

Laravel 将当前 CSRF 令牌存储在一个加密的 `XSRF-TOKEN` cookie 中，该 cookie 包含在框架生成的每个响应中。你可以使用该 cookie 的值来设置 `X-XSRF-TOKEN` 请求标头。

发送此 cookie 主要是为了给开发者带来便利，因为某些 JavaScript 框架和库（如 Angular 和 Axios）会自动将其值放入同一来源请求的 `X-XSRF-TOKEN` 标头中。
