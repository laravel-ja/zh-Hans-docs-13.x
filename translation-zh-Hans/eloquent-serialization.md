# Eloquent：序列化

- [简介](#introduction)
- [序列化模型与集合](#serializing-models-and-collections)
    - [序列化为数组](#serializing-to-arrays)
    - [序列化为 JSON](#serializing-to-json)
- [从 JSON 中隐藏属性](#hiding-attributes-from-json)
- [向 JSON 追加值](#appending-values-to-json)
- [日期序列化](#date-serialization)

<a name="introduction"></a>
## 简介

在使用 Laravel 构建 API 时，你经常需要将模型和关系转换为数组或 JSON。Eloquent 提供了便捷的方法来进行这些转换，还可以控制模型的序列化表示中包含哪些属性。

> [!NOTE]
> 如需更稳健地处理 Eloquent 模型和集合的 JSON 序列化，请查看 [Eloquent API 资源](/docs/{{version}}/eloquent-resources) 的文档。

<a name="serializing-models-and-collections"></a>
## 序列化模型与集合

<a name="serializing-to-arrays"></a>
### 序列化为数组

要将模型及其已加载的[关系](/docs/{{version}}/eloquent-relationships)转换为数组，你应使用 `toArray` 方法。该方法是递归的，因此所有属性和所有关系（包括嵌套的关系）都会被转换为数组：

```php
use App\Models\User;

$user = User::with('roles')->first();

return $user->toArray();
```

`attributesToArray` 方法可用于将模型的属性转换为数组，但不会转换其关系：

```php
$user = User::first();

return $user->attributesToArray();
```

你还可以通过在集合实例上调用 `toArray` 方法，将整个模型[集合](/docs/{{version}}/eloquent-collections)转换为数组：

```php
$users = User::all();

return $users->toArray();
```

<a name="serializing-to-json"></a>
### 序列化为 JSON

要将模型转换为 JSON，你应使用 `toJson` 方法。与 `toArray` 一样，`toJson` 方法是递归的，因此所有属性和关系都会被转换为 JSON。你还可以指定任何[由 PHP 支持](https://secure.php.net/manual/en/function.json-encode.php)的 JSON 编码选项：

```php
use App\Models\User;

$user = User::find(1);

return $user->toJson();

return $user->toJson(JSON_PRETTY_PRINT);
```

或者，你可以将模型或集合转换为字符串，这会自动在模型或集合上调用 `toJson` 方法：

```php
return (string) User::find(1);
```

由于模型和集合在转换为字符串时会被转换为 JSON，你可以直接从应用程序的路由或控制器返回 Eloquent 对象。当从路由或控制器返回 Eloquent 模型和集合时，Laravel 会自动将它们序列化为 JSON：

```php
Route::get('/users', function () {
    return User::all();
});
```

<a name="relationships"></a>
#### 关系

当 Eloquent 模型被转换为 JSON 时，其已加载的关系会自动作为 JSON 对象的属性包含在内。此外，尽管 Eloquent 关系方法使用“驼峰式（camel case）”方法名定义，但关系的 JSON 属性将是“蛇形命名（snake case）”的。

<a name="hiding-attributes-from-json"></a>
## 从 JSON 中隐藏属性

有时你可能希望限制包含在模型数组或 JSON 表示中的属性，例如密码。为此，你可以在模型上使用 `Hidden` 属性。列在 `Hidden` 属性中的属性将不会包含在模型的序列化表示中：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Hidden;
use Illuminate\Database\Eloquent\Model;

#[Hidden(['password'])]
class User extends Model
{
    // ...
}
```


> [!NOTE]
> 要隐藏关系，请将关系的方法名添加到 Eloquent 模型的 `Hidden` 属性中。

或者，你可以使用 `Visible` 属性来定义应包含在模型数组和 JSON 表示中的属性“允许列表”。所有未出现在 `Visible` 属性中的属性，在模型转换为数组或 JSON 时都将被隐藏：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Visible;
use Illuminate\Database\Eloquent\Model;

#[Visible(['first_name', 'last_name'])]
class User extends Model
{
    // ...
}
```

<a name="temporarily-modifying-attribute-visibility"></a>
#### 临时修改属性可见性

如果你希望在给定的模型实例上使一些通常隐藏的属性可见，可以使用 `makeVisible` 或 `mergeVisible` 方法。`makeVisible` 方法返回模型实例：

```php
return $user->makeVisible('attribute')->toArray();

return $user->mergeVisible(['name', 'email'])->toArray();
```

同样，如果你希望隐藏一些通常可见的属性，可以使用 `makeHidden` 或 `mergeHidden` 方法：

```php
return $user->makeHidden('attribute')->toArray();

return $user->mergeHidden(['name', 'email'])->toArray();
```

如果你希望临时覆盖所有可见或隐藏属性，可以分别使用 `setVisible` 和 `setHidden` 方法：

```php
return $user->setVisible(['id', 'name'])->toArray();

return $user->setHidden(['email', 'password', 'remember_token'])->toArray();
```

<a name="appending-values-to-json"></a>
## 向 JSON 追加值

有时，在将模型转换为数组或 JSON 时，你可能希望添加在数据库中没有对应列的属性。为此，请先为该值定义一个[访问器](/docs/{{version}}/eloquent-mutators)：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Determine if the user is an administrator.
     */
    protected function isAdmin(): Attribute
    {
        return new Attribute(
            get: fn () => 'yes',
        );
    }
}
```

如果你希望访问器始终被追加到模型的数组和 JSON 表示中，可以在模型上使用 `Appends` 属性。请注意，属性名通常使用其“蛇形命名（snake case）”的序列化表示来引用，即使访问器的 PHP 方法使用“驼峰式（camel case）”定义：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Appends;
use Illuminate\Database\Eloquent\Model;

#[Appends(['is_admin'])]
class User extends Model
{
    // ...
}
```

一旦该属性被添加到 `appends` 列表，它将被包含在模型的数组和 JSON 表示中。`appends` 数组中的属性也会遵循模型上配置的 `visible` 和 `hidden` 设置。

<a name="appending-at-run-time"></a>
#### 运行时追加

在运行时，你可以指示模型实例使用 `append` 或 `mergeAppends` 方法追加额外属性。或者，你可以使用 `setAppends` 方法覆盖给定模型实例的整个追加属性数组：

```php
return $user->append('is_admin')->toArray();

return $user->mergeAppends(['is_admin', 'status'])->toArray();

return $user->setAppends(['is_admin'])->toArray();
```

同样，如果你希望从模型中移除所有追加属性，可以使用 `withoutAppends` 方法：

```php
return $user->withoutAppends()->toArray();
```

<a name="date-serialization"></a>
## 日期序列化

<a name="customizing-the-default-date-format"></a>
#### 自定义默认日期格式

你可以通过重写 `serializeDate` 方法来定制默认的序列化格式。该方法不会影响日期存入数据库时的格式化方式：

```php
/**
 * Prepare a date for array / JSON serialization.
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

<a name="customizing-the-date-format-per-attribute"></a>
#### 自定义每个属性的日期格式

你可以在模型的[类型转换声明](/docs/{{version}}/eloquent-mutators#attribute-casting)中指定日期格式，从而自定义各个 Eloquent 日期属性的序列化格式：

```php
protected function casts(): array
{
    return [
        'birthday' => 'date:Y-m-d',
        'joined_at' => 'datetime:Y-m-d H:00',
    ];
}
```
