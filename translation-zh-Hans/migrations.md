# 数据库：迁移

- [简介](#introduction)
- [生成迁移](#generating-migrations)
    - [压缩迁移](#squashing-migrations)
- [迁移结构](#migration-structure)
- [运行迁移](#running-migrations)
    - [回滚迁移](#rolling-back-migrations)
- [表](#tables)
    - [创建表](#creating-tables)
    - [更新表](#updating-tables)
    - [重命名 / 删除表](#renaming-and-dropping-tables)
- [列](#columns)
    - [创建列](#creating-columns)
    - [可用的列类型](#available-column-types)
    - [列修饰符](#column-modifiers)
    - [修改列](#modifying-columns)
    - [重命名列](#renaming-columns)
    - [删除列](#dropping-columns)
- [索引](#indexes)
    - [创建索引](#creating-indexes)
    - [重命名索引](#renaming-indexes)
    - [删除索引](#dropping-indexes)
    - [外键约束](#foreign-key-constraints)
- [事件](#events)

<a name="introduction"></a>
## 简介

迁移就像是数据库的版本控制，允许您的团队定义和共享应用程序的数据库 schema 定义。如果您曾经在从源代码控制中拉取更改后，不得不让队友手动向其本地数据库 schema 添加列，那么您就遇到了数据库迁移所解决的问题。

Laravel 的 `Schema` [门面](/docs/{{version}}/facades)提供与数据库无关的支持，用于在 Laravel 支持的所有数据库系统上创建和操作表。通常，迁移会使用此门面来创建和修改数据库表和列。

<a name="generating-migrations"></a>
## 生成迁移

您可以使用 `make:migration` [Artisan 命令](/docs/{{version}}/artisan)来生成数据库迁移。新的迁移将放置在 `database/migrations` 目录中。每个迁移文件名都包含一个时间戳，使 Laravel 能够确定迁移的顺序：

```shell
php artisan make:migration create_flights_table
```

Laravel 将使用迁移的名称来尝试推测表名，以及该迁移是否将创建新表。如果 Laravel 能够从迁移名称中确定表名，Laravel 会在生成的迁移文件中预填充指定的表。否则，您只需在迁移文件中手动指定表。

如果您想为生成的迁移指定自定义路径，可以在执行 `make:migration` 命令时使用 `--path` 选项。给定的路径应相对于应用程序的基础路径。

> [!NOTE]
> 可以使用[存根发布](/docs/{{version}}/artisan#stub-customization)自定义迁移存根。

<a name="squashing-migrations"></a>
### 压缩迁移

在构建应用程序时，您可能会随着时间的推移积累越来越多的迁移。这可能会导致您的 `database/migrations` 目录变得臃肿，其中可能包含数百个迁移。如果您愿意，可以将迁移“压缩”为一个 SQL 文件。要开始使用，请执行 `schema:dump` 命令：

```shell
php artisan schema:dump

# Dump the current database schema and prune all existing migrations...
php artisan schema:dump --prune
```

当您执行此命令时，Laravel 会在应用程序的 `database/schema` 目录中写入一个“schema”文件。schema 文件的名称将对应于数据库连接。现在，当您尝试迁移数据库且尚未执行其他任何迁移时，Laravel 将首先执行您所使用的数据库连接的 schema 文件中的 SQL 语句。执行 schema 文件的 SQL 语句后，Laravel 将执行不属于 schema 转储的任何剩余迁移。

如果应用程序的测试使用的数据库连接与您在本地开发期间通常使用的连接不同，则应确保使用该数据库连接转储了 schema 文件，以便测试能够构建数据库。您可能希望在转储您在本地开发期间通常使用的数据库连接之后执行此操作：

```shell
php artisan schema:dump
php artisan schema:dump --database=testing --prune
```

您应该将数据库 schema 文件提交到源代码控制中，以便团队中的其他新开发者可以快速创建应用程序的初始数据库结构。

> [!WARNING]
> 迁移压缩仅适用于 MariaDB、MySQL、PostgreSQL 和 SQLite 数据库，并使用数据库的命令行客户端。

<a name="migration-structure"></a>
## 迁移结构

迁移类包含两个方法：`up` 和 `down`。`up` 方法用于向数据库添加新表、列或索引，而 `down` 方法应反转 `up` 方法执行的操作。

在这两个方法中，您都可以使用 Laravel schema 构建器来富有表现力地创建和修改表。要了解 `Schema` 构建器上可用的所有方法，[请查看其文档](#creating-tables)。例如，以下迁移会创建一个 `flights` 表：

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('airline');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::drop('flights');
    }
};
```

<a name="setting-the-migration-connection"></a>
#### 设置迁移连接

如果您的迁移将与应用程序默认数据库连接之外的数据库连接进行交互，则应设置迁移的 `$connection` 属性：

```php
/**
 * The database connection that should be used by the migration.
 *
 * @var string
 */
protected $connection = 'pgsql';

/**
 * Run the migrations.
 */
public function up(): void
{
    // ...
}
```

<a name="skipping-migrations"></a>
#### 跳过迁移

有时，某个迁移可能旨在支持尚未启用的功能，而您希望它暂时不运行。在这种情况下，您可以在迁移上定义 `shouldRun` 方法。如果 `shouldRun` 方法返回 `false`，则会跳过该迁移：

```php
use App\Models\Flight;
use Laravel\Pennant\Feature;

/**
 * Determine if this migration should run.
 */
public function shouldRun(): bool
{
    return Feature::active(Flight::class);
}
```

<a name="running-migrations"></a>
## 运行迁移

要运行所有尚未执行的迁移，请执行 `migrate` Artisan 命令：

```shell
php artisan migrate
```

如果您想查看哪些迁移已经运行、哪些仍处于待定状态，可以使用 `migrate:status` Artisan 命令：

```shell
php artisan migrate:status
```

如果您为 `migrate` 命令提供 `--step` 选项，该命令会将每个迁移作为其自己的批次运行，从而允许您稍后使用 `migrate:rollback` 命令回滚单个迁移：

```shell
php artisan migrate --step
```

如果您想查看迁移将执行的 SQL 语句而不实际运行它们，可以为 `migrate` 命令提供 `--pretend` 标志：

```shell
php artisan migrate --pretend
```

<a name="isolating-migration-execution"></a>
#### 隔离迁移执行

如果您将应用程序部署在多台服务器上，并在部署过程中运行迁移，您可能不希望两台服务器同时尝试迁移数据库。为避免这种情况，您可以在调用 `migrate` 命令时使用 `isolated` 选项。

提供 `isolated` 选项后，Laravel 会在尝试运行迁移之前使用应用程序的缓存驱动获取原子锁。在该锁被持有时，所有其他运行 `migrate` 命令的尝试都将不会执行；但是，该命令仍将以成功的退出状态码退出：

```shell
php artisan migrate --isolated
```

> [!WARNING]
> 要使用此功能，应用程序必须使用 `memcached`、`redis`、`dynamodb`、`database`、`file` 或 `array` 缓存驱动作为默认缓存驱动。此外，所有服务器必须与同一个中央缓存服务器通信。

<a name="forcing-migrations-to-run-in-production"></a>
#### 强制在生产环境运行迁移

某些迁移操作具有破坏性，这意味着它们可能会导致您丢失数据。为了保护您不在生产数据库上运行这些命令，会在执行命令之前提示您进行确认。要强制命令在不提示的情况下运行，请使用 `--force` 标志：

```shell
php artisan migrate --force
```

<a name="rolling-back-migrations"></a>
### 回滚迁移

要回滚最近一次迁移操作，可以使用 `rollback` Artisan 命令。该命令会回滚最后一个“批次”的迁移，其中可能包含多个迁移文件：

```shell
php artisan migrate:rollback
```

您可以通过向 `rollback` 命令提供 `step` 选项来回滚有限数量的迁移。例如，以下命令将回滚最后五个迁移：

```shell
php artisan migrate:rollback --step=5
```

您可以通过向 `rollback` 命令提供 `batch` 选项来回滚特定的“批次”迁移，其中 `batch` 选项对应于应用程序 `migrations` 数据库表中的批次值。例如，以下命令将回滚批次三中的所有迁移：

```shell
php artisan migrate:rollback --batch=3
```

如果您想查看迁移将执行的 SQL 语句而不实际运行它们，可以为 `migrate:rollback` 命令提供 `--pretend` 标志：

```shell
php artisan migrate:rollback --pretend
```

`migrate:reset` 命令将回滚应用程序的所有迁移：

```shell
php artisan migrate:reset
```

<a name="roll-back-migrate-using-a-single-command"></a>
#### 使用单个命令回滚并迁移

`migrate:refresh` 命令将回滚所有迁移，然后执行 `migrate` 命令。该命令实际上会重新创建整个数据库：

```shell
php artisan migrate:refresh

# Refresh the database and run all database seeds...
php artisan migrate:refresh --seed
```

您可以通过向 `refresh` 命令提供 `step` 选项来回滚并重新迁移有限数量的迁移。例如，以下命令将回滚并重新迁移最后五个迁移：

```shell
php artisan migrate:refresh --step=5
```

<a name="drop-all-tables-migrate"></a>
#### 删除所有表并迁移

`migrate:fresh` 命令将从数据库中删除所有表，然后执行 `migrate` 命令：

```shell
php artisan migrate:fresh

php artisan migrate:fresh --seed
```

默认情况下，`migrate:fresh` 命令只会删除默认数据库连接中的表。但是，您可以使用 `--database` 选项指定应迁移的数据库连接。数据库连接名称应与应用程序 `database` [配置文件](/docs/{{version}}/configuration)中定义的连接相对应：

```shell
php artisan migrate:fresh --database=admin
```

> [!WARNING]
> `migrate:fresh` 命令将删除所有数据库表，无论其前缀如何。在与其他应用程序共享的数据库上进行开发时，应谨慎使用此命令。

<a name="tables"></a>
## 表

<a name="creating-tables"></a>
### 创建表

要创建新的数据库表，请使用 `Schema` 门面上的 `create` 方法。`create` 方法接受两个参数：第一个是表名，第二个是接收 `Blueprint` 对象的闭包，该对象可用于定义新表：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email');
    $table->timestamps();
});
```

创建表时，您可以使用 schema 构建器的任何[列方法](#creating-columns)来定义表的列。

<a name="determining-table-column-existence"></a>
#### 判断表 / 列是否存在

您可以使用 `hasTable`、`hasColumn` 和 `hasIndex` 方法来判断表、列或索引是否存在：

```php
if (Schema::hasTable('users')) {
    // The "users" table exists...
}

if (Schema::hasColumn('users', 'email')) {
    // The "users" table exists and has an "email" column...
}

if (Schema::hasIndex('users', ['email'], 'unique')) {
    // The "users" table exists and has a unique index on the "email" column...
}
```

<a name="database-connection-table-options"></a>
#### 数据库连接与表选项

如果您想在不是应用程序默认连接的数据库连接上执行 schema 操作，请使用 `connection` 方法：

```php
Schema::connection('sqlite')->create('users', function (Blueprint $table) {
    $table->id();
});
```

此外，还可以使用其他几个属性和方法来定义表创建的其他方面。`engine` 属性可用于指定表在使用 MariaDB 或 MySQL 时的存储引擎：

```php
Schema::create('users', function (Blueprint $table) {
    $table->engine('InnoDB');

    // ...
});
```

`charset` 和 `collation` 属性可用于指定表在使用 MariaDB 或 MySQL 时的字符集和排序规则：

```php
Schema::create('users', function (Blueprint $table) {
    $table->charset('utf8mb4');
    $table->collation('utf8mb4_unicode_ci');

    // ...
});
```

`temporary` 方法可用于指示该表应为“临时”表。临时表仅对当前连接的数据库会话可见，并在连接关闭时自动删除：

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->temporary();

    // ...
});
```

如果您想向数据库表添加“注释”，可以在表实例上调用 `comment` 方法。目前只有 MariaDB、MySQL 和 PostgreSQL 支持表注释：

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->comment('Business calculations');

    // ...
});
```

<a name="updating-tables"></a>
### 更新表

`Schema` 门面上的 `table` 方法可用于更新现有的表。与 `create` 方法一样，`table` 方法接受两个参数：表名和接收 `Blueprint` 实例的闭包，您可以使用该实例向表添加列或索引：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="renaming-and-dropping-tables"></a>
### 重命名 / 删除表

要重命名现有的数据库表，请使用 `rename` 方法：

```php
use Illuminate\Support\Facades\Schema;

Schema::rename($from, $to);
```

要删除现有的表，可以使用 `drop` 或 `dropIfExists` 方法：

```php
Schema::drop('users');

Schema::dropIfExists('users');
```

<a name="renaming-tables-with-foreign-keys"></a>
#### 重命名带有外键的表

在重命名表之前，您应验证表中的任何外键约束在迁移文件中都具有显式名称，而不是让 Laravel 分配基于约定的名称。否则，外键约束名称将引用旧表名。

<a name="columns"></a>
## 列

<a name="creating-columns"></a>
### 创建列

`Schema` 门面上的 `table` 方法可用于更新现有的表。与 `create` 方法一样，`table` 方法接受两个参数：表名和接收 `Illuminate\Database\Schema\Blueprint` 实例的闭包，您可以使用该实例向表添加列：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="available-column-types"></a>
### 可用的列类型

schema 构建器的 Blueprint 提供了多种方法，对应于您可以添加到数据库表中的不同类型的列。所有可用的方法都列在下表中：

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<a name="booleans-method-list"></a>
#### 布尔类型

<div class="collection-method-list" markdown="1">

[boolean](#column-method-boolean)

</div>

<a name="strings-and-texts-method-list"></a>
#### 字符串和文本类型

<div class="collection-method-list" markdown="1">

[char](#column-method-char)
[longText](#column-method-longText)
[mediumText](#column-method-mediumText)
[string](#column-method-string)
[text](#column-method-text)
[tinyText](#column-method-tinyText)

</div>

<a name="numbers--method-list"></a>
#### 数值类型

<div class="collection-method-list" markdown="1">

[bigIncrements](#column-method-bigIncrements)
[bigInteger](#column-method-bigInteger)
[decimal](#column-method-decimal)
[double](#column-method-double)
[float](#column-method-float)
[id](#column-method-id)
[increments](#column-method-increments)
[integer](#column-method-integer)
[mediumIncrements](#column-method-mediumIncrements)
[mediumInteger](#column-method-mediumInteger)
[smallIncrements](#column-method-smallIncrements)
[smallInteger](#column-method-smallInteger)
[tinyIncrements](#column-method-tinyIncrements)
[tinyInteger](#column-method-tinyInteger)
[unsignedBigInteger](#column-method-unsignedBigInteger)
[unsignedInteger](#column-method-unsignedInteger)
[unsignedMediumInteger](#column-method-unsignedMediumInteger)
[unsignedSmallInteger](#column-method-unsignedSmallInteger)
[unsignedTinyInteger](#column-method-unsignedTinyInteger)

</div>

<a name="dates-and-times-method-list"></a>
#### 日期和时间类型

<div class="collection-method-list" markdown="1">

[dateTime](#column-method-dateTime)
[dateTimeTz](#column-method-dateTimeTz)
[date](#column-method-date)
[time](#column-method-time)
[timeTz](#column-method-timeTz)
[timestamp](#column-method-timestamp)
[timestamps](#column-method-timestamps)
[timestampsTz](#column-method-timestampsTz)
[softDeletes](#column-method-softDeletes)
[softDeletesTz](#column-method-softDeletesTz)
[year](#column-method-year)

</div>

<a name="binaries-method-list"></a>
#### 二进制类型

<div class="collection-method-list" markdown="1">

[binary](#column-method-binary)

</div>

<a name="object-and-jsons-method-list"></a>
#### 对象和 JSON 类型

<div class="collection-method-list" markdown="1">

[json](#column-method-json)
[jsonb](#column-method-jsonb)

</div>

<a name="uuids-and-ulids-method-list"></a>
#### UUID 和 ULID 类型

<div class="collection-method-list" markdown="1">

[ulid](#column-method-ulid)
[ulidMorphs](#column-method-ulidMorphs)
[uuid](#column-method-uuid)
[uuidMorphs](#column-method-uuidMorphs)
[nullableUlidMorphs](#column-method-nullableUlidMorphs)
[nullableUuidMorphs](#column-method-nullableUuidMorphs)

</div>

<a name="spatials-method-list"></a>
#### 空间类型

<div class="collection-method-list" markdown="1">

[geography](#column-method-geography)
[geometry](#column-method-geometry)

</div>

<a name="relationship-method-list"></a>
#### 关系类型

<div class="collection-method-list" markdown="1">

[foreignId](#column-method-foreignId)
[foreignIdFor](#column-method-foreignIdFor)
[foreignUlid](#column-method-foreignUlid)
[foreignUuid](#column-method-foreignUuid)
[foreignUuidFor](#column-method-foreignUuidFor)
[morphs](#column-method-morphs)
[nullableMorphs](#column-method-nullableMorphs)

</div>

<a name="specifics-method-list"></a>
#### 特殊类型

<div class="collection-method-list" markdown="1">

[enum](#column-method-enum)
[set](#column-method-set)
[macAddress](#column-method-macAddress)
[ipAddress](#column-method-ipAddress)
[rememberToken](#column-method-rememberToken)
[vector](#column-method-vector)

</div>

<a name="column-method-bigIncrements"></a>
#### `bigIncrements()` {.collection-method .first-collection-method}

`bigIncrements` 方法创建一个自增的 `UNSIGNED BIGINT`（主键）等效列：

```php
$table->bigIncrements('id');
```

<a name="column-method-bigInteger"></a>
#### `bigInteger()` {.collection-method}

`bigInteger` 方法创建一个 `BIGINT` 等效列：

```php
$table->bigInteger('votes');
```

<a name="column-method-binary"></a>
#### `binary()` {.collection-method}

`binary` 方法创建一个 `BLOB` 等效列：

```php
$table->binary('photo');
```

在使用 MySQL、MariaDB 或 SQL Server 时，您可以传递 `length` 和 `fixed` 参数来创建 `VARBINARY` 或 `BINARY` 等效列：

```php
$table->binary('data', length: 16); // VARBINARY(16)

$table->binary('data', length: 16, fixed: true); // BINARY(16)
```

<a name="column-method-boolean"></a>
#### `boolean()` {.collection-method}

`boolean` 方法创建一个 `BOOLEAN` 等效列：

```php
$table->boolean('confirmed');
```

<a name="column-method-char"></a>
#### `char()` {.collection-method}

`char` 方法创建一个具有给定长度的 `CHAR` 等效列：

```php
$table->char('name', length: 100);
```

<a name="column-method-dateTimeTz"></a>
#### `dateTimeTz()` {.collection-method}

`dateTimeTz` 方法创建一个带有可选小数秒精度的 `DATETIME`（带时区）等效列：

```php
$table->dateTimeTz('created_at', precision: 0);
```

<a name="column-method-dateTime"></a>
#### `dateTime()` {.collection-method}

`dateTime` 方法创建一个带有可选小数秒精度的 `DATETIME` 等效列：

```php
$table->dateTime('created_at', precision: 0);
```

<a name="column-method-date"></a>
#### `date()` {.collection-method}

`date` 方法创建一个 `DATE` 等效列：

```php
$table->date('created_at');
```

<a name="column-method-decimal"></a>
#### `decimal()` {.collection-method}

`decimal` 方法创建一个具有给定精度（总位数）和标度（小数位数）的 `DECIMAL` 等效列：

```php
$table->decimal('amount', total: 8, places: 2);
```

<a name="column-method-double"></a>
#### `double()` {.collection-method}

`double` 方法创建一个 `DOUBLE` 等效列：

```php
$table->double('amount');
```

<a name="column-method-enum"></a>
#### `enum()` {.collection-method}

`enum` 方法创建一个具有给定有效值的 `ENUM` 等效列：

```php
$table->enum('difficulty', ['easy', 'hard']);
```

当然，您也可以使用 `Enum::cases()` 方法，而不是手动定义允许值的数组：

```php
use App\Enums\Difficulty;

$table->enum('difficulty', Difficulty::cases());
```

<a name="column-method-float"></a>
#### `float()` {.collection-method}

`float` 方法创建一个具有给定精度的 `FLOAT` 等效列：

```php
$table->float('amount', precision: 53);
```

<a name="column-method-foreignId"></a>
#### `foreignId()` {.collection-method}

`foreignId` 方法创建一个 `UNSIGNED BIGINT` 等效列：

```php
$table->foreignId('user_id');
```

<a name="column-method-foreignIdFor"></a>
#### `foreignIdFor()` {.collection-method}

`foreignIdFor` 方法为给定的模型类添加一个 `{column}_id` 等效列。列类型将是 `UNSIGNED BIGINT`、`CHAR(36)` 或 `CHAR(26)`，具体取决于模型的键类型：

```php
$table->foreignIdFor(User::class);
```

<a name="column-method-foreignUlid"></a>
#### `foreignUlid()` {.collection-method}

`foreignUlid` 方法创建一个 `ULID` 等效列：

```php
$table->foreignUlid('user_id');
```

<a name="column-method-foreignUuid"></a>
#### `foreignUuid()` {.collection-method}

`foreignUuid` 方法创建一个 `UUID` 等效列：

```php
$table->foreignUuid('user_id');
```

<a name="column-method-foreignUuidFor"></a>
#### `foreignUuidFor()` {.collection-method}

`foreignUuidFor` 方法为给定的模型类添加一个 `{column}_id` UUID 等效列：

```php
$table->foreignUuidFor(User::class);
```

<a name="column-method-geography"></a>
#### `geography()` {.collection-method}

`geography` 方法创建一个具有给定空间类型和 SRID（空间参考系统标识符）的 `GEOGRAPHY` 等效列：

```php
$table->geography('coordinates', subtype: 'point', srid: 4326);
```

> [!NOTE]
> 空间类型的支持取决于您的数据库驱动。请参阅您的数据库文档。如果您的应用程序使用 PostgreSQL 数据库，则必须先安装 [PostGIS](https://postgis.net) 扩展，才能使用 `geography` 方法。

<a name="column-method-geometry"></a>
#### `geometry()` {.collection-method}

`geometry` 方法创建一个具有给定空间类型和 SRID（空间参考系统标识符）的 `GEOMETRY` 等效列：

```php
$table->geometry('positions', subtype: 'point', srid: 0);
```

> [!NOTE]
> 空间类型的支持取决于您的数据库驱动。请参阅您的数据库文档。如果您的应用程序使用 PostgreSQL 数据库，则必须先安装 [PostGIS](https://postgis.net) 扩展，才能使用 `geometry` 方法。

<a name="column-method-id"></a>
#### `id()` {.collection-method}

`id` 方法是 `bigIncrements` 方法的别名。默认情况下，该方法将创建一个 `id` 列；但是，如果您想为列分配不同的名称，可以传递列名：

```php
$table->id();
```

<a name="column-method-increments"></a>
#### `increments()` {.collection-method}

`increments` 方法创建一个作为主键的自增 `UNSIGNED INTEGER` 等效列：

```php
$table->increments('id');
```

<a name="column-method-integer"></a>
#### `integer()` {.collection-method}

`integer` 方法创建一个 `INTEGER` 等效列：

```php
$table->integer('votes');
```

<a name="column-method-ipAddress"></a>
#### `ipAddress()` {.collection-method}

`ipAddress` 方法创建一个 `VARCHAR` 等效列：

```php
$table->ipAddress('visitor');
```

使用 PostgreSQL 时，将创建一个 `INET` 列。

<a name="column-method-json"></a>
#### `json()` {.collection-method}

`json` 方法创建一个 `JSON` 等效列：

```php
$table->json('options');
```

使用 SQLite 时，将创建一个 `TEXT` 列。

<a name="column-method-jsonb"></a>
#### `jsonb()` {.collection-method}

`jsonb` 方法创建一个 `JSONB` 等效列：

```php
$table->jsonb('options');
```

使用 SQLite 时，将创建一个 `TEXT` 列。

<a name="column-method-longText"></a>
#### `longText()` {.collection-method}

`longText` 方法创建一个 `LONGTEXT` 等效列：

```php
$table->longText('description');
```

在使用 MySQL 或 MariaDB 时，您可以对列应用 `binary` 字符集，以创建 `LONGBLOB` 等效列：

```php
$table->longText('data')->charset('binary'); // LONGBLOB
```

<a name="column-method-macAddress"></a>
#### `macAddress()` {.collection-method}

`macAddress` 方法创建一个旨在保存 MAC 地址的列。某些数据库系统（如 PostgreSQL）为这类数据设有专用的列类型。其他数据库系统将使用字符串等效列：

```php
$table->macAddress('device');
```

<a name="column-method-mediumIncrements"></a>
#### `mediumIncrements()` {.collection-method}

`mediumIncrements` 方法创建一个作为主键的自增 `UNSIGNED MEDIUMINT` 等效列：

```php
$table->mediumIncrements('id');
```

<a name="column-method-mediumInteger"></a>
#### `mediumInteger()` {.collection-method}

`mediumInteger` 方法创建一个 `MEDIUMINT` 等效列：

```php
$table->mediumInteger('votes');
```

<a name="column-method-mediumText"></a>
#### `mediumText()` {.collection-method}

`mediumText` 方法创建一个 `MEDIUMTEXT` 等效列：

```php
$table->mediumText('description');
```

在使用 MySQL 或 MariaDB 时，您可以对列应用 `binary` 字符集，以创建 `MEDIUMBLOB` 等效列：

```php
$table->mediumText('data')->charset('binary'); // MEDIUMBLOB
```

<a name="column-method-morphs"></a>
#### `morphs()` {.collection-method}

`morphs` 方法是一个便捷方法，它添加一个 `{column}_type` `VARCHAR` 等效列和一个 `{column}_id` 等效列。`{column}_id` 的列类型将是 `UNSIGNED BIGINT`、`CHAR(36)` 或 `CHAR(26)`，具体取决于模型的键类型。

此方法旨在用于定义多态 [Eloquent 关系](/docs/{{version}}/eloquent-relationships)所需的列。在以下示例中，将创建 `taggable_type` 和 `taggable_id` 列：

```php
$table->morphs('taggable');
```

<a name="column-method-nullableMorphs"></a>
#### `nullableMorphs()` {.collection-method}

该方法类似于 [morphs](#column-method-morphs) 方法；但是，创建的列将是“可为 null 的”：

```php
$table->nullableMorphs('taggable');
```

<a name="column-method-nullableUlidMorphs"></a>
#### `nullableUlidMorphs()` {.collection-method}

该方法类似于 [ulidMorphs](#column-method-ulidMorphs) 方法；但是，创建的列将是“可为 null 的”：

```php
$table->nullableUlidMorphs('taggable');
```

<a name="column-method-nullableUuidMorphs"></a>
#### `nullableUuidMorphs()` {.collection-method}

该方法类似于 [uuidMorphs](#column-method-uuidMorphs) 方法；但是，创建的列将是“可为 null 的”：

```php
$table->nullableUuidMorphs('taggable');
```

<a name="column-method-rememberToken"></a>
#### `rememberToken()` {.collection-method}

`rememberToken` 方法创建一个可为 null 的 `VARCHAR(100)` 等效列，用于存储当前的“记住我”[认证令牌](/docs/{{version}}/authentication#remembering-users)：

```php
$table->rememberToken();
```

<a name="column-method-set"></a>
#### `set()` {.collection-method}

`set` 方法创建一个具有给定有效值列表的 `SET` 等效列：

```php
$table->set('flavors', ['strawberry', 'vanilla']);
```

<a name="column-method-smallIncrements"></a>
#### `smallIncrements()` {.collection-method}

`smallIncrements` 方法创建一个作为主键的自增 `UNSIGNED SMALLINT` 等效列：

```php
$table->smallIncrements('id');
```

<a name="column-method-smallInteger"></a>
#### `smallInteger()` {.collection-method}

`smallInteger` 方法创建一个 `SMALLINT` 等效列：

```php
$table->smallInteger('votes');
```

<a name="column-method-softDeletesTz"></a>
#### `softDeletesTz()` {.collection-method}

`softDeletesTz` 方法添加一个可为 null 的 `deleted_at` `TIMESTAMP`（带时区）等效列，并带有可选的小数秒精度。此列用于存储 Eloquent 的“软删除”功能所需的 `deleted_at` 时间戳：

```php
$table->softDeletesTz('deleted_at', precision: 0);
```

<a name="column-method-softDeletes"></a>
#### `softDeletes()` {.collection-method}

`softDeletes` 方法添加一个可为 null 的 `deleted_at` `TIMESTAMP` 等效列，并带有可选的小数秒精度。此列用于存储 Eloquent 的“软删除”功能所需的 `deleted_at` 时间戳：

```php
$table->softDeletes('deleted_at', precision: 0);
```

<a name="column-method-string"></a>
#### `string()` {.collection-method}

`string` 方法创建一个给定长度的 `VARCHAR` 等效列：

```php
$table->string('name', length: 100);
```

<a name="column-method-text"></a>
#### `text()` {.collection-method}

`text` 方法创建一个 `TEXT` 等效列：

```php
$table->text('description');
```

在使用 MySQL 或 MariaDB 时，您可以对列应用 `binary` 字符集，以创建 `BLOB` 等效列：

```php
$table->text('data')->charset('binary'); // BLOB
```

<a name="column-method-timeTz"></a>
#### `timeTz()` {.collection-method}

`timeTz` 方法创建一个带有可选小数秒精度的 `TIME`（带时区）等效列：

```php
$table->timeTz('sunrise', precision: 0);
```

<a name="column-method-time"></a>
#### `time()` {.collection-method}

`time` 方法创建一个带有可选小数秒精度的 `TIME` 等效列：

```php
$table->time('sunrise', precision: 0);
```

<a name="column-method-timestampTz"></a>
#### `timestampTz()` {.collection-method}

`timestampTz` 方法创建一个带有可选小数秒精度的 `TIMESTAMP`（带时区）等效列：

```php
$table->timestampTz('added_at', precision: 0);
```

<a name="column-method-timestamp"></a>
#### `timestamp()` {.collection-method}

`timestamp` 方法创建一个带有可选小数秒精度的 `TIMESTAMP` 等效列：

```php
$table->timestamp('added_at', precision: 0);
```

<a name="column-method-timestampsTz"></a>
#### `timestampsTz()` {.collection-method}

`timestampsTz` 方法创建 `created_at` 和 `updated_at` `TIMESTAMP`（带时区）等效列，并带有可选的小数秒精度：

```php
$table->timestampsTz(precision: 0);
```

<a name="column-method-timestamps"></a>
#### `timestamps()` {.collection-method}

`timestamps` 方法创建 `created_at` 和 `updated_at` `TIMESTAMP` 等效列，并带有可选的小数秒精度：

```php
$table->timestamps(precision: 0);
```

<a name="column-method-tinyIncrements"></a>
#### `tinyIncrements()` {.collection-method}

`tinyIncrements` 方法创建一个作为主键的自增 `UNSIGNED TINYINT` 等效列：

```php
$table->tinyIncrements('id');
```

<a name="column-method-tinyInteger"></a>
#### `tinyInteger()` {.collection-method}

`tinyInteger` 方法创建一个 `TINYINT` 等效列：

```php
$table->tinyInteger('votes');
```

<a name="column-method-tinyText"></a>
#### `tinyText()` {.collection-method}

`tinyText` 方法创建一个 `TINYTEXT` 等效列：

```php
$table->tinyText('notes');
```

在使用 MySQL 或 MariaDB 时，您可以对列应用 `binary` 字符集，以创建 `TINYBLOB` 等效列：

```php
$table->tinyText('data')->charset('binary'); // TINYBLOB
```

<a name="column-method-unsignedBigInteger"></a>
#### `unsignedBigInteger()` {.collection-method}

`unsignedBigInteger` 方法创建一个 `UNSIGNED BIGINT` 等效列：

```php
$table->unsignedBigInteger('votes');
```

<a name="column-method-unsignedInteger"></a>
#### `unsignedInteger()` {.collection-method}

`unsignedInteger` 方法创建一个 `UNSIGNED INTEGER` 等效列：

```php
$table->unsignedInteger('votes');
```

<a name="column-method-unsignedMediumInteger"></a>
#### `unsignedMediumInteger()` {.collection-method}

`unsignedMediumInteger` 方法创建一个 `UNSIGNED MEDIUMINT` 等效列：

```php
$table->unsignedMediumInteger('votes');
```

<a name="column-method-unsignedSmallInteger"></a>
#### `unsignedSmallInteger()` {.collection-method}

`unsignedSmallInteger` 方法创建一个 `UNSIGNED SMALLINT` 等效列：

```php
$table->unsignedSmallInteger('votes');
```

<a name="column-method-unsignedTinyInteger"></a>
#### `unsignedTinyInteger()` {.collection-method}

`unsignedTinyInteger` 方法创建一个 `UNSIGNED TINYINT` 等效列：

```php
$table->unsignedTinyInteger('votes');
```

<a name="column-method-ulidMorphs"></a>
#### `ulidMorphs()` {.collection-method}

`ulidMorphs` 方法是一个便捷方法，它添加一个 `{column}_type` `VARCHAR` 等效列和一个 `{column}_id` `CHAR(26)` 等效列。

此方法旨在用于定义使用 ULID 标识符的多态 [Eloquent 关系](/docs/{{version}}/eloquent-relationships)所需的列。在以下示例中，将创建 `taggable_type` 和 `taggable_id` 列：

```php
$table->ulidMorphs('taggable');
```

<a name="column-method-uuidMorphs"></a>
#### `uuidMorphs()` {.collection-method}

`uuidMorphs` 方法是一个便捷方法，它添加一个 `{column}_type` `VARCHAR` 等效列和一个 `{column}_id` `CHAR(36)` 等效列。

此方法旨在用于定义使用 UUID 标识符的[多态 Eloquent 关系](/docs/{{version}}/eloquent-relationships#polymorphic-relationships)所需的列。在以下示例中，将创建 `taggable_type` 和 `taggable_id` 列：

```php
$table->uuidMorphs('taggable');
```

<a name="column-method-ulid"></a>
#### `ulid()` {.collection-method}

`ulid` 方法创建一个 `ULID` 等效列：

```php
$table->ulid('id');
```

<a name="column-method-uuid"></a>
#### `uuid()` {.collection-method}

`uuid` 方法创建一个 `UUID` 等效列：

```php
$table->uuid('id');
```

<a name="column-method-vector"></a>
#### `vector()` {.collection-method}

`vector` 方法创建一个 `vector` 等效列：

```php
$table->vector('embedding', dimensions: 1536);
```

PostgreSQL 连接在使用 `pgvector` 扩展时支持向量列，MariaDB 11.7 或更高版本也支持。在使用 PostgreSQL 时，必须先加载 `pgvector`，然后才能创建 `vector` 列：

```php
Schema::ensureVectorExtensionExists();
```

为了加速[向量相似度查询](/docs/{{version}}/queries#vector-similarity-clauses)，您可以为列添加向量索引。在 `vector` 列上调用 `index` 方法会创建一个使用余弦距离的向量索引：

```php
$table->vector('embedding', dimensions: 1536)->index();
```

<a name="column-method-year"></a>
#### `year()` {.collection-method}

`year` 方法创建一个 `YEAR` 等效列：

```php
$table->year('birth_year');
```

<a name="column-modifiers"></a>
### 列修饰符

除了上面列出的列类型之外，在向数据库表添加列时，您还可以使用几个列“修饰符”。例如，要使列“可为 null”，可以使用 `nullable` 方法：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->nullable();
});
```

下表包含所有可用的列修饰符。此列表不包含[索引修饰符](#creating-indexes)：

<div class="overflow-auto">

| 修饰符 | 描述 |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| `->after('column')`                 | 将列放置在另一个列“之后”（MariaDB / MySQL）。                                     |
| `->autoIncrement()`                 | 将 `INTEGER` 列设置为自增（主键）。                                      |
| `->charset('utf8mb4')`              | 指定列的字符集（MariaDB / MySQL）。                                      |
| `->collation('utf8mb4_unicode_ci')` | 指定列的排序规则。                                                            |
| `->comment('my comment')`           | 为列添加注释（MariaDB / MySQL / PostgreSQL）。                                      |
| `->default($value)`                 | 指定列的“默认”值。                                                      |
| `->first()`                         | 将列放置在表中的“最前面”（MariaDB / MySQL）。                                       |
| `->from($integer)`                  | 设置自增字段的起始值（MariaDB / MySQL / PostgreSQL）。           |
| `->instant()`                       | 使用即时操作添加或修改列（MySQL）。                                   |
| `->invisible()`                     | 使列对 `SELECT *` 查询“不可见”（MariaDB / MySQL）。                           |
| `->lock($mode)`                     | 指定列操作的锁模式（MySQL）。                                          |
| `->nullable($value = true)`         | 允许向列中插入 `NULL` 值。                                            |
| `->storedAs($expression)`           | 创建存储生成列（MariaDB / MySQL / PostgreSQL / SQLite）。                      |
| `->unsigned()`                      | 将 `INTEGER` 列设置为 `UNSIGNED`（MariaDB / MySQL）。                                         |
| `->using($expression)`              | 在更改列类型时指定转换表达式（PostgreSQL）。                       |
| `->useCurrent()`                    | 将 `TIMESTAMP` 列设置为使用 `CURRENT_TIMESTAMP` 作为默认值。                           |
| `->useCurrentOnUpdate()`            | 当记录更新时，将 `TIMESTAMP` 列设置为使用 `CURRENT_TIMESTAMP`（MariaDB / MySQL）。 |
| `->virtualAs($expression)`          | 创建虚拟生成列（MariaDB / MySQL / SQLite）。                                  |
| `->generatedAs($expression)`        | 创建带有指定序列选项的标识列（PostgreSQL）。                        |
| `->always()`                        | 定义标识列中序列值优先于输入值的规则（PostgreSQL）。      |

</div>

<a name="default-expressions"></a>
#### 默认表达式

`default` 修饰符接受一个值或 `Illuminate\Database\Query\Expression` 实例。使用 `Expression` 实例将阻止 Laravel 将值包裹在引号中，并允许您使用数据库特定的函数。当您需要为 JSON 列分配默认值时，这特别有用：

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Query\Expression;
use Illuminate\Database\Migrations\Migration;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->json('movies')->default(new Expression('(JSON_ARRAY())'));
            $table->timestamps();
        });
    }
};
```

> [!NOTE]
> 默认表达式的支持取决于您的数据库驱动、数据库版本和字段类型。请参阅您的数据库文档。

<a name="column-order"></a>
#### 列顺序

使用 MariaDB 或 MySQL 数据库时，`after` 方法可用于在 schema 中将列添加到现有列之后：

```php
$table->after('password', function (Blueprint $table) {
    $table->string('address_line1');
    $table->string('address_line2');
    $table->string('city');
});
```

<a name="instant-column-operations"></a>
#### 即时列操作

使用 MySQL 时，您可以将 `instant` 修饰符链式调用到列定义上，以指示应使用 MySQL 的“instant”算法添加或修改该列。该算法允许在不完全重建表的情况下执行某些 schema 更改，无论表大小如何，都几乎瞬时完成：

```php
$table->string('name')->nullable()->instant();
```

即时添加列只能将列追加到表的末尾，因此 `instant` 修饰符不能与 `after` 或 `first` 修饰符组合使用。此外，该算法并不支持所有列类型或操作。如果请求的操作不兼容，MySQL 将引发错误。

请参阅 [MySQL 的文档](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)以确定哪些操作与即时列修改兼容。

<a name="ddl-locking"></a>
#### DDL 锁定

使用 MySQL 时，您可以将 `lock` 修饰符链式调用到列、索引或外键定义上，以控制在 schema 操作期间的表锁定。MySQL 支持多种锁模式：`none` 允许并发读写，`shared` 允许并发读取但阻止写入，`exclusive` 阻止所有并发访问，而 `default` 让 MySQL 选择最合适的模式：

```php
$table->string('name')->lock('none');

$table->index('email')->lock('shared');
```

如果请求的锁模式与操作不兼容，MySQL 将引发错误。`lock` 修饰符可以与 `instant` 修饰符组合使用，以进一步优化 schema 更改：

```php
$table->string('name')->instant()->lock('none');
```

<a name="modifying-columns"></a>
### 修改列

`change` 方法允许您修改现有列的类型和属性。例如，您可能希望增加 `string` 列的大小。为了看看 `change` 方法的实际效果，让我们将 `name` 列的大小从 25 增加到 50。为此，我们只需定义列的新状态，然后调用 `change` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->string('name', 50)->change();
});
```

修改列时，必须显式包含您想保留在列定义中的所有修饰符——任何缺失的属性都将被丢弃。例如，要保留 `unsigned`、`default` 和 `comment` 属性，在更改列时必须显式调用每个修饰符：

```php
Schema::table('users', function (Blueprint $table) {
    $table->integer('votes')->unsigned()->default(1)->comment('my comment')->change();
});
```

`change` 方法不会更改列的索引。因此，在修改列时，您可以使用索引修饰符来显式添加或删除索引：

```php
// Add an index...
$table->bigIncrements('id')->primary()->change();

// Drop an index...
$table->char('postal_code', 10)->unique(false)->change();
```

<a name="postgresql-column-modifications"></a>
#### PostgreSQL 列修改

在 PostgreSQL 上更改列类型时，您可以使用 `using` 修饰符来指定用于转换现有值的表达式：

```php
Schema::table('users', function (Blueprint $table) {
    $table->date('birthday')->using('birthday::date')->change();
});
```

<a name="renaming-columns"></a>
### 重命名列

要重命名列，可以使用 schema 构建器提供的 `renameColumn` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->renameColumn('from', 'to');
});
```

<a name="dropping-columns"></a>
### 删除列

要删除列，可以使用 schema 构建器上的 `dropColumn` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('votes');
});
```

您可以通过向 `dropColumn` 方法传递列名数组来从表中删除多个列：

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn(['votes', 'avatar', 'location']);
});
```

<a name="available-command-aliases"></a>
#### 可用的命令别名

Laravel 提供了几个与删除常见类型列相关的便捷方法。下表描述了其中的每个方法：

<div class="overflow-auto">

| 命令 | 描述 |
| ----------------------------------- | ----------------------------------------------------- |
| `$table->dropMorphs('morphable');`  | 删除 `morphable_type` 和 `morphable_id` 列。 |
| `$table->dropRememberToken();`      | 删除 `remember_token` 列。                     |
| `$table->dropSoftDeletes();`        | 删除 `deleted_at` 列。                         |
| `$table->dropSoftDeletesTz();`      | `dropSoftDeletes()` 方法的别名。                  |
| `$table->dropTimestamps();`         | 删除 `created_at` 和 `updated_at` 列。       |
| `$table->dropTimestampsTz();`       | `dropTimestamps()` 方法的别名。                   |

</div>

<a name="indexes"></a>
## 索引

<a name="creating-indexes"></a>
### 创建索引

Laravel schema 构建器支持几种类型的索引。以下示例创建一个新的 `email` 列，并指定其值应唯一。要创建该索引，我们可以将 `unique` 方法链式调用到列定义上：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->unique();
});
```

或者，您也可以在定义列之后创建索引。为此，应在 schema 构建器的 blueprint 上调用 `unique` 方法。该方法接受应接收唯一索引的列名：

```php
$table->unique('email');
```

您甚至可以向索引方法传递列数组来创建复合（或组合）索引：

```php
$table->index(['account_id', 'created_at']);
```

创建索引时，Laravel 会根据表、列名和索引类型自动生成索引名称，但您可以向该方法传递第二个参数来自己指定索引名称：

```php
$table->unique('email', 'unique_email');
```

<a name="available-index-types"></a>
#### 可用的索引类型

Laravel 的 schema 构建器 Blueprint 类提供了用于创建 Laravel 支持的每种索引类型的方法。每个索引方法都接受一个可选的第二个参数来指定索引名称。如果省略，名称将根据用于索引的表名和列名以及索引类型派生而来。下表描述了每个可用的索引方法：

<div class="overflow-auto">

| 命令 | 描述 |
| ------------------------------------------------ | -------------------------------------------------------------- |
| `$table->primary('id');`                         | 添加主键。                                            |
| `$table->primary(['id', 'parent_id']);`          | 添加复合键。                                           |
| `$table->unique('email');`                       | 添加唯一索引。                                           |
| `$table->index('state');`                        | 添加索引。                                                 |
| `$table->fullText('body');`                      | 添加全文索引（MariaDB / MySQL / PostgreSQL）。         |
| `$table->fullText('body')->language('english');` | 添加指定语言的全文索引（PostgreSQL）。 |
| `$table->spatialIndex('location');`              | 添加空间索引（SQLite 除外）。                          |
| `$table->vectorIndex('embedding');`              | 添加向量索引（MariaDB / PostgreSQL）。                    |

</div>

<a name="online-index-creation"></a>
#### 在线创建索引

默认情况下，在大型表上创建索引可能会锁定表，并在构建索引期间阻止读写。使用 PostgreSQL 或 SQL Server 时，您可以将 `online` 方法链式调用到索引定义上，以在不锁定表的情况下创建索引，从而允许应用程序在创建索引期间继续读写数据：

```php
$table->unique('email')->online();
```

使用 PostgreSQL 时，这会在索引创建语句中添加 `CONCURRENTLY` 选项。使用 SQL Server 时，这会添加 `WITH (online = on)` 选项。

使用 MySQL 时，您可以将 `inplace` 修饰符链式调用到索引或外键定义上，以指定该操作应使用 `INPLACE` 算法：

```php
$table->index('email')->inplace();

$table->foreign('user_id')->references('id')->on('users')->inplace();
```

`inplace` 修饰符可以与 `lock` 修饰符组合使用，以控制操作期间的表锁定：

```php
$table->index('email')->inplace()->lock('none');
```

对外键操作使用 `inplace` 修饰符时，必须禁用外键检查。

请参阅 [MySQL 的文档](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)以确定哪些操作支持 `INPLACE` 算法和锁模式。

<a name="renaming-indexes"></a>
### 重命名索引

要重命名索引，可以使用 schema 构建器 blueprint 提供的 `renameIndex` 方法。该方法接受当前索引名称作为第一个参数，期望的名称作为第二个参数：

```php
$table->renameIndex('from', 'to');
```

<a name="dropping-indexes"></a>
### 删除索引

要删除索引，必须指定索引的名称。默认情况下，Laravel 会根据表名、被索引列的名称和索引类型自动分配索引名称。以下是一些示例：

<div class="overflow-auto">

| 命令 | 描述 |
| ------------------------------------------------------------- | ----------------------------------------------------------- |
| `$table->dropPrimary('users_id_primary');`                    | 从 “users” 表删除主键。                  |
| `$table->dropUnique('users_email_unique');`                   | 从 “users” 表删除唯一索引。                 |
| `$table->dropIndex('geo_state_index');`                       | 从 “geo” 表删除基本索引。                    |
| `$table->dropFullText('posts_body_fulltext');`                | 从 “posts” 表删除全文索引。              |
| `$table->dropSpatialIndex('geo_location_spatialindex');`      | 从 “geo” 表删除空间索引（SQLite 除外）。 |
| `$table->dropVectorIndex('documents_embedding_vectorindex');` | 从 “documents” 表删除向量索引。             |

</div>

如果您将列数组传递给删除索引的方法，则将根据表名、列和索引类型生成约定的索引名称：

```php
Schema::table('geo', function (Blueprint $table) {
    $table->dropIndex(['state']); // Drops index 'geo_state_index'
});
```

<a name="foreign-key-constraints"></a>
### 外键约束

Laravel 还提供对创建外键约束的支持，外键约束用于在数据库级别强制实现引用完整性。例如，让我们在 `posts` 表上定义一个引用 `users` 表 `id` 列的 `user_id` 列：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->unsignedBigInteger('user_id');

    $table->foreign('user_id')->references('id')->on('users');
});
```

由于此语法相当冗长，Laravel 提供了额外的更简洁的方法，这些方法使用约定来提供更好的开发者体验。当使用 `foreignId` 方法创建列时，上面的示例可以重写如下：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained();
});
```

`foreignId` 方法创建一个 `UNSIGNED BIGINT` 等效列，而 `constrained` 方法将使用约定来确定被引用的表和列。如果您的表名不符合 Laravel 的约定，可以手动将其提供给 `constrained` 方法。此外，还可以指定应分配给生成索引的名称：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained(
        table: 'users', indexName: 'posts_user_id'
    );
});
```

您还可以为约束的“on delete”和“on update”属性指定所需的操作：

```php
$table->foreignId('user_id')
    ->constrained()
    ->onUpdate('cascade')
    ->onDelete('cascade');
```

还为这些操作提供了另一种更具表现力的语法：

<div class="overflow-auto">

| 方法 | 描述 |
| ----------------------------- | ------------------------------------------------- |
| `$table->cascadeOnUpdate();`  | 更新应级联。                           |
| `$table->restrictOnUpdate();` | 更新应受限。                     |
| `$table->nullOnUpdate();`     | 更新应将外键值设置为 null。 |
| `$table->noActionOnUpdate();` | 更新时不采取操作。                             |
| `$table->cascadeOnDelete();`  | 删除应级联。                           |
| `$table->restrictOnDelete();` | 删除应受限。                     |
| `$table->nullOnDelete();`     | 删除时应将外键值设置为 null。 |
| `$table->noActionOnDelete();` | 如果存在子记录，则阻止删除。          |

</div>

任何额外的[列修饰符](#column-modifiers)都必须在 `constrained` 方法之前调用：

```php
$table->foreignId('user_id')
    ->nullable()
    ->constrained();
```

<a name="dropping-foreign-keys"></a>
#### 删除外键

要删除外键，可以使用 `dropForeign` 方法，并将要删除的外键约束名称作为参数传入。外键约束使用与索引相同的命名约定。换句话说，外键约束名称基于表名和约束中的列名，后跟 "\_foreign" 后缀：

```php
$table->dropForeign('posts_user_id_foreign');
```

或者，您可以将包含外键列名的数组传递给 `dropForeign` 方法。该数组将使用 Laravel 的约束命名约定转换为外键约束名称：

```php
$table->dropForeign(['user_id']);
```

<a name="toggling-foreign-key-constraints"></a>
#### 切换外键约束

您可以在迁移中使用以下方法启用或禁用外键约束：

```php
Schema::enableForeignKeyConstraints();

Schema::disableForeignKeyConstraints();

Schema::withoutForeignKeyConstraints(function () {
    // Constraints disabled within this closure...
});
```

> [!WARNING]
> SQLite 默认禁用外键约束。使用 SQLite 时，请确保在尝试在迁移中创建外键之前，在数据库配置中[启用外键支持](/docs/{{version}}/database#configuration)。

<a name="events"></a>
## 事件

为了方便起见，每个迁移操作都会分发一个[事件](/docs/{{version}}/events)。除 `SchemaDumped` 和 `SchemaLoaded` 之外，以下所有事件都实现了 `Illuminate\Contracts\Database\Events\MigrationEvent` 接口：

<div class="overflow-auto">

| 类 | 描述 |
| ------------------------------------------------ | ------------------------------------------------ |
| `Illuminate\Database\Events\DatabaseRefreshed`   | `migrate:fresh` 或 `migrate:refresh` 命令已完成。 |
| `Illuminate\Database\Events\MigrationsStarted`   | 一批迁移即将执行。   |
| `Illuminate\Database\Events\MigrationsEnded`     | 一批迁移已完成。              |
| `Illuminate\Database\Events\MigrationStarted`    | 单个迁移即将执行。      |
| `Illuminate\Database\Events\MigrationEnded`      | 单个迁移已完成。                 |
| `Illuminate\Database\Events\MigrationFailed`     | 单个迁移已失败。                   |
| `Illuminate\Database\Events\NoPendingMigrations` | 迁移命令未找到待定迁移。 |
| `Illuminate\Database\Events\SchemaDumped`        | 数据库 schema 转储已完成。             |
| `Illuminate\Database\Events\SchemaLoaded`        | 现有数据库 schema 转储已加载。     |

</div>
