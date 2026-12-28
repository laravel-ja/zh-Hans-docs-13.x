# 加密

- [简介](#introduction)
- [配置](#configuration)
    - [优雅地轮换加密密钥](#gracefully-rotating-encryption-keys)
- [使用加密器](#using-the-encrypter)

<a name="introduction"></a>
## 简介

Laravel 的加密服务提供了一个简单、便捷的接口，可通过 OpenSSL 使用 AES-256 和 AES-128 加密来加密和解密文本。Laravel 的所有加密值都使用消息认证码（MAC）进行签名，因此一旦加密，其底层值便无法被修改或篡改。

<a name="configuration"></a>
## 配置

在使用 Laravel 的加密器之前，你必须在 `config/app.php` 配置文件中设置 `key` 配置选项。此配置值由 `APP_KEY` 环境变量驱动。你应使用 `php artisan key:generate` 命令生成该变量的值，因为 `key:generate` 命令会使用 PHP 的安全随机字节生成器为你的应用构建一个密码学安全的密钥。通常，`APP_KEY` 环境变量的值会在 [Laravel 的安装](/docs/{{version}}/installation) 期间为你生成。

<a name="gracefully-rotating-encryption-keys"></a>
### 优雅地轮换加密密钥

如果你更改了应用的加密密钥，所有已认证的用户会话都将从你的应用中被登出。这是因为每个 Cookie（包括会话 Cookie）都由 Laravel 加密。此外，先前加密密钥所加密的任何数据也将无法再被解密。

为缓解此问题，Laravel 允许你在应用的 `APP_PREVIOUS_KEYS` 环境变量中列出先前的加密密钥。该变量可以包含一个以逗号分隔的列表，列出你所有先前的加密密钥：

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

当你设置此环境变量后，Laravel 在加密值时始终使用“当前”加密密钥。然而，在解密值时，Laravel 会先尝试当前密钥，如果使用当前密钥解密失败，Laravel 将尝试所有先前的密钥，直到其中一个密钥能够解密该值。

这种优雅解密的方案允许用户即使加密密钥被轮换，也能不间断地继续使用你的应用。

<a name="using-the-encrypter"></a>
## 使用加密器

<a name="encrypting-a-value"></a>
#### 加密值

你可以使用 `Crypt` 门面提供的 `encryptString` 方法加密一个值。所有加密值都使用 OpenSSL 和 AES-256-CBC 密码算法加密。此外，所有加密值都使用消息认证码（MAC）进行签名。集成的消息认证码将阻止对任何被恶意用户篡改的值进行解密：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Crypt;

class DigitalOceanTokenController extends Controller
{
    /**
     * Store a DigitalOcean API token for the user.
     */
    public function store(Request $request): RedirectResponse
    {
        $request->user()->fill([
            'token' => Crypt::encryptString($request->token),
        ])->save();

        return redirect('/secrets');
    }
}
```

<a name="decrypting-a-value"></a>
#### 解密值

你可以使用 `Crypt` 门面提供的 `decryptString` 方法解密值。如果该值无法被正确解密，例如消息认证码无效时，将抛出 `Illuminate\Contracts\Encryption\DecryptException`：

```php
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;

try {
    $decrypted = Crypt::decryptString($encryptedValue);
} catch (DecryptException $e) {
    // ...
}
```
