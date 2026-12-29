# 邮件

- [简介](#introduction)
    - [配置](#configuration)
    - [驱动先决条件](#driver-prerequisites)
    - [故障转移配置](#failover-configuration)
    - [轮转配置](#round-robin-configuration)
- [生成 mailable](#generating-mailables)
- [编写 mailable](#writing-mailables)
    - [配置发件人](#configuring-the-sender)
    - [配置视图](#configuring-the-view)
    - [视图数据](#view-data)
    - [附件](#attachments)
    - [内联附件](#inline-attachments)
    - [可附加对象](#attachable-objects)
    - [标头](#headers)
    - [标签与元数据](#tags-and-metadata)
    - [自定义 Symfony 消息](#customizing-the-symfony-message)
- [Markdown mailable](#markdown-mailables)
    - [生成 Markdown mailable](#generating-markdown-mailables)
    - [编写 Markdown 消息](#writing-markdown-messages)
    - [自定义组件](#customizing-the-components)
- [发送邮件](#sending-mail)
    - [将邮件加入队列](#queueing-mail)
- [渲染 mailable](#rendering-mailables)
    - [在浏览器中预览 mailable](#previewing-mailables-in-the-browser)
- [本地化 mailable](#localizing-mailables)
- [测试](#testing-mailables)
    - [测试 mailable 内容](#testing-mailable-content)
    - [测试 mailable 发送](#testing-mailable-sending)
- [邮件与本地开发](#mail-and-local-development)
- [事件](#events)
- [自定义传输](#custom-transports)
    - [额外的 Symfony 传输](#additional-symfony-transports)

<a name="introduction"></a>
## 简介

发送电子邮件不必复杂。Laravel 提供了由广受欢迎的 [Symfony Mailer](https://symfony.com/doc/current/mailer.html) 组件驱动的简洁、简单的电子邮件 API。Laravel 和 Symfony Mailer 提供了通过 SMTP、Cloudflare、Mailgun、Postmark、Resend、Amazon SES 和 `sendmail` 发送电子邮件的驱动，让你能够快速通过所选的本地或基于云的服务开始发送邮件。

<a name="configuration"></a>
### 配置

Laravel 的电子邮件服务可以通过应用程序的 `config/mail.php` 配置文件进行配置。此文件中配置的每个邮件发送器都可以拥有自己独特的配置，甚至自己独特的“传输”，从而允许你的应用程序使用不同的电子邮件服务发送特定的电子邮件消息。例如，你的应用程序可能使用 Postmark 发送事务性电子邮件，同时使用 Amazon SES 发送批量电子邮件。

在你的 `mail` 配置文件中，你会找到一个 `mailers` 配置数组。此数组包含 Laravel 支持的每个主要邮件驱动 / 传输的示例配置条目，而 `default` 配置值决定了当你的应用程序需要发送电子邮件消息时默认使用哪个邮件发送器。

<a name="driver-prerequisites"></a>
### 驱动 / 传输先决条件

基于 API 的驱动（如 Mailgun、Postmark 和 Resend）通常比通过 SMTP 服务器发送邮件更简单、更快速。只要有可能，我们建议你使用这些驱动之一。

<a name="cloudflare-driver"></a>
#### Cloudflare 驱动

要使用 Cloudflare 驱动，请通过 Composer 安装 Symfony 的 HTTP 客户端：

```shell
composer require symfony/http-client
```

接下来，你需要在应用程序的 `config/mail.php` 配置文件中进行两处更改。首先，将默认邮件发送器设置为 `cloudflare`：

```php
'default' => env('MAIL_MAILER', 'cloudflare'),
```

其次，将以下配置数组添加到你的 `mailers` 数组中：

```php
'cloudflare' => [
    'transport' => 'cloudflare',
],
```

配置好应用程序的默认邮件发送器后，将以下选项添加到你的 `config/services.php` 配置文件中：

```php
'cloudflare' => [
    'account_id' => env('CLOUDFLARE_ACCOUNT_ID'),
    'key' => env('CLOUDFLARE_KEY'),
],
```

<a name="mailgun-driver"></a>
#### Mailgun 驱动

要使用 Mailgun 驱动，请通过 Composer 安装 Symfony 的 Mailgun Mailer 传输：

```shell
composer require symfony/mailgun-mailer symfony/http-client
```

接下来，你需要在应用程序的 `config/mail.php` 配置文件中进行两处更改。首先，将默认邮件发送器设置为 `mailgun`：

```php
'default' => env('MAIL_MAILER', 'mailgun'),
```

其次，将以下配置数组添加到你的 `mailers` 数组中：

```php
'mailgun' => [
    'transport' => 'mailgun',
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

配置好应用程序的默认邮件发送器后，将以下选项添加到你的 `config/services.php` 配置文件中：

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme' => 'https',
],
```

如果你不使用美国 [Mailgun 区域](https://documentation.mailgun.com/docs/mailgun/api-reference/api-overview#mailgun-regions)，可以在 `services` 配置文件中定义你所在区域的端点：

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.eu.mailgun.net'),
    'scheme' => 'https',
],
```

<a name="postmark-driver"></a>
#### Postmark 驱动

要使用 [Postmark](https://postmarkapp.com/) 驱动，请通过 Composer 安装 Symfony 的 Postmark Mailer 传输：

```shell
composer require symfony/postmark-mailer symfony/http-client
```

接下来，将应用程序的 `config/mail.php` 配置文件中的 `default` 选项设置为 `postmark`。配置好应用程序的默认邮件发送器后，确保你的 `config/services.php` 配置文件包含以下选项：

```php
'postmark' => [
    'key' => env('POSTMARK_API_KEY'),
],
```

如果你想指定给定邮件发送器应使用的 Postmark 消息流，可以将 `message_stream_id` 配置选项添加到邮件发送器的配置数组中。此配置数组可在应用程序的 `config/mail.php` 配置文件中找到：

```php
'postmark' => [
    'transport' => 'postmark',
    'message_stream_id' => env('POSTMARK_MESSAGE_STREAM_ID'),
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

这样，你还可以设置多个具有不同消息流的 Postmark 邮件发送器。

<a name="resend-driver"></a>
#### Resend 驱动

要使用 [Resend](https://resend.com/) 驱动，请通过 Composer 安装 Resend 的 PHP SDK：

```shell
composer require resend/resend-php
```

接下来，将应用程序的 `config/mail.php` 配置文件中的 `default` 选项设置为 `resend`。配置好应用程序的默认邮件发送器后，确保你的 `config/services.php` 配置文件包含以下选项：

```php
'resend' => [
    'key' => env('RESEND_API_KEY'),
],
```

<a name="ses-driver"></a>
#### SES 驱动

要使用 Amazon SES 驱动，你必须首先安装适用于 PHP 的 Amazon AWS SDK。你可以通过 Composer 包管理器安装此库：

```shell
composer require aws/aws-sdk-php
```

接下来，将 `config/mail.php` 配置文件中的 `default` 选项设置为 `ses`，并验证你的 `config/services.php` 配置文件包含以下选项：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
],
```

要通过会话令牌使用 AWS [临时凭证](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)，你可以将 `token` 键添加到应用程序的 SES 配置中：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'token' => env('AWS_SESSION_TOKEN'),
],
```

要与 SES 的[订阅管理功能](https://docs.aws.amazon.com/ses/latest/dg/sending-email-subscription-management.html)交互，你可以在邮件消息的 [headers](#headers) 方法返回的数组中返回 `X-Ses-List-Management-Options` 标头：

```php
/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-List-Management-Options' => 'contactListName=MyContactList;topicName=MyTopic',
        ],
    );
}
```

要通过 SES [租户](https://docs.aws.amazon.com/ses/latest/dg/tenants.html)发送电子邮件，你可以从 `headers` 方法返回 `X-Ses-Tenant-Name` 标头。发送消息时，Laravel 会将该标头值作为 `TenantName` 选项传递给 SES：

```php
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-Tenant-Name' => 'tenant-id',
        ],
    );
}
```

如果你想定义在发送电子邮件时 Laravel 应传递给 AWS SDK 的 `SendEmail` 方法的[额外选项](https://docs.aws.amazon.com/aws-sdk-php/v3/api/api-sesv2-2019-09-27.html#sendemail)，可以在 `ses` 配置中定义 `options` 数组：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'options' => [
        'ConfigurationSetName' => 'MyConfigurationSet',
        'EmailTags' => [
            ['Name' => 'foo', 'Value' => 'bar'],
        ],
    ],
],
```

<a name="failover-configuration"></a>
### 故障转移配置

有时，你配置用于发送应用程序邮件的外部服务可能会不可用。在这些情况下，定义一个或多个备用邮件投递配置会很有用，以便在主投递驱动不可用时使用。

为此，你应在应用程序的 `mail` 配置文件中定义一个使用 `failover` 传输的邮件发送器。应用程序的 `failover` 邮件发送器的配置数组应包含一个 `mailers` 数组，用于指明投递时应选择已配置邮件发送器的顺序：

```php
'mailers' => [
    'failover' => [
        'transport' => 'failover',
        'mailers' => [
            'postmark',
            'mailgun',
            'sendmail',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

配置好使用 `failover` 传输的邮件发送器后，你需要在应用程序的 `.env` 文件中将该故障转移邮件发送器设置为默认邮件发送器，以使用故障转移功能：

```ini
MAIL_MAILER=failover
```

<a name="round-robin-configuration"></a>
### 轮转配置

`roundrobin` 传输允许你将邮件工作负载分发到多个邮件发送器。要开始使用，请在应用程序的 `mail` 配置文件中定义一个使用 `roundrobin` 传输的邮件发送器。应用程序的 `roundrobin` 邮件发送器的配置数组应包含一个 `mailers` 数组，用于指明投递时应使用哪些已配置的邮件发送器：

```php
'mailers' => [
    'roundrobin' => [
        'transport' => 'roundrobin',
        'mailers' => [
            'ses',
            'postmark',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

定义好轮转邮件发送器后，你应通过将其名称指定为应用程序的 `mail` 配置文件中 `default` 配置键的值，将此邮件发送器设置为应用程序使用的默认邮件发送器：

```php
'default' => env('MAIL_MAILER', 'roundrobin'),
```

轮转传输会从已配置的邮件发送器列表中随机选择一个邮件发送器，然后为后续的每封电子邮件切换到下一个可用的邮件发送器。与有助于实现*[高可用性](https://en.wikipedia.org/wiki/High_availability)*的 `failover` 传输相比，`roundrobin` 传输提供的是*[负载均衡](https://en.wikipedia.org/wiki/Load_balancing_(computing))*。

<a name="generating-mailables"></a>
## 生成 mailable

构建 Laravel 应用程序时，你的应用程序发送的每种类型的电子邮件都由一个“mailable”类表示。这些类存储在 `app/Mail` 目录中。如果你的应用程序中没有看到此目录，不必担心，因为当你使用 `make:mail` Artisan 命令创建第一个 mailable 类时，它会自动生成：

```shell
php artisan make:mail OrderShipped
```

<a name="writing-mailables"></a>
## 编写 mailable

生成 mailable 类后，打开它以查看其内容。mailable 类的配置在多个方法中完成，包括 `envelope`、`content` 和 `attachments` 方法。

`envelope` 方法返回一个 `Illuminate\Mail\Mailables\Envelope` 对象，用于定义消息的主题，有时也用于定义消息的收件人。`content` 方法返回一个 `Illuminate\Mail\Mailables\Content` 对象，用于定义将用于生成消息内容的 [Blade 模板](/docs/{{version}}/blade)。

<a name="configuring-the-sender"></a>
### 配置发件人

<a name="using-the-envelope"></a>
#### 使用信封

首先，让我们了解如何配置电子邮件的发件人，也就是这封电子邮件“来自”谁。配置发件人有两种方式。第一种，你可以在消息的信封上指定“from”地址：

```php
use Illuminate\Mail\Mailables\Address;
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        from: new Address('jeffrey@example.com', 'Jeffrey Way'),
        subject: 'Order Shipped',
    );
}
```

如果你愿意，也可以指定一个 `replyTo` 地址：

```php
return new Envelope(
    from: new Address('jeffrey@example.com', 'Jeffrey Way'),
    replyTo: [
        new Address('taylor@example.com', 'Taylor Otwell'),
    ],
    subject: 'Order Shipped',
);
```

<a name="using-a-global-from-address"></a>
#### 使用全局 `from` 地址

不过，如果你的应用程序的所有电子邮件都使用相同的“from”地址，为生成的每个 mailable 类都添加该地址可能会变得繁琐。作为替代，你可以在 `config/mail.php` 配置文件中指定一个全局“from”地址。如果 mailable 类中未指定其他“from”地址，将使用此地址：

```php
'from' => [
    'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
    'name' => env('MAIL_FROM_NAME', 'Example'),
],
```

此外，你还可以在 `config/mail.php` 配置文件中定义一个全局“reply_to”地址：

```php
'reply_to' => [
    'address' => 'example@example.com',
    'name' => 'App Name',
],
```

<a name="configuring-the-view"></a>
### 配置视图

在 mailable 类的 `content` 方法中，你可以定义 `view`，即渲染电子邮件内容时应使用的模板。由于每封电子邮件通常使用 [Blade 模板](/docs/{{version}}/blade)来渲染其内容，因此在构建电子邮件的 HTML 时，你可以充分使用 Blade 模板引擎的强大功能和便利性：

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
    );
}
```

> [!NOTE]
> 你可能希望创建一个 `resources/views/mail` 目录来存放所有电子邮件模板；不过，你可以在 `resources/views` 目录内任意放置它们。

<a name="plain-text-emails"></a>
#### 纯文本电子邮件

如果你想定义电子邮件的纯文本版本，可以在创建消息的 `Content` 定义时指定纯文本模板。与 `view` 参数一样，`text` 参数应该是一个模板名称，用于渲染电子邮件的内容。你可以自由地为消息同时定义 HTML 版本和纯文本版本：

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
        text: 'mail.orders.shipped-text'
    );
}
```

为清晰起见，`html` 参数可以用作 `view` 参数的别名：

```php
return new Content(
    html: 'mail.orders.shipped',
    text: 'mail.orders.shipped-text'
);
```

<a name="view-data"></a>
### 视图数据

<a name="via-public-properties"></a>
#### 通过公共属性

通常，你会希望向视图传递一些数据，以便在渲染电子邮件的 HTML 时使用。你可以通过两种方式将数据提供给视图。首先，mailable 类上定义的任何公共属性都会自动提供给视图使用。因此，例如，你可以将数据传入 mailable 类的构造函数，并将该数据设置为类上定义的公共属性：

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        public Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
        );
    }
}
```

一旦数据被设置为公共属性，它就会自动在你的视图中可用，因此你可以像访问 Blade 模板中的任何其他数据一样访问它：

```blade
<div>
    Price: {{ $order->price }}
</div>
```

<a name="via-the-with-parameter"></a>
#### 通过 `with` 参数：

如果你想在电子邮件的数据发送到模板之前自定义其格式，可以通过 `Content` 定义的 `with` 参数手动将数据传递给视图。通常，你仍会通过 mailable 类的构造函数传递数据；不过，你应将这些数据设置为 `protected` 或 `private` 属性，以免数据自动提供给模板：

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        protected Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
            with: [
                'orderName' => $this->order->name,
                'orderPrice' => $this->order->price,
            ],
        );
    }
}
```

一旦通过 `with` 参数传递了数据，它就会自动在你的视图中可用，因此你可以像访问 Blade 模板中的任何其他数据一样访问它：

```blade
<div>
    Price: {{ $orderPrice }}
</div>
```

<a name="attachments"></a>
### 附件

要为电子邮件添加附件，你需要将附件添加到消息的 `attachments` 方法返回的数组中。首先，你可以通过向 `Attachment` 类提供的 `fromPath` 方法提供文件路径来添加附件：

```php
use Illuminate\Mail\Mailables\Attachment;

/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file'),
    ];
}
```

在将文件附加到消息时，你还可以使用 `as` 和 `withMime` 方法指定附件的显示名称和 / 或 MIME 类型：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="attaching-files-from-disk"></a>
#### 从磁盘附加文件

如果你已将文件存储在某个[文件系统磁盘](/docs/{{version}}/filesystem)上，可以使用 `fromStorage` 附件方法将其附加到电子邮件：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

当然，你也可以指定附件的名称和 MIME 类型：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

如果你需要指定默认磁盘之外的存储磁盘，可以使用 `fromStorageDisk` 方法：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorageDisk('s3', '/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="raw-data-attachments"></a>
#### 原始数据附件

`fromData` 附件方法可用于将原始字节字符串附加为附件。例如，如果你在内存中生成了 PDF，并希望在不将其写入磁盘的情况下将其附加到电子邮件，就可以使用此方法。`fromData` 方法接受一个用于解析原始数据字节的闭包，以及应为附件分配的名称：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromData(fn () => $this->pdf, 'Report.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="inline-attachments"></a>
### 内联附件

将内联图像嵌入电子邮件通常很繁琐；不过，Laravel 提供了一种将图像附加到电子邮件的便捷方式。要嵌入内联图像，请在电子邮件模板中的 `$message` 变量上使用 `embed` 方法。Laravel 会自动使 `$message` 变量可用于所有电子邮件模板，因此你无需担心手动传入它：

```blade
<body>
    Here is an image:

    <img src="{{ $message->embed($pathToImage) }}">
</body>
```

> [!WARNING]
> 纯文本消息模板中无法使用 `$message` 变量，因为纯文本消息不使用内联附件。

<a name="embedding-raw-data-attachments"></a>
#### 嵌入原始数据附件

如果你已经有希望嵌入电子邮件模板的原始图像数据字符串，可以在 `$message` 变量上调用 `embedData` 方法。调用 `embedData` 方法时，你需要提供一个应分配给嵌入图像的文件名：

```blade
<body>
    Here is an image from raw data:

    <img src="{{ $message->embedData($data, 'example-image.jpg') }}">
</body>
```

<a name="attachable-objects"></a>
### 可附加对象

虽然通过简单的字符串路径将文件附加到消息通常已经足够，但在许多情况下，应用程序中的可附加实体由类表示。例如，如果你的应用程序正在将照片附加到消息，你的应用程序可能还有一个表示该照片的 `Photo` 模型。在这种情况下，直接将 `Photo` 模型传递给 `attach` 方法岂不是很方便？可附加对象正是让你能够这样做。

要开始使用，请在需要附加到消息的对象上实现 `Illuminate\Contracts\Mail\Attachable` 接口。此接口要求你的类定义一个 `toMailAttachment` 方法，该方法返回一个 `Illuminate\Mail\Attachment` 实例：

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Mail\Attachable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Mail\Attachment;

class Photo extends Model implements Attachable
{
    /**
     * Get the attachable representation of the model.
     */
    public function toMailAttachment(): Attachment
    {
        return Attachment::fromPath('/path/to/file');
    }
}
```

定义好可附加对象后，在构建电子邮件消息时，你可以从 `attachments` 方法返回该对象的实例：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [$this->photo];
}
```

当然，附件数据可能存储在 Amazon S3 等远程文件存储服务上。因此，Laravel 还允许你从存储在应用程序某个[文件系统磁盘](/docs/{{version}}/filesystem)上的数据生成附件实例：

```php
// Create an attachment from a file on your default disk...
return Attachment::fromStorage($this->path);

// Create an attachment from a file on a specific disk...
return Attachment::fromStorageDisk('backblaze', $this->path);
```

此外，你还可以通过内存中的数据创建附件实例。为此，请向 `fromData` 方法提供一个闭包。该闭包应返回表示附件的原始数据：

```php
return Attachment::fromData(fn () => $this->content, 'Photo Name');
```

Laravel 还提供了其他方法，可用于自定义附件。例如，你可以使用 `as` 和 `withMime` 方法自定义文件的名称和 MIME 类型：

```php
return Attachment::fromPath('/path/to/file')
    ->as('Photo Name')
    ->withMime('image/jpeg');
```

<a name="headers"></a>
### 标头

有时，你可能需要为发出的消息附加额外的标头。例如，你可能需要设置自定义的 `Message-Id` 或其他任意文本标头。

为此，请在你的 mailable 上定义一个 `headers` 方法。`headers` 方法应返回一个 `Illuminate\Mail\Mailables\Headers` 实例。此类接受 `messageId`、`references` 和 `text` 参数。当然，你可以只提供特定消息所需的参数：

```php
use Illuminate\Mail\Mailables\Headers;

/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        messageId: 'custom-message-id@example.com',
        references: ['previous-message@example.com'],
        text: [
            'X-Custom-Header' => 'Custom Value',
        ],
    );
}
```

<a name="tags-and-metadata"></a>
### 标签与元数据

某些第三方电子邮件提供商（例如 Mailgun 和 Postmark）支持消息“标签”和“元数据”，可用于对应用程序发送的电子邮件进行分组和跟踪。你可以通过 `Envelope` 定义向电子邮件消息添加标签和元数据：

```php
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 *
 * @return \Illuminate\Mail\Mailables\Envelope
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        tags: ['shipment'],
        metadata: [
            'order_id' => $this->order->id,
        ],
    );
}
```

如果你的应用程序使用 Mailgun 驱动，可以查阅 Mailgun 的文档，了解有关[标签](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags)和[元数据](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages)的更多信息。同样，也可以查阅 Postmark 文档，了解有关其[标签](https://postmarkapp.com/blog/tags-support-for-smtp)和[元数据](https://postmarkapp.com/support/article/1125-custom-metadata-faq)支持的更多信息。

如果你的应用程序使用 Amazon SES 发送电子邮件，则应使用 `metadata` 方法将 [SES “标签”](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html)附加到消息。

<a name="customizing-the-symfony-message"></a>
### 自定义 Symfony 消息

Laravel 的邮件功能由 Symfony Mailer 提供支持。Laravel 允许你注册自定义回调，这些回调会在发送消息之前以 Symfony Message 实例作为参数被调用。这使你有机会在发送消息之前对其进行深度自定义。为此，请在你的 `Envelope` 定义上定义一个 `using` 参数：

```php
use Illuminate\Mail\Mailables\Envelope;
use Symfony\Component\Mime\Email;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        using: [
            function (Email $message) {
                // ...
            },
        ]
    );
}
```

<a name="markdown-mailables"></a>
## Markdown mailable

Markdown mailable 消息允许你在 mailable 中利用[邮件通知](/docs/{{version}}/notifications#mail-notifications)的预构建模板和组件。由于这些消息使用 Markdown 编写，Laravel 能够为消息渲染美观、响应式的 HTML 模板，同时还会自动生成纯文本版本。

<a name="generating-markdown-mailables"></a>
### 生成 Markdown mailable

要生成带有相应 Markdown 模板的 mailable，你可以使用 `make:mail` Artisan 命令的 `--markdown` 选项：

```shell
php artisan make:mail OrderShipped --markdown=mail.orders.shipped
```

然后，在其 `content` 方法中配置 mailable 的 `Content` 定义时，使用 `markdown` 参数而不是 `view` 参数：

```php
use Illuminate\Mail\Mailables\Content;

/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        markdown: 'mail.orders.shipped',
        with: [
            'url' => $this->orderUrl,
        ],
    );
}
```

<a name="writing-markdown-messages"></a>
### 编写 Markdown 消息

Markdown mailable 结合使用 Blade 组件和 Markdown 语法，使你能够轻松构建邮件消息，同时利用 Laravel 预构建的电子邮件 UI 组件：

```blade
<x-mail::message>
# Order Shipped

Your order has been shipped!

<x-mail::button :url="$url">
View Order
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> 编写 Markdown 电子邮件时，不要使用过多的缩进。根据 Markdown 标准，Markdown 解析器会将缩进的内容渲染为代码块。

> [!WARNING]
> Blade 的 `{{ }}` 回显语句会转义 HTML，但不会转义 Markdown，因此用户提供的数据中的 Markdown 语法（例如链接和图像）将在电子邮件中渲染。要转义链接和图像语法，请在 `AppServiceProvider` 的 `boot` 方法中调用 `Illuminate\Mail\Markdown::withSecuredEncoding()`。

<a name="button-component"></a>
#### 按钮组件

按钮组件渲染一个居中的按钮链接。该组件接受两个参数：`url` 和一个可选的 `color`。支持的颜色为 `primary`、`success` 和 `error`。你可以根据需要向消息中添加任意数量的按钮组件：

```blade
<x-mail::button :url="$url" color="success">
View Order
</x-mail::button>
```

<a name="panel-component"></a>
#### 面板组件

面板组件会在面板中渲染给定的文本块，该面板的背景颜色与消息的其余部分略有不同。这使你可以将注意力吸引到给定的文本块上：

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### 表格组件

表格组件允许你将 Markdown 表格转换为 HTML 表格。该组件接受 Markdown 表格作为其内容。支持使用默认的 Markdown 表格对齐语法设置表格列的对齐方式：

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

你可以将所有 Markdown 邮件组件导出到你自己的应用程序中以便自定义。要导出这些组件，请使用 `vendor:publish` Artisan 命令发布 `laravel-mail` 资源标签：

```shell
php artisan vendor:publish --tag=laravel-mail
```

该命令会将 Markdown 邮件组件发布到 `resources/views/vendor/mail` 目录。`mail` 目录将包含一个 `html` 目录和一个 `text` 目录，每个目录中都包含所有可用组件各自的表示形式。你可以随意以任何方式自定义这些组件。

<a name="customizing-the-css"></a>
#### 自定义 CSS

导出组件后，`resources/views/vendor/mail/html/themes` 目录将包含一个 `default.css` 文件。你可以自定义此文件中的 CSS，你的样式将自动转换为 Markdown 邮件消息的 HTML 表示形式中的内联 CSS 样式。

如果你想为 Laravel 的 Markdown 组件构建一个全新的主题，可以将一个 CSS 文件放在 `html/themes` 目录中。命名并保存你的 CSS 文件后，更新应用程序的 `config/mail.php` 配置文件中的 `theme` 选项，使其与你的新主题名称匹配。

要为单个 mailable 自定义主题，你可以将 mailable 类的 `$theme` 属性设置为发送该 mailable 时应使用的主题名称。

<a name="sending-mail"></a>
## 发送邮件

要发送消息，请使用 `Mail` [门面](/docs/{{version}}/facades)上的 `to` 方法。`to` 方法接受电子邮件地址、用户实例或用户集合。如果你传递的是对象或对象集合，邮件发送器将自动使用它们的 `email` 和 `name` 属性来确定电子邮件的收件人，因此请确保这些属性在你的对象上可用。指定收件人后，你可以将 mailable 类的实例传递给 `send` 方法：

```php
<?php

namespace App\Http\Controllers;

use App\Mail\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Mail;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Ship the order...

        Mail::to($request->user())->send(new OrderShipped($order));

        return redirect('/orders');
    }
}
```

发送消息时，你不仅限于指定“to”收件人。你可以通过链式调用相应的方法，自由设置“to”、“cc”和“bcc”收件人：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->send(new OrderShipped($order));
```

<a name="looping-over-recipients"></a>
#### 遍历收件人

有时，你可能需要通过遍历收件人 / 电子邮件地址数组来向收件人列表发送 mailable。但是，由于 `to` 方法会将电子邮件地址追加到 mailable 的收件人列表中，因此每次循环迭代都会再向所有先前的收件人发送一封电子邮件。因此，你应始终为每个收件人重新创建 mailable 实例：

```php
foreach (['taylor@example.com', 'dries@example.com'] as $recipient) {
    Mail::to($recipient)->send(new OrderShipped($order));
}
```

<a name="sending-mail-via-a-specific-mailer"></a>
#### 通过特定的邮件发送器发送邮件

默认情况下，Laravel 将使用应用程序的 `mail` 配置文件中配置为 `default` 的邮件发送器来发送电子邮件。不过，你可以使用 `mailer` 方法通过特定的邮件发送器配置发送消息：

```php
Mail::mailer('postmark')
    ->to($request->user())
    ->send(new OrderShipped($order));
```

<a name="queueing-mail"></a>
### 将邮件加入队列

<a name="queueing-a-mail-message"></a>
#### 将邮件消息加入队列

由于发送电子邮件消息可能会对应用程序的响应时间产生负面影响，许多开发者选择将电子邮件消息加入队列以便在后台发送。Laravel 通过其内置的[统一队列 API](/docs/{{version}}/queues)使这一切变得简单。要将邮件消息加入队列，请在指定消息的收件人后，使用 `Mail` 门面上的 `queue` 方法：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue(new OrderShipped($order));
```

该方法会自动负责将任务推入队列，以便消息在后台发送。在使用此功能之前，你需要[配置队列](/docs/{{version}}/queues)。

<a name="delayed-message-queueing"></a>
#### 延迟将消息加入队列

如果你希望延迟投递已加入队列的电子邮件消息，可以使用 `later` 方法。`later` 方法的第一个参数接受一个 `DateTime` 实例，用于指示消息应发送的时间：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->later(now()->plus(minutes: 10), new OrderShipped($order));
```

> [!WARNING]
> Amazon SQS 队列服务的最大延迟时间为 15 分钟。

<a name="pushing-to-specific-queues"></a>
#### 推送到特定队列

由于使用 `make:mail` 命令生成的所有 mailable 类都使用了 `Illuminate\Bus\Queueable` trait，你可以在任何 mailable 类实例上调用 `onQueue` 和 `onConnection` 方法，从而为消息指定连接和队列名称：

```php
$message = (new OrderShipped($order))
    ->onConnection('sqs')
    ->onQueue('emails');

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue($message);
```

或者，你可以使用 mailable 类上的 `Connection` 和 `Queue` 属性来指定连接和队列：

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('emails')]
class OrderShipped extends Mailable
{
    // ...
}
```

<a name="queueing-by-default"></a>
#### 默认加入队列

如果你希望某些 mailable 类始终加入队列，可以在该类上实现 `ShouldQueue` 契约。现在，即使在发送邮件时调用 `send` 方法，由于该类实现了契约，mailable 仍会被加入队列：

```php
use Illuminate\Contracts\Queue\ShouldQueue;

class OrderShipped extends Mailable implements ShouldQueue
{
    // ...
}
```

<a name="queued-mailables-and-database-transactions"></a>
#### 已加入队列的 mailable 与数据库事务

当已加入队列的 mailable 在数据库事务内分发时，它们可能会在数据库事务提交之前被队列处理。发生这种情况时，你在数据库事务期间对模型或数据库记录所做的任何更新可能尚未反映在数据库中。此外，在事务内创建的任何模型或数据库记录可能在数据库中尚不存在。如果你的 mailable 依赖于这些模型，则在处理发送已加入队列的 mailable 的任务时可能会发生意外错误。

如果你的队列连接的 `after_commit` 配置选项设置为 `false`，你仍然可以在发送邮件消息时调用 `afterCommit` 方法，以指示某个已加入队列的 mailable 应在所有打开的数据库事务提交后再分发：

```php
Mail::to($request->user())->send(
    (new OrderShipped($order))->afterCommit()
);
```

或者，你可以在 mailable 的构造函数中调用 `afterCommit` 方法：

```php
<?php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> 要了解有关解决这些问题的更多信息，请查阅关于[队列任务与数据库事务](/docs/{{version}}/queues#jobs-and-database-transactions)的文档。

<a name="queued-email-failures"></a>
#### 已加入队列的电子邮件失败

当已加入队列的电子邮件失败时，如果已加入队列的 mailable 类上定义了 `failed` 方法，则会调用该方法。导致已加入队列的电子邮件失败的 `Throwable` 实例将传递给 `failed` 方法：

```php
<?php

namespace App\Mail;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;
use Throwable;

class OrderDelayed extends Mailable implements ShouldQueue
{
    use SerializesModels;

    /**
     * Handle a queued email's failure.
     */
    public function failed(Throwable $exception): void
    {
        // ...
    }
}
```

<a name="rendering-mailables"></a>
## 渲染 mailable

有时，你可能希望捕获 mailable 的 HTML 内容而不发送它。为此，你可以调用 mailable 的 `render` 方法。该方法会以字符串形式返回 mailable 求值后的 HTML 内容：

```php
use App\Mail\InvoicePaid;
use App\Models\Invoice;

$invoice = Invoice::find(1);

return (new InvoicePaid($invoice))->render();
```

<a name="previewing-mailables-in-the-browser"></a>
### 在浏览器中预览 mailable

在设计 mailable 的模板时，像预览普通 Blade 模板一样在浏览器中快速预览渲染后的 mailable 会很方便。因此，Laravel 允许你直接从路由闭包或控制器返回任何 mailable。当返回 mailable 时，它将被渲染并显示在浏览器中，使你无需将其发送到实际的电子邮件地址即可快速预览其设计：

```php
Route::get('/mailable', function () {
    $invoice = App\Models\Invoice::find(1);

    return new App\Mail\InvoicePaid($invoice);
});
```

<a name="localizing-mailables"></a>
## 本地化 mailable

Laravel 允许你使用请求当前区域设置之外的其他区域设置发送 mailable，并且即使邮件被加入队列，也会记住该区域设置。

为此，`Mail` 门面提供了 `locale` 方法用于设置所需的语言。当评估 mailable 的模板时，应用程序将切换到该区域设置，并在评估完成后恢复到之前的区域设置：

```php
Mail::to($request->user())->locale('es')->send(
    new OrderShipped($order)
);
```

<a name="user-preferred-locales"></a>
#### 用户首选区域设置

有时，应用程序会存储每个用户的首选区域设置。通过在一个或多个模型上实现 `HasLocalePreference` 契约，你可以指示 Laravel 在发送邮件时使用此存储的区域设置：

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

实现该接口后，Laravel 在向模型发送 mailable 和通知时将自动使用首选区域设置。因此，使用此接口时无需调用 `locale` 方法：

```php
Mail::to($request->user())->send(new OrderShipped($order));
```

<a name="testing-mailables"></a>
## 测试

<a name="testing-mailable-content"></a>
### 测试 mailable 内容

Laravel 提供了多种用于检查 mailable 结构的方法。此外，Laravel 还提供了多个便捷的方法，用于测试 mailable 是否包含你期望的内容：

```php tab=Pest
use App\Mail\InvoicePaid;
use App\Models\User;

test('mailable content', function () {
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
});
```

```php tab=PHPUnit
use App\Mail\InvoicePaid;
use App\Models\User;

public function test_mailable_content(): void
{
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
}
```

正如你所料，“HTML”断言用于断言 mailable 的 HTML 版本包含给定的字符串，而“text”断言用于断言 mailable 的纯文本版本包含给定的字符串。

<a name="testing-mailable-sending"></a>
### 测试 mailable 发送

我们建议将 mailable 内容的测试与断言某个 mailable 已“发送”给特定用户的测试分开进行。通常，mailable 的内容与你正在测试的代码无关，只需断言 Laravel 已被指示发送某个 mailable 就足够了。

你可以使用 `Mail` 门面的 `fake` 方法阻止邮件被实际发送。调用 `Mail` 门面的 `fake` 方法后，你可以断言已指示将 mailable 发送给用户，甚至可以检查这些 mailable 接收到的数据：

```php tab=Pest
<?php

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;

test('orders can be shipped', function () {
    Mail::fake();

    // Perform order shipping...

    // Assert that no mailables were sent...
    Mail::assertNothingSent();

    // Assert that a mailable was sent...
    Mail::assertSent(OrderShipped::class);

    // Assert a mailable was sent twice...
    Mail::assertSent(OrderShipped::class, 2);

    // Assert a mailable was sent to an email address...
    Mail::assertSent(OrderShipped::class, 'example@laravel.com');

    // Assert a mailable was sent to multiple email addresses...
    Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

    // Assert a mailable was not sent...
    Mail::assertNotSent(AnotherMailable::class);

    // Assert a mailable was sent twice...
    Mail::assertSentTimes(OrderShipped::class, 2);

    // Assert that a mailable was sent exactly once...
    Mail::assertSentOnce(OrderShipped::class);

    // Assert 3 total mailables were sent...
    Mail::assertSentCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Mail::fake();

        // Perform order shipping...

        // Assert that no mailables were sent...
        Mail::assertNothingSent();

        // Assert that a mailable was sent...
        Mail::assertSent(OrderShipped::class);

        // Assert a mailable was sent twice...
        Mail::assertSent(OrderShipped::class, 2);

        // Assert a mailable was sent to an email address...
        Mail::assertSent(OrderShipped::class, 'example@laravel.com');

        // Assert a mailable was sent to multiple email addresses...
        Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

        // Assert a mailable was not sent...
        Mail::assertNotSent(AnotherMailable::class);

        // Assert a mailable was sent twice...
        Mail::assertSentTimes(OrderShipped::class, 2);

        // Assert that a mailable was sent exactly once...
        Mail::assertSentOnce(OrderShipped::class);

        // Assert 3 total mailables were sent...
        Mail::assertSentCount(3);
    }
}
```

如果你正在将 mailable 加入队列以便在后台投递，则应使用 `assertQueued` 方法而不是 `assertSent`：

```php
Mail::assertQueued(OrderShipped::class);
Mail::assertQueuedOnce(OrderShipped::class);
Mail::assertNotQueued(OrderShipped::class);
Mail::assertNothingQueued();
Mail::assertQueuedCount(3);
```

你还可以使用 `assertOutgoingCount` 方法断言已发送或已加入队列的 mailable 总数：

```php
Mail::assertOutgoingCount(3);
```

你可以向 `assertSent`、`assertNotSent`、`assertQueued` 或 `assertNotQueued` 方法传递一个闭包，以断言发送了通过给定“真值测试”的 mailable。如果至少发送了一个通过给定真值测试的 mailable，则该断言成功：

```php
Mail::assertSent(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

调用 `Mail` 门面的断言方法时，所提供的闭包接受的 mailable 实例提供了若干用于检查该 mailable 的有用方法：

```php
Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($user) {
    return $mail->hasTo($user->email) &&
           $mail->hasCc('...') &&
           $mail->hasBcc('...') &&
           $mail->hasReplyTo('...') &&
           $mail->hasFrom('...') &&
           $mail->hasSubject('...') &&
           $mail->hasMetadata('order_id', $mail->order->id) &&
           $mail->usesMailer('ses');
});
```

mailable 实例还包含若干用于检查 mailable 上附件的有用方法：

```php
use Illuminate\Mail\Mailables\Attachment;

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromStorageDisk('s3', '/path/to/file')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($pdfData) {
    return $mail->hasAttachment(
        Attachment::fromData(fn () => $pdfData, 'name.pdf')
    );
});
```

你可能已经注意到，有两个方法用于断言邮件未发送：`assertNotSent` 和 `assertNotQueued`。有时你可能希望断言没有邮件被发送**或**加入队列。为此，你可以使用 `assertNothingOutgoing` 和 `assertNotOutgoing` 方法：

```php
Mail::assertNothingOutgoing();

Mail::assertNotOutgoing(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

<a name="mail-and-local-development"></a>
## 邮件与本地开发

开发发送电子邮件的应用程序时，你可能不希望实际向真实的电子邮件地址发送邮件。Laravel 提供了多种在本地开发期间“禁用”实际发送电子邮件的方法。

<a name="log-driver"></a>
#### 日志驱动程序

`log` 邮件驱动程序不会发送你的电子邮件，而是将所有电子邮件消息写入日志文件以供检查。通常，此驱动程序仅在本地开发期间使用。要了解有关按环境配置应用程序的更多信息，请查阅[配置文档](/docs/{{version}}/configuration#environment-configuration)。

<a name="mailtrap"></a>
#### HELO / Mailtrap 邮件沙箱 / Mailpit

或者，你可以使用 [HELO](https://usehelo.com) 或 [Mailtrap 邮件沙箱](https://mailtrap.io/email-sandbox/)这样的服务，并使用 `smtp` 驱动程序将电子邮件消息发送到“虚拟”邮箱，你可以在真实的电子邮件客户端中查看这些消息。这种方法的优点是允许你在 Mailtrap 邮件沙箱的消息查看器中实际检查最终的电子邮件。

如果你使用 [Laravel Sail](/docs/{{version}}/sail)，可以使用 [Mailpit](https://github.com/axllent/mailpit) 预览消息。当 Sail 运行时，你可以通过 `http://localhost:8025` 访问 Mailpit 界面。

<a name="using-a-global-to-address"></a>
#### 使用全局 `to` 地址

最后，你可以通过调用 `Mail` 门面提供的 `alwaysTo` 方法指定一个全局“to”地址。通常，该方法应从应用程序的某个服务提供者的 `boot` 方法中调用：

```php
use Illuminate\Support\Facades\Mail;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    if ($this->app->environment('local')) {
        Mail::alwaysTo('taylor@example.com');
    }
}
```

使用 `alwaysTo` 方法时，邮件消息上的任何额外“cc”或“bcc”地址都将被移除。

<a name="events"></a>
## 事件

Laravel 在发送邮件消息时分发两个事件。`MessageSending` 事件在消息发送之前分发，`MessageSent` 事件在消息发送之后分发。请记住，这些事件是在邮件*发送*时分发，而不是在邮件加入队列时分发。你可以在应用程序中为这些事件创建[事件监听器](/docs/{{version}}/events)：

```php
use Illuminate\Mail\Events\MessageSending;
// use Illuminate\Mail\Events\MessageSent;

class LogMessage
{
    /**
     * Handle the event.
     */
    public function handle(MessageSending $event): void
    {
        // ...
    }
}
```

<a name="custom-transports"></a>
## 自定义传输

Laravel 包含了多种邮件传输；不过，你可能希望编写自己的传输，以便通过 Laravel 默认不支持的其他服务投递电子邮件。要开始使用，请定义一个继承 `Symfony\Component\Mailer\Transport\AbstractTransport` 的类。然后，在你的传输上实现 `doSend` 和 `__toString` 方法：

```php
<?php

namespace App\Mail;

use MailchimpTransactional\ApiClient;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;
use Symfony\Component\Mime\Address;
use Symfony\Component\Mime\MessageConverter;

class MailchimpTransport extends AbstractTransport
{
    /**
     * Create a new Mailchimp transport instance.
     */
    public function __construct(
        protected ApiClient $client,
    ) {
        parent::__construct();
    }

    /**
     * {@inheritDoc}
     */
    protected function doSend(SentMessage $message): void
    {
        $email = MessageConverter::toEmail($message->getOriginalMessage());

        $this->client->messages->send(['message' => [
            'from_email' => $email->getFrom(),
            'to' => collect($email->getTo())->map(function (Address $email) {
                return ['email' => $email->getAddress(), 'type' => 'to'];
            })->all(),
            'subject' => $email->getSubject(),
            'text' => $email->getTextBody(),
        ]]);
    }

    /**
     * Get the string representation of the transport.
     */
    public function __toString(): string
    {
        return 'mailchimp';
    }
}
```

定义好自定义传输后，你可以通过 `Mail` 门面提供的 `extend` 方法将其注册。通常，这应在应用程序 `AppServiceProvider` 的 `boot` 方法中完成。传给 `extend` 方法的闭包会收到一个 `$config` 参数。该参数包含应用程序的 `config/mail.php` 配置文件中为该邮件发送器定义的配置数组：

```php
use App\Mail\MailchimpTransport;
use Illuminate\Support\Facades\Mail;
use MailchimpTransactional\ApiClient;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('mailchimp', function (array $config = []) {
        $client = new ApiClient;

        $client->setApiKey($config['key']);

        return new MailchimpTransport($client);
    });
}
```

定义并注册好自定义传输后，你可以在应用程序的 `config/mail.php` 配置文件中创建一个使用新传输的邮件发送器定义：

```php
'mailchimp' => [
    'transport' => 'mailchimp',
    'key' => env('MAILCHIMP_API_KEY'),
    // ...
],
```

<a name="additional-symfony-transports"></a>
### 额外的 Symfony 传输

Laravel 包含对某些现有的由 Symfony 维护的邮件传输（例如 Mailgun 和 Postmark）的支持。不过，你可能希望扩展 Laravel，使其支持其他由 Symfony 维护的传输。为此，你可以通过 Composer 引入必要的 Symfony 邮件发送器，并将该传输注册到 Laravel。例如，你可以安装并注册“Brevo”（原“Sendinblue”）Symfony 邮件发送器：

```shell
composer require symfony/brevo-mailer symfony/http-client
```

安装 Brevo 邮件发送器包后，你可以将 Brevo API 凭证的条目添加到应用程序的 `services` 配置文件中：

```php
'brevo' => [
    'key' => env('BREVO_API_KEY'),
],
```

接下来，你可以使用 `Mail` 门面的 `extend` 方法将该传输注册到 Laravel。通常，这应在服务提供者的 `boot` 方法中完成：

```php
use Illuminate\Support\Facades\Mail;
use Symfony\Component\Mailer\Bridge\Brevo\Transport\BrevoTransportFactory;
use Symfony\Component\Mailer\Transport\Dsn;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('brevo', function () {
        return (new BrevoTransportFactory)->create(
            new Dsn(
                'brevo+api',
                'default',
                config('services.brevo.key')
            )
        );
    });
}
```

注册好传输后，你可以在应用程序的 `config/mail.php` 配置文件中创建一个使用新传输的邮件发送器定义：

```php
'brevo' => [
    'transport' => 'brevo',
    // ...
],
```
