# 模拟

- [介绍](#introduction)
- [模拟对象](#mocking-objects)
- [模拟门面](#mocking-facades)
    - [门面间谍](#facade-spies)
- [与时间交互](#interacting-with-time)

<a name="introduction"></a>
## 介绍

在测试 Laravel 应用程序时，您可能希望“模拟”应用程序的某些方面，使它们在给定测试期间不会实际执行。例如，在测试一个分发事件的控制器时，您可能希望模拟事件监听器，使其在测试期间不会实际执行。这样，您就可以只测试控制器的 HTTP 响应，而不必担心事件监听器的执行，因为事件监听器可以在它们自己的测试用例中进行测试。

Laravel 开箱即用地提供了用于模拟事件、任务和其他门面的有用方法。这些辅助函数主要是在 Mockery 之上提供的一层便捷封装，使您不必手动进行复杂的 Mockery 方法调用。

<a name="mocking-objects"></a>
## 模拟对象

当模拟一个将通过 Laravel 的[服务容器](/docs/{{version}}/container)注入到您应用程序中的对象时，您需要以 `instance` 绑定的形式将模拟实例绑定到容器中。这会指示容器使用您对该对象的模拟实例，而不是自行构造该对象：

```php tab=Pest
use App\Service;
use Mockery;
use Mockery\MockInterface;

test('something can be mocked', function () {
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
});
```

```php tab=PHPUnit
use App\Service;
use Mockery;
use Mockery\MockInterface;

public function test_something_can_be_mocked(): void
{
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
}
```

为了让这更加便捷，您可以使用 Laravel 基础测试用例类提供的 `mock` 方法。例如，以下示例与上面的示例等效：

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->mock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

当您只需要模拟对象的少数几个方法时，可以使用 `partialMock` 方法。未被模拟的方法在被调用时会正常执行：

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->partialMock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

同样，如果您想对一个对象[使用间谍](http://docs.mockery.io/en/latest/reference/spies.html)，Laravel 的基础测试用例类提供了一个 `spy` 方法，作为 `Mockery::spy` 方法的便捷封装。间谍与模拟类似；不过，间谍会记录它与被测代码之间的任何交互，使您能够在代码执行后做出断言：

```php
use App\Service;

$spy = $this->spy(Service::class);

// ...

$spy->shouldHaveReceived('process');
```

<a name="mocking-facades"></a>
## 模拟门面

与传统的静态方法调用不同，[门面](/docs/{{version}}/facades)（包括[实时门面](/docs/{{version}}/facades#real-time-facades)）是可以被模拟的。与传统的静态方法相比，这带来了巨大的优势，并且赋予您与使用传统依赖注入时相同的可测试性。在测试时，您常常可能希望模拟某个控制器中对 Laravel 门面的调用。例如，考虑以下控制器动作：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Retrieve a list of all users of the application.
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

我们可以模拟对 `Cache` 门面的调用，方法是使用 `expects` 方法，它会返回一个 [Mockery](https://github.com/padraic/mockery) 模拟实例。由于门面实际上是由 Laravel [服务容器](/docs/{{version}}/container)解析和管理的，因此它们比典型的静态类具有高得多的可测试性。例如，让我们来模拟对 `Cache` 门面的 `get` 方法的调用：

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('get index', function () {
    Cache::expects('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/users');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class UserControllerTest extends TestCase
{
    public function test_get_index(): void
    {
        Cache::expects('get')
            ->with('key')
            ->andReturn('value');

        $response = $this->get('/users');

        // ...
    }
}
```

> [!WARNING]
> 您不应该模拟 `Request` 门面。相反，在运行测试时，应将所需的输入传递给 [HTTP 测试方法](/docs/{{version}}/http-tests)，例如 `get` 和 `post`。同样，与其模拟 `Config` 门面，不如在测试中调用 `Config::set` 方法。

<a name="facade-spies"></a>
### 门面间谍

如果您想对一个门面[使用间谍](http://docs.mockery.io/en/latest/reference/spies.html)，可以在相应的门面上调用 `spy` 方法。间谍与模拟类似；不过，间谍会记录它与被测代码之间的任何交互，使您能够在代码执行后做出断言：

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('values are stored in cache', function () {
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

public function test_values_are_stored_in_cache(): void
{
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
}
```

<a name="interacting-with-time"></a>
## 与时间交互

在测试时，您有时可能需要修改由 `now` 或 `Illuminate\Support\Carbon::now()` 等辅助函数返回的时间。幸运的是，Laravel 的基础功能测试类包含了允许您操纵当前时间的辅助函数：

```php tab=Pest
test('time can be manipulated', function () {
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
});
```

```php tab=PHPUnit
public function test_time_can_be_manipulated(): void
{
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
}
```

您还可以向各种时间旅行方法提供一个闭包。闭包被调用时，时间将冻结在指定的时刻。一旦闭包执行完毕，时间将恢复正常流逝：

```php
$this->travel(5)->days(function () {
    // Test something five days into the future...
});

$this->travelTo(now()->minus(days: 10), function () {
    // Test something during a given moment...
});
```

`freezeTime` 方法可用于冻结当前时间。类似地，`freezeSecond` 方法会冻结当前时间，但会将其固定在当前秒的开始时刻：

```php
use Illuminate\Support\Carbon;

// Freeze time and resume normal time after executing closure...
$this->freezeTime(function (Carbon $time) {
    // ...
});

// Freeze time at the current second and resume normal time after executing closure...
$this->freezeSecond(function (Carbon $time) {
    // ...
});
```

正如您所料，上述讨论的所有方法主要用于测试对时间敏感的应用程序行为，例如在讨论论坛中锁定不活跃的帖子：

```php tab=Pest
use App\Models\Thread;

test('forum threads lock after one week of inactivity', function () {
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    expect($thread->isLockedByInactivity())->toBeTrue();
});
```

```php tab=PHPUnit
use App\Models\Thread;

public function test_forum_threads_lock_after_one_week_of_inactivity()
{
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    $this->assertTrue($thread->isLockedByInactivity());
}
```
