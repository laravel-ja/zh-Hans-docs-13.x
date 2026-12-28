# 数据库测试

- [介绍](#introduction)
    - [每次测试后重置数据库](#resetting-the-database-after-each-test)
- [模型工厂](#model-factories)
- [运行填充器](#running-seeders)
- [可用的断言](#available-assertions)

<a name="introduction"></a>
## 介绍

Laravel 提供了各种有用的工具和断言，让测试由数据库驱动的应用程序变得更加容易。此外，Laravel 的模型工厂和填充器使你能够毫不费力地使用应用程序的 Eloquent 模型和关系创建测试数据库记录。我们将在以下文档中讨论所有这些强大的功能。

<a name="resetting-the-database-after-each-test"></a>
### 每次测试后重置数据库

在继续深入之前，让我们先讨论如何在每次测试后重置数据库，以免上一次测试的数据干扰后续测试。Laravel 自带的 `Illuminate\Foundation\Testing\RefreshDatabase` trait 会为你处理这一点。只需在你的测试类上使用该 trait：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('basic example', function () {
    $response = $this->get('/');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get('/');

        // ...
    }
}
```

如果你的 schema 是最新的，`Illuminate\Foundation\Testing\RefreshDatabase` trait 不会迁移你的数据库。相反，它只会在数据库事务中执行测试。因此，未使用该 trait 的测试用例添加到数据库中的任何记录可能仍然存在于数据库中。

如果你想完全重置数据库，可以改用 `Illuminate\Foundation\Testing\DatabaseMigrations` 或 `Illuminate\Foundation\Testing\DatabaseTruncation` trait。然而，这两种选项都比 `RefreshDatabase` trait 慢得多。

<a name="model-factories"></a>
## 模型工厂

在测试时，你可能需要在执行测试之前向数据库插入几条记录。在创建这些测试数据时，Laravel 允许你使用[模型工厂](/docs/{{version}}/eloquent-factories)为每个 [Eloquent 模型](/docs/{{version}}/eloquent) 定义一组默认属性，而不必手动指定每一列的值。

要了解有关创建和使用模型工厂来创建模型的更多信息，请查阅完整的[模型工厂文档](/docs/{{version}}/eloquent-factories)。一旦你定义了模型工厂，就可以在测试中使用该工厂来创建模型：

```php tab=Pest
use App\Models\User;

test('models can be instantiated', function () {
    $user = User::factory()->create();

    // ...
});
```

```php tab=PHPUnit
use App\Models\User;

public function test_models_can_be_instantiated(): void
{
    $user = User::factory()->create();

    // ...
}
```

<a name="running-seeders"></a>
## 运行填充器

如果你想在功能测试期间使用[数据库填充器](/docs/{{version}}/seeding)来填充数据库，可以调用 `seed` 方法。默认情况下，`seed` 方法将执行 `DatabaseSeeder`，它应该会执行你的所有其他填充器。或者，你可以向 `seed` 方法传递特定的填充器类名：

```php tab=Pest
<?php

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('orders can be created', function () {
    // Run the DatabaseSeeder...
    $this->seed();

    // Run a specific seeder...
    $this->seed(OrderStatusSeeder::class);

    // ...

    // Run an array of specific seeders...
    $this->seed([
        OrderStatusSeeder::class,
        TransactionStatusSeeder::class,
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test creating a new order.
     */
    public function test_orders_can_be_created(): void
    {
        // Run the DatabaseSeeder...
        $this->seed();

        // Run a specific seeder...
        $this->seed(OrderStatusSeeder::class);

        // ...

        // Run an array of specific seeders...
        $this->seed([
            OrderStatusSeeder::class,
            TransactionStatusSeeder::class,
            // ...
        ]);
    }
}
```

或者，你可以指示 Laravel 在每个使用 `RefreshDatabase` trait 的测试之前自动填充数据库。你可以通过向基本测试类添加 `Seed` 属性来实现这一点：

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\Attributes\Seed;
use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

#[Seed]
abstract class TestCase extends BaseTestCase
{
}
```

当 `Seed` 属性存在时，每个使用 `RefreshDatabase` trait 的测试在运行前都会执行 `Database\Seeders\DatabaseSeeder` 类。但是，你可以通过在测试类上使用 `Seeder` 属性来指定应当执行的特定填充器：

```php
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Illuminate\Foundation\Testing\Attributes\Seeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

#[Seeder(OrderStatusSeeder::class)]
class OrderTest extends TestCase
{
    use RefreshDatabase;

    // ...
}
```

<a name="available-assertions"></a>
## 可用的断言

Laravel 为你的 [Pest](https://pestphp.com) 或 [PHPUnit](https://phpunit.de) 功能测试提供了若干数据库断言。我们将在下面讨论这些断言中的每一个。

<a name="assert-database-count"></a>
#### assertDatabaseCount

断言数据库中的表包含给定数量的记录：

```php
$this->assertDatabaseCount('users', 5);
```

你也可以传递一个包含各表及其预期记录数的数组，一次性断言多个表的计数。可以使用模型类名来代替表名：

```php
$this->assertDatabaseCount([
    'users' => 5,
    Post::class => 10,
]);
```

<a name="assert-database-empty"></a>
#### assertDatabaseEmpty

断言数据库中的表不包含任何记录：

```php
$this->assertDatabaseEmpty('users');
```

<a name="assert-database-has"></a>
#### assertDatabaseHas

断言数据库中的表包含与给定键 / 值查询约束匹配的记录：

```php
$this->assertDatabaseHas('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-database-missing"></a>
#### assertDatabaseMissing

断言数据库中的表不包含与给定键 / 值查询约束匹配的记录：

```php
$this->assertDatabaseMissing('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-deleted"></a>
#### assertSoftDeleted

`assertSoftDeleted` 方法可用于断言给定的 Eloquent 模型已被“软删除”：

```php
$this->assertSoftDeleted($user);
```

<a name="assert-not-deleted"></a>
#### assertNotSoftDeleted

`assertNotSoftDeleted` 方法可用于断言给定的 Eloquent 模型尚未被“软删除”：

```php
$this->assertNotSoftDeleted($user);
```

<a name="assert-model-exists"></a>
#### assertModelExists

断言给定模型或模型集合存在于数据库中：

```php
use App\Models\User;

$user = User::factory()->create();

$this->assertModelExists($user);
```

<a name="assert-model-missing"></a>
#### assertModelMissing

断言给定模型或模型集合不存在于数据库中：

```php
use App\Models\User;

$user = User::factory()->create();

$user->delete();

$this->assertModelMissing($user);
```

<a name="expects-database-query-count"></a>
#### expectsDatabaseQueryCount

`expectsDatabaseQueryCount` 方法可以在测试开始时调用，用于指定你在测试期间预期运行的数据库查询总数。如果实际执行的查询数量与该预期不完全匹配，测试将会失败：

```php
$this->expectsDatabaseQueryCount(5);

// Test...
```
