# 通知

- [简介](#introduction)
- [生成通知](#generating-notifications)
- [发送通知](#sending-notifications)
    - [使用 Notifiable trait](#using-the-notifiable-trait)
    - [使用 Notification 门面](#using-the-notification-facade)
    - [指定投递频道](#specifying-delivery-channels)
    - [将通知加入队列](#queueing-notifications)
    - [按需通知](#on-demand-notifications)
- [邮件通知](#mail-notifications)
    - [格式化邮件消息](#formatting-mail-messages)
    - [自定义发件人](#customizing-the-sender)
    - [自定义收件人](#customizing-the-recipient)
    - [自定义主题](#customizing-the-subject)
    - [自定义邮件发送器](#customizing-the-mailer)
    - [自定义模板](#customizing-the-templates)
    - [附件](#mail-attachments)
    - [添加标签和元数据](#adding-tags-metadata)
    - [自定义 Symfony 消息](#customizing-the-symfony-message)
    - [使用 mailable](#using-mailables)
    - [预览邮件通知](#previewing-mail-notifications)
- [Markdown 邮件通知](#markdown-mail-notifications)
    - [生成消息](#generating-the-message)
    - [编写消息](#writing-the-message)
    - [自定义组件](#customizing-the-components)
- [数据库通知](#database-notifications)
    - [前提条件](#database-prerequisites)
    - [格式化数据库通知](#formatting-database-notifications)
    - [访问通知](#accessing-the-notifications)
    - [将通知标记为已读](#marking-notifications-as-read)
- [广播通知](#broadcast-notifications)
    - [前提条件](#broadcast-prerequisites)
    - [格式化广播通知](#formatting-broadcast-notifications)
    - [监听通知](#listening-for-notifications)
- [短信通知](#sms-notifications)
    - [前提条件](#sms-prerequisites)
    - [格式化短信通知](#formatting-sms-notifications)
    - [自定义“发送方”号码](#customizing-the-from-number)
    - [添加客户端引用](#adding-a-client-reference)
    - [路由短信通知](#routing-sms-notifications)
- [Slack 通知](#slack-notifications)
    - [前提条件](#slack-prerequisites)
    - [格式化 Slack 通知](#formatting-slack-notifications)
    - [Slack 交互性](#slack-interactivity)
    - [路由 Slack 通知](#routing-slack-notifications)
    - [通知外部 Slack 工作区](#notifying-external-slack-workspaces)
- [本地化通知](#localizing-notifications)
- [测试](#testing)
- [通知事件](#notification-events)
- [自定义频道](#custom-channels)

<a name="introduction"></a>
## 简介

除了支持[发送电子邮件](/docs/{{version}}/mail)之外，Laravel 还支持通过各种投递频道发送通知，包括电子邮件、短信（通过 [Vonage](https://www.vonage.com/communications-apis/)，前身为 Nexmo）和 [Slack](https://slack.com)。此外，还创建了各种[社区构建的通知频道](https://laravel-notification-channels.com/about/#suggesting-a-new-channel)，用于通过数十种不同的频道发送通知！通知也可以存储在数据库中，以便在你的 Web 界面中显示。

通常，通知应该是简短的信息性消息，用于告知用户你的应用程序中发生了某件事。例如，如果你正在编写一个计费应用程序，你可能会通过电子邮件和短信频道向用户发送“发票已支付”通知。

<a name="generating-notifications"></a>
## 生成通知

在 Laravel 中，每个通知都由一个单独的类表示，该类通常存储在 `app/Notifications` 目录中。如果你在应用程序中看不到这个目录，也不用担心——当你运行 `make:notification` Artisan 命令时，它就会为你自动创建：

```shell
php artisan make:notification InvoicePaid
```

该命令会在你的 `app/Notifications` 目录中生成一个新的通知类。每个通知类都包含一个 `via` 方法以及任意数量的消息构建方法（例如 `toMail` 或 `toDatabase`），用于将通知转换为针对该特定频道定制的消息。

<a name="sending-notifications"></a>
## 发送通知

<a name="using-the-notifiable-trait"></a>
### 使用 Notifiable trait

通知可以通过两种方式发送：使用 `Notifiable` trait 的 `notify` 方法，或使用 `Notification` [门面](/docs/{{version}}/facades)。`Notifiable` trait 默认已包含在你应用程序的 `App\Models\User` 模型中：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;
}
```

该 trait 提供的 `notify` 方法需要接收一个通知实例：

```php
use App\Notifications\InvoicePaid;

$user->notify(new InvoicePaid($invoice));
```

> [!NOTE]
> 请记住，你可以在任何模型上使用 `Notifiable` trait。你并不局限于只在 `User` 模型上包含它。

<a name="using-the-notification-facade"></a>
### 使用 Notification 门面

或者，你可以通过 `Notification` [门面](/docs/{{version}}/facades)发送通知。当你需要向多个可通知实体（例如用户集合）发送通知时，这种方式很有用。要使用门面发送通知，请将所有可通知实体和通知实例传递给 `send` 方法：

```php
use Illuminate\Support\Facades\Notification;

Notification::send($users, new InvoicePaid($invoice));
```

你还可以使用 `sendNow` 方法立即发送通知。即使通知实现了 `ShouldQueue` 接口，该方法也会立即发送通知：

```php
Notification::sendNow($developers, new DeploymentCompleted($deployment));
```

<a name="specifying-delivery-channels"></a>
### 指定投递频道

每个通知类都有一个 `via` 方法，用于确定通知将在哪些频道上投递。通知可以通过 `mail`、`database`、`broadcast`、`vonage` 和 `slack` 频道发送。

> [!NOTE]
> 如果你想使用 Telegram 或 Pusher 等其他投递频道，请查看社区驱动的 [Laravel Notification Channels 网站](http://laravel-notification-channels.com)。

`via` 方法接收一个 `$notifiable` 实例，该实例是接收通知的类的实例。你可以使用 `$notifiable` 来确定通知应该在哪些频道上投递：

```php
/**
 * Get the notification's delivery channels.
 *
 * @return array<int, string>
 */
public function via(object $notifiable): array
{
    return $notifiable->prefers_sms ? ['vonage'] : ['mail', 'database'];
}
```

<a name="queueing-notifications"></a>
### 将通知加入队列

> [!WARNING]
> 在将通知加入队列之前，你应该配置好队列并[启动 worker](/docs/{{version}}/queues#running-the-queue-worker)。

发送通知可能需要花费时间，尤其是当频道需要调用外部 API 才能投递通知时。为了加快应用程序的响应时间，你可以通过向类中添加 `ShouldQueue` 接口和 `Queueable` trait 来让通知进入队列。使用 `make:notification` 命令生成的所有通知已经导入了该接口和 trait，因此你可以立即将它们添加到通知类中：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

一旦将 `ShouldQueue` 接口添加到通知中，你就可以像平常一样发送通知。Laravel 会检测类上的 `ShouldQueue` 接口，并自动将通知的投递加入队列：

```php
$user->notify(new InvoicePaid($invoice));
```

将通知加入队列时，会为每个收件人和频道的组合创建一个队列任务。例如，如果你的通知有三个收件人和两个频道，就会向队列分发六个任务。

<a name="delaying-notifications"></a>
#### 延迟通知

如果你想延迟通知的投递，可以在实例化通知时链式调用 `delay` 方法：

```php
$delay = now()->plus(minutes: 10);

$user->notify((new InvoicePaid($invoice))->delay($delay));
```

你可以向 `delay` 方法传递一个数组，为特定频道指定延迟时间：

```php
$user->notify((new InvoicePaid($invoice))->delay([
    'mail' => now()->plus(minutes: 5),
    'sms' => now()->plus(minutes: 10),
]));
```

或者，你可以在通知类本身上定义 `withDelay` 方法。`withDelay` 方法应返回一个由频道名称和延迟值组成的数组：

```php
/**
 * Determine the notification's delivery delay.
 *
 * @return array<string, \Illuminate\Support\Carbon>
 */
public function withDelay(object $notifiable): array
{
    return [
        'mail' => now()->plus(minutes: 5),
        'sms' => now()->plus(minutes: 10),
    ];
}
```

> [!WARNING]
> Amazon SQS 队列服务的最长延迟时间为 15 分钟。

<a name="customizing-the-notification-queue-connection"></a>
#### 自定义通知队列连接

默认情况下，队列化的通知将使用应用程序的默认队列连接加入队列。如果你想为特定通知指定应使用的不同连接，可以在通知的构造函数中调用 `onConnection` 方法：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new notification instance.
     */
    public function __construct()
    {
        $this->onConnection('redis');
    }
}
```

或者，如果你想为通知支持的每个通知频道指定应使用的特定队列连接，可以在通知上定义 `viaConnections` 方法。该方法应返回一个由频道名称 / 队列连接名称对组成的数组：

```php
/**
 * Determine which connections should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaConnections(): array
{
    return [
        'mail' => 'redis',
        'database' => 'sync',
    ];
}
```

<a name="customizing-notification-channel-queues"></a>
#### 自定义通知频道队列

如果你想为通知支持的每个通知频道指定应使用的特定队列，可以在通知上定义 `viaQueues` 方法。该方法应返回一个由频道名称 / 队列名称对组成的数组：

```php
/**
 * Determine which queues should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaQueues(): array
{
    return [
        'mail' => 'mail-queue',
        'slack' => 'slack-queue',
    ];
}
```

<a name="customizing-queued-notification-job-properties"></a>
#### 自定义队列化通知任务属性

你可以通过在通知类上定义队列属性来自定义底层队列任务的行为。这些属性将由发送通知的队列任务继承：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;
use Illuminate\Queue\Attributes\FailOnTimeout;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Timeout;
use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
#[Timeout(120)]
#[MaxExceptions(3)]
#[FailOnTimeout]
class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

如果你想通过[加密](/docs/{{version}}/encryption)来确保队列化通知数据的隐私和完整性，请将 `ShouldBeEncrypted` 接口添加到通知类中：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue, ShouldBeEncrypted
{
    use Queueable;

    // ...
}
```

除了直接在通知类上定义这些属性之外，你还可以定义 `RetryFor` 属性，或定义 `backoff` 和 `retryUntil` 方法，为队列化通知任务指定退避策略和重试超时时间：

```php
use DateTime;

/**
 * Calculate the number of seconds to wait before retrying the notification.
 */
public function backoff(): int
{
    return 3;
}

/**
 * Determine the time at which the notification should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 5);
}
```

> [!NOTE]
> 有关这些任务属性和方法的更多信息，请查阅[队列任务](/docs/{{version}}/queues#max-job-attempts-and-timeout)的文档。

<a name="queued-notification-middleware"></a>
#### 队列化通知中间件

队列化的通知可以[像队列任务一样](/docs/{{version}}/queues#job-middleware)定义中间件。首先，请在通知类上定义一个 `middleware` 方法。`middleware` 方法将接收 `$notifiable` 和 `$channel` 变量，让你可以根据通知的接收目标自定义返回的中间件：

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Get the middleware the notification job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(object $notifiable, string $channel)
{
    return match ($channel) {
        'mail' => [new RateLimited('postmark')],
        'slack' => [new RateLimited('slack')],
        default => [],
    };
}
```

<a name="queued-notifications-and-database-transactions"></a>
#### 队列化通知与数据库事务

当队列化通知在数据库事务中分发时，队列可能会在数据库事务提交之前处理它们。此时，你在数据库事务期间对模型或数据库记录所做的任何更新可能尚未反映到数据库中。此外，在事务中创建的任何模型或数据库记录可能还不存在于数据库中。如果你的通知依赖于这些模型，那么在处理发送队列化通知的任务时可能会发生意外错误。

如果你的队列连接的 `after_commit` 配置选项设置为 `false`，你仍然可以在发送通知时调用 `afterCommit` 方法，以表明某个特定的队列化通知应在所有打开的数据库事务提交之后再分发：

```php
use App\Notifications\InvoicePaid;

$user->notify((new InvoicePaid($invoice))->afterCommit());
```

或者，你可以在通知的构造函数中调用 `afterCommit` 方法：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new notification instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> 要了解有关处理这些问题的更多信息，请查阅关于[队列任务与数据库事务](/docs/{{version}}/queues#jobs-and-database-transactions)的文档。

<a name="determining-if-the-queued-notification-should-be-sent"></a>
#### 判断是否应发送队列化通知

队列化通知被分发到队列进行后台处理后，通常会被队列 worker 接收并发送给预期的收件人。

但是，如果你想在队列 worker 处理队列化通知之后再最终决定是否发送该通知，可以在通知类上定义一个 `shouldSend` 方法。如果该方法返回 `false`，则不会发送通知：

```php
/**
 * Determine if the notification should be sent.
 */
public function shouldSend(object $notifiable, string $channel): bool
{
    return $this->invoice->isPaid();
}
```

<a name="after-sending-notifications"></a>
#### 通知发送后

如果你想在通知发送后执行代码，可以在通知类上定义一个 `afterSending` 方法。该方法将接收可通知实体、频道名称以及来自该频道的响应：

```php
/**
 * Handle the notification after it has been sent.
 */
public function afterSending(object $notifiable, string $channel, mixed $response): void
{
    // ...
}
```

<a name="on-demand-notifications"></a>
### 按需通知

有时你可能需要向尚未作为应用程序“用户”存储的收件人发送通知。使用 `Notification` 门面的 `route` 方法，你可以在发送通知之前指定临时的通知路由信息：

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Support\Facades\Notification;

Notification::route('mail', 'taylor@example.com')
    ->route('vonage', '5555555555')
    ->route('slack', '#slack-channel')
    ->route('broadcast', [new Channel('channel-name')])
    ->notify(new InvoicePaid($invoice));
```

如果你在向 `mail` 路由发送按需通知时想提供收件人的姓名，可以提供一个数组，其中以电子邮件地址作为键，姓名作为数组中第一个元素的值：

```php
Notification::route('mail', [
    'barrett@example.com' => 'Barrett Blair',
])->notify(new InvoicePaid($invoice));
```

使用 `routes` 方法，你可以一次性为多个通知频道提供临时的路由信息：

```php
Notification::routes([
    'mail' => ['barrett@example.com' => 'Barrett Blair'],
    'vonage' => '5555555555',
])->notify(new InvoicePaid($invoice));
```

<a name="mail-notifications"></a>
## 邮件通知

<a name="formatting-mail-messages"></a>
### 格式化邮件消息

如果通知支持以电子邮件形式发送，你应该在通知类上定义一个 `toMail` 方法。该方法将接收一个 `$notifiable` 实体，并应返回一个 `Illuminate\Notifications\Messages\MailMessage` 实例。

`MailMessage` 类包含一些简单的方法，可帮助你构建事务性电子邮件消息。邮件消息可以包含多行文本以及一个“行动号召”。让我们看一个 `toMail` 方法的示例：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->greeting('Hello!')
        ->line('One of your invoices has been paid!')
        ->lineIf($this->amount > 0, "Amount paid: {$this->amount}")
        ->action('View Invoice', $url)
        ->line('Thank you for using our application!');
}
```

> [!NOTE]
> 请注意，我们在 `toMail` 方法中使用了 `$this->invoice->id`。你可以将通知生成消息所需的任何数据传入通知的构造函数。

在这个示例中，我们注册了一个问候语、一行文本、一个行动号召，然后又是另一行文本。`MailMessage` 对象提供的这些方法让格式化小型事务性邮件变得简单快捷。随后，`mail` 频道会将这些消息组件转换为精美、响应式的 HTML 电子邮件模板，并同时生成对应的纯文本版本。以下是 mail 频道生成的电子邮件示例：

<img src="https://laravel.com/img/docs/notification-example-2.png">

> [!NOTE]
> 发送邮件通知时，请务必在 `config/app.php` 配置文件中设置 `name` 配置选项。该值将用于邮件通知消息的页眉和页脚。

<a name="error-messages"></a>
#### 错误消息

有些通知用于告知用户错误，例如发票支付失败。你可以在构建消息时调用 `error` 方法，以表明邮件消息与错误有关。在邮件消息上使用 `error` 方法时，行动号召按钮将显示为红色而不是黑色：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->error()
        ->subject('Invoice Payment Failed')
        ->line('...');
}
```

<a name="other-mail-notification-formatting-options"></a>
#### 其他邮件通知格式化选项

若不希望在通知类中定义文本“行”，你可以使用 `view` 方法指定用于渲染通知电子邮件的自定义模板：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        'mail.invoice.paid', ['invoice' => $this->invoice]
    );
}
```

你可以将视图名称作为数组第二个元素传递给 `view` 方法，从而为邮件消息指定纯文本视图：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        ['mail.invoice.paid', 'mail.invoice.paid-text'],
        ['invoice' => $this->invoice]
    );
}
```

或者，如果你的消息只有纯文本视图，你可以使用 `text` 方法：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->text(
        'mail.invoice.paid-text', ['invoice' => $this->invoice]
    );
}
```

<a name="customizing-the-sender"></a>
### 自定义发件人

默认情况下，电子邮件的发件人 / 发件地址定义在 `config/mail.php` 配置文件中。不过，你可以使用 `from` 方法为特定通知指定发件地址：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->from('barrett@example.com', 'Barrett Blair')
        ->line('...');
}
```

<a name="customizing-the-recipient"></a>
### 自定义收件人

通过 `mail` 频道发送通知时，通知系统会自动在可通知实体上查找 `email` 属性。你可以在可通知实体上定义 `routeNotificationForMail` 方法，自定义用于投递通知的电子邮件地址：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the mail channel.
     *
     * @return  array<string, string>|string
     */
    public function routeNotificationForMail(Notification $notification): array|string
    {
        // Return email address only...
        return $this->email_address;

        // Return email address and name...
        return [$this->email_address => $this->name];
    }
}
```

<a name="customizing-the-subject"></a>
### 自定义主题

默认情况下，电子邮件的主题是通知的类名，并格式化为“标题大小写”（Title Case）。因此，如果你的通知类名为 `InvoicePaid`，电子邮件的主题将是 `Invoice Paid`。如果你想为消息指定不同的主题，可以在构建消息时调用 `subject` 方法：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->subject('Notification Subject')
        ->line('...');
}
```

<a name="customizing-the-mailer"></a>
### 自定义邮件发送器

默认情况下，电子邮件通知将使用 `config/mail.php` 配置文件中定义的默认邮件发送器发送。不过，你可以在构建消息时调用 `mailer` 方法，在运行时指定不同的邮件发送器：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->mailer('postmark')
        ->line('...');
}
```

<a name="customizing-the-templates"></a>
### 自定义模板

你可以通过发布通知包的资源来修改邮件通知所使用的 HTML 和纯文本模板。运行此命令后，邮件通知模板将位于 `resources/views/vendor/notifications` 目录中：

```shell
php artisan vendor:publish --tag=laravel-notifications
```

<a name="mail-attachments"></a>
### 附件

要为电子邮件通知添加附件，请在构建消息时使用 `attach` 方法。`attach` 方法接受文件的绝对路径作为其第一个参数：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file');
}
```

> [!NOTE]
> 通知邮件消息提供的 `attach` 方法也接受[可附加对象](/docs/{{version}}/mail#attachable-objects)。请查阅完整的[可附加对象文档](/docs/{{version}}/mail#attachable-objects)以了解更多信息。

在为消息附加文件时，你还可以通过向 `attach` 方法传递一个 `array` 作为第二个参数，来指定显示名称和/或 MIME 类型：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file', [
            'as' => 'name.pdf',
            'mime' => 'application/pdf',
        ]);
}
```

如有必要，可以使用 `attachMany` 方法向消息附加多个文件：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachMany([
            '/path/to/forge.svg',
            '/path/to/vapor.svg' => [
                'as' => 'Logo.svg',
                'mime' => 'image/svg+xml',
            ],
        ]);
}
```

你可以使用 `attachFromStorageDisk` 方法附加存在于特定[文件系统磁盘](/docs/{{version}}/filesystem)上的文件。该方法接受磁盘名称以及该磁盘上文件的路径：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email)
        ->attachFromStorageDisk('s3', '/path/to/file', 'invoice.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="raw-data-attachments"></a>
#### 原始数据附件

`attachData` 方法可用于将原始字节字符串附加为附件。调用 `attachData` 方法时，你应提供要分配给附件的文件名：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachData($this->pdf, 'name.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="adding-tags-metadata"></a>
### 添加标签和元数据

一些第三方电子邮件提供商（如 Mailgun 和 Postmark）支持消息“标签”和“元数据”，可用于对应用程序发送的电子邮件进行分组和跟踪。你可以通过 `tag` 和 `metadata` 方法向电子邮件消息添加标签和元数据：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Comment Upvoted!')
        ->tag('upvote')
        ->metadata('comment_id', $this->comment->id);
}
```

如果你的应用程序使用 Mailgun 驱动，可以查阅 Mailgun 的文档，了解有关[标签](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags)和[元数据](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages)的更多信息。同样，你也可以查阅 Postmark 文档，了解其对于[标签](https://postmarkapp.com/blog/tags-support-for-smtp)和[元数据](https://postmarkapp.com/support/article/1125-custom-metadata-faq)支持情况的更多信息。

如果你的应用程序使用 Amazon SES 发送电子邮件，则应使用 `metadata` 方法将 [SES “标签”](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html)附加到消息中。

<a name="customizing-the-symfony-message"></a>
### 自定义 Symfony 消息

`MailMessage` 类的 `withSymfonyMessage` 方法允许你注册一个闭包，该闭包将在发送消息之前以 Symfony Message 实例作为参数被调用。这为你提供了在消息投递之前对其进行深度自定义的机会：

```php
use Symfony\Component\Mime\Email;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->withSymfonyMessage(function (Email $message) {
            $message->getHeaders()->addTextHeader(
                'Custom-Header', 'Header Value'
            );
        });
}
```

<a name="using-mailables"></a>
### 使用 mailable

如有需要，你可以从通知的 `toMail` 方法返回一个完整的 [mailable 对象](/docs/{{version}}/mail)。当返回 `Mailable` 而不是 `MailMessage` 时，你需要使用该 mailable 对象的 `to` 方法指定消息收件人：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email);
}
```

<a name="mailables-and-on-demand-notifications"></a>
#### mailable 与按需通知

如果你正在发送[按需通知](#on-demand-notifications)，则传递给 `toMail` 方法的 `$notifiable` 实例将是 `Illuminate\Notifications\AnonymousNotifiable` 的实例，它提供了一个 `routeNotificationFor` 方法，可用于获取按需通知应发送到的电子邮件地址：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    $address = $notifiable instanceof AnonymousNotifiable
        ? $notifiable->routeNotificationFor('mail')
        : $notifiable->email;

    return (new InvoicePaidMailable($this->invoice))
        ->to($address);
}
```

<a name="previewing-mail-notifications"></a>
### 预览邮件通知

在设计邮件通知模板时，像预览普通 Blade 模板一样在浏览器中快速预览渲染后的邮件消息会非常方便。因此，Laravel 允许你直接从路由闭包或控制器返回由邮件通知生成的任何邮件消息。当返回 `MailMessage` 时，它会在浏览器中渲染并显示，让你无需将其发送到实际的电子邮件地址即可快速预览其设计：

```php
use App\Models\Invoice;
use App\Notifications\InvoicePaid;

Route::get('/notification', function () {
    $invoice = Invoice::find(1);

    return (new InvoicePaid($invoice))
        ->toMail($invoice->user);
});
```

<a name="markdown-mail-notifications"></a>
## Markdown 邮件通知

Markdown 邮件通知让你能够利用邮件通知的预构建模板，同时为你提供更大的自由度来编写更长、更个性化的消息。由于消息使用 Markdown 编写，Laravel 能够为这些消息渲染精美、响应式的 HTML 模板，同时还会自动生成对应的纯文本版本。

<a name="generating-the-message"></a>
### 生成消息

要生成带有相应 Markdown 模板的通知，你可以使用 `make:notification` Artisan 命令的 `--markdown` 选项：

```shell
php artisan make:notification InvoicePaid --markdown=mail.invoice.paid
```

与所有其他邮件通知一样，使用 Markdown 模板的通知应该在其通知类上定义一个 `toMail` 方法。不过，你不应使用 `line` 和 `action` 方法来构建通知，而应使用 `markdown` 方法指定应使用的 Markdown 模板名称。你希望提供给模板使用的数据数组可以作为该方法的第二个参数传入：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="writing-the-message"></a>
### 编写消息

Markdown 邮件通知结合使用 Blade 组件和 Markdown 语法，让你能够轻松构建通知，同时利用 Laravel 预先精心制作的通知组件：

```blade
<x-mail::message>
# Invoice Paid

Your invoice has been paid!

<x-mail::button :url="$url">
View Invoice
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> 编写 Markdown 电子邮件时不要使用过多的缩进。根据 Markdown 标准，Markdown 解析器会将缩进的内容渲染为代码块。

<a name="button-component"></a>
#### 按钮组件

按钮组件会渲染一个居中的按钮链接。该组件接受两个参数：`url` 和可选的 `color`。支持的颜色有 `primary`、`green` 和 `red`。你可以根据需要向通知中添加任意数量的按钮组件：

```blade
<x-mail::button :url="$url" color="green">
View Invoice
</x-mail::button>
```

<a name="panel-component"></a>
#### 面板组件

面板组件会在一个背景颜色与通知其余部分略有不同的面板中渲染给定的文本块。这让你可以将注意力引向特定的文本块：

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### 表格组件

表格组件允许你将 Markdown 表格转换为 HTML 表格。该组件接受 Markdown 表格作为其内容。支持使用默认的 Markdown 表格对齐语法来设置表格列的对齐方式：

```blade
<x-mail::table>
| Laravel       | Table         | Example       |
| ------------- | :-----------: | ------------: |
| Col 2 is      | Centered      | $10           |
| Col 3 is      | Right-Aligned | $20           |
</x-mail::table>
```

<a name="customizing-the-components"></a>
### 自定义组件

你可以将所有 Markdown 通知组件导出到你自己的应用程序中以便自定义。要导出这些组件，请使用 `vendor:publish` Artisan 命令发布 `laravel-mail` 资源标签：

```shell
php artisan vendor:publish --tag=laravel-mail
```

该命令会将 Markdown 邮件组件发布到 `resources/views/vendor/mail` 目录中。`mail` 目录将包含一个 `html` 目录和一个 `text` 目录，这两个目录分别包含每个可用组件的对应表示形式。你可以随意以任何方式自定义这些组件。

<a name="customizing-the-css"></a>
#### 自定义 CSS

导出组件后，`resources/views/vendor/mail/html/themes` 目录将包含一个 `default.css` 文件。你可以自定义此文件中的 CSS，你的样式将自动内联到 Markdown 通知的 HTML 表示形式中。

如果你想为 Laravel 的 Markdown 组件构建一个全新的主题，可以将 CSS 文件放在 `html/themes` 目录中。在命名并保存 CSS 文件后，更新 `mail` 配置文件的 `theme` 选项，使其与你的新主题名称相匹配。

要为单个通知自定义主题，你可以在构建通知的邮件消息时调用 `theme` 方法。`theme` 方法接受发送该通知时应使用的主题名称：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->theme('invoice')
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="database-notifications"></a>
## 数据库通知

<a name="database-prerequisites"></a>
### 前提条件

`database` 通知频道将通知信息存储在数据库表中。该表将包含通知类型等信息，以及描述该通知的 JSON 数据结构。

你可以查询该表，以在应用程序的用户界面中显示通知。但在这样做之前，你需要创建一个数据库表来存放通知。你可以使用 `make:notifications-table` 命令生成具有正确表结构的[迁移](/docs/{{version}}/migrations)：

```shell
php artisan make:notifications-table

php artisan migrate
```

> [!NOTE]
> 如果你的可通知模型使用 [UUID 或 ULID 主键](/docs/{{version}}/eloquent#uuid-and-ulid-keys)，则应在通知表迁移中将 `morphs` 方法替换为 [uuidMorphs](/docs/{{version}}/migrations#column-method-uuidMorphs) 或 [ulidMorphs](/docs/{{version}}/migrations#column-method-ulidMorphs)。

<a name="formatting-database-notifications"></a>
### 格式化数据库通知

如果通知支持存储在数据库表中，你应该在通知类上定义一个 `toDatabase` 或 `toArray` 方法。该方法将接收一个 `$notifiable` 实体，并应返回一个普通的 PHP 数组。返回的数组将被编码为 JSON，并存储在 `notifications` 表的 `data` 列中。让我们看一个 `toArray` 方法的示例：

```php
/**
 * Get the array representation of the notification.
 *
 * @return array<string, mixed>
 */
public function toArray(object $notifiable): array
{
    return [
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ];
}
```

当通知存储在应用程序的数据库中时，`type` 列默认设置为通知的类名，而 `read_at` 列将为 `null`。不过，你可以通过在通知类中定义 `databaseType` 和 `initialDatabaseReadAtValue` 方法来自定义此行为：

```php
use Illuminate\Support\Carbon;

/**
 * Get the notification's database type.
 */
public function databaseType(object $notifiable): string
{
    return 'invoice-paid';
}

/**
 * Get the initial value for the "read_at" column.
 */
public function initialDatabaseReadAtValue(): ?Carbon
{
    return null;
}
```

<a name="todatabase-vs-toarray"></a>
#### `toDatabase` 与 `toArray`

`toArray` 方法也被 `broadcast` 频道用于确定要向由 JavaScript 驱动的前端广播哪些数据。如果你希望为 `database` 和 `broadcast` 频道提供两种不同的数组表示形式，则应该定义 `toDatabase` 方法而不是 `toArray` 方法。

<a name="accessing-the-notifications"></a>
### 访问通知

通知存储在数据库后，你需要一种便捷的方式从可通知实体访问它们。Laravel 默认的 `App\Models\User` 模型所包含的 `Illuminate\Notifications\Notifiable` trait 提供了一个 `notifications` [Eloquent 关联](/docs/{{version}}/eloquent-relationships)，用于返回该实体的通知。要获取通知，你可以像访问其他任何 Eloquent 关联一样访问此方法。默认情况下，通知将按 `created_at` 时间戳排序，最近的通知位于集合的开头：

```php
$user = App\Models\User::find(1);

foreach ($user->notifications as $notification) {
    echo $notification->type;
}
```

如果你只想获取“未读”通知，可以使用 `unreadNotifications` 关联。同样，这些通知将按 `created_at` 时间戳排序，最近的通知位于集合的开头：

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    echo $notification->type;
}
```

如果你只想获取“已读”通知，可以使用 `readNotifications` 关联：

```php
$user = App\Models\User::find(1);

foreach ($user->readNotifications as $notification) {
    echo $notification->type;
}
```

> [!NOTE]
> 要从 JavaScript 客户端访问你的通知，你应该为应用程序定义一个通知控制器，用于返回某个可通知实体（例如当前用户）的通知。然后，你可以从 JavaScript 客户端向该控制器的 URL 发起 HTTP 请求。

<a name="marking-notifications-as-read"></a>
### 将通知标记为已读

通常，你会希望在用户查看通知时将其标记为“已读”。`Illuminate\Notifications\Notifiable` trait 提供了 `markAsRead` 方法，用于更新通知数据库记录上的 `read_at` 列：

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    $notification->markAsRead();
}
```

不过，你不必遍历每条通知，而是可以直接在通知集合上调用 `markAsRead` 方法：

```php
$user->unreadNotifications->markAsRead();
```

你还可以使用批量更新查询将所有通知标记为已读，而无需从数据库中检索它们：

```php
$user = App\Models\User::find(1);

$user->unreadNotifications()->update(['read_at' => now()]);
```

你可以 `delete` 通知，以将其从表中完全删除：

```php
$user->notifications()->delete();
```

<a name="broadcast-notifications"></a>
## 广播通知

<a name="broadcast-prerequisites"></a>
### 前提条件

在广播通知之前，你应该配置并熟悉 Laravel 的[事件广播](/docs/{{version}}/broadcasting)服务。事件广播提供了一种方式，让你可以从由 JavaScript 驱动的前端对服务端 Laravel 事件做出响应。

<a name="formatting-broadcast-notifications"></a>
### 格式化广播通知

`broadcast` 频道使用 Laravel 的[事件广播](/docs/{{version}}/broadcasting)服务广播通知，让由 JavaScript 驱动的前端能够实时捕获通知。如果通知支持广播，你可以在通知类上定义一个 `toBroadcast` 方法。该方法将接收一个 `$notifiable` 实体，并应返回一个 `BroadcastMessage` 实例。如果 `toBroadcast` 方法不存在，则将使用 `toArray` 方法收集应广播的数据。返回的数据将被编码为 JSON，并广播到由 JavaScript 驱动的前端。让我们看一个 `toBroadcast` 方法的示例：

```php
use Illuminate\Notifications\Messages\BroadcastMessage;

/**
 * Get the broadcastable representation of the notification.
 */
public function toBroadcast(object $notifiable): BroadcastMessage
{
    return new BroadcastMessage([
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ]);
}
```

<a name="broadcast-queue-configuration"></a>
#### 广播队列配置

所有广播通知都会被加入队列以便广播。如果你想配置用于将广播操作加入队列的队列连接或队列名称，可以使用 `BroadcastMessage` 的 `onConnection` 和 `onQueue` 方法：

```php
return (new BroadcastMessage($data))
    ->onConnection('sqs')
    ->onQueue('broadcasts');
```

<a name="customizing-the-notification-type"></a>
#### 自定义通知类型

除了你指定的数据之外，所有广播通知还都有一个 `type` 字段，其中包含通知的完整类名。如果你想自定义通知 `type`，可以在通知类上定义一个 `broadcastType` 方法：

```php
/**
 * Get the type of the notification being broadcast.
 */
public function broadcastType(): string
{
    return 'broadcast.message';
}
```

<a name="listening-for-notifications"></a>
### 监听通知

通知将使用按 `{notifiable}.{id}` 约定格式化的私有频道进行广播。因此，如果你向 ID 为 `1` 的 `App\Models\User` 实例发送通知，该通知将在 `App.Models.User.1` 私有频道上广播。使用 [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation) 时，你可以轻松地使用 `notification` 方法监听频道上的通知：

```js
Echo.private('App.Models.User.' + userId)
    .notification((notification) => {
        console.log(notification.type);
    });
```

<a name="using-react-or-vue"></a>
#### 使用 React、Vue 或 Svelte

Laravel Echo 包含 React、Vue 和 Svelte 钩子，让监听通知变得轻松无痛。首先，请调用用于监听通知的 `useEchoNotification` 钩子。当使用它的组件被卸载时，`useEchoNotification` 钩子会自动离开频道：

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

默认情况下，该钩子监听所有通知。要指定你想监听的通知类型，你可以向 `useEchoNotification` 提供单个字符串或类型数组：

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

你还可以指定通知载荷数据的结构，从而获得更好的类型安全性和编辑便利性：

```ts
type InvoicePaidNotification = {
    invoice_id: number;
    created_at: string;
};

useEchoNotification<InvoicePaidNotification>(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.invoice_id);
        console.log(notification.created_at);
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

<a name="customizing-the-notification-channel"></a>
#### 自定义通知频道

如果你想自定义实体的广播通知在哪个频道上广播，可以在可通知实体上定义一个 `receivesBroadcastNotificationsOn` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * The channels the user receives notification broadcasts on.
     */
    public function receivesBroadcastNotificationsOn(): string
    {
        return 'users.'.$this->id;
    }
}
```

<a name="sms-notifications"></a>
## 短信通知

<a name="sms-prerequisites"></a>
### 前提条件

Laravel 中的短信通知发送由 [Vonage](https://www.vonage.com/)（前身为 Nexmo）提供支持。在通过 Vonage 发送通知之前，你需要安装 `laravel/vonage-notification-channel` 和 `guzzlehttp/guzzle` 包：

```shell
composer require laravel/vonage-notification-channel guzzlehttp/guzzle
```

该包包含一个[配置文件](https://github.com/laravel/vonage-notification-channel/blob/3.x/config/vonage.php)。不过，你不需要将此配置文件导出到你自己的应用程序。你只需使用 `VONAGE_KEY` 和 `VONAGE_SECRET` 环境变量来定义你的 Vonage 公开密钥和私密密钥即可。

定义密钥后，你应该设置 `VONAGE_SMS_FROM` 环境变量，用于定义默认情况下发送短信消息所使用的电话号码。你可以在 Vonage 控制面板中生成此电话号码：

```ini
VONAGE_SMS_FROM=15556666666
```

<a name="formatting-sms-notifications"></a>
### 格式化短信通知

如果通知支持以短信形式发送，你应该在通知类上定义一个 `toVonage` 方法。该方法将接收一个 `$notifiable` 实体，并应返回一个 `Illuminate\Notifications\Messages\VonageMessage` 实例：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content');
}
```

<a name="unicode-content"></a>
#### Unicode 内容

如果你的短信消息将包含 Unicode 字符，你应该在构造 `VonageMessage` 实例时调用 `unicode` 方法：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your unicode message')
        ->unicode();
}
```

<a name="customizing-the-from-number"></a>
### 自定义“发件”号码

如果你想从不同于 `VONAGE_SMS_FROM` 环境变量所指定电话号码的其他号码发送某些通知，可以在 `VonageMessage` 实例上调用 `from` 方法：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content')
        ->from('15554443333');
}
```

<a name="adding-a-client-reference"></a>
### 添加客户端引用

如果你想跟踪每个用户、团队或客户的费用，可以向通知添加“客户端引用”。Vonage 允许你使用此客户端引用生成报告，以便更好地了解某个特定客户的短信使用情况。客户端引用可以是长度不超过 40 个字符的任意字符串：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->clientReference((string) $notifiable->id)
        ->content('Your SMS message content');
}
```

<a name="routing-sms-notifications"></a>
### 路由短信通知

要将 Vonage 通知路由到正确的电话号码，请在可通知实体上定义一个 `routeNotificationForVonage` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Vonage channel.
     */
    public function routeNotificationForVonage(Notification $notification): string
    {
        return $this->phone_number;
    }
}
```

<a name="slack-notifications"></a>
## Slack 通知

<a name="slack-prerequisites"></a>
### 前提条件

在发送 Slack 通知之前，你应该通过 Composer 安装 Slack 通知频道：

```shell
composer require laravel/slack-notification-channel
```

此外，你必须为你的 Slack 工作区创建一个 [Slack 应用](https://api.slack.com/apps?new_app=1)。

如果你只需要向创建该应用的同一 Slack 工作区发送通知，则应确保你的应用具有 `chat:write`、`chat:write.public` 和 `chat:write.customize` 作用域。这些作用域可以在 Slack 中的“OAuth & Permissions”应用管理标签页中添加。

接下来，复制该应用的“Bot User OAuth Token”，并将其放入应用程序 `services.php` 配置文件中的 `slack` 配置数组内。该令牌可以在 Slack 中的“OAuth & Permissions”标签页中找到：

```php
'slack' => [
    'notifications' => [
        'bot_user_oauth_token' => env('SLACK_BOT_USER_OAUTH_TOKEN'),
        'channel' => env('SLACK_BOT_USER_DEFAULT_CHANNEL'),
    ],
],
```

<a name="slack-app-distribution"></a>
#### 应用分发

如果你的应用程序将向由应用程序用户拥有的外部 Slack 工作区发送通知，你需要通过 Slack“分发”你的应用。应用分发可以在 Slack 中应用的“Manage Distribution”标签页中进行管理。应用分发后，你可以使用 [Socialite](/docs/{{version}}/socialite) 代表应用程序的用户[获取 Slack Bot 令牌](/docs/{{version}}/socialite#slack-bot-scopes)。

<a name="formatting-slack-notifications"></a>
### 格式化 Slack 通知

如果通知支持以 Slack 消息形式发送，你应该在通知类上定义一个 `toSlack` 方法。该方法将接收一个 `$notifiable` 实体，并应返回一个 `Illuminate\Notifications\Slack\SlackMessage` 实例。你可以使用 [Slack 的 Block Kit API](https://api.slack.com/block-kit) 构建丰富的通知。以下示例可以在 [Slack 的 Block Kit Builder](https://app.slack.com/block-kit-builder/T01KWS6K23Z#%7B%22blocks%22:%5B%7B%22type%22:%22header%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Invoice%20Paid%22%7D%7D,%7B%22type%22:%22context%22,%22elements%22:%5B%7B%22type%22:%22plain_text%22,%22text%22:%22Customer%20%231234%22%7D%5D%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22An%20invoice%20has%20been%20paid.%22%7D,%22fields%22:%5B%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20No:*%5Cn1000%22%7D,%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20Recipient:*%5Cntaylor@laravel.com%22%7D%5D%7D,%7B%22type%22:%22divider%22%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Congratulations!%22%7D%7D%5D%7D) 中预览：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
            $block->field("*Invoice No:*\n1000")->markdown();
            $block->field("*Invoice Recipient:*\ntaylor@laravel.com")->markdown();
        })
        ->dividerBlock()
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('Congratulations!');
        });
}
```

<a name="using-slacks-block-kit-builder-template"></a>
#### 使用 Slack 的 Block Kit Builder 模板

除了使用流畅的消息构建器方法构建 Block Kit 消息之外，你还可以将 Slack 的 Block Kit Builder 生成的原始 JSON 载荷提供给 `usingBlockKitTemplate` 方法：

```php
use Illuminate\Notifications\Slack\SlackMessage;
use Illuminate\Support\Str;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    $template = <<<JSON
        {
          "blocks": [
            {
              "type": "header",
              "text": {
                "type": "plain_text",
                "text": "Team Announcement"
              }
            },
            {
              "type": "section",
              "text": {
                "type": "plain_text",
                "text": "We are hiring!"
              }
            }
          ]
        }
    JSON;

    return (new SlackMessage)
        ->usingBlockKitTemplate($template);
}
```

<a name="slack-interactivity"></a>
### Slack 交互性

Slack 的 Block Kit 通知系统提供了强大的功能来[处理用户交互](https://api.slack.com/interactivity/handling)。要使用这些功能，你的 Slack 应用应启用“Interactivity”，并配置一个指向你的应用程序所提供 URL 的“Request URL”。这些设置可以在 Slack 中的“Interactivity & Shortcuts”应用管理标签页中进行管理。

在以下使用 `actionsBlock` 方法的示例中，Slack 会向你的“Request URL”发送一个 `POST` 请求，其载荷包含点击按钮的 Slack 用户、被点击按钮的 ID 等信息。然后，你的应用程序可以根据该载荷决定要执行的操作。你还应该[验证该请求](https://api.slack.com/authentication/verifying-requests-from-slack)确实由 Slack 发出：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
             // ID defaults to "button_acknowledge_invoice"...
            $block->button('Acknowledge Invoice')->primary();

            // Manually configure the ID...
            $block->button('Deny')->danger()->id('deny_invoice');
        });
}
```

<a name="slack-confirmation-modals"></a>
#### 确认模态框

如果你希望用户在执行操作之前必须确认该操作，可以在定义按钮时调用 `confirm` 方法。`confirm` 方法接受一个消息和一个接收 `ConfirmObject` 实例的闭包：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\BlockKit\Composites\ConfirmObject;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
            $block->button('Acknowledge Invoice')
                ->primary()
                ->confirm(
                    'Acknowledge the payment and send a thank you email?',
                    function (ConfirmObject $dialog) {
                        $dialog->confirm('Yes');
                        $dialog->deny('No');
                    }
                );
        });
}
```

<a name="inspecting-slack-blocks"></a>
#### 检查 Slack 区块

如果你想快速检查你一直在构建的区块，可以在 `SlackMessage` 实例上调用 `dd` 方法。`dd` 方法会生成并打印一个指向 Slack [Block Kit Builder](https://app.slack.com/block-kit-builder/) 的 URL，它会在浏览器中显示载荷和通知的预览。你可以向 `dd` 方法传递 `true` 以打印原始载荷：

```php
return (new SlackMessage)
    ->text('One of your invoices has been paid!')
    ->headerBlock('Invoice Paid')
    ->dd();
```

<a name="routing-slack-notifications"></a>
### 路由 Slack 通知

要将 Slack 通知定向到合适的 Slack 团队和频道，请在可通知模型上定义一个 `routeNotificationForSlack` 方法。该方法可以返回以下三个值之一：

- `null` - 将路由交由通知自身中配置的频道处理。你可以在构建 `SlackMessage` 时使用 `to` 方法，在通知内部配置频道。
- 一个字符串，指定要将通知发送到的 Slack 频道，例如 `#support-channel`。
- 一个 `SlackRoute` 实例，它允许你指定 OAuth 令牌和频道名称，例如 `SlackRoute::make($this->slack_channel, $this->slack_token)`。该方法应当用于向外部工作区发送通知。

例如，从 `routeNotificationForSlack` 方法返回 `#support-channel` 会将通知发送到 `#support-channel` 频道，该频道位于应用程序 `services.php` 配置文件中 Bot User OAuth 令牌所关联的工作区中：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Slack channel.
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return '#support-channel';
    }
}
```

<a name="notifying-external-slack-workspaces"></a>
### 通知外部 Slack 工作区

> [!NOTE]
> 在向外部 Slack 工作区发送通知之前，你的 Slack 应用必须已完成[分发](#slack-app-distribution)。

当然，你经常会想向应用程序用户拥有的 Slack 工作区发送通知。要做到这一点，你首先需要获取该用户的 Slack OAuth 令牌。幸运的是，[Laravel Socialite](/docs/{{version}}/socialite) 包含一个 Slack 驱动程序，让你可以轻松地使用 Slack 对应用程序用户进行认证并[获取机器人令牌](/docs/{{version}}/socialite#slack-bot-scopes)。

一旦你获取了机器人令牌并将其存储在应用程序的数据库中，你就可以使用 `SlackRoute::make` 方法将通知路由到该用户的工作区。此外，你的应用程序很可能还需要为用户提供一个指定应将通知发送到哪个频道的机会：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Slack\SlackRoute;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Slack channel.
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return SlackRoute::make($this->slack_channel, $this->slack_token);
    }
}
```

<a name="localizing-notifications"></a>
## 本地化通知

Laravel 允许你使用 HTTP 请求当前区域设置之外的其他区域设置来发送通知，而且即使通知被加入队列，也会记住该区域设置。

为此，`Illuminate\Notifications\Notification` 类提供了一个 `locale` 方法，用于设置所需的语言。应用程序会在处理通知时切换到该区域设置，并在处理完成后恢复到之前的区域设置：

```php
$user->notify((new InvoicePaid($invoice))->locale('es'));
```

多个可通知条目的本地化也可以通过 `Notification` 门面来实现：

```php
Notification::locale('es')->send(
    $users, new InvoicePaid($invoice)
);
```

<a name="user-preferred-locales"></a>
#### 用户首选区域设置

有时，应用程序会存储每个用户的首选区域设置。通过在可通知模型上实现 `HasLocalePreference` 契约，你可以指示 Laravel 在发送通知时使用所存储的区域设置：

```php
use Illuminate\Contracts\Translation\HasLocalePreference;

class User extends Model implements HasLocalePreference
{
    /**
     * Get the user's preferred locale.
     */
    public function preferredLocale(): string
    {
        return $this->locale;
    }
}
```

实现该接口后，Laravel 在向该模型发送通知和 mailable 时将自动使用该首选区域设置。因此，使用该接口时无需调用 `locale` 方法：

```php
$user->notify(new InvoicePaid($invoice));
```

<a name="testing"></a>
## 测试

你可以使用 `Notification` 门面的 `fake` 方法来阻止通知被发送。通常情况下，发送通知与你实际测试的代码无关。大多数情况下，只需断言已让 Laravel 发送某个特定通知就足够了。

调用 `Notification` 门面的 `fake` 方法后，你可以断言已向用户发送通知，甚至可以检查通知所接收到的数据：

```php tab=Pest
<?php

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;

test('orders can be shipped', function () {
    Notification::fake();

    // Perform order shipping...

    // Assert that no notifications were sent...
    Notification::assertNothingSent();

    // Assert a notification was sent to the given users...
    Notification::assertSentTo(
        [$user], OrderShipped::class
    );

    // Assert a notification was not sent...
    Notification::assertNotSentTo(
        [$user], AnotherNotification::class
    );

    // Assert a notification was sent twice...
    Notification::assertSentTimes(WeeklyReminder::class, 2);

    // Assert that a notification was sent to a user exactly once...
    Notification::assertSentToOnce($user, OrderShipped::class);

    // Assert that a given number of notifications were sent...
    Notification::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Notification::fake();

        // Perform order shipping...

        // Assert that no notifications were sent...
        Notification::assertNothingSent();

        // Assert a notification was sent to the given users...
        Notification::assertSentTo(
            [$user], OrderShipped::class
        );

        // Assert a notification was not sent...
        Notification::assertNotSentTo(
            [$user], AnotherNotification::class
        );

        // Assert a notification was sent twice...
        Notification::assertSentTimes(WeeklyReminder::class, 2);

        // Assert that a notification was sent to a user exactly once...
        Notification::assertSentToOnce($user, OrderShipped::class);

        // Assert that a given number of notifications were sent...
        Notification::assertCount(3);
    }
}
```

你可以向 `assertSentTo` 或 `assertNotSentTo` 方法传递一个闭包，以断言发送了通过给定“真值测试”的通知。如果至少有一条通知通过了给定的真值测试，则断言将成功：

```php
Notification::assertSentTo(
    $user,
    function (OrderShipped $notification, array $channels) use ($order) {
        return $notification->order->id === $order->id;
    }
);
```

或者，你可以将预期属性值的数组作为第三个参数传递给 `assertSentTo` 或 `assertNotSentTo`：

```php
Notification::assertSentTo($user, OrderShipped::class, ['order' => $order]);
```

所有指定的属性都必须匹配。值使用严格相等进行比较，而 Eloquent 模型则使用其 `is` 方法进行比较。你还可以将预期属性值的数组作为第二个参数传递给 `assertSentOnDemand`。

<a name="testing-on-demand-notifications"></a>
#### 按需通知

如果你正在测试的代码发送了[按需通知](#on-demand-notifications)，则可以通过 `assertSentOnDemand` 方法测试该按需通知已发送：

```php
Notification::assertSentOnDemand(OrderShipped::class);
Notification::assertSentOnDemandOnce(OrderShipped::class);
```

通过向 `assertSentOnDemand` 方法传递闭包作为第二个参数，你可以判断按需通知是否发送到了正确的“路由”地址：

```php
Notification::assertSentOnDemand(
    OrderShipped::class,
    function (OrderShipped $notification, array $channels, object $notifiable) use ($user) {
        return $notifiable->routes['mail'] === $user->email;
    }
);
```

<a name="notification-events"></a>
## 通知事件

<a name="notification-sending-event"></a>
#### 通知发送事件

当通知正在发送时，通知系统会分发 `Illuminate\Notifications\Events\NotificationSending` 事件。该事件包含可通知实体以及通知实例本身。你可以在应用程序中为该事件创建[事件监听器](/docs/{{version}}/events)：

```php
use Illuminate\Notifications\Events\NotificationSending;

class CheckNotificationStatus
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSending $event): void
    {
        // ...
    }
}
```

如果 `NotificationSending` 事件的事件监听器从其 `handle` 方法返回 `false`，则不会发送该通知：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): bool
{
    return false;
}
```

在事件监听器内，你可以访问事件上的 `notifiable`、`notification` 和 `channel` 属性，以了解有关通知收件人或通知本身的更多信息：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
}
```

<a name="notification-sent-event"></a>
#### 通知已发送事件

当通知已发送时，通知系统会分发 `Illuminate\Notifications\Events\NotificationSent` [事件](/docs/{{version}}/events)。该事件包含可通知实体以及通知实例本身。你可以在应用程序中为该事件创建[事件监听器](/docs/{{version}}/events)：

```php
use Illuminate\Notifications\Events\NotificationSent;

class LogNotification
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSent $event): void
    {
        // ...
    }
}
```

在事件监听器内，你可以访问事件上的 `notifiable`、`notification`、`channel` 和 `response` 属性，以了解有关通知收件人或通知本身的更多信息：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSent $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
    // $event->response
}
```

<a name="custom-channels"></a>
## 自定义频道

Laravel 自带了一些通知频道，但你可能想编写自己的驱动程序来通过其他频道投递通知。Laravel 让这变得很简单。首先，定义一个包含 `send` 方法的类。该方法应接收两个参数：`$notifiable` 和 `$notification`。

在 `send` 方法中，你可以调用通知上的方法以获取你的频道能够理解的消息对象，然后以你希望的任何方式将通知发送给 `$notifiable` 实例：

```php
<?php

namespace App\Notifications;

use Illuminate\Notifications\Notification;

class VoiceChannel
{
    /**
     * Send the given notification.
     */
    public function send(object $notifiable, Notification $notification): void
    {
        $message = $notification->toVoice($notifiable);

        // Send notification to the $notifiable instance...
    }
}
```

定义好通知频道类之后，你可以从任意通知的 `via` 方法返回该类的名称。在这个示例中，通知的 `toVoice` 方法可以返回你选择的任何对象来表示语音消息。例如，你可以定义自己的 `VoiceMessage` 类来表示这些消息：

```php
<?php

namespace App\Notifications;

use App\Notifications\Messages\VoiceMessage;
use App\Notifications\VoiceChannel;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification
{
    use Queueable;

    /**
     * Get the notification channels.
     */
    public function via(object $notifiable): string
    {
        return VoiceChannel::class;
    }

    /**
     * Get the voice representation of the notification.
     */
    public function toVoice(object $notifiable): VoiceMessage
    {
        // ...
    }
}
```
