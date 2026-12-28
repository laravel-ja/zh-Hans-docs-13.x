# 广播

- [简介](#introduction)
- [快速开始](#quickstart)
- [服务端安装](#server-side-installation)
    - [Reverb](#reverb)
    - [Pusher Channels](#pusher-channels)
    - [Ably](#ably)
    - [Mercure](#mercure)
- [客户端安装](#client-side-installation)
    - [Reverb](#client-reverb)
    - [Pusher Channels](#client-pusher-channels)
    - [Ably](#client-ably)
    - [Mercure](#client-mercure)
- [概念概述](#concept-overview)
    - [使用示例应用程序](#using-example-application)
- [定义广播事件](#defining-broadcast-events)
    - [广播名称](#broadcast-name)
    - [广播数据](#broadcast-data)
    - [广播队列](#broadcast-queue)
    - [广播条件](#broadcast-conditions)
    - [广播与数据库事务](#broadcasting-and-database-transactions)
- [频道授权](#authorizing-channels)
    - [定义授权回调](#defining-authorization-callbacks)
    - [定义频道类](#defining-channel-classes)
- [广播事件](#broadcasting-events)
    - [仅广播给其他人](#only-to-others)
    - [自定义连接](#customizing-the-connection)
    - [匿名事件](#anonymous-events)
    - [挽救广播](#rescuing-broadcasts)
- [接收广播](#receiving-broadcasts)
    - [监听事件](#listening-for-events)
    - [离开频道](#leaving-a-channel)
    - [命名空间](#namespaces)
    - [使用 React、Vue 或 Svelte](#using-react-or-vue)
- [存在频道](#presence-channels)
    - [授权存在频道](#authorizing-presence-channels)
    - [加入存在频道](#joining-presence-channels)
    - [向存在频道广播](#broadcasting-to-presence-channels)
- [加密私有频道](#encrypted-private-channels)
- [模型广播](#model-broadcasting)
    - [模型广播约定](#model-broadcasting-conventions)
    - [监听模型广播](#listening-for-model-broadcasts)
- [客户端事件](#client-events)
- [通知](#notifications)

<a name="introduction"></a>
## 简介

在许多现代 Web 应用程序中，WebSocket 用于实现实时、动态更新的用户界面。当服务器上的某些数据更新时，通常会在 WebSocket 连接上发送一条消息，由客户端处理。对于持续轮询应用程序服务器以获取应反映在 UI 中的数据更改，WebSocket 提供了一种更高效的替代方案。

例如，假设你的应用程序能够将用户数据导出为 CSV 文件并通过电子邮件发送给用户。然而，创建此 CSV 文件需要花费几分钟，因此你选择在[队列任务](/docs/{{version}}/queues)中创建并发送该 CSV。当 CSV 已创建并发送给用户后，我们可以使用事件广播来分发一个 `App\Events\UserDataExported` 事件，由应用程序的 JavaScript 接收。一旦收到该事件，我们就可以向用户显示一条消息，告知其 CSV 已通过电子邮件发送给他们，而无需他们刷新页面。

为了帮助你构建这类功能，Laravel 使你能够轻松地通过 WebSocket 连接“广播”服务器端的 Laravel [事件](/docs/{{version}}/events)。广播 Laravel 事件让你可以在服务器端 Laravel 应用程序与客户端 JavaScript 应用程序之间共享相同的事件名称和数据。

广播背后的核心概念很简单：客户端连接到前端的命名频道，而你的 Laravel 应用程序在后端向这些频道广播事件。这些事件可以包含你希望提供给前端的任何附加数据。

<a name="supported-drivers"></a>
#### 支持的驱动

默认情况下，Laravel 包含四个服务器端广播驱动供你选择：[Laravel Reverb](https://reverb.laravel.com)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com) 和 [Mercure](https://mercure.rocks)。

> [!NOTE]
> 在深入了解事件广播之前，请确保你已阅读 Laravel 关于[事件与监听器](/docs/{{version}}/events)的文档。

<a name="quickstart"></a>
## 快速开始

默认情况下，新的 Laravel 应用程序未启用广播。你可以使用 `install:broadcasting` Artisan 命令启用广播：

```shell
php artisan install:broadcasting
```

`install:broadcasting` 命令会提示你选择要使用的事件广播服务。此外，它还会创建 `config/broadcasting.php` 配置文件和 `routes/channels.php` 文件，你可以在其中注册应用程序的广播授权路由和回调。

Laravel 开箱即用地支持多个广播驱动：[Laravel Reverb](/docs/{{version}}/reverb)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com)、[Mercure](https://mercure.rocks)，以及用于本地开发和调试的 `log` 驱动。此外，还包含一个 `null` 驱动，允许你在测试期间禁用广播。`config/broadcasting.php` 配置文件中包含了每种驱动的配置示例。

应用程序的所有事件广播配置都存储在 `config/broadcasting.php` 配置文件中。如果你的应用程序中不存在该文件，不必担心；运行 `install:broadcasting` Artisan 命令时会创建它。

<a name="quickstart-next-steps"></a>
#### 后续步骤

启用事件广播后，你就可以进一步了解[定义广播事件](#defining-broadcast-events)和[监听事件](#listening-for-events)。如果你使用的是 Laravel 的 React、Vue 或 Svelte [入门套件](/docs/{{version}}/starter-kits)，则可以使用 Echo 的 [useEcho hook](#using-react-or-vue) 监听事件。

> [!NOTE]
> 在广播任何事件之前，你应首先配置并运行[队列 worker](/docs/{{version}}/queues)。所有事件广播都通过队列任务完成，以免应用程序的响应时间因事件广播而受到严重影响。Mercure 驱动是一个例外，因为它默认[同步广播事件](#mercure-synchronous-broadcasting)。

<a name="server-side-installation"></a>
## 服务端安装

要开始使用 Laravel 的事件广播，我们需要在 Laravel 应用程序内进行一些配置，并安装几个包。

事件广播由服务器端广播驱动完成，该驱动广播你的 Laravel 事件，以便 Laravel Echo（一个 JavaScript 库）可以在浏览器客户端中接收它们。别担心——我们将逐步介绍安装过程的每个部分。

<a name="reverb"></a>
### Reverb

要在使用 Reverb 作为事件广播器的同时快速启用对 Laravel 广播功能的支持，请使用 `--reverb` 选项调用 `install:broadcasting` Artisan 命令。该 Artisan 命令将安装 Reverb 所需的 Composer 和 NPM 包，并使用适当的变量更新应用程序的 `.env` 文件：

```shell
php artisan install:broadcasting --reverb
```

<a name="reverb-manual-installation"></a>
#### 手动安装

运行 `install:broadcasting` 命令时，系统会提示你安装 [Laravel Reverb](/docs/{{version}}/reverb)。当然，你也可以使用 Composer 包管理器手动安装 Reverb：

```shell
composer require laravel/reverb
```

安装包后，你可以运行 Reverb 的安装命令来发布配置、添加 Reverb 所需的环境变量，并在应用程序中启用事件广播：

```shell
php artisan reverb:install
```

你可以在 [Reverb 文档](/docs/{{version}}/reverb)中找到详细的 Reverb 安装和使用说明。

<a name="pusher-channels"></a>
### Pusher Channels

要在使用 Pusher 作为事件广播器的同时快速启用对 Laravel 广播功能的支持，请使用 `--pusher` 选项调用 `install:broadcasting` Artisan 命令。该 Artisan 命令会提示你输入 Pusher 凭据，安装 Pusher PHP 和 JavaScript SDK，并使用适当的变量更新应用程序的 `.env` 文件：

```shell
php artisan install:broadcasting --pusher
```

<a name="pusher-manual-installation"></a>
#### 手动安装

要手动安装 Pusher 支持，你应使用 Composer 包管理器安装 Pusher Channels PHP SDK：

```shell
composer require pusher/pusher-php-server
```

接下来，你应在 `config/broadcasting.php` 配置文件中配置 Pusher Channels 凭据。此文件中已包含 Pusher Channels 配置示例，使你可以快速指定 key、secret 和应用程序 ID。通常，你应在应用程序的 `.env` 文件中配置 Pusher Channels 凭据：

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"
```

`config/broadcasting.php` 文件的 `pusher` 配置还允许你指定 Channels 支持的额外 `options`，例如集群。

然后，在应用程序的 `.env` 文件中将 `BROADCAST_CONNECTION` 环境变量设置为 `pusher`：

```ini
BROADCAST_CONNECTION=pusher
```

最后，你就可以安装并配置 [Laravel Echo](#client-side-installation) 了，它将在客户端接收广播事件。

<a name="pusher-manual-installation-encrypted-private-channels"></a>
#### 加密私有频道

如果你计划使用[端到端加密的私有频道](#encrypted-private-channels)，应在 `pusher` 连接的 `options` 数组中添加一个 `encryption_master_key_base64` 选项，其中包含经 base64 编码的 32 字节密钥：

```php
'options' => [
    // ...
    'encryption_master_key_base64' => env('PUSHER_ENCRYPTION_MASTER_KEY'),
],
```

你可以使用 `openssl` 命令生成合适的密钥：

```shell
openssl rand -base64 32
```

<a name="ably"></a>
### Ably

> [!NOTE]
> 下面的文档讨论了如何在“Pusher 兼容”模式下使用 Ably。然而，Ably 团队推荐并维护了一个能够利用 Ably 独特能力的广播器和 Echo 客户端。有关使用 Ably 维护的驱动的更多信息，请[查阅 Ably 的 Laravel 广播器文档](https://github.com/ably/laravel-broadcaster)。

要在使用 [Ably](https://ably.com) 作为事件广播器的同时快速启用对 Laravel 广播功能的支持，请使用 `--ably` 选项调用 `install:broadcasting` Artisan 命令。该 Artisan 命令会提示你输入 Ably 凭据，安装 Ably PHP 和 JavaScript SDK，并使用适当的变量更新应用程序的 `.env` 文件：

```shell
php artisan install:broadcasting --ably
```

**在继续之前，你应在 Ably 应用程序设置中启用 Pusher 协议支持。你可以在 Ably 应用程序设置仪表板的“Protocol Adapter Settings”部分启用此功能。**

<a name="ably-manual-installation"></a>
#### 手动安装

要手动安装 Ably 支持，你应使用 Composer 包管理器安装 Ably PHP SDK：

```shell
composer require ably/pubsub-server
```

> [!NOTE]
> `ably/pubsub-server` 包取代了 `ably/ably-php` 包。如果你的应用程序当前正在使用 `ably/ably-php`，则应将其替换为 `ably/pubsub-server`。如果你的 Ably 配置包含 `environment` 或 `restHost` 选项，则应将它们替换为 `endpoint` 选项，因为 `ably/pubsub-server` 会忽略这些选项。有关更多信息，请查阅 Ably 的[升级指南](https://github.com/ably/ably-pubsub-php/blob/main/UPDATING.md)。

接下来，你应在 `config/broadcasting.php` 配置文件中配置 Ably 凭据。此文件中已包含 Ably 配置示例，使你可以快速指定 key。通常，该值应通过 `ABLY_KEY` [环境变量](/docs/{{version}}/configuration#environment-configuration)设置：

```ini
ABLY_KEY=your-ably-key
```

然后，在应用程序的 `.env` 文件中将 `BROADCAST_CONNECTION` 环境变量设置为 `ably`：

```ini
BROADCAST_CONNECTION=ably
```

最后，你就可以安装并配置 [Laravel Echo](#client-side-installation) 了，它将在客户端接收广播事件。

<a name="mercure"></a>
### Mercure

要在使用 Mercure 作为事件广播器的同时快速启用对 Laravel 广播功能的支持，请使用 `--mercure` 选项调用 `install:broadcasting` Artisan 命令。该 Artisan 命令会提示你输入 Mercure 凭据，安装 Mercure PHP 和 JavaScript SDK，并使用适当的变量更新应用程序的 `.env` 文件：

```shell
php artisan install:broadcasting --mercure
```

<a name="mercure-manual-installation"></a>
#### 手动安装

要手动安装 Mercure 支持，你应安装 Symfony Mercure 组件和 JWT 库：

```shell
composer require symfony/mercure:^0.8 web-token/jwt-library:^4.1
```

接下来，你应在应用程序的 `.env` 文件中配置 Mercure 连接：

```ini
BROADCAST_CONNECTION=mercure

MERCURE_URL=https://mercure.example.com/.well-known/mercure
MERCURE_PUBLIC_URL=https://mercure.example.com/.well-known/mercure
MERCURE_JWT_SECRET=<your-mercure-jwt-secret>
```

`MERCURE_URL` 值是 Laravel 用来发布更新的 URL，而 `MERCURE_PUBLIC_URL` 是浏览器客户端用来订阅的 URL。你的 Mercure hub 必须配置相同的 JWT secret。

要使用[端到端加密的私有频道](#encrypted-private-channels)，请配置一个 32 字节的 `MERCURE_ENCRYPTION_KEY` 环境变量：

```ini
MERCURE_ENCRYPTION_KEY=<your-32-byte-encryption-key>
```

最后，你就可以安装并配置 [Laravel Echo](#client-side-installation) 了，它将在客户端接收广播事件。

<a name="mercure-frankenphp"></a>
#### FrankenPHP 的内置 Hub

[FrankenPHP](https://frankenphp.dev) 包含一个内置的 Mercure hub。当你的应用程序由 FrankenPHP 提供服务时，可以将 `MERCURE_URL` 和 `MERCURE_PUBLIC_URL` 环境变量留空。Laravel 随后会直接将更新发布到 hub，而不发出任何 HTTP 请求，浏览器则在你的应用程序域上订阅 `/.well-known/mercure`。使用 [Laravel Octane](/docs/{{version}}/octane) 时，内置 hub 会自动配置。

只有在由 FrankenPHP 处理的请求中才能直接发布到内置 hub。要从其他进程（例如 Artisan 命令或队列 worker）广播事件，请配置 hub 的 URL：

```ini
MERCURE_URL="${APP_URL}/.well-known/mercure"
```

<a name="mercure-synchronous-broadcasting"></a>
#### 同步广播

与其他驱动不同，Mercure 驱动会立即广播事件而不是将其入队，因此不需要队列 worker。发布更新很快，因为 hub 会异步将更新分发给订阅者。要改为使用[队列](#broadcast-queue)广播事件，请将 `MERCURE_ASYNC` 环境变量设置为 `true`：

```ini
MERCURE_ASYNC=true
```

由于队列 worker 通过 HTTP 发布更新，`MERCURE_ASYNC` 需要 `MERCURE_URL` 环境变量。使用 FrankenPHP 的内置 hub 时，请将其设置为 hub 的 URL，[如上面所述](#mercure-frankenphp)。

<a name="client-side-installation"></a>
## 客户端安装

<a name="client-reverb"></a>
### Reverb

[Laravel Echo](https://github.com/laravel/echo) 是一个 JavaScript 库，它让订阅频道和监听服务器端广播驱动所广播的事件变得轻松无痛。

通过 `install:broadcasting` Artisan 命令安装 Laravel Reverb 时，Reverb 和 Echo 的脚手架及配置会自动注入到你的应用程序中。不过，如果你希望手动配置 Laravel Echo，可以按照以下说明操作。

<a name="reverb-client-manual-installation"></a>
#### 手动安装

要为应用程序的前端手动配置 Laravel Echo，请先安装 `pusher-js` 包，因为 Reverb 使用 Pusher 协议处理 WebSocket 订阅、频道和消息：

```shell
npm install --save-dev laravel-echo pusher-js
```

安装 Echo 后，你就可以在应用程序的 JavaScript 中创建一个新的 Echo 实例了。一个理想的位置是 Laravel 框架自带的 `resources/js/app.js` 文件末尾：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

接下来，你应该编译应用程序的资源：

```shell
npm run build
```

> [!WARNING]
> Laravel Echo 的 `reverb` 广播器需要 laravel-echo v1.16.0+。

<a name="client-pusher-channels"></a>
### Pusher Channels

[Laravel Echo](https://github.com/laravel/echo) 是一个 JavaScript 库，它让订阅频道和监听服务器端广播驱动所广播的事件变得轻松无痛。

通过 `install:broadcasting --pusher` Artisan 命令安装广播支持时，Pusher 和 Echo 的脚手架及配置会自动注入到你的应用程序中。不过，如果你希望手动配置 Laravel Echo，可以按照以下说明操作。

<a name="pusher-client-manual-installation"></a>
#### 手动安装

要为应用程序的前端手动配置 Laravel Echo，请先安装 `laravel-echo` 和 `pusher-js` 包，它们使用 Pusher 协议处理 WebSocket 订阅、频道和消息：

```shell
npm install --save-dev laravel-echo pusher-js
```

安装 Echo 后，你就可以在应用程序的 `resources/js/app.js` 文件中创建一个新的 Echo 实例了：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

接下来，你应在应用程序的 `.env` 文件中为 Pusher 环境变量定义适当的值。如果这些变量尚不存在于你的 `.env` 文件中，则应添加它们：

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

根据应用程序的需要调整 Echo 配置后，你可以编译应用程序的资源：

```shell
npm run build
```

> [!NOTE]
> 要详细了解如何编译应用程序的 JavaScript 资源，请查阅 [Vite](/docs/{{version}}/vite) 文档。

<a name="using-an-existing-client-instance"></a>
#### 使用现有的客户端实例

如果你已有一个预先配置好的 Pusher Channels 客户端实例并希望 Echo 使用它，可以通过 `client` 配置选项将其传递给 Echo：

```js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

const options = {
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY
}

window.Echo = new Echo({
    ...options,
    client: new Pusher(options.key, options)
});
```

<a name="client-ably"></a>
### Ably

> [!NOTE]
> 下面的文档讨论了如何在“Pusher 兼容”模式下使用 Ably。然而，Ably 团队推荐并维护了一个能够利用 Ably 独特能力的广播器和 Echo 客户端。有关使用 Ably 维护的驱动的更多信息，请[查阅 Ably 的 Laravel 广播器文档](https://github.com/ably/laravel-broadcaster)。

[Laravel Echo](https://github.com/laravel/echo) 是一个 JavaScript 库，它让订阅频道和监听服务器端广播驱动所广播的事件变得轻松无痛。

通过 `install:broadcasting --ably` Artisan 命令安装广播支持时，Ably 和 Echo 的脚手架及配置会自动注入到你的应用程序中。不过，如果你希望手动配置 Laravel Echo，可以按照以下说明操作。

<a name="ably-client-manual-installation"></a>
#### 手动安装

要为应用程序的前端手动配置 Laravel Echo，请先安装 `laravel-echo` 和 `pusher-js` 包，它们使用 Pusher 协议处理 WebSocket 订阅、频道和消息：

```shell
npm install --save-dev laravel-echo pusher-js
```

**在继续之前，你应在 Ably 应用程序设置中启用 Pusher 协议支持。你可以在 Ably 应用程序设置仪表板的“Protocol Adapter Settings”部分启用此功能。**

安装 Echo 后，你就可以在应用程序的 `resources/js/app.js` 文件中创建一个新的 Echo 实例了：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    wsHost: 'realtime-pusher.ably.io',
    wsPort: 443,
    disableStats: true,
    encrypted: true,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

你可能已经注意到，我们的 Ably Echo 配置引用了一个 `VITE_ABLY_PUBLIC_KEY` 环境变量。该变量的值应为你的 Ably 公钥。公钥是 Ably key 中 `:` 字符之前的部分。

根据你的需要调整 Echo 配置后，你可以编译应用程序的资源：

```shell
npm run dev
```

> [!NOTE]
> 要详细了解如何编译应用程序的 JavaScript 资源，请查阅 [Vite](/docs/{{version}}/vite) 文档。

<a name="client-mercure"></a>
### Mercure

要将 Mercure 与 Laravel Echo 配合使用，请安装 `laravel-echo` 包：

```shell
npm install --save-dev laravel-echo
```

接下来，使用 `mercure` 广播器创建一个 Echo 实例。`host` 选项默认为当前源上的 `/.well-known/mercure`：

```js tab=JavaScript
import Echo from 'laravel-echo';

window.Echo = new Echo({
    broadcaster: 'mercure',
    host: import.meta.env.VITE_MERCURE_HUB_URL,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "mercure",
});
```

在 `.env` 文件中定义 hub URL：

```ini
VITE_MERCURE_HUB_URL="${MERCURE_PUBLIC_URL}"
```

<a name="concept-overview"></a>
## 概念概述

Laravel 的事件广播允许你使用基于驱动的方式，将服务器端的 Laravel 事件广播到客户端的 JavaScript 应用程序。目前，Laravel 附带 [Laravel Reverb](https://reverb.laravel.com)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com) 和 [Mercure](https://mercure.rocks) 驱动。这些事件可以在客户端使用 [Laravel Echo](#client-side-installation) JavaScript 包轻松消费。

事件通过“频道”进行广播，频道可以指定为公共或私有。任何访问你应用程序的访客都可以订阅公共频道，无需任何认证或授权；然而，要订阅私有频道，用户必须经过认证并被授权监听该频道。

<a name="using-example-application"></a>
### 使用示例应用程序

在深入了解事件广播的各个组成部分之前，让我们以一个电子商务商店为例做一个高层次的概览。

假设我们的应用程序中有一个页面，允许用户查看其订单的配送状态。我们还要假设，当应用程序处理配送状态更新时，会触发一个 `OrderShipmentStatusUpdated` 事件：

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="the-shouldbroadcast-interface"></a>
#### `ShouldBroadcast` 接口

当用户查看其某个订单时，我们不希望他们必须刷新页面才能看到状态更新。相反，我们希望在这些更新创建时将其广播到应用程序。因此，我们需要用 `ShouldBroadcast` 接口标记 `OrderShipmentStatusUpdated` 事件。这将指示 Laravel 在事件被触发时广播它：

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    /**
     * The order instance.
     *
     * @var \App\Models\Order
     */
    public $order;
}
```

`ShouldBroadcast` 接口要求我们的事件定义一个 `broadcastOn` 方法。该方法负责返回事件应广播到的频道。生成的事件类中已经定义了这个方法的空存根，因此我们只需填写其细节。我们只希望订单的创建者能够查看状态更新，因此我们将在与该订单绑定的私有频道上广播该事件：

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channel the event should broadcast on.
 */
public function broadcastOn(): Channel
{
    return new PrivateChannel('orders.'.$this->order->id);
}
```

如果你希望事件在多个频道上广播，可以改为返回一个 `array`：

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PrivateChannel('orders.'.$this->order->id),
        // ...
    ];
}
```

<a name="example-application-authorizing-channels"></a>
#### 频道授权

请记住，用户必须获得授权才能监听私有频道。我们可以在应用程序的 `routes/channels.php` 文件中定义频道授权规则。在此示例中，我们需要验证任何试图监听私有 `orders.1` 频道的用户确实是该订单的创建者：

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

`channel` 方法接受两个参数：频道名称以及一个返回 `true` 或 `false` 的回调，用于指示用户是否有权监听该频道。

所有授权回调都以当前已认证的用户作为第一个参数，并以任何额外的通配符参数作为后续参数。在此示例中，我们使用 `{orderId}` 占位符来表示频道名称中的“ID”部分是通配符。

<a name="listening-for-event-broadcasts"></a>
#### 监听事件广播

接下来，剩下要做的是在我们的 JavaScript 应用程序中监听该事件。我们可以使用 [Laravel Echo](#client-side-installation) 来实现。Laravel Echo 内置的 React、Vue 和 Svelte hook 让入门变得简单，并且默认情况下，事件的所有公共属性都会包含在广播事件中：

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

<a name="defining-broadcast-events"></a>
## 定义广播事件

要告知 Laravel 某个事件应被广播，你必须在事件类上实现 `Illuminate\Contracts\Broadcasting\ShouldBroadcast` 接口。该接口已被导入到框架生成的所有事件类中，因此你可以轻松地将其添加到任何事件中。

`ShouldBroadcast` 接口要求你实现单个方法：`broadcastOn`。`broadcastOn` 方法应返回事件应广播到的一个频道或频道数组。这些频道应是 `Channel`、`PrivateChannel` 或 `PresenceChannel` 的实例。`Channel` 的实例表示任何用户都可以订阅的公共频道，而 `PrivateChannels` 和 `PresenceChannels` 表示需要[频道授权](#authorizing-channels)的私有频道：

```php
<?php

namespace App\Events;

use App\Models\User;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast
{
    use SerializesModels;

    /**
     * Create a new event instance.
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Get the channels the event should broadcast on.
     *
     * @return array<int, \Illuminate\Broadcasting\Channel>
     */
    public function broadcastOn(): array
    {
        return [
            new PrivateChannel('user.'.$this->user->id),
        ];
    }
}
```

实现 `ShouldBroadcast` 接口后，你只需像平常一样[触发事件](/docs/{{version}}/events)。事件触发后，一个[队列任务](/docs/{{version}}/queues)将使用你指定的广播驱动自动广播该事件。

<a name="broadcast-name"></a>
### 广播名称

默认情况下，Laravel 将使用事件的类名广播该事件。不过，你可以通过在事件上定义 `broadcastAs` 方法来自定义广播名称：

```php
/**
 * The event's broadcast name.
 */
public function broadcastAs(): string
{
    return 'server.created';
}
```

如果你使用 `broadcastAs` 方法自定义广播名称，请确保在注册监听器时加上前导 `.` 字符。这将指示 Echo 不要将应用程序的命名空间添加到事件名称前面：

```js
.listen('.server.created', function (e) {
    // ...
});
```

<a name="broadcast-data"></a>
### 广播数据

当事件被广播时，其所有 `public` 属性都会被自动序列化并作为事件的载荷广播，从而允许你从 JavaScript 应用程序访问其任何公共数据。因此，例如，如果你的事件有一个包含 Eloquent 模型的公共 `$user` 属性，该事件的广播载荷将是：

```json
{
    "user": {
        "id": 1,
        "name": "Patrick Stewart"
        ...
    }
}
```

然而，如果你希望对广播载荷进行更细粒度的控制，可以给事件添加一个 `broadcastWith` 方法。该方法应返回你希望作为事件载荷广播的数据数组：

```php
/**
 * Get the data to broadcast.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(): array
{
    return ['id' => $this->user->id];
}
```

<a name="broadcast-queue"></a>
### 广播队列

默认情况下，每个广播事件都会放入 `queue.php` 配置文件中指定的默认队列连接的默认队列中。你可以通过在事件类上使用 `Connection` 和 `Queue` 属性来自定义广播器使用的队列连接和名称：

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('redis')]
#[Queue('default')]
class ServerCreated implements ShouldBroadcast
{
    // ...
}
```

或者，你可以通过在事件上定义 `broadcastQueue` 方法来自定义队列名称：

```php
/**
 * The name of the queue on which to place the broadcasting job.
 */
public function broadcastQueue(): string
{
    return 'default';
}
```

如果你希望所有广播事件都使用同一个队列而不必自定义每个事件类，可以改为[将 `ShouldBroadcast` 契约路由到某个队列](/docs/{{version}}/queues#queue-routing)。

如果你希望改用 `sync` 队列而不是默认队列驱动来广播事件，可以实现 `ShouldBroadcastNow` 接口而不是 `ShouldBroadcast`：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;

class OrderShipmentStatusUpdated implements ShouldBroadcastNow
{
    // ...
}
```

<a name="broadcast-conditions"></a>
### 广播条件

有时你只想在给定条件为真时才广播事件。你可以通过在事件类中添加 `broadcastWhen` 方法来定义这些条件：

```php
/**
 * Determine if this event should broadcast.
 */
public function broadcastWhen(): bool
{
    return $this->order->value > 100;
}
```

<a name="broadcasting-and-database-transactions"></a>
#### 广播与数据库事务

当广播事件在数据库事务中分发时，它们可能会在数据库事务提交之前被队列处理。发生这种情况时，你在数据库事务期间对模型或数据库记录所做的任何更新可能尚未反映在数据库中。此外，在事务内创建的任何模型或数据库记录可能在数据库中尚不存在。如果你的事件依赖这些模型，则在处理广播该事件的任务时可能会发生意外错误。

如果队列连接的 `after_commit` 配置选项设置为 `false`，你仍然可以通过在事件类上实现 `ShouldDispatchAfterCommit` 接口，来表明某个特定广播事件应在所有打开的数据库事务提交后再分发：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast, ShouldDispatchAfterCommit
{
    use SerializesModels;
}
```

> [!NOTE]
> 要详细了解如何解决这些问题，请查看关于[队列任务与数据库事务](/docs/{{version}}/queues#jobs-and-database-transactions)的文档。

<a name="authorizing-channels"></a>
## 频道授权

私有频道要求你授权当前已认证的用户确实可以监听该频道。这通过向你的 Laravel 应用程序发送带有频道名称的 HTTP 请求来实现，让应用程序决定该用户是否可以监听该频道。使用 [Laravel Echo](#client-side-installation) 时，授权订阅私有频道的 HTTP 请求会自动发出。

安装广播时，Laravel 会尝试自动注册 `/broadcasting/auth` 路由以处理授权请求。如果 Laravel 未能自动注册这些路由，你可以在应用程序的 `/bootstrap/app.php` 文件中手动注册它们：

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    channels: __DIR__.'/../routes/channels.php',
    health: '/up',
)
```

<a name="defining-authorization-callbacks"></a>
### 定义授权回调

接下来，我们需要定义用于实际判断当前已认证的用户是否可以监听给定频道的逻辑。这在由 `install:broadcasting` Artisan 命令创建的 `routes/channels.php` 文件中完成。在该文件中，你可以使用 `Broadcast::channel` 方法注册频道授权回调：

```php
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

`channel` 方法接受两个参数：频道名称以及一个返回 `true` 或 `false` 的回调，用于指示用户是否有权监听该频道。

所有授权回调都以当前已认证的用户作为第一个参数，并以任何额外的通配符参数作为后续参数。在此示例中，我们使用 `{orderId}` 占位符来表示频道名称中的“ID”部分是通配符。

你可以使用 `channel:list` Artisan 命令查看应用程序的广播授权回调列表：

```shell
php artisan channel:list
```

<a name="authorization-callback-model-binding"></a>
#### 授权回调模型绑定

与 HTTP 路由一样，频道路由也可以利用隐式和显式的[路由模型绑定](/docs/{{version}}/routing#route-model-binding)。例如，你可以请求一个实际的 `Order` 模型实例，而不是接收字符串或数字形式的订单 ID：

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{order}', function (User $user, Order $order) {
    return $user->id === $order->user_id;
});
```

> [!WARNING]
> 与 HTTP 路由模型绑定不同，频道模型绑定不支持自动的[隐式模型绑定作用域](/docs/{{version}}/routing#implicit-model-binding-scoping)。不过，这很少成为问题，因为大多数频道都可以基于单个模型的唯一主键来确定作用域。

<a name="authorization-callback-authentication"></a>
#### 授权回调认证

私有和存在广播频道通过应用程序的默认认证守卫对当前用户进行认证。如果用户未认证，频道授权会自动被拒绝，授权回调也绝不会执行。不过，如有必要，你可以指定多个应认证传入请求的自定义守卫：

```php
Broadcast::channel('channel', function () {
    // ...
}, ['guards' => ['web', 'admin']]);
```

<a name="defining-channel-classes"></a>
### 定义频道类

如果你的应用程序使用了许多不同的频道，`routes/channels.php` 文件可能会变得臃肿。因此，你可以改用频道类，而不是使用闭包来授权频道。要生成频道类，请使用 `make:channel` Artisan 命令。该命令会在 `App/Broadcasting` 目录中放置一个新的频道类。

```shell
php artisan make:channel OrderChannel
```

接下来，在 `routes/channels.php` 文件中注册你的频道：

```php
use App\Broadcasting\OrderChannel;

Broadcast::channel('orders.{order}', OrderChannel::class);
```

最后，你可以将频道的授权逻辑放在该频道类的 `join` 方法中。这个 `join` 方法将容纳你通常放在频道授权闭包中的相同逻辑。你还可以利用频道模型绑定：

```php
<?php

namespace App\Broadcasting;

use App\Models\Order;
use App\Models\User;

class OrderChannel
{
    /**
     * Create a new channel instance.
     */
    public function __construct() {}

    /**
     * Authenticate the user's access to the channel.
     */
    public function join(User $user, Order $order): array|bool
    {
        return $user->id === $order->user_id;
    }
}
```

> [!NOTE]
> 与 Laravel 中的许多其他类一样，频道类会由[服务容器](/docs/{{version}}/container)自动解析。因此，你可以在频道类的构造函数中类型提示其所需的任何依赖。

<a name="broadcasting-events"></a>
## 广播事件

一旦你定义了一个事件并用 `ShouldBroadcast` 接口标记它，只需使用事件的 dispatch 方法触发该事件即可。事件分发器会注意到该事件标记了 `ShouldBroadcast` 接口，并将该事件加入队列以进行广播：

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="only-to-others"></a>
### 仅广播给其他人

在构建使用事件广播的应用程序时，你有时可能需要向给定频道的所有订阅者广播事件，但当前用户除外。你可以使用 `broadcast` 辅助函数和 `toOthers` 方法来实现：

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->toOthers();
```

为了更好地理解你何时可能想使用 `toOthers` 方法，让我们设想一个任务列表应用程序，用户可以通过输入任务名称来创建新任务。为了创建任务，你的应用程序可能会向 `/task` URL 发出请求，该 URL 会广播任务的创建并返回新任务的 JSON 表示。当你的 JavaScript 应用程序收到来自该端点的响应时，它可能会像下面这样直接将新任务插入任务列表：

```js
axios.post('/task', task)
    .then((response) => {
        this.tasks.push(response.data);
    });
```

然而，请记住我们也广播了任务的创建。如果你的 JavaScript 应用程序也在监听该事件以便将任务添加到任务列表，你的列表中就会出现重复的任务：一个来自端点，一个来自广播。你可以通过使用 `toOthers` 方法指示广播器不要将事件广播给当前用户来解决此问题。

> [!WARNING]
> 你的事件必须使用 `Illuminate\Broadcasting\InteractsWithSockets` trait 才能调用 `toOthers` 方法。

<a name="only-to-others-configuration"></a>
#### 配置

当你初始化 Laravel Echo 实例时，会为连接分配一个 socket ID。如果你使用全局 [Axios](https://github.com/axios/axios) 实例从 JavaScript 应用程序发出 HTTP 请求，socket ID 会自动作为 `X-Socket-ID` 标头附加到每个发出的请求上。然后，当你调用 `toOthers` 方法时，Laravel 会从标头中提取 socket ID，并指示广播器不要向具有该 socket ID 的任何连接广播。

如果你没有使用全局 Axios 实例，则需要手动配置你的 JavaScript 应用程序，使其在所有发出的请求中都发送 `X-Socket-ID` 标头。你可以使用 `Echo.socketId` 方法获取 socket ID：

```js
var socketId = Echo.socketId();
```

<a name="customizing-the-connection"></a>
### 自定义连接

如果你的应用程序与多个广播连接交互，并且你想使用默认广播器之外的广播器来广播事件，可以使用 `via` 方法指定将事件推送到哪个连接：

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->via('pusher');
```

或者，你可以在事件的构造函数中调用 `broadcastVia` 方法来指定事件的广播连接。不过，在这样做之前，你应确保事件类使用了 `InteractsWithBroadcasting` trait：

```php
<?php

namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithBroadcasting;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    use InteractsWithBroadcasting;

    /**
     * Create a new event instance.
     */
    public function __construct()
    {
        $this->broadcastVia('pusher');
    }
}
```

<a name="anonymous-events"></a>
### 匿名事件

有时，你可能希望向应用程序的前端广播一个简单的事件，而不创建专门的事件类。为满足这一需求，`Broadcast` 门面允许你广播“匿名事件”：

```php
Broadcast::on('orders.'.$order->id)->send();
```

上面的示例将广播以下事件：

```json
{
    "event": "AnonymousEvent",
    "data": "[]",
    "channel": "orders.1"
}
```

使用 `as` 和 `with` 方法，你可以自定义事件的名称和数据：

```php
Broadcast::on('orders.'.$order->id)
    ->as('OrderPlaced')
    ->with($order)
    ->send();
```

上面的示例将广播如下所示的事件：

```json
{
    "event": "OrderPlaced",
    "data": "{ id: 1, total: 100 }",
    "channel": "orders.1"
}
```

如果你希望在私有频道或存在频道上广播匿名事件，可以使用 `private` 和 `presence` 方法：

```php
Broadcast::private('orders.'.$order->id)->send();
Broadcast::presence('channels.'.$channel->id)->send();
```

使用 `send` 方法广播匿名事件会将事件分发到应用程序的[队列](/docs/{{version}}/queues)进行处理。不过，如果你希望立即广播该事件，可以使用 `sendNow` 方法：

```php
Broadcast::on('orders.'.$order->id)->sendNow();
```

要将事件广播给除当前已认证用户之外的所有频道订阅者，可以调用 `toOthers` 方法：

```php
Broadcast::on('orders.'.$order->id)
    ->toOthers()
    ->send();
```

<a name="rescuing-broadcasts"></a>
### 挽救广播

当应用程序的队列服务器不可用或 Laravel 在广播事件时遇到错误，会抛出异常，这通常会导致最终用户看到应用程序错误。由于事件广播通常是对应用程序核心功能的补充，你可以通过在事件上实现 `ShouldRescue` 接口来防止这些异常干扰用户体验。

实现了 `ShouldRescue` 接口的事件在尝试广播时会自动使用 Laravel 的 [rescue 辅助函数](/docs/{{version}}/helpers#method-rescue)。该辅助函数会捕获任何异常，将其报告给应用程序的异常处理器以便记录，并允许应用程序继续正常执行而不中断用户的工作流程：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Broadcasting\ShouldRescue;

class ServerCreated implements ShouldBroadcast, ShouldRescue
{
    // ...
}
```

<a name="receiving-broadcasts"></a>
## 接收广播

<a name="listening-for-events"></a>
### 监听事件

在你[安装并实例化 Laravel Echo](#client-side-installation)之后，就可以开始监听从 Laravel 应用程序广播的事件了。首先，使用 `channel` 方法获取频道实例，然后调用 `listen` 方法监听指定的事件：

```js
Echo.channel(`orders.${this.order.id}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order.name);
    });
```

如果你希望在私有频道上监听事件，请改用 `private` 方法。你可以继续链式调用 `listen` 方法，以便在单个频道上监听多个事件：

```js
Echo.private(`orders.${this.order.id}`)
    .listen(/* ... */)
    .listen(/* ... */)
    .listen(/* ... */);
```

<a name="stop-listening-for-events"></a>
#### 停止监听事件

如果你希望在不[离开频道](#leaving-a-channel)的情况下停止监听某个给定事件，可以使用 `stopListening` 方法：

```js
Echo.private(`orders.${this.order.id}`)
    .stopListening('OrderShipmentStatusUpdated');
```

<a name="leaving-a-channel"></a>
### 离开频道

要离开频道，你可以在 Echo 实例上调用 `leaveChannel` 方法：

```js
Echo.leaveChannel(`orders.${this.order.id}`);
```

如果你希望离开频道以及其关联的私有和存在频道，可以调用 `leave` 方法：

```js
Echo.leave(`orders.${this.order.id}`);
```
<a name="namespaces"></a>
### 命名空间

你可能已经注意到，在上面的示例中我们没有为事件类指定完整的 `App\Events` 命名空间。这是因为 Echo 会自动假设事件位于 `App\Events` 命名空间中。不过，你可以在实例化 Echo 时通过传递 `namespace` 配置选项来配置根命名空间：

```js
window.Echo = new Echo({
    broadcaster: 'pusher',
    // ...
    namespace: 'App.Other.Namespace'
});
```

或者，在使用 Echo 订阅事件类时，可以在事件类名称前加上 `.`。这将允许你始终指定完全限定的类名：

```js
Echo.channel('orders')
    .listen('.Namespace\\Event\\Class', (e) => {
        // ...
    });
```

<a name="using-react-or-vue"></a>
### 使用 React、Vue 或 Svelte

Laravel Echo 包含 React、Vue 和 Svelte hook，让监听事件变得轻松无痛。要开始使用，请调用 `useEcho` hook，它用于监听私有事件。`useEcho` hook 会在消费组件卸载时自动离开频道：

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

你可以通过向 `useEcho` 提供事件数组来监听多个事件：

```js
useEcho(
    `orders.${orderId}`,
    ["OrderShipmentStatusUpdated", "OrderShipped"],
    (e) => {
        console.log(e.order);
    },
);
```

你还可以指定广播事件载荷数据的形状，从而提供更好的类型安全性和编辑便利性：

```ts
type OrderData = {
    order: {
        id: number;
        user: {
            id: number;
            name: string;
        };
        created_at: string;
    };
};

useEcho<OrderData>(`orders.${orderId}`, "OrderShipmentStatusUpdated", (e) => {
    console.log(e.order.id);
    console.log(e.order.user.id);
});
```

`useEcho` hook 会在消费组件卸载时自动离开频道；不过，你可以在需要时利用返回的函数以编程方式手动停止/开始监听频道：

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

<a name="react-vue-connecting-to-public-channels"></a>
#### 连接到公共频道

要连接到公共频道，可以使用 `useEchoPublic` hook：

```js tab=React
import { useEchoPublic } from "@laravel/echo-react";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPublic } from "@laravel/echo-vue";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPublic } from "@laravel/echo-svelte";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connecting-to-presence-channels"></a>
#### 连接到存在频道

要连接到存在频道，可以使用 `useEchoPresence` hook：

```js tab=React
import { useEchoPresence } from "@laravel/echo-react";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPresence } from "@laravel/echo-vue";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPresence } from "@laravel/echo-svelte";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connection-status"></a>
#### 连接状态

你可以使用 `useConnectionStatus` hook 获取当前的 WebSocket 连接状态，它提供响应式状态，在连接状态发生变化时会自动更新：

```js tab=React
import { useConnectionStatus } from "@laravel/echo-react";

function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useConnectionStatus } from "@laravel/echo-vue";

const status = useConnectionStatus();
</script>

<template>
    <div>Connection: {{ status }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useConnectionStatus } from "@laravel/echo-svelte";

const status = useConnectionStatus();
</script>

<div>Connection: {status()}</div>
```

可能的状态值有：

<div class="content-list" markdown="1">

- `connected` - 已成功连接到 WebSocket 服务器。
- `connecting` - 正在进行初始连接尝试。
- `reconnecting` - 断开连接后正在尝试重新连接。
- `disconnected` - 未连接且未尝试重新连接。
- `failed` - 连接失败且不会重试。

</div>

<a name="react-vue-socket-id"></a>
#### Socket ID

你可以使用 `useSocketId` hook 获取当前的 WebSocket socket ID，它提供一个响应式值，当连接以新的 socket ID 重新连接时会自动更新：

```js tab=React
import { useSocketId } from "@laravel/echo-react";

function SocketIndicator() {
    const socketId = useSocketId();

    return <div>Socket ID: {socketId}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useSocketId } from "@laravel/echo-vue";

const socketId = useSocketId();
</script>

<template>
    <div>Socket ID: {{ socketId }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useSocketId } from "@laravel/echo-svelte";

const socketId = useSocketId();
</script>

<div>Socket ID: {socketId()}</div>
```

<a name="presence-channels"></a>
## 存在频道

存在频道建立在私有频道的安全性之上，同时提供了知晓谁订阅了该频道的附加功能。这使得构建强大的协作式应用程序功能变得容易，例如在另一个用户正在查看同一页面时通知用户，或列出聊天室的成员。

<a name="authorizing-presence-channels"></a>
### 授权存在频道

所有存在频道同时也是私有频道；因此，用户必须[获得授权才能访问它们](#authorizing-channels)。然而，在为存在频道定义授权回调时，如果用户被授权加入频道，你不应返回 `true`。相反，你应返回一个包含该用户数据的数组。

授权回调返回的数据将可供 JavaScript 应用程序中的存在频道事件监听器使用。如果用户未被授权加入存在频道，你应返回 `false` 或 `null`：

```php
use App\Models\User;

Broadcast::channel('chat.{roomId}', function (User $user, int $roomId) {
    if ($user->canJoinRoom($roomId)) {
        return ['id' => $user->id, 'name' => $user->name];
    }
});
```

<a name="joining-presence-channels"></a>
### 加入存在频道

要加入存在频道，可以使用 Echo 的 `join` 方法。`join` 方法会返回一个 `PresenceChannel` 实现，它除了暴露 `listen` 方法外，还允许你订阅 `here`、`joining` 和 `leaving` 事件。

```js
Echo.join(`chat.${roomId}`)
    .here((users) => {
        // ...
    })
    .joining((user) => {
        console.log(user.name);
    })
    .leaving((user) => {
        console.log(user.name);
    })
    .error((error) => {
        console.error(error);
    });
```

`here` 回调会在成功加入频道后立即执行，并将接收一个包含当前订阅该频道的所有其他用户信息的数组。`joining` 方法会在新用户加入频道时执行，而 `leaving` 方法会在用户离开频道时执行。`error` 方法会在认证端点返回 200 以外的 HTTP 状态码，或解析返回的 JSON 出现问题时执行。

<a name="broadcasting-to-presence-channels"></a>
### 向存在频道广播

存在频道可以像公共或私有频道一样接收事件。以聊天室为例，我们可能希望将 `NewMessage` 事件广播到房间的存在频道。为此，我们将从事件的 `broadcastOn` 方法返回一个 `PresenceChannel` 实例：

```php
/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PresenceChannel('chat.'.$this->message->room_id),
    ];
}
```

与其他事件一样，你可以使用 `broadcast` 辅助函数和 `toOthers` 方法将当前用户排除在接收广播之外：

```php
broadcast(new NewMessage($message));

broadcast(new NewMessage($message))->toOthers();
```

与其他类型的事件一样，你可以使用 Echo 的 `listen` 方法监听发送到存在频道的事件：

```js
Echo.join(`chat.${roomId}`)
    .here(/* ... */)
    .joining(/* ... */)
    .leaving(/* ... */)
    .listen('NewMessage', (e) => {
        // ...
    });
```

<a name="encrypted-private-channels"></a>
## 加密私有频道

私有频道确保只有已授权的用户才能监听频道。然而，事件数据本身仍以明文形式通过你的广播服务传输。使用 Pusher Channels 或 Mercure 时，你可以使用端到端加密的私有频道，以便只有你的应用程序及其已授权的客户端能够读取事件数据。

要开始使用，请为 [Pusher Channels](#pusher-manual-installation) 或 [Mercure](#mercure-manual-installation) 配置加密密钥。然后，从事件的 `broadcastOn` 方法返回一个 `EncryptedPrivateChannel` 实例：

```php
use Illuminate\Broadcasting\EncryptedPrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new EncryptedPrivateChannel('orders.'.$this->order->id),
    ];
}
```

加密私有频道的授权方式与私有频道完全相同，因此应用程序 `routes/channels.php` 文件中的 `orders.{orderId}` 授权回调也会授权加密的 `orders.1` 频道。

在 JavaScript 应用程序中，你可以使用 Echo 的 `encryptedPrivate` 方法订阅该频道：

```js
Echo.encryptedPrivate(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order);
    });
```

使用 Pusher Channels 时，默认的 `pusher-js` 构建不包含解密消息所需的代码。相反，在[配置 Echo](#pusher-client-manual-installation) 时，你应导入 `with-encryption` 构建：

```js
import Pusher from 'pusher-js/with-encryption';
window.Pusher = Pusher;
```

<a name="model-broadcasting"></a>
## 模型广播

> [!NOTE]
> 在阅读以下关于模型广播的文档之前，我们建议你熟悉 Laravel 模型广播服务的一般概念，以及如何手动创建和监听广播事件。

当应用程序的 [Eloquent 模型](/docs/{{version}}/eloquent)被创建、更新或删除时广播事件是很常见的。当然，这可以通过手动[为 Eloquent 模型状态变化定义自定义事件](/docs/{{version}}/eloquent#events)并用 `ShouldBroadcast` 接口标记这些事件来轻松实现。

然而，如果你在应用程序中不将这些事件用于任何其他目的，仅为广播而创建事件类可能会显得繁琐。为解决此问题，Laravel 允许你指示某个 Eloquent 模型自动广播其状态变化。

要开始使用，你的 Eloquent 模型应使用 `Illuminate\Database\Eloquent\BroadcastsEvents` trait。此外，模型还应定义一个 `broadcastOn` 方法，该方法将返回模型事件应广播到的频道数组：

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Database\Eloquent\BroadcastsEvents;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    use BroadcastsEvents, HasFactory;

    /**
     * Get the user that the post belongs to.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    /**
     * Get the channels that model events should broadcast on.
     *
     * @return array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>
     */
    public function broadcastOn(string $event): array
    {
        return [$this, $this->user];
    }
}
```

一旦你的模型包含此 trait 并定义了其广播频道，它就会在模型实例被创建、更新、删除、移入回收站或恢复时开始自动广播事件。

此外，你可能已经注意到，`broadcastOn` 方法接收一个字符串 `$event` 参数。该参数包含模型上发生的事件类型，其值为 `created`、`updated`、`deleted`、`trashed` 或 `restored`。通过检查该变量的值，你可以确定模型针对特定事件应广播到哪些频道（如果有）：

```php
/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<string, array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>>
 */
public function broadcastOn(string $event): array
{
    return match ($event) {
        'deleted' => [],
        default => [$this, $this->user],
    };
}
```

<a name="customizing-model-broadcasting-event-creation"></a>
#### 自定义模型广播事件创建

有时，你可能希望自定义 Laravel 如何创建底层的模型广播事件。你可以通过在 Eloquent 模型上定义 `newBroadcastableEvent` 方法来实现。该方法应返回一个 `Illuminate\Database\Eloquent\BroadcastableModelEventOccurred` 实例：

```php
use Illuminate\Database\Eloquent\BroadcastableModelEventOccurred;

/**
 * Create a new broadcastable model event for the model.
 */
protected function newBroadcastableEvent(string $event): BroadcastableModelEventOccurred
{
    return (new BroadcastableModelEventOccurred(
        $this, $event
    ))->dontBroadcastToCurrentUser();
}
```

<a name="model-broadcasting-conventions"></a>
### 模型广播约定

<a name="model-broadcasting-channel-conventions"></a>
#### 频道约定

你可能已经注意到，上面模型示例中的 `broadcastOn` 方法并未返回 `Channel` 实例，而是直接返回了 Eloquent 模型。如果你的模型的 `broadcastOn` 方法返回了一个 Eloquent 模型实例（或该方法返回的数组中包含它），Laravel 会自动使用模型的类名和主键标识符作为频道名称，为该模型实例化一个私有频道实例。

因此，`id` 为 `1` 的 `App\Models\User` 模型会被转换为名为 `App.Models.User.1` 的 `Illuminate\Broadcasting\PrivateChannel` 实例。当然，除了从模型的 `broadcastOn` 方法返回 Eloquent 模型实例外，你还可以返回完整的 `Channel` 实例，以便完全控制模型的频道名称：

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(string $event): array
{
    return [
        new PrivateChannel('user.'.$this->id)
    ];
}
```

如果你计划从模型的 `broadcastOn` 方法显式返回频道实例，可以将 Eloquent 模型实例传递给频道的构造函数。这样做时，Laravel 会使用上面讨论的模型频道约定将 Eloquent 模型转换为频道名称字符串：

```php
return [new Channel($this->user)];
```

如果你需要确定模型的频道名称，可以在任何模型实例上调用 `broadcastChannel` 方法。例如，对于 `id` 为 `1` 的 `App\Models\User` 模型，该方法返回字符串 `App.Models.User.1`：

```php
$user->broadcastChannel();
```

<a name="model-broadcasting-event-conventions"></a>
#### 事件约定

由于模型广播事件与应用程序 `App\Events` 目录中的“实际”事件不关联，它们会基于约定分配名称和载荷。Laravel 的约定是使用模型的类名（不包括命名空间）以及触发广播的模型事件名称来广播事件。

因此，例如，对 `App\Models\Post` 模型的更新会以 `PostUpdated` 向你的客户端应用程序广播一个事件，其载荷如下：

```json
{
    "model": {
        "id": 1,
        "title": "My first post"
        ...
    },
    ...
    "socket": "someSocketId"
}
```

删除 `App\Models\User` 模型将广播一个名为 `UserDeleted` 的事件。

如果你愿意，可以通过向模型添加 `broadcastAs` 和 `broadcastWith` 方法来定义自定义广播名称和载荷。这些方法接收正在发生的模型事件/操作的名称，允许你为每个模型操作自定义事件的名称和载荷。如果 `broadcastAs` 方法返回 `null`，Laravel 在广播事件时将使用上面讨论的模型广播事件名称约定：

```php
/**
 * The model event's broadcast name.
 */
public function broadcastAs(string $event): string|null
{
    return match ($event) {
        'created' => 'post.created',
        default => null,
    };
}

/**
 * Get the data to broadcast for the model.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(string $event): array
{
    return match ($event) {
        'created' => ['title' => $this->title],
        default => ['model' => $this],
    };
}
```

<a name="listening-for-model-broadcasts"></a>
### 监听模型广播

在向模型添加了 `BroadcastsEvents` trait 并定义了模型的 `broadcastOn` 方法后，你就可以开始在客户端应用程序中监听广播的模型事件了。在开始之前，你可能希望查阅关于[监听事件](#listening-for-events)的完整文档。

首先，使用 `private` 方法获取频道实例，然后调用 `listen` 方法监听指定的事件。通常，传递给 `private` 方法的频道名称应与 Laravel 的[模型广播约定](#model-broadcasting-conventions)相对应。

获得频道实例后，你可以使用 `listen` 方法监听特定事件。由于模型广播事件与应用程序 `App\Events` 目录中的“实际”事件不关联，[事件名称](#model-broadcasting-event-conventions)必须以 `.` 为前缀，以表明它不属于某个特定命名空间。每个模型广播事件都有一个 `model` 属性，其中包含模型的所有可广播属性：

```js
Echo.private(`App.Models.User.${this.user.id}`)
    .listen('.UserUpdated', (e) => {
        console.log(e.model);
    });
```

<a name="model-broadcasts-with-react-or-vue"></a>
#### 使用 React、Vue 或 Svelte

如果你使用的是 React、Vue 或 Svelte，可以使用 Laravel Echo 内置的 `useEchoModel` hook 来轻松监听模型广播：

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

你还可以指定模型事件载荷数据的形状，从而提供更好的类型安全性和编辑便利性：

```ts
type User = {
    id: number;
    name: string;
    email: string;
};

useEchoModel<User, "App.Models.User">("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model.id);
    console.log(e.model.name);
});
```

<a name="client-events"></a>
## 客户端事件

> [!NOTE]
> 使用 [Pusher Channels](https://pusher.com/channels) 时，你必须在[应用程序仪表板](https://dashboard.pusher.com/)的“App Settings”部分启用“Client Events”选项，才能发送客户端事件。

有时，你可能希望向其他已连接的客户端广播事件，而完全不接触你的 Laravel 应用程序。这对于“正在输入”通知之类的情况特别有用，例如你想提醒应用程序的用户，另一位用户正在某个屏幕上输入消息。

要广播客户端事件，可以使用 Echo 的 `whisper` 方法：

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .whisper('typing', {
        name: this.user.name
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

要监听客户端事件，可以使用 `listenForWhisper` 方法：

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .listenForWhisper('typing', (e) => {
        console.log(e.name);
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

<a name="notifications"></a>
## 通知

通过将事件广播与[通知](/docs/{{version}}/notifications)配对使用，你的 JavaScript 应用程序可以在新通知出现时立即接收它们，而无需刷新页面。在开始之前，请务必阅读有关使用[广播通知频道](/docs/{{version}}/notifications#broadcast-notifications)的文档。

在配置通知使用广播频道后，你可以使用 Echo 的 `notification` 方法监听广播事件。请记住，频道名称应与接收通知的实体的类名匹配：

```js tab=JavaScript
Echo.private(`App.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type);
    });
```

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

在此示例中，所有通过 `broadcast` 频道发送给 `App\Models\User` 实例的通知都将由该回调接收。应用程序的 `routes/channels.php` 文件中已经包含了 `App.Models.User.{id}` 频道的频道授权回调。

<a name="stop-listening-for-notifications"></a>
#### 停止监听通知

如果你希望在不[离开频道](#leaving-a-channel)的情况下停止监听通知，可以使用 `stopListeningForNotification` 方法：

```js
const callback = (notification) => {
    console.log(notification.type);
}

// Start listening...
Echo.private(`App.Models.User.${userId}`)
    .notification(callback);

// Stop listening (callback must be the same)...
Echo.private(`App.Models.User.${userId}`)
    .stopListeningForNotification(callback);
```
