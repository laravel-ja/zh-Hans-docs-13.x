# 控制器

- [简介](#introduction)
- [编写控制器](#writing-controllers)
    - [基础控制器](#basic-controllers)
    - [单动作控制器](#single-action-controllers)
- [控制器中间件](#controller-middleware)
    - [中间件属性](#middleware-attributes)
    - [授权属性](#authorization-attributes)
- [资源控制器](#resource-controllers)
    - [部分资源路由](#restful-partial-resource-routes)
    - [嵌套资源](#restful-nested-resources)
    - [命名资源路由](#restful-naming-resource-routes)
    - [命名资源路由参数](#restful-naming-resource-route-parameters)
    - [限定资源路由的作用域](#restful-scoping-resource-routes)
    - [本地化资源 URI](#restful-localizing-resource-uris)
    - [补充资源控制器](#restful-supplementing-resource-controllers)
    - [单例资源控制器](#singleton-resource-controllers)
    - [中间件与资源控制器](#middleware-and-resource-controllers)
- [依赖注入与控制器](#dependency-injection-and-controllers)

<a name="introduction"></a>
## 简介

与其将所有的请求处理逻辑都定义为路由文件中的闭包，不如使用“控制器”类来组织这些行为。控制器可以将相关的请求处理逻辑分组到一个类中。例如，`UserController` 类可能会处理所有与用户相关的传入请求，包括显示、创建、更新和删除用户。默认情况下，控制器存储在 `app/Http/Controllers` 目录中。

<a name="writing-controllers"></a>
## 编写控制器

<a name="basic-controllers"></a>
### 基础控制器

要快速生成一个新的控制器，可以运行 `make:controller` Artisan 命令。默认情况下，应用程序的所有控制器都存储在 `app/Http/Controllers` 目录中：

```shell
php artisan make:controller UserController
```

让我们看一个基础控制器的示例。控制器可以有任意数量的公共方法，用于响应传入的 HTTP 请求：

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for a given user.
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

编写了控制器类和方法之后，可以像这样为控制器方法定义一个路由：

```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'show']);
```

当传入的请求与指定的路由 URI 匹配时，将调用 `App\Http\Controllers\UserController` 类上的 `show` 方法，并将路由参数传递给该方法。

> [!NOTE]
> 控制器**并非必须**继承基类。不过，有时继承一个包含应在所有控制器中共享的方法的基类控制器会比较方便。

<a name="single-action-controllers"></a>
### 单动作控制器

如果控制器动作特别复杂，你可能会发现将整个控制器类专门用于该单一动作会很方便。为此，可以在控制器中定义一个 `__invoke` 方法：

```php
<?php

namespace App\Http\Controllers;

class ProvisionServer extends Controller
{
    /**
     * Provision a new web server.
     */
    public function __invoke()
    {
        // ...
    }
}
```

在为单动作控制器注册路由时，不需要指定控制器方法。相反，只需将控制器名称传递给路由器：

```php
use App\Http\Controllers\ProvisionServer;

Route::post('/server', ProvisionServer::class);
```

可以使用 `make:controller` Artisan 命令的 `--invokable` 选项生成可调用控制器：

```shell
php artisan make:controller ProvisionServer --invokable
```

> [!NOTE]
> 控制器存根可以通过[发布存根](/docs/{{version}}/artisan#stub-customization)进行自定义。

<a name="controller-middleware"></a>
## 控制器中间件

[中间件](/docs/{{version}}/middleware)可以在路由文件中分配给控制器的路由：

```php
Route::get('/profile', [UserController::class, 'show'])->middleware('auth');
```

或者，你可能会发现在控制器类中指定中间件更方便。为此，控制器应实现 `HasMiddleware` 接口，该接口规定控制器应有一个静态的 `middleware` 方法。通过此方法，可以返回一个应该应用于控制器动作的中间件数组：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class UserController implements HasMiddleware
{
    /**
     * Get the middleware that should be assigned to the controller.
     */
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('log', only: ['index']),
            new Middleware('subscribed', except: ['store']),
        ];
    }

    // ...
}
```

你还可以将控制器中间件定义为闭包，这提供了一种无需编写整个中间件类即可定义内联中间件的便捷方式：

```php
use Closure;
use Illuminate\Http\Request;

/**
 * Get the middleware that should be assigned to the controller.
 */
public static function middleware(): array
{
    return [
        function (Request $request, Closure $next) {
            return $next($request);
        },
    ];
}
```

<a name="middleware-attributes"></a>
### 中间件属性

还可以使用 PHP 属性为控制器分配中间件：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
#[Middleware('log', only: ['index'])]
#[Middleware('subscribed', except: ['store'])]
class UserController
{
    // ...
}
```

你也可以将中间件属性放在单个控制器方法上。分配给方法的中间件将与类级别分配的中间件合并：

```php
<?php

namespace App\Http\Controllers;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class UserController
{
    #[Middleware('log')]
    #[Middleware('subscribed')]
    public function index()
    {
        // ...
    }

    #[Middleware(static function (Request $request, Closure $next) {
        // ...

        return $next($request);
    })]
    public function store()
    {
        // ...
    }
}
```

要从控制器或单个控制器方法中排除中间件，请使用 `WithoutMiddleware` 属性。可以使用 `only` 和 `except` 参数将类级别属性限制为特定的控制器方法：

```php
<?php

namespace App\Http\Controllers;

use App\Http\Middleware\EnsureTokenIsValid;
use Illuminate\Routing\Attributes\Controllers\WithoutMiddleware;

#[WithoutMiddleware('subscribed', except: ['index'])]
class UserController
{
    #[WithoutMiddleware(EnsureTokenIsValid::class)]
    public function index()
    {
        // ...
    }

    public function show()
    {
        // ...
    }
}
```

类级别的 `WithoutMiddleware` 属性会被子控制器继承。该属性只能移除路由中间件，不适用于[全局中间件](/docs/{{version}}/middleware#global-middleware)。

<a name="authorization-attributes"></a>
### 授权属性

如果通过策略授权控制器动作，可以使用 `Authorize` 属性作为 `can` 中间件的便捷快捷方式：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;

class CommentController
{
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }

    #[Authorize('delete', 'comment')]
    public function destroy(Comment $comment)
    {
        // ...
    }
}
```

第一个参数是你要授权的能力。第二个参数是应传递给策略的模型类、路由参数或参数。

<a name="resource-controllers"></a>
## 资源控制器

如果把应用程序中的每个 Eloquent 模型看作一个“资源”，通常会对应用程序中的每个资源执行相同的操作集。例如，假设应用程序包含一个 `Photo` 模型和一个 `Movie` 模型。用户很可能可以创建、读取、更新或删除这些资源。

由于这种常见的使用场景，Laravel 资源路由可以用一行代码将典型的创建、读取、更新和删除（“CRUD”）路由分配给控制器。要开始使用，我们可以使用 `make:controller` Artisan 命令的 `--resource` 选项快速创建处理这些动作的控制器：

```shell
php artisan make:controller PhotoController --resource
```

此命令将在 `app/Http/Controllers/PhotoController.php` 生成一个控制器。该控制器将包含每个可用资源操作的方法。接下来，你可以注册一个指向该控制器的资源路由：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class);
```

这一条路由声明会创建多个路由，用于处理资源上的各种动作。生成的控制器已经为这些动作存根了相应的方法。请记住，你始终可以通过运行 `route:list` Artisan 命令快速概览应用程序的路由。

你甚至可以通过向 `resources` 方法传递数组一次注册多个资源控制器：

```php
Route::resources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

`softDeletableResources` 方法注册多个资源控制器，它们都使用 `withTrashed` 方法：

```php
Route::softDeletableResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

<a name="actions-handled-by-resource-controllers"></a>
#### 资源控制器处理的动作

<div class="overflow-auto">

| 动词      | URI                    | 动作    | 路由名称       |
| --------- | ---------------------- | ------- | -------------- |
| GET       | `/photos`              | index   | photos.index   |
| GET       | `/photos/create`       | create  | photos.create  |
| POST      | `/photos`              | store   | photos.store   |
| GET       | `/photos/{photo}`      | show    | photos.show    |
| GET       | `/photos/{photo}/edit` | edit    | photos.edit    |
| PUT/PATCH | `/photos/{photo}`      | update  | photos.update  |
| DELETE    | `/photos/{photo}`      | destroy | photos.destroy |

</div>

<a name="customizing-missing-model-behavior"></a>
#### 自定义缺失模型行为

通常，如果找不到隐式绑定的资源模型，将生成 404 HTTP 响应。但是，可以在定义资源路由时调用 `missing` 方法来定制此行为。`missing` 方法接受一个闭包，如果找不到资源的任何路由的隐式绑定模型，则将调用该闭包：

```php
use App\Http\Controllers\PhotoController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::resource('photos', PhotoController::class)
    ->missing(function (Request $request) {
        return Redirect::route('photos.index');
    });
```

<a name="soft-deleted-models"></a>
#### 软删除模型

通常，隐式模型绑定不会检索已[软删除](/docs/{{version}}/eloquent#soft-deleting)的模型，而是返回 404 HTTP 响应。但是，可以在定义资源路由时调用 `withTrashed` 方法，指示框架允许软删除的模型：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->withTrashed();
```

不带参数调用 `withTrashed` 将允许 `show`、`edit` 和 `update` 资源路由使用软删除的模型。可以通过向 `withTrashed` 方法传递数组来指定这些路由的子集：

```php
Route::resource('photos', PhotoController::class)->withTrashed(['show']);
```

<a name="specifying-the-resource-model"></a>
#### 指定资源模型

如果使用[路由模型绑定](/docs/{{version}}/routing#route-model-binding)，并希望资源控制器的方法类型提示模型实例，可以在生成控制器时使用 `--model` 选项：

```shell
php artisan make:controller PhotoController --model=Photo --resource
```

<a name="generating-form-requests"></a>
#### 生成表单请求

可以在生成资源控制器时提供 `--requests` 选项，指示 Artisan 为控制器的存储和更新方法生成[表单请求类](/docs/{{version}}/validation#form-request-validation)：

```shell
php artisan make:controller PhotoController --model=Photo --resource --requests
```

<a name="restful-partial-resource-routes"></a>
### 部分资源路由

在声明资源路由时，可以指定控制器应处理的动作子集，而不是默认动作的完整集合：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->only([
    'index', 'show'
]);

Route::resource('photos', PhotoController::class)->except([
    'create', 'store', 'update', 'destroy'
]);
```

<a name="api-resource-routes"></a>
#### API 资源路由

在声明将由 API 使用的资源路由时，通常希望排除呈现 HTML 模板的路由，如 `create` 和 `edit`。为方便起见，可以使用 `apiResource` 方法自动排除这两个路由：

```php
use App\Http\Controllers\PhotoController;

Route::apiResource('photos', PhotoController::class);
```

可以通过向 `apiResources` 方法传递数组一次注册多个 API 资源控制器：

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\PostController;

Route::apiResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

要快速生成不包含 `create` 或 `edit` 方法的 API 资源控制器，请在执行 `make:controller` 命令时使用 `--api` 开关：

```shell
php artisan make:controller PhotoController --api
```

<a name="restful-nested-resources"></a>
### 嵌套资源

有时可能需要为嵌套资源定义路由。例如，照片资源可能有多条附加到照片的评论。要嵌套资源控制器，可以在路由声明中使用“点”表示法：

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class);
```

此路由将注册一个嵌套资源，可以使用如下 URI 访问：

```text
/photos/{photo}/comments/{comment}
```

<a name="scoping-nested-resources"></a>
#### 限定嵌套资源的作用域

Laravel 的[隐式模型绑定](/docs/{{version}}/routing#implicit-model-binding-scoping)功能可以自动限定嵌套绑定的作用域，从而确认解析出的子模型属于父模型。在定义嵌套资源时使用 `scoped` 方法，可以启用自动作用域限定，并指示 Laravel 应通过哪个字段检索子资源。有关如何实现此目的的更多信息，请参阅[限定资源路由的作用域](#restful-scoping-resource-routes)的文档。

<a name="shallow-nesting"></a>
#### 浅层嵌套

通常，URI 中同时包含父 ID 和子 ID 并不完全必要，因为子 ID 已经是唯一标识符。在使用自增主键等唯一标识符来在 URI 段中标识模型时，可以选择使用“浅层嵌套”：

```php
use App\Http\Controllers\CommentController;

Route::resource('photos.comments', CommentController::class)->shallow();
```

此路由定义将定义以下路由：

<div class="overflow-auto">

| 动词      | URI                               | 动作    | 路由名称               |
| --------- | --------------------------------- | ------- | ---------------------- |
| GET       | `/photos/{photo}/comments`        | index   | photos.comments.index  |
| GET       | `/photos/{photo}/comments/create` | create  | photos.comments.create |
| POST      | `/photos/{photo}/comments`        | store   | photos.comments.store  |
| GET       | `/comments/{comment}`             | show    | comments.show          |
| GET       | `/comments/{comment}/edit`        | edit    | comments.edit          |
| PUT/PATCH | `/comments/{comment}`             | update  | comments.update        |
| DELETE    | `/comments/{comment}`             | destroy | comments.destroy       |

</div>

<a name="restful-naming-resource-routes"></a>
### 命名资源路由

默认情况下，所有资源控制器动作都有路由名称；但是，可以通过传递具有所需路由名称的 `names` 数组来覆盖这些名称：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->names([
    'create' => 'photos.build'
]);
```

<a name="restful-naming-resource-route-parameters"></a>
### 命名资源路由参数

默认情况下，`Route::resource` 将基于资源名称的“单数化”版本为资源路由创建路由参数。可以使用 `parameters` 方法轻松地针对每个资源覆盖此设置。传递给 `parameters` 方法的数组应该是资源名称和参数名称的关联数组：

```php
use App\Http\Controllers\AdminUserController;

Route::resource('users', AdminUserController::class)->parameters([
    'users' => 'admin_user'
]);
```

上面的示例为资源的 `show` 路由生成以下 URI：

```text
/users/{admin_user}
```

<a name="restful-scoping-resource-routes"></a>
### 限定资源路由的作用域

Laravel 的[作用域隐式模型绑定](/docs/{{version}}/routing#implicit-model-binding-scoping)功能可以自动限定嵌套绑定的作用域，从而确认解析出的子模型属于父模型。在定义嵌套资源时使用 `scoped` 方法，可以启用自动作用域限定，并指示 Laravel 应通过哪个字段检索子资源：

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class)->scoped([
    'comment' => 'slug',
]);
```

此路由将注册一个作用域嵌套资源，可以使用如下 URI 访问：

```text
/photos/{photo}/comments/{comment:slug}
```

当使用自定义键的隐式绑定作为嵌套路由参数时，Laravel 会自动限定查询的作用域，以通过父级来检索嵌套模型，并利用约定来猜测父级上的关系名称。在这种情况下，将假定 `Photo` 模型有一个名为 `comments` 的关系（路由参数名称的复数形式），可用于检索 `Comment` 模型。

<a name="restful-localizing-resource-uris"></a>
### 本地化资源 URI

默认情况下，`Route::resource` 将使用英语动词和复数规则创建资源 URI。如果需要本地化 `create` 和 `edit` 动作动词，可以使用 `Route::resourceVerbs` 方法。这可以在应用程序的 `App\Providers\AppServiceProvider` 中的 `boot` 方法开头完成：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Route::resourceVerbs([
        'create' => 'crear',
        'edit' => 'editar',
    ]);
}
```

Laravel 的单复数转换器支持[多种不同的语言，你可以根据需要进行配置](/docs/{{version}}/localization#pluralization-language)。一旦自定义了动词和复数化语言，如下资源路由注册 `Route::resource('publicacion', PublicacionController::class)` 将生成以下 URI：

```text
/publicacion/crear

/publicacion/{publicacion}/editar
```

<a name="restful-supplementing-resource-controllers"></a>
### 补充资源控制器

如果需要向资源控制器添加默认资源路由集之外的其他路由，应在调用 `Route::resource` 方法之前定义这些路由；否则，`resource` 方法定义的路由可能会意外地优先于你的补充路由：

```php
use App\Http\Controllers\PhotoController;

Route::get('/photos/popular', [PhotoController::class, 'popular']);
Route::resource('photos', PhotoController::class);
```

> [!NOTE]
> 请记住让控制器保持专注。如果你发现自己经常需要典型资源动作集之外的方法，请考虑将控制器拆分为两个更小的控制器。

<a name="singleton-resource-controllers"></a>
### 单例资源控制器

有时，应用程序会拥有可能只有一个实例的资源。例如，用户的“个人资料”可以被编辑或更新，但用户不能拥有多个“个人资料”。同样，一张图片可以有一个“缩略图”。这些资源称为“单例资源”，意味着该资源只能存在一个且仅一个实例。在这些情况下，可以注册一个“单例”资源控制器：

```php
use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;

Route::singleton('profile', ProfileController::class);
```

上面的单例资源定义将注册以下路由。如你所见，单例资源不会注册“创建”路由，并且由于该资源只能存在一个实例，注册的路由不接受标识符：

<div class="overflow-auto">

| Verb      | URI             | Action | Route Name     |
| --------- | --------------- | ------ | -------------- |
| GET       | `/profile`      | show   | profile.show   |
| GET       | `/profile/edit` | edit   | profile.edit   |
| PUT/PATCH | `/profile`      | update | profile.update |

</div>

单例资源也可以嵌套在标准资源中：

```php
Route::singleton('photos.thumbnail', ThumbnailController::class);
```

在此示例中，`photos` 资源将接收所有[标准资源路由](#actions-handled-by-resource-controllers)；但是，`thumbnail` 资源将是一个具有以下路由的单例资源：

<div class="overflow-auto">

| Verb      | URI                              | Action | Route Name              |
| --------- | -------------------------------- | ------ | ----------------------- |
| GET       | `/photos/{photo}/thumbnail`      | show   | photos.thumbnail.show   |
| GET       | `/photos/{photo}/thumbnail/edit` | edit   | photos.thumbnail.edit   |
| PUT/PATCH | `/photos/{photo}/thumbnail`      | update | photos.thumbnail.update |

</div>

<a name="creatable-singleton-resources"></a>
#### 可创建的单例资源

有时，你可能想为单例资源定义创建和存储路由。为此，可以在注册单例资源路由时调用 `creatable` 方法：

```php
Route::singleton('photos.thumbnail', ThumbnailController::class)->creatable();
```

在此示例中，将注册以下路由。如你所见，可创建的单例资源还会注册一个 `DELETE` 路由：

<div class="overflow-auto">

| Verb      | URI                                | Action  | Route Name               |
| --------- | ---------------------------------- | ------- | ------------------------ |
| GET       | `/photos/{photo}/thumbnail/create` | create  | photos.thumbnail.create  |
| POST      | `/photos/{photo}/thumbnail`        | store   | photos.thumbnail.store   |
| GET       | `/photos/{photo}/thumbnail`        | show    | photos.thumbnail.show    |
| GET       | `/photos/{photo}/thumbnail/edit`   | edit    | photos.thumbnail.edit    |
| PUT/PATCH | `/photos/{photo}/thumbnail`        | update  | photos.thumbnail.update  |
| DELETE    | `/photos/{photo}/thumbnail`        | destroy | photos.thumbnail.destroy |

</div>

如果希望 Laravel 为单例资源注册 `DELETE` 路由，但不注册创建或存储路由，可以使用 `destroyable` 方法：

```php
Route::singleton(...)->destroyable();
```

<a name="api-singleton-resources"></a>
#### API 单例资源

`apiSingleton` 方法可用于注册将通过 API 操作的单个资源，从而使 `create` 和 `edit` 路由变得不必要：

```php
Route::apiSingleton('profile', ProfileController::class);
```

当然，API 单例资源也可以是 `creatable`，这将为该资源注册 `store` 和 `destroy` 路由：

```php
Route::apiSingleton('photos.thumbnail', ProfileController::class)->creatable();
```
<a name="middleware-and-resource-controllers"></a>
### 中间件与资源控制器

Laravel 允许使用 `middleware`、`middlewareFor` 和 `withoutMiddlewareFor` 方法将中间件分配给资源路由的所有方法或仅特定方法。这些方法提供了对每个资源动作应用哪些中间件的细粒度控制。

#### 为所有方法应用中间件

可以使用 `middleware` 方法将中间件分配给资源或单例资源路由生成的所有路由：

```php
Route::resource('users', UserController::class)
    ->middleware(['auth', 'verified']);

Route::singleton('profile', ProfileController::class)
    ->middleware('auth');
```

#### 为特定方法应用中间件

可以使用 `middlewareFor` 方法将中间件分配给给定资源控制器的一个或多个特定方法：

```php
Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], 'auth');

Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth')
    ->middlewareFor('update', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], ['auth', 'verified']);
```

`middlewareFor` 方法也可以与单例和 API 单例资源控制器一起使用：

```php
Route::singleton('profile', ProfileController::class)
    ->middlewareFor('show', 'auth');

Route::apiSingleton('profile', ProfileController::class)
    ->middlewareFor(['show', 'update'], 'auth');
```

#### 从特定方法中排除中间件

可以使用 `withoutMiddlewareFor` 方法从资源控制器的特定方法中排除中间件：

```php
Route::middleware(['auth', 'verified', 'subscribed'])->group(function () {
    Route::resource('users', UserController::class)
        ->withoutMiddlewareFor('index', ['auth', 'verified'])
        ->withoutMiddlewareFor(['create', 'store'], 'verified')
        ->withoutMiddlewareFor('destroy', 'subscribed');
});
```

<a name="dependency-injection-and-controllers"></a>
## 依赖注入与控制器

<a name="constructor-injection"></a>
#### 构造函数注入

Laravel [服务容器](/docs/{{version}}/container)用于解析所有 Laravel 控制器。因此，可以在控制器的构造函数中类型提示控制器可能需要的任何依赖项。声明的依赖项将自动解析并注入到控制器实例中：

```php
<?php

namespace App\Http\Controllers;

use App\Repositories\UserRepository;

class UserController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected UserRepository $users,
    ) {}
}
```

<a name="method-injection"></a>
#### 方法注入

除了构造函数注入之外，还可以在控制器的方法上类型提示依赖项。方法注入的一个常见用例是将 `Illuminate\Http\Request` 实例注入到控制器方法中：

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
        $name = $request->name;

        // Store the user...

        return redirect('/users');
    }
}
```

如果控制器方法还期望来自路由参数的输入，请将路由参数列在其他依赖项之后。例如，如果路由定义如下：

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

你仍然可以通过如下定义控制器方法来类型提示 `Illuminate\Http\Request` 并访问 `id` 参数：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Update the given user.
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```
