# 服务容器

- [简介](#introduction)
    - [零配置解析](#zero-configuration-resolution)
    - [何时使用容器](#when-to-use-the-container)
- [绑定](#binding)
    - [绑定基础](#binding-basics)
    - [将接口绑定到实现](#binding-interfaces-to-implementations)
    - [上下文绑定](#contextual-binding)
    - [上下文属性](#contextual-attributes)
    - [绑定原语](#binding-primitives)
    - [绑定带类型的可变参数](#binding-typed-variadics)
    - [标记](#tagging)
    - [扩展绑定](#extending-bindings)
- [解析](#resolving)
    - [make 方法](#the-make-method)
    - [自动注入](#automatic-injection)
- [方法调用与注入](#method-invocation-and-injection)
- [容器事件](#container-events)
    - [重新绑定](#rebinding)
- [PSR-11](#psr-11)

<a name="introduction"></a>
## 简介

Laravel 服务容器是一个强大的工具，用于管理类的依赖并执行依赖注入。依赖注入这个花哨的短语本质上意味着：类的依赖通过构造函数，或在某些情况下通过 "setter" 方法被"注入"到类中。

让我们看一个简单的例子：

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;
use Illuminate\View\View;

class PodcastController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Show information about the given podcast.
     */
    public function show(string $id): View
    {
        return view('podcasts.show', [
            'podcast' => $this->apple->findPodcast($id)
        ]);
    }
}
```

在这个例子中，`PodcastController` 需要从 Apple Music 这样的数据源中获取播客。因此，我们将**注入**一个能够获取播客的服务。由于该服务是被注入的，我们在测试应用程序时可以轻松地"模拟"，或为 `AppleMusic` 服务创建一个虚拟实现。

深入理解 Laravel 服务容器对于构建强大而大型的应用程序，以及为 Laravel 核心本身做出贡献，都是必不可少的。

<a name="zero-configuration-resolution"></a>
### 零配置解析

如果一个类没有依赖，或者只依赖其他具体类（而非接口），则容器无需被指示如何解析该类。例如，你可以将以下代码放入 `routes/web.php` 文件中：

```php
<?php

class Service
{
    // ...
}

Route::get('/', function (Service $service) {
    dd($service::class);
});
```

在这个例子中，访问应用程序的 `/` 路由会自动解析 `Service` 类并将其注入到路由的处理器中。这具有变革意义。它意味着你可以开发应用程序并利用依赖注入，而无需担心臃肿的配置文件。

所幸，在构建 Laravel 应用程序时你编写的许多类都会自动通过容器接收其依赖，包括[控制器](/docs/{{version}}/controllers)、[事件监听器](/docs/{{version}}/events)、[中间件](/docs/{{version}}/middleware)等。此外，你还可以在[队列任务](/docs/{{version}}/queues)的 `handle` 方法中类型提示依赖。一旦你体验过自动且零配置的依赖注入的强大，就会觉得离开它无法开发。

<a name="when-to-use-the-container"></a>
### 何时使用容器

得益于零配置解析，你通常会在路由、控制器、事件监听器和其他地方类型提示依赖，而无需手动与容器交互。例如，你可以在路由定义中类型提示 `Illuminate\Http\Request` 对象，以便轻松访问当前请求。尽管编写这段代码时我们从未与容器交互，但容器仍在幕后管理着这些依赖的注入：

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

在许多情况下，得益于自动依赖注入和[门面](/docs/{{version}}/facades)，你可以构建 Laravel 应用程序而**从不**手动从容器中绑定或解析任何内容。**那么，什么时候你需要手动与容器交互呢？** 让我们考察两种情况。

首先，如果你编写了一个实现某接口的类，并希望在路由或类构造函数上类型提示该接口，你必须[告诉容器如何解析该接口](#binding-interfaces-to-implementations)。其次，如果你正在[编写 Laravel 包](/docs/{{version}}/packages)并计划与其他 Laravel 开发者分享，你可能需要将你的包的服务绑定到容器中。

<a name="binding"></a>
## 绑定

<a name="binding-basics"></a>
### 绑定基础

<a name="simple-bindings"></a>
#### 简单绑定

几乎所有的服务容器绑定都会在[服务提供者](/docs/{{version}}/providers)中注册，因此这些示例大多会演示在该上下文中使用容器。

在服务提供者中，你始终可以通过 `$this->app` 属性访问容器。我们可以使用 `bind` 方法注册绑定，传入我们希望注册的类或接口名称，以及一个返回该类实例的闭包：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

请注意，我们接收容器本身作为解析器的参数。然后我们可以使用该容器来解析正在构建的对象的子依赖。

如前所述，你通常会在服务提供者中与容器交互；不过，如果你希望在服务提供者之外与容器交互，可以通过 `App` [门面](/docs/{{version}}/facades)来实现：

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\App;

App::bind(Transistor::class, function (Application $app) {
    // ...
});
```

你可以使用 `bindIf` 方法，仅当给定类型尚未注册绑定时才注册容器绑定：

```php
$this->app->bindIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

为方便起见，你可以省略将希望注册的类或接口名称作为单独参数传入，而让 Laravel 从你提供给 `bind` 方法的闭包的返回类型中推断类型：

```php
App::bind(function (Application $app): Transistor {
    return new Transistor($app->make(PodcastParser::class));
});
```

> [!NOTE]
> 如果类不依赖任何接口，则无需将其绑定到容器中。容器无需被指示如何构建这些对象，因为它可以使用反射自动解析这些对象。

<a name="binding-a-singleton"></a>
#### 绑定单例

`singleton` 方法将类或接口绑定到容器中，使其只被解析一次。一旦单例绑定被解析，后续对容器的调用将返回同一个对象实例：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->singleton(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

你可以使用 `singletonIf` 方法，仅当给定类型尚未注册绑定时才注册单例容器绑定：

```php
$this->app->singletonIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="singleton-attribute"></a>
#### 单例属性

或者，你可以使用 `#[Singleton]` 属性标记接口或类，向容器表明它应只被解析一次：

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class Transistor
{
    // ...
}
```

<a name="binding-scoped"></a>
#### 绑定作用域单例

`scoped` 方法将类或接口绑定到容器中，使其在给定的 Laravel 请求 / 任务生命周期内只被解析一次。虽然该方法与 `singleton` 方法类似，但使用 `scoped` 方法注册的实例会在 Laravel 应用程序启动新的"生命周期"时被刷新，例如当 [Laravel Octane](/docs/{{version}}/octane) worker 处理新请求时，或当 Laravel [队列 worker](/docs/{{version}}/queues) 处理新任务时：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->scoped(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

你可以使用 `scopedIf` 方法，仅当给定类型尚未注册绑定时才注册作用域容器绑定：

```php
$this->app->scopedIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="scoped-attribute"></a>
#### 作用域属性

或者，你可以使用 `#[Scoped]` 属性标记接口或类，向容器表明它应在给定的 Laravel 请求 / 任务生命周期内只被解析一次：

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Scoped;

#[Scoped]
class Transistor
{
    // ...
}
```

<a name="binding-instances"></a>
#### 绑定实例

你还可以使用 `instance` 方法将现有的对象实例绑定到容器中。后续对容器的调用将始终返回该给定实例：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;

$service = new Transistor(new PodcastParser);

$this->app->instance(Transistor::class, $service);
```

<a name="binding-interfaces-to-implementations"></a>
### 将接口绑定到实现

服务容器一个非常强大的功能是能够将接口绑定到给定的实现。例如，假设我们有一个 `EventPusher` 接口和一个 `RedisEventPusher` 实现。一旦我们编写好该接口的 `RedisEventPusher` 实现，我们就可以像这样将其注册到服务容器中：

```php
use App\Contracts\EventPusher;
use App\Services\RedisEventPusher;

$this->app->bind(EventPusher::class, RedisEventPusher::class);
```

这条语句告诉容器，当类需要 `EventPusher` 的实现时，应注入 `RedisEventPusher`。现在我们可以在由容器解析的类的构造函数中类型提示 `EventPusher` 接口。请记住，Laravel 应用程序中的控制器、事件监听器、中间件以及其他各种类型的类始终使用容器解析：

```php
use App\Contracts\EventPusher;

/**
 * Create a new class instance.
 */
public function __construct(
    protected EventPusher $pusher,
) {}
```

<a name="bind-attribute"></a>
#### Bind 属性

Laravel 还提供了 `Bind` 属性以提供额外便利。你可以将此属性应用于任何接口，告诉 Laravel 每当请求该接口时应自动注入哪个实现。使用 `Bind` 属性时，无需在应用程序的服务提供者中执行任何额外的服务注册。

此外，可以在一个接口上放置多个 `Bind` 属性，以便为给定的一组环境配置应注入的不同实现：

```php
<?php

namespace App\Contracts;

use App\Services\FakeEventPusher;
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;

#[Bind(RedisEventPusher::class)]
#[Bind(FakeEventPusher::class, environments: ['local', 'testing'])]
interface EventPusher
{
    // ...
}
```

此外，还可以应用 [Singleton](#singleton-attribute) 和 [Scoped](#scoped-attribute) 属性来指明容器绑定应只解析一次还是每个请求 / 任务生命周期解析一次：

```php
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;
use Illuminate\Container\Attributes\Singleton;

#[Bind(RedisEventPusher::class)]
#[Singleton]
interface EventPusher
{
    // ...
}
```

对于依赖任意条件的绑定，你可以使用 `BindWhen` 属性。该闭包可以接收容器，并应在绑定应被应用时返回 `true`。`Bind` 和 `BindWhen` 属性按其声明的顺序进行求值：

```php
use App\Services\BetaEventPusher;
use Illuminate\Container\Attributes\BindWhen;
use Laravel\Pennant\Feature;

#[BindWhen(BetaEventPusher::class, static fn () => Feature::active('beta-events'))]
interface EventPusher
{
    // ...
}
```

> [!NOTE]
> `BindWhen` 属性需要 PHP 8.5 或更高版本。

<a name="contextual-binding"></a>
### 上下文绑定

有时你可能有两个类使用同一个接口，但希望向每个类注入不同的实现。例如，两个控制器可能依赖 `Illuminate\Contracts\Filesystem\Filesystem` [契约](/docs/{{version}}/contracts)的不同实现。Laravel 提供了一个简单、流畅的接口来定义这种行为：

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\UploadController;
use App\Http\Controllers\VideoController;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

$this->app->when(PhotoController::class)
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('local');
    });

$this->app->when([VideoController::class, UploadController::class])
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('s3');
    });
```

<a name="contextual-attributes"></a>
### 上下文属性

由于上下文绑定常用于注入驱动程序的实现或配置值，Laravel 提供了多种上下文绑定属性，允许你注入这些类型的值，而无需在服务提供者中手动定义上下文绑定。

例如，`Storage` 属性可用于注入特定的[存储磁盘](/docs/{{version}}/filesystem)：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Container\Attributes\Storage;
use Illuminate\Contracts\Filesystem\Filesystem;

class PhotoController extends Controller
{
    public function __construct(
        #[Storage('local')] protected Filesystem $filesystem
    ) {
        // ...
    }
}
```

除 `Storage` 属性外，Laravel 还提供 `Auth`、`Cache`、`Config`、`Context`、`DB`、`Give`、`Log`、`RequestAttribute`、`RouteParameter` 和 [Tag](#tagging) 属性：

```php
<?php

namespace App\Http\Controllers;

use App\Contracts\UserRepository;
use App\Models\Organization;
use App\Models\Photo;
use App\Repositories\DatabaseRepository;
use Illuminate\Container\Attributes\Auth;
use Illuminate\Container\Attributes\Cache;
use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Context;
use Illuminate\Container\Attributes\DB;
use Illuminate\Container\Attributes\Give;
use Illuminate\Container\Attributes\Log;
use Illuminate\Container\Attributes\RequestAttribute;
use Illuminate\Container\Attributes\RouteParameter;
use Illuminate\Container\Attributes\Tag;
use Illuminate\Contracts\Auth\Guard;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Connection;
use Psr\Log\LoggerInterface;

class PhotoController extends Controller
{
    public function __construct(
        #[Auth('web')] protected Guard $auth,
        #[Cache('redis')] protected Repository $cache,
        #[Config('app.timezone')] protected string $timezone,
        #[Context('uuid')] protected string $uuid,
        #[Context('ulid', hidden: true)] protected string $ulid,
        #[DB('mysql')] protected Connection $connection,
        #[Give(DatabaseRepository::class)] protected UserRepository $users,
        #[Log('daily')] protected LoggerInterface $log,
        #[RequestAttribute('organization')] protected Organization $organization,
        #[RouteParameter] protected Photo $photo,
        #[Tag('reports')] protected iterable $reports,
    ) {
        // ...
    }
}
```

`RouteParameter` 属性将解析与变量名匹配的路由参数。如有需要，你可以显式指定路由参数名称：`#[RouteParameter('photo')]`。

`RequestAttribute` 属性将解析当前请求的[属性包](https://symfony.com/doc/current/components/http_foundation.html#accessing-request-data)中指定键下存储的值：`#[RequestAttribute('organization')]`。

此外，Laravel 提供了 `CurrentUser` 属性，用于将当前已认证的用户注入到给定的路由或类中：

```php
use App\Models\User;
use Illuminate\Container\Attributes\CurrentUser;

Route::get('/user', function (#[CurrentUser] User $user) {
    return $user;
})->middleware('auth');
```

<a name="defining-custom-attributes"></a>
#### 定义自定义属性

你可以通过实现 `Illuminate\Contracts\Container\ContextualAttribute` 契约来创建自己的上下文属性。容器将调用你属性的 `resolve` 方法，该方法应解析出应注入到使用该属性的类中的值。在下面的示例中，我们将重新实现 Laravel 内置的 `Config` 属性：

```php
<?php

namespace App\Attributes;

use Attribute;
use Illuminate\Contracts\Container\Container;
use Illuminate\Contracts\Container\ContextualAttribute;
use ReflectionParameter;

#[Attribute(Attribute::TARGET_PARAMETER)]
class Config implements ContextualAttribute
{
    /**
     * Create a new attribute instance.
     */
    public function __construct(public string $key, public mixed $default = null)
    {
    }

    /**
     * Resolve the configuration value.
     *
     * @param  self  $attribute
     * @param  \Illuminate\Contracts\Container\Container  $container
     * @param  \ReflectionParameter  $parameter
     * @return mixed
     */
    public static function resolve(self $attribute, Container $container, ReflectionParameter $parameter)
    {
        return $container->make('config')->get($attribute->key, $attribute->default);
    }
}
```

<a name="binding-primitives"></a>
### 绑定原语

有时你可能有一个类接收一些注入的类，但也需要一个注入的原语值，例如整数。你可以轻松地使用上下文绑定来注入你的类可能需要的任何值：

```php
use App\Http\Controllers\UserController;

$this->app->when(UserController::class)
    ->needs('$variableName')
    ->give($value);
```

有时一个类可能依赖一个[已标记](#tagging)实例的数组。使用 `giveTagged` 方法，你可以轻松注入具有该标记的所有容器绑定：

```php
$this->app->when(ReportAggregator::class)
    ->needs('$reports')
    ->giveTagged('reports');
```

如果你需要从应用程序的某个配置文件中注入值，可以使用 `giveConfig` 方法：

```php
$this->app->when(ReportAggregator::class)
    ->needs('$timezone')
    ->giveConfig('app.timezone');
```

<a name="binding-typed-variadics"></a>
### 绑定带类型的可变参数

有时，你可能有一个类使用可变构造函数参数接收一个带类型对象的数组：

```php
<?php

use App\Models\Filter;
use App\Services\Logger;

class Firewall
{
    /**
     * The filter instances.
     *
     * @var array
     */
    protected $filters;

    /**
     * Create a new class instance.
     */
    public function __construct(
        protected Logger $logger,
        Filter ...$filters,
    ) {
        $this->filters = $filters;
    }
}
```

使用上下文绑定，你可以通过为 `give` 方法提供一个返回已解析 `Filter` 实例数组的闭包来解析此依赖：

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give(function (Application $app) {
          return [
              $app->make(NullFilter::class),
              $app->make(ProfanityFilter::class),
              $app->make(TooLongFilter::class),
          ];
    });
```

为方便起见，你也可以只提供一个类名数组，以便每当 `Firewall` 需要 `Filter` 实例时由容器解析：

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give([
        NullFilter::class,
        ProfanityFilter::class,
        TooLongFilter::class,
    ]);
```

<a name="variadic-tag-dependencies"></a>
#### 可变参数标记依赖

有时一个类可能有一个被类型提示为给定类的可变参数依赖（`Report ...$reports`）。使用 `needs` 和 `giveTagged` 方法，你可以轻松地为给定依赖注入带有该[标记](#tagging)的所有容器绑定：

```php
$this->app->when(ReportAggregator::class)
    ->needs(Report::class)
    ->giveTagged('reports');
```

<a name="tagging"></a>
### 标记

有时，你可能需要解析某个"类别"的所有绑定。例如，也许你正在构建一个报表分析器，它接收许多不同 `Report` 接口实现的数组。注册 `Report` 实现后，你可以使用 `tag` 方法为它们分配一个标记：

```php
$this->app->bind(CpuReport::class, function () {
    // ...
});

$this->app->bind(MemoryReport::class, function () {
    // ...
});

$this->app->tag([CpuReport::class, MemoryReport::class], 'reports');
```

一旦服务被标记，你就可以通过容器的 `tagged` 方法轻松解析它们全部：

```php
$this->app->bind(ReportAnalyzer::class, function (Application $app) {
    return new ReportAnalyzer($app->tagged('reports'));
});
```

<a name="extending-bindings"></a>
### 扩展绑定

`extend` 方法允许修改已解析的服务。例如，当服务被解析时，你可以运行额外的代码来装饰或配置该服务。`extend` 方法接受两个参数：你正在扩展的服务类，以及一个应返回修改后服务的闭包。该闭包接收正在解析的服务和容器实例：

```php
$this->app->extend(Service::class, function (Service $service, Application $app) {
    return new DecoratedService($service);
});
```

<a name="resolving"></a>
## 解析

<a name="the-make-method"></a>
### `make` 方法

你可以使用 `make` 方法从容器中解析类实例。`make` 方法接受你希望解析的类或接口的名称：

```php
use App\Services\Transistor;

$transistor = $this->app->make(Transistor::class);
```

如果你的类中有某些依赖无法通过容器解析，你可以将它们作为关联数组传递给 `makeWith` 方法来注入。例如，我们可以手动传递 `Transistor` 服务所需的 `$id` 构造函数参数：

```php
use App\Services\Transistor;

$transistor = $this->app->makeWith(Transistor::class, ['id' => 1]);
```

`bound` 方法可用于确定类或接口是否已在容器中被显式绑定：

```php
if ($this->app->bound(Transistor::class)) {
    // ...
}
```

如果你在服务提供者之外，代码中的某个位置无法访问 `$app` 变量，你可以使用 `App` [门面](/docs/{{version}}/facades)或 `app` [辅助函数](/docs/{{version}}/helpers#method-app)从容器中解析类实例：

```php
use App\Services\Transistor;
use Illuminate\Support\Facades\App;

$transistor = App::make(Transistor::class);

$transistor = app(Transistor::class);
```

如果你希望将 Laravel 容器实例本身注入到由容器解析的类中，你可以在该类的构造函数中类型提示 `Illuminate\Container\Container` 类：

```php
use Illuminate\Container\Container;

/**
 * Create a new class instance.
 */
public function __construct(
    protected Container $container,
) {}
```

<a name="automatic-injection"></a>
### 自动注入

或者，而且重要的是，你可以在由容器解析的类的构造函数中类型提示依赖，包括[控制器](/docs/{{version}}/controllers)、[事件监听器](/docs/{{version}}/events)、[中间件](/docs/{{version}}/middleware)等。此外，你还可以在[队列任务](/docs/{{version}}/queues)的 `handle` 方法中类型提示依赖。在实践中，你的大多数对象都应该以这种方式由容器解析。

例如，你可以在控制器的构造函数中类型提示由你的应用程序定义的服务。该服务将被自动解析并注入到类中：

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;

class PodcastController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Show information about the given podcast.
     */
    public function show(string $id): Podcast
    {
        return $this->apple->findPodcast($id);
    }
}
```

<a name="method-invocation-and-injection"></a>
## 方法调用与注入

有时你可能希望在对象实例上调用方法，同时允许容器自动注入该方法的依赖。例如，给定以下类：

```php
<?php

namespace App;

use App\Services\AppleMusic;

class PodcastStats
{
    /**
     * Generate a new podcast stats report.
     */
    public function generate(AppleMusic $apple): array
    {
        return [
            // ...
        ];
    }
}
```

你可以像这样通过容器调用 `generate` 方法：

```php
use App\PodcastStats;
use Illuminate\Support\Facades\App;

$stats = App::call([new PodcastStats, 'generate']);
```

`call` 方法接受任何 PHP 可调用对象。容器的 `call` 方法甚至可用于在自动注入闭包依赖的同时调用闭包：

```php
use App\Services\AppleMusic;
use Illuminate\Support\Facades\App;

$result = App::call(function (AppleMusic $apple) {
    // ...
});
```

<a name="container-events"></a>
## 容器事件

服务容器每次解析对象时都会触发一个事件。你可以使用 `resolving` 方法监听该事件：

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;

$this->app->resolving(Transistor::class, function (Transistor $transistor, Application $app) {
    // Called when container resolves objects of type "Transistor"...
});

$this->app->resolving(function (mixed $object, Application $app) {
    // Called when container resolves object of any type...
});
```

正如你所看到的，正在解析的对象将被传递给回调，允许你在对象交给其使用者之前在该对象上设置任何额外的属性。

<a name="rebinding"></a>
### 重新绑定

`rebinding` 方法允许你监听服务何时被重新绑定到容器，即在其初始绑定之后再次注册或被覆盖。当你需要在每次特定绑定更新时更新依赖或修改行为时，这很有用：

```php
use App\Contracts\PodcastPublisher;
use App\Services\SpotifyPublisher;
use App\Services\TransistorPublisher;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(PodcastPublisher::class, SpotifyPublisher::class);

$this->app->rebinding(
    PodcastPublisher::class,
    function (Application $app, PodcastPublisher $newInstance) {
        //
    },
);

// New binding will trigger rebinding closure...
$this->app->bind(PodcastPublisher::class, TransistorPublisher::class);
```

<a name="psr-11"></a>
## PSR-11

Laravel 的服务容器实现了 [PSR-11](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-11-container.md) 接口。因此，你可以类型提示 PSR-11 容器接口以获取 Laravel 容器的实例：

```php
use App\Services\Transistor;
use Psr\Container\ContainerInterface;

Route::get('/', function (ContainerInterface $container) {
    $service = $container->get(Transistor::class);

    // ...
});
```

如果给定的标识符无法解析，将抛出异常。如果该标识符从未绑定，异常将是 `Psr\Container\NotFoundExceptionInterface` 的实例。如果该标识符已绑定但无法解析，将抛出 `Psr\Container\ContainerExceptionInterface` 的实例。
