# 哈希

- [简介](#introduction)
- [配置](#configuration)
- [基本用法](#basic-usage)
    - [哈希密码](#hashing-passwords)
    - [验证密码是否与哈希匹配](#verifying-that-a-password-matches-a-hash)
    - [判断密码是否需要重新哈希](#determining-if-a-password-needs-to-be-rehashed)
- [哈希算法验证](#hash-algorithm-verification)

<a name="introduction"></a>
## 简介

Laravel 的 `Hash` [门面](/docs/{{version}}/facades) 提供了安全的 Bcrypt 和 Argon2 哈希功能，用于存储用户密码。如果您正在使用某个 [Laravel 应用入门套件](/docs/{{version}}/starter-kits)，则默认情况下注册和认证将使用 Bcrypt。

Bcrypt 是哈希密码的绝佳选择，因为它的“工作因子”可以调整，这意味着随着硬件性能的提升，生成哈希所需的时间也可以增加。对密码进行哈希时，慢一点是好事。算法对密码进行哈希所需的时间越长，恶意用户生成可用于对应用程序进行暴力破解攻击的所有可能字符串哈希值的“彩虹表”所需的时间也就越长。

<a name="configuration"></a>
## 配置

默认情况下，Laravel 在哈希数据时使用 `bcrypt` 哈希驱动程序。不过，还支持其他几种哈希驱动程序，包括 [argon](https://en.wikipedia.org/wiki/Argon2) 和 [argon2id](https://en.wikipedia.org/wiki/Argon2)。

您可以使用 `HASH_DRIVER` 环境变量指定应用程序的哈希驱动程序。但是，如果您想要自定义 Laravel 所有哈希驱动程序的选项，应使用 `config:publish` Artisan 命令发布完整的 `hashing` 配置文件：

```shell
php artisan config:publish hashing
```

<a name="basic-usage"></a>
## 基本用法

<a name="hashing-passwords"></a>
### 哈希密码

您可以通过调用 `Hash` 门面上的 `make` 方法对密码进行哈希：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

class PasswordController extends Controller
{
    /**
     * Update the password for the user.
     */
    public function update(Request $request): RedirectResponse
    {
        // Validate the new password length...

        $request->user()->fill([
            'password' => Hash::make($request->newPassword)
        ])->save();

        return redirect('/profile');
    }
}
```

<a name="adjusting-the-bcrypt-work-factor"></a>
#### 调整 Bcrypt 工作因子

如果您使用 Bcrypt 算法，`make` 方法允许您通过 `rounds` 选项管理算法的工作因子；不过，Laravel 管理的默认工作因子对大多数应用程序来说是合适的：

```php
$hashed = Hash::make('password', [
    'rounds' => 12,
]);
```

<a name="adjusting-the-argon2-work-factor"></a>
#### 调整 Argon2 工作因子

如果您使用 Argon2 算法，`make` 方法允许您通过 `memory`、`time` 和 `threads` 选项管理算法的工作因子；不过，Laravel 管理的默认值对大多数应用程序来说是合适的：

```php
$hashed = Hash::make('password', [
    'memory' => 1024,
    'time' => 2,
    'threads' => 2,
]);
```

> [!NOTE]
> 有关这些选项的更多信息，请参阅[关于 Argon 哈希的官方 PHP 文档](https://secure.php.net/manual/en/function.password-hash.php)。

<a name="verifying-that-a-password-matches-a-hash"></a>
### 验证密码是否与哈希匹配

`Hash` 门面提供的 `check` 方法允许您验证给定的纯文本字符串是否对应给定的哈希：

```php
if (Hash::check('plain-text', $hashedPassword)) {
    // The passwords match...
}
```

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### 判断密码是否需要重新哈希

`Hash` 门面提供的 `needsRehash` 方法允许您判断自密码被哈希以来哈希器使用的工作因子是否发生了变化。一些应用程序选择在应用程序的认证过程中执行此检查：

```php
if (Hash::needsRehash($hashed)) {
    $hashed = Hash::make('plain-text');
}
```

<a name="hash-algorithm-verification"></a>
## 哈希算法验证

为了防止哈希算法被操纵，Laravel 的 `Hash::check` 方法会首先验证给定的哈希是使用应用程序所选哈希算法生成的。如果算法不同，将抛出 `RuntimeException` 异常。

这是大多数应用程序的预期行为，在这些应用程序中，哈希算法不应发生变化，而不同的算法可能表明存在恶意攻击。但是，如果您需要在应用程序中支持多种哈希算法，例如在从一种算法迁移到另一种算法时，可以通过将 `HASH_VERIFY` 环境变量设置为 `false` 来禁用哈希算法验证：

```ini
HASH_VERIFY=false
```
