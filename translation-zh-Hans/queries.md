# 数据库：查询构造器

- [简介](#introduction)
- [运行数据库查询](#running-database-queries)
    - [分块结果](#chunking-results)
    - [延迟流式处理结果](#streaming-results-lazily)
    - [聚合](#aggregates)
- [Select 语句](#select-statements)
- [原生表达式](#raw-expressions)
- [连接](#joins)
- [联合](#unions)
- [基础 Where 子句](#basic-where-clauses)
    - [Where 子句](#where-clauses)
    - [Or Where 子句](#or-where-clauses)
    - [Where Not 子句](#where-not-clauses)
    - [Where Any / All / None 子句](#where-any-all-none-clauses)
    - [JSON Where 子句](#json-where-clauses)
    - [其他 Where 子句](#additional-where-clauses)
    - [逻辑分组](#logical-grouping)
- [高级 Where 子句](#advanced-where-clauses)
    - [Where Exists 子句](#where-exists-clauses)
    - [子查询 Where 子句](#subquery-where-clauses)
    - [全文 Where 子句](#full-text-where-clauses)
    - [向量相似性子句](#vector-similarity-clauses)
- [排序、分组、限制和偏移](#ordering-grouping-limit-and-offset)
    - [排序](#ordering)
    - [分组](#grouping)
    - [限制和偏移](#limit-and-offset)
- [条件子句](#conditional-clauses)
- [插入语句](#insert-statements)
    - [Upsert](#upserts)
- [更新语句](#update-statements)
    - [更新 JSON 列](#updating-json-columns)
    - [递增和递减](#increment-and-decrement)
- [删除语句](#delete-statements)
- [悲观锁](#pessimistic-locking)
- [可复用查询组件](#reusable-query-components)
- [调试](#debugging)

<a name="introduction"></a>
## 简介

Laravel 的数据库查询构造器提供了一个方便、流畅的接口来创建和运行数据库查询。它可用于执行应用程序中的大多数数据库操作，并且与 Laravel 支持的所有数据库系统完美配合。

Laravel 查询构造器使用 PDO 参数绑定来保护你的应用程序免受 SQL 注入攻击。无需清理或净化作为查询绑定传递给查询构造器的字符串。

> [!WARNING]
> PDO 不支持绑定列名。因此，你绝不应允许用户输入决定查询引用的列名，包括 “order by” 列。

> [!WARNING]
> where 子句中只有值会作为查询参数绑定。当向同时接受运算符和值的方法（如 `whereNot`、`whereRelation` 或 `wherePivot`）传递用户输入时，你应始终明确指定运算符。例如，使用 `whereNot('email', '=', $email)` 而不是 `whereNot('email', $email)`。当省略运算符时，这些方法可能会将 `<>` 之类的值解释为运算符。

<a name="running-database-queries"></a>
## 运行数据库查询

<a name="retrieving-all-rows-from-a-table"></a>
#### 从表中检索所有行

你可以使用 `DB` 门面提供的 `table` 方法开始查询。`table` 方法为给定表返回一个流畅的查询构造器实例，允许你在查询上链式添加更多约束，最后使用 `get` 方法检索查询结果：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show a list of all of the application's users.
     */
    public function index(): View
    {
        $users = DB::table('users')->get();

        return view('user.index', ['users' => $users]);
    }
}
```

`get` 方法返回一个 `Illuminate\Support\Collection` 实例，其中包含查询结果，每个结果都是 PHP `stdClass` 对象的实例。你可以通过将列作为对象的属性访问来获取每列的值：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->get();

foreach ($users as $user) {
    echo $user->name;
}
```

> [!NOTE]
> Laravel 集合提供了各种极其强大的方法来映射和缩减数据。有关 Laravel 集合的更多信息，请查看[集合文档](/docs/{{version}}/collections)。

<a name="retrieving-a-single-row-column-from-a-table"></a>
#### 从表中检索单行 / 单列

如果你只需要从数据库表中检索单行，可以使用 `DB` 门面的 `first` 方法。该方法将返回单个 `stdClass` 对象：

```php
$user = DB::table('users')->where('name', 'John')->first();

return $user->email;
```

如果你想从数据库表中检索单行，但在找不到匹配行时抛出 `Illuminate\Database\RecordNotFoundException`，可以使用 `firstOrFail` 方法。如果未捕获 `RecordNotFoundException`，将自动向客户端发送 404 HTTP 响应：

```php
$user = DB::table('users')->where('name', 'John')->firstOrFail();
```

如果你不需要整行，可以使用 `value` 方法从记录中提取单个值。该方法将直接返回该列的值：

```php
$email = DB::table('users')->where('name', 'John')->value('email');
```

`soleValue` 方法仅在恰好一行与查询匹配时检索该列的值。如果找不到匹配行，将抛出 `Illuminate\Database\RecordsNotFoundException`。如果匹配多行，将抛出 `Illuminate\Database\MultipleRecordsFoundException`：

```php
$email = DB::table('users')->where('name', 'John')->soleValue('email');
```

要根据 `id` 列值检索单行，请使用 `find` 方法：

```php
$user = DB::table('users')->find(3);
```

<a name="retrieving-a-list-of-column-values"></a>
#### 检索列值列表

如果你想检索包含单列值的 `Illuminate\Support\Collection` 实例，可以使用 `pluck` 方法。在此示例中，我们将检索用户标题的集合：

```php
use Illuminate\Support\Facades\DB;

$titles = DB::table('users')->pluck('title');

foreach ($titles as $title) {
    echo $title;
}
```

你可以通过向 `pluck` 方法提供第二个参数来指定结果集合用作键的列：

```php
$titles = DB::table('users')->pluck('title', 'name');

foreach ($titles as $name => $title) {
    echo $title;
}
```

<a name="chunking-results"></a>
### 分块结果

如果你需要处理数千条数据库记录，可以考虑使用 `DB` 门面提供的 `chunk` 方法。该方法一次检索一小块结果，并将每个块传递给闭包处理。例如，让我们每次以 100 条记录为一块来检索整个 `users` 表：

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    foreach ($users as $user) {
        // ...
    }
});
```

你可以通过从闭包中返回 `false` 来停止处理后续块：

```php
DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    // Process the records...

    return false;
});
```

如果你在分块结果的同时更新数据库记录，分块结果可能会以意想不到的方式发生变化。如果你计划在分块时更新检索到的记录，最好使用 `chunkById` 方法。该方法将根据记录的主键自动对结果分页：

```php
DB::table('users')->where('active', false)
    ->chunkById(100, function (Collection $users) {
        foreach ($users as $user) {
            DB::table('users')
                ->where('id', $user->id)
                ->update(['active' => true]);
        }
    });
```

由于 `chunkById` 和 `lazyById` 方法会向正在执行的查询添加它们自己的 “where” 条件，你通常应在闭包中[逻辑分组](#logical-grouping)自己的条件：

```php
DB::table('users')->where(function ($query) {
    $query->where('credits', 1)->orWhere('credits', 2);
})->chunkById(100, function (Collection $users) {
    foreach ($users as $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['credits' => 3]);
    }
});
```

> [!WARNING]
> 在分块回调内更新或删除记录时，对主键或外键的任何更改都可能影响分块查询。这可能导致记录未被包含在分块结果中。

<a name="streaming-results-lazily"></a>
### 延迟流式处理结果

`lazy` 方法的工作方式与[分块方法](#chunking-results)类似，都会分块执行查询。然而，`lazy()` 方法不是将每个块传递给回调，而是返回一个 [LazyCollection](/docs/{{version}}/collections#lazy-collections)，让你可以将结果作为单个流进行交互：

```php
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->lazy()->each(function (object $user) {
    // ...
});
```

同样，如果你计划在迭代检索到的记录时更新它们，最好使用 `lazyById` 或 `lazyByIdDesc` 方法。这些方法将根据记录的主键自动对结果分页：

```php
DB::table('users')->where('active', false)
    ->lazyById()->each(function (object $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['active' => true]);
    });
```

> [!WARNING]
> 在迭代记录时更新或删除记录，对主键或外键的任何更改都可能影响分块查询。这可能导致记录未被包含在结果中。

<a name="aggregates"></a>
### 聚合

查询构造器还提供了多种检索聚合值的方法，如 `count`、`max`、`min`、`avg` 和 `sum`。你可以在构造查询后调用这些方法中的任何一个：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->count();

$price = DB::table('orders')->max('price');
```

当然，你可以将这些方法与其他子句结合使用，以微调聚合值的计算方式：

```php
$price = DB::table('orders')
    ->where('finalized', 1)
    ->avg('price');
```

<a name="determining-if-records-exist"></a>
#### 判断记录是否存在

你可以使用 `exists` 和 `doesntExist` 方法来代替 `count` 方法判断是否存在符合查询约束的记录：

```php
if (DB::table('orders')->where('finalized', 1)->exists()) {
    // ...
}

if (DB::table('orders')->where('finalized', 1)->doesntExist()) {
    // ...
}
```

<a name="select-statements"></a>
## Select 语句

<a name="specifying-a-select-clause"></a>
#### 指定 Select 子句

你可能并不总是想从数据库表中选择所有列。使用 `select` 方法，你可以为查询指定自定义的 “select” 子句：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->select('name', 'email as user_email')
    ->get();
```

`distinct` 方法允许你强制查询返回不重复的结果：

```php
$users = DB::table('users')->distinct()->get();
```

如果你已经有一个查询构造器实例，并希望向其现有的 select 子句添加列，可以使用 `addSelect` 方法：

```php
$query = DB::table('users')->select('name');

$users = $query->addSelect('age')->get();
```

<a name="raw-expressions"></a>
## 原生表达式

有时你可能需要将任意字符串插入查询中。要创建原生字符串表达式，可以使用 `DB` 门面提供的 `raw` 方法：

```php
$users = DB::table('users')
    ->select(DB::raw('count(*) as user_count, status'))
    ->where('status', '<>', 1)
    ->groupBy('status')
    ->get();
```

> [!WARNING]
> 原生语句将作为字符串注入查询中，因此你应极其小心，避免造成 SQL 注入漏洞。

<a name="raw-methods"></a>
### 原生方法

你可以使用以下方法代替 `DB::raw` 方法，将原生表达式插入查询的各个部分。**请记住，Laravel 无法保证任何使用原生表达式的查询都能免受 SQL 注入漏洞的影响。**

<a name="selectraw"></a>
#### `selectRaw`

`selectRaw` 方法可用于替代 `addSelect(DB::raw(/* ... */))`。该方法接受一个可选的绑定数组作为第二个参数：

```php
$orders = DB::table('orders')
    ->selectRaw('price * ? as price_with_tax', [1.0825])
    ->get();
```

<a name="whereraw-orwhereraw"></a>
#### `whereRaw / orWhereRaw`

`whereRaw` 和 `orWhereRaw` 方法可用于将原生的 “where” 子句注入查询。这些方法接受一个可选的绑定数组作为第二个参数：

```php
$orders = DB::table('orders')
    ->whereRaw('price > IF(state = "TX", ?, 100)', [200])
    ->get();
```

<a name="havingraw-orhavingraw"></a>
#### `havingRaw / orHavingRaw`

`havingRaw` 和 `orHavingRaw` 方法可用于提供原生字符串作为 “having” 子句的值。这些方法接受一个可选的绑定数组作为第二个参数：

```php
$orders = DB::table('orders')
    ->select('department', DB::raw('SUM(price) as total_sales'))
    ->groupBy('department')
    ->havingRaw('SUM(price) > ?', [2500])
    ->get();
```

<a name="orderbyraw"></a>
#### `orderByRaw`

`orderByRaw` 方法可用于提供原生字符串作为 “order by” 子句的值：

```php
$orders = DB::table('orders')
    ->orderByRaw('updated_at - created_at DESC')
    ->get();
```

<a name="groupbyraw"></a>
#### `groupByRaw`

`groupByRaw` 方法可用于提供原生字符串作为 `group by` 子句的值：

```php
$orders = DB::table('orders')
    ->select('city', 'state')
    ->groupByRaw('city, state')
    ->get();
```

<a name="joins"></a>
## 连接

<a name="inner-join-clause"></a>
#### 内连接子句

查询构造器还可用于向查询添加连接子句。要执行基本的 “inner join”，可以在查询构造器实例上使用 `join` 方法。传递给 `join` 方法的第一个参数是你需要连接到的表名，其余参数指定连接的列约束。你甚至可以在单个查询中连接多个表：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->join('contacts', 'users.id', '=', 'contacts.user_id')
    ->join('orders', 'users.id', '=', 'orders.user_id')
    ->select('users.*', 'contacts.phone', 'orders.price')
    ->get();
```

<a name="left-join-right-join-clause"></a>
#### 左连接 / 右连接子句

如果你想执行 “left join” 或 “right join” 而不是 “inner join”，请使用 `leftJoin` 或 `rightJoin` 方法。这些方法具有与 `join` 方法相同的签名：

```php
$users = DB::table('users')
    ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();

$users = DB::table('users')
    ->rightJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();
```

<a name="cross-join-clause"></a>
#### 交叉连接子句

你可以使用 `crossJoin` 方法执行 “cross join”。交叉连接会在第一个表和连接的表之间生成笛卡尔积：

```php
$sizes = DB::table('sizes')
    ->crossJoin('colors')
    ->get();
```

<a name="advanced-join-clauses"></a>
#### 高级连接子句

你还可以指定更高级的连接子句。首先，将闭包作为第二个参数传递给 `join` 方法。该闭包将接收一个 `Illuminate\Database\Query\JoinClause` 实例，允许你指定 “join” 子句的约束：

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')->orOn(/* ... */);
    })
    ->get();
```

如果你想在连接中使用 “where” 子句，可以使用 `JoinClause` 实例提供的 `where` 和 `orWhere` 方法。这些方法不是比较两列，而是将列与值进行比较：

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')
            ->where('contacts.user_id', '>', 5);
    })
    ->get();
```

<a name="subquery-joins"></a>
#### 子查询连接

你可以使用 `joinSub`、`leftJoinSub` 和 `rightJoinSub` 方法将查询连接到子查询。这些方法均接收三个参数：子查询、其表别名，以及定义相关列的闭包。在此示例中，我们将检索用户集合，其中每条用户记录还包含该用户最近发布博客文章的 `created_at` 时间戳：

```php
$latestPosts = DB::table('posts')
    ->select('user_id', DB::raw('MAX(created_at) as last_post_created_at'))
    ->where('is_published', true)
    ->groupBy('user_id');

$users = DB::table('users')
    ->joinSub($latestPosts, 'latest_posts', function (JoinClause $join) {
        $join->on('users.id', '=', 'latest_posts.user_id');
    })->get();
```

<a name="lateral-joins"></a>
#### 横向连接

> [!WARNING]
> 目前 PostgreSQL、MySQL >= 8.0.14 和 SQL Server 支持横向连接。

你可以使用 `joinLateral` 和 `leftJoinLateral` 方法执行与子查询的 “lateral join”。这些方法均接收两个参数：子查询及其表别名。连接条件应在给定子查询的 `where` 子句中指定。横向连接针对每一行进行评估，并且可以引用子查询外部的列。

在此示例中，我们将检索用户集合以及每位用户最近的三篇博客文章。每位用户在结果集中最多可产生三行：每篇最近的博客文章一行。连接条件通过子查询中的 `whereColumn` 子句指定，引用当前用户行：

```php
$latestPosts = DB::table('posts')
    ->select('id as post_id', 'title as post_title', 'created_at as post_created_at')
    ->whereColumn('user_id', 'users.id')
    ->orderBy('created_at', 'desc')
    ->limit(3);

$users = DB::table('users')
    ->joinLateral($latestPosts, 'latest_posts')
    ->get();
```

<a name="unions"></a>
## 联合

查询构造器还提供了一个便捷的方法，将两个或多个查询“联合”起来。例如，你可以创建初始查询，并使用 `union` 方法将其与其他查询联合：

```php
use Illuminate\Support\Facades\DB;

$usersWithoutFirstName = DB::table('users')
    ->whereNull('first_name');

$users = DB::table('users')
    ->whereNull('last_name')
    ->union($usersWithoutFirstName)
    ->get();
```

除了 `union` 方法，查询构造器还提供了 `unionAll` 方法。使用 `unionAll` 方法合并的查询不会移除重复结果。`unionAll` 方法与 `union` 方法具有相同的方法签名。

<a name="basic-where-clauses"></a>
## 基础 Where 子句

<a name="where-clauses"></a>
### Where 子句

你可以使用查询构造器的 `where` 方法向查询添加 “where” 子句。`where` 方法最基本的调用需要三个参数。第一个参数是列名。第二个参数是运算符，可以是数据库支持的任何运算符。第三个参数是与列值比较的值。

例如，以下查询检索 `votes` 列的值等于 `100` 且 `age` 列的值大于 `35` 的用户：

```php
$users = DB::table('users')
    ->where('votes', '=', 100)
    ->where('age', '>', 35)
    ->get();
```

为方便起见，如果你想验证某列是否 `=` 给定值，可以将该值作为第二个参数传递给 `where` 方法。Laravel 将假定你想使用 `=` 运算符：

```php
$users = DB::table('users')->where('votes', 100)->get();
```

你还可以向 `where` 方法提供关联数组，以快速查询多个列：

```php
$users = DB::table('users')->where([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
])->get();
```

如前所述，你可以使用数据库系统支持的任何运算符：

```php
$users = DB::table('users')
    ->where('votes', '>=', 100)
    ->get();

$users = DB::table('users')
    ->where('votes', '<>', 100)
    ->get();

$users = DB::table('users')
    ->where('name', 'like', 'T%')
    ->get();
```

你还可以向 `where` 函数传递条件数组。数组的每个元素都应是一个包含通常传递给 `where` 方法的三个参数的数组：

```php
$users = DB::table('users')->where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
])->get();
```

> [!WARNING]
> PDO 不支持绑定列名。因此，你绝不应允许用户输入决定查询引用的列名，包括 “order by” 列。

> [!WARNING]
> MySQL 和 MariaDB 在字符串与数字比较时会自动将字符串类型转换为整数。在此过程中，非数字字符串会被转换为 `0`，这可能导致意外结果。例如，如果你的表有一个值为 `aaa` 的 `secret` 列，并且你运行 `User::where('secret', 0)`，该行将被返回。为避免这种情况，请确保在查询中使用之前将所有值转换为适当的类型。

<a name="or-where-clauses"></a>
### Or Where 子句

当链式调用查询构造器的 `where` 方法时，“where” 子句将使用 `and` 运算符连接在一起。但是，你可以使用 `orWhere` 方法使用 `or` 运算符将子句连接到查询。`orWhere` 方法接受与 `where` 方法相同的参数：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere('name', 'John')
    ->get();
```

如果你需要在括号内对 “or” 条件进行分组，可以将闭包作为第一个参数传递给 `orWhere` 方法：

```php
use Illuminate\Database\Query\Builder;

$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere(function (Builder $query) {
        $query->where('name', 'Abigail')
            ->where('votes', '>', 50);
        })
    ->get();
```

上面的示例将生成以下 SQL：

```sql
select * from users where votes > 100 or (name = 'Abigail' and votes > 50)
```

> [!WARNING]
> 你应始终对 `orWhere` 调用进行分组，以避免应用全局作用域时出现意外行为。

<a name="where-not-clauses"></a>
### Where Not 子句

`whereNot` 和 `orWhereNot` 方法可用于对给定的一组查询约束取反。例如，以下查询排除正在清仓或价格低于十的产品：

```php
$products = DB::table('products')
    ->whereNot(function (Builder $query) {
        $query->where('clearance', true)
            ->orWhere('price', '<', 10);
        })
    ->get();
```

`whereNot` 和 `orWhereNot` 方法也接受列、运算符和值：

```php
$users = DB::table('users')
    ->whereNot('email', '=', $email)
    ->get();
```

<a name="where-any-all-none-clauses"></a>
### Where Any / All / None 子句

有时你可能需要将相同的查询约束应用于多个列。例如，你可能希望检索给定列表中任意列 `LIKE` 给定值的所有记录。你可以使用 `whereAny` 方法来实现：

```php
$users = DB::table('users')
    ->where('active', true)
    ->whereAny([
        'name',
        'email',
        'phone',
    ], 'like', 'Example%')
    ->get();
```

上面的查询将生成以下 SQL：

```sql
SELECT *
FROM users
WHERE active = true AND (
    name LIKE 'Example%' OR
    email LIKE 'Example%' OR
    phone LIKE 'Example%'
)
```

类似地，`whereAll` 方法可用于检索所有给定列均匹配给定约束的记录：

```php
$posts = DB::table('posts')
    ->where('published', true)
    ->whereAll([
        'title',
        'content',
    ], 'like', '%Laravel%')
    ->get();
```

上面的查询将生成以下 SQL：

```sql
SELECT *
FROM posts
WHERE published = true AND (
    title LIKE '%Laravel%' AND
    content LIKE '%Laravel%'
)
```

`whereNone` 方法可用于检索所有给定列均不匹配给定约束的记录：

```php
$albums = DB::table('albums')
    ->where('published', true)
    ->whereNone([
        'title',
        'lyrics',
        'tags',
    ], 'like', '%explicit%')
    ->get();
```

上面的查询将生成以下 SQL：

```sql
SELECT *
FROM albums
WHERE published = true AND NOT (
    title LIKE '%explicit%' OR
    lyrics LIKE '%explicit%' OR
    tags LIKE '%explicit%'
)
```

<a name="json-where-clauses"></a>
### JSON Where 子句

Laravel 还支持在提供 JSON 列类型支持的数据库上查询 JSON 列类型。目前，这包括 MariaDB 10.3+、MySQL 8.0+、PostgreSQL 12.0+、SQL Server 2017+ 和 SQLite 3.39.0+。要查询 JSON 列，请使用 `->` 运算符：

```php
$users = DB::table('users')
    ->where('preferences->dining->meal', 'salad')
    ->get();

$users = DB::table('users')
    ->whereIn('preferences->dining->meal', ['pasta', 'salad', 'sandwiches'])
    ->get();
```

你可以使用 `whereJsonContains` 和 `whereJsonDoesntContain` 方法查询 JSON 数组：

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', 'en')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', 'en')
    ->get();
```

如果你的应用程序使用 MariaDB、MySQL 或 PostgreSQL 数据库，你可以向 `whereJsonContains` 和 `whereJsonDoesntContain` 方法传递值数组：

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', ['en', 'de'])
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', ['en', 'de'])
    ->get();
```

此外，你可以使用 `whereJsonContainsKey` 或 `whereJsonDoesntContainKey` 方法检索包含或不包含 JSON 键的结果：

```php
$users = DB::table('users')
    ->whereJsonContainsKey('preferences->dietary_requirements')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContainKey('preferences->dietary_requirements')
    ->get();
```

最后，你可以使用 `whereJsonLength` 方法按其长度查询 JSON 数组：

```php
$users = DB::table('users')
    ->whereJsonLength('options->languages', 0)
    ->get();

$users = DB::table('users')
    ->whereJsonLength('options->languages', '>', 1)
    ->get();
```

<a name="additional-where-clauses"></a>
### 其他 Where 子句

**whereLike / orWhereLike / whereNotLike / orWhereNotLike**

`whereLike` 方法允许你向查询添加 “LIKE” 子句以进行模式匹配。这些方法提供了一种与数据库无关的字符串匹配查询方式，并能够切换是否区分大小写。默认情况下，字符串匹配不区分大小写：

```php
$users = DB::table('users')
    ->whereLike('name', '%John%')
    ->get();
```

你可以通过 `caseSensitive` 参数启用区分大小写的搜索：

```php
$users = DB::table('users')
    ->whereLike('name', '%John%', caseSensitive: true)
    ->get();
```

`orWhereLike` 方法允许你添加带有 LIKE 条件的 “or” 子句：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereLike('name', '%John%')
    ->get();
```

`whereNotLike` 方法允许你向查询添加 “NOT LIKE” 子句：

```php
$users = DB::table('users')
    ->whereNotLike('name', '%John%')
    ->get();
```

类似地，你可以使用 `orWhereNotLike` 添加带有 NOT LIKE 条件的 “or” 子句：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereNotLike('name', '%John%')
    ->get();
```

> [!WARNING]
> SQL Server 目前不支持 `whereLike` 的区分大小写搜索选项。

**whereIn / whereNotIn / orWhereIn / orWhereNotIn**

`whereIn` 方法验证给定列的值是否包含在给定数组中：

```php
$users = DB::table('users')
    ->whereIn('id', [1, 2, 3])
    ->get();
```

`whereNotIn` 方法验证给定列的值是否不包含在给定数组中：

```php
$users = DB::table('users')
    ->whereNotIn('id', [1, 2, 3])
    ->get();
```

你还可以提供查询对象作为 `whereIn` 方法的第二个参数：

```php
$activeUsers = DB::table('users')->select('id')->where('is_active', 1);

$comments = DB::table('comments')
    ->whereIn('user_id', $activeUsers)
    ->get();
```

上面的示例将生成以下 SQL：

```sql
select * from comments where user_id in (
    select id
    from users
    where is_active = 1
)
```

> [!NOTE]
> 如果你要向查询添加大量整数绑定数组，可以使用 `whereIntegerInRaw` 或 `whereIntegerNotInRaw` 方法大幅减少内存使用。

**whereBetween / orWhereBetween**

`whereBetween` 方法验证列的值是否位于两个值之间：

```php
$users = DB::table('users')
    ->whereBetween('votes', [1, 100])
    ->get();
```

**whereNotBetween / orWhereNotBetween**

`whereNotBetween` 方法验证列的值是否位于两个值之外：

```php
$users = DB::table('users')
    ->whereNotBetween('votes', [1, 100])
    ->get();
```

**whereBetweenColumns / whereNotBetweenColumns / orWhereBetweenColumns / orWhereNotBetweenColumns**

`whereBetweenColumns` 方法验证列的值是否位于同一表行中两列的值之间：

```php
$patients = DB::table('patients')
    ->whereBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

`whereNotBetweenColumns` 方法验证列的值是否位于同一表行中两列的值范围之外：

```php
$patients = DB::table('patients')
    ->whereNotBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

**whereValueBetween / whereValueNotBetween / orWhereValueBetween / orWhereValueNotBetween**

`whereValueBetween` 方法验证给定值是否位于同一表行中两个同类型列的值之间：

```php
$products = DB::table('products')
    ->whereValueBetween(100, ['min_price', 'max_price'])
    ->get();
```

`whereValueNotBetween` 方法验证给定值是否落在同一表行中两个列的值范围之外：

```php
$products = DB::table('products')
    ->whereValueNotBetween(100, ['min_price', 'max_price'])
    ->get();
```

**whereNull / whereNotNull / orWhereNull / orWhereNotNull**

`whereNull` 方法验证给定列的值为 `NULL`：

```php
$users = DB::table('users')
    ->whereNull('updated_at')
    ->get();
```

`whereNotNull` 方法验证列的值不为 `NULL`：

```php
$users = DB::table('users')
    ->whereNotNull('updated_at')
    ->get();
```

**whereNullSafeEquals / orWhereNullSafeEquals**

`whereNullSafeEquals` 和 `orWhereNullSafeEquals` 方法可用于将列的值与给定值进行比较，同时将两个 `NULL` 值视为相等：

```php
$lastLoginIp = $request->input('last_login_ip');

$users = DB::table('users')
    ->whereNullSafeEquals('last_login_ip', $lastLoginIp)
    ->get();
```

**whereDate / whereMonth / whereDay / whereYear / whereTime**

`whereDate` 方法可用于将列的值与日期进行比较：

```php
$users = DB::table('users')
    ->whereDate('created_at', '2016-12-31')
    ->get();
```

`whereMonth` 方法可用于将列的值与特定月份进行比较：

```php
$users = DB::table('users')
    ->whereMonth('created_at', '12')
    ->get();
```

`whereDay` 方法可用于将列的值与月份中的特定日期进行比较：

```php
$users = DB::table('users')
    ->whereDay('created_at', '31')
    ->get();
```

`whereYear` 方法可用于将列的值与特定年份进行比较：

```php
$users = DB::table('users')
    ->whereYear('created_at', '2016')
    ->get();
```

`whereTime` 方法可用于将列的值与特定时间进行比较：

```php
$users = DB::table('users')
    ->whereTime('created_at', '=', '11:20:45')
    ->get();
```

**wherePast / whereFuture / whereToday / whereBeforeToday / whereAfterToday**

`wherePast` 和 `whereFuture` 方法可用于判断列的值是在过去还是未来：

```php
$invoices = DB::table('invoices')
    ->wherePast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereFuture('due_at')
    ->get();
```

`whereNowOrPast` 和 `whereNowOrFuture` 方法可用于判断列的值是否在过去或未来，包括当前日期和时间：

```php
$invoices = DB::table('invoices')
    ->whereNowOrPast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereNowOrFuture('due_at')
    ->get();
```

`whereToday`、`whereBeforeToday` 和 `whereAfterToday` 方法可分别用于判断列的值是否为今天、今天之前或今天之后：

```php
$invoices = DB::table('invoices')
    ->whereToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereBeforeToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereAfterToday('due_at')
    ->get();
```

类似地，`whereTodayOrBefore` 和 `whereTodayOrAfter` 方法可用于判断列的值是否在今天之前或今天之后，包括今天的日期：

```php
$invoices = DB::table('invoices')
    ->whereTodayOrBefore('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereTodayOrAfter('due_at')
    ->get();
```

**whereColumn / orWhereColumn**

`whereColumn` 方法可用于验证两个列是否相等：

```php
$users = DB::table('users')
    ->whereColumn('first_name', 'last_name')
    ->get();
```

你还可以向 `whereColumn` 方法传递比较运算符：

```php
$users = DB::table('users')
    ->whereColumn('updated_at', '>', 'created_at')
    ->get();
```

你还可以向 `whereColumn` 方法传递列比较数组。这些条件将使用 `and` 运算符连接：

```php
$users = DB::table('users')
    ->whereColumn([
        ['first_name', '=', 'last_name'],
        ['updated_at', '>', 'created_at'],
    ])->get();
```

<a name="logical-grouping"></a>
### 逻辑分组

有时你可能需要在括号内将多个 “where” 子句分组，以实现查询所需的逻辑分组。事实上，你通常应始终在括号内对 `orWhere` 方法的调用进行分组，以避免意外的查询行为。为此，你可以将闭包传递给 `where` 方法：

```php
$users = DB::table('users')
    ->where('name', '=', 'John')
    ->where(function (Builder $query) {
        $query->where('votes', '>', 100)
            ->orWhere('title', '=', 'Admin');
    })
    ->get();
```

如你所见，将闭包传递给 `where` 方法会指示查询构造器开始一个约束组。该闭包将接收一个查询构造器实例，你可以使用该实例设置应包含在括号组内的约束。上面的示例将生成以下 SQL：

```sql
select * from users where name = 'John' and (votes > 100 or title = 'Admin')
```

> [!WARNING]
> 你应始终对 `orWhere` 调用进行分组，以避免应用全局作用域时出现意外行为。

<a name="advanced-where-clauses"></a>
## 高级 Where 子句

<a name="where-exists-clauses"></a>
### Where Exists 子句

`whereExists` 方法允许你编写 “where exists” SQL 子句。`whereExists` 方法接受一个闭包，该闭包将接收一个查询构造器实例，允许你定义应放置在 “exists” 子句内的查询：

```php
$users = DB::table('users')
    ->whereExists(function (Builder $query) {
        $query->select(DB::raw(1))
            ->from('orders')
            ->whereColumn('orders.user_id', 'users.id');
    })
    ->get();
```

或者，你可以向 `whereExists` 方法提供查询对象而不是闭包：

```php
$orders = DB::table('orders')
    ->select(DB::raw(1))
    ->whereColumn('orders.user_id', 'users.id');

$users = DB::table('users')
    ->whereExists($orders)
    ->get();
```

上面的两个示例都将生成以下 SQL：

```sql
select * from users
where exists (
    select 1
    from orders
    where orders.user_id = users.id
)
```

<a name="subquery-where-clauses"></a>
### 子查询 Where 子句

有时你可能需要构造一个 “where” 子句，将子查询的结果与给定值进行比较。你可以通过向 `where` 方法传递闭包和值来实现。例如，以下查询将检索具有给定类型的最新 “membership” 的所有用户；

```php
use App\Models\User;
use Illuminate\Database\Query\Builder;

$users = User::where(function (Builder $query) {
    $query->select('type')
        ->from('membership')
        ->whereColumn('membership.user_id', 'users.id')
        ->orderByDesc('membership.start_date')
        ->limit(1);
}, 'Pro')->get();
```

或者，你可能需要构造一个 “where” 子句，将列与子查询的结果进行比较。你可以通过向 `where` 方法传递列、运算符和闭包来实现。例如，以下查询将检索金额低于平均水平的所有收入记录；

```php
use App\Models\Income;
use Illuminate\Database\Query\Builder;

$incomes = Income::where('amount', '<', function (Builder $query) {
    $query->selectRaw('avg(i.amount)')->from('incomes as i');
})->get();
```

<a name="full-text-where-clauses"></a>
### 全文 Where 子句

> [!WARNING]
> 目前 MariaDB、MySQL 和 PostgreSQL 支持全文 where 子句。

`whereFullText` 和 `orWhereFullText` 方法可用于为具有[全文索引](/docs/{{version}}/migrations#available-index-types)的列向查询添加全文 “where” 子句。Laravel 会将这些方法转换为底层数据库系统的相应 SQL。例如，对于使用 MariaDB 或 MySQL 的应用程序，将生成 `MATCH AGAINST` 子句：

```php
$users = DB::table('users')
    ->whereFullText('bio', 'web developer')
    ->get();
```

<a name="vector-similarity-clauses"></a>
### 向量相似性子句

> [!NOTE]
> 目前，使用 `pgvector` 扩展的 PostgreSQL 连接和 MariaDB 11.7 或更高版本支持向量相似性子句。有关定义向量列和索引的信息，请查阅[迁移文档](/docs/{{version}}/migrations#available-column-types)。

`whereVectorSimilarTo` 方法按与给定向量的余弦相似度过滤结果，并按相关性排序结果。`minSimilarity` 阈值应为 `0.0` 到 `1.0` 之间的值，其中 `1.0` 表示完全相同：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

当给定纯字符串作为向量参数时，Laravel 将使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk#embeddings) 自动为其生成嵌入：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

默认情况下，`whereVectorSimilarTo` 还会按距离对结果排序（最相似的在前）。你可以通过将 `false` 作为 `order` 参数传递来禁用此排序：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4, order: false)
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();
```

如果你需要更多控制，可以独立使用 `selectVectorDistance`、`whereVectorDistanceLessThan` 和 `orderByVectorDistance` 方法：

```php
$documents = DB::table('documents')
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

使用 PostgreSQL 时，必须先加载 `pgvector` 扩展才能创建 `vector` 列：

```php
Schema::ensureVectorExtensionExists();
```

<a name="ordering-grouping-limit-and-offset"></a>
## 排序、分组、限制和偏移量

<a name="ordering"></a>
### 排序

<a name="orderby"></a>
#### `orderBy` 方法

`orderBy` 方法允许你按给定列对查询结果进行排序。`orderBy` 方法接受的第一个参数应是你希望排序的列，而第二个参数决定排序方向，可以是 `asc` 或 `desc`：

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->get();
```

要按多个列排序，你只需根据需要多次调用 `orderBy`：

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->orderBy('email', 'asc')
    ->get();
```

排序方向是可选的，默认为升序。如果你想按降序排序，可以为 `orderBy` 方法指定第二个参数，或者直接使用 `orderByDesc`：

```php
$users = DB::table('users')
    ->orderByDesc('verified_at')
    ->get();
```

最后，还可以使用 `->` 运算符按 JSON 列中的值对结果排序：

```php
$corporations = DB::table('corporations')
    ->where('country', 'US')
    ->orderBy('location->state')
    ->get();
```

<a name="latest-oldest"></a>
#### `latest` 和 `oldest` 方法

`latest` 和 `oldest` 方法允许你按日期轻松对结果排序。默认情况下，结果将按表的 `created_at` 列排序。或者，你可以传递希望排序的列名：

```php
$user = DB::table('users')
    ->latest()
    ->first();
```

<a name="sequence-ordering"></a>
#### 序列排序

`inOrderOf` 方法允许你使用值序列（如字符串或枚举）对查询结果排序：

```php
$orders = DB::table('orders')
    ->inOrderOf('status', [OrderStatus::Shipped, OrderStatus::Delivered, OrderStatus::Cancelled])
    ->get();
```

<a name="random-ordering"></a>
#### 随机排序

`inRandomOrder` 方法可用于随机排序查询结果。例如，你可以使用此方法获取随机用户：

```php
$randomUser = DB::table('users')
    ->inRandomOrder()
    ->first();
```

<a name="removing-existing-orderings"></a>
#### 移除现有排序

`reorder` 方法移除之前应用于查询的所有 “order by” 子句：

```php
$query = DB::table('users')->orderBy('name');

$unorderedUsers = $query->reorder()->get();
```

在调用 `reorder` 方法时，你可以传递列和方向，以移除所有现有的 “order by” 子句并对查询应用全新的排序：

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorder('email', 'desc')->get();
```

为方便起见，你可以使用 `reorderDesc` 方法按降序重新排序查询结果：

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorderDesc('email')->get();
```

<a name="grouping"></a>
### 分组

<a name="groupby-having"></a>
#### `groupBy` 和 `having` 方法

正如你所料，`groupBy` 和 `having` 方法可用于对查询结果进行分组。`having` 方法的签名与 `where` 方法类似：

```php
$users = DB::table('users')
    ->groupBy('account_id')
    ->having('account_id', '>', 100)
    ->get();
```

你可以使用 `havingBetween` 方法筛选给定范围内的结果：

```php
$report = DB::table('orders')
    ->selectRaw('count(id) as number_of_orders, customer_id')
    ->groupBy('customer_id')
    ->havingBetween('number_of_orders', [5, 15])
    ->get();
```

你可以向 `groupBy` 方法传递多个参数以按多个列分组：

```php
$users = DB::table('users')
    ->groupBy('first_name', 'status')
    ->having('account_id', '>', 100)
    ->get();
```

要构建更高级的 `having` 语句，请参阅 [havingRaw](#raw-methods) 方法。

<a name="limit-and-offset"></a>
### 限制和偏移量

你可以使用 `limit` 和 `offset` 方法限制查询返回的结果数量，或跳过查询中给定数量的结果：

```php
$users = DB::table('users')
    ->offset(10)
    ->limit(5)
    ->get();
```

<a name="conditional-clauses"></a>
## 条件子句

有时你可能希望根据另一个条件将某些查询子句应用于查询。例如，你可能只想在传入的 HTTP 请求中存在给定输入值时应用 `where` 语句。你可以使用 `when` 方法来实现：

```php
$role = $request->input('role');

$users = DB::table('users')
    ->when($role, function (Builder $query, string $role) {
        $query->where('role_id', $role);
    })
    ->get();
```

`when` 方法仅在第一个参数为 `true` 时执行给定闭包。如果第一个参数为 `false`，则不会执行该闭包。因此，在上面的示例中，只有在传入请求中存在 `role` 字段且其求值为 `true` 时，才会调用传递给 `when` 方法的闭包。

你可以将另一个闭包作为第三个参数传递给 `when` 方法。该闭包仅在第一个参数求值为 `false` 时执行。为了说明如何使用此功能，我们将使用它来配置查询的默认排序：

```php
$sortByVotes = $request->boolean('sort_by_votes');

$users = DB::table('users')
    ->when($sortByVotes, function (Builder $query, bool $sortByVotes) {
        $query->orderBy('votes');
    }, function (Builder $query) {
        $query->orderBy('name');
    })
    ->get();
```

<a name="insert-statements"></a>
## 插入语句

查询构造器还提供了一个 `insert` 方法，可用于将记录插入数据库表。`insert` 方法接受列名和值的数组：

```php
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

你可以通过传递嵌套数组一次插入多条记录。每个数组代表应插入表中的一条记录：

```php
DB::table('users')->insert([
    ['email' => 'picard@example.com', 'votes' => 0],
    ['email' => 'janeway@example.com', 'votes' => 0],
]);
```

`insertOrIgnore` 方法在将记录插入数据库时会忽略错误。使用此方法时，你应注意重复记录错误将被忽略，并且根据数据库引擎的不同，其他类型的错误也可能被忽略。例如，`insertOrIgnore` 将[绕过 MySQL 的严格模式](https://dev.mysql.com/doc/refman/en/sql-mode.html#ignore-effect-on-execution)：

```php
DB::table('users')->insertOrIgnore([
    ['id' => 1, 'email' => 'sisko@example.com'],
    ['id' => 2, 'email' => 'archer@example.com'],
]);
```

`insertUsing` 方法将使用子查询确定应插入的数据，同时向表中插入新记录：

```php
DB::table('pruned_users')->insertUsing([
    'id', 'name', 'email', 'email_verified_at'
], DB::table('users')->select(
    'id', 'name', 'email', 'email_verified_at'
)->where('updated_at', '<=', now()->minus(months: 1)));
```

<a name="auto-incrementing-ids"></a>
#### 自增 ID

如果表具有自增 id，请使用 `insertGetId` 方法插入记录，然后检索该 ID：

```php
$id = DB::table('users')->insertGetId(
    ['email' => 'john@example.com', 'votes' => 0]
);
```

> [!WARNING]
> 使用 PostgreSQL 时，`insertGetId` 方法期望自增列命名为 `id`。如果你想从不同的 “序列” 检索 ID，可以将列名作为第二个参数传递给 `insertGetId` 方法。

<a name="upserts"></a>
### Upsert

`upsert` 方法将插入不存在的记录，并使用你指定的新值更新已存在的记录。该方法的第一个参数包含要插入或更新的值，第二个参数列出在关联表中唯一标识记录的列。该方法的第三个也是最后一个参数是一个列数组，如果数据库中已存在匹配记录，则应更新这些列：

```php
DB::table('flights')->upsert(
    [
        ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
        ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
    ],
    ['departure', 'destination'],
    ['price']
);
```

在上面的示例中，Laravel 将尝试插入两条记录。如果已存在具有相同 `departure` 和 `destination` 列值的记录，Laravel 将更新该记录的 `price` 列。

> [!WARNING]
> 除 SQL Server 外，所有数据库都要求 `upsert` 方法第二个参数中的列具有 “主” 或 “唯一” 索引。此外，MariaDB 和 MySQL 数据库驱动程序忽略 `upsert` 方法的第二个参数，并始终使用表的 “主” 和 “唯一” 索引来检测现有记录。

<a name="update-statements"></a>
## 更新语句

除了将记录插入数据库外，查询构造器还可以使用 `update` 方法更新现有记录。`update` 方法与 `insert` 方法一样，接受列和值对的数组，指示要更新的列。`update` 方法返回受影响的行数。你可以使用 `where` 子句约束 `update` 查询：

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['votes' => 1]);
```

<a name="update-or-insert"></a>
#### 更新或插入

有时你可能想更新数据库中的现有记录，或者在不存在匹配记录时创建它。在这种情况下，可以使用 `updateOrInsert` 方法。`updateOrInsert` 方法接受两个参数：用于查找记录的条件数组，以及指示要更新的列的列和值对数组。

`updateOrInsert` 方法将尝试使用第一个参数的列和值对定位匹配的数据库记录。如果记录存在，则将使用第二个参数中的值更新它。如果找不到记录，则将使用两个参数合并后的属性插入一条新记录：

```php
DB::table('users')
    ->updateOrInsert(
        ['email' => 'john@example.com', 'name' => 'John'],
        ['votes' => '2']
    );
```

你可以向 `updateOrInsert` 方法提供闭包，以便根据是否存在匹配记录来自定义要更新或插入到数据库中的属性：

```php
DB::table('users')->updateOrInsert(
    ['user_id' => $user_id],
    fn ($exists) => $exists ? [
        'name' => $data['name'],
        'email' => $data['email'],
    ] : [
        'name' => $data['name'],
        'email' => $data['email'],
        'marketable' => true,
    ],
);
```

<a name="updating-json-columns"></a>
### 更新 JSON 列

更新 JSON 列时，应使用 `->` 语法更新 JSON 对象中的相应键。MariaDB 10.3+、MySQL 5.7+ 和 PostgreSQL 9.5+ 支持此操作：

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['options->enabled' => true]);
```

<a name="increment-and-decrement"></a>
### 递增和递减

查询构造器还提供了便捷的方法来递增或递减给定列的值。这两个方法都至少接受一个参数：要修改的列。可以提供第二个参数来指定列应递增或递减的幅度：

```php
DB::table('users')->increment('votes');

DB::table('users')->increment('votes', 5);

DB::table('users')->decrement('votes');

DB::table('users')->decrement('votes', 5);
```

如果需要，你还可以指定在递增或递减操作期间要更新的其他列：

```php
DB::table('users')->increment('votes', 1, ['name' => 'John']);
```

此外，你可以使用 `incrementEach` 和 `decrementEach` 方法一次递增或递减多个列：

```php
DB::table('users')->incrementEach([
    'votes' => 5,
    'balance' => 100,
]);
```

<a name="delete-statements"></a>
## 删除语句

查询构造器的 `delete` 方法可用于从表中删除记录。`delete` 方法返回受影响的行数。你可以在调用 `delete` 方法之前添加 “where” 子句来约束 `delete` 语句：

```php
$deleted = DB::table('users')->delete();

$deleted = DB::table('users')->where('votes', '>', 100)->delete();
```

<a name="pessimistic-locking"></a>
## 悲观锁

查询构造器还包括一些函数，帮助你在执行 `select` 语句时实现 “悲观锁”。要执行带有 “共享锁” 的语句，可以调用 `sharedLock` 方法。共享锁可防止选中的行在你的事务提交之前被修改：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->sharedLock()
    ->get();
```

或者，你可以使用 `lockForUpdate` 方法。“for update” 锁可防止选中的记录被修改，也防止它们被另一个共享锁选中：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForUpdate()
    ->get();
```

使用 PostgreSQL 时，可以使用 `lockForNoKeyUpdate` 方法获取较弱的“for no key update”锁。此锁仍会阻止选中的记录被修改，但它不会阻止向其他表插入记录，即使这些表的外键引用了这些记录。在其他数据库上，此方法的行为与 `lockForUpdate` 相同：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForNoKeyUpdate()
    ->get();
```

虽然并非强制，但建议将悲观锁放在[事务](/docs/{{version}}/database#database-transactions)中。这确保检索到的数据在整个操作完成之前保持数据库中的原始状态。如果发生失败，事务将回滚所有更改并自动释放锁：

```php
DB::transaction(function () {
    $sender = DB::table('users')
        ->lockForUpdate()
        ->find(1);

    $receiver = DB::table('users')
        ->lockForUpdate()
        ->find(2);

    if ($sender->balance < 100) {
        throw new RuntimeException('Balance too low.');
    }

    DB::table('users')
        ->where('id', $sender->id)
        ->update([
            'balance' => $sender->balance - 100
        ]);

    DB::table('users')
        ->where('id', $receiver->id)
        ->update([
            'balance' => $receiver->balance + 100
        ]);
});
```

<a name="reusable-query-components"></a>
## 可复用查询组件

如果你的应用程序中存在多处重复的查询逻辑，你可以使用查询构造器的 `tap` 和 `pipe` 方法将该逻辑提取到可复用对象中。假设你的应用程序中有以下两个不同的查询：

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->orderByDesc('price')
    ->get();

// ...

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

你可能希望将查询之间共有的目的地筛选提取到一个可复用对象中：

```php
<?php

namespace App\Scopes;

use Illuminate\Database\Query\Builder;

class DestinationFilter
{
    public function __construct(
        private ?string $destination,
    ) {
        //
    }

    public function __invoke(Builder $query): void
    {
        $query->when($this->destination, function (Builder $query) {
            $query->where('destination', $this->destination);
        });
    }
}
```

然后，你可以使用查询构造器的 `tap` 方法将该对象的逻辑应用于查询：

```php
use App\Scopes\DestinationFilter;
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->orderByDesc('price')
    ->get();

// ...

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

<a name="query-pipes"></a>
#### 查询管道

`tap` 方法将始终返回查询构造器。如果你想提取一个执行查询并返回另一个值的对象，可以使用 `pipe` 方法代替。

考虑以下查询对象，它包含整个应用程序中通用的[分页](/docs/{{version}}/pagination)逻辑。与将查询条件应用于查询的 `DestinationFilter` 不同，`Paginate` 对象执行查询并返回分页器实例：

```php
<?php

namespace App\Scopes;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Query\Builder;

class Paginate
{
    public function __construct(
        private string $sortBy = 'timestamp',
        private string $sortDirection = 'desc',
        private int $perPage = 25,
    ) {
        //
    }

    public function __invoke(Builder $query): LengthAwarePaginator
    {
        return $query->orderBy($this->sortBy, $this->sortDirection)
            ->paginate($this->perPage, pageName: 'p');
    }
}
```

使用查询构造器的 `pipe` 方法，我们可以利用此对象应用共享的分页逻辑：

```php
$flights = DB::table('flights')
    ->tap(new DestinationFilter($destination))
    ->pipe(new Paginate);
```

<a name="debugging"></a>
## 调试

你可以在构建查询时使用 `dd` 和 `dump` 方法打印当前查询绑定和 SQL。`dd` 方法将显示调试信息，然后停止执行请求。`dump` 方法将显示调试信息，但允许请求继续执行：

```php
DB::table('users')->where('votes', '>', 100)->dd();

DB::table('users')->where('votes', '>', 100)->dump();
```

可以在查询上调用 `dumpRawSql` 和 `ddRawSql` 方法，打印已正确替换所有参数绑定的查询 SQL：

```php
DB::table('users')->where('votes', '>', 100)->dumpRawSql();

DB::table('users')->where('votes', '>', 100)->ddRawSql();
```
