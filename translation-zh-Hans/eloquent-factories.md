# Eloquent：工厂

- [简介](#introduction)
- [定义模型工厂](#defining-model-factories)
    - [生成工厂](#generating-factories)
    - [工厂状态](#factory-states)
    - [工厂回调](#factory-callbacks)
- [使用工厂创建模型](#creating-models-using-factories)
    - [实例化模型](#instantiating-models)
    - [持久化模型](#persisting-models)
    - [序列](#sequences)
- [工厂关系](#factory-relationships)
    - [一对多关系](#has-many-relationships)
    - [BelongsTo 关系](#belongs-to-relationships)
    - [多对多关系](#many-to-many-relationships)
    - [多态关系](#polymorphic-relationships)
    - [在工厂中定义关系](#defining-relationships-within-factories)
    - [为关系复用现有模型](#recycling-an-existing-model-for-relationships)

<a name="introduction"></a>
## 简介

当测试您的应用程序或填充数据库时，您可能需要向数据库中插入少量记录。Laravel 允许您使用模型工厂为每个 [Eloquent 模型](/docs/{{version}}/eloquent) 定义一组默认属性，而无需手动指定每个列的值。

要查看如何编写工厂的示例，请查看您应用程序中的 `database/factories/UserFactory.php` 文件。此工厂包含在所有新的 Laravel 应用程序中，并包含以下工厂定义：

```php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * @extends \Illuminate\Database\Eloquent\Factories\Factory<\App\Models\User>
 */
class UserFactory extends Factory
{
    /**
     * The current password being used by the factory.
     */
    protected static ?string $password;

    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    /**
     * Indicate that the model's email address should be unverified.
     */
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

正如您所见，在最基本的形式中，工厂是继承 Laravel 基础工厂类并定义 `definition` 方法的类。`definition` 方法返回在使用该工厂创建模型时应应用的默认属性值集合。

通过 `fake` 辅助函数，工厂可以访问 [Faker](https://github.com/FakerPHP/Faker) PHP 库，它允许您方便地生成各种随机数据，用于测试和填充。

> [!NOTE]
> 您可以通过更新 `config/app.php` 配置文件中的 `faker_locale` 选项来更改应用程序的 Faker 区域设置。

<a name="defining-model-factories"></a>
## 定义模型工厂

<a name="generating-factories"></a>
### 生成工厂

要创建工厂，请执行 `make:factory` [Artisan 命令](/docs/{{version}}/artisan)：

```shell
php artisan make:factory PostFactory
```

新的工厂类将放置在您的 `database/factories` 目录中。

<a name="factory-and-model-discovery-conventions"></a>
#### 模型与工厂的发现约定

定义工厂后，您可以使用由 `Illuminate\Database\Eloquent\Factories\HasFactory` trait 提供给模型的静态 `factory` 方法，为该模型实例化一个工厂实例。

`HasFactory` trait 的 `factory` 方法将使用约定来确定分配给该 trait 的模型所对应的适当工厂。具体来说，该方法会在 `Database\Factories` 命名空间中查找类名与模型名称匹配并以 `Factory` 作为后缀的工厂。如果这些约定不适用于您的特定应用程序或工厂，您可以为模型添加 `UseFactory` 属性，以手动指定该模型的工厂：

```php
use Illuminate\Database\Eloquent\Attributes\UseFactory;
use Database\Factories\Administration\FlightFactory;

#[UseFactory(FlightFactory::class)]
class Flight extends Model
{
    // ...
}
```

或者，您可以覆盖模型上的 `newFactory` 方法，直接返回该模型对应工厂的实例：

```php
use Database\Factories\Administration\FlightFactory;

/**
 * Create a new factory instance for the model.
 */
protected static function newFactory()
{
    return FlightFactory::new();
}
```

然后，在相应的工厂上使用 `UseModel` 属性来指定模型：

```php
use App\Administration\Flight;
use Illuminate\Database\Eloquent\Factories\Attributes\UseModel;
use Illuminate\Database\Eloquent\Factories\Factory;

#[UseModel(Flight::class)]
class FlightFactory extends Factory
{
    // ...
}
```

<a name="factory-states"></a>
### 工厂状态

状态操作方法允许您定义可以以任意组合应用于模型工厂的离散修改。例如，您的 `Database\Factories\UserFactory` 工厂可能包含一个 `suspended` 状态方法，该方法会修改其某个默认属性值。

状态变换方法通常会调用 Laravel 基础工厂类提供的 `state` 方法。`state` 方法接受一个闭包，该闭包将接收为工厂定义的原始属性数组，并应返回一个要修改的属性数组：

```php
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    });
}
```

<a name="trashed-state"></a>
#### “Trashed”状态

如果您的 Eloquent 模型可以被[软删除](/docs/{{version}}/eloquent#soft-deleting)，您可以调用内置的 `trashed` 状态方法，以指示创建的模型应该已处于“软删除”状态。您无需手动定义 `trashed` 状态，因为它自动对所有工厂可用：

```php
use App\Models\User;

$user = User::factory()->trashed()->create();
```

<a name="factory-callbacks"></a>
### 工厂回调

工厂回调通过 `afterMaking` 和 `afterCreating` 方法注册，允许您在生成或创建模型之后执行额外的任务。您应该通过在工厂类上定义 `configure` 方法来注册这些回调。当工厂被实例化时，Laravel 会自动调用该方法：

```php
namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class UserFactory extends Factory
{
    /**
     * Configure the model factory.
     */
    public function configure(): static
    {
        return $this->afterMaking(function (User $user) {
            // ...
        })->afterCreating(function (User $user) {
            // ...
        });
    }

    // ...
}
```

您还可以在状态方法中注册工厂回调，以执行特定于给定状态的额外任务：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    })->afterMaking(function (User $user) {
        // ...
    })->afterCreating(function (User $user) {
        // ...
    });
}
```

<a name="creating-models-using-factories"></a>
## 使用工厂创建模型

<a name="instantiating-models"></a>
### 实例化模型

定义工厂后，您可以使用由 `Illuminate\Database\Eloquent\Factories\HasFactory` trait 提供给模型的静态 `factory` 方法，为该模型实例化一个工厂实例。让我们看几个创建模型的示例。首先，我们将使用 `make` 方法创建模型，而不将它们持久化到数据库：

```php
use App\Models\User;

$user = User::factory()->make();
```

您可以使用 `count` 方法创建包含多个模型的集合：

```php
$users = User::factory()->count(3)->make();
```

<a name="applying-states"></a>
#### 应用状态

您还可以将您的任何[状态](#factory-states)应用于模型。如果您想为模型应用多个状态变换，只需直接调用状态变换方法即可：

```php
$users = User::factory()->count(5)->suspended()->make();
```

<a name="overriding-attributes"></a>
#### 覆盖属性

如果您想覆盖模型的某些默认值，可以向 `make` 方法传递一个值数组。只有指定的属性会被替换，其余属性则保持工厂所指定的默认值：

```php
$user = User::factory()->make([
    'name' => 'Abigail Otwell',
]);
```

或者，可以直接在工厂实例上调用 `state` 方法，执行内联的状态变换：

```php
$user = User::factory()->state([
    'name' => 'Abigail Otwell',
])->make();
```

> [!NOTE]
> 使用工厂创建模型时，[批量赋值保护](/docs/{{version}}/eloquent#mass-assignment)会自动禁用。

<a name="persisting-models"></a>
### 持久化模型

`create` 方法实例化模型实例，并使用 Eloquent 的 `save` 方法将它们持久化到数据库：

```php
use App\Models\User;

// Create a single App\Models\User instance...
$user = User::factory()->create();

// Create three App\Models\User instances...
$users = User::factory()->count(3)->create();
```

您可以通过向 `create` 方法传递属性数组来覆盖工厂的默认模型属性：

```php
$user = User::factory()->create([
    'name' => 'Abigail',
]);
```

<a name="sequences"></a>
### 序列

有时，您可能希望为每个创建的模型交替设置某个模型属性的值。您可以通过将状态变换定义为序列来实现这一点。例如，您可能希望为每个创建的用户将 `admin` 列的值在 `Y` 和 `N` 之间交替：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        ['admin' => 'Y'],
        ['admin' => 'N'],
    ))
    ->create();
```

在此示例中，将创建五个 `admin` 值为 `Y` 的用户和五个 `admin` 值为 `N` 的用户。

如有必要，您可以将闭包作为序列值包含在内。每次序列需要新值时都会调用该闭包：

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['role' => UserRoles::all()->random()],
    ))
    ->create();
```

在序列闭包内，您可以访问注入到闭包中的序列实例上的 `$index` 属性。`$index` 属性包含目前为止对序列进行的迭代次数：

```php
$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['name' => 'Name '.$sequence->index],
    ))
    ->create();
```

为方便起见，也可以使用 `sequence` 方法应用序列，该方法在内部只是调用 `state` 方法。`sequence` 方法接受一个闭包或序列属性数组：

```php
$users = User::factory()
    ->count(2)
    ->sequence(
        ['name' => 'First User'],
        ['name' => 'Second User'],
    )
    ->create();
```

<a name="factory-relationships"></a>
## 工厂关系

<a name="has-many-relationships"></a>
### 一对多关系

接下来，让我们探索如何使用 Laravel 流畅的工厂方法构建 Eloquent 模型关系。首先，假设我们的应用程序有一个 `App\Models\User` 模型和一个 `App\Models\Post` 模型。同时，假设 `User` 模型定义了一个与 `Post` 的 `hasMany` 关系。我们可以使用 Laravel 工厂提供的 `has` 方法创建一个拥有三篇文章的用户。`has` 方法接受一个工厂实例：

```php
use App\Models\Post;
use App\Models\User;

$user = User::factory()
    ->has(Post::factory()->count(3))
    ->create();
```

按照约定，当向 `has` 方法传递 `Post` 模型时，Laravel 会假定 `User` 模型必须有一个定义该关系的 `posts` 方法。如有必要，您可以显式指定您想要操作的关系名称：

```php
$user = User::factory()
    ->has(Post::factory()->count(3), 'posts')
    ->create();
```

当然，您可以对相关模型执行状态操作。此外，如果您的状态变更需要访问父模型，您可以传递基于闭包的状态变换：

```php
$user = User::factory()
    ->has(
        Post::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['user_type' => $user->type];
            })
    )
    ->create();
```

<a name="has-many-relationships-using-magic-methods"></a>
#### 使用魔术方法

为方便起见，您可以使用 Laravel 的魔法工厂关系方法来构建关系。例如，以下示例将使用约定来确定应该通过 `User` 模型上的 `posts` 关系方法创建相关模型：

```php
$user = User::factory()
    ->hasPosts(3)
    ->create();
```

在使用魔法方法创建工厂关系时，您可以传递一个属性数组来覆盖相关模型上的属性：

```php
$user = User::factory()
    ->hasPosts(3, [
        'published' => false,
    ])
    ->create();
```

您还可以传递多个属性数组，以创建具有各自状态的相关模型。Laravel 将依次应用每个数组：

```php
$user = User::factory()
    ->hasPosts(
        ['title' => 'First Post'],
        ['title' => 'Second Post'],
        ['title' => 'Third Post'],
    )
    ->create();
```

如果您的状态变更需要访问父模型，您可以提供基于闭包的状态变换：

```php
$user = User::factory()
    ->hasPosts(3, function (array $attributes, User $user) {
        return ['user_type' => $user->type];
    })
    ->create();
```

<a name="belongs-to-relationships"></a>
### BelongsTo 关系

既然我们已经探索了如何使用工厂构建“has many”关系，现在让我们探索该关系的反向。可以使用 `for` 方法定义工厂创建的模型所归属的父模型。例如，我们可以创建三个属于同一个用户的 `App\Models\Post` 模型实例：

```php
use App\Models\Post;
use App\Models\User;

$posts = Post::factory()
    ->count(3)
    ->for(User::factory()->state([
        'name' => 'Jessica Archer',
    ]))
    ->create();
```

如果您已经有一个应关联到您正在创建的模型的父模型实例，可以将该模型实例传递给 `for` 方法：

```php
$user = User::factory()->create();

$posts = Post::factory()
    ->count(3)
    ->for($user)
    ->create();
```

<a name="belongs-to-relationships-using-magic-methods"></a>
#### 使用魔术方法

为方便起见，您可以使用 Laravel 的魔法工厂关系方法来定义“belongs to”关系。例如，以下示例将使用约定来确定这三篇文章应属于 `Post` 模型上的 `user` 关系：

```php
$posts = Post::factory()
    ->count(3)
    ->forUser([
        'name' => 'Jessica Archer',
    ])
    ->create();
```

<a name="many-to-many-relationships"></a>
### 多对多关系

与[一对多关系](#has-many-relationships)一样，可以使用 `has` 方法创建“多对多”关系：

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->has(Role::factory()->count(3))
    ->create();
```

<a name="pivot-table-attributes"></a>
#### 中间表属性

如果您需要定义应设置在连接模型的中间表上的属性，可以使用 `hasAttached` 方法。该方法接受一个中间表属性名称和值的数组作为其第二个参数：

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->hasAttached(
        Role::factory()->count(3),
        ['active' => true]
    )
    ->create();
```

如果您的状态变更需要访问相关模型，您可以提供基于闭包的状态变换：

```php
$user = User::factory()
    ->hasAttached(
        Role::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['name' => $user->name.' Role'];
            }),
        ['active' => true]
    )
    ->create();
```

您还可以传递一个由中间表数组组成的数组，为每个相关模型提供独立的中间表数据：

```php
$user = User::factory()
    ->hasAttached(
        Role::factory(),
        [
            ['active' => true],
            ['active' => false],
        ]
    )
    ->create();
```

如果您已经拥有想要附加到您正在创建的模型上的模型实例，可以将这些模型实例传递给 `hasAttached` 方法。在此示例中，同样的三个角色将被附加到全部三个用户：

```php
$roles = Role::factory()->count(3)->create();

$users = User::factory()
    ->count(3)
    ->hasAttached($roles, ['active' => true])
    ->create();
```

<a name="many-to-many-relationships-using-magic-methods"></a>
#### 使用魔术方法

为方便起见，您可以使用 Laravel 的魔法工厂关系方法来定义多对多关系。例如，以下示例将使用约定来确定应该通过 `User` 模型上的 `roles` 关系方法创建相关模型：

```php
$user = User::factory()
    ->hasRoles(1, [
        'name' => 'Editor'
    ])
    ->create();
```

<a name="polymorphic-relationships"></a>
### 多态关系

[多态关系](/docs/{{version}}/eloquent-relationships#polymorphic-relationships)也可以使用工厂创建。多态的“morph many”关系的创建方式与典型的“has many”关系相同。例如，如果 `App\Models\Post` 模型与 `App\Models\Comment` 模型具有 `morphMany` 关系：

```php
use App\Models\Post;

$post = Post::factory()->hasComments(3)->create();
```

<a name="morph-to-relationships"></a>
#### Morph To 关系

魔法方法不能用于创建 `morphTo` 关系。相反，必须直接使用 `for` 方法，并且必须显式提供关系的名称。例如，假设 `Comment` 模型有一个定义 `morphTo` 关系的 `commentable` 方法。在这种情况下，我们可以通过直接使用 `for` 方法，创建三条属于同一篇文章的评论：

```php
$comments = Comment::factory()->count(3)->for(
    Post::factory(), 'commentable'
)->create();
```

<a name="polymorphic-many-to-many-relationships"></a>
#### 多态多对多关系

多态的“多对多”（`morphToMany` / `morphedByMany`）关系可以像非多态的“多对多”关系一样创建：

```php
use App\Models\Tag;
use App\Models\Video;

$video = Video::factory()
    ->hasAttached(
        Tag::factory()->count(3),
        ['public' => true]
    )
    ->create();
```

当然，也可以使用魔术 `has` 方法来创建多态的“多对多”关系：

```php
$video = Video::factory()
    ->hasTags(3, ['public' => true])
    ->create();
```

<a name="defining-relationships-within-factories"></a>
### 在工厂中定义关系

要在模型工厂中定义关系，通常会将一个新的工厂实例分配给该关系的外键。这通常用于“反向”关系，例如 `belongsTo` 和 `morphTo` 关系。例如，如果您希望在创建文章时创建一个新用户，可以像下面这样做：

```php
use App\Models\User;

/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

如果关系的列依赖于定义它的工厂，您可以为属性分配一个闭包。该闭包将接收工厂求值后的属性数组：

```php
/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'user_type' => function (array $attributes) {
            return User::find($attributes['user_id'])->type;
        },
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

<a name="recycling-an-existing-model-for-relationships"></a>
### 为关系复用现有模型

如果您有多个模型与另一个模型共享同一个关系，可以使用 `recycle` 方法，确保工厂创建的所有关系都复用同一个相关模型实例。

例如，假设您有 `Airline`、`Flight` 和 `Ticket` 模型，其中机票属于一个航空公司和一趟航班，而航班也属于一个航空公司。在创建机票时，您可能希望机票和航班使用同一个航空公司，因此可以将一个航空公司实例传递给 `recycle` 方法：

```php
Ticket::factory()
    ->recycle(Airline::factory()->create())
    ->create();
```

如果您有属于同一个用户或团队的模型，您可能会发现 `recycle` 方法特别有用。

`recycle` 方法还接受现有模型的集合。当向 `recycle` 方法提供集合时，工厂在需要该类型的模型时将从集合中随机选择一个模型：

```php
Ticket::factory()
    ->recycle($airlines)
    ->create();
```
