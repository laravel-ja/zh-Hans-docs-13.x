# 授权

- [简介](#introduction)
- [门禁](#gates)
    - [编写门禁](#writing-gates)
    - [授权操作](#authorizing-actions-via-gates)
    - [门禁响应](#gate-responses)
    - [拦截门禁检查](#intercepting-gate-checks)
    - [内联授权](#inline-authorization)
- [创建策略](#creating-policies)
    - [生成策略](#generating-policies)
    - [注册策略](#registering-policies)
- [编写策略](#writing-policies)
    - [策略方法](#policy-methods)
    - [策略响应](#policy-responses)
    - [不需要模型的方法](#methods-without-models)
    - [访客用户](#guest-users)
    - [策略过滤器](#policy-filters)
- [使用策略授权操作](#authorizing-actions-using-policies)
    - [通过用户模型](#via-the-user-model)
    - [通过 Gate 门面](#via-the-gate-facade)
    - [通过中间件](#via-middleware)
    - [通过 Blade 模板](#via-blade-templates)
    - [提供额外上下文](#supplying-additional-context)
- [授权与 Inertia](#authorization-and-inertia)

<a name="introduction"></a>
## 简介

除了提供内置的[认证](/docs/{{version}}/authentication)服务之外，Laravel 还提供了一种简单的方式来针对给定资源对用户操作进行授权。例如，即使用户已经通过认证，他们也未必被授权更新或删除由你的应用程序管理的某些 Eloquent 模型或数据库记录。Laravel 的授权功能提供了一种简单而有序的方式来管理这些类型的授权检查。

Laravel 提供了两种主要的授权操作方式：[门禁](#gates)和[策略](#creating-policies)。你可以将门禁和策略类比为路由和控制器。门禁提供了一种基于闭包的简单授权方式，而策略则像控制器一样，将逻辑围绕特定模型或资源组织起来。在本文档中，我们将首先探索门禁，然后研究策略。

在构建应用程序时，你不必在只使用门禁或只使用策略之间做出选择。大多数应用程序很可能都会混合使用门禁和策略，这完全没问题！门禁最适合用于与任何模型或资源无关的操作，例如查看管理员仪表板。相反，当你希望为特定模型或资源授权某个操作时，应该使用策略。

<a name="gates"></a>
## 门禁

<a name="writing-gates"></a>
### 编写门禁

> [!WARNING]
> 门禁是学习 Laravel 授权功能基础知识的好方法；但是，在构建健壮的 Laravel 应用程序时，你应该考虑使用[策略](#creating-policies)来组织你的授权规则。

门禁本质上是用于判断用户是否被授权执行给定操作的闭包。通常，门禁在 `App\Providers\AppServiceProvider` 类的 `boot` 方法中使用 `Gate` 门面进行定义。门禁始终将用户实例作为第一个参数接收，并且可以选择性地接收其他参数，例如相关的 Eloquent 模型。

在此示例中，我们将定义一个门禁，用于判断用户是否可以更新给定的 `App\Models\Post` 模型。该门禁通过将用户的 `id` 与创建该帖子的用户的 `user_id` 进行比较来实现这一点：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('update-post', function (User $user, Post $post) {
        return $user->id === $post->user_id;
    });
}
```

与控制器类似，门禁也可以使用类回调数组进行定义：

```php
use App\Policies\PostPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('update-post', [PostPolicy::class, 'update']);
}
```

<a name="authorizing-actions-via-gates"></a>
### 授权操作

要使用门禁授权操作，你应该使用 `Gate` 门面提供的 `allows` 或 `denies` 方法。请注意，你不需要将当前已认证的用户传递给这些方法。Laravel 会自动负责将用户传入门禁闭包。通常的做法是在应用程序的控制器中，在执行需要授权的操作之前调用门禁授权方法：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Update the given post.
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if (! Gate::allows('update-post', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

如果你想确定当前已认证用户以外的某个用户是否被授权执行某个操作，可以使用 `Gate` 门面上的 `forUser` 方法：

```php
if (Gate::forUser($user)->allows('update-post', $post)) {
    // The user can update the post...
}

if (Gate::forUser($user)->denies('update-post', $post)) {
    // The user can't update the post...
}
```

你可以使用 `any` 或 `none` 方法一次授权多个操作：

```php
if (Gate::any(['update-post', 'delete-post'], $post)) {
    // The user can update or delete the post...
}

if (Gate::none(['update-post', 'delete-post'], $post)) {
    // The user can't update or delete the post...
}
```

<a name="authorizing-or-throwing-exceptions"></a>
#### 授权或抛出异常

如果你想尝试授权某个操作，并在用户不被允许执行给定操作时自动抛出 `Illuminate\Auth\Access\AuthorizationException`，可以使用 `Gate` 门面的 `authorize` 方法。`AuthorizationException` 的实例会被 Laravel 自动转换为 403 HTTP 响应：

```php
Gate::authorize('update-post', $post);

// The action is authorized...
```

<a name="gates-supplying-additional-context"></a>
#### 提供额外上下文

用于授权能力的门禁方法（`allows`、`denies`、`check`、`any`、`none`、`authorize`、`can`、`cannot`）以及授权 [Blade 指令](#via-blade-templates)（`@can`、`@cannot`、`@canany`）都可以接收一个数组作为第二个参数。这些数组元素会作为参数传递给门禁闭包，并可在做出授权决策时用于提供额外的上下文：

```php
use App\Models\Category;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::define('create-post', function (User $user, Category $category, bool $pinned) {
    if (! $user->canPublishToGroup($category->group)) {
        return false;
    } elseif ($pinned && ! $user->canPinPosts()) {
        return false;
    }

    return true;
});

if (Gate::check('create-post', [$category, $pinned])) {
    // The user can create the post...
}
```

<a name="gate-responses"></a>
### 门禁响应

到目前为止，我们只研究了返回简单布尔值的门禁。但是，有时你可能希望返回更详细的响应，包括错误消息。为此，你可以从门禁返回一个 `Illuminate\Auth\Access\Response`：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::deny('You must be an administrator.');
});
```

即使你的门禁返回了授权响应，`Gate::allows` 方法仍然只返回一个简单的布尔值；但是，你可以使用 `Gate::inspect` 方法获取门禁返回的完整授权响应：

```php
$response = Gate::inspect('edit-settings');

if ($response->allowed()) {
    // The action is authorized...
} else {
    echo $response->message();
}
```

当使用 `Gate::authorize` 方法时，如果操作未被授权，该方法会抛出 `AuthorizationException`，授权响应提供的错误消息将被传播到 HTTP 响应中：

```php
Gate::authorize('edit-settings');

// The action is authorized...
```

<a name="customizing-gate-response-status"></a>
#### 自定义 HTTP 响应状态

当通过门禁拒绝某个操作时，将返回 `403` HTTP 响应；但是，有时返回其他 HTTP 状态码会很有用。你可以使用 `Illuminate\Auth\Access\Response` 类上的 `denyWithStatus` 静态构造函数来自定义授权检查失败时返回的 HTTP 状态码：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyWithStatus(404);
});
```

由于通过 `404` 响应隐藏资源在 Web 应用程序中是一种非常常见的模式，因此为了方便起见，提供了 `denyAsNotFound` 方法：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyAsNotFound();
});
```

<a name="intercepting-gate-checks"></a>
### 拦截门禁检查

有时，你可能希望将所有权能授予某个特定用户。你可以使用 `before` 方法定义一个在所有其他授权检查之前运行的闭包：

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::before(function (User $user, string $ability) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

如果 `before` 闭包返回非 null 的结果，该结果将被视为授权检查的结果。

你可以使用 `after` 方法定义一个在所有其他授权检查之后执行的闭包：

```php
use App\Models\User;

Gate::after(function (User $user, string $ability, bool|null $result, mixed $arguments) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

`after` 闭包返回的值不会覆盖授权检查的结果，除非门禁或策略返回了 `null`。

<a name="inline-authorization"></a>
### 内联授权

有时，你可能希望在不编写与某个操作相对应的专用门禁的情况下，判断当前已认证的用户是否被授权执行给定操作。Laravel 允许你通过 `Gate::allowIf` 和 `Gate::denyIf` 方法执行这些类型的“内联”授权检查。内联授权不会执行任何已定义的[“before”或“after”授权钩子](#intercepting-gate-checks)：

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::allowIf(fn (User $user) => $user->isAdministrator());

Gate::denyIf(fn (User $user) => $user->banned());
```

如果操作未被授权，或者当前没有用户通过认证，Laravel 会自动抛出 `Illuminate\Auth\Access\AuthorizationException` 异常。`AuthorizationException` 的实例会被 Laravel 的异常处理器自动转换为 403 HTTP 响应。

<a name="creating-policies"></a>
## 创建策略

<a name="generating-policies"></a>
### 生成策略

策略是围绕特定模型或资源组织授权逻辑的类。例如，如果你的应用程序是一个博客，你可能有一个 `App\Models\Post` 模型以及一个对应的 `App\Policies\PostPolicy`，用来授权诸如创建或更新帖子之类的用户操作。

你可以使用 `make:policy` Artisan 命令生成策略。生成的策略将放置在 `app/Policies` 目录中。如果你的应用程序中不存在该目录，Laravel 会为你创建它：

```shell
php artisan make:policy PostPolicy
```

`make:policy` 命令将生成一个空的策略类。如果你希望生成一个包含与查看、创建、更新和删除资源相关的示例策略方法的类，可以在执行该命令时提供 `--model` 选项：

```shell
php artisan make:policy PostPolicy --model=Post
```

<a name="registering-policies"></a>
### 注册策略

<a name="policy-discovery"></a>
#### 策略发现

默认情况下，只要模型和策略遵循标准的 Laravel 命名约定，Laravel 就会自动发现策略。具体而言，策略必须位于包含模型的目录或其上级目录中的 `Policies` 目录内。因此，例如，模型可以放在 `app/Models` 目录中，而策略可以放在 `app/Policies` 目录中。在这种情况下，Laravel 会先在 `app/Models/Policies` 中查找策略，然后再在 `app/Policies` 中查找。此外，策略名称必须与模型名称匹配，并带有 `Policy` 后缀。因此，`User` 模型将对应一个 `UserPolicy` 策略类。

如果你想定义自己的策略发现逻辑，可以使用 `Gate::guessPolicyNamesUsing` 方法注册一个自定义的策略发现回调。通常，该方法应在应用程序 `AppServiceProvider` 的 `boot` 方法中调用：

```php
use Illuminate\Support\Facades\Gate;

Gate::guessPolicyNamesUsing(function (string $modelClass) {
    // Return the name of the policy class for the given model...
});
```

<a name="manually-registering-policies"></a>
#### 手动注册策略

使用 `Gate` 门面，你可以在应用程序 `AppServiceProvider` 的 `boot` 方法中手动注册策略及其对应的模型：

```php
use App\Models\Order;
use App\Policies\OrderPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::policy(Order::class, OrderPolicy::class);
}
```

或者，你可以在模型类上放置 `UsePolicy` 属性来告知 Laravel 该模型对应的策略：

```php
<?php

namespace App\Models;

use App\Policies\OrderPolicy;
use Illuminate\Database\Eloquent\Attributes\UsePolicy;
use Illuminate\Database\Eloquent\Model;

#[UsePolicy(OrderPolicy::class)]
class Order extends Model
{
    //
}
```

<a name="writing-policies"></a>
## 编写策略

<a name="policy-methods"></a>
### 策略方法

一旦策略类注册完成，你就可以为其授权的每个操作添加方法。例如，让我们在 `PostPolicy` 上定义一个 `update` 方法，用于判断给定的 `App\Models\User` 是否可以更新给定的 `App\Models\Post` 实例。

`update` 方法将接收 `User` 和 `Post` 实例作为参数，并应返回 `true` 或 `false`，以指示该用户是否被授权更新给定的 `Post`。因此，在这个示例中，我们将验证用户的 `id` 是否与帖子上的 `user_id` 匹配：

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determine if the given post can be updated by the user.
     */
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

你可以根据需要继续在策略上定义其他方法，以应对它授权的各种操作。例如，你可以定义 `view` 或 `delete` 方法来授权各种与 `Post` 相关的操作，但请记住，你可以随意为策略方法命名。

如果你通过 Artisan 控制台生成策略时使用了 `--model` 选项，该策略将已经包含针对 `viewAny`、`view`、`create`、`update`、`delete`、`restore` 和 `forceDelete` 操作的方法。

> [!NOTE]
> 所有策略都通过 Laravel [服务容器](/docs/{{version}}/container)解析，因此你可以在策略的构造函数中类型提示任何需要的依赖项，使其自动注入。

<a name="policy-responses"></a>
### 策略响应

到目前为止，我们只研究了返回简单布尔值的策略方法。但是，有时你可能希望返回更详细的响应，包括错误消息。为此，你可以从策略方法返回一个 `Illuminate\Auth\Access\Response` 实例：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::deny('You do not own this post.');
}
```

当你的策略返回授权响应时，`Gate::allows` 方法仍然只返回一个简单的布尔值；但是，你可以使用 `Gate::inspect` 方法获取门禁返回的完整授权响应：

```php
use Illuminate\Support\Facades\Gate;

$response = Gate::inspect('update', $post);

if ($response->allowed()) {
    // The action is authorized...
} else {
    echo $response->message();
}
```

当使用 `Gate::authorize` 方法时，如果操作未被授权，该方法会抛出 `AuthorizationException`，授权响应提供的错误消息将被传播到 HTTP 响应中：

```php
Gate::authorize('update', $post);

// The action is authorized...
```

<a name="customizing-policy-response-status"></a>
#### 自定义 HTTP 响应状态

当通过策略方法拒绝某个操作时，将返回 `403` HTTP 响应；但是，有时返回其他 HTTP 状态码会很有用。你可以使用 `Illuminate\Auth\Access\Response` 类上的 `denyWithStatus` 静态构造函数来自定义授权检查失败时返回的 HTTP 状态码：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyWithStatus(404);
}
```

由于通过 `404` 响应隐藏资源在 Web 应用程序中是一种非常常见的模式，因此为了方便起见，提供了 `denyAsNotFound` 方法：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyAsNotFound();
}
```

<a name="methods-without-models"></a>
### 不需要模型的方法

某些策略方法只接收当前已认证用户的实例。这种情况在授权 `create` 操作时最为常见。例如，如果你正在创建一个博客，你可能希望判断某个用户是否被授权创建任何帖子。在这些情况下，你的策略方法应该只期望接收一个用户实例：

```php
/**
 * Determine if the given user can create posts.
 */
public function create(User $user): bool
{
    return $user->role == 'writer';
}
```

<a name="guest-users"></a>
### 访客用户

默认情况下，如果传入的 HTTP 请求不是由已认证用户发起的，所有门禁和策略都会自动返回 `false`。但是，你可以通过声明“可选”类型提示或为用户参数定义提供 `null` 默认值，允许这些授权检查传递到你的门禁和策略：

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determine if the given post can be updated by the user.
     */
    public function update(?User $user, Post $post): bool
    {
        return $user?->id === $post->user_id;
    }
}
```

<a name="policy-filters"></a>
### 策略过滤器

对于某些用户，你可能希望授权给定策略中的所有操作。要实现这一点，请在策略上定义一个 `before` 方法。`before` 方法将在策略上的任何其他方法之前执行，使你有机会在实际调用预期的策略方法之前授权该操作。此功能最常用于授权应用程序管理员执行任何操作：

```php
use App\Models\User;

/**
 * Perform pre-authorization checks.
 */
public function before(User $user, string $ability): bool|null
{
    if ($user->isAdministrator()) {
        return true;
    }

    return null;
}
```

如果你想拒绝某种特定类型用户的所有授权检查，可以从 `before` 方法返回 `false`。如果返回 `null`，授权检查将传递到策略方法。

> [!WARNING]
> 如果策略类不包含与被检查能力名称匹配的方法，则不会调用策略类的 `before` 方法。

<a name="authorizing-actions-using-policies"></a>
## 使用策略授权操作

<a name="via-the-user-model"></a>
### 通过用户模型

随 Laravel 应用程序一起提供的 `App\Models\User` 模型包含两个用于授权操作的实用方法：`can` 和 `cannot`。`can` 和 `cannot` 方法接收你希望授权的操作名称以及相关模型。例如，让我们判断某个用户是否被授权更新给定的 `App\Models\Post` 模型。通常，这会在控制器方法中完成：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Update the given post.
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if ($request->user()->cannot('update', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

如果为给定模型注册了[策略](#registering-policies)，`can` 方法将自动调用相应的策略并返回布尔结果。如果没有为该模型注册策略，`can` 方法将尝试调用与给定操作名称匹配的基于闭包的门禁。

<a name="user-model-actions-that-dont-require-models"></a>
#### 不需要模型的操作

请记住，某些操作可能对应于像 `create` 这样不需要模型实例的策略方法。在这些情况下，你可以将类名传递给 `can` 方法。该类名将用于确定授权操作时使用哪个策略：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Create a post.
     */
    public function store(Request $request): RedirectResponse
    {
        if ($request->user()->cannot('create', Post::class)) {
            abort(403);
        }

        // Create the post...

        return redirect('/posts');
    }
}
```

<a name="via-the-gate-facade"></a>
### 通过 `Gate` 门面

除了 `App\Models\User` 模型提供的实用方法之外，你始终可以通过 `Gate` 门面的 `authorize` 方法授权操作。

与 `can` 方法一样，此方法接受你希望授权的操作名称以及相关模型。如果操作未被授权，`authorize` 方法将抛出 `Illuminate\Auth\Access\AuthorizationException` 异常，Laravel 异常处理器会自动将其转换为状态码为 403 的 HTTP 响应：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Update the given blog post.
     *
     * @throws \Illuminate\Auth\Access\AuthorizationException
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        Gate::authorize('update', $post);

        // The current user can update the blog post...

        return redirect('/posts');
    }
}
```

<a name="controller-actions-that-dont-require-models"></a>
#### 不需要模型的操作

如前所述，某些像 `create` 这样的策略方法不需要模型实例。在这些情况下，你应该将类名传递给 `authorize` 方法。该类名将用于确定授权操作时使用哪个策略：

```php
use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

/**
 * Create a new blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function create(Request $request): RedirectResponse
{
    Gate::authorize('create', Post::class);

    // The current user can create blog posts...

    return redirect('/posts');
}
```

<a name="via-middleware"></a>
### 通过中间件

Laravel 包含一个中间件，它可以在传入请求到达你的路由或控制器之前授权操作。默认情况下，`Illuminate\Auth\Middleware\Authorize` 中间件可以使用 `can` [中间件别名](/docs/{{version}}/middleware#middleware-aliases)附加到路由上，该别名由 Laravel 自动注册。让我们探索一个使用 `can` 中间件授权用户更新帖子的示例：

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->middleware('can:update,post');
```

在这个示例中，我们向 `can` 中间件传递了两个参数。第一个是我们希望授权的操作名称，第二个是我们希望传递给策略方法的路由参数。在这种情况下，由于我们使用了[隐式模型绑定](/docs/{{version}}/routing#implicit-binding)，一个 `App\Models\Post` 模型将被传递给策略方法。如果用户未被授权执行给定操作，中间件将返回状态码为 403 的 HTTP 响应。

为了方便起见，你还可以使用 `can` 方法将 `can` 中间件附加到路由：

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->can('update', 'post');
```

如果你正在使用[控制器中间件属性](/docs/{{version}}/controllers#middleware-attributes)，可以通过 `Authorize` 属性应用 `can` 中间件：

```php
use Illuminate\Routing\Attributes\Controllers\Authorize;

#[Authorize('update', 'post')]
public function update(Post $post)
{
    // The current user may update the post...
}
```

<a name="middleware-actions-that-dont-require-models"></a>
#### 不需要模型的操作

同样，某些像 `create` 这样的策略方法不需要模型实例。在这些情况下，你可以将类名传递给中间件。该类名将用于确定授权操作时使用哪个策略：

```php
Route::post('/post', function () {
    // The current user may create posts...
})->middleware('can:create,App\Models\Post');
```

在字符串形式的中间件定义中指定完整的类名可能会变得繁琐。因此，你可以选择使用 `can` 方法将 `can` 中间件附加到路由：

```php
use App\Models\Post;

Route::post('/post', function () {
    // The current user may create posts...
})->can('create', Post::class);
```

<a name="via-blade-templates"></a>
### 通过 Blade 模板

在编写 Blade 模板时，你可能希望仅在用户被授权执行给定操作时才显示页面的某一部分。例如，你可能希望仅在用户确实可以更新博客帖子时才显示该帖子的更新表单。在这种情况下，你可以使用 `@can` 和 `@cannot` 指令：

```blade
@can('update', $post)
    <!-- The current user can update the post... -->
@elsecan('create', App\Models\Post::class)
    <!-- The current user can create new posts... -->
@else
    <!-- ... -->
@endcan

@cannot('update', $post)
    <!-- The current user cannot update the post... -->
@elsecannot('create', App\Models\Post::class)
    <!-- The current user cannot create new posts... -->
@endcannot
```

这些指令是编写 `@if` 和 `@unless` 语句的便捷快捷方式。上面的 `@can` 和 `@cannot` 语句等价于以下语句：

```blade
@if (Auth::user()->can('update', $post))
    <!-- The current user can update the post... -->
@endif

@unless (Auth::user()->can('update', $post))
    <!-- The current user cannot update the post... -->
@endunless
```

你还可以判断用户是否被授权执行给定操作数组中的任一操作。要实现这一点，请使用 `@canany` 指令：

```blade
@canany(['update', 'view', 'delete'], $post)
    <!-- The current user can update, view, or delete the post... -->
@elsecanany(['create'], \App\Models\Post::class)
    <!-- The current user can create a post... -->
@endcanany
```

<a name="blade-actions-that-dont-require-models"></a>
#### 不需要模型的操作

与大多数其他授权方法一样，如果操作不需要模型实例，你可以将类名传递给 `@can` 和 `@cannot` 指令：

```blade
@can('create', App\Models\Post::class)
    <!-- The current user can create posts... -->
@endcan

@cannot('create', App\Models\Post::class)
    <!-- The current user can't create posts... -->
@endcannot
```

<a name="supplying-additional-context"></a>
### 提供额外上下文

使用策略授权操作时，你可以将一个数组作为第二个参数传递给各种授权函数和辅助函数。数组中的第一个元素将用于确定应调用哪个策略，而其余数组元素将作为参数传递给策略方法，并可在做出授权决策时用于提供额外上下文。例如，考虑以下包含额外 `$category` 参数的 `PostPolicy` 方法定义：

```php
/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post, int $category): bool
{
    return $user->id === $post->user_id &&
           $user->canUpdateCategory($category);
}
```

当尝试判断已认证用户是否可以更新给定帖子时，我们可以像这样调用该策略方法：

```php
/**
 * Update the given blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function update(Request $request, Post $post): RedirectResponse
{
    Gate::authorize('update', [$post, $request->category]);

    // The current user can update the blog post...

    return redirect('/posts');
}
```

<a name="authorization-and-inertia"></a>
## 授权与 Inertia

尽管授权必须始终在服务器端处理，但为前端应用程序提供授权数据以便正确渲染应用程序的 UI 通常会很方便。Laravel 没有定义向由 Inertia 驱动的前端公开授权信息所必需的约定。

但是，如果你正在使用 Laravel 基于 Inertia 的[入门套件](/docs/{{version}}/starter-kits)之一，你的应用程序已经包含一个 `HandleInertiaRequests` 中间件。在该中间件的 `share` 方法中，你可以返回将提供给应用程序中所有 Inertia 页面的共享数据。这些共享数据可以作为为用户定义授权信息的便捷位置：

```php
<?php

namespace App\Http\Middleware;

use App\Models\Post;
use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    // ...

    /**
     * Define the props that are shared by default.
     *
     * @return array<string, mixed>
     */
    public function share(Request $request)
    {
        return [
            ...parent::share($request),
            'auth' => [
                'user' => $request->user(),
                'permissions' => [
                    'post' => [
                        'create' => $request->user()->can('create', Post::class),
                    ],
                ],
            ],
        ];
    }
}
```
