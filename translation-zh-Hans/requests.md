# HTTP 请求

- [简介](#introduction)
- [与请求交互](#interacting-with-the-request)
    - [访问请求](#accessing-the-request)
    - [请求路径、主机和方法](#request-path-and-method)
    - [请求标头](#request-headers)
    - [请求 IP 地址](#request-ip-address)
    - [内容协商](#content-negotiation)
    - [PSR-7 请求](#psr7-requests)
- [输入](#input)
    - [获取输入](#retrieving-input)
    - [输入存在性](#input-presence)
    - [合并额外输入](#merging-additional-input)
    - [旧输入](#old-input)
    - [Cookie](#cookies)
    - [输入修剪与规范化](#input-trimming-and-normalization)
- [文件](#files)
    - [获取上传的文件](#retrieving-uploaded-files)
    - [存储上传的文件](#storing-uploaded-files)
- [配置可信代理](#configuring-trusted-proxies)
- [配置可信主机](#configuring-trusted-hosts)

<a name="introduction"></a>
## 简介

Laravel 的 `Illuminate\Http\Request` 类提供了一种面向对象的方式来与应用程序正在处理的当前 HTTP 请求进行交互，并获取随请求提交的输入、Cookie 和文件。

<a name="interacting-with-the-request"></a>
## 与请求交互

<a name="accessing-the-request"></a>
### 访问请求

要通过依赖注入获取当前 HTTP 请求的实例，你应该在路由闭包或控制器方法上类型提示 `Illuminate\Http\Request` 类。传入的请求实例将由 Laravel [服务容器](/docs/{{version}}/container)自动注入：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Store a new user.
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->input('name');

        // Store the user...

        return redirect('/users');
    }
}
```

如前所述，你也可以在路由闭包上类型提示 `Illuminate\Http\Request` 类。当闭包执行时，服务容器会自动将传入的请求注入到闭包中：

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

<a name="dependency-injection-route-parameters"></a>
#### 依赖注入与路由参数

如果你的控制器方法还期望从路由参数获取输入，你应该将路由参数列在其他依赖项之后。例如，如果你的路由定义如下：

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

你仍然可以通过如下方式定义控制器方法来类型提示 `Illuminate\Http\Request` 并访问 `id` 路由参数：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Update the specified user.
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```

<a name="request-path-and-method"></a>
### 请求路径、主机和方法

`Illuminate\Http\Request` 实例提供了多种方法来检查传入的 HTTP 请求，并且扩展了 `Symfony\Component\HttpFoundation\Request` 类。我们将在下面讨论几个最重要的方法。

<a name="retrieving-the-request-path"></a>
#### 获取请求路径

`path` 方法返回请求的路径信息。因此，如果传入请求的目标是 `http://example.com/foo/bar`，`path` 方法将返回 `foo/bar`：

```php
$uri = $request->path();
```

<a name="inspecting-the-request-path"></a>
#### 检查请求路径 / 路由

`is` 方法允许你验证传入的请求路径是否匹配给定的模式。使用此方法时，你可以使用 `*` 字符作为通配符：

```php
if ($request->is('admin/*')) {
    // ...
}
```

使用 `routeIs` 方法，你可以确定传入请求是否匹配了[命名路由](/docs/{{version}}/routing#named-routes)：

```php
if ($request->routeIs('admin.*')) {
    // ...
}
```

<a name="retrieving-the-request-url"></a>
#### 获取请求 URL

要获取传入请求的完整 URL，你可以使用 `url` 或 `fullUrl` 方法。`url` 方法将返回不带查询字符串的 URL，而 `fullUrl` 方法则包含查询字符串：

```php
$url = $request->url();

$urlWithQueryString = $request->fullUrl();
```

如果你想将查询字符串数据追加到当前 URL，可以调用 `fullUrlWithQuery` 方法。此方法将给定的查询字符串变量数组与当前查询字符串合并：

```php
$request->fullUrlWithQuery(['type' => 'phone']);
```

如果你想获取不包含给定查询字符串参数的当前 URL，可以使用 `fullUrlWithoutQuery` 方法：

```php
$request->fullUrlWithoutQuery(['type']);
```

<a name="retrieving-the-request-host"></a>
#### 获取请求主机

你可以通过 `host`、`httpHost` 和 `schemeAndHttpHost` 方法获取传入请求的“主机”：

```php
// http://localhost:8000
$request->host(); // localhost
$request->httpHost(); // localhost:8000
$request->schemeAndHttpHost(); // http://localhost:8000
```

<a name="retrieving-the-request-method"></a>
#### 获取请求方法

`method` 方法将返回请求的 HTTP 动词。你可以使用 `isMethod` 方法验证 HTTP 动词是否匹配给定字符串：

```php
$method = $request->method();

if ($request->isMethod('post')) {
    // ...
}
```

<a name="request-headers"></a>
### 请求标头

你可以使用 `header` 方法从 `Illuminate\Http\Request` 实例获取请求标头。如果请求中不存在该标头，将返回 `null`。不过，`header` 方法接受一个可选的第二参数，当请求中不存在该标头时将返回该参数：

```php
$value = $request->header('X-Header-Name');

$value = $request->header('X-Header-Name', 'default');
```

`hasHeader` 方法可用于确定请求是否包含给定标头：

```php
if ($request->hasHeader('X-Header-Name')) {
    // ...
}
```

为方便起见，`bearerToken` 方法可用于从 `Authorization` 标头中获取 Bearer 令牌。如果不存在令牌，将返回 `null`：

```php
$token = $request->bearerToken();
```

<a name="request-ip-address"></a>
### 请求 IP 地址

`ip` 方法可用于获取向你的应用程序发出请求的客户端的 IP 地址：

```php
$ipAddress = $request->ip();
```

如果你想获取 IP 地址数组（包括由代理转发的所有客户端 IP 地址），可以使用 `ips` 方法。“原始”客户端 IP 地址将位于数组末尾：

```php
$ipAddresses = $request->ips();
```

一般而言，IP 地址应被视为不可信的、由用户控制的输入，仅供参考。

<a name="content-negotiation"></a>
### 内容协商

Laravel 提供了几个方法，通过 `Accept` 标头检查传入请求所请求的内容类型。首先，`getAcceptableContentTypes` 方法将返回一个数组，其中包含请求接受的所有内容类型：

```php
$contentTypes = $request->getAcceptableContentTypes();
```

`accepts` 方法接受一个内容类型数组，如果请求接受其中任何内容类型，则返回 `true`。否则，将返回 `false`：

```php
if ($request->accepts(['text/html', 'application/json'])) {
    // ...
}
```

你可以使用 `prefers` 方法来确定请求最偏好给定内容类型数组中的哪一种内容类型。如果请求不接受提供的任何内容类型，将返回 `null`：

```php
$preferred = $request->prefers(['text/html', 'application/json']);
```

由于许多应用程序只提供 HTML 或 JSON，你可以使用 `expectsJson` 方法快速确定传入请求是否期望 JSON 响应：

```php
if ($request->expectsJson()) {
    // ...
}
```

如果你需要确定请求是特别偏好 Markdown，还是在其他内容类型中接受 Markdown（例如在为 AI 智能体或其他使用 Markdown 响应的客户端提供服务时），你可以使用 `wantsMarkdown` 和 `acceptsMarkdown` 方法：

```php
if ($request->wantsMarkdown()) {
    // The client's most preferred content type is text/markdown...
}

if ($request->acceptsMarkdown()) {
    // The client accepts Markdown responses...
}
```

<a name="psr7-requests"></a>
### PSR-7 请求

[PSR-7 标准](https://www.php-fig.org/psr/psr-7/) 规定了 HTTP 消息（包括请求和响应）的接口。如果你想获取 PSR-7 请求的实例而不是 Laravel 请求，你首先需要安装几个库。Laravel 使用 *Symfony HTTP Message Bridge* 组件将典型的 Laravel 请求和响应转换为与 PSR-7 兼容的实现：

```shell
composer require symfony/psr-http-message-bridge
composer require nyholm/psr7
```

安装这些库后，你可以通过在路由闭包或控制器方法上类型提示请求接口来获取 PSR-7 请求：

```php
use Psr\Http\Message\ServerRequestInterface;

Route::get('/', function (ServerRequestInterface $request) {
    // ...
});
```

> [!NOTE]
> 如果你从路由或控制器返回 PSR-7 响应实例，它将被自动转换回 Laravel 响应实例并由框架显示。

<a name="input"></a>
## 输入

<a name="retrieving-input"></a>
### 获取输入

<a name="retrieving-all-input-data"></a>
#### 获取所有输入数据

你可以使用 `all` 方法将传入请求的所有输入数据作为 `array` 获取。无论传入请求来自 HTML 表单还是 XHR 请求，都可以使用此方法：

```php
$input = $request->all();
```

使用 `collect` 方法，你可以将传入请求的所有输入数据作为[集合](/docs/{{version}}/collections)获取：

```php
$input = $request->collect();
```

`collect` 方法还允许你将传入请求输入的子集作为集合获取：

```php
$request->collect('users')->each(function (string $user) {
    // ...
});
```

<a name="retrieving-an-input-value"></a>
#### 获取单个输入值

使用几个简单的方法，你可以从 `Illuminate\Http\Request` 实例访问所有用户输入，而无需担心请求使用了哪种 HTTP 动词。无论 HTTP 动词是什么，都可以使用 `input` 方法获取用户输入：

```php
$name = $request->input('name');
```

你可以将默认值作为第二个参数传递给 `input` 方法。如果请求中不存在所请求的输入值，将返回该值：

```php
$name = $request->input('name', 'Sally');
```

当处理包含数组输入的表单时，使用“点”记法访问数组：

```php
$name = $request->input('products.0.name');

$names = $request->input('products.*.name');
```

你可以不带任何参数调用 `input` 方法，以获取所有输入值作为关联数组：

```php
$input = $request->input();
```

<a name="retrieving-input-from-the-query-string"></a>
#### 从查询字符串获取输入

虽然 `input` 方法从整个请求载荷（包括查询字符串）中获取值，但 `query` 方法仅从查询字符串中获取值：

```php
$name = $request->query('name');
```

如果请求中不存在所请求的查询字符串数据，将返回该方法的第二个参数：

```php
$name = $request->query('name', 'Helen');
```

你可以不带任何参数调用 `query` 方法，以关联数组形式获取所有查询字符串值：

```php
$query = $request->query();
```

<a name="retrieving-json-input-values"></a>
#### 获取 JSON 输入值

当向你的应用程序发送 JSON 请求时，只要请求的 `Content-Type` 标头正确设置为 `application/json`，你就可以通过 `input` 方法访问 JSON 数据。你甚至可以使用“点”语法获取嵌套在 JSON 数组 / 对象中的值：

```php
$name = $request->input('user.name');
```

<a name="retrieving-stringable-input-values"></a>
#### 获取 Stringable 输入值

与其将请求的输入数据作为原语 `string` 获取，你可以使用 `string` 方法将请求数据作为 [Illuminate\Support\Stringable](/docs/{{version}}/strings) 实例获取：

```php
$name = $request->string('name')->trim();
```

<a name="retrieving-integer-input-values"></a>
#### 获取整数输入值

要获取整数形式的输入值，你可以使用 `integer` 方法。此方法将尝试将输入值转换为整数。如果输入不存在，将返回你指定的默认值。这对于分页或其他数值输入特别有用：

```php
$perPage = $request->integer('per_page');
```

<a name="retrieving-boolean-input-values"></a>
#### 获取布尔输入值

当处理复选框等 HTML 元素时，你的应用程序可能会收到实际上是字符串的“真值”。例如，"true" 或 "on"。为方便起见，你可以使用 `boolean` 方法将这些值作为布尔值获取。`boolean` 方法对 1、"1"、true、"true"、"on" 和 "yes" 返回 `true`。所有其他值将返回 `false`：

```php
$archived = $request->boolean('archived');
```

<a name="retrieving-input-values-strictly"></a>
#### 严格获取输入值

`string`、`integer`、`float` 和 `boolean` 方法会对其接收到的任何输入进行类型转换。例如，`?count=abc` 会被 `integer` 方法转换为 `0`，而 `?name[]=taylor` 会导致 `string` 方法触发 "Array to string conversion" 错误。如果你希望在输入不具有预期类型时收到默认值，可以将 `strict: true` 传递给这些方法：

```php
$count = $request->integer('count', 5, strict: true);

$price = $request->float('price', strict: true);

$name = $request->string('name', 'Guest', strict: true);

$archived = $request->boolean('archived', strict: true);
```

启用严格模式时，`integer` 和 `float` 方法除非输入是有效的整数或数字，否则返回默认值；`string` 方法除非输入是字符串或数字，否则返回默认值；`boolean` 方法除非输入是 `1`、`true`、`on`、`yes`、`0`、`false`、`off` 或 `no` 之一，否则返回默认值。

<a name="retrieving-array-input-values"></a>
#### 获取数组输入值

包含数组的输入值可以使用 `array` 方法获取。此方法始终将输入值转换为数组。如果请求不包含给定名称的输入值，将返回空数组：

```php
$versions = $request->array('versions');
```

<a name="retrieving-date-input-values"></a>
#### 获取日期输入值

为方便起见，包含日期 / 时间的输入值可以使用 `date` 方法作为 Carbon 实例获取。如果请求不包含给定名称的输入值，将返回 `null`：

```php
$birthday = $request->date('birthday');
```

`date` 方法接受的第二和第三个参数分别可用于指定日期的格式和时区：

```php
$elapsed = $request->date('elapsed', '!H:i', 'Europe/Madrid');
```

如果输入值存在但格式无效，将抛出 `InvalidArgumentException`；因此，建议在调用 `date` 方法之前验证输入。

<a name="retrieving-interval-input-values"></a>
#### 获取间隔输入值

包含持续时间的输入值可以使用 `interval` 方法作为 `CarbonInterval` 实例获取。如果请求不包含给定名称的输入值，将返回 `null`：

```php
$duration = $request->interval('duration');
```

如果输入值是数字，你可以提供单位作为第二个参数。单位可以是诸如 `second`、`minute` 或 `day` 的字符串，也可以是 `Carbon\Unit` 枚举实例：

```php
use Carbon\Unit;

$timeout = $request->interval('timeout', 'second');

$delay = $request->interval('delay', Unit::Minute);
```

如果输入值存在但格式无效，将抛出 `InvalidArgumentException`；因此，建议在调用 `interval` 方法之前验证输入。

<a name="retrieving-uuid-input-values"></a>
#### 获取 UUID 和 ULID 输入值

包含 UUID 或 ULID 的输入值可以使用 `uuid` 和 `ulid` 方法获取，它们分别返回 `Ramsey\Uuid\UuidInterface` 和 `Symfony\Component\Uid\Ulid` 实例。如果请求不包含给定名称的输入值，将返回 `null`：

```php
$orderId = $request->uuid('order_id');

$eventId = $request->ulid('event_id');
```

如果输入值存在但不是有效的 UUID 或 ULID，将抛出 `InvalidArgumentException`；因此，建议在调用这些方法之前验证输入。

<a name="retrieving-enum-input-values"></a>
#### 获取枚举输入值

对应于 [PHP 枚举](https://www.php.net/manual/en/language.types.enumerations.php)的输入值也可以从请求中获取。如果请求不包含给定名称的输入值，或者枚举没有与输入值匹配的后备值，将返回 `null`。`enum` 方法接受输入值的名称和枚举类作为其第一和第二个参数：

```php
use App\Enums\Status;

$status = $request->enum('status', Status::class);
```

你还可以提供默认值，当值缺失或无效时将返回该默认值：

```php
$status = $request->enum('status', Status::class, Status::Pending);
```

如果输入值是一个由对应 PHP 枚举的值组成的数组，你可以使用 `enums` 方法将该值数组作为枚举实例获取：

```php
use App\Enums\Product;

$products = $request->enums('products', Product::class);
```

<a name="retrieving-model-input-values"></a>
#### 获取模型输入值

在使用[表单请求](/docs/{{version}}/validation#form-request-validation)时，你可以使用请求输入中存在的标识符获取 Eloquent 模型。如果输入为空或不存在匹配的记录，`model` 方法返回 `null`，而 `modelOrFail` 方法抛出 `Illuminate\Database\Eloquent\ModelNotFoundException`。如果输入值是标识符数组，你可以使用 `models` 方法获取匹配记录的 Eloquent 集合：

```php
use App\Models\User;

$user = $request->model('user_id', User::class);

$user = $request->modelOrFail('user_id', User::class);

$users = $request->models('user_ids', User::class);
```

如果省略模型类，Laravel 将通过移除 `_id` 或 `_ids` 后缀并将剩余名称转换为单数“驼峰”形式来根据输入键猜测模型。模型从你的应用程序的 `Models` 命名空间解析，如果不存在这样的模型，则回退到应用程序的根命名空间：

```php
$user = $request->model('user_id'); // App\Models\User

$users = $request->models('user_ids'); // Collection<App\Models\User>
```

你还可以传递一个闭包来约束用于获取模型的查询。闭包接收一个 Eloquent 查询构造器实例，其条件会先组合在一起，然后再应用来自请求输入的标识符。闭包可以作为第二个参数提供，也可以在显式模型类之后作为第三个参数提供：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Builder;

$user = $request->model('user_id', function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});

$author = $request->modelOrFail('author_id', User::class, function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});
```

<a name="retrieving-input-via-dynamic-properties"></a>
#### 通过动态属性获取输入

你还可以使用 `Illuminate\Http\Request` 实例上的动态属性访问用户输入。例如，如果你的应用程序的某个表单包含 `name` 字段，你可以这样访问该字段的值：

```php
$name = $request->name;
```

使用动态属性时，Laravel 会首先在请求载荷中查找参数的值。如果不存在，Laravel 将在匹配路由的参数中搜索该字段。

<a name="retrieving-a-portion-of-the-input-data"></a>
#### 获取部分输入数据

如果你需要获取输入数据的子集，可以使用 `only` 和 `except` 方法。这两个方法都接受单个 `array` 或动态参数列表：

```php
$input = $request->only(['username', 'password']);

$input = $request->only('username', 'password');

$input = $request->except(['credit_card']);

$input = $request->except('credit_card');
```

> [!WARNING]
> `only` 方法返回你请求的所有键 / 值对；然而，它不会返回请求中不存在的键 / 值对。

<a name="input-presence"></a>
### 输入存在性

你可以使用 `has` 方法确定请求中是否存在某个值。如果请求中存在该值，`has` 方法返回 `true`：

```php
if ($request->has('name')) {
    // ...
}
```

当给定一个数组时，`has` 方法将确定所有指定值是否都存在：

```php
if ($request->has(['name', 'email'])) {
    // ...
}
```

如果任何指定值存在，`hasAny` 方法返回 `true`：

```php
if ($request->hasAny(['name', 'email'])) {
    // ...
}
```

如果请求中存在某个值，`whenHas` 方法将执行给定的闭包：

```php
$request->whenHas('name', function (string $input) {
    // ...
});
```

可以向 `whenHas` 方法传递第二个闭包，如果请求中不存在指定值，将执行该闭包：

```php
$request->whenHas('name', function (string $input) {
    // The "name" value is present...
}, function () {
    // The "name" value is not present...
});
```

如果你想确定请求中是否存在某个值且该值不是空字符串，可以使用 `filled` 方法：

```php
if ($request->filled('name')) {
    // ...
}
```

如果你想确定请求中是否缺少某个值或该值为空字符串，可以使用 `isNotFilled` 方法：

```php
if ($request->isNotFilled('name')) {
    // ...
}
```

当给定一个数组时，`isNotFilled` 方法将确定所有指定值是否都缺失或为空：

```php
if ($request->isNotFilled(['name', 'email'])) {
    // ...
}
```

如果任何指定值不是空字符串，`anyFilled` 方法返回 `true`：

```php
if ($request->anyFilled(['name', 'email'])) {
    // ...
}
```

如果请求中存在某个值且该值不是空字符串，`whenFilled` 方法将执行给定的闭包：

```php
$request->whenFilled('name', function (string $input) {
    // ...
});
```

可以向 `whenFilled` 方法传递第二个闭包，如果指定值不是“已填充”，将执行该闭包：

```php
$request->whenFilled('name', function (string $input) {
    // The "name" value is filled...
}, function () {
    // The "name" value is not filled...
});
```

要确定给定键是否在请求中缺失，可以使用 `missing` 和 `whenMissing` 方法：

```php
if ($request->missing('name')) {
    // ...
}

$request->whenMissing('name', function () {
    // The "name" value is missing...
}, function () {
    // The "name" value is present...
});
```

<a name="merging-additional-input"></a>
### 合并额外输入

有时你可能需要手动将额外的输入合并到请求的现有输入数据中。为此，你可以使用 `merge` 方法。如果请求中已存在给定的输入键，则会被传入 `merge` 方法的数据覆盖：

```php
$request->merge(['votes' => 0]);
```

`mergeIfMissing` 方法可用于在请求的输入数据中尚不存在对应键时将输入合并到请求中：

```php
$request->mergeIfMissing(['votes' => 0]);
```

<a name="old-input"></a>
### 旧输入

Laravel 允许你将上一次请求的输入保留到下一次请求中。此功能对于在检测到验证错误后重新填充表单特别有用。不过，如果你使用的是 Laravel 自带的[验证功能](/docs/{{version}}/validation)，你可能不需要直接手动使用这些会话输入闪存方法，因为 Laravel 的一些内置验证设施会自动调用它们。

<a name="flashing-input-to-the-session"></a>
#### 将输入闪存到会话

`Illuminate\Http\Request` 类上的 `flash` 方法会将当前输入闪存到[会话](/docs/{{version}}/session)，以便在用户下一次请求应用程序时可用：

```php
$request->flash();
```

你还可以使用 `flashOnly` 和 `flashExcept` 方法将请求数据的子集闪存到会话。这些方法有助于避免将密码等敏感信息存入会话：

```php
$request->flashOnly(['username', 'email']);

$request->flashExcept('password');
```

<a name="flashing-input-then-redirecting"></a>
#### 闪存输入后重定向

由于你经常希望在将输入闪存到会话后重定向到上一页，可以使用 `withInput` 方法轻松地在重定向时链式闪存输入：

```php
return redirect('/form')->withInput();

return redirect()->route('user.create')->withInput();

return redirect('/form')->withInput(
    $request->except('password')
);
```

<a name="retrieving-old-input"></a>
#### 获取旧输入

要从上一次请求获取闪存的输入，请在 `Illuminate\Http\Request` 实例上调用 `old` 方法。`old` 方法将从[会话](/docs/{{version}}/session)中取出之前闪存的输入数据：

```php
$username = $request->old('username');
```

Laravel 还提供了一个全局的 `old` 辅助函数。如果你在 [Blade 模板](/docs/{{version}}/blade)中显示旧输入，使用 `old` 辅助函数重新填充表单会更方便。如果给定字段没有旧输入，将返回 `null`：

```blade
<input type="text" name="username" value="{{ old('username') }}">
```

<a name="cookies"></a>
### Cookie

<a name="retrieving-cookies-from-requests"></a>
#### 从请求获取 Cookie

Laravel 框架创建的所有 Cookie 都使用认证码加密并签名，这意味着如果它们被客户端更改，将被视为无效。要从请求获取 Cookie 值，请在 `Illuminate\Http\Request` 实例上使用 `cookie` 方法：

```php
$value = $request->cookie('name');
```

<a name="input-trimming-and-normalization"></a>
## 输入修剪与规范化

默认情况下，Laravel 会在应用程序的全局中间件栈中包含 `Illuminate\Foundation\Http\Middleware\TrimStrings` 和 `Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull` 中间件。这些中间件会自动修剪请求中所有传入的字符串字段，并将任何空字符串字段转换为 `null`。这使你不必在路由和控制器中担心这些规范化问题。

#### 禁用输入规范化

如果你想对所有请求禁用此行为，可以通过在应用程序的 `bootstrap/app.php` 文件中调用 `$middleware->remove` 方法从应用程序的中间件栈中移除这两个中间件：

```php
use Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull;
use Illuminate\Foundation\Http\Middleware\TrimStrings;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->remove([
        ConvertEmptyStringsToNull::class,
        TrimStrings::class,
    ]);
})
```

如果你想对应用程序的部分请求禁用字符串修剪和空字符串转换，可以在应用程序的 `bootstrap/app.php` 文件中使用 `trimStrings` 和 `convertEmptyStringsToNull` 中间件方法。两个方法都接受一个闭包数组，闭包应返回 `true` 或 `false` 以指示是否应跳过输入规范化：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->convertEmptyStringsToNull(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);

    $middleware->trimStrings(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);
})
```

<a name="files"></a>
## 文件

<a name="retrieving-uploaded-files"></a>
### 获取上传的文件

你可以使用 `file` 方法或使用动态属性从 `Illuminate\Http\Request` 实例获取上传的文件。`file` 方法返回 `Illuminate\Http\UploadedFile` 类的实例，该类扩展了 PHP 的 `SplFileInfo` 类，并提供多种与文件交互的方法：

```php
$file = $request->file('photo');

$file = $request->photo;
```

你可以使用 `hasFile` 方法确定请求中是否存在文件：

```php
if ($request->hasFile('photo')) {
    // ...
}
```

如果上传的文件是你需要在存储前处理的图像，你可以使用 `image` 方法获取 `Illuminate\Image\Image` 实例，如果文件不存在则获取 `null`：

```php
$image = $request->image('photo');
```

有关处理图像的更多信息，请查阅完整的[图像处理文档](/docs/{{version}}/images)。

<a name="validating-successful-uploads"></a>
#### 验证上传成功

除了检查文件是否存在之外，你还可以通过 `isValid` 方法验证文件上传过程中没有出现问题：

```php
if ($request->file('photo')->isValid()) {
    // ...
}
```

<a name="file-paths-extensions"></a>
#### 文件路径和扩展名

`UploadedFile` 类还包含用于访问文件的完全限定路径及其扩展名的方法。`extension` 方法将尝试根据文件内容猜测文件的扩展名。此扩展名可能与客户端提供的扩展名不同：

```php
$path = $request->photo->path();

$extension = $request->photo->extension();
```

<a name="other-file-methods"></a>
#### 其他文件方法

`UploadedFile` 实例上还有许多其他可用方法。请查看[该类的 API 文档](https://github.com/symfony/symfony/blob/6.0/src/Symfony/Component/HttpFoundation/File/UploadedFile.php)以了解有关这些方法的更多信息。

<a name="storing-uploaded-files"></a>
### 存储上传的文件

要存储上传的文件，你通常会使用已配置的[文件系统](/docs/{{version}}/filesystem)之一。`UploadedFile` 类有一个 `store` 方法，可将上传的文件移动到你的某个磁盘，该磁盘可以是本地文件系统上的位置，也可以是 Amazon S3 等云存储位置。

`store` 方法接受相对于文件系统所配置根目录的存储路径。此路径不应包含文件名，因为会自动生成唯一 ID 作为文件名。

`store` 方法还接受一个可选的第二参数，用于指定应存储文件的磁盘名称。该方法将返回文件相对于磁盘根目录的路径：

```php
$path = $request->photo->store('images');

$path = $request->photo->store('images', 's3');
```

如果你不希望自动生成文件名，可以使用 `storeAs` 方法，它接受路径、文件名和磁盘名称作为参数：

```php
$path = $request->photo->storeAs('images', 'filename.jpg');

$path = $request->photo->storeAs('images', 'filename.jpg', 's3');
```

> [!NOTE]
> 有关 Laravel 中文件存储的更多信息，请查阅完整的[文件存储文档](/docs/{{version}}/filesystem)。

<a name="configuring-trusted-proxies"></a>
## 配置可信代理

当你的应用程序运行在终止 TLS / SSL 证书的负载均衡器后面时，你可能会注意到应用程序在使用 `url` 辅助函数时有时不会生成 HTTPS 链接。通常这是因为你的应用程序正从负载均衡器的 80 端口接收转发的流量，但不知道应该生成安全链接。

要解决此问题，你可以启用 Laravel 应用程序中包含的 `Illuminate\Http\Middleware\TrustProxies` 中间件，它允许你快速自定义应用程序应信任的负载均衡器或代理。应使用应用程序的 `bootstrap/app.php` 文件中的 `trustProxies` 中间件方法指定可信代理：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: [
        '192.168.1.1',
        '10.0.0.0/8',
    ]);
})
```

除了配置可信代理之外，你还可以配置应信任的代理标头：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(headers: Request::HEADER_X_FORWARDED_FOR |
        Request::HEADER_X_FORWARDED_HOST |
        Request::HEADER_X_FORWARDED_PORT |
        Request::HEADER_X_FORWARDED_PROTO |
        Request::HEADER_X_FORWARDED_AWS_ELB
    );
})
```

> [!NOTE]
> 如果你使用 AWS Elastic Load Balancing，`headers` 值应为 `Request::HEADER_X_FORWARDED_AWS_ELB`。如果你的负载均衡器使用来自 [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-4) 的标准 `Forwarded` 标头，则 `headers` 值应为 `Request::HEADER_FORWARDED`。有关 `headers` 值中可使用的常量的更多信息，请查阅 Symfony 关于[信任代理](https://symfony.com/doc/current/deployment/proxies.html)的文档。

<a name="trusting-all-proxies"></a>
#### 信任所有代理

如果你使用 Amazon AWS 或其他“云”负载均衡器提供商，你可能不知道实际负载均衡器的 IP 地址。在这种情况下，你可以使用 `*` 信任所有代理：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

<a name="configuring-trusted-hosts"></a>
## 配置可信主机

默认情况下，Laravel 会响应它收到的所有请求，无论 HTTP 请求的 `Host` 标头内容如何。此外，在 Web 请求期间生成应用程序的绝对 URL 时，将使用 `Host` 标头的值。

通常，你应该配置 Web 服务器（如 Nginx 或 Apache），使其仅向你的应用程序发送与给定主机名匹配的请求。然而，如果你无法直接自定义 Web 服务器，并且需要指示 Laravel 仅响应某些主机名，你可以为应用程序启用 `Illuminate\Http\Middleware\TrustHosts` 中间件。

要启用 `TrustHosts` 中间件，你应在应用程序的 `bootstrap/app.php` 文件中调用 `trustHosts` 中间件方法。使用此方法的 `at` 参数，你可以指定应用程序应响应的主机名。主机名字符串被视为正则表达式。带有其他 `Host` 标头的传入请求将被拒绝：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$']);
})
```

默认情况下，来自应用程序 URL 的子域的请求也会被自动信任。如果你想禁用此行为，可以使用 `subdomains` 参数：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$'], subdomains: false);
})
```

如果你需要访问应用程序的配置文件或数据库以确定可信主机，可以向 `at` 参数提供一个闭包：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: fn () => config('app.trusted_hosts'));
})
```

如果你只需要信任应用程序自己的主机，可以省略 `at` 参数。然后 Laravel 将信任由应用程序的 `app.url` 配置值定义的主机，以及其所有子域：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: true);
})
```

如果你想仅信任由应用程序的 `app.url` 配置值定义的主机而不信任其任何子域，可以将 `false` 传递给 `subdomains` 参数：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: false);
})
```
