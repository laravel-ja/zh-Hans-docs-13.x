# Agent Kit

- [介绍](#introduction)
- [创建应用程序](#creating-an-application)
    - [配置你的 AI 提供者](#configuring-your-ai-provider)
    - [应用程序结构](#application-structure)
- [构建你的第一个智能体](#building-your-first-agent)
    - [编写指令](#writing-the-instructions)
    - [为智能体提供工具](#giving-the-agent-a-tool)
    - [注册机器人](#registering-the-bot)
    - [与智能体聊天](#chatting-with-the-agent)
    - [评估智能体](#evaluating-the-agent)
    - [部署智能体](#deploying-the-agent)
    - [将智能体连接到 Slack](#connecting-the-agent-to-slack)
- [后续步骤](#next-steps)

<a name="introduction"></a>
## 介绍

[Agent Kit](https://github.com/laravel/agent-kit) 是一个 Laravel 入门套件，用于构建在 Slack、Telegram、GitHub 和 Microsoft Teams 中与你的团队协作的 AI 智能体。它汇集了用于编写智能体和工具的 [Laravel AI SDK](/docs/{{version}}/ai-sdk)、用于将它们连接到聊天平台的 [Laravel Converse](/docs/{{version}}/converse)，以及用于调用外部 MCP 服务器上工具的 [Laravel MCP](/docs/{{version}}/mcp)。对话记忆、Webhooks 路由和队列处理均已配置好，因此你可以专注于智能体所做的事情。

Agent Kit 不包含网页前端或用户认证。如果你希望用户在自己应用程序的页面上与智能体聊天，请从 Laravel 的全栈[入门套件](/docs/{{version}}/starter-kits)开始，并改用 Converse [网页聊天指南](/docs/{{version}}/converse#web-chat)。

<a name="creating-an-application"></a>
## 创建应用程序

Agent Kit 需要 PHP 8.4 或更高版本。使用 Composer 的 `create-project` 命令创建一个新应用程序：

```shell
composer create-project laravel/agent-kit my-agent
```

此命令会安装应用程序的依赖项、创建其 `.env` 文件和 SQLite 数据库、生成应用程序密钥，并运行数据库迁移。然后它会运行 [Laravel Boost](/docs/{{version}}/boost) 安装程序，该程序会询问你使用哪些编程智能体（例如 Claude Code 或 Cursor），并为 AI SDK、Converse 和 Agent Kit 设置 AI 指南。

<a name="configuring-your-ai-provider"></a>
### 配置你的 AI 提供者

新应用程序默认使用 OpenAI。将你的 OpenAI API 密钥添加到 `.env`：

```ini
OPENAI_API_KEY=sk-your-key
```

你可以使用 [AI SDK 支持](/docs/{{version}}/ai-sdk#provider-support)的任何提供者。例如，如果你更愿意使用 Anthropic，请在 `.env` 中设置 `ANTHROPIC_API_KEY`，并将 `config/ai.php` 中的 `default` 选项改为 `anthropic`。

<a name="application-structure"></a>
### 应用程序结构

Agent Kit 遵循 Laravel 的[目录结构](/docs/{{version}}/structure)，针对智能体进行了精简，并添加了一些内容：

<div class="content-list" markdown="1">

- `app/Ai/Agents` 存放你的智能体。新应用程序初始包含一个 `Assistant` 智能体。
- `app/Ai/Tools` 存放智能体可以调用的工具。Artisan 在你第一次运行 `make:tool` 时创建此目录。
- `routes/bot.php` 注册将智能体连接到聊天平台的机器人。
- `tests/Evals` 存放你的评估，它们会向智能体发送真实提示并对其回答进行评分。

</div>

<a name="building-your-first-agent"></a>
## 构建你的第一个智能体

为了了解各个部分如何协同工作，我们将构建一个在 Slack 中回答问题的天气智能体。你将编写它的指令，为它提供一个查询实时天气数据的工具，在终端中与它聊天，通过评估验证其回答，并将其连接到 Slack。

<a name="writing-the-instructions"></a>
### 编写指令

新应用程序在 `app/Ai/Agents/Assistant.php` 中有一个 `Assistant` 智能体。该类定义了智能体遵循的指令以及它可以调用的工具：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a helpful assistant.
        MD;
    }

    /**
     * Get the tools available to the agent.
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        return [
            // ...Mcp::client('github')->tools(),
        ];
    }
}
```

[`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) trait 会将每次对话存储到你的数据库中，因此智能体会在其对话历史中保留 Slack 线程中的先前消息。

智能体的 `instructions` 方法可以返回一个普通字符串或一个 [Blade 视图](/docs/{{version}}/blade)。返回视图可以让你将实时应用程序数据（例如今天的日期）直接包含在提示中。由于新应用程序不包含 `resources` 目录，请创建 `resources/views/instructions/assistant.blade.php`：

```blade
You are a weather assistant for a team spread across many cities.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

接下来，更新 `app/Ai/Agents/Assistant.php`，使其 `instructions` 方法返回该视图：

```php
/**
 * Get the instructions that the agent should follow.
 */
public function instructions(): Stringable|string
{
    return view('instructions.assistant');
}
```

<a name="giving-the-agent-a-tool"></a>
### 为智能体提供工具

工具让智能体可以查询实时数据并执行操作。没有工具时，模型只能依靠训练期间学到的内容，因此无法查看今天的天气。使用 `make:tool` Artisan 命令生成一个天气工具：

```shell
php artisan make:tool CurrentWeatherTool
```

每个工具定义三个方法：`description` 说明工具的作用，`schema` 声明它接受的参数，`handle` 在模型调用它时运行。此工具从 [Open-Meteo](https://open-meteo.com) 获取实时天气数据，该服务免费且不需要 API 密钥。请将 `app/Ai/Tools/CurrentWeatherTool.php` 替换为以下内容：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Http;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class CurrentWeatherTool implements Tool
{
    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'Get the current weather in a city.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        $city = $request->string('city')->trim()->toString();

        $place = Http::get('https://geocoding-api.open-meteo.com/v1/search', [
            'name' => $city,
            'count' => 1,
        ])->json('results.0');

        if ($place === null) {
            return "No city named [{$city}] could be found. Ask the user to confirm the spelling.";
        }

        $current = Http::get('https://api.open-meteo.com/v1/forecast', [
            'latitude' => $place['latitude'],
            'longitude' => $place['longitude'],
            'current' => 'temperature_2m,wind_speed_10m',
        ])->json('current');

        return "{$place['name']}, {$place['country']}: {$current['temperature_2m']}°C, wind {$current['wind_speed_10m']} km/h.";
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'city' => $schema->string()
                ->description('The city to look up, such as "Lisbon" or "Austin, Texas".')
                ->required(),
        ];
    }
}
```

第一个请求解析城市的坐标，第二个请求获取这些坐标处的当前温度和风速。如果 Open-Meteo 找不到该城市，工具会返回一条普通消息，以便模型请用户检查拼写。模型会读取 `description` 和 `schema` 中的参数描述，以决定何时调用该工具以及传递什么参数。

接下来，从 `tools` 方法中返回该工具，以在 `app/Ai/Agents/Assistant.php` 中注册它：

```php
use App\Ai\Tools\CurrentWeatherTool;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
    ];
}
```

AI SDK 会以类名将每个工具传递给模型，因此你可以在提示中按名称引用 `CurrentWeatherTool`。更新 `resources/views/instructions/assistant.blade.php`，要求每个天气问题都使用该工具：

```blade
You are a weather assistant for a team spread across many cities.

Use the `CurrentWeatherTool` tool before answering any question about the weather.
It is your only source, so never answer from memory.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

<a name="registering-the-bot"></a>
### 注册机器人

[机器人](/docs/{{version}}/converse#defining-bots)将智能体连接到一个或多个聊天平台。你在 `routes/bot.php` 中注册机器人，为每个机器人指定名称、智能体类以及它监听的连接。新应用程序将 `Assistant` 注册为 `assistant`，且未配置任何平台连接。替换 `routes/bot.php`，将机器人命名为 `weather` 并启用 `slack` 连接：

```php
<?php

use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack');
```

机器人的名称会成为其 Webhooks 路径的一部分，因此此机器人通过 `/converse/weather/slack` 接收 Slack 事件。连接后，机器人会回复私信和频道中的提及。有人在频道线程中提及机器人后，Converse 会将机器人订阅到该线程，因此后续回复不需要再次提及。

要验证机器人注册，请运行 `converse:list` Artisan 命令：

```shell
php artisan converse:list
```

输出会将 `weather` 列为监听 `slack` 和 `terminal` 的 `agent` 机器人。Converse 会自动为每个机器人附加 `terminal` 连接，以便你从命令行与其聊天：

```text
+---------+-------+-------------------------+-----------------+----------+-----------+
| Bot     | Kind  | Handlers                | Connections     | Debounce | Schedules |
+---------+-------+-------------------------+-----------------+----------+-----------+
| weather | agent | App\Ai\Agents\Assistant | slack, terminal | 0s       | -         |
+---------+-------+-------------------------+-----------------+----------+-----------+
```

<a name="chatting-with-the-agent"></a>
### 与智能体聊天

在将智能体连接到 Slack 之前，请使用 `converse:chat` 在本地终端中试用它。终端聊天在你的 shell 中同步运行，因此不需要队列 worker、部署或 Slack App：

```shell
php artisan converse:chat weather
```

问一个关于天气的问题。在智能体响应时，终端会打印每个工具调用及其输出，随后是智能体的回复、令牌计数和已用时间：

```text
 ┌ You ─────────────────────────────────────────────────────────┐
 │ Do I need a jacket in Lisbon?                                │
 └──────────────────────────────────────────────────────────────┘

  ⋮ is thinking...
  ⋮ Running CurrentWeatherTool...
  ⏺ CurrentWeatherTool(city: "Lisbon") 812ms
    ⎿ Lisbon, Portugal: 18.4°C, wind 12.6 km/h.

  weather ───────────────────────────────────────────────────────
  It is 18°C and breezy in Lisbon, so a light jacket is enough.

  498 tokens · 2.4s
```

输入 `exit` 或按 Escape 退出聊天。

<a name="evaluating-the-agent"></a>
### 评估智能体

由于智能体的措辞每次运行都不同，精确字符串断言很脆弱。评估会向智能体发送真实提示，并让模型对每个回答是否符合你描述的标准进行评分。Agent Kit 包含 [Pest](https://pestphp.com) 的评估插件，它提供 `toSatisfy` 预期。将 `tests/Evals/AssistantTest.php` 中的示例评估替换为针对天气智能体的测试：

```php
<?php

use App\Ai\Agents\Assistant;

it('reports the weather for a city', function () {
    expect(Assistant::class)
        ->prompt('Do I need a jacket in Lisbon?')
        ->toSatisfy('Gives the current temperature in Lisbon');
});
```

由于此评估直接向 `Assistant` 发送提示，而不是通过 Converse 线程，智能体在聊天期间不会接收到 [Converse 添加的内置工具](/docs/{{version}}/converse#agent-tools)，例如 `ListMessages`。

Pest 在正常测试运行期间会跳过评估，以便你的单元测试保持快速且免费。通过向 `test` Composer 脚本传递 `--evals` 来运行评估：

```shell
composer test -- --evals
```

> [!WARNING]
> 评估会向你的 AI 提供者发送实时请求，并默认使用 OpenAI 为每个回答评分，因此每次运行都会产生 API 费用。要使用其他提供者评分，请在 `.env` 中设置 `PEST_EVALS_LARAVEL_SCORING_PROVIDER` 和 `PEST_EVALS_LARAVEL_SCORING_MODEL`。

<a name="deploying-the-agent"></a>
### 部署智能体

在将机器人连接到 Slack 之前，你的应用程序必须可通过公共 HTTPS URL 访问，以便 Slack 验证你的 Webhooks 端点并传递事件。让智能体上线的最快方式是将其部署到 [Laravel Cloud](https://cloud.laravel.com)，该平台为每个环境提供一个带 HTTPS 的免费 `laravel.cloud` 域名，并允许你稍后绑定自定义域名。

将你的应用程序推送到 GitHub、GitLab 或 Bitbucket 上的 Git 仓库，然后基于该仓库创建一个 Laravel Cloud 应用程序。在环境的设置中，附加数据库、启用队列 worker，并在部署前添加 `OPENAI_API_KEY` 环境变量。Converse 会在你的队列中处理每个传入的 Slack 事件，因此必须运行队列 worker，机器人才能回复。

部署后，机器人的 Slack Webhooks URL 是你环境的域名加上机器人的 Webhooks 路径：

```text
https://weather-agent.laravel.cloud/converse/weather/slack
```

> [!NOTE]
> 如果你想在部署前先在 Slack 中试用智能体，请运行 `composer run dev` 以同时启动本地开发服务器和队列 worker。使用 [Expose](https://expose.dev)、[ngrok](https://ngrok.com) 或 [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) 等隧道公开该服务器，并在 `converse:setup` 询问应用程序 URL 时输入隧道的 HTTPS URL。

<a name="connecting-the-agent-to-slack"></a>
### 将智能体连接到 Slack

Converse 通过 `converse:setup` Artisan 命令将机器人连接到聊天平台。请确保你的机器人已注册在 `routes/bot.php` 的 `slack` 连接上，因为对于机器人未注册的任何连接，Converse 会在收到其 Webhooks 时以 `404` 状态码响应。为 Slack 运行设置命令：

```shell
php artisan converse:setup slack
```

该命令会引导你创建 Slack App，将其凭据写入本地 `.env` 文件，并将 Slack App 指向机器人的 Webhooks URL。将 `converse:setup` 写入的变量复制到你的 Laravel Cloud 环境变量中并重新部署。然后再次运行 `php artisan converse:setup slack` 并输入已部署的 URL。每当应用程序的 URL 发生变化时，请重新运行此命令。

接下来，通过在频道中发送 `/invite @weather` 将机器人邀请到它应读取的每个频道。机器人无需邀请即可接收私信。

现在，在你已邀请它的频道中提及 `@weather`。在 `CurrentWeatherTool` 运行期间，Slack 会显示状态 "Running CurrentWeatherTool..."，然后机器人在线程中回复。

如果你的机器人使用斜杠命令，请在 Slack App 的 **斜杠命令** 页面上添加它们，因为 `converse:setup` 不会为你创建它们。再次运行 `converse:setup slack` 也会更新现有的斜杠命令以指向新 URL。

> [!NOTE]
> 如果机器人没有回复对其的提及，请检查你的环境是否有正在运行的队列 worker，并确认已设置 `OPENAI_API_KEY`。

<a name="next-steps"></a>
## 后续步骤

现在你的天气智能体已经在 Slack 中回答问题，你可以扩展它的功能。要返回结构化输出、要求[人工工具审批](/docs/{{version}}/ai-sdk#human-tool-approval)、配置提供者故障转移，或在测试中伪造智能体，请查看 [AI SDK 文档](/docs/{{version}}/ai-sdk)。

要发送交互式卡片、处理斜杠命令或响应聊天中的消息，请查看 [Converse 文档](/docs/{{version}}/converse)。其 [AI 智能体](/docs/{{version}}/converse#ai-agents)部分介绍了 [内置智能体工具](/docs/{{version}}/converse#agent-tools)、[工具审批](/docs/{{version}}/converse#tool-approvals)和[计划轮次](/docs/{{version}}/converse#scheduled-turns)。

你也可以将机器人连接到 [Telegram](/docs/{{version}}/converse#telegram)、[GitHub](/docs/{{version}}/converse#github) 或 [Microsoft Teams](/docs/{{version}}/converse#microsoft-teams)。在 `routes/bot.php` 中添加连接：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack', 'telegram', 'github', 'teams');
```

然后为每个新连接运行 `converse:setup`，例如 `php artisan converse:setup telegram`。

Agent Kit 还内置了 [Laravel MCP](/docs/{{version}}/mcp)，并且 `config/mcp.php` 已经为 GitHub、Linear 和 Playwright 定义了客户端。要为智能体提供 [来自 MCP 服务器的工具](/docs/{{version}}/ai-sdk#mcp-tools)，请从 `app/Ai/Agents/Assistant.php` 的 `tools` 方法中返回它们：

```php
use App\Ai\Tools\CurrentWeatherTool;
use Laravel\Mcp\Facades\Mcp;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
        ...Mcp::client('github')->tools(),
    ];
}
```

`github` 客户端使用 GitHub 个人访问令牌进行认证，因此在返回其工具之前，请在 `.env` 中设置 `MCP_GITHUB_TOKEN`。
