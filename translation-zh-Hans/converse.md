# Laravel Converse

- [简介](#introduction)
- [安装](#installation)
- [配置](#configuration)
    - [Webhooks](#webhooks)
    - [队列](#queues)
    - [速率限制](#rate-limits)
    - [数据库、缓存与存储](#database-and-cache)
- [平台](#platforms)
    - [Slack](#slack)
    - [Telegram](#telegram)
    - [GitHub](#github)
    - [Microsoft Teams](#microsoft-teams)
- [定义机器人](#defining-bots)
    - [在终端中聊天](#chatting-from-the-terminal)
    - [消息防抖](#debouncing-messages)
    - [中间件](#middleware)
- [AI 智能体](#ai-agents)
    - [智能体机器人](#agent-bots)
    - [智能体工具](#agent-tools)
    - [工具审批](#tool-approvals)
    - [定时轮次](#scheduled-turns)
    - [向智能体发送提示](#prompting-agents)
- [处理器](#handlers)
    - [创建处理器](#creating-handlers)
    - [机器人事件](#bot-events)
    - [关联平台账户](#linking-platform-accounts)
    - [订阅](#subscriptions)
    - [批处理消息](#batched-messages)
    - [组合使用智能体与处理器](#combining-agents-and-handlers)
- [线程](#threads)
    - [发送消息](#sending-messages)
    - [编辑、删除与表情回应](#editing-deleting-and-reacting)
    - [输入指示器](#typing-indicators)
    - [线程元数据](#thread-metadata)
    - [消息历史](#message-history)
    - [频道与私信](#channels-and-direct-messages)
    - [能力](#capabilities)
- [卡片](#cards)
    - [处理按钮点击](#handling-button-clicks)
    - [菜单](#menus)
    - [链接按钮](#link-buttons)
    - [原始平台载荷](#raw-platform-payloads)
- [附件](#attachments)
- [网页聊天](#web-chat)
    - [渲染聊天界面](#rendering-the-chat)
    - [运行网页轮次](#running-web-turns)
    - [分页加载消息](#paginating-messages)
    - [发起新线程](#starting-new-threads)
    - [从浏览器发送消息](#sending-messages-from-the-browser)
    - [从浏览器发送文件](#sending-files-from-the-browser)
    - [在浏览器中审批工具](#approving-tools-in-the-browser)
    - [对聊天添加表情回应](#reacting-to-the-chat)
    - [处理错误](#handling-errors)
    - [识别网页用户](#identifying-web-users)
    - [允许访客](#allowing-guests)
    - [构建自己的聊天界面](#building-your-own-chat)
- [自定义驱动程序](#custom-drivers)
- [修剪线程](#pruning-threads)
- [测试](#testing)
    - [测试网页聊天](#testing-web-chats)

<a name="introduction"></a>
## 简介

[Laravel Converse](https://github.com/laravel/converse) 为你提供了一套统一的 API，用于构建可在 Slack、Telegram、GitHub、Microsoft Teams 以及你自己应用程序的网页之间通信的聊天机器人。你只需编写一次机器人，Converse 就会处理每个平台的 webhook、线程和消息格式。

例如，你可以构建一个支持机器人，在团队 Slack 频道中回答问题、回复新的 GitHub issue，并在应用程序的帮助页面上与客户聊天。Converse 还与 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 集成，因此 AI 智能体可以回答机器人的消息，而 Converse 负责管理会话记忆、输入指示器、[工具](#agent-tools)和[工具审批](#tool-approvals)。

如果你要从零开始一个新的智能体项目，请查看 [Agent Kit](/docs/{{version}}/agent-kit)，它已经预配置了 Converse 和 AI SDK。

<a name="installation"></a>
## 安装

Converse 需要 PHP 8.4 或更高版本。你可以使用 Composer 将其安装到应用程序中：

```shell
composer require laravel/converse
```

接下来，运行 `converse:install` Artisan 命令：

```shell
php artisan converse:install
```

该命令会发布 `config/converse.php`、`routes/bot.php` 以及 Converse 和 AI SDK 的迁移文件。它还会在 `app/Ai/Agents` 中生成一个 `Assistant` 智能体，将其注册为 `assistant` 机器人，并询问是否运行数据库迁移。

在安装过程中，该命令会询问你是否打算构建网页聊天。回答“是”会在 `web` 连接上注册 `assistant` 机器人；如果你使用的是 Vue 或 React 的 Inertia 应用程序，还会搭建 [网页聊天指南](#web-chat)中描述的聊天页面。回答“否”则会让 `assistant` 暂时没有任何平台连接，直到你在 `routes/bot.php` 中添加它们。你可以传入 `--without-web` 跳过此提示。

`Assistant` 智能体使用 AI SDK 的默认服务提供者，因此请将其凭据（例如 `OPENAI_API_KEY`）添加到 `.env` 中。要配置其他服务提供者，请查看 [AI SDK 配置指南](/docs/{{version}}/ai-sdk#configuration)。

安装 Converse 后，你可以直接在终端中使用 `php artisan converse:chat assistant` 测试 `assistant` 机器人。要了解有关终端聊天选项的更多信息，请查看[在终端中聊天](#chatting-from-the-terminal)。

> [!WARNING]
> Converse 会在你的队列上处理来自聊天平台和网页聊天的消息，因此你的机器人只会在[队列 worker](/docs/{{version}}/queues#running-the-queue-worker)运行时才会回复。

<a name="configuration"></a>
## 配置

Converse 将其设置保存在 `config/converse.php` 中。其 `connections` 数组将每个驱动程序与单个平台账户的凭据配对，并且初始为每个受支持的平台都提供一个连接：

```php
'connections' => [
    'slack' => [
        'driver' => 'slack',
        'bot_token' => env('SLACK_BOT_TOKEN'),
        'webhook_secret' => env('SLACK_WEBHOOK_SECRET'),
    ],

    'telegram' => [
        'driver' => 'telegram',
        'bot_token' => env('TELEGRAM_BOT_TOKEN'),
        'bot_username' => env('TELEGRAM_BOT_USERNAME'),
        'webhook_secret' => env('TELEGRAM_WEBHOOK_SECRET'),
    ],

    'github' => [
        'driver' => 'github',
        'app_id' => env('GITHUB_APP_ID'),
        'private_key' => env('GITHUB_PRIVATE_KEY'),
        'webhook_secret' => env('GITHUB_WEBHOOK_SECRET'),
    ],

    'teams' => [
        'driver' => 'teams',
        'client_id' => env('TEAMS_CLIENT_ID'),
        'client_secret' => env('TEAMS_CLIENT_SECRET'),
        'tenant_id' => env('TEAMS_TENANT_ID'),
    ],

    'web' => [
        'driver' => 'web',
        // ...
    ],
],
```

由于每个连接代表一个账户，你可以使用同一个驱动程序定义多个连接，例如为不同的 Slack 工作区定义两个 Slack 连接。要了解 `web` 连接的选项，请查看[运行网页轮次](#running-web-turns)。

<a name="webhooks"></a>
### Webhooks

每个机器人在此 URL 接收其连接的 webhook：

```text
{APP_URL}/converse/{bot}/{connection}
```

例如，名为 `support` 的机器人在 `/converse/support/slack` 接收 Slack webhook。Converse 会立即验证并确认每个传入的 webhook，然后在你的队列上处理该事件。

机器人仅接受在 `routes/bot.php` 中[注册到该机器人](#defining-bots)的连接所发送的 webhook。对于发送到任何未注册连接的 webhook（包括平台的验证请求），Converse 都会返回 `404` 状态码。请在配置平台之前先将机器人注册到其连接上。

<a name="queues"></a>
### 队列

除非你使用 `CONVERSE_QUEUE_CONNECTION` 和 `CONVERSE_QUEUE_NAME` 覆盖，否则 Converse 使用应用程序的默认队列连接和队列名称：

```ini
CONVERSE_QUEUE_CONNECTION=redis
CONVERSE_QUEUE_NAME=converse
```

回答机器人消息的队列任务默认在 60 秒后超时。如果你的智能体调用了多个较慢的工具，请使用 `CONVERSE_TURN_TIMEOUT` 提高限制，并确保队列连接的 [`retry_after`](/docs/{{version}}/queues#job-expiration) 值高于该超时时间：

```ini
CONVERSE_TURN_TIMEOUT=180
```

该超时时间同样适用于网页聊天轮次，详见[运行网页轮次](#running-web-turns)。

<a name="rate-limits"></a>
### 速率限制

当 Slack、Telegram、GitHub 或 Microsoft Teams 对 API 请求进行速率限制时，Converse 会等待平台要求的时长后再重试。对于较短的等待（默认最多 5 秒），Converse 会暂停任务并就地重试该请求。你可以通过在 `config/converse.php` 的 `turns` 数组中添加 `rate_limit_wait` 来调整该阈值：

```php
'turns' => [
    // ...
    'rate_limit_wait' => 10,
],
```

对于较长的等待，Converse 会将任务释放回[队列](#queues)，以便在等待期结束后再次运行；它也会将被速率限制的操作、表情回应和命令释放回队列。每个任务默认最多尝试 3 次，你可以通过 `turns` 数组中的 `max_attempts` 进行更改。尝试次数用尽后，Converse 会放弃该轮次，且不发送失败消息。由于 `sync`、`deferred` 和 `background` 队列驱动程序无法延迟任务，在这些驱动程序上遭遇速率限制的任务会立即失败，Converse 将在下一条消息到达时重新处理其消息。

重试的处理器会从头开始运行，因此它会重新发送在遇到速率限制之前已发送的任何消息。对于智能体机器人，Converse 会缓存已完成的回复，并在下一次尝试时直接发送，而不会再次提示智能体，除非在此期间有新的消息到达。

在轮次之外（例如在你自己的队列任务中），遭遇速率限制的请求会抛出 `RateLimitedException`。调用其 `retryAfter` 方法可获取需要等待的秒数：

```php
use Laravel\Converse\Exceptions\RateLimitedException;

try {
    $thread->send('Your deployment finished.');
} catch (RateLimitedException $exception) {
    $this->release($exception->retryAfter());
}
```

<a name="database-and-cache"></a>
### 数据库、缓存与存储

Converse 将线程和消息存储在应用程序的默认数据库连接上，并使用默认缓存存储来在机器人回答线程时锁定该线程。缓存存储必须支持[原子锁](/docs/{{version}}/cache#atomic-locks)，并且如果你跨多台服务器运行队列 worker，则每个 worker 都必须共享相同的缓存存储。设置 `CONVERSE_DB_CONNECTION` 和 `CONVERSE_CACHE_STORE` 以选择不同的数据库连接或缓存存储：

```ini
CONVERSE_DB_CONNECTION=pgsql
CONVERSE_CACHE_STORE=redis
```

Converse 将[用户发送的文件](#attachments)保存到应用程序的默认文件系统磁盘。由于队列 worker 在处理消息时会存储每个文件，而 Web 服务器之后可能会将其提供给浏览器，因此这两个进程必须能够访问同一个磁盘。当队列 worker 与 Web 服务器运行在不同服务器上时（例如在 [Laravel Cloud](https://cloud.laravel.com) 上），请将附件存储在对象存储（例如 S3 存储桶）中。

<a name="platforms"></a>
## 平台

Converse 自带 Slack、Telegram、GitHub 和 Microsoft Teams 的驱动。每个平台都需要自己的凭据，并将 webhook 发送到公共 HTTPS URL，例如你的 [Laravel Cloud](https://cloud.laravel.com) 域名，或来自 [Laravel Herd](https://herd.laravel.com)、[Expose](https://expose.dev) 或 [Ngrok](https://ngrok.com/) 的隧道。

运行 `converse:setup` Artisan 命令来连接平台，并将其凭据写入本地 `.env` 文件。如果 webhook URL 指向已部署的环境，请将这些变量也复制到你的生产环境。你可以在 URL 发生变化时重新运行 `converse:setup`，并在多个机器人共享一个连接时传入 `--bot`。

<a name="slack"></a>
### Slack

连接 Slack 机器人最快的方式是 `converse:setup`。请确保你已先在 [`slack` 连接上注册机器人](#webhooks)，然后运行：

```shell
php artisan converse:setup slack
```

该命令使用应用配置令牌创建 Slack App，你可以在 [api.slack.com/apps](https://api.slack.com/apps) 的 **Your App Configuration Tokens** 下生成该令牌。Converse 不会保存该令牌。在你安装应用并粘贴其机器人令牌后，该命令会将 `SLACK_BOT_TOKEN` 和 `SLACK_WEBHOOK_SECRET` 写入 `.env`，并将应用指向你的 webhook URL，Slack 会立即对其进行验证。

<a name="configuring-slack-manually"></a>
#### 手动配置 Slack

如果你更愿意自己创建 Slack App，请确保你的应用程序可通过公共 HTTPS URL 访问，并且已先将机器人[注册到 `slack` 连接](#webhooks)，因为 Slack 会在你创建应用后立即发送验证请求。在本地开发时，请使用隧道（例如 [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)、[Expose](https://expose.dev) 或 [Ngrok](https://ngrok.com/)）公开你的应用程序。

打开 [api.slack.com/apps](https://api.slack.com/apps)，点击 **Create New App**，选择 **From a manifest**，然后选择你的工作区。粘贴下面的清单，将 `support` 替换为你的机器人名称，并将每个 URL 替换为机器人的 [webhook URL](#webhooks)：

```json
{
    "display_information": {
        "name": "support"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "support",
            "always_online": true
        },
        "agent_view": {
            "agent_description": "Answers questions from the support team."
        },
        "slash_commands": [
            {
                "command": "/support",
                "url": "https://example.com/converse/support/slack",
                "description": "Talk to the support bot",
                "should_escape": false
            }
        ]
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "assistant:write",
                "channels:history",
                "channels:read",
                "chat:write",
                "chat:write.public",
                "commands",
                "files:read",
                "files:write",
                "groups:history",
                "groups:read",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "reactions:read",
                "reactions:write",
                "users:read"
            ]
        },
        "pkce_enabled": false
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://example.com/converse/support/slack",
            "bot_events": [
                "app_mention",
                "message.channels",
                "message.groups",
                "message.im",
                "message.mpim",
                "reaction_added",
                "reaction_removed"
            ]
        },
        "interactivity": {
            "is_enabled": true,
            "request_url": "https://example.com/converse/support/slack"
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false,
        "is_mcp_enabled": false
    }
}
```

创建 Slack App 后，Slack 会警告请求 URL 尚未验证。这是预期之内的，因为在你配置签名密钥之前，Converse 会拒绝 Slack 的验证请求。

在工作区中安装 Slack App，然后从 **Install App** 复制“Bot User OAuth Token”，从 **Basic Information** 复制“Signing Secret”，并将它们放入你的环境变量：

```ini
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_WEBHOOK_SECRET=your-signing-secret
```

重新部署你的应用程序，然后在 **App Manifest** 页面的警告中点击 **Click here to verify**。Slack 会重新发送验证挑战，Converse 将确认该端点。

接下来，在每个频道中发送 `/invite @support`，将机器人邀请到它应读取的所有频道。机器人无需邀请即可接收私信。每当你更改 Slack App 的作用域时，都需要在工作区中重新安装该应用。

只有当机器人的[处理器](#creating-handlers)实现了 `HandlesCommands` 时，它才会响应清单中的 `/support` 斜杠命令，因为智能体机器人本身不会响应斜杠命令。如果你不需要斜杠命令，请从清单中删除 `slash_commands` 块。

<a name="telegram"></a>
### Telegram

连接 Telegram 机器人最快的方式是 `converse:setup`。请确保你已先在 [`telegram` 连接上注册机器人](#webhooks)，然后运行：

```shell
php artisan converse:setup telegram
```

该命令会引导你通过 [@BotFather](https://t.me/botfather) 创建机器人，将 `TELEGRAM_BOT_TOKEN`、`TELEGRAM_BOT_USERNAME` 和 `TELEGRAM_WEBHOOK_SECRET` 写入 `.env`，并将机器人的 webhook URL 注册到 Telegram。

<a name="configuring-telegram-manually"></a>
#### 手动配置 Telegram

如果你更愿意自己配置机器人，请向 [@BotFather](https://t.me/botfather) 发送 `/newbot`。将机器人的令牌、不带 `@` 的用户名以及一个随机的 webhook 密钥添加到 `.env`。Telegram 允许密钥中包含字母、数字、下划线和连字符：

```ini
TELEGRAM_BOT_TOKEN=123456789:your-bot-token
TELEGRAM_BOT_USERNAME=support_bot
TELEGRAM_WEBHOOK_SECRET=your-random-secret
```

接下来，将机器人的 webhook URL 和密钥注册到 Telegram，替换你的机器人令牌、webhook URL 和密钥：

```shell
curl -X POST "https://api.telegram.org/bot<your-bot-token>/setWebhook" \
    -d "url=https://example.com/converse/support/telegram" \
    -d "secret_token=<your-webhook-secret>" \
    -d "allowed_updates=[\"message\",\"edited_message\",\"channel_post\",\"edited_channel_post\",\"callback_query\",\"message_reaction\"]"
```

默认情况下，Telegram 的隐私模式会将机器人限制为仅接收直接针对它的群组消息，例如命令和对机器人的回复。要接收群组中的每一条消息，请向 BotFather 发送 `/setprivacy`，选择“Disable”，然后将机器人从每个群组中移除并重新添加。Telegram 也只会将表情回应事件投递给作为群组管理员的机器人。

在 Telegram 上，每个聊天都是一个频道。在启用话题的群组中，每个话题都有自己的线程。否则，整个聊天就是一个线程。

<a name="github"></a>
### GitHub

在 GitHub 上，仓库是频道，每个 issue 或 pull request 是线程，每条评论是消息。你的机器人以 GitHub App 的身份发表评论。

连接 GitHub 机器人最快的方式是 `converse:setup`。请确保你已先在 [`github` 连接上注册机器人](#webhooks)，然后运行：

```shell
php artisan converse:setup github
```

该命令会打开一个 GitHub 页面，其中已预填你的机器人所需的权限、事件和 webhook URL。在 GitHub 上确认后，该命令会将 `GITHUB_APP_ID`、`GITHUB_PRIVATE_KEY`、`GITHUB_WEBHOOK_SECRET`、`GITHUB_CLIENT_ID` 和 `GITHUB_CLIENT_SECRET` 写入 `.env`，并打印安装应用的链接。

<a name="configuring-github-manually"></a>
#### 手动配置 GitHub

如果你更愿意自己创建 GitHub App，请打开你的用户或组织的 **Settings > Developer settings > GitHub Apps**，点击 **New GitHub App**，然后配置以下设置：

<div class="content-list" markdown="1">

- **Webhook URL**：机器人的 [webhook URL](#webhooks)，例如 `https://example.com/converse/support/github`。
- **Webhook secret**：一个随机字符串，Converse 用它来验证每个 webhook。
- **Repository permissions**：**Issues** 和 **Pull requests** 为“Read and write”，**Metadata** 为“Read-only”。
- **Subscribe to events**：**Issues**、**Issue comment**、**Pull request** 和 **Pull request review comment**。
- **Where can this GitHub App be installed?**：如果该应用需要服务于你自己账户以外的账户，请选择“Any account”。

</div>

创建应用后，复制其“App ID”并点击 **Generate a private key**。将应用安装到你的机器人所服务的仓库，然后将 App ID、私钥和 webhook 密钥添加到 `.env`。用双引号包裹私钥，使其可以跨多行，或者传入一个指向密钥文件的 `file://` URL：

```ini
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=your-random-secret
GITHUB_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

# Or...
GITHUB_PRIVATE_KEY=file:///path/to/your-app.private-key.pem
```

对于托管在 GitHub Enterprise Server 上的仓库，请在 `config/converse.php` 的 `github` 连接中添加一个 `base_url` 选项，值为你的实例的 API URL：

```php
'github' => [
    'driver' => 'github',
    // ...
    'base_url' => 'https://github.example.com/api/v3',
],
```

<a name="github-platform-differences"></a>
#### GitHub 平台差异

issue 或 pull request 的正文是其线程中的第一条消息。pull request 的 **Files changed** 标签页上的评论会形成单独的线程，因此机器人的回复会显示在它所回答的审查评论下方。Converse 将 `@{slug}` 和 `@{slug}[bot]` 都视为提及，其中 `{slug}` 是你的 GitHub App 的 slug。

GitHub 将评论渲染为 GitHub Flavored Markdown。Converse 会将普通字符串作为字面文本发布，因此 Markdown 字符会被转义，`@` 用户名也不会通知任何人。要格式化评论或提及用户，请发送 [`Markdown` 实例](#sending-messages)。Converse 还会将[卡片](#cards)渲染为 Markdown，把链接按钮转换为链接，把其他控件转换为粗体标签。

由于 GitHub 不支持交互式按钮，[工具审批](#tool-approvals)请求会要求用户回复诸如 `approve` 或 `reject` 之类的词语。回复可以提及机器人，例如 `@support approve`。

在 GitHub 上，事件的 [user](#bot-events) 的 `id` 方法返回作者的 GitHub 登录名，例如 `taylorotwell`。

你的机器人可以添加和移除 GitHub 支持的八种表情回应，它们对应以下 `Emoji` 枚举项：`ThumbsUp`、`ThumbsDown`、`Laugh`、`Thinking`、`Heart`、`Party`、`Rocket` 和 `Eyes`。GitHub 不会向你的机器人投递表情回应事件，并且虽然机器人可以编辑 issue 或 pull request 的正文，但它无法删除正文。要查看 GitHub 还支持哪些其他功能，请查看[能力](#capabilities)表。

<a name="microsoft-teams"></a>
### Microsoft Teams

在 Microsoft Teams 上，与机器人的个人聊天是私信，群聊则是只有一个线程的频道。在 Teams 频道中，每条帖子及其回复构成一个线程，因此你的机器人会在提及它的回复链中进行回答。

连接 Teams 机器人最快的方式是 `converse:setup`。请确保你已先在 [`teams` 连接上注册机器人](#webhooks)，然后运行：

```shell
php artisan converse:setup teams
```

你需要一个可以上传自定义 Teams 应用的 Microsoft 365 账户。该命令无法为你设置机器人的消息传递端点，因此它会显示你的 webhook URL，并引导你在 [Teams 开发者门户](https://dev.teams.microsoft.com/bots)中创建机器人。粘贴机器人 ID、客户端密钥和租户 ID 后，该命令会使用 Microsoft Entra 校验它们，并将 `TEAMS_CLIENT_ID`、`TEAMS_CLIENT_SECRET` 和 `TEAMS_TENANT_ID` 写入 `.env`。

<a name="configuring-microsoft-teams-manually"></a>
#### 手动配置 Microsoft Teams

如果你更愿意自己配置机器人，请在 [Teams 开发者门户](https://dev.teams.microsoft.com/bots)中打开 **Tools > Bot management**，然后创建一个新机器人。在 **Configure** 下选择 **HTTPS endpoint**，并输入机器人的 [webhook URL](#webhooks)，例如 `https://example.com/converse/support/teams`。在 **Client secrets** 下添加一个密钥并复制其值。然后将机器人 ID、该密钥以及你的 Microsoft Entra 租户 ID 添加到 `.env`：

```ini
TEAMS_CLIENT_ID=00000000-0000-0000-0000-000000000000
TEAMS_CLIENT_SECRET=your-client-secret
TEAMS_TENANT_ID=00000000-0000-0000-0000-000000000000
```

要向机器人发送消息，请在开发者门户的 **Apps > App features > Bot** 下将其添加到 Teams 应用，并选择 **Preview in Teams**。

> [!WARNING]
> 当 `TEAMS_TENANT_ID` 为空时，机器人是多租户的，会接受任何安装了它的 Microsoft 365 组织发来的消息。设置租户 ID 可将机器人限制在你自己的组织内。

<a name="microsoft-teams-platform-differences"></a>
#### Microsoft Teams 平台差异

默认情况下，Teams 只会向你的机器人发送提及它的频道消息和群组聊天消息。Converse 会从消息文本中移除对机器人自身的提及，并将对其他人的提及转换为 `@Name`。

在 Teams 上，事件的 [user](#bot-events) 的 `id` 方法返回该人员的 Microsoft Entra 对象 ID；当 Teams 不发送时，则返回其 Teams 用户 ID。Converse 会将普通字符串作为纯文本发布。要格式化消息或提及用户，请发送 [`Markdown` 实例](#sending-messages)。

Converse 将[卡片](#cards)渲染为自适应卡片，因此按钮、菜单和[工具审批](#tool-approvals)的工作方式与 Slack 上相同。Teams 机器人无法添加表情回应或发送临时消息，并且 Converse 不会下载用户在 Teams 上发送的文件。要查看 Teams 还支持哪些其他功能，请查看[能力](#capabilities)表。

<a name="github-installation-tokens"></a>
#### GitHub 安装令牌

有时其他 GitHub 客户端（例如 GitHub 的 MCP 服务器）应当充当你的机器人。你无需自己签发 GitHub App 令牌，而是可以使用 `installationToken` 方法向 GitHub 驱动请求安装访问令牌。由于 `Converse::connection` 可能返回任意驱动，请在调用前检查它是否为 `GithubDriver`：

```php
use Laravel\Converse\Drivers\Github\GithubDriver;
use Laravel\Converse\Facades\Converse;

$github = Converse::connection('github');

if ($github instanceof GithubDriver) {
    $token = $github->installationToken('laravel/converse');
}
```

默认情况下，该令牌只能访问你指定的仓库，因此可以安全地交给智能体的工具使用。如果客户端需要访问你的 GitHub App 安装所服务的所有仓库，请将 `scoped` 参数设置为 `false`。此时 Converse 会返回它用于自身 GitHub 请求的同一个令牌：

```php
$token = $github->installationToken('laravel/converse', scoped: false);
```

GitHub 安装令牌在一小时后过期。Converse 会缓存每个令牌并在其过期前替换，因此每次需要令牌时，你都应该调用 `installationToken`，而不是自己存储该值。

<a name="defining-bots"></a>
## 定义机器人

你可以使用 `Converse` 门面在 `routes/bot.php` 中注册机器人。运行 `converse:install` 已经在那里注册了 `assistant` 机器人：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
    ]);
```

每个机器人都有一个名称、一个或多个[连接](#configuration)，以及一个用于回答传入消息的 AI 智能体或处理器：

<div class="content-list" markdown="1">

- **智能体机器人**使用 [AI 智能体](#ai-agents)回答问题，并通过 `Converse::agent` 注册。对于开放式对话（例如回答支持问题），请选择智能体机器人。
- **处理器机器人**使用你编写的 PHP [处理器](#handlers)类来回答问题，并通过 `Converse::bot` 注册。对于可预测的命令和工作流，例如当有人输入 `/deploy` 时运行部署，请选择处理器机器人。

</div>

智能体机器人也可以与处理器配合处理特定事件，例如斜杠命令。要了解它们如何协同工作，请查看[组合使用智能体与处理器](#combining-agents-and-handlers)。

使用 `php artisan make:bot SupportAgent --agent` 生成智能体，或使用 `php artisan make:bot DeployBot` 生成处理器。要了解如何自定义各个类，请查看[智能体机器人](#agent-bots)和[创建处理器](#creating-handlers)。在 `routes/bot.php` 中注册它们时，使用 `connection` 指定一个或多个连接名称，或使用 `connections` 指定数组：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\DeployBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram');

Converse::bot('deploy', DeployBot::class)
    ->connection('slack');
```

机器人每次回答线程中的新消息称为一个“轮次”。Converse 同一时间在每个线程中最多运行一个轮次。

要查看每个已注册的机器人及其连接，请运行 `converse:list` Artisan 命令：

```shell
php artisan converse:list
```

<a name="chatting-from-the-terminal"></a>
### 在终端中聊天

在构建机器人时，你可以使用 `converse:chat` 在本地终端中与之聊天：

```shell
php artisan converse:chat support
```

要以应用程序中的某个用户身份聊天，请将用户 ID 传给 `--user`。Converse 会通过机器人 `web` 连接上配置的守卫（或应用程序的默认守卫）加载该用户，并在你定义了[用户解析器](#identifying-web-users)时通过它运行该用户。每个机器人事件的 `user` 方法都返回该用户，智能体机器人也会像在 `web` 连接上那样将其作为 [`$participant`](#agent-bots) 接收：

```shell
php artisan converse:chat support --user=1
```

终端聊天在你的 shell 中同步运行，因此不需要聊天平台、部署或队列工作进程。对于智能体机器人，它还会打印智能体发起的每次工具调用。

你输入的每一行都会作为私信到达。如果处理器实现了 `HandlesMentions` 但未实现 `HandlesDirectMessages` 或 `HandlesMessages`，Converse 会将终端消息传递给 `handleMention`，因此由 `make:bot` 生成的处理器开箱即可回答它们。

以 `/` 开头的行会作为斜杠命令到达，但内置的终端聊天命令除外，你可以通过输入 `/help` 列出这些命令。输入 `exit` 或按 Escape 键退出聊天。该命令会打印线程 ID，以便你之后使用 `--thread` 恢复对话。恢复用户对话时，请传入与开始时相同的 `--user` ID。

当你的应用程序只定义了一个机器人时，可以省略机器人名称。你还可以将消息作为第二个参数传入，以发送单个提示、打印回复并退出：

```shell
php artisan converse:chat support "Where is my order?"
```

<a name="debouncing-messages"></a>
### 消息防抖

人们常常连续发送几条短消息，而不是一整段。调用 `debounce` 可以在消息到达后等待几秒再开始轮次，这样 Converse 会将后续消息归入同一个轮次：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->debounce(3);
```

要为每个机器人应用默认的防抖延迟，请在 `.env` 中设置 `CONVERSE_TURN_DEBOUNCE`。

<a name="middleware"></a>
### 中间件

中间件让你可以在机器人处理传入的机器人事件之前检查、转换或丢弃这些事件。使用 `make:bot-middleware` 在 `app/Bots/Middleware` 中生成中间件类：

```shell
php artisan make:bot-middleware EnsureUserIsEmployee
```

调用 `$next($event)` 将事件传递给机器人，或返回 `null` 将其丢弃：

```php
<?php

namespace App\Bots\Middleware;

use Closure;
use Laravel\Converse\Contracts\BotEvent;

class EnsureUserIsEmployee
{
    /**
     * Handle an incoming bot event.
     */
    public function handle(BotEvent $event, Closure $next): mixed
    {
        if (! in_array($event->user()->id(), config('services.slack.employees', []))) {
            return null;
        }

        return $next($event);
    }
}
```

在 `routes/bot.php` 中使用 `middleware` 将中间件附加到机器人，它接受类名、闭包和中间件实例：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\Middleware\EnsureUserIsEmployee;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(EnsureUserIsEmployee::class);
```

例如，要将机器人限制为仅处理私信，请传入一个丢弃其他所有事件的闭包：

```php
use App\Ai\Agents\SupportAgent;
use Closure;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(function (BotEvent $event, Closure $next) {
        return $event->isDirectMessage() ? $next($event) : null;
    });
```

当 Converse 将在轮次中途到达的消息[批处理](#batched-messages)到下一个轮次时，你的中间件会为批次中的每条消息运行一次。被中间件丢弃的消息不包含在该轮次中，而通过筛选的最新消息会驱动该轮次。

中间件也会针对[定时](#scheduled-turns)和[提示触发](#prompting-agents)的轮次运行，在这类轮次中用户是匿名的，因此上面的 `EnsureUserIsEmployee` 会丢弃它们。如果你希望放行这些轮次，请检查 `$event->isScheduled()`。

<a name="ai-agents"></a>
## AI 智能体

任何使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 构建的智能体都可以回答机器人的消息。Converse 将 AI SDK 作为依赖安装，`converse:install` 会发布智能体存储对话历史所需的迁移文件。

<a name="agent-bots"></a>
### 智能体机器人

回答机器人消息的智能体应使用 AI SDK 的 [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) trait，以便在其对话历史中保留每个线程中的早期消息。使用 `--agent` 运行 `make:bot` 会生成一个已应用该 trait 的智能体，或者你也可以使用 AI SDK 的 `make:agent` 命令生成一个并自行添加该 trait：

```shell
php artisan make:bot SupportAgent --agent
```

通过 `Converse::agent` 注册后，智能体会回答提及、私信以及已订阅线程中的消息，并且 Converse 会在其工作期间显示输入指示器。与处理器机器人不同，智能体机器人不会等待正在进行的轮次完成：如果在轮次中途到达新消息，Converse 会停止当前轮次，并使用所有等待中的消息启动一个新轮次。停止轮次不会撤销工具已经执行的操作。

在 Slack、Telegram 和 `converse:chat` 上，智能体机器人不会响应斜杠命令。要处理斜杠命令，请[将智能体与处理器配对](#combining-agents-and-handlers)，该处理器应实现 `HandlesCommands`。在 `web` 连接上，只有当机器人的处理器实现了 `HandlesCommands` 时，以 `/` 开头的消息才会被视为斜杠命令。否则，它会作为普通消息到达智能体。

默认情况下，智能体机器人会订阅有人提及它的每个线程，因此后续回复无需再次提及。在 `routes/bot.php` 中调用 `unsubscribeFromMentions` 可要求每条消息都必须提及：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->unsubscribeFromMentions();
```

如果你需要在运行时选择由哪个智能体处理轮次，请向 `Converse::agent` 传入闭包。Converse 会将当前的 `Thread` 传递给该闭包：

```php
use App\Ai\Agents\ConciergeAgent;
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;

Converse::agent('support', fn (Thread $thread) => $thread->isDirectMessage()
    ? new ConciergeAgent
    : new SupportAgent
)->connection('slack');
```

你的闭包还可以声明 `$message` 参数来接收最新的 `BotEvent`，例如将发送者传递给你智能体的构造函数。在定时和[提示触发](#prompting-agents)的轮次中，该用户是匿名的：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (BotEvent $message) => new SupportAgent($message->user()))
    ->connection('slack');
```

在 [`web` 连接](#web-chat)上，或者在使用 `--user` [在终端中聊天](#chatting-from-the-terminal)时，你的闭包还可以声明 `$participant` 参数来接收聊天的所有者。通常，这是你应用程序中已认证的用户，因此你可以将其传递给你智能体的构造函数及其工具，以便将查询限定在他们自己的记录内：

```php
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connection('web');
```

> [!WARNING]
> 网页轮次在你的队列上运行，那里没有已认证的用户，因此在智能体及其工具内部，`auth()->user()` 会返回 `null`。请改为将 `$participant` 传递给智能体。对于[访客](#allowing-guests)以及在其他连接上，`$participant` 为 `null`，除非你使用 `--user` 在终端中聊天。

<a name="agent-tools"></a>
### 智能体工具

Converse 为每个智能体机器人提供用于与当前线程交互的内置工具。借助这些工具，智能体可以读取线程历史、查找用户和频道、下载附件、添加和移除表情回应，以及管理线程订阅。这些工具按能力分组：

<div class="overflow-auto">

| 分组 | 工具 | 默认启用 |
| --- | --- | --- |
| `threadContext` | `ListMessages`、`ListUsers`、`GetUser`、`GetChannel`、`DownloadAttachment` | 是 |
| `reactions` | `AddReaction`、`RemoveReaction` | 是 |
| `subscriptions` | `Subscribe`、`Unsubscribe` | 是 |
| `messaging` | `SendMessage`、`EditMessage`、`DeleteMessage`、`UpdateStatus` | 否 |
| `cards` | `SendCard`、`EditCard` | 否 |

</div>

Converse 只注册当前线程中受支持的工具。例如，只有当平台支持[表情回应](#capabilities)时才会注册回应工具，并且 `ListUsers`、`GetChannel`、`Subscribe` 和 `Unsubscribe` 不会在私信中注册。由于网页聊天只有一个用户且没有频道，`web` 连接上的智能体不会获得任何默认工具。

要为智能体机器人禁用特定的默认工具，请在 `routes/bot.php` 中调用 `withoutTools`：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Ai\Tools\Subscribe;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->withoutTools([Subscribe::class]);
```

`messaging` 和 `cards` 组默认处于禁用状态。要启用它们，请使用 `Converse::tools()` 从智能体的 `tools` 方法中返回它们：

```php
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging(),
        ...Converse::tools()->cards(),
    ];
}
```

`cards` 工具让智能体可以发送带按钮的交互式[卡片](#cards)。点击其中某个按钮会为智能体启动一个新轮次。如果你希望改用自己的 PHP 代码处理按钮点击，请[将智能体与处理器配对](#combining-agents-and-handlers)，该处理器应实现 [`HandlesActions`](#handling-button-clicks)。Converse 仍会自动处理工具审批按钮。

在 Slack 上，你还可以从智能体的 `tools` 方法中返回 `SendEphemeralMessage`，以发送仅对发起该轮次的用户可见的回复。与分组工具不同，`SendEphemeralMessage` 默认[需要审批](#tool-approvals)。如果智能体应无需询问即可发送临时消息，请调用 `withoutApproval`：

```php
use Laravel\Converse\Ai\Tools\Slack\SendEphemeralMessage;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        (new SendEphemeralMessage)->withoutApproval(),
    ];
}
```

你自己的 [AI SDK 工具](/docs/{{version}}/ai-sdk#tools)会与 Converse 的工具一同运行。要基于线程有条件地注册自定义工具，请为该工具添加 `shouldRegister` 方法。Converse 会传入当前的 `Thread`，从[服务容器](/docs/{{version}}/container)注入任何其他类型提示的依赖，并且仅在方法返回 `true` 时注册该工具：

```php
use Laravel\Converse\Enums\Capability;
use Laravel\Converse\Thread;

/**
 * Determine if the tool should be registered for the given thread.
 */
public function shouldRegister(Thread $thread): bool
{
    return $thread->supports(Capability::EditMessage);
}
```

Converse 仅在机器人回答线程时调用 `shouldRegister`。如果你直接向智能体发送提示（例如 `(new SupportAgent)->prompt('...')`），则你的自定义工具始终会被注册，而 `Converse::tools()` 返回的分组为空，因为它们需要一个活动线程。

<a name="using-the-current-thread-in-tools"></a>
#### 在工具中使用当前线程

你的自定义工具也可以对当前线程执行操作，例如发送卡片。从[服务容器](/docs/{{version}}/container)解析 `Laravel\Converse\ThreadContext` 并调用其 `thread` 方法，当你在机器人之外直接向智能体发送提示时，该方法返回 `null`：

```php
use App\Models\Order;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;
use Laravel\Converse\ThreadContext;
use Stringable;

/**
 * Execute the tool.
 */
public function handle(Request $request): Stringable|string
{
    $thread = app(ThreadContext::class)->thread();

    if ($thread === null) {
        return 'This tool may only be used in a chat.';
    }

    $order = Order::findOrFail($request['order_id']);

    $thread->send(
        Card::make("Order #{$order->id}")
            ->withChildren(Text::make("**Total:** {$order->total}"))
            ->withFallback("Order #{$order->id}"),
    );

    return 'The order card was sent.';
}
```

<a name="tool-approvals"></a>
### 工具审批

每当智能体机器人调用[需要审批](/docs/{{version}}/ai-sdk#human-tool-approval)的工具时，Converse 会暂停该轮次，并发送一张带有 **Approve** 和 **Reject** 按钮的卡片。用户做出回应后，Converse 会恢复该轮次。你自己编写的需要审批的工具无需额外配置即可自动工作。

> [!NOTE]
> 工具审批要求智能体使用 `RemembersConversations` trait。

Converse 的内置工具组默认不需要审批。要为特定工具要求审批，请将其类名传递给工具组的 `requireApproval`：

```php
use Laravel\Converse\Ai\Tools\SendMessage;
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging()->requireApproval(SendMessage::class),
    ];
}
```

不带参数调用 `requireApproval` 会要求该组中所有支持审批的工具都进行审批。`threadContext` 工具和 `UpdateStatus` 永远不需要审批。

只有其消息启动了该轮次的用户才能回答审批请求。在[定时](#scheduled-turns)和[提示触发](#prompting-agents)的轮次中，由于没有用户启动该轮次，线程中的任何人都可以回答。

用户可以通过点击按钮或回复单个词（例如 `yes`、`approve`、`no` 或 `reject`）来回答。在没有按钮的平台上（例如 [GitHub](#github-platform-differences)），回复文本是唯一的选择。

审批卡片会完整显示工具的所有参数。如果参数过大导致平台无法显示，Converse 会拒绝运行该工具，并在线程中通知用户该请求过大而无法审查。

在聊天平台上，待处理的审批默认在一小时后过期。要更改该时长，请在 `config/converse.php` 的 `turns` 数组中添加以秒为单位的 `approval_ttl`：

```php
'turns' => [
    // ...
    'approval_ttl' => 7200,
],
```

在聊天平台上，当审批被请求和决定时，Converse 会派发 `ApprovalRequested` 和 `ApprovalResolved` [事件](/docs/{{version}}/events)。请在 `AppServiceProvider` 的 `boot` 方法中注册监听器，以审计或记录每个决定：

```php
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Converse\Events\ApprovalResolved;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (ApprovalResolved $event) {
        Log::info('Tool approval resolved.', ['approved' => $event->isApproved()]);
    });
}
```

在 `web` 连接上，改由浏览器渲染并提交审批请求，Converse 会派发 `WebApprovalRequested` 和 `WebApprovalResolved`。要在前端处理审批，请查看[在浏览器中审批工具](#approving-tools-in-the-browser)。

<a name="scheduled-turns"></a>
### 定时轮次

智能体机器人可以通过 Laravel 的[任务调度器](/docs/{{version}}/scheduling)按计划运行。在 `routes/bot.php` 中，使用提示和一个可选的计划名称调用 `schedule`，调用 `in` 选择目标位置，并链式调用任意[调度器频率方法](/docs/{{version}}/scheduling#schedule-frequency-options)：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->schedule('Summarize yesterday and flag anything unusual.', 'daily-summary')
    ->in('slack', '#general')
    ->weekdays()
    ->dailyAt('09:00');
```

可选的第二个参数用于命名该计划，以便你可以使用 `converse:schedule:run` 触发它。由于名称默认为机器人的名称，当机器人定义了多个计划时，请为每个计划指定唯一的名称。

`in` 方法接受频道 ID 或名称（例如 `#general`），在 Slack 上它还接受用户名（例如 `@taylor`）以发送私信。你可以在调用 `connection` 之后多次链式调用 `in`，以指定多个目标位置。

如果智能体判断没有什么可报告的（例如要求发布失败的部署而没有任何部署失败），Converse 不会发送消息。当智能体确实发布消息时，用户可以在该线程中回复而无需提及机器人。

计划默认使用应用程序的时区。在 `.env` 中设置 `CONVERSE_SCHEDULES_TIMEZONE` 可更改所有计划的默认时区，或者将 `timezone` 链式调用到单个计划上：

```php
->weekdays()
->dailyAt('09:00')
->timezone('Europe/Lisbon');
```

要禁用所有定时轮次（例如在你的本地机器上），请在 `.env` 中设置 `CONVERSE_SCHEDULES_ENABLED=false`。

使用 `converse:schedule:list` 列出每个已注册的计划，或使用 `converse:schedule:run` 将一个计划立即派发到你的队列：

```shell
php artisan converse:schedule:list

php artisan converse:schedule:run support daily-summary
```

> [!NOTE]
> 定时轮次既需要一个运行中的[调度器](/docs/{{version}}/scheduling#running-the-scheduler)，也需要一个队列工作进程。

<a name="prompting-agents"></a>
### 向智能体发送提示

当应用程序中的某个事件应触发智能体轮次时（例如在事件监听器或队列任务中发生的部署失败），请在从智能体机器人获取的线程上调用 `prompt`。与定时轮次一样，提示触发的轮次会在你的队列上运行：

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->thread('slack', '#deployments')
    ->prompt("Deployment {$deployment->id} failed. Find out why and tell the team.");
```

传入 `key` 参数可使提示具备幂等性。Converse 会忽略同一线程中具有相同 key 的任何后续提示，从而防止重试的任务触发重复的轮次：

```php
->prompt('Summarize the incident.', key: "incident-{$incident->id}");
```

与传入的用户消息不同，提示触发的轮次会等待线程中任何活动的轮次完成，而不是中断它。与定时轮次一样，如果智能体判断没有什么可报告的，Converse 不会发布任何内容。

<a name="handlers"></a>
## 处理器

处理器机器人使用你自己的 PHP 代码（而不是 AI 智能体）来回答消息。例如，当有人运行 `/deploy` 时，处理器机器人可以触发部署，或者在订单需要审查时发布一张交互式卡片。

<a name="creating-handlers"></a>
### 创建处理器

使用 `make:bot` Artisan 命令在 `app/Bots` 中生成新的处理器：

```shell
php artisan make:bot DeployBot
```

Converse 通过[服务容器](/docs/{{version}}/container)解析处理器，因此你可以在构造函数中对任何依赖进行类型提示。为处理器应接收的每种事件类型实现对应的契约：

```php
<?php

namespace App\Bots;

use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Contracts\HandlesMentions;

class DeployBot implements HandlesMentions
{
    /**
     * Handle a message that mentions the bot.
     */
    public function handleMention(Message $message): void
    {
        $message->thread()->send('Hello, '.($message->user()->name() ?? 'there').'!');
    }
}
```

Converse 在 `Laravel\Converse\Contracts` 中提供了以下处理器契约，按 Converse 检查它们的顺序列出：

<div class="overflow-auto">

| 契约 | 方法 | 接收内容 |
| --- | --- | --- |
| `HandlesDirectMessages` | `handleDirectMessage` | 直接发送给机器人的消息。 |
| `HandlesSubscribedMessages` | `handleSubscribedMessage` | [已订阅线程](#subscriptions)中的消息。 |
| `HandlesMentions` | `handleMention` | 提及机器人的消息。 |
| `HandlesMessages` | `handleMessage` | 任何其他消息。 |
| `HandlesMessageUpdates` | `handleMessageUpdate` | 编辑过的消息。 |
| `HandlesMessageDeletions` | `handleMessageDeletion` | 已删除的消息。 |
| `HandlesCommands` | `handleCommand` | 斜杠命令。 |
| `HandlesActions` | `handleAction` | 按钮点击和菜单选择。 |
| `HandlesReactions` | `handleReaction` | 表情回应。 |
| `HandlesFallback` | `handleFallback` | 没有其他方法处理的事件。 |

</div>

即使一条消息匹配多个契约，Converse 也只会调用此表中第一个匹配的方法，并且始终忽略由你的机器人自身触发的事件。

由 `make:bot` 生成的处理器仅实现 `HandlesMentions`。在[终端聊天](#chatting-from-the-terminal)和[网页聊天](#web-chat)中，每条消息都是私信，因此 Converse 会将这些消息路由到 `handleMention`，使生成的处理器开箱即可工作。

<a name="bot-events"></a>
### 机器人事件

每个处理器方法都会接收来自 `Laravel\Converse\BotEvents` 的事件，例如传递给 `handleMention` 的 `Message` 事件。每个事件都提供 `thread` 方法，返回该事件的 [`Thread`](#threads)：

<div class="overflow-auto">

| 事件 | 方法 |
| --- | --- |
| `Message` | `id`, `text`, `user`, `sentAt`, `isMention`, `isDirectMessage`, `isEdited`, `isScheduled`, `attachments`, `batch`, `others`, `addReaction`, `removeReaction` |
| `Command` | `name`, `text`, `user` |
| `Action` | `actionId`, `value`, `messageId`, `user` |
| `Reaction` | `emoji`, `is`, `isAdded`, `messageId`, `user` |
| `MessageUpdated` | `message` |
| `MessageDeleted` | `messageId`, `deletedAt` |

</div>

事件的 `user` 方法返回一个 `Laravel\Converse\User` 实例，该实例具有 `id`、`name`、`username`、`isBot` 和 `isAnonymous` 方法。当平台未提供时，`name` 和 `username` 返回 `null`，而对于访客和定时轮次，`isAnonymous` 返回 `true`。

在 `Command` 事件上，`name` 返回不带前导斜杠的命令名称：

```php
use App\Jobs\DeployApplication;
use Laravel\Converse\BotEvents\Command;

/**
 * Handle a slash command.
 */
public function handleCommand(Command $command): void
{
    match ($command->name()) {
        'deploy' => DeployApplication::dispatch($command->thread()),
        default => $command->thread()->send("Unknown command [/{$command->name()}]."),
    };
}
```

由于每个平台对表情的命名不同，请使用 `is` 将回应与 `Emoji` 枚举项进行比较：

```php
use Laravel\Converse\BotEvents\Reaction;
use Laravel\Converse\Enums\Emoji;

/**
 * Handle an emoji reaction.
 */
public function handleReaction(Reaction $reaction): void
{
    if ($reaction->is(Emoji::ThumbsUp) && $reaction->isAdded()) {
        // ...
    }
}
```

<a name="linking-platform-accounts"></a>
### 关联平台账户

每个平台都会分配自己的用户 ID（例如 Slack 上的 `U0123456789`），因此同一个人在每个平台上都有不同的 ID。Converse 可以将每个平台账户关联到你应用程序中的某个用户。首先，发布并运行存储这些关联的迁移：

```shell
php artisan vendor:publish --tag=converse-account-migrations

php artisan migrate
```

该迁移将应用程序用户存储在 `morphs` 列中。如果你的用户使用 UUID 或 ULID 键，请在迁移之前在已发布的迁移中将其更改为 `uuidMorphs` 或 `ulidMorphs`。

一旦平台账户被关联，[机器人事件](#bot-events)的 `account` 方法会返回拥有该账户的应用程序用户，如果尚无人关联该账户，则返回 `null`：

```php
public function handleMessage(Message $message): void
{
    $user = $message->account();

    // ...
}
```

由于智能体机器人的闭包可以同时接收网页聊天的 [`$participant`](#agent-bots) 和传入的 `$message`，一个机器人定义就可以在所有连接上解析应用程序用户：

```php
use App\Ai\Agents\SupportAgent;
use App\Models\User;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (?User $participant, Message $message) => new SupportAgent(
    $participant ?? $message->account(),
))->connection('web', 'slack', 'telegram');
```

<a name="requiring-linked-accounts"></a>
#### 要求关联账户

要仅回答已关联账户的人，请将 `RequireLinkedAccount` [中间件](#middleware)添加到你的机器人：

```php
use Laravel\Converse\Accounts\RequireLinkedAccount;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram', 'github')
    ->middleware(RequireLinkedAccount::class);
```

该中间件会丢弃来自未关联账户者的事件，并改为向他们发送一个链接。任何打开该链接的人都会成为该平台账户的所有者，因此该中间件只会在仅发送者本人可见的地方发送它：在用户发起消息的私信中、在 Slack 上作为临时消息，或在 Telegram 上通过私信发送。当机器人无法先向 Telegram 用户发送消息时，它会要求该用户先向机器人发送一条私信。在用户完成关联之前，机器人会持续提供同一个链接。来自其他机器人以及 Telegram 频道的事件无法关联，因此中间件会将其丢弃且不发送链接。该中间件不适用于网页聊天或终端，在这些场景中由[连接的守卫和访客设置](#web-chat)决定谁可以聊天，并且 `account` 方法在这些场景中返回 `null`。

该链接会在你的应用程序中打开一个确认页面，该页面位于 `web` 和 `auth` 中间件之后。与 [Laravel Fortify](/docs/{{version}}/fortify) 类似，Converse 不附带此页面，因此你应该使用 `linkAccountView` 方法告诉 Converse 如何渲染它，通常是在应用程序 `AppServiceProvider` 的 `boot` 方法中。闭包接收一个描述该平台账户的 `PendingLink`：

```php
use Laravel\Converse\Accounts\PendingLink;
use Laravel\Converse\Facades\Converse;

Converse::linkAccountView(fn (PendingLink $link) => view('accounts.link', [
    'platform' => $link->platform(),
    'handle' => $link->user()->username() ?? $link->user()->id(),
    'action' => $link->url(),
]));
```

该页面应要求已登录的用户进行确认，并向该链接的 `url` 提交 `POST` 请求。有人可能会把自己的链接发给用户并让其打开，一旦确认，那个人的聊天账户就可以冒充该用户。因此，页面应说明平台和账户的用户名，并告知用户只有在他们自己向机器人请求该链接时才应继续。显示名称可能会被伪造，因此请显示用户名而不是显示名称：

```blade
<form method="POST" action="{{ $action }}">
    @csrf

    <p>Connect the {{ $platform }} account <strong>{{ $handle }}</strong> to your account?</p>

    <p>Only continue if you asked the bot for this link yourself.</p>

    <button type="submit">Connect</button>
</form>
```

用户确认后，Converse 会关联该账户，分发 `Laravel\Converse\Events\AccountLinked` 事件，并将浏览器重定向到 `/`，同时把连接名称作为 `converse.linked` 闪存到会话中。随后机器人会告知用户账户已连接，并回答用户在关联之前发送的消息，因此他们无需再次发送。你可以在 `config/converse.php` 配置文件的 `accounts` 部分中更改重定向路径、保护这些路由的中间件，以及链接保持有效的秒数。

在 GitHub 上，每条评论都是公开的，因此机器人改为发布一个让用户通过 GitHub 登录的链接。登录可以证明谁拥有该 GitHub 账户，因此打开链接的陌生人只能关联自己的账户。为支持此功能，请将 GitHub App 的客户端 ID 和客户端密钥添加到 `.env` 文件，并将 `https://example.com/converse/accounts/github/callback` 添加为应用的回调 URL。`converse:setup` 命令在创建应用时会为你完成这两项操作。对于已存在的应用，请生成客户端密钥并在 GitHub 上的应用设置中添加回调 URL；如果你已经发布了 `config/converse.php` 配置文件，请将 `client_id` 和 `client_secret` 选项添加到其 `github` 连接中：

```ini
GITHUB_CLIENT_ID=Iv1.0123456789abcdef
GITHUB_CLIENT_SECRET=your-client-secret
```

GitHub 登录名可能会更改，并且新用户之后可能会占用其他人放弃的登录名。因此，Converse 通过数字 ID（从每条评论的 webhook 中读取）来关联每个 GitHub 账户，这样链接就永远不会随着登录名的变更而指向新的所有者。

<a name="linking-accounts-from-your-application"></a>
#### 从应用程序中关联账户

用户也可以从你的应用程序中发起关联，例如从设置页面。`linkCode` 方法会为给定的用户和连接创建一个短期有效的代码：

```php
use Laravel\Converse\Facades\Converse;

$code = Converse::linkCode($request->user(), 'telegram');

$code->code(); // link-...
$code->url();  // https://t.me/your_bot?start=link-...
```

当用户在私信中把代码发送给你的机器人时，Converse 会将其平台账户关联到你的用户，并回复账户已连接。先发送代码的人会完成关联，因此你应仅向已登录的用户显示该代码。每个代码只能使用一次，并且代码一旦发布在机器人可读取的频道或群组中就会立即失效。代码永远不会转移已关联到其他用户的平台账户，因此该用户必须先解除关联。在 Telegram 上，`url` 方法返回一个链接，打开后会与你的机器人开始聊天并为用户发送该代码。在 GitHub 上，它返回让用户通过 GitHub 登录的 URL。在 Slack 上，`url` 返回 `null`，因此你应该显示该代码，并要求用户在私信中将其发送给你的机器人。

要自行关联、查找或取消关联账户，请使用 `linkAccount`、`linkedAccount` 和 `unlinkAccount` 方法。每个关联都存储为 `Laravel\Converse\Models\LinkedAccount` 模型，因此你可以向 `User` 模型添加关系，以列出或移除用户的关联：

```php
use Illuminate\Database\Eloquent\Relations\MorphMany;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Models\LinkedAccount;

Converse::linkAccount('slack', 'U0123456789', $user);

Converse::linkedAccount('slack', 'U0123456789'); // App\Models\User

Converse::unlinkAccount('slack', 'U0123456789');

/**
 * Get the user's linked chat accounts.
 */
public function linkedAccounts(): MorphMany
{
    return $this->morphMany(LinkedAccount::class, 'account');
}
```

<a name="subscriptions"></a>
### 订阅

当你的处理器应接收线程中的每条后续消息而无需再次提及时，请在该线程上调用 `subscribe`。Converse 会将已订阅线程中的后续消息路由到 `handleSubscribedMessage`：

```php
use Laravel\Converse\BotEvents\Message;

/**
 * Handle a message that mentions the bot.
 */
public function handleMention(Message $message): void
{
    $message->thread()->subscribe();
}
```

调用 `unsubscribe` 可停止监听该线程，调用 `isSubscribed` 可检查机器人当前是否已订阅。

<a name="batched-messages"></a>
### 批量消息

在处理器机器人处于轮次中途或[防抖](#debouncing-messages)期间到达的消息会等到下一个轮次，并且 Converse 会将最新的消息传递给你的处理器。调用 `batch` 可按从旧到新的顺序遍历该轮次中的每条消息：

```php
foreach ($message->batch() as $turnMessage) {
    // ...
}
```

调用 `others` 可获取这些相同消息中排除最新消息后的其余消息。

<a name="combining-agents-and-handlers"></a>
### 组合使用智能体与处理器

有时你希望由 AI 智能体处理开放式对话，同时由你自己的 PHP 代码处理特定事件，例如斜杠命令或按钮点击。在 `routes/bot.php` 中，将处理器类传递给智能体机器人的 `handler`：

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\SupportBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->handler(SupportBot::class)
    ->connection('slack');
```

你的处理器会接收其所实现契约覆盖的每种事件类型。智能体则继续接收所有其余的提及、私信、已订阅线程和机器人发起的线程中的消息、按钮点击，以及[定时](#scheduled-turns)或[提示触发](#prompting-agents)的轮次。如果你的处理器实现了 `HandlesFallback`，则 `handleFallback` 只接收处理器和智能体都未认领的事件。

请记住，`HandlesMessages` 会捕获所有未被其他处理器契约认领的消息，包括提及和私信。如果你的处理器实现了 `HandlesMessages`，则智能体只会回答按钮点击以及定时或提示触发的轮次。

<a name="threads"></a>
## 线程

`Laravel\Converse\Thread` 表示平台上的一个对话线程，例如 Slack 线程或 GitHub issue。在 AI 工具内部，请通过[线程上下文](#using-the-current-thread-in-tools)访问活动线程。

要在轮次之外发布消息（例如从队列任务中），请在任何机器人上使用 `thread` 获取线程。传入连接名称、频道 ID 或名称，以及可选的线程 ID。如果不提供线程 ID，Converse 会直接发布到频道，而 GitHub 不支持这种做法：

```php
use Laravel\Converse\Facades\Converse;

$channel = Converse::bot('support')->thread('slack', '#support');

$thread = Converse::bot('support')->thread('slack', '#support', '1712345678.000100');

$issue = Converse::bot('support')->thread('github', 'laravel/converse', '42');
```

`Converse::bot` 返回任意已注册的机器人，无论它是智能体机器人还是处理器机器人。与[定时轮次](#scheduled-turns)中的 `in` 一样，`thread` 会将 `#support` 之类的频道名称解析为其平台 ID。

要稍后回复某个线程（例如在长时间运行的任务完成时），请存储线程的 `connection`、`channel()->id()` 和 `id` 值，并将它们传回 `thread`：

```php
$order->update([
    'chat_connection' => $thread->connection(),
    'chat_channel' => $thread->channel()->id(),
    'chat_thread' => $thread->id(),
]);

Converse::bot('support')
    ->thread($order->chat_connection, $order->chat_channel, $order->chat_thread)
    ->send('Your order has shipped.');
```

<a name="sending-messages"></a>
### 发送消息

使用字符串、`Markdown` 实例或[卡片](#cards)调用 `send`。它返回一个 `SentMessage` 实例：

```php
use Laravel\Converse\Markdown;

$thread->send('Deployment complete.');

$thread->send(Markdown::make('**Deployed**. See the [release notes](https://example.com).'));
```

要提及用户，请在 `Markdown` 消息中插值 `$thread->mention($user)`：

```php
$thread->send(Markdown::make('Reviewed by '.$thread->mention($message->user())));
```

调用 `sendEphemeral` 可发送仅对触发该事件的用户可见的消息。在不支持临时消息的平台上，Converse 会改为向该用户发送私信；而如果本身就在私信中，则发送普通回复。在轮次之外，请将接收者作为第二个参数传入：

```php
$message->thread()->sendEphemeral('Only you can see this message.');

$thread->sendEphemeral('Only you can see this message.', $userId);
```

由于 GitHub 既不支持临时消息也不支持私信，因此 `sendEphemeral` 在 GitHub 上会抛出 `UnsupportedCapabilityException`。

<a name="editing-deleting-and-reacting"></a>
### 编辑、删除与回应

你可以编辑、删除 `send` 返回的 `SentMessage`，并对其添加表情回应：

```php
use Laravel\Converse\Enums\Emoji;

$sent = $thread->send('Working on it...');

$sent->edit('All done!');
$sent->addReaction(Emoji::ThumbsUp);
$sent->removeReaction(Emoji::ThumbsUp);
$sent->delete();
```

你还可以在处理器中直接对传入的 `Message` 添加表情回应，例如确认机器人已收到该消息：

```php
$message->addReaction(Emoji::Eyes);
```

当你只有消息的 ID 时（例如来自 `Action` 或 `Reaction` 事件的 `$action->messageId()`），请在线程上调用 `edit`、`delete`、`addReaction` 或 `removeReaction`：

```php
$thread->edit($messageId, 'All done!');

$thread->addReaction($messageId, Emoji::ThumbsUp);
```

除了 `Emoji` 枚举项之外，回应方法还接受表情字符或短代码，例如 `'👀'` 或 `'eyes'`。每个平台都会限制机器人可以使用的表情回应。`ThumbsUp`、`ThumbsDown`、`Heart`、`Party` 和 `Eyes` 在 Slack、Telegram 和 GitHub 上均可使用。

> [!NOTE]
> Telegram 允许你的机器人对每条消息添加一个表情回应，因此添加新的回应会替换之前的回应。

<a name="typing-indicators"></a>
### 输入指示器

调用 `updateStatus` 可显示平台的输入指示器，调用 `clearStatus` 可将其隐藏。Slack 和 `converse:chat` 还会显示你传入的状态文本，省略时默认为“is thinking...”。Slack 仅在线程内显示状态文本，Telegram 和 Teams 会忽略该文本，而在 GitHub 等没有输入指示器的平台上，这两个方法都不会执行任何操作：

```php
$thread->updateStatus('Searching the docs...');

$thread->clearStatus();
```

<a name="thread-metadata"></a>
### 线程元数据

每个线程都可以在数据库中持久化键值元数据，以便你的机器人可以跨轮次保存状态：

```php
$thread->putMeta('step', 'awaiting-order-number');

$step = $thread->meta('step', 'start');

$thread->forgetMeta('step');
```

当键可能尚不存在时，请将默认值作为第二个参数传给 `meta`。

<a name="message-history"></a>
### 消息历史

调用 `messages` 可从线程中检索最多 500 条消息，最新的排在前面。将你已读取的最旧消息 ID 作为 `cursor` 传入，可继续翻页获取更早的消息。在没有历史记录 API 的平台上（例如 Telegram 和 Teams），Converse 会改为返回数据库中为该线程存储的消息：

```php
foreach ($thread->messages(limit: 20) as $message) {
    // ...
}

$older = $thread->messages(limit: 20, cursor: $message->id());
```

调用 `users` 可列出线程中的人类参与者（不包含机器人），调用 `attachments` 可列出 Converse 为该线程存储的所有附件。调用 `getUser` 可查找用户的详细信息，在不支持用户查找的平台上该操作返回 `null`：

```php
$user = $thread->getUser($userId);
```

<a name="channels-and-direct-messages"></a>
### 频道与私信

要在父频道中发布消息而不是在线程内回复，请调用 `forChannel`，它返回一个指向该频道本身的 `Thread`。由于每条 GitHub 评论都位于 issue 或 pull request 上，因此 GitHub 上无法使用频道线程：

```php
$thread->forChannel()->send('Deployment v2.0 is live.');
```

调用 `channel` 可获取一个 `Channel` 实例，它具有 `id`、`name`、`memberCount` 和 `isDirectMessage` 方法。平台未提供的任何字段均为 `null`。

要与用户开始私信，请在机器人上调用 `directMessage`：

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->directMessage('slack', $userId)
    ->send('Your export is ready.');
```

在 Telegram 上，你的机器人只能向已经与其开始过聊天的用户发送私信。

<a name="capabilities"></a>
### 能力

每个平台支持的功能集各不相同。如果你在不支持某项功能的平台上编辑、删除、做出回应、发送附件、发送临时消息或打开私信，Converse 会抛出 `UnsupportedCapabilityException`。请使用 `supports` 和 `Capability` 枚举提前检查支持情况：

```php
use Laravel\Converse\Enums\Capability;

if ($thread->supports(Capability::EditMessage)) {
    $sent->edit('Updated.');
}
```

此表显示了哪些平台支持最常见的 `Capability` 枚举项：

<div class="overflow-auto">

| 能力 | Slack | Telegram | GitHub | Teams |
| --- | --- | --- | --- | --- |
| `EditMessage` | 是 | 是 | 是 | 是 |
| `DeleteMessage` | 是 | 是 | 是 | 是 |
| `AddReaction` | 是 | 是 | 是 | 否 |
| `RemoveReaction` | 是 | 是 | 是 | 否 |
| `UpdateStatus` | 是 | 是 | 否 | 是 |
| `SendAttachment` | 是 | 是 | 否 | 否 |
| `DownloadAttachment` | 是 | 是 | 否 | 否 |
| `SendEphemeralMessage` | 是 | 否 | 否 | 否 |
| `OpenDirectMessage` | 是 | 是 | 否 | 否 |
| `ListMessages` | 是 | 否 | 是 | 否 |
| `GetUser` | 是 | 否 | 是 | 否 |
| `GetChannel` | 是 | 是 | 是 | 否 |

</div>

<a name="cards"></a>
## 卡片

卡片是结构化消息，由各个驱动程序原生渲染。Slack 接收 Block Kit 块，Telegram 接收带内联键盘的格式化文本，GitHub 接收 GitHub Flavored Markdown，而 Microsoft Teams 接收自适应卡片。在 `web` 连接上，卡片只渲染其后备文本，不包含按钮或菜单：

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Button;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Field;
use Laravel\Converse\Cards\Fields;
use Laravel\Converse\Cards\Text;

$thread->send(
    Card::make('Refund request')
        ->withChildren(
            Text::make('**Order #1042** on the _Pro_ plan'),
            Fields::make(Field::make('Amount', '$49.00')),
            Actions::make(
                Button::make('approve-refund')
                    ->withLabel('Approve')
                    ->withValue('1042')
                    ->primary(),
                Button::make('deny-refund')
                    ->withLabel('Deny')
                    ->withValue('1042')
                    ->danger(),
            ),
        )
        ->withFallback('Refund request for order #1042'),
);
```

Slack 会在通知中显示后备文本，而其他平台在卡片没有可见内容时使用它。如果你省略后备文本，Converse 会回退到卡片的标题。`Laravel\Converse\Cards` 命名空间提供以下元素：

<div class="overflow-auto">

| 元素 | 描述 |
| --- | --- |
| `Text` | 一块 Markdown 文本。 |
| `Image` | 一张带有可选替代文本的图像。 |
| `Fields` 和 `Field` | 标签和值的配对。 |
| `Table` | 表头、行以及可选标题。 |
| `Section` | 一组元素。 |
| `Divider` | 分隔符。 |
| `Link` | 一个链接。 |
| `Actions` | 一行控件。 |
| `Button` | 向你的机器人发送操作的按钮。 |
| `LinkButton` | 打开 URL 的按钮。 |
| `Select` 和 `RadioSelect` | 选项菜单。 |

</div>

卡片及其元素是不可变的。`withLabel` 和 `primary` 之类的方法会返回新实例，因此请链式调用它们，或将返回的实例赋值给变量。

当卡片超出平台限制时（例如 `Actions` 行中的控件超过 25 个，或 `Select` 中的选项超过 100 个），Converse 会抛出 `InvalidCardException`。

<a name="handling-button-clicks"></a>
### 处理按钮点击

当用户点击 `Button` 时，只要你的处理器实现了 `HandlesActions`，Converse 就会将 `Action` 事件传递给处理器的 `handleAction` 方法。调用 `actionId` 可读取按钮的 ID，调用 `value` 可读取其值。通常，你会在处理点击后编辑卡片，使按钮无法再次被点击：

```php
use App\Models\Order;
use Laravel\Converse\BotEvents\Action;

/**
 * Handle a button click or menu selection.
 */
public function handleAction(Action $action): void
{
    if ($action->actionId() !== 'approve-refund') {
        return;
    }

    Order::findOrFail($action->value())->refund();

    if ($action->messageId() !== null) {
        $action->thread()->edit($action->messageId(), "Refund for order #{$action->value()} approved.");
    }
}
```

要将点击转发到另一个应用程序而不是在机器人中处理，请使用公共 HTTPS URL 调用 `withCallbackUrl`。Converse 会从队列任务中向该地址发送每次点击，链式调用 `once` 则只投递第一次点击：

```php
use Laravel\Converse\Cards\Button;

Button::make('approve-refund')
    ->withLabel('Approve')
    ->withCallbackUrl('https://example.com/webhooks/refunds')
    ->once();
```

每个回调请求都会发送一个 JSON 主体，其中包含 `type`、`actionId`、`value`、`user`、`threadId`、`messageId` 和 `deliveryId`。`deliveryId` 的值同样会出现在 `Converse-Delivery` 标头中，并且在重试之间保持不变，以便你对投递进行去重。

Converse 会将回调按钮缓存 30 天。在 `once` 按钮首次被点击后，或者按钮过期后，点击会作为普通的 `Action` 事件回退到你的机器人，因此 `handleAction` 应忽略它不期望的 action ID。

Converse 使用 `CONVERSE_CALLBACKS_SIGNING_SECRET` 对每个回调请求进行签名，该变量必须设置为一个专用的随机密钥。在没有该密钥的情况下发送回调按钮会抛出 `InvalidActionCallbackException`。如果接收方应用程序也使用 Converse，请将 `converse.signed` 中间件附加到该端点。当签名无效、时间戳偏差超过五分钟或 nonce 被重放时，`converse.signed` 会以 `403` 响应。请在 `routes/api.php` 中定义该路由，或将其排除在 CSRF 保护之外，因为 Converse 不会发送 CSRF 令牌：

```php
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function () {
    // ...
})->middleware('converse.signed');
```

传入秒数作为中间件参数可收紧或延长允许的时间戳时间窗口：

```php
->middleware('converse.signed:60');
```

如果接收方应用程序不使用 Converse，请将共享密钥存储在诸如 `services.converse.signing_secret` 的配置值中，并自行验证 `Converse-Signature`。该标头包含 `v1=`，其后是由句点连接的 `Converse-Timestamp`、`Converse-Nonce` 和原始请求主体的 HMAC SHA-256 哈希。请拒绝 `Converse-Timestamp` 过旧的请求：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function (Request $request) {
    $payload = $request->header('Converse-Timestamp').'.'.$request->header('Converse-Nonce').'.'.$request->getContent();

    $signature = 'v1='.hash_hmac('sha256', $payload, config('services.converse.signing_secret'));

    abort_unless(hash_equals($signature, (string) $request->header('Converse-Signature')), 403);
    abort_unless(abs(time() - (int) $request->header('Converse-Timestamp')) <= 300, 403);

    // ...
});
```

<a name="menus"></a>
### 菜单

当用户选择某个选项时，`Select` 和 `RadioSelect` 元素也会发送 `Action` 事件。`actionId` 返回菜单的 ID，`value` 返回所选选项的值：

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Select;

Actions::make(
    Select::make('priority')
        ->withPlaceholder('Choose a priority')
        ->option('High', 'high')
        ->option('Low', 'low'),
);
```

Slack 将 `Select` 渲染为下拉菜单，将 `RadioSelect` 渲染为单选按钮。Telegram 将每个选项渲染为一个按钮，Teams 将 `Select` 渲染为下拉菜单、将 `RadioSelect` 渲染为带提交按钮的单选按钮，而 GitHub 将选项渲染为文本。

<a name="link-buttons"></a>
### 链接按钮

当按钮应直接在用户的浏览器中打开 URL 而不是向你的机器人发送 `Action` 事件时，请使用 `LinkButton`：

```php
use Laravel\Converse\Cards\LinkButton;

LinkButton::make('View the order', 'https://example.com/orders/1042');
```

<a name="raw-platform-payloads"></a>
### 原始平台载荷

当你需要超出 `Card` 所提供范围的平台特定格式时，请将驱动程序名称和原始载荷传递给 `withRaw`。其他平台仍会渲染标准卡片：

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;

Card::make('Release notes')
    ->withChildren(Text::make('Version 2.0 has shipped.'))
    ->withRaw('slack', ['blocks' => [
        ['type' => 'section', 'text' => ['type' => 'mrkdwn', 'text' => '*Version 2.0* has shipped.']],
    ]]);
```

对于 GitHub，请将评论的 Markdown 放入原始载荷的 `body` 键中：

```php
->withRaw('github', ['body' => "> [!TIP]\n> **Version 2.0** has shipped."]);
```

对于 Microsoft Teams，请将自适应卡片本身作为原始载荷传入：

```php
->withRaw('teams', [
    'type' => 'AdaptiveCard',
    'version' => '1.5',
    'body' => [['type' => 'TextBlock', 'text' => '**Version 2.0** has shipped.', 'wrap' => true]],
]);
```

<a name="attachments"></a>
## 附件

在将消息传递给机器人之前，Converse 会下载每个附加的文件并将其存储在你配置的附件磁盘上。使用 `$message->attachments()` 读取已存储的文件：

```php
foreach ($message->attachments() as $attachment) {
    $name = $attachment->name();
    $mimeType = $attachment->mimeType();
    $contents = $attachment->contents();

    $attachment->store('exports/'.$name);
}
```

默认情况下，Converse 每条消息最多接受 5 个文件，每个文件最大 10 MB，且仅限于图像、PDF、纯文本和 CSV 文件。Converse 会根据文件内容而不是文件名来验证每个文件的 MIME 类型。你可以在 `config/converse.php` 的 `attachments` 下调整这些限制，其中 `mime_types` 接受 `image/*` 之类的通配符。相同的限制也适用于 [`web` 连接](#web-chat)上的上传，超过这些限制的消息会以 `422` 响应被拒绝。

未通过这些检查的文件不会被存储。使用 `unavailableAttachments` 查看被跳过的文件，并使用 `unavailable` 读取每个文件被拒绝的原因：

```php
foreach ($message->unavailableAttachments() as $attachment) {
    $message->thread()->send(
        "I skipped {$attachment->name()}: {$attachment->unavailable()}."
    );
}
```

GitHub 不会向机器人发送附件，因此 `attachments` 在 GitHub 上始终返回空集合。

> [!WARNING]
> 由于这些文件由用户上传，Converse 拒绝将它们存储在公共磁盘上。当你的队列 worker 与 Web 服务器运行在不同服务器上时，请使用诸如 S3 的[对象存储](#database-and-cache)，以便两个进程都能访问这些文件。

要从机器人发送文件，请将 `Attachment` 实例和可选的说明文字传递给 `sendAttachment`：

```php
use Laravel\Converse\Attachment;

$thread->sendAttachment(Attachment::fromStorage('reports/summary.pdf'), "This month's summary.");

$thread->sendAttachment(Attachment::fromPath(storage_path('app/exports/orders.csv')));

$thread->sendAttachment(Attachment::fromContents($csv, 'export.csv', 'text/csv'));
```

<a name="web-chat"></a>
## 网页聊天

Converse 还可以直接在你的应用程序网页中提供聊天功能。网页聊天将注册在 `web` 连接上的机器人与来自 `@laravel/converse-react` 或 `@laravel/converse-vue` 的 `Chat` 组件配对使用。

在 `converse:install` 期间对网页聊天提示回答“是”会为你搭建好一切：它在 `web` 连接上注册 `assistant`，发布网页聊天迁移，发布聊天页面及其组件，添加 `/chat` 路由，并询问是否安装和构建前端包。

安装器会将聊天页面发布到 `resources/js/pages`，将其组件发布到 `resources/js/components/converse`，你可以在那里自由自定义它们。除非你传入 `--force`，否则重新运行 `converse:install` 永远不会覆盖已发布的文件。

<a name="rendering-the-chat"></a>
### 渲染聊天界面

要手动接入网页聊天，首先发布并运行网页聊天迁移，它会创建用于存储每个网页轮次及其事件的表：

```shell
php artisan vendor:publish --tag=converse-web-migrations

php artisan migrate
```

接下来，在 `routes/bot.php` 中将你的机器人注册到 `web` 连接：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web');
```

`web` 连接上的任何智能体都必须使用 AI SDK 的 `RemembersConversations` trait，因为 Converse 会从智能体存储的对话中读取浏览器的消息记录。

处理器机器人也可在 `web` 连接上工作。每条网页消息都会作为私信到达，而既未实现 `HandlesDirectMessages` 也未实现 `HandlesMessages` 的处理器会在 `handleMention` 中接收它们。

`web` 连接会注册用于发送消息、流式传输事件、下载附件和取消轮次的路由。这些路由会应用 `config/converse.php` 中 `middleware` 下列出的每个中间件，默认为 `['web']`。你的[机器人中间件](#middleware)同样会在网页轮次上运行。

接下来，使用 `Converse::chat` 将聊天 props 传递给你的 Inertia 页面。这些 props 包括已认证用户与该机器人的最新线程以及机器人端点的 URL。请使用 `auth` 中间件保护该页面路由，以便聊天归属于已登录的用户。除非你[允许访客](#allowing-guests)，否则在没有已认证用户的情况下调用 `Converse::chat` 会抛出 `AuthenticationException`，并且机器人的路由会以 `401` 响应：

```php
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function () {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant'),
    ]);
})->middleware('auth')->name('chat');
```

为你的框架安装前端包：

```shell tab=React
npm install @laravel/converse-react
```

```shell tab=Vue
npm install @laravel/converse-vue
```

最后，在你的页面中使用 `chat` prop 渲染 `Chat` 组件。它的渲染 prop 或插槽会暴露线程的 `messages`、用于用户草稿的 `composer`，以及 `isAwaitingContent`。调用 `composer.submit` 会发送并清空草稿，而 `composer.clear` 会清空草稿但不发送。当回复已经开始但尚无内容时，`isAwaitingContent` 返回 `true`，因此你可以显示“Thinking...”指示器：

```tsx tab=React
import { Chat } from "@laravel/converse-react";
import type { ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    return (
        <Chat chat={chat}>
            {({ messages, composer, isAwaitingContent }) => (
                <>
                    {messages.map((message) => (
                        <div key={message.key}>
                            <strong>{message.role}</strong>
                            <p>{isAwaitingContent(message) ? "Thinking..." : message.content}</p>
                        </div>
                    ))}

                    <form
                        onSubmit={(event) => {
                            event.preventDefault();
                            composer.submit();
                        }}
                    >
                        <input
                            value={composer.draft}
                            onChange={(event) => composer.setDraft(event.target.value)}
                        />

                        <button type="submit">Send</button>
                    </form>
                </>
            )}
        </Chat>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat } from "@laravel/converse-vue";
import type { ChatPayload } from "@laravel/converse-vue";

defineProps<{ chat: ChatPayload }>();
</script>

<template>
    <Chat :chat v-slot="{ messages, composer, isAwaitingContent }">
        <div v-for="message in messages" :key="message.key">
            <strong>{{ message.role }}</strong>
            <p>{{ isAwaitingContent(message) ? "Thinking..." : message.content }}</p>
        </div>

        <form @submit.prevent="composer.submit()">
            <input v-model="composer.draft" />

            <button type="submit">Send</button>
        </form>
    </Chat>
</template>
```

每条消息的 `content` 属性保存其完整文本。当轮次包含工具调用或推理时，请改为渲染 `message.parts`，以按到达顺序显示每个片段。与 `isAwaitingContent` 不同，`isAwaitingNextPart` 在工具调用结束且模型正在准备下一个片段时也会返回 `true`，因此你可以在片段下方保持显示“Thinking...”指示器，直到回复继续。

由 AI 服务提供者本身运行的工具（例如 `WebSearch` 或 `WebFetch`）每次调用会显示为单个 `provider-tool` 片段。`toolName` 保存工具名称，`state` 从 `running` 转换为 `complete` 或 `error`，`data` 携带服务提供者的最新详情，例如搜索查询。

每条消息的 `citations` 数组会列出每个引用的来源（仅一次）。每个条目提供 `title`、`url` 和 `host`（例如 `laravel.com`），因此你可以在回复下方显示引用。

要在回复流式传输时让每个新提示滚动到记录顶部，请查看[滚动消息记录](#scrolling-the-transcript)。

聊天的 `status` 值跟踪当前状态：`ready`、`submitted`、`streaming`、`resuming` 或 `error`。例如，在 `status` 为 `submitted` 或 `streaming` 时显示状态消息：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, status }) => (
        <>
            {/* ... */}

            {(status === "submitted" || status === "streaming") && <p>Answering...</p>}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, status }">
    <!-- ... -->

    <p v-if="status === 'submitted' || status === 'streaming'">Answering...</p>
</Chat>
```

由于在轮次中途发送的消息会[自动排队](#sending-messages-from-the-browser)，因此在机器人回复期间你无需禁用输入框。

轮次结束后，消息的 `id` 会更新为持久化的数据库 ID，而 `key` 保持不变。请始终使用 `message.key` 作为渲染消息的 key，以免 React 或 Vue 在轮次结束时重新挂载它们。

Converse 向浏览器流式传输的是 Markdown 而不是 HTML。在回复流式传输期间，其 Markdown 可能暂时不完整，例如未闭合的链接。请将 `message.content` 传给 `renderStreamingMarkdown`，它会转义不安全的输入，并返回可安全用于 React 中的 `dangerouslySetInnerHTML` 或 Vue 中的 `v-html` 的 HTML：

```tsx tab=React
import { renderStreamingMarkdown } from "@laravel/converse-react";

{messages.map((message) => (
    <div
        key={message.key}
        dangerouslySetInnerHTML={{ __html: renderStreamingMarkdown(message.content) }}
    />
))}
```

```vue tab=Vue
<script setup lang="ts">
import { renderStreamingMarkdown } from "@laravel/converse-vue";
</script>

<template>
    <div
        v-for="message in messages"
        :key="message.key"
        v-html="renderStreamingMarkdown(message.content)"
    />
</template>
```

<a name="scrolling-the-transcript"></a>
#### 滚动消息记录

与大多数 AI 聊天界面一样，`Chat` 可以将每个新的用户提示滚动到消息记录顶部，并在回复于其下方流式传输时将其固定在那里。这样用户可以从第一行开始阅读答案，而不必一直追赶屏幕底部。

要启用此行为，请将 `composer.container` 作为 `ref` 附加到可滚动的消息记录元素上，为每个用户消息元素添加 `promptAttribute`，并在消息记录末尾放置一个使用 `composer.spacerStyle` 的空元素。该间隔元素会在底部创造出足够的空间，使最新的提示能够滚动到顶部。

由于滚动的是消息记录容器而不是页面，全页聊天会将可滚动容器放在表单上方，采用填满视口的 flex 列布局。由 `converse:install` 搭建的聊天已经使用此布局：

```tsx tab=React
import { promptAttribute } from "@laravel/converse-react";

<div className="flex h-dvh flex-col">
    <div ref={composer.container} className="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
        {messages.map((message) => (
            <div key={message.key} {...(message.role === "user" ? { [promptAttribute]: "" } : {})}>
                {message.content}
            </div>
        ))}

        <div style={composer.spacerStyle} />
    </div>

    <form>{/* ... */}</form>
</div>
```

```vue tab=Vue
<script setup lang="ts">
import { promptAttribute } from "@laravel/converse-vue";
</script>

<template>
    <div class="flex h-dvh flex-col">
        <div :ref="composer.container" class="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
            <div
                v-for="message in messages"
                :key="message.key"
                v-bind="message.role === 'user' ? { [promptAttribute]: '' } : {}"
            >
                {{ message.content }}
            </div>

            <div :style="composer.spacerStyle" />
        </div>

        <form><!-- ... --></form>
    </div>
</template>
```

在渲染页头的布局中（例如入门套件的应用布局），请调整该列的大小以填充页头下方的空间，而不是整个视口。

默认情况下，`Chat` 会将每个新提示固定在可滚动容器顶部下方 24 像素处。你可以通过在可滚动元素上设置 `scroll-padding-top` 来更改该偏移量。由于 `Chat` 会为每个新提示读取该属性，因此偏移量可以响应断点变化：

```tsx tab=React
<div ref={composer.container} className="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

```vue tab=Vue
<div :ref="composer.container" class="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

你还可以向 `Chat` 的 `anchorOffset` prop 传入一个像素数值，它会覆盖该 CSS 属性：

```tsx tab=React
<Chat chat={chat} anchorOffset={48}>
```

```vue tab=Vue
<Chat :chat :anchor-offset="48">
```

无论你使用 `scroll-padding-top` 还是 `anchorOffset`，请在消息之间保留至少同样大小的间隙，使上一条消息保持在视野之外。上面示例中的 `gap-6` 工具类与默认的 24 像素偏移量相匹配。

要完全禁用提示固定（例如在紧凑的侧边栏聊天中），请向 `Chat` 的 `anchorPrompts` prop 传入 `false`。

<a name="running-web-turns"></a>
### 运行网页轮次

`web` 连接在 `config/converse.php` 中配置：

```php
'web' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guard' => env('CONVERSE_WEB_GUARD'),
    'guests' => env('CONVERSE_WEB_GUESTS', false),
    'transport' => env('CONVERSE_WEB_TRANSPORT', 'stream'),
],
```

默认情况下，Converse 会将每个网页轮次分发到你的队列，因此必须有一个运行中的[队列 worker](/docs/{{version}}/queues#running-the-queue-worker)。每个轮次最长可以运行 `CONVERSE_TURN_TIMEOUT` 秒，除非你使用 `run_timeout` 为每个连接单独覆盖它。

> [!WARNING]
> 你的队列连接的 [`retry_after`](/docs/{{version}}/queues#job-expiration) 值必须大于该超时时间。否则，当用户发送消息时 Converse 会抛出异常。

当你的应用程序使用 `sync` 队列驱动时，Converse 会在发送 HTTP 响应之后运行轮次，因此不需要队列 worker。这在 `php artisan serve` 下无法工作，因为内置的 PHP 服务器无法提前结束响应。在本地，请改用 [Laravel Herd](https://herd.laravel.com)。对于在响应之后运行的轮次，不会强制执行轮次超时。

<a name="streaming-and-polling"></a>
#### 流式传输与轮询

默认情况下，浏览器通过服务器发送事件流读取每个轮次的事件，在轮次运行期间会一直占用一个 PHP worker。为避免在长时间轮次期间占用 PHP worker，请使用 `CONVERSE_WEB_TRANSPORT` 切换到轮询：

```ini
CONVERSE_WEB_TRANSPORT=poll
```

使用轮询时，浏览器每 2 秒检查一次新事件，如果连接上配置了 `poll_interval`，则按其秒数检查，因此答案会以短片段的形式到达，而不是逐个 token 到达。你还可以在 `routes/bot.php` 中使用 `poll` 或 `stream` 为单个机器人设置传输方式，并可传入可选的秒数间隔：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web')
    ->poll(5);
```

Converse 限制每个用户每分钟跟随线程流 10 次，以避免单个访客通过反复重新打开流来占用 worker。轮询和追赶请求不受速率限制。要调整此限制，请在 `AppServiceProvider` 的 `boot` 方法中定义 `converse-stream` [速率限制器](/docs/{{version}}/routing#rate-limiting)：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-stream', function (Request $request) {
    return $request->boolean('follow', true)
        ? Limit::perMinute(5)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('thread'))
        : Limit::none();
});
```

你的限制器会在每个流请求上运行，因此对于 `follow` 为 `false` 的追赶请求，请返回 `Limit::none()`。

<a name="limiting-turns"></a>
#### 限制轮次

由于每个轮次都可能调用你的 AI 服务提供者，Converse 限制每个用户在每个机器人上每分钟最多 10 个轮次（跨其所有线程）。由于[访客](#allowing-guests)可以开启新会话来重置其按会话计算的计数器，Converse 还对共享同一 IP 地址的所有访客限制为每个机器人每分钟 30 个轮次。被拒绝的请求（例如重复消息或线程锁定时发送的消息）不计入此限制。要自定义该限制，请在 `AppServiceProvider` 的 `boot` 方法中定义 `converse-send` [速率限制器](/docs/{{version}}/routing#rate-limiting)：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-send', function (Request $request) {
    return Limit::perMinute(30)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('bot'));
});
```

以用户和机器人作为限制的键，可以让每个机器人拥有独立的配额。如果你的 `web` 连接使用自定义的 [`guard`](#identifying-web-users)，请从该守卫读取用户，例如 `$request->user('admin')`。返回 `Limit::none()` 可禁用轮次速率限制。由于 Converse 在轮次产生响应之前检查限制，因此 `converse-send` 不支持 `after` 限制。

你也可以同时返回多个限制。例如，将用于阻止突发请求的每分钟限制与用于限制每个用户 AI 开销的每日限制结合起来：

```php
RateLimiter::for('converse-send', function (Request $request) {
    $key = ($request->user()?->id ?: $request->ip()).'|'.$request->route('bot');

    return [
        Limit::perMinute(10)->by($key),
        Limit::perDay(200)->by($key),
    ];
});
```

当用户超出限制时，Converse 会以 `429` 响应。聊天会将 [`errorCode`](#handling-errors) 设置为 `rate_limited`，并在 `error` 中填充需要等待的秒数。`Chat` 会自动将该消息连同等待期间发送的任何消息一起重新排队，并在冷却结束后发送它们。`waitingUntil` 保存以 epoch 毫秒为单位的结束时间戳，而 `waitingSeconds` 每秒递减，以便你显示实时倒计时：

```tsx tab=React
{waitingSeconds !== null && <p>Sending again in {waitingSeconds}s.</p>}
```

```vue tab=Vue
<p v-if="waitingSeconds !== null">Sending again in {{ waitingSeconds }}s.</p>
```

Converse 还将每个用户在每个机器人上跨所有线程的并发运行轮次上限设为 3，超出该上限时会以 `429` 和错误代码 `concurrent_turn_limit` 响应。你可以在 `config/converse.php` 的 `web` 连接上使用 `concurrent_turns` 更改该上限：

```php
'web' => [
    'driver' => 'web',
    // ...
    'concurrent_turns' => 5,
],
```

将 `concurrent_turns` 设置为 `0` 可允许无限并发轮次。请勿将 Laravel 的 `throttle` 中间件添加到 `web` 连接的 `middleware` 数组中，因为它还会对流、取消和文件下载请求进行节流。

<a name="paginating-messages"></a>
### 分页加载消息

在 [Inertia](https://inertiajs.com) 应用程序中，`Converse::chat` 会将最新的 50 条消息作为 Inertia 滚动 prop 加载。使用 `perPage` 更改每页大小：

```php
'chat' => Converse::chat('assistant')->perPage(20),
```

要在用户向上滚动时加载更早的消息，请将 `infiniteScrollProps` 展开到 Inertia 的 `InfiniteScroll` 组件上，并仅在其内部包裹消息：

```tsx tab=React
import { InfiniteScroll } from "@inertiajs/react";

<Chat chat={chat}>
    {({ messages, infiniteScrollProps }) => (
        <InfiniteScroll {...infiniteScrollProps!}>
            {messages.map((message) => (
                <article key={message.key}>{message.content}</article>
            ))}
        </InfiniteScroll>
    )}
</Chat>
```

```vue tab=Vue
<script setup lang="ts">
import { InfiniteScroll } from "@inertiajs/vue3";
</script>

<template>
    <Chat :chat v-slot="{ messages, infiniteScrollProps }">
        <InfiniteScroll v-bind="infiniteScrollProps!">
            <article v-for="message in messages" :key="message.key">
                {{ message.content }}
            </article>
        </InfiniteScroll>
    </Chat>
</template>
```

在 Inertia 之外，`infiniteScrollProps` 为 `null`，聊天 props 只包含最新一页的消息。由于 `Converse::chat` 返回的 `ChatProps` 对象实现了 `Arrayable` 和 `Jsonable`，你也可以将其传递给 Blade 视图，或从路由以 JSON 形式返回。

<a name="starting-new-threads"></a>
### 发起新线程

将 `new: true` 传给 `Converse::chat` 可启动一个新线程，而不是恢复用户最新的线程。要构建“New conversation”按钮，请添加一个 POST 路由，将 `new_conversation` 闪存到会话并重定向回聊天，然后将该会话标记转发给 `Converse::chat`：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function (Request $request) {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware('auth')->name('chat');

Route::post('/chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware('auth')->name('chat.new');
```

由于闪存的值只持续一个请求，该重定向会打开一个新线程。一旦用户在其中发送了消息，重新加载页面就会恢复该新线程。

在 Inertia 页面上，请将该按钮包裹在 Inertia 的 `Form` 组件中，并在提交时重置 `chat.messages`。否则，`InfiniteScroll` 会在同页面访问之间保留其滚动状态，并显示上一个线程的旧消息：

```tsx tab=React
import { Form } from "@inertiajs/react";

<Form action="/chat/new" method="post" options={{ reset: ["chat.messages"] }}>
    <button type="submit">New conversation</button>
</Form>
```

```vue tab=Vue
<script setup lang="ts">
import { Form } from "@inertiajs/vue3";
</script>

<template>
    <Form action="/chat/new" method="post" :options="{ reset: ['chat.messages'] }">
        <button type="submit">New conversation</button>
    </Form>
</template>
```

<a name="sending-messages-from-the-browser"></a>
### 从浏览器发送消息

除了使用 `composer` 之外，你还可以使用聊天的 `send` 函数以编程方式发送消息。默认情况下，在轮次运行期间发送的消息会在浏览器中等待，直到该轮次结束。`queued` 会暴露这些待处理的消息，而重新加载页面会丢弃它们，因为它们只存在于浏览器内存中。

使用 `Chat` 上的 `queue` prop 控制轮次中途消息的行为：

<div class="content-list" markdown="1">

- `queue`：保留消息，直到当前轮次结束。这是默认行为。
- `drop`：丢弃消息。
- `interrupt`：停止当前轮次并发送新消息。

</div>

例如，要在用户发送新消息时中断正在进行的回复：

```tsx tab=React
<Chat chat={chat} queue="interrupt">
```

```vue tab=Vue
<Chat :chat queue="interrupt">
```

当消息被丢弃时，`send` 解析为 `false`。被中断的轮次会在下一个流式事件处停止，不过你的 AI 服务提供者仍会对已生成的 token 计费。

要让用户手动停止回复，请调用 `cancel`。已经流式传输的任何部分答案都会保留在屏幕上。

网页聊天仅在轮次运行期间从服务器读取更新，因此从其他浏览器标签页或设备发送的消息通常会在下一次发送或重新加载时出现。要更早地拉取更新，请通过 `Chat` 上的 ref 调用 `sync`，例如在收到[广播事件](/docs/{{version}}/broadcasting)时：

```tsx tab=React
import { Chat, type ChatPayload, type ChatRef } from "@laravel/converse-react";
import { useRef } from "react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const conversation = useRef<ChatRef>(null);

    function onThreadChanged() {
        conversation.current?.sync();
    }

    return <Chat chat={chat} ref={conversation}>{/* ... */}</Chat>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat, type ChatPayload } from "@laravel/converse-vue";
import { useTemplateRef } from "vue";

defineProps<{ chat: ChatPayload }>();

const conversation = useTemplateRef("conversation");

function onThreadChanged() {
    conversation.value?.sync();
}
</script>

<template>
    <Chat ref="conversation" :chat>
        <!-- ... -->
    </Chat>
</template>
```

Converse 在轮次开始和完成时分发 `WebTurnAccepted` 和 `WebTurnFinished`。这两个事件都暴露 `thread` 和 `owner`，因此你可以在所有者的私有频道上广播一个轻量级的 ping 而不发送任何载荷，因为 `sync` 会直接从线程流中获取新事件：

```php
use App\Models\User;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Laravel\Converse\Events\WebTurnAccepted;
use Laravel\Converse\Events\WebTurnFinished;

Event::listen(function (WebTurnAccepted|WebTurnFinished $event) {
    $owner = $event->owner();

    if ($owner instanceof User) {
        Broadcast::private("App.Models.User.{$owner->id}")->as('ChatUpdated')->send();
    }
});
```

在你的页面上使用 Laravel Echo 监听 `.ChatUpdated` 并调用 `onThreadChanged`。由于 `$event->owner()` 对访客返回 `null`，此示例只会向已登录的用户广播。

在 `WebTurnAccepted` 上，`isFirstTurn()` 对于全新线程中的第一条消息返回 `true`，当你想要刷新侧边栏中的对话列表时这很有用。

<a name="sending-files-from-the-browser"></a>
### 从浏览器发送文件

composer 可以在消息草稿旁附加文件。当用户选择或粘贴文件时调用 `composer.addFiles`，使用 `composer.removeFile` 移除某个文件，并读取 `composer.files` 来渲染待处理的附件。提交 composer 会随草稿一起发送附加的文件：

```tsx tab=React
<form
    onSubmit={(event) => {
        event.preventDefault();
        composer.submit();
    }}
>
    <input
        type="file"
        multiple
        accept={composer.accept}
        onChange={(event) => {
            composer.addFiles(event.target.files ?? []);
            event.target.value = "";
        }}
    />

    {composer.files.map((file, index) => (
        <button
            key={`${file.name}-${index}`}
            type="button"
            onClick={() => composer.removeFile(file)}
        >
            Remove {file.name}
        </button>
    ))}

    <input
        value={composer.draft}
        onChange={(event) => composer.setDraft(event.target.value)}
    />

    <button type="submit">Send</button>
</form>
```

```vue tab=Vue
<script setup lang="ts">
function pickedFiles(event: Event): File[] {
    const input = event.target as HTMLInputElement;
    const files = Array.from(input.files ?? []);

    input.value = "";

    return files;
}
</script>

<template>
    <form @submit.prevent="composer.submit()">
        <input
            type="file"
            multiple
            :accept="composer.accept"
            @change="composer.addFiles(pickedFiles($event))"
        />

        <button
            v-for="(file, index) in composer.files"
            :key="`${file.name}-${index}`"
            type="button"
            @click="composer.removeFile(file)"
        >
            Remove {{ file.name }}
        </button>

        <input v-model="composer.draft" />

        <button type="submit">Send</button>
    </form>
</template>
```

每次选择后清空文件输入框，可以让用户再次选择同一个文件。

`composer.accept` 为文件输入框的 `accept` 属性提供允许的 MIME 类型。composer 还会在添加文件时根据你的[附件限制](#attachments)验证文件，以便在上传之前捕获无效文件，并在 `composer.rejectedFiles` 中列出被拒绝的文件及其原因：

```tsx tab=React
{composer.rejectedFiles.map(({ file, reason }, index) => (
    <p key={`${file.name}-${index}`}>
        {file.name}: {reason}
    </p>
))}
```

```vue tab=Vue
<p
    v-for="({ file, reason }, index) in composer.rejectedFiles"
    :key="`${file.name}-${index}`"
>
    {{ file.name }}: {{ reason }}
</p>
```

由于浏览器仅根据文件名推断 MIME 类型，composer 会放行文本文件以及未报告 MIME 类型的文件，交由服务器端的 Converse 检查文件内容。

你也可以将文件直接传给 `send`，并且消息可以只包含文件而没有文本：

```ts
send("Here is the receipt.", { files: [file] });
```

附加的文件会立即作为 `file` 片段出现在用户的消息上。其 `url` 属性对于新发送的文件保存浏览器对象 URL，对于已存储的文件则保存带签名的下载 URL。签名 URL 仅线程的所有者可以访问，默认在一天后过期，或者按照 `config/converse.php` 的 `attachments` 数组中的 `url_ttl` 秒数过期。浏览器会内联显示图像、音频和视频，并下载其他文件类型。

Converse 会将浏览器上传的文件保存到你的附件磁盘，与[来自其他平台的附件](#attachments)一并存放。处理器通过 `$message->attachments()` 读取它们，而[智能体](#ai-agents)会将其作为提示附件接收。由于队列 worker 写入每个文件，而 Web 服务器将其提供给浏览器，当它们运行在不同服务器上时，请配置诸如 S3 的[对象存储](#database-and-cache)。

服务器同样会强制执行你的[附件限制](#attachments)，并以 `422` 响应拒绝无效的上传。`validationErrors` 会按 `files.0`、`files.1` 等键列出每个文件的错误，而诸如超出文件数量之类的整体上传错误则列在 `files` 下。由于只有普通消息可以携带文件，将文件附加到[审批响应](#approving-tools-in-the-browser)或斜杠命令也会以 `422` 响应验证失败。

浏览器会将带文件的消息作为 multipart 请求提交。PHP 会丢弃大于 `upload_max_filesize` 的文件，而 PHP 的 `post_max_size` 和 Web 服务器的请求体限制（例如 Nginx 的 `client_max_body_size`）会以 `413` 拒绝过大的请求。请确保这些服务器限制至少与你在 `config/converse.php` 中允许的最大文件和消息大小一样大。

<a name="approving-tools-in-the-browser"></a>
### 在浏览器中审批工具

当智能体因[工具审批](#tool-approvals)而暂停时，其消息状态会变为 `awaiting_approval`，并且 `message.approvals` 会列出每个等待中的工具调用。在该消息上渲染待处理的审批，并将 **Approve** 和 **Reject** 按钮连接到 `approve` 和 `reject`：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, can, approve, reject, streaming }) =>
        messages.map((message) => (
            <article key={message.key}>
                <p>{message.content}</p>

                {can.approve &&
                    message.approvals.map((approval) => (
                        <div key={approval.id}>
                            <p>{approval.tool}</p>
                            {approval.reason && <p>{approval.reason}</p>}

                            <button disabled={streaming} onClick={() => approve(approval.id)}>
                                Approve
                            </button>

                            <button disabled={streaming} onClick={() => reject(approval.id)}>
                                Reject
                            </button>
                        </div>
                    ))}
            </article>
        ))
    }
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, can, approve, reject, streaming }">
    <article v-for="message in messages" :key="message.key">
        <p>{{ message.content }}</p>

        <template v-if="can.approve">
            <div v-for="approval in message.approvals" :key="approval.id">
                <p>{{ approval.tool }}</p>
                <p v-if="approval.reason">{{ approval.reason }}</p>

                <button :disabled="streaming" @click="approve(approval.id)">Approve</button>
                <button :disabled="streaming" @click="reject(approval.id)">Reject</button>
            </div>
        </template>
    </article>
</Chat>
```

由于处理器机器人从不会因工具审批而暂停，因此对于处理器机器人，`can.approve` 为 `false`。

聊天的 `pendingApprovals` 值还会暴露最新等待中消息上的审批，因此你可以在消息记录之外渲染审批提示，例如在消息表单上方。

当一个轮次同时因多个工具调用而暂停时，`approve` 和 `reject` 会将每个决定收集到以审批 ID 为键的 `decisions` 中，并在每个工具调用都有答案后一起发送所有决定。使用 `decisions` 显示用户已经回答的项目：

```tsx tab=React
{decisions[approval.id] && <p>Waiting for the other approvals...</p>}
```

```vue tab=Vue
<p v-if="decisions[approval.id]">Waiting for the other approvals...</p>
```

要在一次调用中提交每个决定，请向 `respond` 传递一个审批 ID 的映射：

```ts
await respond({
    "call-1": { action: "approve" },
    "call-2": { action: "reject" },
});
```

当网页轮次因审批而暂停时，Converse 会分发 `WebApprovalRequested`，当浏览器提交其决定时会分发 `WebApprovalResolved`。两个事件都暴露 `thread` 和 `approvals`，并且 `WebApprovalResolved` 提供 `decisionFor` 以查看特定审批的决定。

<a name="reacting-to-the-chat"></a>
### 对聊天做出回应

`Chat` 上的 `onToolResult` 回调会在工具调用返回结果后立即触发。当智能体的工具修改了应用程序数据时，请使用 `onToolResult` 刷新受影响的 Inertia props：

```tsx tab=React
<Chat chat={chat} onToolResult={() => router.reload({ only: ["todos"] })}>
```

```vue tab=Vue
<Chat :chat :on-tool-result="() => router.reload({ only: ['todos'] })">
```

该回调会接收工具调用片段，其中包含 `toolName`、`input`、`output`、`errorText` 和 `state`（取值为 `complete`、`error` 或 `denied`）。对于需要[审批](#approving-tools-in-the-browser)的工具，`onToolResult` 会在用户解决审批之后运行。

`onFinish` 回调会在每个轮次结束时接收机器人的消息。由于等待审批也会结束当前轮次，因此 `message.status` 可能为 `awaiting_approval`：

```tsx tab=React
<Chat chat={chat} onFinish={(message) => console.log(message.content)}>
```

```vue tab=Vue
<Chat :chat :on-finish="(message) => console.log(message.content)">
```

一旦聊天读取到从其他标签页或设备发送的轮次（例如在调用 [`sync`](#sending-messages-from-the-browser) 之后），这两个回调也会触发。如果某个标签页在这些事件被[修剪](#pruning-threads)之后重新连接，聊天会从存储的记录中追赶进度，而不会调用任一回调。

对于更底层的集成，`onEvent` 会在每个原始 AG-UI 事件流入时接收它。

<a name="handling-errors"></a>
### 处理错误

当请求失败时，用户的消息会留在屏幕上，而 `error` 保存错误消息。调用 `retry` 可重新发送失败的请求，调用 `clearError` 可将其关闭。由于处理器机器人不会重放失败的轮次，请在渲染重试按钮之前检查 `can.retry`：

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, error, can, retry, clearError }) => (
        <>
            {/* ... */}

            {error && (
                <div>
                    <p>{error}</p>

                    {can.retry && <button onClick={() => retry()}>Retry</button>}

                    <button onClick={() => clearError()}>Dismiss</button>
                </div>
            )}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, error, can, retry, clearError }">
    <!-- ... -->

    <div v-if="error">
        <p>{{ error }}</p>

        <button v-if="can.retry" @click="retry()">Retry</button>

        <button @click="clearError()">Dismiss</button>
    </div>
</Chat>
```

除了 `error` 之外，`errorCode` 还提供了一个机器可读的代码，例如当用户回答一个已不再等待中的审批时为 `approval_mismatch`。当服务器以 `422` 拒绝请求时（例如上传超出你的[附件限制](#attachments)），`validationErrors` 保存以字段名为键的错误。调用 `clearError` 会重置这三个值。

要在每次请求失败时运行副作用，请向 `Chat` 传递一个 `onError` 回调：

```tsx tab=React
<Chat chat={chat} onError={(error) => console.error(error)}>
```

```vue tab=Vue
<Chat :chat :on-error="(error) => console.error(error)">
```

<a name="identifying-web-users"></a>
### 识别网页用户

默认情况下，Converse 会将每个网页聊天与登录到你应用程序默认认证守卫的用户关联起来。要使用其他守卫（例如管理面板的守卫），请在 `config/converse.php` 的 `web` 连接上设置 `guard`，并使用匹配的中间件（例如 `auth:admin`）保护你的聊天页面路由：

```php
'guard' => 'admin',
```

如果网页聊天应限定为 `User` 模型以外的对象（例如 `TeamMember`），请在 `AppServiceProvider` 的 `boot` 方法中使用 `Converse::resolveUsersUsing` 注册一个闭包。该闭包接收传入的 `Request` 和 web 连接名称：

```php
use App\Models\TeamMember;
use Illuminate\Http\Request;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::resolveUsersUsing(function (Request $request, string $connection): ?TeamMember {
        return $request->user()?->currentTeamMember;
    });
}
```

你的解析器必须返回一个 Eloquent 模型或一个具有 `id` 属性的对象，并且它应只返回当前请求有权以其身份聊天的参与者。注册解析器后，Converse 会忽略连接的 `guard` 选项，因此在闭包内请从你需要的任何守卫读取用户，例如 `$request->user('admin')`。

你的解析器也会在使用 `--user` 的[终端聊天](#chatting-from-the-terminal)期间运行。在这种情况下，Converse 会传入终端连接名称，以及一个请求，其 `user` 方法返回从该守卫加载的用户。

在 `web` 连接上，每个机器人事件的 `user` 方法返回一个由已解析模型的键和 `name` 属性构建的 `Laravel\Converse\User`。要自定义这些字段，请在你的 `User` 模型或解析器返回的模型上定义 `toConverseUser`：

```php
use Laravel\Converse\User as ConverseUser;

/**
 * Get the Converse representation of the user.
 */
public function toConverseUser(): ConverseUser
{
    return new ConverseUser(
        id: (string) $this->getKey(),
        name: $this->name,
        username: $this->email,
    );
}
```

<a name="allowing-guests"></a>
### 允许访客

默认情况下，Converse 会阻止未登录访客发出的网页聊天请求。要允许 `web` 连接上的访客，请在 `config/converse.php` 中将 `guests` 设置为 `true`，或在 `.env` 中设置 `CONVERSE_WEB_GUESTS=true`：

```php
'guests' => true,
```

由于访客聊天会为任何访客运行你的智能体，Converse 会自动应用 [`converse-send` 速率限制器](#limiting-turns)，限制为每个会话每分钟 10 个轮次、每个 IP 地址每分钟 30 个轮次。你可以在 `converse-send` 中收紧这些限制，或降低连接上的 `concurrent_turns`。

请从聊天页面路由中移除 `auth` 和 `verified` 中间件，以便访客可以加载该页面。Converse 会将每个访客的线程限定在其会话内，并且每个机器人事件的 `user` 方法都会返回匿名用户。

要在不开放整个连接的情况下为单个机器人允许访客，请在 `routes/bot.php` 中调用 `allowGuests`。它的优先级高于连接的 `guests` 选项：

```php
use App\Ai\Agents\SalesAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('sales', SalesAgent::class)
    ->connection('web')
    ->allowGuests();
```

传入 `false` 可在连接允许访客的情况下仍阻止特定机器人的访客：

```php
use App\Ai\Agents\BillingAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('billing', BillingAgent::class)
    ->connection('web')
    ->allowGuests(false);
```

由于每个 web 连接会注册独立的路由和选项，你还可以定义一个具有更严格限制（例如更少的并发轮次）的专用 `guest` 连接，同时让已登录用户继续使用 `web`：

```php
'guest' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guests' => true,
    'concurrent_turns' => 1,
],
```

在 `routes/bot.php` 中将你的机器人注册到这两个连接上，并在公共页面上向 `Converse::chat` 传入 `connection: 'guest'`：

```php
Converse::agent('sales', SalesAgent::class)
    ->connection('web', 'guest');
```

```php
'chat' => Converse::chat('sales', connection: 'guest'),
```

<a name="building-your-own-chat"></a>
### 构建自己的聊天界面

`Chat` 组件是渲染网页聊天的推荐方式。在底层，它封装了 React 中的 `useChat` 钩子和 Vue 中的可组合，它们暴露相同的聊天状态和操作而不渲染标记。当你希望完全控制组件结构、自行接入 composer 和[消息记录滚动](#scrolling-the-transcript)时，请直接调用 `useChat`：

```tsx tab=React
import { useChat, type ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const { messages, send, status } = useChat(chat);

    // ...
}
```

```vue tab=Vue
<script setup lang="ts">
import { useChat, type ChatPayload } from "@laravel/converse-vue";

const props = defineProps<{ chat: ChatPayload }>();

const { messages, send, status } = useChat(() => props.chat);
</script>
```

在 Vue 中，请将聊天载荷作为 getter 传入，以便部分 Inertia 重新加载和更早的消息分页能够响应式地更新消息记录。要了解 `useChat` 接受的所有选项，请查看 [React 包 README](https://github.com/laravel/converse/tree/1.x/packages/react#readme) 或 [Vue 包 README](https://github.com/laravel/converse/tree/1.x/packages/vue#readme)。

<a name="custom-drivers"></a>
## 自定义驱动程序

要集成另一个聊天平台，请在 `AppServiceProvider` 的 `boot` 方法中使用 `Converse::extend` 注册自定义驱动程序：

```php
use App\Bots\Drivers\DiscordDriver;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::extend('discord', fn ($app, array $config) => new DiscordDriver($config));
}
```

然后在 `config/converse.php` 中配置一个使用该驱动的连接：

```php
'connections' => [
    'discord' => [
        'driver' => 'discord',
        'bot_token' => env('DISCORD_BOT_TOKEN'),
    ],
],
```

扩展 `Laravel\Converse\Drivers\Driver` 并实现 `events`（将传入的 webhook 载荷转换为机器人事件）和 `sendMessage`。要接收 webhook，还需实现 `ReceivesWebhooks` 并在 `verify` 中验证请求的真实性：

```php
<?php

namespace App\Bots\Drivers;

use Illuminate\Http\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Contracts\Drivers\ReceivesWebhooks;
use Laravel\Converse\Drivers\Driver;
use Laravel\Converse\Markdown;
use Laravel\Converse\SentMessage;
use Laravel\Converse\Thread;

class DiscordDriver extends Driver implements ReceivesWebhooks
{
    /**
     * Determine if the incoming webhook is authentic.
     */
    public function verify(Request $request): bool
    {
        // ...
    }

    /**
     * Convert the webhook payload into bot events.
     */
    public function events(array $payload): iterable
    {
        // ...
    }

    /**
     * Send a message to the given thread.
     */
    public function sendMessage(Thread $thread, Card|Markdown|string $content): SentMessage
    {
        // ...
    }
}
```

驱动程序的连接配置可通过 `$this->config` 获取。

在 `events` 中，为每条传入消息产出一个机器人事件。使用 `withId` 附加平台的消息 ID、使用 `withEventId` 附加事件 ID，以便 Converse 可以对重复的 webhook 去重；对于机器人自己发送的消息，在 `User` 上传入 `isSelf: true`，以便 Converse 忽略它们：

```php
use DateTimeImmutable;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

/**
 * Convert the webhook payload into bot events.
 */
public function events(array $payload): iterable
{
    $author = $payload['author'];

    yield Message::make(
        new Thread($this->connection(), $payload['channel_id']),
        $payload['content'],
        new User($author['id'], name: $author['username'], isSelf: $author['id'] === $this->config['bot_id']),
        new DateTimeImmutable($payload['timestamp']),
    )->withId($payload['id'])->withEventId($payload['event_id']);
}
```

为你的平台支持的每个功能实现 `Laravel\Converse\Contracts\Drivers` 中对应的接口。每个接口都会启用其匹配的[能力](#capabilities)，例如 `SupportsEditMessages` 启用 `Capability::EditMessage`。还有两个额外的接口用于自定义 webhook 和智能体行为：

<div class="content-list" markdown="1">

- `SupportsCreateInlineResponses`：对于需要立即返回 HTTP 响应的 webhook（例如平台验证挑战），从 `createInlineResponse` 返回一个即时 HTTP 响应。
- `SuppliesAgentHistory`：告知 Converse 智能体已经从其他地方（例如存储的对话）接收其消息历史，以便 Converse 不注册 `ListMessages` 工具。

</div>

你还可以实现 `ProvidesSetup`，使 `php artisan converse:setup` 能够以交互方式配置你的平台。其 `setup` 方法接收一个 `Laravel\Converse\Setup` 辅助对象，并可以使用 [Laravel Prompts](/docs/{{version}}/prompts) 收集凭据：

```php
use Laravel\Converse\Setup;

use function Laravel\Prompts\password;

/**
 * Connect the platform to the bot.
 */
public function setup(Setup $setup): void
{
    $token = password('Bot token', required: true);

    $setup->writeEnvironment([
        'bot_token' => $token,
        'webhook_secret' => $setup->webhookSecret(),
    ]);

    // Register $setup->webhookUrl() with the platform using $token...
}
```

`$setup->webhookUrl()` 会提示输入应用程序的公共 URL，并返回机器人的 webhook URL。`$setup->webhookSecret()` 返回已配置的密钥或生成一个新的随机密钥。`$setup->writeEnvironment()` 使用连接和键名（例如 `DISCORD_BOT_TOKEN`）将每个更改的值写入 `.env`，并更新运行时配置数组，不过当前驱动程序实例会保留其原始的 `$this->config`。

<a name="pruning-threads"></a>
## 修剪线程

Converse 会保留线程和网页聊天事件 `CONVERSE_STORAGE_RETENTION` 天，默认值为 60。任何没有活动订阅且在该天数内没有任何活动的线程，会连同其消息和已存储的附件一起变为可修剪。Converse 不会修剪 AI SDK 存储的独立对话。

`Thread` 和 `ThreadEvent` 都是[可修剪的 Eloquent 模型](/docs/{{version}}/eloquent#pruning-models)。由于 `model:prune` 只会发现 `app/Models` 下的模型，因此在 `routes/console.php` 中调度修剪时，请显式传入 Converse 的模型。如果你的应用程序不使用[网页聊天](#web-chat)，只需传入 `Thread::class`：

```php
use Illuminate\Support\Facades\Schedule;
use Laravel\Converse\Models\Thread;
use Laravel\Converse\Models\ThreadEvent;

Schedule::command('model:prune', [
    '--model' => [ThreadEvent::class, Thread::class],
])->daily();
```

<a name="testing"></a>
## 测试

在测试套件中，你不希望机器人调用真实的 Slack 或 Telegram API。调用 `Converse::fake()` 可在内存中捕获发出的消息，使用 `Converse::incoming()` 分发传入事件，并针对该 fake 进行断言。

由于 Converse 会将传入的消息持久化到你的数据库并在你的队列上运行轮次，因此在测试中请使用 `RefreshDatabase` 和 `sync` 队列驱动程序：

```php tab=Pest
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

test('the bot replies to a mention', function () {
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
});
```

```php tab=PHPUnit
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

public function test_the_bot_replies_to_a_mention(): void
{
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
}
```

该机器人必须已经注册在事件所属的连接上。字符串断言匹配任何包含给定文本的已记录消息，卡片按其回退文本匹配，附件在没有说明文字时按其文件名匹配，而临时消息会作为已发送消息记录。该 fake 提供以下断言：

```php
use Laravel\Converse\Enums\Emoji;

// Assert a message was sent...
$fake->assertSent('Hello, Jane!');
$fake->assertSentCount(1);
$fake->assertNothingSent();

// Assert a message was edited or deleted...
$fake->assertEdited('approved');
$fake->assertDeleted();

// Assert a reaction was added or removed...
$fake->assertReactionAdded(Emoji::Eyes);
$fake->assertReactionRemoved(Emoji::Eyes);

// Assert an attachment or a direct message was sent...
$fake->assertAttachmentSent();
$fake->assertDirectMessageSent('slack', 'U0000001');

// Assert a typing indicator status was shown...
$fake->assertStatus('Searching the docs...');

// Assert a tool approval was requested or resolved...
$fake->assertApprovalRequested();
$fake->assertApprovalRequested('SendMessage');
$fake->assertApprovalResolved(approved: true);
```

大多数断言也有对应的否定形式，包括 `assertNotSent`、`assertNotEdited`、`assertNotDeleted`、`assertReactionNotAdded`、`assertAttachmentNotSent` 和 `assertNoApprovalRequested`。

要进行更精细的断言，请向 `assertSent`、`assertNotSent`、`assertEdited`、`assertNotEdited`、`assertAttachmentSent`、`assertAttachmentNotSent` 或 `assertDirectMessageSent` 传入闭包。该闭包接收消息内容（可以是字符串、`Markdown` 或 `Card`），以及目标 `Thread`：

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Thread;

$fake->assertSent(function (mixed $content, Thread $thread) {
    return $content instanceof Card && $thread->channel()->id() === 'C0123456789';
});
```

要在不调用 AI 服务提供者的情况下测试智能体机器人，请在发送事件之前[伪造智能体](/docs/{{version}}/ai-sdk#testing-agents)：

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

SupportAgent::fake(['Hello, Jane!']);

$fake = Converse::fake();

Converse::incoming('support', Message::make(
    new Thread('slack', 'C0123456789'),
    'Hello @support',
    new User('U0000001', name: 'Jane'),
    now()->toDateTimeImmutable(),
)->withMention());

$fake->assertSent('Hello, Jane!');
```

要测试按钮点击，请向其处理器实现了 `HandlesActions` 的机器人发送一个 `Action` 事件，例如[组合智能体与处理器的示例](#combining-agents-and-handlers)中的 `SupportBot`：

```php
use Laravel\Converse\BotEvents\Action;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

Converse::incoming('support', new Action(
    new Thread('slack', 'C0123456789'),
    'approve-refund',
    new User('U0000001', name: 'Jane'),
    value: '1042',
    messageId: '1712345678.000100',
));

$fake->assertEdited('approved');
```

当智能体的工具查找用户或下载附件时，请使用 `withUsers` 和 `withAttachmentContents` 为 fake 提供种子数据。`withUsers` 和 `withChannels` 还提供由[定时轮次](#scheduled-turns)解析的 `@user` 和 `#channel` 目标位置：

```php
use Laravel\Converse\Channel;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\User;

$fake = Converse::fake()
    ->withUsers(new User('U0000001', name: 'Jane', username: 'jane'))
    ->withChannels(new Channel('C0123456789', '#support'))
    ->withAttachmentContents('F0000001', 'Invoice contents');
```

<a name="testing-web-chats"></a>
### 测试网页聊天

由于[网页聊天](#web-chat)通过 HTTP 接收消息，请以已认证用户的身份向机器人的 `web` 路由发送 POST 请求，并从 `Converse::chat` 读取结果消息来测试它：

```php tab=Pest
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

test('the assistant answers in the web chat', function () {
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('Hello, Jane!');
});
```

```php tab=PHPUnit
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

public function test_the_assistant_answers_in_the_web_chat(): void
{
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    $this->assertSame('Hello, Jane!', $messages->firstWhere('role', 'assistant')['content']);
}
```

使用 `sync` 队列驱动时，轮次会在 HTTP 请求返回之前完成。
