# Eloquent：关系

- [简介](#introduction)
- [定义关系](#defining-relationships)
    - [一对一 / hasOne](#one-to-one)
    - [一对多 / hasMany](#one-to-many)
    - [一对多（反向）/ belongsTo](#one-to-many-inverse)
    - [多个中的一个](#has-one-of-many)
    - [远程一对一](#has-one-through)
    - [远程一对多](#has-many-through)
- [作用域关系](#scoped-relationships)
- [多对多关系](#many-to-many)
    - [获取中间表列](#retrieving-intermediate-table-columns)
    - [通过中间表列过滤查询](#filtering-queries-via-intermediate-table-columns)
    - [通过中间表列排序查询](#ordering-queries-via-intermediate-table-columns)
    - [定义自定义中间表模型](#defining-custom-intermediate-table-models)
        - [自动填充 pivot 关系](#automatically-hydrating-pivot-relationships)
- [多态关系](#polymorphic-relationships)
    - [一对一](#one-to-one-polymorphic-relations)
    - [一对多](#one-to-many-polymorphic-relations)
    - [多个中的一个](#one-of-many-polymorphic-relations)
    - [多对多](#many-to-many-polymorphic-relations)
    - [自定义多态类型](#custom-polymorphic-types)
- [动态关系](#dynamic-relationships)
- [查询关系](#querying-relations)
    - [关系方法与动态属性](#relationship-methods-vs-dynamic-properties)
    - [查询关系是否存在](#querying-relationship-existence)
    - [查询关系是否不存在](#querying-relationship-absence)
    - [查询 Morph To 关系](#querying-morph-to-relationships)
- [聚合关联模型](#aggregating-related-models)
    - [统计关联模型数量](#counting-related-models)
    - [其他聚合函数](#other-aggregate-functions)
    - [统计 Morph To 关系上的关联模型数量](#counting-related-models-on-morph-to-relationships)
- [预加载](#eager-loading)
    - [约束预加载](#constraining-eager-loads)
    - [延迟预加载](#lazy-eager-loading)
    - [自动预加载](#automatic-eager-loading)
    - [防止延迟加载](#preventing-lazy-loading)
- [插入和更新关联模型](#inserting-and-updating-related-models)
    - [`save` 方法](#the-save-method)
    - [`create` 方法](#the-create-method)
    - [Belongs To 关系](#updating-belongs-to-relationships)
    - [多对多关系](#updating-many-to-many-relationships)
- [更新父模型时间戳](#touching-parent-timestamps)

<a name="introduction"></a>
## 简介

数据库表之间通常相互关联。例如，一篇博客文章可能有多条评论，或者一个订单可能与下订单的用户相关联。Eloquent 使得管理和处理这些关系变得简单，并支持多种常见关系：

<div class="content-list" markdown="1">

- [一对一](#one-to-one)
- [一对多](#one-to-many)
- [多对多](#many-to-many)
- [远程一对一](#has-one-through)
- [远程一对多](#has-many-through)
- [一对一（多态）](#one-to-one-polymorphic-relations)
- [一对多（多态）](#one-to-many-polymorphic-relations)
- [多对多（多态）](#many-to-many-polymorphic-relations)

</div>

<a name="defining-relationships"></a>
## 定义关系

Eloquent 关系被定义为 Eloquent 模型类上的方法。由于关系同时也可以作为功能强大的[查询构建器](/docs/{{version}}/queries)，将关系定义为方法可以提供强大的方法链式调用和查询能力。例如，我们可以在这个 `posts` 关系上链式添加额外的查询约束：

```php
$user->posts()->where('active', 1)->get();
```

但是，在深入使用关系之前，让我们先学习如何定义 Eloquent 支持的每种关系类型。

<a name="one-to-one"></a>
### 一对一 / hasOne

一对一关系是一种非常基础的数据库关系。例如，一个 `User` 模型可能关联一个 `Phone` 模型。要定义这种关系，我们将在 `User` 模型上放置一个 `phone` 方法。`phone` 方法应调用 `hasOne` 方法并返回其结果。`hasOne` 方法通过模型的 `Illuminate\Database\Eloquent\Model` 基类提供给你的模型使用：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOne;

class User extends Model
{
    /**
     * Get the phone associated with the user.
     */
    public function phone(): HasOne
    {
        return $this->hasOne(Phone::class);
    }
}
```

传递给 `hasOne` 方法的第一个参数是关联模型类的名称。一旦定义了关系，我们就可以使用 Eloquent 的动态属性来获取关联记录。动态属性允许你像访问模型上定义的属性一样访问关系方法：

```php
$phone = User::find(1)->phone;
```

Eloquent 根据父模型的名称确定关系的外键。在本例中，`Phone` 模型会自动假定具有 `user_id` 外键。如果你希望覆盖此约定，可以向 `hasOne` 方法传递第二个参数：

```php
return $this->hasOne(Phone::class, 'foreign_key');
```

此外，Eloquent 假定外键的值应与父模型的主键列相匹配。换句话说，Eloquent 会在 `Phone` 记录的 `user_id` 列中查找该用户的 `id` 列的值。如果你希望关系使用 `id` 或模型主键之外的主键值，可以向 `hasOne` 方法传递第三个参数：

```php
return $this->hasOne(Phone::class, 'foreign_key', 'local_key');
```

<a name="one-to-one-defining-the-inverse-of-the-relationship"></a>
#### 定义关系的反向

因此，我们可以从 `User` 模型访问 `Phone` 模型。接下来，让我们在 `Phone` 模型上定义一个关系，使我们能够访问拥有该电话的用户。我们可以使用 `belongsTo` 方法定义 `hasOne` 关系的反向：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Phone extends Model
{
    /**
     * Get the user that owns the phone.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

调用 `user` 方法时，Eloquent 会尝试查找一个 `User` 模型，其 `id` 与 `Phone` 模型上的 `user_id` 列相匹配。

Eloquent 通过检查关系方法的名称并在方法名后追加 `_id` 来确定外键名称。因此，在本例中，Eloquent 假定 `Phone` 模型具有 `user_id` 列。但是，如果 `Phone` 模型上的外键不是 `user_id`，你可以将自定义键名作为第二个参数传递给 `belongsTo` 方法：

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key');
}
```

如果父模型不使用 `id` 作为主键，或者你希望使用不同的列来查找关联模型，可以向 `belongsTo` 方法传递第三个参数，指定父表的自定义键：

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key', 'owner_key');
}
```

<a name="one-to-many"></a>
### 一对多 / hasMany

一对多关系用于定义单个模型作为一个或多个子模型的父模型的关系。例如，一篇博客文章可以有无限多条评论。像所有其他 Eloquent 关系一样，一对多关系通过在 Eloquent 模型上定义方法来实现：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Get the comments for the blog post.
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

请记住，Eloquent 会自动确定 `Comment` 模型的适当外键列。按照惯例，Eloquent 会取父模型的“蛇形命名”形式并在其后追加 `_id`。因此，在本例中，Eloquent 假定 `Comment` 模型上的外键列是 `post_id`。

一旦定义了关系方法，我们就可以通过访问 `comments` 属性来访问关联评论的[集合](/docs/{{version}}/eloquent-collections)。请记住，由于 Eloquent 提供了“动态关系属性”，我们可以像访问模型上定义的属性一样访问关系方法：

```php
use App\Models\Post;

$comments = Post::find(1)->comments;

foreach ($comments as $comment) {
    // ...
}
```

由于所有关系也可以作为查询构建器使用，你可以通过调用 `comments` 方法并继续在查询上链式添加条件，从而为关系查询添加更多约束：

```php
$comment = Post::find(1)->comments()
    ->where('title', 'foo')
    ->first();
```

与 `hasOne` 方法类似，你也可以通过向 `hasMany` 方法传递额外参数来覆盖外键和本地键：

```php
return $this->hasMany(Comment::class, 'foreign_key');

return $this->hasMany(Comment::class, 'foreign_key', 'local_key');
```

<a name="automatically-hydrating-parent-models-on-children"></a>
#### 自动在子模型上填充父模型

即使使用 Eloquent 预加载，在遍历子模型的同时尝试从子模型访问父模型时，仍可能出现“N + 1”查询问题：

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->post->title;
    }
}
```

在上面的示例中，引入了“N + 1”查询问题，因为尽管为每个 `Post` 模型都预加载了评论，但 Eloquent 不会自动在每个子 `Comment` 模型上填充父 `Post` 模型。

如果你希望 Eloquent 自动将父模型填充到子模型上，可以在定义 `hasMany` 关系时调用 `chaperone` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Get the comments for the blog post.
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class)->chaperone();
    }
}
```

或者，如果你希望在运行时选择启用自动父模型填充，可以在预加载关系时调用 `chaperone` 方法：

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-to-many-inverse"></a>
### 一对多（反向）/ belongsTo

现在我们可以访问文章的所有评论了，接下来让我们定义一个关系，使评论能够访问其父文章。要定义 `hasMany` 关系的反向，请在子模型上定义一个调用 `belongsTo` 方法的关系方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Comment extends Model
{
    /**
     * Get the post that owns the comment.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

一旦定义了关系，我们就可以通过访问 `post`“动态关系属性”来获取评论的父文章：

```php
use App\Models\Comment;

$comment = Comment::find(1);

return $comment->post->title;
```

在上面的示例中，Eloquent 会尝试查找一个 `Post` 模型，其 `id` 与 `Comment` 模型上的 `post_id` 列相匹配。

Eloquent 通过检查关系方法的名称并在方法名后追加 `_` 再加上父模型主键列的名称来确定默认外键名称。因此，在本例中，Eloquent 假定 `comments` 表上 `Post` 模型的外键是 `post_id`。

但是，如果你关系的外键不遵循这些约定，你可以将自定义的外键名作为第二个参数传递给 `belongsTo` 方法：

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key');
}
```

如果你的父模型不使用 `id` 作为主键，或者你希望使用不同的列来查找关联模型，可以向 `belongsTo` 方法传递第三个参数，指定父表的自定义键：

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key', 'owner_key');
}
```

<a name="default-models"></a>
#### 默认模型

`belongsTo`、`hasOne`、`hasOneThrough` 和 `morphOne` 关系允许你定义一个默认模型，当给定关系为 `null` 时将返回该模型。此模式通常称为[空对象模式](https://en.wikipedia.org/wiki/Null_Object_pattern)，可以帮助消除代码中的条件检查。在以下示例中，如果 `Post` 模型没有关联用户，`user` 关系将返回一个空的 `App\Models\User` 模型：

```php
/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault();
}
```

要为默认模型填充属性，你可以将数组或闭包传递给 `withDefault` 方法：

```php
/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault([
        'name' => 'Guest Author',
    ]);
}

/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault(function (User $user, Post $post) {
        $user->name = 'Guest Author';
    });
}
```

<a name="querying-belongs-to-relationships"></a>
#### 查询 Belongs To 关系

在查询“belongs to”关系的子模型时，你可以手动构建 `where` 子句来获取相应的 Eloquent 模型：

```php
use App\Models\Post;

$posts = Post::where('user_id', $user->id)->get();
```

不过，你可能会发现使用 `whereBelongsTo` 方法更方便，它会自动为给定模型确定适当的关系和外键：

```php
$posts = Post::whereBelongsTo($user)->get();
```

你还可以向 `whereBelongsTo` 方法提供一个[集合](/docs/{{version}}/eloquent-collections)实例。这样做时，Laravel 将检索属于该集合中任何父模型的模型：

```php
$users = User::where('vip', true)->get();

$posts = Post::whereBelongsTo($users)->get();
```

默认情况下，Laravel 会根据模型的类名确定与给定模型关联的关系；不过，你可以将关系名称作为第二个参数提供给 `whereBelongsTo` 方法，从而手动指定它：

```php
$posts = Post::whereBelongsTo($user, 'author')->get();
```

<a name="has-one-of-many"></a>
### 多个中的一个

有时一个模型可能有许多关联模型，但你希望轻松获取该关系中“最新”或“最旧的”关联模型。例如，一个 `User` 模型可能与许多 `Order` 模型关联，但你想定义一种便捷的方式来操作用户最近下的订单。你可以将 `hasOne` 关系类型与 `ofMany` 方法结合使用来实现这一点：

```php
/**
 * Get the user's most recent order.
 */
public function latestOrder(): HasOne
{
    return $this->hasOne(Order::class)->latestOfMany();
}
```

同样，你可以定义一个方法来获取关系中“最旧的”或第一个关联模型：

```php
/**
 * Get the user's oldest order.
 */
public function oldestOrder(): HasOne
{
    return $this->hasOne(Order::class)->oldestOfMany();
}
```

默认情况下，`latestOfMany` 和 `oldestOfMany` 方法将根据模型的主键（该主键必须可排序）获取最新或最旧的关联模型。不过，有时你可能希望使用不同的排序条件从较大的关系中获取单个模型。

例如，使用 `ofMany` 方法，你可以获取用户最昂贵的订单。`ofMany` 方法接受可排序列作为第一个参数，以及在查询关联模型时要应用的聚合函数（`min` 或 `max`）：

```php
/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'max');
}
```

> [!WARNING]
> 由于 PostgreSQL 不支持对 UUID 列执行 `MAX` 函数，目前无法将多个中的一个关系与 PostgreSQL UUID 列结合使用。

<a name="converting-many-relationships-to-has-one-relationships"></a>
#### 将“多个”关系转换为 hasOne 关系

通常，当使用 `latestOfMany`、`oldestOfMany` 或 `ofMany` 方法获取单个模型时，你已经为同一个模型定义了“一对多”关系。为方便起见，Laravel 允许你在该关系上调用 `one` 方法，轻松地将此关系转换为“一对一”关系：

```php
/**
 * Get the user's orders.
 */
public function orders(): HasMany
{
    return $this->hasMany(Order::class);
}

/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->orders()->one()->ofMany('price', 'max');
}
```

你还可以使用 `one` 方法将 `HasManyThrough` 关系转换为 `HasOneThrough` 关系：

```php
public function latestDeployment(): HasOneThrough
{
    return $this->deployments()->one()->latestOfMany();
}
```

<a name="advanced-has-one-of-many-relationships"></a>
#### 高级的多个中的一个关系

可以构造更高级的“多个中的一个”关系。例如，一个 `Product` 模型可能有许多关联的 `Price` 模型，即使发布了新定价，这些模型仍保留在系统中。此外，产品的新定价数据可以通过 `published_at` 列提前发布，以便在未来某个日期生效。

因此，总而言之，我们需要获取已发布的最新定价，且发布日期不在未来。此外，如果两个价格的发布日期相同，我们将优先选择 ID 最大的价格。为了做到这一点，我们必须向 `ofMany` 方法传递一个数组，其中包含决定最新价格的可排序列。此外，还将向 `ofMany` 方法提供闭包作为第二个参数。该闭包负责向关系查询添加额外的发布日期约束：

```php
/**
 * Get the current pricing for the product.
 */
public function currentPricing(): HasOne
{
    return $this->hasOne(Price::class)->ofMany([
        'published_at' => 'max',
        'id' => 'max',
    ], function (Builder $query) {
        $query->where('published_at', '<', now());
    });
}
```

<a name="has-one-through"></a>
### 远程一对一

“远程一对一”关系定义了与另一个模型的一对一关系。但是，该关系表明声明模型可以通过_经由_第三个模型来与另一个模型的一个实例相匹配。

例如，在一个车辆维修店应用程序中，每个 `Mechanic` 模型可能关联一个 `Car` 模型，每个 `Car` 模型可能关联一个 `Owner` 模型。虽然技工和车主在数据库中没有直接关系，但技工可以_经由_ `Car` 模型访问车主。让我们看一下定义此关系所需的表：

```text
mechanics
    id - integer
    name - string

cars
    id - integer
    model - string
    mechanic_id - integer

owners
    id - integer
    name - string
    car_id - integer
```

现在我们已经检查了关系的表结构，让我们在 `Mechanic` 模型上定义关系：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOneThrough;

class Mechanic extends Model
{
    /**
     * Get the car's owner.
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(Owner::class, Car::class);
    }
}
```

传递给 `hasOneThrough` 方法的第一个参数是我们希望访问的最终模型名称，而第二个参数是中间模型的名称。

或者，如果关系涉及的所有模型上已经定义了相关关系，你可以通过调用 `through` 方法并提供这些关系的名称，以流畅的方式定义“远程一对一”关系。例如，如果 `Mechanic` 模型有一个 `cars` 关系，而 `Car` 模型有一个 `owner` 关系，你可以这样定义连接技工和车主的“远程一对一”关系：

```php
// String based syntax...
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-one-through-key-conventions"></a>
#### 键约定

执行关系查询时将使用 Eloquent 的典型外键约定。如果你想自定义关系的键，可以将其作为第三个和第四个参数传递给 `hasOneThrough` 方法。第三个参数是中间模型上的外键名称。第四个参数是最终模型上的外键名称。第五个参数是本地键，而第六个参数是中间模型的本地键：

```php
class Mechanic extends Model
{
    /**
     * Get the car's owner.
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(
            Owner::class,
            Car::class,
            'mechanic_id', // Foreign key on the cars table...
            'car_id', // Foreign key on the owners table...
            'id', // Local key on the mechanics table...
            'id' // Local key on the cars table...
        );
    }
}
```

或者，如前所述，如果关系涉及的所有模型上已经定义了相关关系，你可以通过调用 `through` 方法并提供这些关系的名称，以流畅的方式定义“远程一对一”关系。这种方法的优势在于可以重用现有关系上已定义的键约定：

```php
// String based syntax...
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-many-through"></a>
### 远程一对多

“远程一对多”关系提供了一种便捷的方式来通过中间关系访问较远的关系。例如，假设我们正在构建一个类似 [Laravel Cloud](https://cloud.laravel.com) 的部署平台。一个 `Application` 模型可能通过中间 `Environment` 模型访问许多 `Deployment` 模型。使用这个示例，你可以轻松收集给定应用程序的所有部署。让我们看一下定义此关系所需的表：

```text
applications
    id - integer
    name - string

environments
    id - integer
    application_id - integer
    name - string

deployments
    id - integer
    environment_id - integer
    commit_hash - string
```

现在我们已经检查了关系的表结构，让我们在 `Application` 模型上定义关系：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasManyThrough;

class Application extends Model
{
    /**
     * Get all of the deployments for the application.
     */
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(Deployment::class, Environment::class);
    }
}
```

传递给 `hasManyThrough` 方法的第一个参数是我们希望访问的最终模型名称，而第二个参数是中间模型的名称。

或者，如果关系涉及的所有模型上已经定义了相关关系，你可以通过调用 `through` 方法并提供这些关系的名称，以流畅的方式定义“远程一对多”关系。例如，如果 `Application` 模型有一个 `environments` 关系，而 `Environment` 模型有一个 `deployments` 关系，你可以这样定义连接应用程序和部署的“远程一对多”关系：

```php
// String based syntax...
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

尽管 `Deployment` 模型的表不包含 `application_id` 列，但 `hasManyThrough` 关系提供了通过 `$application->deployments` 访问应用程序部署的方式。要获取这些模型，Eloquent 会检查中间 `Environment` 模型表上的 `application_id` 列。找到相关的环境 ID 后，它们被用于查询 `Deployment` 模型的表。

<a name="has-many-through-key-conventions"></a>
#### 键约定

执行关系查询时将使用 Eloquent 的典型外键约定。如果你想自定义关系的键，可以将其作为第三个和第四个参数传递给 `hasManyThrough` 方法。第三个参数是中间模型上的外键名称。第四个参数是最终模型上的外键名称。第五个参数是本地键，而第六个参数是中间模型的本地键：

```php
class Application extends Model
{
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(
            Deployment::class,
            Environment::class,
            'application_id', // Foreign key on the environments table...
            'environment_id', // Foreign key on the deployments table...
            'id', // Local key on the applications table...
            'id' // Local key on the environments table...
        );
    }
}
```

或者，如前所述，如果关系涉及的所有模型上已经定义了相关关系，你可以通过调用 `through` 方法并提供这些关系的名称，以流畅的方式定义“远程一对多”关系。这种方法的优势在于可以重用现有关系上已定义的键约定：

```php
// String based syntax...
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

<a name="scoped-relationships"></a>
### 作用域关系

为模型添加约束关系的额外方法很常见。例如，你可能向 `User` 模型添加一个 `featuredPosts` 方法，它使用额外的 `where` 约束来限定更宽泛的 `posts` 关系：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Get the user's posts.
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class)->latest();
    }

    /**
     * Get the user's featured posts.
     */
    public function featuredPosts(): HasMany
    {
        return $this->posts()->where('featured', true);
    }
}
```

但是，如果你尝试通过 `featuredPosts` 方法创建模型，其 `featured` 属性将不会被设置为 `true`。如果你希望通过关系方法创建模型，并且还指定应添加到通过该关系创建的所有模型的属性，可以在构建关系查询时使用 `withAttributes` 方法：

```php
/**
 * Get the user's featured posts.
 */
public function featuredPosts(): HasMany
{
    return $this->posts()->withAttributes(['featured' => true]);
}
```

`withAttributes` 方法将使用给定属性向查询添加 `where` 条件，并且还会将给定属性添加到通过该关系方法创建的任何模型：

```php
$post = $user->featuredPosts()->create(['title' => 'Featured Post']);

$post->featured; // true
```

要指示 `withAttributes` 方法不向查询添加 `where` 条件，你可以将 `asConditions` 参数设置为 `false`：

```php
return $this->posts()->withAttributes(['featured' => true], asConditions: false);
```

<a name="many-to-many"></a>
## 多对多关系

多对多关系比 `hasOne` 和 `hasMany` 关系稍复杂一些。多对多关系的一个例子是用户拥有许多角色，而这些角色也被应用程序中的其他用户共享。例如，一个用户可能被分配“作者”和“编辑”角色；但是，这些角色也可以分配给其他用户。因此，一个用户拥有许多角色，而一个角色也拥有许多用户。

<a name="many-to-many-table-structure"></a>
#### 表结构

要定义此关系，需要三个数据库表：`users`、`roles` 和 `role_user`。`role_user` 表由关联模型名称的字母顺序派生而来，包含 `user_id` 和 `role_id` 列。该表用作链接用户和角色的中间表。

请记住，由于一个角色可以属于多个用户，我们不能简单地在 `roles` 表上放置 `user_id` 列。否则意味着一个角色只能属于单个用户。为了支持将角色分配给多个用户，需要 `role_user` 表。我们可以这样总结该关系的表结构：

```text
users
    id - integer
    name - string

roles
    id - integer
    name - string

role_user
    user_id - integer
    role_id - integer
```

<a name="many-to-many-model-structure"></a>
#### 模型结构

多对多关系通过编写一个返回 `belongsToMany` 方法结果的方法来定义。`belongsToMany` 方法由应用程序的所有 Eloquent 模型使用的 `Illuminate\Database\Eloquent\Model` 基类提供。例如，让我们在 `User` 模型上定义一个 `roles` 方法。传递给此方法的第一个参数是关联模型类的名称：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Model
{
    /**
     * The roles that belong to the user.
     */
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

一旦定义了关系，你就可以使用 `roles` 动态关系属性访问用户的角色：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    // ...
}
```

由于所有关系也可以作为查询构建器使用，你可以通过调用 `roles` 方法并继续在查询上链式添加条件，从而为关系查询添加更多约束：

```php
$roles = User::find(1)->roles()->orderBy('name')->get();
```

为了确定关系中间表的表名，Eloquent 会按字母顺序连接两个关联模型的名称。但是，你可以自由覆盖此约定。你可以通过向 `belongsToMany` 方法传递第二个参数来实现：

```php
return $this->belongsToMany(Role::class, 'role_user');
```

除了自定义中间表的名称之外，你还可以通过向 `belongsToMany` 方法传递额外参数来自定义表上键的列名。第三个参数是你定义关系的模型的外键名称，而第四个参数是要连接的模型的外键名称：

```php
return $this->belongsToMany(Role::class, 'role_user', 'user_id', 'role_id');
```

<a name="many-to-many-defining-the-inverse-of-the-relationship"></a>
#### 定义关系的反向

要定义多对多关系的“反向”，你应该在关联模型上定义一个同样返回 `belongsToMany` 方法结果的方法。为了完成我们的用户 / 角色示例，让我们在 `Role` 模型上定义 `users` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class);
    }
}
```

如你所见，该关系的定义与 `User` 模型中的对应关系完全相同，区别仅在于引用的是 `App\Models\User` 模型。由于我们重用了 `belongsToMany` 方法，因此定义多对多关系的“反向”时，所有常用的表和键自定义选项都可用。

<a name="retrieving-intermediate-table-columns"></a>
### 获取中间表列

正如你已经了解的，处理多对多关系需要存在中间表。Eloquent 提供了一些非常有用的方式来与这个表进行交互。例如，假设我们的 `User` 模型关联了许多 `Role` 模型。访问此关系后，我们可以使用模型上的 `pivot` 属性访问中间表：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
```

请注意，我们获取的每个 `Role` 模型都会自动分配一个 `pivot` 属性。该属性包含一个表示中间表的模型。

默认情况下，`pivot` 模型上只有模型键。如果你的中间表包含额外属性，则必须在定义关系时指定它们：

```php
return $this->belongsToMany(Role::class)->withPivot('active', 'created_by');
```

如果你希望中间表具有由 Eloquent 自动维护的 `created_at` 和 `updated_at` 时间戳，请在定义关系时调用 `withTimestamps` 方法：

```php
return $this->belongsToMany(Role::class)->withTimestamps();
```

> [!WARNING]
> 利用 Eloquent 自动维护时间戳的中间表必须同时具有 `created_at` 和 `updated_at` 时间戳列。

<a name="customizing-the-pivot-attribute-name"></a>
#### 自定义 `pivot` 属性名称

如前所述，可以通过 `pivot` 属性在模型上访问中间表的属性。但是，你可以自由自定义此属性的名称，以更好地反映其在应用程序中的用途。

例如，如果你的应用程序包含可以订阅播客的用户，那么用户和播客之间很可能存在多对多关系。如果是这种情况，你可能希望将中间表属性重命名为 `subscription` 而不是 `pivot`。这可以在定义关系时使用 `as` 方法来完成：

```php
return $this->belongsToMany(Podcast::class)
    ->as('subscription')
    ->withTimestamps();
```

一旦指定了自定义中间表属性，你就可以使用自定义名称访问中间表数据：

```php
$users = User::with('podcasts')->get();

foreach ($users->flatMap->podcasts as $podcast) {
    echo $podcast->subscription->created_at;
}
```

<a name="filtering-queries-via-intermediate-table-columns"></a>
### 通过中间表列过滤查询

在定义关系时，你还可以使用 `wherePivot`、`wherePivotIn`、`wherePivotNotIn`、`wherePivotBetween`、`wherePivotNotBetween`、`wherePivotNull` 和 `wherePivotNotNull` 方法过滤 `belongsToMany` 关系查询返回的结果：

```php
return $this->belongsToMany(Role::class)
    ->wherePivot('approved', 1);

return $this->belongsToMany(Role::class)
    ->wherePivotIn('priority', [1, 2]);

return $this->belongsToMany(Role::class)
    ->wherePivotNotIn('priority', [1, 2]);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNull('expired_at');

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotNull('expired_at');
```

> [!NOTE]
> 当按来自用户输入的 pivot 值进行过滤时，你应始终显式指定运算符：`->wherePivot('invite_code', '=', $code)`。

`wherePivot` 会向查询添加 where 子句约束，但在通过定义的关系创建新模型时不会添加指定的值。如果你既需要使用特定 pivot 值查询，又需要使用该值创建关系，可以使用 `withPivotValue` 方法：

```php
return $this->belongsToMany(Role::class)
    ->withPivotValue('approved', 1);
```

<a name="ordering-queries-via-intermediate-table-columns"></a>
### 通过中间表列排序查询

你可以使用 `orderByPivot` 和 `orderByPivotDesc` 方法对 `belongsToMany` 关系查询返回的结果进行排序。在以下示例中，我们将获取该用户的所有最新徽章：

```php
return $this->belongsToMany(Badge::class)
    ->where('rank', 'gold')
    ->orderByPivotDesc('created_at');
```

<a name="defining-custom-intermediate-table-models"></a>
### 定义自定义中间表模型

如果你希望定义一个自定义模型来表示多对多关系的中间表，可以在定义关系时调用 `using` 方法。自定义 pivot 模型使你能够在 pivot 模型上定义额外的行为，例如方法和类型转换。

自定义多对多 pivot 模型应扩展 `Illuminate\Database\Eloquent\Relations\Pivot` 类，而自定义多态多对多 pivot 模型应扩展 `Illuminate\Database\Eloquent\Relations\MorphPivot` 类。例如，我们可以定义一个使用自定义 `RoleUser` pivot 模型的 `Role` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)->using(RoleUser::class);
    }
}
```

定义 `RoleUser` 模型时，你应扩展 `Illuminate\Database\Eloquent\Relations\Pivot` 类：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    // ...
}
```

> [!WARNING]
> Pivot 模型不能使用 `SoftDeletes` trait。如果你需要对 pivot 记录进行软删除，请考虑将 pivot 模型转换为实际的 Eloquent 模型。

<a name="custom-pivot-models-and-incrementing-ids"></a>
#### 自定义 Pivot 模型和自增 ID

如果你定义了一个使用自定义 pivot 模型的多对多关系，并且该 pivot 模型具有自增主键，你应确保自定义 pivot 模型类使用 `Table` 属性并将 `incrementing` 设置为 `true`：

```php
use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Relations\Pivot;

#[Table(incrementing: true)]
class RoleUser extends Pivot
{
    // ...
}
```

<a name="automatically-hydrating-pivot-relationships"></a>
#### 自动填充 pivot 关系

当自定义 pivot 模型为声明模型和关联模型定义 `belongsTo` 关系时，你可以调用 `chaperone` 来自动在每个 pivot 模型上填充这些关系。这避免了通过 pivot 访问模型时的额外查询：

```php
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    public function role(): BelongsTo
    {
        return $this->belongsTo(Role::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}

class Role extends Model
{
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)
            ->using(RoleUser::class)
            ->chaperone();
    }
}
```

Eloquent 会尝试推断 pivot 关系名称。如果你的 pivot 模型使用非标准名称，请将声明关系和关联关系的名称传递给 `chaperone`：

```php
return $this->belongsToMany(User::class)
    ->using(RoleUser::class)
    ->chaperone(declaring: 'role', related: 'user');
```

<a name="polymorphic-relationships"></a>
## 多态关系

多态关系允许子模型使用单个关联属于多种类型的模型。例如，假设你正在构建一个允许用户分享博客文章和视频的应用程序。在这样的应用程序中，一个 `Comment` 模型可能同时属于 `Post` 和 `Video` 模型。

<a name="one-to-one-polymorphic-relations"></a>
### 一对一（多态）

<a name="one-to-one-polymorphic-table-structure"></a>
#### 表结构

一对一多态关系与典型的一对一关系类似；但是，子模型可以使用单个关联属于多种类型的模型。例如，一篇博客 `Post` 和一个 `User` 可以共享与 `Image` 模型的多态关系。使用一对一多态关系，你可以让一个唯一的图片表同时与文章和用户关联。首先，让我们检查表结构：

```text
posts
    id - integer
    name - string

users
    id - integer
    name - string

images
    id - integer
    url - string
    imageable_type - string
    imageable_id - integer
```

注意 `images` 表上的 `imageable_id` 和 `imageable_type` 列。`imageable_id` 列将包含文章或用户的 ID 值，而 `imageable_type` 列将包含父模型的类名。Eloquent 使用 `imageable_type` 列来确定在访问 `imageable` 关系时返回哪种“类型”的父模型。在本例中，该列将包含 `App\Models\Post` 或 `App\Models\User`。

<a name="one-to-one-polymorphic-model-structure"></a>
#### 模型结构

接下来，让我们检查构建此关系所需的模型定义：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Image extends Model
{
    /**
     * Get the parent imageable model (user or post).
     */
    public function imageable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class Post extends Model
{
    /**
     * Get the post's image.
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class User extends Model
{
    /**
     * Get the user's image.
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

<a name="one-to-one-polymorphic-retrieving-the-relationship"></a>
#### 获取关系

定义好数据库表和模型后，你可以通过模型访问关系。例如，要获取文章的图片，我们可以访问 `image` 动态关系属性：

```php
use App\Models\Post;

$post = Post::find(1);

$image = $post->image;
```

你可以通过访问执行 `morphTo` 调用的方法名称来获取多态模型的父模型。在本例中，就是 `Image` 模型上的 `imageable` 方法。因此，我们将该方法作为动态关系属性来访问：

```php
use App\Models\Image;

$image = Image::find(1);

$imageable = $image->imageable;
```

`Image` 模型上的 `imageable` 关系将返回 `Post` 或 `User` 实例，具体取决于图像属于哪种类型的模型。

<a name="morph-one-to-one-key-conventions"></a>
#### 键约定

如有必要，你可以指定多态子模型使用的 "id" 和 "type" 列的名称。如果这样做，请确保始终将关系的名称作为第一个参数传递给 `morphTo` 方法。通常，此值应与方法名匹配，因此你可以使用 PHP 的 `__FUNCTION__` 常量：

```php
/**
 * Get the model that the image belongs to.
 */
public function imageable(): MorphTo
{
    return $this->morphTo(__FUNCTION__, 'imageable_type', 'imageable_id');
}
```

<a name="one-to-many-polymorphic-relations"></a>
### 一对多（多态）

<a name="one-to-many-polymorphic-table-structure"></a>
#### 表结构

一对多多态关系与典型的一对多关系类似；但是，子模型可以使用单个关联属于多种类型的模型。例如，假设你应用程序的用户可以在文章和视频上“评论”。使用多态关系，你可以使用单个 `comments` 表来包含文章和视频的评论。首先，让我们检查构建此关系所需的表结构：

```text
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_type - string
    commentable_id - integer
```

<a name="one-to-many-polymorphic-model-structure"></a>
#### 模型结构

接下来，让我们检查构建此关系所需的模型定义：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Comment extends Model
{
    /**
     * Get the parent commentable model (post or video).
     */
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Video extends Model
{
    /**
     * Get all of the video's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

<a name="one-to-many-polymorphic-retrieving-the-relationship"></a>
#### 获取关系

定义好数据库表和模型后，你可以通过模型的动态关系属性访问关系。例如，要访问文章的所有评论，我们可以使用 `comments` 动态属性：

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->comments as $comment) {
    // ...
}
```

你还可以通过访问执行 `morphTo` 调用的方法名称来获取多态子模型的父模型。在本例中，就是 `Comment` 模型上的 `commentable` 方法。因此，我们将该方法作为动态关系属性来访问，以访问评论的父模型：

```php
use App\Models\Comment;

$comment = Comment::find(1);

$commentable = $comment->commentable;
```

`Comment` 模型上的 `commentable` 关系将返回 `Post` 或 `Video` 实例，具体取决于评论的父模型是哪种类型。

<a name="polymorphic-automatically-hydrating-parent-models-on-children"></a>
#### 自动在子模型上填充父模型

即使使用 Eloquent 预加载，在遍历子模型的同时尝试从子模型访问父模型时，仍可能出现“N + 1”查询问题：

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->commentable->title;
    }
}
```

在上面的示例中，引入了“N + 1”查询问题，因为尽管为每个 `Post` 模型都预加载了评论，但 Eloquent 不会自动在每个子 `Comment` 模型上填充父 `Post` 模型。

如果你希望 Eloquent 自动将父模型填充到子模型上，可以在定义 `morphMany` 关系时调用 `chaperone` 方法：

```php
class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable')->chaperone();
    }
}
```

或者，如果你希望在运行时选择启用自动父模型填充，可以在预加载关系时调用 `chaperone` 方法：

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-of-many-polymorphic-relations"></a>
### 多个中的一个（多态）

有时一个模型可能有许多关联模型，但你希望轻松获取该关系中“最新”或“最旧的”关联模型。例如，一个 `User` 模型可能与许多 `Image` 模型关联，但你想定义一种便捷的方式来操作用户最近上传的图片。你可以将 `morphOne` 关系类型与 `ofMany` 方法结合使用来实现这一点：

```php
/**
 * Get the user's most recent image.
 */
public function latestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->latestOfMany();
}
```

同样，你可以定义一个方法来获取关系中“最旧的”或第一个关联模型：

```php
/**
 * Get the user's oldest image.
 */
public function oldestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->oldestOfMany();
}
```

默认情况下，`latestOfMany` 和 `oldestOfMany` 方法将根据模型的主键（该主键必须可排序）获取最新或最旧的关联模型。不过，有时你可能希望使用不同的排序条件从较大的关系中获取单个模型。

例如，使用 `ofMany` 方法，你可以获取用户“最喜欢”的图片。`ofMany` 方法接受可排序列作为第一个参数，以及在查询关联模型时要应用的聚合函数（`min` 或 `max`）：

```php
/**
 * Get the user's most popular image.
 */
public function bestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->ofMany('likes', 'max');
}
```

> [!NOTE]
> 可以构造更高级的“多个中的一个”关系。有关更多信息，请参阅[多个中的一个文档](#advanced-has-one-of-many-relationships)。

<a name="many-to-many-polymorphic-relations"></a>
### 多对多（多态）

<a name="many-to-many-polymorphic-table-structure"></a>
#### 表结构

多对多多态关系比“morph one”和“morph many”关系稍复杂一些。例如，一个 `Post` 模型和一个 `Video` 模型可以共享与 `Tag` 模型的多态关系。在这种情况下使用多对多多态关系，你的应用程序可以拥有一个唯一的标签表，该表可以与文章或视频关联。首先，让我们检查构建此关系所需的表结构：

```text
posts
    id - integer
    name - string

videos
    id - integer
    name - string

tags
    id - integer
    name - string

taggables
    tag_id - integer
    taggable_type - string
    taggable_id - integer
```

> [!NOTE]
> 在深入了解多态多对多关系之前，你不妨先阅读典型的[多对多关系](#many-to-many)文档。

<a name="many-to-many-polymorphic-model-structure"></a>
#### 模型结构

接下来，我们准备在模型上定义关系。`Post` 和 `Video` 模型都将包含一个 `tags` 方法，该方法调用 Eloquent 基类提供的 `morphToMany` 方法。

`morphToMany` 方法接受关联模型的名称以及“关系名称”。根据我们为中间表名称分配的命名及其包含的键，我们将该关系称为“taggable”：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Post extends Model
{
    /**
     * Get all of the tags for the post.
     */
    public function tags(): MorphToMany
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-defining-the-inverse-of-the-relationship"></a>
#### 定义关系的反向

接下来，在 `Tag` 模型上，你应该为其可能的每个父模型定义一个方法。因此，在本例中，我们将定义一个 `posts` 方法和一个 `videos` 方法。这两个方法都应返回 `morphedByMany` 方法的结果。

`morphedByMany` 方法接受关联模型的名称以及“关系名称”。根据我们为中间表名称分配的命名及其包含的键，我们将该关系称为“taggable”：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Tag extends Model
{
    /**
     * Get all of the posts that are assigned this tag.
     */
    public function posts(): MorphToMany
    {
        return $this->morphedByMany(Post::class, 'taggable');
    }

    /**
     * Get all of the videos that are assigned this tag.
     */
    public function videos(): MorphToMany
    {
        return $this->morphedByMany(Video::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-retrieving-the-relationship"></a>
#### 获取关系

定义好数据库表和模型后，你可以通过模型访问关系。例如，要访问文章的所有标签，你可以使用 `tags` 动态关系属性：

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    // ...
}
```

你可以通过访问执行 `morphedByMany` 调用的方法名称来从多态子模型获取多态关系的父模型。在本例中，就是 `Tag` 模型上的 `posts` 或 `videos` 方法：

```php
use App\Models\Tag;

$tag = Tag::find(1);

foreach ($tag->posts as $post) {
    // ...
}

foreach ($tag->videos as $video) {
    // ...
}
```

<a name="custom-polymorphic-types"></a>
### 自定义多态类型

默认情况下，Laravel 将使用完全限定的类名来存储关联模型的“类型”。例如，对于上面的一对多关系示例，其中 `Comment` 模型可能属于 `Post` 或 `Video` 模型，则默认的 `commentable_type` 将分别是 `App\Models\Post` 或 `App\Models\Video`。但是，你可能希望将这些值与应用程序的内部结构解耦。

例如，不使用模型名称作为“类型”，我们可以使用简单的字符串，如 `post` 和 `video`。这样，即使模型被重命名，数据库中的多态“类型”列值仍将保持有效：

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);
```

你可以在 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用 `enforceMorphMap` 方法，或者根据需要创建一个单独的服务提供者。

你可以使用模型的 `getMorphClass` 方法在运行时确定给定模型的 morph 别名。反过来，你可以使用 `Relation::getMorphedModel` 方法确定与 morph 别名关联的完全限定类名：

```php
use Illuminate\Database\Eloquent\Relations\Relation;

$alias = $post->getMorphClass();

$class = Relation::getMorphedModel($alias);
```

> [!WARNING]
> 向现有应用程序添加“morph map”时，数据库中每个仍包含完全限定类的可多态 `*_type` 列值都需要转换为其“map”名称。

<a name="dynamic-relationships"></a>
### 动态关系

你可以使用 `resolveRelationUsing` 方法在运行时定义 Eloquent 模型之间的关系。虽然通常不建议在常规应用程序开发中使用，但在开发 Laravel 包时偶尔会很有用。

`resolveRelationUsing` 方法接受所需的关系名称作为其第一个参数。传递给该方法的第二个参数应该是一个闭包，它接受模型实例并返回有效的 Eloquent 关系定义。通常，你应该在[服务提供者](/docs/{{version}}/providers)的 boot 方法中配置动态关系：

```php
use App\Models\Order;
use App\Models\Customer;

Order::resolveRelationUsing('customer', function (Order $orderModel) {
    return $orderModel->belongsTo(Customer::class, 'customer_id');
});
```

> [!WARNING]
> 定义动态关系时，请始终向 Eloquent 关系方法提供显式的键名参数。

<a name="querying-relations"></a>
## 查询关系

由于所有 Eloquent 关系都是通过方法定义的，你可以调用这些方法来获取关系的实例，而无需实际执行查询来加载关联模型。此外，所有类型的 Eloquent 关系也可以作为[查询构建器](/docs/{{version}}/queries)使用，允许你继续将约束链式添加到关系查询上，然后再对数据库执行 SQL 查询。

例如，假设有一个博客应用程序，其中 `User` 模型关联了许多 `Post` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Get all of the posts for the user.
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}
```

你可以查询 `posts` 关系并向关系添加额外约束，如下所示：

```php
use App\Models\User;

$user = User::find(1);

$user->posts()->where('active', 1)->get();
```

你可以在关系上使用 Laravel [查询构建器](/docs/{{version}}/queries)的任何方法，因此请务必浏览查询构建器文档，了解所有可用的方法。

<a name="chaining-orwhere-clauses-after-relationships"></a>
#### 在关系后链式添加 `orWhere` 子句

如上面的示例所示，你在查询关系时可以自由地向关系添加额外约束。但是，在向关系链式添加 `orWhere` 子句时要小心，因为 `orWhere` 子句将与关系约束在逻辑上分组在同一层级：

```php
$user->posts()
    ->where('active', 1)
    ->orWhere('votes', '>=', 100)
    ->get();
```

上面的示例将生成以下 SQL。如你所见，`or` 子句指示查询返回_任何_票数大于 100 的文章。该查询不再仅限于特定用户：

```sql
select *
from posts
where user_id = ? and active = 1 or votes >= 100
```

在大多数情况下，你应该使用[逻辑分组](/docs/{{version}}/queries#logical-grouping)将条件检查括在括号中：

```php
use Illuminate\Database\Eloquent\Builder;

$user->posts()
    ->where(function (Builder $query) {
        return $query->where('active', 1)
            ->orWhere('votes', '>=', 100);
    })
    ->get();
```

上面的示例将产生以下 SQL。请注意，逻辑分组已正确地对约束进行了分组，并且查询仍然仅限于特定用户：

```sql
select *
from posts
where user_id = ? and (active = 1 or votes >= 100)
```

<a name="relationship-methods-vs-dynamic-properties"></a>
### 关系方法与动态属性

如果你不需要向 Eloquent 关系查询添加额外约束，可以像访问属性一样访问关系。例如，继续使用我们的 `User` 和 `Post` 示例模型，我们可以这样访问用户的所有文章：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->posts as $post) {
    // ...
}
```

动态关系属性执行“延迟加载”，这意味着它们仅在你实际访问它们时才加载其关系数据。因此，开发者经常使用[预加载](#eager-loading)来预加载他们知道在加载模型后会被访问的关系。预加载可以显著减少为加载模型关系而必须执行的 SQL 查询数量。

<a name="querying-relationship-existence"></a>
### 查询关系是否存在

在获取模型记录时，你可能希望根据关系是否存在来限制结果。例如，假设你想获取所有至少有一条评论的博客文章。为此，你可以将关系名称传递给 `has` 和 `orHas` 方法：

```php
use App\Models\Post;

// Retrieve all posts that have at least one comment...
$posts = Post::has('comments')->get();
```

你还可以指定运算符和计数值来进一步自定义查询：

```php
// Retrieve all posts that have three or more comments...
$posts = Post::has('comments', '>=', 3)->get();
```

可以使用“点”表示法构造嵌套的 `has` 语句。例如，你可以获取所有至少有一条评论且该评论至少有一张图片的文章：

```php
// Retrieve posts that have at least one comment with images...
$posts = Post::has('comments.images')->get();
```

如果你需要更强大的功能，可以使用 `whereHas` 和 `orWhereHas` 方法为你的 `has` 查询定义额外的查询约束，例如检查评论的内容：

```php
use Illuminate\Database\Eloquent\Builder;

// Retrieve posts with at least one comment containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();

// Retrieve posts with at least ten comments containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
}, '>=', 10)->get();
```

> [!WARNING]
> Eloquent 目前不支持跨数据库查询关系是否存在。关系必须存在于同一个数据库中。

<a name="many-to-many-relationship-existence-queries"></a>
#### 多对多关系存在性查询

`whereAttachedTo` 方法可用于查询与某个模型或模型集合存在多对多附加关系的模型：

```php
$users = User::whereAttachedTo($role)->get();
```

你还可以向 `whereAttachedTo` 方法提供一个[集合](/docs/{{version}}/eloquent-collections)实例。这样做时，Laravel 将检索与集合中任何模型附加的模型：

```php
$tags = Tag::whereLike('name', '%laravel%')->get();

$posts = Post::whereAttachedTo($tags)->get();
```

<a name="inline-relationship-existence-queries"></a>
#### 内联关系存在性查询

如果你希望使用附加到关系查询的单个简单 where 条件来查询关系是否存在，你可能会发现使用 `whereRelation`、`orWhereRelation`、`whereMorphRelation` 和 `orWhereMorphRelation` 方法更方便。例如，我们可以查询所有有未批准评论的文章：

```php
use App\Models\Post;

$posts = Post::whereRelation('comments', 'is_approved', false)->get();
```

你还可以指定运算符：

```php
$posts = Post::whereRelation(
    'comments', 'created_at', '>=', now()->minus(hours: 1)
)->get();
```

与查询构建器的 `where` 方法不同，当省略运算符时，`whereRelation`、`orWhereRelation`、`whereDoesntHaveRelation`、`orWhereDoesntHaveRelation`、`whereMorphRelation`、`orWhereMorphRelation`、`whereMorphDoesntHaveRelation` 和 `orWhereMorphDoesntHaveRelation` 方法可能会将诸如 `<>` 之类的值解释为运算符。当值来自用户输入时，你应始终显式指定运算符：

```php
$posts = Post::whereRelation('comments', 'author_id', '=', $request->input('author'))->get();
```

<a name="querying-relationship-absence"></a>
### 查询关系是否不存在

在获取模型记录时，你可能希望根据关系不存在来限制结果。例如，假设你想获取所有**没有**任何评论的博客文章。为此，你可以将关系名称传递给 `doesntHave` 和 `orDoesntHave` 方法：

```php
use App\Models\Post;

$posts = Post::doesntHave('comments')->get();
```

如果你需要更强大的功能，可以使用 `whereDoesntHave` 和 `orWhereDoesntHave` 方法为你的 `doesntHave` 查询添加额外的查询约束，例如检查评论的内容：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();
```

你可以使用“点”表示法针对嵌套关系执行查询。例如，以下查询将获取所有没有评论的文章，以及有评论但其评论中没有来自被封禁用户的文章：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments.author', function (Builder $query) {
    $query->where('banned', 1);
})->get();
```

<a name="querying-morph-to-relationships"></a>
### 查询 Morph To 关系

要查询“morph to”关系是否存在，你可以使用 `whereHasMorph` 和 `whereDoesntHaveMorph` 方法。这些方法接受关系名称作为其第一个参数。接下来，这些方法接受你希望包含在查询中的关联模型名称。最后，你可以提供一个闭包来自定义关系查询：

```php
use App\Models\Comment;
use App\Models\Post;
use App\Models\Video;
use Illuminate\Database\Eloquent\Builder;

// Retrieve comments associated to posts or videos with a title like code%...
$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();

// Retrieve comments associated to posts with a title not like code%...
$comments = Comment::whereDoesntHaveMorph(
    'commentable',
    Post::class,
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();
```

有时你可能需要根据关联多态模型的“类型”添加查询约束。传递给 `whereHasMorph` 方法的闭包可以作为其第二个参数接收 `$type` 值。此参数允许你检查正在构建的查询的“类型”：

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query, string $type) {
        $column = $type === Post::class ? 'content' : 'title';

        $query->where($column, 'like', 'code%');
    }
)->get();
```

有时你可能想查询“morph to”关系的父模型的子模型。你可以使用 `whereMorphedTo` 和 `whereNotMorphedTo` 方法来实现这一点，它们会自动为给定模型确定正确的 morph 类型映射。这些方法接受 `morphTo` 关系的名称作为第一个参数，关联的父模型作为第二个参数：

```php
$comments = Comment::whereMorphedTo('commentable', $post)
    ->orWhereMorphedTo('commentable', $video)
    ->get();
```

<a name="querying-all-morph-to-related-models"></a>
#### 查询所有关联模型

除了传递可能的多态模型数组之外，你还可以提供 `*` 作为通配符值。这将指示 Laravel 从数据库中检索所有可能的多态类型。Laravel 将执行一个额外的查询来完成此操作：

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph('commentable', '*', function (Builder $query) {
    $query->where('title', 'like', 'foo%');
})->get();
```

<a name="aggregating-related-models"></a>
## 聚合关联模型

<a name="counting-related-models"></a>
### 统计关联模型数量

有时你可能想统计给定关系的关联模型数量，而不实际加载这些模型。为此，你可以使用 `withCount` 方法。`withCount` 方法将在结果模型上放置一个 `{relation}_count` 属性：

```php
use App\Models\Post;

$posts = Post::withCount('comments')->get();

foreach ($posts as $post) {
    echo $post->comments_count;
}
```

通过向 `withCount` 方法传递数组，你可以添加多个关系的“计数”，并向查询添加额外约束：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount(['votes', 'comments' => function (Builder $query) {
    $query->where('content', 'like', 'code%');
}])->get();

echo $posts[0]->votes_count;
echo $posts[0]->comments_count;
```

你还可以为关系计数结果设置别名，从而允许对同一关系进行多次计数：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount([
    'comments',
    'comments as pending_comments_count' => function (Builder $query) {
        $query->where('approved', false);
    },
])->get();

echo $posts[0]->comments_count;
echo $posts[0]->pending_comments_count;
```

<a name="deferred-count-loading"></a>
#### 延迟计数加载

使用 `loadCount` 方法，你可以在父模型已经被获取后加载关系计数：

```php
$book = Book::first();

$book->loadCount('genres');
```

如果你需要为计数查询设置额外的查询约束，可以传递一个以你希望计数的关系为键的数组。数组值应该是接收查询构建器实例的闭包：

```php
$book->loadCount(['reviews' => function (Builder $query) {
    $query->where('rating', 5);
}]);
```

<a name="relationship-counting-and-custom-select-statements"></a>
#### 关系计数和自定义 Select 语句

如果你将 `withCount` 与 `select` 语句结合使用，请确保在 `select` 方法之后调用 `withCount`：

```php
$posts = Post::select(['title', 'body'])
    ->withCount('comments')
    ->get();
```

<a name="other-aggregate-functions"></a>
### 其他聚合函数

除了 `withCount` 方法之外，Eloquent 还提供了 `withMin`、`withMax`、`withAvg`、`withSum` 和 `withExists` 方法。这些方法将在结果模型上放置一个 `{relation}_{function}_{column}` 属性：

```php
use App\Models\Post;

$posts = Post::withSum('comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->comments_sum_votes;
}
```

如果你希望使用其他名称访问聚合函数的结果，可以指定自己的别名：

```php
$posts = Post::withSum('comments as total_comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->total_comments;
}
```

与 `loadCount` 方法类似，这些方法的延迟版本也可用。这些额外的聚合操作可以在已经获取的 Eloquent 模型上执行：

```php
$post = Post::first();

$post->loadSum('comments', 'votes');
```

如果你将这些聚合方法与 `select` 语句结合使用，请确保在 `select` 方法之后调用聚合方法：

```php
$posts = Post::select(['title', 'body'])
    ->withExists('comments')
    ->get();
```

<a name="counting-related-models-on-morph-to-relationships"></a>
### 统计 Morph To 关系上的关联模型数量

如果你希望预加载“morph to”关系，以及该关系可能返回的各种实体的关联模型计数，你可以将 `with` 方法与 `morphTo` 关系的 `morphWithCount` 方法结合使用。

在本例中，假设 `Photo` 和 `Post` 模型可以创建 `ActivityFeed` 模型。我们将假设 `ActivityFeed` 模型定义了一个名为 `parentable` 的“morph to”关系，使我们能够为给定的 `ActivityFeed` 实例获取父 `Photo` 或 `Post` 模型。此外，假设 `Photo` 模型“拥有许多” `Tag` 模型，而 `Post` 模型“拥有许多” `Comment` 模型。

现在，假设我们想获取 `ActivityFeed` 实例，并为每个 `ActivityFeed` 实例预加载 `parentable` 父模型。此外，我们还想获取与每个父图片关联的标签数量以及与每个父文章关联的评论数量：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::with([
    'parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWithCount([
            Photo::class => ['tags'],
            Post::class => ['comments'],
        ]);
    }])->get();
```

<a name="morph-to-deferred-count-loading"></a>
#### 延迟计数加载

假设我们已经获取了一组 `ActivityFeed` 模型，现在想为与活动馈送关联的各种 `parentable` 模型加载嵌套关系计数。你可以使用 `loadMorphCount` 方法来实现这一点：

```php
$activities = ActivityFeed::with('parentable')->get();

$activities->loadMorphCount('parentable', [
    Photo::class => ['tags'],
    Post::class => ['comments'],
]);
```

<a name="eager-loading"></a>
## 预加载

当将 Eloquent 关系作为属性访问时，关联模型是“延迟加载”的。这意味着关系数据实际上直到你第一次访问该属性时才会加载。但是，Eloquent 可以在你查询父模型时“预加载”关系。预加载缓解了“N + 1”查询问题。为了说明 N + 1 查询问题，考虑一个“属于” `Author` 模型的 `Book` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Get the author that wrote the book.
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }
}
```

现在，让我们获取所有书籍及其作者：

```php
use App\Models\Book;

$books = Book::all();

foreach ($books as $book) {
    echo $book->author->name;
}
```

此循环将执行一次查询以获取数据库表中的所有书籍，然后为每本书执行另一次查询以获取该书的作者。因此，如果我们有 25 本书，上面的代码将运行 26 次查询：一次用于原始书籍，另外 25 次查询用于获取每本书的作者。

幸运的是，我们可以使用预加载将此操作减少到仅两次查询。在构建查询时，你可以使用 `with` 方法指定应预加载哪些关系：

```php
$books = Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

对于此操作，将只执行两次查询——一次查询获取所有书籍，一次查询获取所有书籍的所有作者：

```sql
select * from books

select * from authors where id in (1, 2, 3, 4, 5, ...)
```

<a name="eager-loading-multiple-relationships"></a>
#### 预加载多个关系

有时你可能需要预加载几个不同的关系。为此，只需将关系数组传递给 `with` 方法：

```php
$books = Book::with(['author', 'publisher'])->get();
```

<a name="nested-eager-loading"></a>
#### 嵌套预加载

要预加载关系的关系，你可以使用“点”语法。例如，让我们预加载所有书籍的作者以及作者的所有个人联系人：

```php
$books = Book::with('author.contacts')->get();
```

或者，你可以通过向 `with` 方法提供嵌套数组来指定嵌套预加载的关系，这在预加载多个嵌套关系时很方便：

```php
$books = Book::with([
    'author' => [
        'contacts',
        'publisher',
    ],
])->get();
```

<a name="nested-eager-loading-morphto-relationships"></a>
#### 嵌套预加载 `morphTo` 关系

如果你希望预加载一个 `morphTo` 关系，以及该关系可能返回的各种实体上的嵌套关系，你可以将 `with` 方法与 `morphTo` 关系的 `morphWith` 方法结合使用。为了帮助说明此方法，让我们考虑以下模型：

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Get the parent of the activity feed record.
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

在本例中，假设 `Event`、`Photo` 和 `Post` 模型可以创建 `ActivityFeed` 模型。此外，假设 `Event` 模型属于 `Calendar` 模型，`Photo` 模型与 `Tag` 模型关联，而 `Post` 模型属于 `Author` 模型。

使用这些模型定义和关系，我们可以获取 `ActivityFeed` 模型实例，并预加载所有 `parentable` 模型及其各自的嵌套关系：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::query()
    ->with(['parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWith([
            Event::class => ['calendar'],
            Photo::class => ['tags'],
            Post::class => ['author'],
        ]);
    }])->get();
```

<a name="eager-loading-specific-columns"></a>
#### 预加载特定列

你可能并不总是需要所获取的关系中的每一列。因此，Eloquent 允许你指定希望获取关系的哪些列：

```php
$books = Book::with('author:id,name,book_id')->get();
```

> [!WARNING]
> 使用此功能时，你应始终在希望获取的列列表中包含 `id` 列以及任何相关的外键列。

<a name="eager-loading-by-default"></a>
#### 默认预加载

有时你可能希望始终在获取模型时加载某些关系。要做到这一点，你可以在模型中定义一个 `$with` 属性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * The relationships that should always be loaded.
     *
     * @var array
     */
    protected $with = ['author'];

    /**
     * Get the author that wrote the book.
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }

    /**
     * Get the genre of the book.
     */
    public function genre(): BelongsTo
    {
        return $this->belongsTo(Genre::class);
    }
}
```

如果你想为单次查询从 `$with` 属性中移除某一项，可以使用 `without` 方法：

```php
$books = Book::without('author')->get();
```

如果你想为单次查询覆盖 `$with` 属性中的所有项，可以使用 `withOnly` 方法：

```php
$books = Book::withOnly('genre')->get();
```

<a name="constraining-eager-loads"></a>
### 约束预加载

有时你可能希望预加载一个关系，但同时为预加载查询指定额外的查询条件。你可以将关系数组传递给 `with` 方法来实现这一点，其中数组键是关系名称，数组值是向预加载查询添加额外约束的闭包：

```php
use App\Models\User;

$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%code%');
}])->get();
```

在本例中，Eloquent 只会预加载 `title` 列包含单词 `code` 的文章。你可以调用其他[查询构建器](/docs/{{version}}/queries)方法进一步自定义预加载操作：

```php
$users = User::with(['posts' => function ($query) {
    $query->orderBy('created_at', 'desc');
}])->get();
```

<a name="constraining-eager-loading-of-morph-to-relationships"></a>
#### 约束 `morphTo` 关系的预加载

如果你正在预加载 `morphTo` 关系，Eloquent 将运行多个查询来获取每种类型的关联模型。你可以使用 `MorphTo` 关系的 `constrain` 方法为每个查询添加额外约束：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$comments = Comment::with(['commentable' => function (MorphTo $morphTo) {
    $morphTo->constrain([
        Post::class => function ($query) {
            $query->whereNull('hidden_at');
        },
        Video::class => function ($query) {
            $query->where('type', 'educational');
        },
    ]);
}])->get();
```

在本例中，Eloquent 只会预加载尚未隐藏的文章以及 `type` 值为 "educational" 的视频。

<a name="constraining-eager-loads-with-relationship-existence"></a>
#### 结合关系存在性约束预加载

有时你可能会发现自己需要在检查关系是否存在的同时，基于相同条件加载该关系。例如，你可能希望只获取具有匹配给定查询条件的子 `Post` 模型的 `User` 模型，同时预加载匹配的文章。你可以使用 `withWhereHas` 方法来实现这一点：

```php
use App\Models\User;

$users = User::withWhereHas('posts', function ($query) {
    $query->where('featured', true);
})->get();
```

<a name="lazy-eager-loading"></a>
### 延迟预加载

有时你可能需要在父模型已经被获取之后预加载关系。例如，如果你需要动态决定是否加载关联模型，这可能很有用：

```php
use App\Models\Book;

$books = Book::all();

if ($condition) {
    $books->load('author', 'publisher');
}
```

如果你需要为预加载查询设置额外的查询约束，可以传递一个以你希望加载的关系为键的数组。数组值应该是接收查询实例的闭包实例：

```php
$author->load(['books' => function ($query) {
    $query->orderBy('published_date', 'asc');
}]);
```

要仅在关系尚未加载时加载关系，请使用 `loadMissing` 方法：

```php
$book->loadMissing('author');
```

<a name="nested-lazy-eager-loading-morphto"></a>
#### 嵌套延迟预加载和 `morphTo`

如果你希望预加载一个 `morphTo` 关系，以及该关系可能返回的各种实体上的嵌套关系，你可以使用 `loadMorph` 方法。

此方法接受 `morphTo` 关系的名称作为其第一个参数，以及模型 / 关系对的数组作为其第二个参数。为了帮助说明此方法，让我们考虑以下模型：

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Get the parent of the activity feed record.
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

在本例中，假设 `Event`、`Photo` 和 `Post` 模型可以创建 `ActivityFeed` 模型。此外，假设 `Event` 模型属于 `Calendar` 模型，`Photo` 模型与 `Tag` 模型关联，而 `Post` 模型属于 `Author` 模型。

使用这些模型定义和关系，我们可以获取 `ActivityFeed` 模型实例，并预加载所有 `parentable` 模型及其各自的嵌套关系：

```php
$activities = ActivityFeed::with('parentable')
    ->get()
    ->loadMorph('parentable', [
        Event::class => ['calendar'],
        Photo::class => ['tags'],
        Post::class => ['author'],
    ]);
```

<a name="automatic-eager-loading"></a>
### 自动预加载

在许多情况下，Laravel 可以自动预加载你访问的关系。要启用自动预加载，你应该在应用程序的 `AppServiceProvider` 的 `boot` 方法中调用 `Model::automaticallyEagerLoadRelationships` 方法：

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Model::automaticallyEagerLoadRelationships();
}
```

启用此功能后，Laravel 将尝试自动加载你访问的任何尚未加载的关系。例如，考虑以下场景：

```php
use App\Models\User;

$users = User::all();

foreach ($users as $user) {
    foreach ($user->posts as $post) {
        foreach ($post->comments as $comment) {
            echo $comment->content;
        }
    }
}
```

通常，上面的代码将为每个用户执行一次查询以获取其文章，并为每篇文章执行一次查询以获取其评论。但是，当启用了 `automaticallyEagerLoadRelationships` 功能时，当你尝试访问任何已获取用户的文章时，Laravel 将自动[延迟预加载](#lazy-eager-loading)用户集合中所有用户的文章。同样，当你尝试访问任何已获取文章的评论时，所有最初获取的文章的评论都将被延迟预加载。

如果你不想全局启用自动预加载，你仍然可以通过在集合上调用 `withRelationshipAutoloading` 方法来为单个 Eloquent 集合实例启用此功能：

```php
$users = User::where('vip', true)->get();

return $users->withRelationshipAutoloading();
```

<a name="preventing-lazy-loading"></a>
### 防止延迟加载

如前所述，预加载关系通常可以为你的应用程序带来显著的性能优势。因此，如果你愿意，可以指示 Laravel 始终阻止关系的延迟加载。要实现这一点，你可以调用 Eloquent 模型基类提供的 `preventLazyLoading` 方法。通常，你应该在应用程序的 `AppServiceProvider` 类的 `boot` 方法中调用此方法。

`preventLazyLoading` 方法接受一个可选的布尔参数，指示是否应阻止延迟加载。例如，你可能希望仅在非生产环境中禁用延迟加载，以便即使生产代码中意外存在延迟加载的关系，生产环境也能继续正常运行：

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

阻止延迟加载后，当你的应用程序尝试延迟加载任何 Eloquent 关系时，Eloquent 将抛出 `Illuminate\Database\LazyLoadingViolationException` 异常。

你可以使用 `handleLazyLoadingViolationUsing` 方法自定义延迟加载违规的行为。例如，使用此方法，你可以指示延迟加载违规仅记录日志，而不是通过异常中断应用程序的执行：

```php
Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
    $class = $model::class;

    info("Attempted to lazy load [{$relation}] on model [{$class}].");
});
```

<a name="inserting-and-updating-related-models"></a>
## 插入和更新关联模型

<a name="the-save-method"></a>
### `save` 方法

Eloquent 提供了便捷的方法来向关系添加新模型。例如，你可能需要向文章添加一条新评论。你不必在 `Comment` 模型上手动设置 `post_id` 属性，而是可以使用关系的 `save` 方法插入评论：

```php
use App\Models\Comment;
use App\Models\Post;

$comment = new Comment(['message' => 'A new comment.']);

$post = Post::find(1);

$post->comments()->save($comment);
```

请注意，我们没有将 `comments` 关系作为动态属性访问。相反，我们调用了 `comments` 方法来获取关系的实例。`save` 方法将自动向新的 `Comment` 模型添加适当的 `post_id` 值。

如果你需要保存多个关联模型，可以使用 `saveMany` 方法：

```php
$post = Post::find(1);

$post->comments()->saveMany([
    new Comment(['message' => 'A new comment.']),
    new Comment(['message' => 'Another new comment.']),
]);
```

`save` 和 `saveMany` 方法将持久化给定的模型实例，但不会将新持久化的模型添加到父模型上已加载的任何内存关系。如果你计划在使用 `save` 或 `saveMany` 方法后访问关系，你可能希望使用 `refresh` 方法重新加载模型及其关系：

```php
$post->comments()->save($comment);

$post->refresh();

// All comments, including the newly saved comment...
$post->comments;
```

<a name="the-push-method"></a>
#### 递归保存模型和关系

如果你希望 `save` 模型及其所有关联关系，可以使用 `push` 方法。在此示例中，`Post` 模型将被保存，其评论和评论的作者也将被保存：

```php
$post = Post::find(1);

$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';

$post->push();
```

`pushQuietly` 方法可用于在不触发任何事件的情况下保存模型及其关联关系：

```php
$post->pushQuietly();
```

<a name="the-create-method"></a>
### `create` 方法

除了 `save` 和 `saveMany` 方法之外，你还可以使用 `create` 方法，它接受属性数组、创建模型并将其插入数据库。`save` 和 `create` 的区别在于 `save` 接受完整的 Eloquent 模型实例，而 `create` 接受纯 PHP `array`。新创建的模型将由 `create` 方法返回：

```php
use App\Models\Post;

$post = Post::find(1);

$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);
```

你可以使用 `createMany` 方法创建多个关联模型：

```php
$post = Post::find(1);

$post->comments()->createMany([
    ['message' => 'A new comment.'],
    ['message' => 'Another new comment.'],
]);
```

`createQuietly` 和 `createManyQuietly` 方法可用于在不调度任何事件的情况下创建一个或多个模型：

```php
$user = User::find(1);

$user->posts()->createQuietly([
    'title' => 'Post title.',
]);

$user->posts()->createManyQuietly([
    ['title' => 'First post.'],
    ['title' => 'Second post.'],
]);
```

你还可以使用 `findOrNew`、`firstOrNew`、`firstOrCreate` 和 `updateOrCreate` 方法来[在关系上创建和更新模型](/docs/{{version}}/eloquent#upserts)。

> [!NOTE]
> 在使用 `create` 方法之前，请务必查看[批量赋值](/docs/{{version}}/eloquent#mass-assignment)文档。

<a name="updating-belongs-to-relationships"></a>
### Belongs To 关系

如果你希望将子模型分配给新的父模型，可以使用 `associate` 方法。在此示例中，`User` 模型定义了一个指向 `Account` 模型的 `belongsTo` 关系。`associate` 方法将在子模型上设置外键：

```php
use App\Models\Account;

$account = Account::find(10);

$user->account()->associate($account);

$user->save();
```

要从子模型中移除父模型，可以使用 `dissociate` 方法。此方法将把关系的外键设置为 `null`：

```php
$user->account()->dissociate();

$user->save();
```

<a name="updating-many-to-many-relationships"></a>
### 多对多关系

<a name="attaching-detaching"></a>
#### 附加 / 分离

Eloquent 还提供了使处理多对多关系更加便捷的方法。例如，假设一个用户可以拥有许多角色，而一个角色也可以拥有许多用户。你可以使用 `attach` 方法通过在关系的中间表中插入一条记录来将角色附加到用户：

```php
use App\Models\User;

$user = User::find(1);

$user->roles()->attach($roleId);
```

将关系附加到模型时，你还可以传递要插入中间表的额外数据数组：

```php
$user->roles()->attach($roleId, ['expires' => $expires]);
```

有时可能需要从用户移除某个角色。要移除多对多关系记录，请使用 `detach` 方法。`detach` 方法将从中间表中删除相应的记录；但是，两个模型都将保留在数据库中：

```php
// Detach a single role from the user...
$user->roles()->detach($roleId);

// Detach all roles from the user...
$user->roles()->detach();
```

为方便起见，`attach` 和 `detach` 也接受 ID 数组作为输入：

```php
$user = User::find(1);

$user->roles()->detach([1, 2, 3]);

$user->roles()->attach([
    1 => ['expires' => $expires],
    2 => ['expires' => $expires],
]);
```

<a name="syncing-associations"></a>
#### 同步关联

你还可以使用 `sync` 方法构建多对多关联。`sync` 方法接受要放置在中间表中的 ID 数组。不在给定数组中的任何 ID 都将从中间表中移除。因此，此操作完成后，中间表中将只存在给定数组中的 ID：

```php
$user->roles()->sync([1, 2, 3]);
```

你还可以随 ID 一起传递额外的中间表值：

```php
$user->roles()->sync([1 => ['expires' => true], 2, 3]);
```

如果你希望为每个同步的模型 ID 插入相同的中间表值，可以使用 `syncWithPivotValues` 方法：

```php
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);
```

如果你不想分离给定数组中缺失的现有 ID，可以使用 `syncWithoutDetaching` 方法：

```php
$user->roles()->syncWithoutDetaching([1, 2, 3]);
```

<a name="toggling-associations"></a>
#### 切换关联

多对多关系还提供了一个 `toggle` 方法，它“切换”给定关联模型 ID 的附加状态。如果给定 ID 当前已附加，它将被分离。同样，如果它当前已分离，它将被附加：

```php
$user->roles()->toggle([1, 2, 3]);
```

你还可以随 ID 一起传递额外的中间表值：

```php
$user->roles()->toggle([
    1 => ['expires' => true],
    2 => ['expires' => true],
]);
```

<a name="transactional-pivot-operations"></a>
#### 事务性 Pivot 操作

上面讨论的每个 pivot 操作都有 `OrFail` 变体（`attachOrFail`、`detachOrFail`、`syncOrFail`、`syncWithoutDetachingOrFail` 和 `toggleOrFail`），它将操作包装在数据库事务中，因此如果抛出异常，所有更改都会自动回滚：

```php
$user->roles()->attachOrFail([1, 2, 3]);

$user->roles()->syncOrFail([1, 2, 3]);
```

<a name="updating-a-record-on-the-intermediate-table"></a>
#### 更新中间表上的记录

如果你需要更新关系的中间表中的现有行，可以使用 `updateExistingPivot` 方法。此方法接受中间记录外键和要更新的属性数组：

```php
$user = User::find(1);

$user->roles()->updateExistingPivot($roleId, [
    'active' => false,
]);
```

<a name="touching-parent-timestamps"></a>
## 更新父模型时间戳

当模型定义了到另一个模型的 `belongsTo` 或 `belongsToMany` 关系（例如属于 `Post` 的 `Comment`）时，有时在子模型更新时更新父模型的时间戳会很有帮助。

例如，当 `Comment` 模型更新时，你可能希望自动“触碰”所属 `Post` 的 `updated_at` 时间戳，使其设置为当前日期和时间。要实现这一点，你可以在子模型上使用 `Touches` 属性，其中包含在子模型更新时应更新其 `updated_at` 时间戳的关系名称：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Touches;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Touches(['post'])]
class Comment extends Model
{
    /**
     * Get the post that the comment belongs to.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

> [!WARNING]
> 仅当使用 Eloquent 的 `save` 方法更新子模型时，才会更新父模型时间戳。
