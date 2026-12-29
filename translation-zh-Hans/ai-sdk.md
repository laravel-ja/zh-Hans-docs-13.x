# Laravel AI SDK

- [简介](#introduction)
- [安装](#installation)
    - [配置](#configuration)
    - [自定义基础 URL](#custom-base-urls)
    - [兼容 OpenAI 的服务提供者](#openai-compatible-providers)
    - [按需服务提供者](#on-demand-providers)
    - [服务提供者支持](#provider-support)
- [智能体](#agents)
    - [提示](#prompting)
    - [会话上下文](#conversation-context)
    - [结构化输出](#structured-output)
    - [附件](#attachments)
    - [流式传输](#streaming)
    - [广播](#broadcasting)
    - [队列](#queueing)
    - [工具](#tools)
    - [延迟工具加载](#deferred-tool-loading)
    - [文件存储工具](#file-storage-tools)
    - [MCP 工具](#mcp-tools)
    - [技能](#skills)
    - [服务提供者工具](#provider-tools)
    - [子智能体](#sub-agents)
    - [中间件](#middleware)
    - [匿名智能体](#anonymous-agents)
    - [智能体配置](#agent-configuration)
    - [服务提供者选项](#provider-options)
    - [提示缓存](#prompt-caching)
- [人工工具审批](#human-tool-approval)
    - [完整审批流程](#complete-approval-flow)
- [图像](#images)
- [音频（TTS）](#audio)
- [转录（STT）](#transcription)
- [文本摘要](#text-summarization)
- [嵌入](#embeddings)
    - [多模态嵌入](#multimodal-embeddings)
    - [查询嵌入](#querying-embeddings)
    - [缓存嵌入](#caching-embeddings)
- [重排序](#reranking)
    - [重排序集合](#reranking-collections)
- [分类](#classification)
    - [对图像分类](#classifying-images)
    - [是或否判定](#yes-or-no-decisions)
    - [从集合中选择](#choosing-from-collections)
- [文件](#files)
    - [在会话中使用已存储的文件](#using-stored-files-in-conversations)
- [向量存储](#vector-stores)
    - [向存储添加文件](#adding-files-to-stores)
    - [列出存储中的文档](#listing-store-documents)
- [用量](#usage)
- [故障转移](#failover)
- [测试](#testing)
    - [智能体](#testing-agents)
    - [图像](#testing-images)
    - [音频](#testing-audio)
    - [转录](#testing-transcriptions)
    - [嵌入](#testing-embeddings)
    - [重排序](#testing-reranking)
    - [分类](#testing-classification)
    - [文件](#testing-files)
    - [向量存储](#testing-vector-stores)
- [事件](#events)

<a name="introduction"></a>
## 简介

[Laravel AI SDK](https://github.com/laravel/ai) 提供了一套统一且富有表现力的 API，用于与 OpenAI、Anthropic、Gemini 等 AI 服务提供者交互。借助 AI SDK，你可以构建带有工具和结构化输出的智能体、生成图像、合成并转录音频、创建向量嵌入等等——所有这些都通过一致且对 Laravel 友好的接口完成。

要将你的智能体连接到 Slack、Telegram、GitHub 或网页聊天，请使用 [Laravel Converse](/docs/{{version}}/converse)。要创建一个所有组件都已连接好的全新智能体，请使用 [Agent Kit](/docs/{{version}}/agent-kit)。

<a name="installation"></a>
## 安装

你可以通过 Composer 安装 Laravel AI SDK：

```shell
composer require laravel/ai
```

接下来，你应该使用 `vendor:publish` Artisan 命令发布 AI SDK 的配置文件和迁移文件：

```shell
php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
```

最后，你应该运行应用程序的数据库迁移。这会创建 `agent_conversations` 和 `agent_conversation_messages` 表，AI SDK 使用它们来支撑会话存储：

```shell
php artisan migrate
```

<a name="configuration"></a>
### 配置

你可以在应用程序的 `config/ai.php` 配置文件中或应用程序的 `.env` 文件中以环境变量的形式定义 AI 服务提供者凭据：

```ini
ANTHROPIC_API_KEY=
AZURE_OPENAI_API_KEY=
COHERE_API_KEY=
DEEPSEEK_API_KEY=
ELEVENLABS_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=
MISTRAL_API_KEY=
OLLAMA_API_KEY=
OPENAI_API_KEY=
OPENAI_COMPATIBLE_API_KEY=
OPENAI_COMPATIBLE_URL=
OPENROUTER_API_KEY=
JINA_API_KEY=
TYPESAFE_API_KEY=
VOYAGEAI_API_KEY=
XAI_API_KEY=
```

用于文本、图像、音频、转录和嵌入的默认模型也可以在应用程序的 `config/ai.php` 配置文件中配置。

<a name="custom-base-urls"></a>
### 自定义基础 URL

默认情况下，Laravel AI SDK 会直接连接到每个服务提供者的公共 API 端点。但是，你可能需要通过不同的端点路由请求——例如，当使用代理服务来集中管理 API 密钥、实施速率限制，或通过企业网关路由流量时。

你可以通过在服务提供者配置中添加 `url` 参数来配置自定义基础 URL：

```php
'providers' => [
    'openai' => [
        'driver' => 'openai',
        'key' => env('OPENAI_API_KEY'),
        'url' => env('OPENAI_URL'),
    ],

    'anthropic' => [
        'driver' => 'anthropic',
        'key' => env('ANTHROPIC_API_KEY'),
        'url' => env('ANTHROPIC_URL'),
    ],
],
```

当通过代理服务（例如 LiteLLM 或 Azure OpenAI Gateway）路由请求或使用替代端点时，这很有用。

以下服务提供者支持自定义基础 URL：OpenAI、Anthropic、Gemini、Groq、Cohere、DeepSeek、xAI、OpenRouter 和 TypeSafe。

<a name="openai-compatible-providers"></a>
### 兼容 OpenAI 的服务提供者

如果你使用的是兼容 OpenAI 的 API，例如 LM Studio、vLLM、Together、Fireworks 或本地网关，你可以配置一个 `openai-compatible` 服务提供者。`url` 选项是必需的，而 `key` 选项是可选的，存在时会作为 bearer 令牌发送：

```php
'providers' => [
    'local' => [
        'driver' => 'openai-compatible',
        'url' => env('LOCAL_AI_URL'),
        'key' => env('LOCAL_AI_API_KEY'),
    ],
],
```

配置完成后，你可以像使用任何其他服务提供者一样使用这个命名服务提供者：

```php
agent()->prompt('What is Laravel?', provider: 'local', model: 'local-model');
```

你还可以为该服务提供者配置默认的文本模型，这样就不需要显式传递模型：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'text' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

你可以通过在服务提供者配置中定义 `headers` 数组，为该服务提供者的每个传出请求添加自定义 HTTP 标头。当端点需要在 bearer 令牌之外提供额外的标识或认证标头时，这很有用：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'headers' => [
        'X-Tenant-Id' => env('LOCAL_AI_TENANT_ID'),
    ],
],
```

兼容 OpenAI 的服务提供者支持文本生成、流式传输、工具、结构化输出、图像附件、嵌入、转录和分类。如果你的端点需要额外的请求体字段，请使用[服务提供者选项](#provider-options)提供它们。

<a name="openai-compatible-embeddings"></a>
#### 兼容 OpenAI 的嵌入

由于任意端点没有已知的模型，你必须配置一个默认的嵌入模型，才能在兼容 OpenAI 的服务提供者上使用 `embeddings()`。你也可以配置固定的维度值；如果省略，请求将在不带 `dimensions` 参数的情况下发送，并使用模型的原生维度。

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'embeddings' => [
            'default' => 'text-embedding-qwen3-embedding-0.6b',
            'dimensions' => 1024, // optional
        ],
    ],
],
```

<a name="openai-compatible-transcriptions"></a>
#### 兼容 OpenAI 的转录

同样，你必须配置一个默认的转录模型，才能在兼容 OpenAI 的服务提供者上使用 `Transcription`。音频将作为标准的多部分请求上传到端点的 `/audio/transcriptions` 路由：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'transcription' => [
            'default' => 'whisper-1',
        ],
    ],
],
```

> [!NOTE]
> 兼容 OpenAI 的服务提供者和 Groq 服务提供者不支持说话人分离。在这些服务提供者上调用 `diarize` 方法会抛出异常。

<a name="openai-compatible-classification"></a>
#### 兼容 OpenAI 的分类

如果你的端点实现了 OpenAI 的 decisions 端点，你可以在兼容 OpenAI 的服务提供者上使用[分类](#classification)。SDK 会将问题发送到端点的 `/decisions` 路由，并支持[图像附件](#classifying-images)。由于 SDK 不知道你的端点支持哪些模型，请配置默认分类模型，或向 `classify` 方法传递模型：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'classification' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

<a name="on-demand-providers"></a>
### 按需服务提供者

有时你可能需要使用未在应用程序配置文件中定义的服务提供者凭据，例如为多租户应用程序的每个租户存储在数据库中的 API 密钥。你可以使用 `Ai::build` 方法从配置数组创建服务提供者。该数组的结构应与应用程序 `config/ai.php` 配置文件中的服务提供者条目相同：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Ai;

$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build([
        'driver' => 'anthropic',
        'key' => $user->anthropic_key,
    ]),
]);
```

按需服务提供者可以在任何接受服务提供者的地方使用，包括[故障转移](#failover)列表，以及生成图像、音频、转录和嵌入时。要为按需服务提供者指定模型，请在其配置中包含 `models` 数组：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build(['driver' => 'anthropic', 'key' => $user->anthropic_key]),
    Ai::build([
        'driver' => 'openai',
        'key' => $user->openai_key,
        'models' => ['text' => ['default' => 'gpt-6']],
    ]),
]);
```

当智能体应始终使用按需服务提供者时，你可以从智能体的 `provider` 方法返回该服务提供者。由于服务提供者会在使用智能体时重新构建，这种方法也很适合[队列化](#queueing)的智能体：

```php
use Laravel\Ai\Ai;
use Laravel\Ai\Providers\Provider;

public function provider(): Provider
{
    return Ai::build($this->user->aiConfiguration());
}
```

> [!NOTE]
> 你应该像上面的示例那样，在数组中传递按需服务提供者。如果你在按需服务提供者的配置数组中为其指定了 `name`，该名称可能与内置服务提供者或 `config/ai.php` 配置文件中定义的服务提供者不匹配。

<a name="provider-support"></a>
### 服务提供者支持

AI SDK 的各项功能支持多种服务提供者。下表总结了每项功能可用的服务提供者：

<div class="overflow-auto">

| 功能 | 服务提供者 |
|---|---|
| 文本 | OpenAI, OpenAI Compatible, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter, Cohere, Laravel Cloud |
| 图像 | OpenAI, Gemini, xAI, Azure, Bedrock, OpenRouter |
| TTS | OpenAI, ElevenLabs, Gemini, Mistral, OpenRouter |
| STT | OpenAI, OpenAI Compatible, ElevenLabs, Groq, Mistral, Gemini, OpenRouter |
| 嵌入 | OpenAI, OpenAI Compatible, Gemini, Azure, Bedrock, Cohere, Mistral, Jina, VoyageAI, Ollama, OpenRouter, Laravel Cloud |
| 重排序 | Cohere, Jina, VoyageAI, Bedrock, OpenRouter |
| 分类 | OpenAI, OpenAI Compatible, Gemini, TypeSafe, OpenRouter, Laravel Cloud |
| 文件 | OpenAI, Anthropic, Gemini, Azure, OpenRouter |

</div>

可以在整个代码中使用 `Laravel\Ai\Enums\Lab` 枚举来引用服务提供者，而不必使用普通字符串：

```php
use Laravel\Ai\Enums\Lab;

Lab::Anthropic;
Lab::OpenAI;
Lab::OpenAICompatible;
Lab::Gemini;
// ...
```

<a name="agents"></a>
## 智能体

智能体是在 Laravel AI SDK 中与 AI 服务提供者交互的基本构建块。每个智能体都是一个专用的 PHP 类，封装了与大语言模型交互所需的指令、会话上下文、工具和输出 schema。可以把智能体看作一个专门的助手——销售教练、文档分析器、支持机器人——你只需配置一次，即可在整个应用程序中按需向其发送提示。

你可以通过 `make:agent` Artisan 命令创建智能体：

```shell
php artisan make:agent SalesCoach

php artisan make:agent SalesCoach --structured
```

在生成的智能体类中，你可以定义系统提示 / 指令、消息上下文、可用工具和输出 schema（如适用）：

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\RetrievePreviousTranscripts;
use App\Models\History;
use App\Models\User;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Messages\Message;
use Laravel\Ai\Promptable;
use Stringable;

class SalesCoach implements Agent, Conversational, HasTools, HasStructuredOutput
{
    use Promptable;

    public function __construct(public User $user) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return 'You are a sales coach, analyzing transcripts and providing feedback and an overall sales strength score.';
    }

    /**
     * Get the list of messages comprising the conversation so far.
     */
    public function messages(): iterable
    {
        return History::where('user_id', $this->user->id)
            ->latest()
            ->limit(50)
            ->get()
            ->reverse()
            ->map(function ($message) {
                return new Message($message->role, $message->content);
            })->all();
    }

    /**
     * Get the tools available to the agent.
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RetrievePreviousTranscripts,
        ];
    }

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'feedback' => $schema->string()->required(),
            'score' => $schema->integer()->min(1)->max(10)->required(),
        ];
    }
}
```

<a name="prompting"></a>
### 提示

要向智能体发送提示，首先使用 `make` 方法或标准实例化创建一个实例，然后调用 `prompt`：

```php
$response = (new SalesCoach)
    ->prompt('Analyze this sales transcript...');

return (string) $response;
```

`make` 方法会从容器中解析你的智能体，从而允许自动依赖注入。你还可以将参数传递给智能体的构造函数：

```php
$agent = SalesCoach::make(user: $user);
```

通过向 `prompt` 方法传递额外的参数，你可以在发送提示时覆盖默认的服务提供者、模型或 HTTP 超时：

```php
$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 120,
);
```

<a name="raw-http-responses"></a>
#### 原始 HTTP 响应

文本生成智能体返回的每个响应都通过 `raw` 属性公开来自底层服务提供者 API 调用的原始 HTTP 响应。这使你可以访问不属于 AI SDK 通用响应的服务提供者特定信息——速率限制标头、请求 ID 或其他确切的载荷字段：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->raw; // Illuminate\Http\Client\Response|null

$response->raw->header('X-RateLimit-Remaining-Requests');
$response->raw->json('id');
```

在工具调用循环中，每一步都会保留其自身请求的原始响应：

```php
foreach ($response->steps as $step) {
    $step->raw?->header('X-RateLimit-Remaining-Requests');
}
```

图像、转录、嵌入、重排序、分类和文件响应也公开相同的 `raw` 属性。例如，你可以读取 OpenRouter 为某个请求报告的开销：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for(['Hello world'])->generate(provider: 'openrouter');

$response->raw?->json('usage.cost');
```

> **注意：** `raw` 属性在以下情况下为 `null`：流式传输响应时、使用 Bedrock 服务提供者时（它通过 AWS SDK 而非 HTTP 客户端执行 API 调用）、嵌入完全由[缓存](#caching-embeddings)提供时、序列化响应时，以及伪造响应时（除非通过 `withRawResponse` 显式提供）。

<a name="conversation-context"></a>
### 会话上下文

如果你的智能体实现了 `Conversational` 接口，你可以使用 `messages` 方法返回之前的会话上下文（如适用）：

```php
/**
 * Get the list of messages comprising the conversation so far.
 */
public function messages(): iterable
{
    return $this->user->history()
        ->latest()
        ->limit(50)
        ->get()
        ->reverse()
        ->map(fn ($message) => new Message(
            $message->role, $message->content,
        ))->all();
}
```

如果你的智能体未实现 `Conversational` 接口，你可以使用 `withMessages` 方法为单次运行提供会话历史，例如由应用程序前端提交的历史记录：

```php
use Laravel\Ai\Messages\Message;

$response = (new SalesCoach)
    ->withMessages([
        new Message('user', 'Analyze this sales transcript...'),
        new Message('assistant', 'The rep never asked for the close.'),
    ])
    ->prompt('What should they say next time?');
```

实现了 `Conversational` 接口的智能体会加载自己的历史记录，因此同时使用这两种方法会抛出 `LogicException`。

<a name="remembering-conversations"></a>
#### 记住会话

> **警告：** 在使用 `RemembersConversations` trait 之前，你应该使用 `vendor:publish` Artisan 命令发布并运行 AI SDK 的迁移。这些迁移将创建用于存储会话的必要数据库表。

如果你希望 Laravel 自动为你的智能体存储和检索会话历史，可以使用 `RemembersConversations` trait。该 trait 提供了一种简单的方式将会话消息持久化到数据库，而无需手动实现 `Conversational` 接口：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, Conversational
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You are a sales coach...';
    }
}
```

使用 `RemembersConversations` trait 时，不要在智能体类中手动定义 `messages` 方法。如果存在 `messages` 方法，它将优先于该 trait 的实现，并且不会从数据库加载会话历史。

要为用户开始新的会话，请在发送提示前调用 `forUser` 方法：

```php
$response = (new SalesCoach)->forUser($user)->prompt('Hello!');

$conversationId = $response->conversationId;
```

响应上会返回会话 ID，可以将其存储以备将来使用。如果你希望使用 Eloquent 检索用户的所有会话，可以将 `HasConversations` trait 添加到用户模型：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Ai\Concerns\HasConversations;

class User extends Authenticatable
{
    use HasConversations;
}
```

将 trait 添加到模型后，你可以通过 `conversations` 关系检索和查询用户的会话：

```php
$conversations = $user->conversations()
    ->latest('updated_at')
    ->paginate(20);
```

要继续现有会话，请使用 `continue` 方法：

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $user)
    ->prompt('Tell me more about that.');
```

`continueOrStart` 方法可用于继续给定的会话，或在给定 ID 为 `null` 时开始新会话：

```php
$response = (new SalesCoach)
    ->continueOrStart($conversationId, as: $user)
    ->prompt('Hello!');
```

使用 `RemembersConversations` trait 时，发送提示时会自动加载之前的消息并将其包含在会话上下文中。每次交互后，新消息（包括用户和助手消息）都会自动存储。每个响应还包含已存储的会话和消息的 ID：

```php
$response->conversationId;
$response->userMessageId;
$response->assistantMessageId;
```

默认情况下，AI SDK 会通过发起额外的 AI 请求为每个新会话生成标题。如果你希望禁用 AI 生成的会话标题，可以在应用程序的 `config/ai.php` 配置文件中将 `ai.conversations.generate_title` 配置选项设置为 `false`：

```php
'conversations' => [
    'generate_title' => false,
],
```

当禁用 AI 生成的会话标题时，将使用初始提示的截断版本作为会话标题。

<a name="conversation-participants"></a>
#### 会话参与者

虽然用户是最常见的会话参与者，但会话可以属于任何 Eloquent 模型。使用 `forParticipant` 方法可以为其他类型的模型开始会话：

```php
$response = (new SalesCoach)
    ->forParticipant($team)
    ->prompt('Review our latest sales results.');
```

参与者的 morph 类和主键与会话一起存储。因此，具有相同主键但类型不同的模型（例如 `User` ID `1` 和 `Team` ID `1`）拥有各自独立的会话历史。`forUser` 方法是 `forParticipant` 的别名。

你可以使用 `continueLastConversation` 方法继续参与者与该智能体的最近一次会话。会话的作用域限定为智能体，因此只会继续该智能体参与过的会话：

```php
$response = (new SalesCoach)
    ->continueLastConversation($team)
    ->prompt('Tell me more about that.');
```

继续特定会话时，请将参与者传递给 `continue` 方法：

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $team)
    ->prompt('Tell me more about that.');
```

`HasConversations` trait 可以添加到任何参与会话的 Eloquent 模型。生成的 `conversations` 关系是一个多态关系，其作用域限定为该模型的类型和主键。你还可以通过其反向关系访问拥有会话的参与者：

```php
$conversations = $team->conversations;

$participant = $conversation->participant;
```

如果你的应用程序使用多种参与者模型类型，你应该考虑定义 [Eloquent morph 映射](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types)，以免存储的参与者类型与模型类名耦合。

> [!WARNING]
> `continue` 和 `continueOrStart` 方法不会验证给定的参与者是否拥有该会话。你的应用程序应该在继续会话之前授权对该会话的访问。

<a name="inspecting-stored-conversations"></a>
#### 检查已存储的会话

向用户展示会话时，你通常需要消息 ID、时间戳和工具调用等详细信息。你可以从服务容器中解析会话存储，以便读取已存储的消息，而无需直接查询 AI SDK 的表：

```php
use Laravel\Ai\Contracts\ConversationStore;

$store = app(ConversationStore::class);
```

消息使用游标按最新优先进行分页，并返回为 `StoredMessage` 实例，其中包含每条消息的 ID、时间戳、用量、元数据和附件：

```php
$messages = $store->paginateConversationMessages($conversationId, perPage: 25);

foreach ($messages as $message) {
    $message->id;
    $message->role;
    $message->content;
    $message->createdAt;
    $message->usage;
    $message->status;
}
```

每个轮次由一条用户提示和助手的回复组成，存储为一系列步骤。步骤是对服务提供者的一次单独请求，因此模型调用工具的轮次会包含多个步骤。每个工具结果都记录在产生它的工具调用上。`toolCalls`、`providerToolCalls` 和 `toolResults` 方法会按顺序展平这些步骤，因此你无需自己遍历它们：

```php
$message->steps;

$message->toolCalls();
$message->providerToolCalls();
$message->toolResults();
```

工具调用在执行后会包含一个 `result`。包含 `approval_reason` 但没有 `result` 的工具调用仍在等待[工具审批](#human-tool-approval)。

`status` 属性包含一个 `Laravel\Ai\Enums\MessageStatus` 实例。中途失败的轮次会存储为 `Failed`，同时保留其已完成的步骤，因此在失败之前运行的工具调用仍保留在历史记录中。当会话继续时，任何没有记录结果的工具调用都会以“已中断”标记发送给模型，因为 Laravel 无法确定它是否运行过。

在通过应用程序前端提供的 ID 继续会话之前，你应该验证该会话是为给定参与者存储的：

```php
abort_unless($store->conversationBelongsTo(
    $conversationId, $user->getMorphClass(), $user->getKey()
), 403);
```

如果最近的轮次因等待[工具审批](#human-tool-approval)而暂停，你可以在页面重新加载后渲染其待处理的工具调用，而无需恢复运行：

```php
foreach ($store->pendingApprovalsFor($conversationId) as $approval) {
    // $approval->id, $approval->tool, $approval->arguments, $approval->reason...
}
```

这些方法由 `PaginatesConversations`、`VerifiesConversationOwnership` 和 `ResolvesPendingApprovals` 契约定义。内置的数据库存储实现了全部三个契约，而自定义存储可以只实现它需要的契约。

<a name="structured-output"></a>
### 结构化输出

如果你希望智能体返回结构化输出，请实现 `HasStructuredOutput` 接口，这要求你的智能体定义一个 `schema` 方法：

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
        ];
    }
}
```

向返回结构化输出的智能体发送提示时，你可以像访问数组一样访问返回的 `StructuredAgentResponse`：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

return $response['score'];
```

<a name="structured-output-nested-objects"></a>
#### 嵌套对象

要定义嵌套的结构化输出，请使用带闭包的 `object` 方法：

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
            'metadata' => $schema->object(fn ($schema) => [
                'confidence' => $schema->string()->enum(['low', 'medium', 'high'])->required(),
                'language' => $schema->string()->required(),
            ])->required(),
        ];
    }
}
```

<a name="structured-output-arrays-of-objects"></a>
#### 对象数组

如果你的智能体应返回结构化项列表，请结合使用 `array` 和 `object` 方法：

```php
public function schema(JsonSchema $schema): array
{
    return [
        'feedback' => $schema->array()
            ->items(
                $schema->object(fn ($schema) => [
                    'comment' => $schema->string()->required(),
                    'score' => $schema->integer()->required(),
                ])
            )
            ->required(),
    ];
}
```

如果某个值可能匹配多个 schema 之一，请使用 `anyOf` 方法：

```php
public function schema(JsonSchema $schema): array
{
    return [
        'content' => $schema->anyOf([
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['article'])->required(),
                'title' => $schema->string()->required(),
            ]),
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['image'])->required(),
                'url' => $schema->string()->required(),
            ]),
        ])->required(),
    ];
}
```

<a name="attachments"></a>
### 附件

发送提示时，你还可以随提示传递附件，让模型可以检查图像和文档：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromStorage('transcript.pdf'), // Attach a document from a filesystem disk...
        Files\Document::fromPath('/home/laravel/transcript.md'), // Attach a document from a local path...
        $request->file('transcript'), // Attach an uploaded file...
    ]
);
```

同样，`Laravel\Ai\Files\Image` 类可用于将图像附加到提示：

```php
use App\Ai\Agents\ImageAnalyzer;
use Laravel\Ai\Files;

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Files\Image::fromStorage('photo.jpg'), // Attach an image from a filesystem disk...
        Files\Image::fromPath('/home/laravel/photo.jpg'), // Attach an image from a local path...
        $request->file('photo'), // Attach an uploaded file...
    ]
);
```

<a name="streaming"></a>
### 流式传输

你可以通过调用 `stream` 方法流式传输智能体的响应。返回的 `StreamableAgentResponse` 可以从路由返回，以自动向客户端发送流式响应（SSE）：

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)->stream('Analyze this sales transcript...');
});
```

`then` 方法可用于提供一个闭包，当整个响应已流式传输给客户端时该闭包会被调用：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Responses\StreamedAgentResponse;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->then(function (StreamedAgentResponse $response) {
            // $response->text, $response->events, $response->usage...
        });
});
```

或者，你可以手动迭代流式事件：

```php
$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    // ...
}
```

响应还包含模型的推理内容及其引用的任何来源。使用 `RemembersConversations` trait 时，两者都随助手消息一起存储：

```php
use Laravel\Ai\Responses\StreamedAgentResponse;

(new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->then(function (StreamedAgentResponse $response) {
        $response->reasoning; // '' unless the model returned reasoning text...
        $response->meta->citations;
    });
```

由 `prompt` 方法返回的响应上也提供推理内容。

<a name="streaming-using-the-vercel-ai-sdk-protocol"></a>
<a name="stream-protocols"></a>
#### 流协议

默认情况下，流式响应使用 AI SDK 自己的事件格式。但是，你可以改用前端流式协议，这样便能将你的智能体与现有的聊天界面配对，而无需自行构建界面。

你可以通过在可流式响应上调用 `usingVercelDataProtocol` 方法，使用 [Vercel AI SDK 流协议](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol)来流式传输事件：

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->usingVercelDataProtocol();
});
```

如果你的应用程序前端分配自己的消息 ID，你可以传递该消息 ID：

```php
->usingVercelDataProtocol($request->string('messageId'));
```

或者，可以使用 `usingAgentUserInteractionProtocol` 方法通过 [Agent User Interaction (AG-UI) 协议](https://docs.ag-ui.com)进行流式传输：

```php
Route::post('/coach', function (Request $request) {
    return (new SalesCoach)
        ->forUser($request->user())
        ->stream($request->string('prompt'))
        ->usingAgentUserInteractionProtocol();
});
```

`threadId` 和 `runId` 参数是可选的，默认值为会话 ID 和调用 ID：

```php
->usingAgentUserInteractionProtocol(
    threadId: $request->input('threadId'),
    runId: $request->input('runId'),
);
```

要使用 AI SDK 未实现的协议，你可以将自己的 `Laravel\Ai\Streaming\Protocols\StreamProtocol` 实现传递给 `usingProtocol` 方法：

```php
use App\Ai\Protocols\CustomProtocol;

return (new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->usingProtocol(new CustomProtocol);
```

<a name="chat-requests"></a>
<a name="frontend-integration"></a>
#### 前端集成

要为应用程序的页面添加聊天界面，请使用 [Laravel Converse 网页聊天](/docs/{{version}}/converse#web-chat)。

如果你正在使用 Vercel 的 `useChat` 或 CopilotKit 等库构建自己的界面，应用程序只需处理它发送的请求。每个请求都包含会话历史、最新的用户消息以及任何工具审批响应。

`Vercel::chat` 和 `AgentUserInteraction::chat` 方法会将此类请求转换为一个对象，该对象可以直接传递给智能体的 `stream` 方法：

```php
use Laravel\Ai\Vercel\Vercel;

Route::post('/chat', function (Request $request) {
    $chat = Vercel::chat($request);

    return (new SupportAgent)
        ->withMessages($chat->history())
        ->stream($chat)
        ->usingProtocol($chat->protocol());
});
```

如果请求包含[审批决定](#human-tool-approval)，智能体将使用这些决定恢复运行。否则，将使用请求中最新的用户消息和附件来提示智能体。`protocol` 方法返回客户端使用的协议。

> [!NOTE]
> 实现了 `Conversational` 接口的智能体会加载自己的历史记录，因此可以省略 `withMessages` 方法。

`AgentUserInteraction::chat` 方法为 AG-UI 客户端提供相同的 API，此外还提供请求的线程 ID 和运行 ID：

```php
use Laravel\Ai\AgentUserInteraction\AgentUserInteraction;

$chat = AgentUserInteraction::chat($request);

$chat->threadId();
$chat->runId();
```

你还可以将已存储的消息转换回客户端期望的格式，使客户端能够显示之前的会话，例如在页面重新加载后：

```php
$messages = $conversation->messages()->oldest()->get();

return ['messages' => Vercel::toUiMessages($messages)];
```

`AgentUserInteraction::toClientState` 方法为 AG-UI 客户端执行相同的转换，此外还会返回任何待处理的审批中断：

```php
return AgentUserInteraction::toClientState($messages);
```

<a name="broadcasting"></a>
### 广播

你可以通过几种不同的方式广播流式事件。首先，你可以直接对流式事件调用 `broadcast` 或 `broadcastNow` 方法：

```php
use App\Ai\Agents\SalesCoach;
use Illuminate\Broadcasting\Channel;

$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    $event->broadcast(new Channel('channel-name'));
}
```

或者，你可以调用智能体的 `broadcastOnQueue` 方法，将智能体操作加入队列，并在流式事件可用时进行广播：

```php
(new SalesCoach)->broadcastOnQueue(
    'Analyze this sales transcript...',
    new Channel('channel-name'),
);
```

每个事件都按其类型进行广播，例如 `stream_start`、`text_delta`、`tool_call`、`tool_result` 和 `stream_end`。服务提供者返回的错误始终以 `error` 广播，服务提供者自己的错误代码可在载荷的 `type` 键中获取。当队列广播失败时，会广播 `stream_failed` 事件，以便你的前端停止等待响应。由于这些是[自定义广播名称](/docs/{{version}}/broadcasting#broadcast-name)，在使用 [Laravel Echo 监听](/docs/{{version}}/broadcasting#listening-for-events)时，应该为它们加上 `.` 前缀：

```js
Echo.channel('channel-name')
    .listen('.text_delta', (event) => {
        // event.delta...
    })
    .listen('.error', (event) => {
        // event.type, event.message...
    })
    .listen('.stream_failed', (event) => {
        // ...
    });
```

<a name="skipping-oversized-events"></a>
#### 跳过超大事件

某些广播平台将 WebSocket 消息限制在 10KB 左右。数据密集型流事件（如大型工具结果）可能会超过此限制并导致广播失败。你可以使用 `WithoutBroadcasting` 属性将特定事件类型排除在广播之外：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\WithoutBroadcasting;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;
use Laravel\Ai\Streaming\Events\ToolCall;
use Laravel\Ai\Streaming\Events\ToolResult;

#[WithoutBroadcasting(ToolCall::class, ToolResult::class)]
class SearchAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

被排除的事件永远不会被广播，但仍会持久化到 `agent_conversation_messages` 表，因此你的前端可以在流完成后加载完整的工具数据。这同时适用于队列广播（`broadcastOnQueue`）和同步广播（`broadcast` / `broadcastNow`）。

<a name="queueing"></a>
### 队列

使用智能体的 `queue` 方法，你可以提示智能体，但允许它在后台处理响应，使你的应用程序保持快速响应。`then` 和 `catch` 方法可用于注册闭包，当响应可用或发生异常时会被调用：

```php
use Illuminate\Http\Request;
use Laravel\Ai\Responses\AgentResponse;
use Throwable;

Route::post('/coach', function (Request $request) {
    (new SalesCoach)
        ->queue($request->input('transcript'))
        ->then(function (AgentResponse $response) {
            // ...
        })
        ->catch(function (Throwable $e) {
            // ...
        });

    return back();
});
```

<a name="tools"></a>
### 工具

工具可用于为智能体提供额外的功能，使其在响应提示时使用。可以使用 `make:tool` Artisan 命令创建工具：

```shell
php artisan make:tool RandomNumberGenerator
```

生成的工具将放置在应用程序的 `app/Ai/Tools` 目录中。每个工具都包含一个 `handle` 方法，智能体在需要利用该工具时会调用它：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class RandomNumberGenerator implements Tool
{
    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'This tool may be used to generate cryptographically secure random numbers.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        return (string) random_int($request['min'], $request['max']);
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'min' => $schema->integer()->min(0)->required(),
            'max' => $schema->integer()->required(),
        ];
    }
}
```

定义工具后，你可以将其从任何智能体的 `tools` 方法返回：

```php
use App\Ai\Tools\RandomNumberGenerator;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        new RandomNumberGenerator,
    ];
}
```

<a name="runtime-tool-overrides"></a>
#### 运行时工具覆盖

`withTools` 方法可用于替换智能体实例声明的工具。这对于按租户或按功能标志配置的工具集很有用：

```php
$response = (new SupportAgent)
    ->withTools([new LookupOrder])
    ->prompt('Where is order 12345?');
```

你还可以传递一个闭包，它会接收智能体声明的工具，从而允许你追加或筛选这些工具：

```php
$response = (new SupportAgent)
    ->withTools(fn (array $tools) => [...$tools, new LookupOrder])
    ->prompt('Where is order 12345?');
```

<a name="validating-tool-arguments"></a>
#### 验证工具参数

尽管工具的 schema 约束了模型可以提供的参数，你仍可以使用请求的 `validate` 方法验证传入的参数：

```php
public function handle(Request $request): Stringable|string
{
    $validated = $request->validate([
        'city' => 'required|string',
        'days' => 'required|integer|max:7',
    ]);

    return $this->forecast($validated['city'], $validated['days']);
}
```

当验证失败时，验证消息会作为工具的结果返回给模型，使模型能够更正参数并再次调用工具。

<a name="repairing-tool-calls"></a>
#### 修复工具调用

使用 `RepairToolCalls` 属性可以让智能体在模型调用未知的本地工具时进行恢复。Laravel 会将失败的调用连同可用本地工具的名称一起返回给模型，使其能够更正调用：

```php
use Laravel\Ai\Attributes\RepairToolCalls;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

#[RepairToolCalls]
class SupportAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

当 Laravel 自动推导最大步骤数时，该属性会为修复后的调用增加一个步骤。显式的 `MaxSteps` 限制保持不变。

<a name="handling-tool-failures"></a>
#### 处理工具失败

当工具抛出异常时，智能体的运行会继续。该异常会报告给应用程序的异常处理器，分发一个 `ToolFailed` [事件](#events)，并将失败作为工具的结果传递给模型，让模型能够解释出错原因或尝试其他方法。例如，如果某个工具抛出的异常消息为“订单 1234 已无法退款。”，则模型会收到：

```text
The tool call failed: Order 1234 can no longer be refunded.
```

失败结果可以通过响应的 `toolResults` 获取，流式响应会将其作为失败的 `tool_result` 事件发出。作为工具使用的[子智能体](#sub-agents)在抛出异常时也以相同方式处理。

<a name="similarity-search"></a>
#### 相似度搜索

`SimilaritySearch` 工具允许智能体使用存储在数据库中的向量嵌入搜索与给定查询相似的文档。当你希望让智能体能够搜索应用程序的数据时，这对于检索增强生成（RAG）很有用。

创建相似度搜索工具最简单的方式是对具有向量嵌入的 Eloquent 模型使用 `usingModel` 方法：

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        SimilaritySearch::usingModel(Document::class, 'embedding'),
    ];
}
```

第一个参数是 Eloquent 模型类，第二个参数是包含向量嵌入的列。

你还可以提供 `0.0` 到 `1.0` 之间的最小相似度阈值，以及用于自定义查询的闭包：

```php
SimilaritySearch::usingModel(
    model: Document::class,
    column: 'embedding',
    minSimilarity: 0.7,
    limit: 10,
    query: fn ($query) => $query->where('published', true),
),
```

如需更多控制，你可以创建一个带有自定义闭包的相似度搜索工具，该闭包返回搜索结果：

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        new SimilaritySearch(using: function (string $query) {
            return Document::query()
                ->where('user_id', $this->user->id)
                ->whereVectorSimilarTo('embedding', $query)
                ->limit(10)
                ->get();
        }),
    ];
}
```

你可以使用 `withDescription` 方法自定义工具的描述：

```php
SimilaritySearch::usingModel(Document::class, 'embedding')
    ->withDescription('Search the knowledge base for relevant articles.'),
```

<a name="deferred-tool-loading"></a>
### 延迟工具加载

默认情况下，智能体公开的每个工具都会随每次请求发送给服务提供者。当智能体提供大量工具时，这会消耗令牌，并可能降低模型工具选择的准确性。在 OpenAI、Azure 或 Anthropic 上使用 `ToolSearch` 服务提供者工具，你可以延迟加载工具定义，使服务提供者仅在需要时才加载它们：

```php
use App\Ai\Tools\RefundOrder;
use App\Ai\Tools\SearchInvoices;
use App\Ai\Tools\Weather;
use Laravel\Ai\Providers\Tools\ToolSearch;

public function tools(): iterable
{
    return [
        new Weather,
        new ToolSearch(tools: [
            new SearchInvoices,
            new RefundOrder,
        ]),
    ];
}
```

被包装的工具不需要任何修改。服务提供者在它们与提示相关时会搜索并加载它们，之后智能体就可以像调用任何其他工具一样调用它们。

使用 Anthropic 时，可以使用 `strategy` 参数来确定服务提供者应如何搜索被延迟的工具。支持的策略有 `regex`（默认）和 `bm25`：

```php
new ToolSearch(tools: [new SearchInvoices], strategy: 'bm25'),
```

使用 Anthropic 时，可以使用 `withProviderOptions` 方法将额外的服务提供者特定选项传递给搜索工具：

```php
(new ToolSearch(tools: [new SearchInvoices]))
    ->withProviderOptions(['cache_control' => ['type' => 'ephemeral']]),
```

> [!WARNING]
> 不支持工具搜索的服务提供者会抛出异常，而不是静默丢弃被延迟的工具。此外，Anthropic 要求在 `ToolSearch` 包装器之外至少提供一个工具。

<a name="file-storage-tools"></a>
### 文件存储工具

`FileStorage` 工具工厂允许你让智能体访问 Laravel [文件系统磁盘](/docs/{{version}}/filesystem)。`all` 方法返回的工具允许智能体在给定磁盘上列出、读取、检查、生成 URL、写入、删除、复制和移动文件：

```php
use Laravel\Ai\Tools\FileStorage;

public function tools(): iterable
{
    return FileStorage::all('local');
}
```

如果你的智能体只能检查文件，请使用 `readOnly` 方法：

```php
return FileStorage::readOnly('local');
```

这些方法返回一个 `Illuminate\Support\Collection`，允许你进一步筛选提供给智能体的工具：

```php
use Laravel\Ai\Tools\Filesystem\DeleteFile;

return FileStorage::all('s3')
    ->reject(fn ($tool) => $tool instanceof DeleteFile);
```

<a name="mcp-tools"></a>
### MCP 工具

如果你的应用程序使用 [Laravel MCP](/docs/{{version}}/mcp)，你可以向智能体提供由 [Model Context Protocol](https://modelcontextprotocol.io) 服务器公开的工具。使用 [Laravel MCP 客户端](/docs/{{version}}/mcp#client)，你可以连接到远程或本地 MCP 服务器，并将其工具直接传递给智能体。

> [!NOTE]
> MCP 工具需要在应用程序中安装 [Laravel MCP](/docs/{{version}}/mcp) 包。

由于 MCP 客户端的 `tools` 方法返回一个集合，请使用 `...` 运算符将其展开到智能体的 `tools` 数组中：

```php
use App\Ai\Tools\RandomNumberGenerator;
use Laravel\Mcp\Client;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Client::web('https://mcp.example.com')
            ->withToken($token)
            ->tools(),

        new RandomNumberGenerator,
    ];
}
```

AI SDK 会自动包装每个 MCP 工具，使智能体能够像调用任何其他工具一样调用它。你也可以使用[命名 MCP 客户端](/docs/{{version}}/mcp#named-clients)：

```php
use Laravel\Mcp\Facades\Mcp;

public function tools(): iterable
{
    return [
        ...Mcp::client('github')->tools(),
    ];
}
```

或者连接到[本地 MCP 服务器](/docs/{{version}}/mcp#client-connecting)：

```php
use Laravel\Mcp\Client;

public function tools(): iterable
{
    return [
        ...Client::local('php', ['artisan', 'mcp:start'])->tools(),
    ];
}
```

有关创建和认证 MCP 客户端的更多信息（包括 bearer 令牌和 OAuth），请查阅 [MCP 客户端文档](/docs/{{version}}/mcp#client)。

<a name="skills"></a>
### 技能

[Agent Skills](https://agentskills.io) 是指令与支持文件的文件夹，用于教智能体如何执行特定任务。由于技能遵循开放标准，同一个技能可以在你应用程序的智能体与你用于构建应用程序的编码智能体之间共享。

每个技能都是应用程序 `resources/skills` 目录中的一个目录，其中包含一个 `SKILL.md` 文件。目录中的任何其他文件（例如参考文档）都会与技能一起打包：

```text
resources/skills/
└── refund-policy/
    ├── SKILL.md
    └── references/EDGE-CASES.md
```

`SKILL.md` 文件以 YAML frontmatter 开头，其中包含技能的 `name` 和描述技能何时应使用的 `description`，随后是技能的指令：

```markdown
---
name: refund-policy
description: Use when a customer asks for a refund or disputes a charge.
---

# Refund Policy

Customers may request a full refund within 30 days of purchase...
```

如果省略 `name`，将使用技能目录的名称。没有 `description` 的技能会被忽略。

要让智能体访问你的技能，请实现 `HasSkills` 接口并从 `skills` 方法返回你的技能来源：

```php
use Laravel\Ai\Contracts\HasSkills;
use Laravel\Ai\Skills\Skill;

class SupportAgent implements Agent, HasSkills
{
    use Promptable;

    public function skills(): iterable
    {
        return [
            resource_path('skills'),
            base_path('.agents/skills'),
            new Skill('house-style', 'Use when you write copy for a customer.', view('skills.house-style')),
            fn () => $this->user->team->skills->map(
                fn ($skill) => new Skill($skill->name, $skill->description, $skill->instructions)
            ),
        ];
    }
}
```

来源可以是目录、`Skill` 实例或返回技能的闭包，闭包只会在智能体需要时才被调用。当两个技能同名时，先列出的来源优先。

智能体会收到一个 `LoadSkill` 工具，该工具列出每个技能的名称和描述，只有在提示需要时才加载技能的完整指令和捆绑的文本文件。二进制文件以及大于 256 KB 的文件不会被返回。

<a name="provider-tools"></a>
### 服务提供者工具

服务提供者工具是由 AI 服务提供者原生实现的特殊工具，提供网页搜索、URL 获取和文件搜索等能力。与常规工具不同，服务提供者工具由服务提供者本身执行，而不是由你的应用程序执行。

服务提供者工具可以从智能体的 `tools` 方法返回。

<a name="web-search"></a>
#### 网页搜索

`WebSearch` 服务提供者工具允许智能体搜索网页以获取实时信息。这对于回答有关当前事件、最近数据或自模型训练截止日期以来可能已发生变化的话题的问题很有用。

**支持的服务提供者：** Anthropic、OpenAI、Azure、Gemini、xAI、Groq、OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebSearch;

public function tools(): iterable
{
    return [
        new WebSearch,
    ];
}
```

你可以配置网页搜索工具以限制搜索次数或将结果限制在特定域：

```php
(new WebSearch)->max(5)->allow(['laravel.com', 'php.net']),
```

要根据用户位置优化搜索结果，请使用 `location` 方法：

```php
(new WebSearch)->location(
    city: 'New York',
    region: 'NY',
    country: 'US'
);
```

> [!NOTE]
> Groq 仅在其 GPT-OSS 模型上支持网页搜索，并且会忽略 `max`、`allow` 和 `location` 方法。

<a name="web-fetch"></a>
#### 网页获取

`WebFetch` 服务提供者工具允许智能体获取并阅读网页内容。当你需要智能体分析特定 URL 或从已知网页检索详细信息时，这很有用。

**支持的服务提供者：** Anthropic、Gemini、OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebFetch;

public function tools(): iterable
{
    return [
        new WebFetch,
    ];
}
```

你可以配置网页获取工具以限制获取次数或限制在特定域：

```php
(new WebFetch)->max(3)->allow(['docs.laravel.com']),
```

<a name="file-search"></a>
#### 文件搜索

`FileSearch` 服务提供者工具允许智能体搜索存储在[向量存储](#vector-stores)中的[文件](#files)。通过允许智能体搜索你上传的文档以获取相关信息，这实现了检索增强生成（RAG）。

**支持的服务提供者：** OpenAI、Azure、Gemini、xAI

```php
use Laravel\Ai\Providers\Tools\FileSearch;

public function tools(): iterable
{
    return [
        new FileSearch(stores: ['store_id']),
    ];
}
```

你可以提供多个向量存储 ID 以跨多个存储搜索：

```php
new FileSearch(stores: ['store_1', 'store_2']);
```

如果你的文件具有[元数据](#adding-files-to-stores)，你可以通过提供 `where` 参数来筛选搜索结果。对于简单的相等筛选，请传递一个数组：

```php
new FileSearch(stores: ['store_id'], where: [
    'author' => 'Taylor Otwell',
    'year' => 2026,
]);
```

对于更复杂的筛选，你可以传递一个接收 `FileSearchQuery` 实例的闭包：

```php
use Laravel\Ai\Providers\Tools\FileSearchQuery;

new FileSearch(stores: ['store_id'], where: fn (FileSearchQuery $query) =>
    $query->where('author', 'Taylor Otwell')
        ->whereNot('status', 'draft')
        ->whereIn('category', ['news', 'updates'])
);
```

<a name="code-execution"></a>
#### 代码执行

`CodeExecution` 服务提供者工具允许智能体在由 AI 服务提供者托管的沙箱中运行代码。这对于执行计算和分析数据很有用。

**支持的服务提供者：** Anthropic、OpenAI、Azure、Gemini、xAI、Groq

```php
use Laravel\Ai\Providers\Tools\CodeExecution;

public function tools(): iterable
{
    return [new CodeExecution];
}
```

使用 OpenAI 或 Azure 时，你可以通过服务提供者选项使[已存储的文件](#files)可用于沙箱：

```php
(new CodeExecution)->withProviderOptions([
    'container' => ['type' => 'auto', 'file_ids' => ['file_123']],
]);
```

> [!NOTE]
> Groq 仅在其 GPT-OSS 模型上支持代码执行。

<a name="sub-agents"></a>
### 子智能体

智能体也可以从另一个智能体的 `tools` 方法返回。当智能体作为工具返回时，父智能体可以将特定任务委派给子智能体，并在回答原始提示时使用子智能体的响应。当通用智能体需要访问具有自己的指令、工具、模型配置或服务提供者偏好的专用智能体时，这很有用。

例如，客户支持智能体可以将退款资格问题委派给专门处理退款的智能体：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

class CustomerSupportAgent implements Agent, HasTools
{
    use Promptable;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You help customers with account, order, and billing questions. Delegate refund policy questions to the refunds specialist.';
    }

    /**
     * Get the tools available to the agent.
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RefundsAgent,
        ];
    }
}
```

要自定义子智能体向父智能体公开的方式，请在子智能体上实现 `CanActAsTool` 接口，并定义面向工具的名称和描述：

```php
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Contracts\CanActAsTool;
use Laravel\Ai\Enums\Lab;

#[Provider(Lab::Anthropic)]
class RefundsAgent implements Agent, CanActAsTool, HasTools
{
    /**
     * Get the agent's tool name.
     */
    public function name(): string
    {
        return 'refunds_specialist';
    }

    /**
     * Get the agent's tool description.
     */
    public function description(): string
    {
        return 'Determine whether an order is eligible for a refund and explain the next step.';
    }

    // ...
}
```

如果子智能体未实现 `CanActAsTool`，Laravel 将使用智能体不含命名空间的类名作为工具名称，并使用通用描述，要求父智能体传递清晰、自包含的任务描述。每次子智能体调用都在隔离环境中运行，不会接收父智能体的会话历史。

> [!WARNING]
> 子智能体目前不支持需要[人工审批](#human-tool-approval)的工具。如果子智能体的工具需要审批，子智能体会暂停。但是，父智能体会收到正常的工具结果并继续运行，而不会通知你的应用程序有待处理的审批。请在顶层智能体上注册需要审批的工具。

当父智能体正在[流式传输](#streaming)时，其子智能体也会流式传输，除非它们生成[结构化输出](#structured-output)。对于流式传输的子智能体，父智能体会发出初步的 `ToolResult` 事件，其中包含子智能体迄今生成的文本。工具调用的最终结果紧随这些事件之后，因此你在手动迭代事件时可以跳过初步事件：

```php
use Laravel\Ai\Streaming\Events\ToolResult;

foreach ($stream as $event) {
    if ($event instanceof ToolResult && $event->preliminary) {
        continue;
    }

    // ...
}
```

`text`、`usage` 和 `toolResults` 等响应值会忽略初步事件。[Vercel 协议](#stream-protocols)会将它们渲染为原生的流式工具输出，因此 `useChat` 无需任何自定义代码即可显示进度，而 AG-UI 协议会将它们报告为活动快照。子智能体的最终文本会成为工具调用的结果，可通过已完成响应的 `toolResults` 获取。已完成响应的 `text`、`reasoning`、`citations` 和 `usage` 仅包含父智能体自身的输出。要跟踪子智能体的用量，你可以监听 `AgentStreamed` [事件](#events)，并将事件的 `prompt->parentInvocationId` 与父响应的 `invocationId` 进行比较。

<a name="middleware"></a>
### 中间件

智能体支持中间件，允许你在每次生成步骤发送给服务提供者之前拦截并修改它。中间件每个步骤调用一次，因此需要三个步骤的运行会调用它三次。可以使用 `make:agent-middleware` Artisan 命令创建中间件：

```shell
php artisan make:agent-middleware LogPrompts
```

生成的中间件将放置在应用程序的 `app/Ai/Middleware` 目录中。要为智能体添加中间件，请实现 `HasMiddleware` 接口并定义一个返回中间件类数组的 `middleware` 方法：

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Middleware\LogPrompts;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasMiddleware
{
    use Promptable;

    // ...

    /**
     * Get the agent's middleware.
     */
    public function middleware(): array
    {
        return [
            new LogPrompts,
        ];
    }
}
```

每个中间件类都应定义一个 `handle` 方法，该方法接收一个 `PendingStep` 和一个将步骤传递给下一个中间件的 `Closure`：

```php
<?php

namespace App\Ai\Middleware;

use Closure;
use Illuminate\Support\Facades\Log;
use Laravel\Ai\PendingStep;

class LogPrompts
{
    /**
     * Handle the pending generation step.
     */
    public function handle(PendingStep $step, Closure $next)
    {
        Log::info('Prompting agent', ['model' => $step->model]);

        return $next($step);
    }
}
```

除了即将发送的 `provider`、`model`、`instructions`、`messages` 和 `tools` 之外，步骤还会公开已完成的步骤、它们的合并用量以及运行的进度：

```php
$step->steps;
$step->usage;

$step->number;
$step->isFirstStep();
$step->isFinalStep;
```

`withModel`、`withInstructions`、`withMessages`、`withTools`、`onlyTools`、`withoutTools`、`withToolChoice`、`withMaxTokens` 和 `withProviderOptions` 方法各自返回步骤的副本。例如，你可以在智能体使用过某个昂贵的工具后将其移除：

```php
public function handle(PendingStep $step, Closure $next)
{
    if (! $step->isFirstStep()) {
        $step = $step->withoutTools('SearchDocumentation');
    }

    return $next($step);
}
```

或者，你可以通过摘要会话的中间部分，使较长的工具调用循环保持在上下文窗口内：

```php
use App\Ai\Agents\Summarizer;
use Laravel\Ai\Messages\UserMessage;

public function handle(PendingStep $step, Closure $next)
{
    if (count($step->messages) > 40) {
        $summary = (new Summarizer)->prompt(
            collect(array_slice($step->messages, 1, -10))->map->content->implode("\n"),
        )->text;

        $step = $step->withMessages([
            $step->messages[0],
            new UserMessage("Summary of the conversation so far: {$summary}"),
            ...array_slice($step->messages, -10),
        ]);
    }

    return $next($step);
}
```

传递给 `withMessages` 方法的消息只会更改当前步骤发送的内容。后续步骤和已存储的会话仍继续使用完整的、未摘要的历史记录。

你可以使用 `then` 方法在模型回答完该步骤之后、执行其工具调用之前执行代码。这适用于同步和流式响应：

```php
use Laravel\Ai\Gateway\StepResponse;

public function handle(PendingStep $step, Closure $next)
{
    return $next($step)->then(function (StepResponse $response) {
        Log::info('Agent responded', ['text' => $response->text]);
    });
}
```

中间件必须返回 `$next` 的结果、一个 `StepResponse` 或 `StepResult::stop()`。返回一个 `StepResponse` 可以在不调用模型的情况下回答该步骤，例如提供缓存的响应时。返回 `StepResult::stop()` 可结束运行。任何其他返回值都会导致 `LogicException`。

<a name="stopping-runs"></a>
#### 停止运行

要在智能体的下一次模型调用之前结束其运行，请使用 `Stop` 中间件。例如，你可以在用户按下“停止”按钮或运行达到输入令牌预算时停止运行。响应会保留已完成的步骤及其合并用量：

```php
use Illuminate\Support\Facades\Cache;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Middleware\Stop;
use Laravel\Ai\PendingStep;

public function middleware(): array
{
    return [
        // Stop when the user has pressed the "stop" button...
        Stop::when(fn (PendingStep $step) => Cache::has("chat:{$this->user->id}:stopped")),

        // Stop when the run has used at least 50,000 input tokens...
        Stop::unless(fn (PendingStep $step) => $step->usage->inputTokens < 50_000),
    ];
}
```

在每个步骤之前，`when` 在条件为真时停止运行，而 `unless` 在条件为假时停止运行。已停止的流式运行具有 `cancelled` 结束原因。

自定义中间件也可以通过返回 `StepResult::stop()` 而不是 `$next` 的结果来结束运行：

```php
use Laravel\Ai\Gateway\StepResult;

public function handle(PendingStep $step, Closure $next)
{
    return $this->cancelled($step) ? StepResult::stop() : $next($step);
}
```

<a name="anonymous-agents"></a>
### 匿名智能体

有时你可能希望快速与模型交互，而不创建专用的智能体类。你可以使用 `agent` 函数创建一个临时的匿名智能体：

```php
use function Laravel\Ai\{agent};

$response = agent(
    instructions: 'You are an expert at software development.',
    messages: [],
    tools: [],
)->prompt('Tell me about Laravel');
```

匿名智能体也可以生成结构化输出：

```php
use Illuminate\Contracts\JsonSchema\JsonSchema;

use function Laravel\Ai\{agent};

$response = agent(
    schema: fn (JsonSchema $schema) => [
        'number' => $schema->integer()->required(),
    ],
)->prompt('Generate a random number less than 100');
```

<a name="agent-configuration"></a>
### 智能体配置

你可以使用 PHP 属性为智能体配置文本生成选项。以下属性可用：

- `MaxSteps`：智能体在使用工具时可采取的最大步骤数。
- `MaxTokens`：模型可生成的最大令牌数。
- `Model`：智能体应使用的模型。
- `Provider`：智能体要使用的 AI 服务提供者（或用于故障转移的多个服务提供者）。
- `Temperature`：生成时使用的采样温度（0.0 到 1.0）。
- `Timeout`：智能体请求的 HTTP 超时时间（秒）（默认值：60）。
- `TopP`：生成时使用的核采样概率（0.0 到 1.0）。
- `UseCheapestModel`：使用服务提供者最便宜的文本模型以优化成本。
- `UseSmartestModel`：使用服务提供者能力最强的文本模型来处理复杂任务。

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\MaxTokens;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Attributes\Temperature;
use Laravel\Ai\Attributes\Timeout;
use Laravel\Ai\Attributes\TopP;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5')]
#[MaxSteps(10)]
#[MaxTokens(4096)]
#[Temperature(0.7)]
#[Timeout(120)]
#[TopP(0.9)]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

`UseCheapestModel` 和 `UseSmartestModel` 属性允许你为给定的服务提供者自动选择最具成本效益或能力最强的模型，而无需指定模型名称。当你希望在多个服务提供者之间优化成本或能力时，这很有用：

```php
use Laravel\Ai\Attributes\UseCheapestModel;
use Laravel\Ai\Attributes\UseSmartestModel;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Promptable;

#[UseCheapestModel]
class SimpleSummarizer implements Agent
{
    use Promptable;

    // Will use the cheapest model (e.g., Haiku)...
}

#[UseSmartestModel]
class ComplexReasoner implements Agent
{
    use Promptable;

    // Will use the most capable model (e.g., Opus)...
}
```

> [!NOTE]
> `UseCheapestModel` 和 `UseSmartestModel` 选择的底层模型可能会随着 Laravel AI SDK 的版本发布而变化，因为服务提供者会发布新模型。切换模型可能会引入行为变更、已弃用的参数以及显著的成本差异。如果你需要稳定、可预测的模型和定价，请使用 `Model` 属性显式指定模型。

<a name="provider-options"></a>
### 服务提供者选项

如果你的智能体需要传递特定于服务提供者的选项（例如 OpenAI 的推理强度或惩罚设置），请实现 `HasProviderOptions` 契约并定义 `providerOptions` 方法：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasProviderOptions;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasProviderOptions
{
    use Promptable;

    // ...

    /**
     * Get provider-specific generation options.
     */
    public function providerOptions(Lab|string $provider): array
    {
        return match ($provider) {
            Lab::OpenAI => [
                'reasoning' => ['effort' => 'low'],
                'frequency_penalty' => 0.5,
                'presence_penalty' => 0.3,
            ],
            Lab::Anthropic => [
                'thinking' => ['budget_tokens' => 1024],
                'cache_control' => ['type' => 'ephemeral'],
            ],
            default => [],
        };
    }
}
```

`providerOptions` 方法会接收当前正在使用的服务提供者（`Lab` 枚举或字符串），允许你为每个服务提供者返回不同的选项。这在使用[故障转移](#failover)时特别有用，因为每个回退服务提供者都可以接收自己的配置。

上面的 Anthropic 示例还通过 `cache_control` 启用了[提示缓存](#prompt-caching)。

[图像](#images)、[音频](#audio)、[转录](#transcription)、[嵌入](#embeddings)和[重排序](#reranking)构建器也接受服务提供者选项：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')
    ->withProviderOptions(['speed' => 1.25])
    ->generate();
```

你也可以传递一个闭包代替数组，该闭包会接收当前正在使用的服务提供者。

<a name="custom-http-headers"></a>
#### 自定义 HTTP 标头

在应用程序 `config/ai.php` 配置文件中为某个服务提供者配置的标头会随该服务提供者的每个请求一起发送。要按请求发送标头（例如 AI 网关使用的元数据），你可以使用 `withHeaders` 方法，该方法在图像、音频、转录、嵌入和重排序构建器以及[文件上传](#files)上可用：

```php
use Laravel\Ai\Embeddings;

$embeddings = Embeddings::for($chunks)
    ->withHeaders(['cf-aig-metadata' => json_encode(['team' => $team->id])])
    ->withProviderOptions(['dimensions' => 1024])
    ->generate();
```

标头也可以以闭包的形式提供，该闭包会接收当前正在使用的服务提供者。标头不会包含在请求体中，也不会影响[嵌入缓存键](#caching-embeddings)。

<a name="prompt-caching"></a>
### 提示缓存

大多数服务提供者会自动缓存重复的提示前缀，并以折扣价对缓存部分计费。OpenAI、Gemini、Groq、DeepSeek 和 xAI 无需配置，你可以通过响应的用量查看节省情况：

```php
$response->usage->cacheReadInputTokens;
$response->usage->cacheWriteInputTokens;
```

这两个计数都是输入令牌总数的子集，[用量文档](#usage)中对此有进一步讨论。

`anthropic` 和 `bedrock` 服务提供者仅在要求时才进行缓存。`CacheInstructions` 和 `CacheToolDefinitions` 属性会在智能体指令和工具定义末尾放置缓存断点，因此每个会话都会从缓存中读取该前缀，而不是重新写入：

```php
use Laravel\Ai\Attributes\CacheInstructions;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheInstructions]
#[CacheToolDefinitions]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

如果你的指令在每个请求中都会变化（例如其中嵌入了当前日期），请仅使用 `CacheToolDefinitions`。缓存每个请求都会变化的前缀会在每次请求时都创建新的缓存条目，因此你需要为写入缓存付费却永远无法复用。

不支持这些属性的服务提供者会忽略它们，因此智能体在使用[故障转移](#failover)时可以安全地声明它们。

缓存前缀默认保留五分钟。如果你向属性传递 TTL，Anthropic 可以将其保留一小时：

```php
#[CacheInstructions('1h')]
#[CacheToolDefinitions('1h')]
```

或者，可以通过顶层 `cache_control` [服务提供者选项](#provider-options)启用 Anthropic 的自动缓存。这会在请求的最后一个块之后放置单个断点，因此断点会随着会话增长而前移，每一轮都会从缓存中读取之前的轮次。这两种机制可以结合使用。

`CacheMessages` 属性是自动缓存的属性版做法。它会在最后一条消息之后放置断点，让断点随着会话增长而前移，并接受可选的 `'1h'` TTL。`anthropic`、`bedrock` 和 `openrouter` 服务提供者都支持它：

```php
use Laravel\Ai\Attributes\CacheMessages;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheToolDefinitions]
#[CacheMessages]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

如果你同时传入顶层 `cache_control` 服务提供者选项，它的优先级高于 `CacheMessages` 属性。

> [!WARNING]
> 服务提供者按照工具、指令、消息的顺序构建提示，因此一小时的断点不能跟在有效期更短的断点之后。例如，`#[CacheToolDefinitions('1h')]` 与 `#[CacheInstructions('5m')]` 一起使用是允许的，但 `#[CacheInstructions('1h')]` 与 `#[CacheToolDefinitions('5m')]` 一起使用会抛出 `InvalidArgumentException`。同样，如果你的指令或工具定义的缓存时间不足一小时，一小时的 `CacheMessages` 属性或顶层 `cache_control` 选项也会抛出异常。

<a name="human-tool-approval"></a>
## 人工工具审批

> [!WARNING]
> 工具审批要求在恢复运行时能够获取到暂停轮次的历史记录。你应该使用 `Conversational` 智能体（例如使用 `RemembersConversations` trait 的智能体），或使用 [`withMessages` 方法](#conversation-context)从应用程序前端提供历史记录。两者都不做的智能体在工具暂停时会抛出 `ApprovalNotResumableException`。

执行敏感或不可逆操作的工具可能需要在执行前获得人工审批。要使工具可审批，请实现 `Approvable` 契约并使用 `InteractsWithApprovals` trait。可审批的工具默认需要审批：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Storage;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class DeleteFile implements Approvable, Tool
{
    use InteractsWithApprovals;

    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'Delete a file from storage.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        Storage::delete($request['path']);

        return "Deleted [{$request['path']}].";
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'path' => $schema->string()->required(),
        ];
    }
}
```

要根据工具调用的参数确定是否需要审批，请在工具上定义 `needsApproval` 方法。该方法可以返回布尔值或包含审批请求原因的 `Approval` 实例：

```php
use Laravel\Ai\Approvals\Approval;

/**
 * Determine whether the tool needs approval for the given request.
 */
protected function needsApproval(Request $request): Approval|bool
{
    return str_starts_with($request['path'], 'temporary/')
        ? false
        : Approval::required('This will permanently delete a file.');
}
```

从智能体的 `tools` 方法返回工具时，你可以覆盖该工具的审批要求：

```php
public function tools(): iterable
{
    return [
        (new SendNotification)->withoutApproval(),
        (new DeleteFile)->requireApproval('Deletion review required.'),
    ];
}
```

当调用可审批的工具时，智能体会在执行前暂停。你可以检查响应的待处理审批，其中包含每个工具调用的 ID、工具名称、参数和审批原因：

```php
$response = (new FileAssistant)
    ->forUser($user)
    ->prompt('Delete the old invoice.');

if ($response->hasPendingApprovals()) {
    foreach ($response->pendingApprovals as $approval) {
        // $approval->id
        // $approval->tool
        // $approval->arguments
        // $approval->reason
    }
}
```

要恢复智能体，请继续会话并提供包含每个待处理工具调用决定的 `Decisions` 实例。决定可以批准调用、拒绝调用，或在执行前编辑其参数：

```php
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt(Decisions::from([
        'call_abc' => Decision::approve(),
        'call_ghi' => Decision::reject('The invoice must be retained.'),
    ]));
```

> [!WARNING]
> 暂停的轮次是通过其会话和待处理的工具调用进行匹配的，而不是通过暂停它们的参与者。因此，你的应用程序应在恢复会话之前授权对该会话的访问，如[完整审批流程](#complete-approval-flow)所示，或使用会话存储的 `conversationBelongsTo` 方法验证访问权限。

布尔值 `true` 和 `false` 可用作批准和拒绝的简写。每个待处理的工具调用都必须收到一个决定。未知、缺失或之前已处理过的工具调用 ID 会导致抛出 `ApprovalMismatchException`。你可以使用 `approveRemaining` 或 `rejectRemaining` 方法为没有显式决定的调用提供默认值：

```php
$decisions = Decisions::from([
    'call_abc' => true,
])->rejectRemaining('Not approved.');

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt($decisions);
```

带有结果的拒绝（例如 `Decision::reject('Not approved.')`）会返回给模型，使其可以继续响应。不带结果的拒绝会在记录拒绝后停止生成循环。

工具审批由 `prompt`、`stream`、`queue`、`broadcast`、`broadcastNow` 和 `broadcastOnQueue` 方法支持。

在流式传输和广播期间，暂停由 `tool_approval_request` 事件表示。使用 [Vercel AI SDK 流协议](#stream-protocols)时，审批请求和结果使用该协议原生的工具审批部分发出，而 Agent User Interaction 协议将它们报告为中断。

使用任一协议的客户端都会将其决定与会话的其余内容一起提交，因此可以将[聊天请求](#frontend-integration)直接传递给智能体：

```php
$chat = Vercel::chat($request);

return (new FileAssistant)
    ->continue($conversationId, as: $request->user())
    ->stream($chat)
    ->usingProtocol($chat->protocol());
```

当暂停的轮次恢复时，恢复的步骤会合并到该轮次中，因此每个轮次都存储为单条助手消息。响应的 `assistantMessageId` 包含已暂停消息的 ID，并且该消息的用量包括暂停和恢复两部分。

对于队列中的智能体，生成的响应会传递给 `then` 回调，Laravel 还会分发一个 `ToolApprovalRequested` 事件。

Laravel 会在要求模型继续之前存储已批准工具的结果。如果此时生成失败，审批已经处理完毕。请使用普通的文本提示继续会话，而不是再次提交相同的审批决定。

<a name="complete-approval-flow"></a>
### 完整审批流程

以下路由演示了完整的审批流程，它接受来自聊天屏幕的新文本提示或审批决定。此示例假设应用程序的 `User` 模型使用了 `HasConversations` trait：

```php
use App\Ai\Agents\FileAssistant;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;
use Illuminate\Validation\Rule;
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Models\Conversation;

Route::post('/chat/{conversation}', function (Request $request, Conversation $conversation) {
    Gate::authorize('view', $conversation);

    $validated = $request->validate([
        'message' => ['nullable', 'string', 'required_without:decisions', 'prohibits:decisions'],
        'decisions' => ['nullable', 'array', 'required_without:message', 'prohibits:message'],
        'decisions.*.action' => ['required_with:decisions', Rule::in(['approve', 'reject'])],
        'decisions.*.result' => ['nullable', 'string'],
    ]);

    $prompt = isset($validated['decisions'])
        ? Decisions::from(collect($validated['decisions'])->map(
            fn (array $decision) => match ($decision['action']) {
                'approve' => Decision::approve(),
                'reject' => Decision::reject($decision['result'] ?? null),
            }
        )->all())
        : $validated['message'];

    $response = (new FileAssistant)
        ->continue($conversation->id, as: $request->user())
        ->prompt($prompt);

    return [
        'conversation_id' => $response->conversationId,
        'status' => $response->hasPendingApprovals() ? 'awaiting_approval' : 'complete',
        'message' => $response->text,
        'approvals' => $response->pendingApprovals,
    ];
})->middleware('auth');
```

当响应状态为 `awaiting_approval` 时，聊天屏幕应渲染待处理的审批，并使用工具调用 ID 作为每个决定的键，将用户的选择提交到同一端点。否则，屏幕可以提交普通的 `message` 值：

```json
{
    "decisions": {
        "call_abc": {
            "action": "approve"
        },
        "call_def": {
            "action": "reject",
            "result": "The invoice must be retained."
        }
    }
}
```

<a name="images"></a>
## 图像

`Laravel\Ai\Image` 类可用于使用 `openai`、`gemini` 或 `xai` 服务提供者生成图像：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

`square`、`portrait` 和 `landscape` 方法可用于控制图像的宽高比，而 `quality` 方法可用于引导模型确定最终图像质量（`high`、`medium`、`low`）。`timeout` 方法可用于指定 HTTP 超时时间（秒）：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')
    ->quality('high')
    ->landscape()
    ->timeout(120)
    ->generate();
```

你可以使用 `attachments` 方法附加参考图像：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Image;

$image = Image::of('Update this photo of me to be in the style of an impressionist painting.')
    ->attachments([
        Files\Image::fromStorage('photo.jpg'),
        // Files\Image::fromPath('/home/laravel/photo.jpg'),
        // Files\Image::fromUrl('https://example.com/photo.jpg'),
        // $request->file('photo'),
    ])
    ->landscape()
    ->generate();
```

某些服务提供者可以在单个请求中生成多张图像。OpenAI、Azure 和 xAI 接受 `n` [服务提供者选项](#provider-options)，响应将包含返回的每张图像：

```php
$response = Image::of('A donut sitting on the kitchen counter')
    ->withProviderOptions(['n' => 4])
    ->generate();

count($response);           // 4
$response->images;          // A collection of generated images...
$response->firstImage();    // The first generated image...
```

生成的图像可以轻松存储在应用程序 `config/filesystems.php` 配置文件中配置的默认磁盘上：

```php
$image = Image::of('A donut sitting on the kitchen counter')->generate();

$path = $image->store();
$path = $image->storeAs('image.jpg');
$path = $image->storePublicly();
$path = $image->storePubliclyAs('image.jpg');
```

图像生成也可以加入队列：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Responses\ImageResponse;

Image::of('A donut sitting on the kitchen counter')
    ->portrait()
    ->queue()
    ->then(function (ImageResponse $image) {
        $path = $image->store();

        // ...
    });
```

<a name="audio"></a>
## 音频

`Laravel\Ai\Audio` 类可用于根据给定的文本生成音频：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

你还可以使用 Laravel `Stringable` 类提供的 `toAudio` 方法从字符串生成音频：

```php
use Illuminate\Support\Str;

$audio = Str::of('I love coding with Laravel.')->toAudio();
```

`male`、`female` 和 `voice` 方法可用于确定生成音频的声音：

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->generate();

$audio = Audio::of('I love coding with Laravel.')
    ->voice('voice-id-or-name')
    ->generate();
```

同样，`instructions` 方法可用于动态指导模型生成的音频应当听起来如何：

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->instructions('Said like a pirate')
    ->generate();
```

生成的音频可以轻松存储在应用程序 `config/filesystems.php` 配置文件中配置的默认磁盘上：

```php
$audio = Audio::of('I love coding with Laravel.')->generate();

$path = $audio->store();
$path = $audio->storeAs('audio.mp3');
$path = $audio->storePublicly();
$path = $audio->storePubliclyAs('audio.mp3');
```

音频生成也可以加入队列：

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Responses\AudioResponse;

Audio::of('I love coding with Laravel.')
    ->queue()
    ->then(function (AudioResponse $audio) {
        $path = $audio->store();

        // ...
    });
```

<a name="transcription"></a>
## 转录

`Laravel\Ai\Transcription` 类可用于为给定音频生成转录文本：

```php
use Laravel\Ai\Transcription;

$transcript = Transcription::fromPath('/home/laravel/audio.mp3')->generate();
$transcript = Transcription::fromStorage('audio.mp3')->generate();
$transcript = Transcription::fromUpload($request->file('audio'))->generate();

return (string) $transcript;
```

`diarize` 方法可用于表示你希望响应除了原始文本转录外还包含说话人分离的转录，使你可以访问按说话人分段的转录：

```php
$transcript = Transcription::fromStorage('audio.mp3')
    ->diarize()
    ->generate();
```

转录生成也可以加入队列：

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Responses\TranscriptionResponse;

Transcription::fromStorage('audio.mp3')
    ->queue()
    ->then(function (TranscriptionResponse $transcript) {
        // ...
    });
```

<a name="text-summarization"></a>
## 文本摘要

你可以使用 Laravel `Stringable` 类提供的 `summarize` 方法对文本进行摘要。默认情况下，摘要不超过三句话，并使用所配置服务提供者最便宜的文本模型生成：

```php
use Illuminate\Support\Str;

$summary = Str::of($article)->summarize();
```

你可以指定生成摘要时使用的最大句子数、服务提供者、模型和超时时间。`Str` 类还提供了该方法的静态版本：

```php
use Laravel\Ai\Enums\Lab;

$summary = Str::of($article)->summarize(
    sentences: 4,
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 30,
);

$summary = Str::summarize($article, sentences: 4);
```

<a name="embeddings"></a>
## 嵌入

你可以使用 Laravel `Stringable` 类提供的新 `toEmbeddings` 方法轻松地为任何给定字符串生成向量嵌入：

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

或者，你可以使用 `Embeddings` 类一次为多个输入生成嵌入：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

你可以为嵌入指定维度和服务提供者：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->dimensions(1536)
    ->generate(Lab::OpenAI, 'text-embedding-3-small');
```

<a name="multimodal-embeddings"></a>
### 多模态嵌入

除了字符串，`Embeddings::for` 方法还接受图像、音频、文档和视频输入，允许你为非文本内容生成嵌入。Gemini 支持图像、音频、文档和视频嵌入，而 VoyageAI 支持图像和视频嵌入：

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

$response = Embeddings::for([
    'A vineyard at sunset.',
    Image::fromStorage('vineyard.jpg'),
    Video::fromPath('/home/laravel/tour.mp4'),
])->generate(Lab::Gemini);
```

多模态输入使用与[附件所使用的文件类](#attachments)相同的类。这些文件可以从本地路径、文件系统磁盘、远程 URL 或 Base64 编码的内容创建。图像、文档和视频也可以从上传文件创建，而文档可以从原始字符串内容创建：

```php
use Laravel\Ai\Files\Audio;
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

Image::fromPath('/home/laravel/photo.jpg');
Image::fromStorage('photo.jpg');
Image::fromUpload($request->file('photo'));

Audio::fromPath('/home/laravel/clip.mp3');
Audio::fromStorage('clip.mp3');

Video::fromPath('/home/laravel/video.mp4');
Video::fromStorage('video.mp4');
Video::fromUpload($request->file('video'));

Document::fromUrl('https://example.com/report.pdf');
Document::fromString('Laravel is a PHP framework.', 'text/plain');
Document::fromUpload($request->file('report'));
```

> [!NOTE]
> VoyageAI 不允许在单个请求中混合使用远程 URL 媒体和 Base64 编码的媒体。本地文件、已存储的文件和上传的文件会作为 Base64 编码内容发送，文本输入可以与任一媒体源组合。请查阅服务提供者的文档，以确定可用的多模态模型和输入。

<a name="querying-embeddings"></a>
### 查询嵌入

生成嵌入后，你通常会将它们存储在数据库的 `vector` 列中以便日后查询。Laravel 通过 `pgvector` 扩展和 MariaDB 为 PostgreSQL 上的向量列提供原生支持。要开始使用，请在迁移中定义一个 `vector` 列，并指定维度数量：

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536);
    $table->timestamps();
});
```

你还可以添加向量索引以加快相似度搜索。在向量列上调用 `index` 时，Laravel 会自动创建一个使用余弦距离的 HNSW 索引：

```php
$table->vector('embedding', dimensions: 1536)->index();
```

在 Eloquent 模型上，你应该使用 `AsVector` 类型转换来转换向量列：

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

要查询相似记录，请使用 `whereVectorSimilarTo` 方法。该方法按最小余弦相似度（在 `0.0` 和 `1.0` 之间，其中 `1.0` 表示完全相同）筛选结果，并按相似度对结果排序：

```php
use App\Models\Document;

$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

`$queryEmbedding` 可以是由浮点数组成的数组或普通字符串。当给定字符串时，Laravel 会自动为其生成嵌入：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

如果需要更多控制，你可以单独使用更底层的 `whereVectorDistanceLessThan`、`selectVectorDistance` 和 `orderByVectorDistance` 方法：

```php
$documents = Document::query()
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

如果你希望让智能体能够以工具的形式执行相似度搜索，请查阅[相似度搜索](#similarity-search)工具文档。

> [!NOTE]
> 向量查询目前支持使用 `pgvector` 扩展的 PostgreSQL 连接，或使用其原生向量支持的 MariaDB 11.7 或更高版本。

<a name="caching-embeddings"></a>
### 缓存嵌入

嵌入生成可以被缓存，以避免对相同输入进行冗余的 API 调用。要启用缓存，请将 `ai.caching.embeddings.cache` 配置选项设置为 `true`：

```php
'caching' => [
    'embeddings' => [
        'cache' => true,
        'store' => env('CACHE_STORE', 'database'),
        'individually' => true,
        // ...
    ],
],
```

启用缓存后，嵌入会被缓存 30 天。缓存键基于服务提供者、模型、维度和输入内容，确保相同请求返回缓存结果，而不同配置生成新的嵌入。

默认情况下，每个输入的嵌入都缓存在各自的键下，因此即使输入集合或其顺序发生变化，后续请求仍可命中之前见过的输入的缓存。要改为在单个键下缓存整个输入集合，请将 `ai.caching.embeddings.individually` 配置选项设置为 `false`。

即使全局缓存已禁用，你也可以使用 `cache` 方法为特定请求启用缓存：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache()
    ->generate();
```

你可以指定自定义的缓存持续时间（秒）：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache(seconds: 3600) // Cache for 1 hour
    ->generate();
```

`toEmbeddings` Stringable 方法也接受 `cache` 参数：

```php
// Cache with default duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: true);

// Cache for a specific duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: 3600);
```

<a name="reranking"></a>
## 重排序

重排序允许你根据文档与给定查询的相关性重新排列文档列表。这对于利用语义理解改进搜索结果很有用：

`Laravel\Ai\Reranking` 类可用于对文档进行重排序：

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

// Access the top result...
$response->first()->document; // "Laravel is a PHP web application framework."
$response->first()->score;    // 0.95
$response->first()->index;    // 1 (original position)
```

`limit` 方法可用于限制返回的结果数，而 `timeout` 方法可用于指定 HTTP 超时时间（秒），默认值为 30：

```php
$response = Reranking::of($documents)
    ->limit(5)
    ->timeout(60)
    ->rerank('search query');
```

<a name="reranking-collections"></a>
### 重排序集合

为方便起见，可以使用 `rerank` 宏对 Laravel 集合进行重排序。第一个参数指定用于重排序的字段，第二个参数是查询：

```php
// Rerank by a single field...
$posts = Post::all()
    ->rerank('body', 'Laravel tutorials');

// Rerank by multiple fields (sent as JSON)...
$reranked = $posts->rerank(['title', 'body'], 'Laravel tutorials');

// Rerank using a closure to build the document...
$reranked = $posts->rerank(
    fn ($post) => $post->title.': '.$post->body,
    'Laravel tutorials'
);
```

你还可以限制结果数量并指定服务提供者：

```php
$reranked = $posts->rerank(
    by: 'content',
    query: 'Laravel tutorials',
    limit: 10,
    provider: Lab::Cohere,
    timeout: 60,
);
```

<a name="classification"></a>
## 分类

> [!WARNING]
> 分类目前属于实验性功能，其 API 可能会在 AI SDK 未来的小版本中发生变化。

分类允许你针对给定的字符串或数据数组提出一组固定的问题，并为每个问题获得带概率的类型化答案，而不是自由格式的文本。这对于路由、审核和评分很有用，因为你需要将答案与阈值进行比较，或在测试中对其进行断言。

`Laravel\Ai\Classification` 类可用于对内容进行分类。每个问题都有一个键，相应的答案可以使用该键从响应中检索：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Classification\Choice;
use Laravel\Ai\Classification\Score;

$result = Classification::of($supportRequest)
    ->questions([
        'urgent' => new Boolean('Does this request need an immediate response?', [
            'true' => 'Explicitly time-sensitive',
            'false' => 'No urgency expressed',
        ]),
        'department' => new Choice('Which team should handle this request?', [
            'billing' => 'Payments, invoices, and refunds',
            'technical' => 'Bugs, outages, and integrations',
            'sales' => 'Pricing, plans, and upgrades',
        ]),
        'frustration' => new Score('How frustrated is the customer?', [
            'Calm',
            'Frustrated',
            'Very angry',
        ]),
    ])
    ->classify();
```

`Boolean` 问题返回答案为“true”的概率。`isTrue` 方法可用于确定该概率是否达到给定阈值，该阈值默认为 `0.5`：

```php
$result['urgent']->probability;             // 0.94
$result['urgent']->isTrue(threshold: 0.8);  // true
```

`Choice` 问题返回给定选项之一以及每个选项的概率。`confidence` 属性表示服务提供者对所有概率的整体确定程度，当服务提供者无法衡量时为 `null`：

```php
$result['department']->choice;                      // 'technical'
$result['department']->probabilityOf('technical');  // 0.87
$result['department']->probabilities;               // ['billing' => 0.08, 'technical' => 0.87, 'sales' => 0.05]
$result['department']->confidence;                  // 0.82
```

`Score` 问题返回所提供有序层级上的位置。`score` 属性是概率加权的，可能落在两个层级之间，而 `level` 和 `label` 方法描述最可能所处的层级：

```php
$result['frustration']->score;          // 1.24, the probability-weighted level
$result['frustration']->level();        // 1, the most probable level
$result['frustration']->label();        // 'Frustrated'
$result['frustration']->normalized();   // 0.62, the score as a fraction of the highest level
$result['frustration']->probabilities;  // [0.12, 0.52, 0.36]
```

当单个句子不足以说明时，提供给 `Boolean` 问题的标准、提供给 `Choice` 问题的选项描述以及提供给 `Score` 问题的层级都可以是数组。`Choice` 问题至少需要两个选项，而 `Score` 问题至少需要两个层级。

响应可以被迭代、计数并作为数组访问。此外，`answer` 方法可用于检索单个答案，而 `collect` 方法以[集合](/docs/{{version}}/collections)形式返回所有答案：

```php
$result->answer('urgent');
$result->collect();

$result->usage;
$result->meta->provider;
```

<a name="classifying-images"></a>
### 对图像分类

使用 OpenAI、兼容 OpenAI、Gemini、TypeSafe、OpenRouter 或 Laravel Cloud 服务提供者时，可以将图像作为第二个参数传入 `of` 方法，从而与给定内容一起分类。图像可以使用与[附件所使用的文件类](#attachments)相同的类创建：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Files\Image;

$result = Classification::of('Inspect the product in this photo.', [
    Image::fromPath($photo),
])
    ->question('damaged', new Boolean('Does the product have visible damage?'))
    ->classify(provider: 'openai');
```

要在问题中引用特定的图像，请使用字符串键附加图像。SDK 会将每个图像的键作为其名称发送给服务提供者：

```php
$result = Classification::of('Inspect the products in these photos.', [
    'front' => Image::fromPath($front),
    'back' => Image::fromPath($back),
])
    ->question('damaged', new Boolean('Is the product in `front` or `back` damaged?'))
    ->classify();
```

<a name="yes-or-no-decisions"></a>
### 是或否判定

对于单个是或否判定，你可以使用 Laravel `Stringable` 类提供的 `decide` 方法，它返回布尔值而不是完整响应。你可以描述“是”和“否”的含义，并指定答案必须达到的概率，默认值为 `0.5`：

```php
use Illuminate\Support\Str;

if (Str::of($message)->decide('Is this spam?')) {
    // ...
}

$spam = Str::of($message)->decide('Is this spam?', criteria: [
    'true' => 'Unsolicited bulk mail.',
    'false' => 'A genuine message from a customer.',
], threshold: 0.9);
```

<a name="choosing-from-collections"></a>
### 从集合中选择

要从选项列表中快速选择其中一项，你可以使用 Laravel `Collection` 类上的 `decide` 方法。该方法接受一个问题以及要分类的文本，并从集合中返回所选的项。

字符串和枚举集合可以直接使用，而其他项应使用 `by` 参数进行命名。你还可以通过 `describe` 参数提供字段、字段数组或闭包，以便为模型提供有关每个选项的更多细节：

```php
$department = collect(['billing', 'technical', 'sales'])
    ->decide('Which team should handle this request?', $ticket->body);

$priority = collect(Priority::cases())
    ->decide('How urgent is this request?', $ticket->body);

$department = Department::all()->decide(
    'Which department should handle this request?',
    $ticket->body,
    by: 'name',
    describe: 'description',
);
```

通过 `describe` 参数定义的描述充当模型用来确定文本是否匹配该选项的标准，这在仅凭选项名称有歧义时很有帮助。当向 `describe` 参数提供闭包时，它会接收每个项，并应返回描述该项的字符串或数组：

```php
$priority = collect(Priority::cases())->decide(
    'How urgent is this request?',
    $ticket->body,
    describe: fn (Priority $priority) => $priority->description(),
);
```

当字符串集合以字符串为键时，其键用作选项，其值用作描述，并返回所选的键。如果给定了 `threshold` 且所选选项的概率低于该值，则返回 `null`：

```php
$department = collect([
    'billing' => 'Payments, invoices, and refunds',
    'technical' => 'Bugs, outages, and integrations',
])->decide('Which team should handle this request?', $ticket->body, threshold: 0.6) ?? 'triage';
```

<a name="files"></a>
## 文件

`Laravel\Ai\Files` 类或各个文件类可用于将文件存储在你的 AI 提供者处，以便稍后在会话中使用。这对于大型文档或你希望多次引用而无需重新上传的文件很有用：

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;

// Store a file from a local path...
$response = Document::fromPath('/home/laravel/document.pdf')->put();
$response = Image::fromPath('/home/laravel/photo.jpg')->put();

// Store a file that is stored on a filesystem disk...
$response = Document::fromStorage('document.pdf', disk: 'local')->put();
$response = Image::fromStorage('photo.jpg', disk: 'local')->put();

// Store a file that is stored on a remote URL...
$response = Document::fromUrl('https://example.com/document.pdf')->put();
$response = Image::fromUrl('https://example.com/photo.jpg')->put();

return $response->id;
```

你也可以存储原始内容或上传的文件：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

// Store raw content...
$stored = Document::fromString('Hello, World!', 'text/plain')->put();

// Store an uploaded file...
$stored = Document::fromUpload($request->file('document'))->put();
```

文件存储后，你可以在通过智能体生成文本时引用该文件，而不必重新上传：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromId('file-id') // Attach a stored document...
    ]
);
```

要检索之前存储的文件，请使用文件实例上的 `get` 方法：

```php
use Laravel\Ai\Files\Document;

$file = Document::fromId('file-id')->get();

$file->id;
$file->mimeType();
```

要从服务提供者删除文件，请使用 `delete` 方法：

```php
Document::fromId('file-id')->delete();
```

默认情况下，`Files` 类使用应用程序 `config/ai.php` 配置文件中配置的默认 AI 服务提供者。对于大多数操作，你可以使用 `provider` 参数指定不同的服务提供者：

```php
$response = Document::fromPath(
    '/home/laravel/document.pdf'
)->put(provider: Lab::Anthropic);
```

你可以使用 `withProviderOptions` 方法传递服务提供者特定的上传选项。例如，你可以设置 OpenAI 文件的 `purpose`：

```php
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/knowledge.txt')
    ->withProviderOptions(['purpose' => 'assistants'])
    ->put();
```

要为每个服务提供者限定选项，请传递一个接收当前服务提供者的闭包：

```php
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/training.jsonl')
    ->withProviderOptions(fn (Lab|string $provider) => match ($provider) {
        Lab::OpenAI => ['purpose' => 'fine-tune'],
        default => [],
    })
    ->put();
```

<a name="using-stored-files-in-conversations"></a>
### 在会话中使用已存储的文件

文件与服务提供者一起存储后，你可以在智能体会话中使用 `Document` 或 `Image` 类上的 `fromId` 方法引用它：

```php
use App\Ai\Agents\DocumentAnalyzer;
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

$stored = Document::fromPath('/path/to/report.pdf')->put();

$response = (new DocumentAnalyzer)->prompt(
    'Summarize this document.',
    attachments: [
        Document::fromId($stored->id),
    ],
);
```

同样，可以使用 `Image` 类引用已存储的图像：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Image;

$stored = Image::fromPath('/path/to/photo.jpg')->put();

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Image::fromId($stored->id),
    ],
);
```

<a name="vector-stores"></a>
## 向量存储

向量存储允许你创建可搜索的文件集合，用于检索增强生成（RAG）。`Laravel\Ai\Stores` 类提供了创建、检索和删除向量存储的方法：

```php
use Laravel\Ai\Stores;

// Create a new vector store...
$store = Stores::create('Knowledge Base');

// Create a store with additional options...
$store = Stores::create(
    name: 'Knowledge Base',
    description: 'Documentation and reference materials.',
    expiresWhenIdleFor: days(30),
);

return $store->id;
```

要按 ID 检索现有向量存储，请使用 `get` 方法：

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

$store->id;
$store->name;
$store->fileCounts;
$store->ready;
```

要删除向量存储，请使用 `Stores` 类或存储实例上的 `delete` 方法：

```php
use Laravel\Ai\Stores;

// Delete by ID...
Stores::delete('store_id');

// Or delete via a store instance...
$store = Stores::get('store_id');

$store->delete();
```

<a name="adding-files-to-stores"></a>
### 向存储添加文件

拥有向量存储后，你可以使用 `add` 方法向其中添加[文件](#files)。添加到存储的文件会自动建立索引，以便使用[文件搜索服务提供者工具](#file-search)进行语义搜索：

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

// Add a file that has already been stored with the provider...
$document = $store->add('file_id');
$document = $store->add(Document::fromId('file_id'));

// Or, store and add a file in one step...
$document = $store->add(Document::fromPath('/path/to/document.pdf'));
$document = $store->add(Document::fromStorage('manual.pdf'));
$document = $store->add($request->file('document'));

$document->id;
$document->fileId;
```

> **注意：** 通常，在将之前存储的文件添加到向量存储时，返回的文档 ID 会与文件先前分配的 ID 相匹配；但是，某些向量存储服务提供者可能会返回一个新的、不同的“文档 ID”。因此，建议你始终将两个 ID 都存储在数据库中，以备将来参考。

向 Gemini 存储添加文件时，Laravel 会等待导入完成，以便在调用返回后文档即可被搜索。如果导入失败或超过五分钟，将抛出 `Laravel\Ai\Exceptions\AiException`，因此你可能希望在[队列任务](/docs/{{version}}/queues)中添加 Gemini 文件。

在向存储添加文件时，你可以附带元数据。之后在使用[文件搜索服务提供者工具](#file-search)时，可以使用这些元数据筛选搜索结果：

```php
$store->add(Document::fromPath('/path/to/document.pdf'), metadata: [
    'author' => 'Taylor Otwell',
    'department' => 'Engineering',
    'year' => 2026,
]);
```

要从存储中移除文件，请使用 `remove` 方法：

```php
$store->remove('file_id');
```

从向量存储中移除文件并不会将其从服务提供者的[文件存储](#files)中移除。要从向量存储中移除文件并将其从文件存储中永久删除，请使用 `deleteFile` 参数：

```php
$store->remove('file_abc123', deleteFile: true);
```

<a name="listing-store-documents"></a>
### 列出存储中的文档

**支持的服务提供者：** OpenAI、Azure、Gemini

要列出存储中的文档，请使用 `documents` 方法。该方法返回一个[惰性集合](/docs/{{version}}/collections#lazy-collections)，因此只有当你迭代集合时，才会从服务提供者请求每页文档：

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

foreach ($store->documents() as $document) {
    $document->id;
    $document->fileId;
    $document->status;
    $document->metadata;
}
```

`status` 属性是 `Laravel\Ai\Enums\StoreDocumentStatus` 枚举值 `Completed`、`Pending` 或 `Failed`，如果服务提供者未报告状态则为 `null`。你可以使用 `completed` 方法确定服务提供者是否已完成对文档的处理。添加文件时附带的任何元数据都会以数组形式返回。

文档的 ID 并不总是与其来源文件的 ID 相同，因此你应该将文档本身或其 `id` 传递给 `remove` 方法。Gemini 不会返回原始文件的 ID，因此对于 Gemini 存储，`fileId` 属性将为 `null`。

由于移除文档会改变服务提供者返回的页面，你应该先使用 `collect` 方法收集要移除的文档，然后再移除它们：

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;

$store->documents()
    ->filter(fn (StoreDocument $document) => $document->status === StoreDocumentStatus::Failed)
    ->collect()
    ->each(fn (StoreDocument $document) => $store->remove($document));
```

<a name="usage"></a>
## 用量

每个响应都包含一个 `usage` 属性，其中包含服务提供者报告的令牌计数。输入和输出计数是总数，因此被计为缓存令牌或推理令牌的令牌也包含在它们所属的总数中：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->usage->inputTokens;
$response->usage->outputTokens;
$response->usage->totalTokens();
```

文本生成返回一个 `Laravel\Ai\Responses\Data\TextUsage` 实例，它进一步细分这些总数。当服务提供者未报告某个值时，该值将为 `null` 而不是 `0`：

```php
$response->usage->cacheReadInputTokens; // Subset of the input tokens read from a prompt cache...
$response->usage->cacheWriteInputTokens; // Subset of the input tokens written to a prompt cache...
$response->usage->reasoningTokens; // Subset of the output tokens spent on reasoning...

$response->usage->uncachedInputTokens(); // Input tokens that were neither read from nor written to the cache...
```

缓存读取、缓存写入和未缓存输入按不同费率计费，因此你应该分别核算这三个计数，而不是仅使用输入总数。

其余功能返回一个包含其特定计数的用量对象：

<div class="overflow-auto">

| 功能 | 用量对象 | 新增内容 |
|---|---|---|
| 文本、分类 | `TextUsage` | 缓存读取、缓存写入和推理令牌 |
| 图像 | `ImageUsage` | `imageInputTokens` 和 `imageOutputTokens` |
| 转录 | `TranscriptionUsage` | `audioSeconds`，被转录音频的时长 |
| 重排序 | `RerankingUsage` | `searchUnits`，某些服务提供者以此代替令牌计费 |
| 音频、嵌入 | `Usage` | |

</div>

并非每个服务提供者都会报告每个计数，服务提供者未报告的计数将为 `null`：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Transcription;

Image::of('A donut sitting on the kitchen counter')->generate()->usage->imageOutputTokens;

Transcription::fromPath('/home/laravel/meeting.mp3')->generate()->usage->audioSeconds;
```

<a name="failover"></a>
## 故障转移

在发送提示或生成其他媒体时，你可以提供服务提供者 / 模型数组，以便在主服务提供者遇到服务中断或速率限制时自动故障转移到备用服务提供者 / 模型：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Image;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [Lab::OpenAI, Lab::Anthropic],
);

$image = Image::of('A donut sitting on the kitchen counter')
    ->generate(provider: [Lab::Gemini, Lab::xAI]);
```

仅当抛出 `FailoverableException` 时才会进行故障转移——例如速率限制（`RateLimitedException`）、服务提供者过载或不可用（`ProviderOverloadedException`），或额度不足（`InsufficientCreditsException`）。普通错误（例如验证错误或错误请求）不会触发故障转移。

当你传递纯服务提供者列表（例如 `[Lab::OpenAI, Lab::Anthropic]`）时，每个服务提供者使用其默认模型。要为故障转移链中的每个服务提供者指定特定模型，请传递一个以服务提供者为键的关联数组，使用 `Lab` 枚举的 `value` 作为键（枚举项不能直接用作 PHP 数组键）：

```php
use Laravel\Ai\Enums\Lab;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [
        Lab::Gemini->value => 'gemini-3-flash-preview',
        Lab::DeepSeek->value => 'deepseek-v4-pro',
    ],
);
```

<a name="testing"></a>
## 测试

伪造队列中的图像、音频、转录或嵌入生成时，队列生成上注册的任何 `then` 回调都会以伪造的响应作为参数被调用，使你可以测试回调中包含的逻辑。如果你希望不调用这些回调，也可以使用 `Queue::fake()` 伪造队列。

<a name="testing-agents"></a>
### 智能体

要在测试期间伪造智能体的响应，请在智能体类上调用 `fake` 方法。你可以选择提供响应数组或闭包：

```php
use App\Ai\Agents\SalesCoach;

// Automatically generate a fixed response for every prompt...
SalesCoach::fake();

// Provide a list of prompt responses...
SalesCoach::fake([
    'First response',
    'Second response',
]);

// Dynamically handle prompt responses based on the incoming prompt...
SalesCoach::fake(function (string $prompt) {
    return 'Response for: '.$prompt;
});
```

伪造返回结构化输出的智能体时，你可以提供数组作为响应。智能体将返回包含给定数据的结构化响应：

```php
SalesCoach::fake([
    ['score' => 87],
]);
```

你也可以伪造正在等待工具审批的响应：

```php
use Laravel\Ai\Approvals\PendingApproval;
use Laravel\Ai\Responses\AgentResponse;

FileAssistant::fake([
    AgentResponse::fakeWithPendingApprovals([
        new PendingApproval(
            id: 'call_abc',
            tool: 'DeleteFile',
            arguments: ['path' => 'invoice.pdf'],
            reason: 'This will permanently delete a file.',
        ),
    ]),
]);

$response = (new FileAssistant)->prompt('Delete the invoice.');

$response->hasPendingApprovals(); // true
```

此外，你可以伪造包含推理的响应。伪造会发出推理事件，因此推理也会在流式运行中报告：

```php
use Laravel\Ai\Responses\AgentResponse;

SalesCoach::fake([
    AgentResponse::fakeWithReasoning('They asked about pricing.', 'Plans start at $10.'),
]);

$response = (new SalesCoach)->stream('What does it cost?');

foreach ($response as $event) {
    // ...
}

$response->reasoning; // 'They asked about pricing.'
```

> **注意：** 当对返回结构化输出的智能体调用 `Agent::fake()` 且未显式提供伪造输出时，Laravel 会自动生成与智能体定义的输出 schema 匹配的伪造数据。

提示智能体后，你可以对收到的提示进行断言：

```php
use Laravel\Ai\Prompts\AgentPrompt;

SalesCoach::assertPrompted('Analyze this...');

SalesCoach::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertPromptedTimes(3);

SalesCoach::assertNotPrompted('Missing prompt');

SalesCoach::assertNeverPrompted();
```

断言审批的继续操作时，你可以检查提示的审批决定：

```php
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Prompts\AgentPrompt;

FileAssistant::fake();

(new FileAssistant)->prompt(Decisions::from([
    'call_abc' => true,
]));

FileAssistant::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->hasApprovalDecisions()
        && $prompt->approvalDecisions->get('call_abc')->isApproved();
});
```

对于队列中的智能体调用，请使用队列断言方法：

```php
use Laravel\Ai\QueuedAgentPrompt;

SalesCoach::assertQueued('Analyze this...');

SalesCoach::assertQueued(function (QueuedAgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertNotQueued('Missing prompt');

SalesCoach::assertNeverQueued();
```

要确保所有智能体调用都有对应的伪造响应，你可以使用 `preventStrayPrompts`。如果在没有定义伪造响应的情况下调用智能体，将抛出异常：

```php
SalesCoach::fake()->preventStrayPrompts();
```

<a name="testing-images"></a>
### 图像

可以通过在 `Image` 类上调用 `fake` 方法来伪造图像生成。一旦图像已被伪造，就可以对记录的图像生成提示执行各种断言：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Prompts\ImagePrompt;
use Laravel\Ai\Prompts\QueuedImagePrompt;

// Automatically generate a fixed response for every prompt...
Image::fake();

// Provide a list of prompt responses...
Image::fake([
    base64_encode($firstImage),
    base64_encode($secondImage),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Image::fake(function (ImagePrompt $prompt) {
    return base64_encode('...');
});
```

生成图像后，你可以对收到的提示进行断言：

```php
Image::assertGenerated(function (ImagePrompt $prompt) {
    return $prompt->contains('sunset') && $prompt->isLandscape();
});

Image::assertNotGenerated(
    fn (ImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingGenerated();
```

对于队列中的图像生成，请使用队列断言方法：

```php
Image::assertQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('sunset')
);

Image::assertNotQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingQueued();
```

要确保所有图像生成都有对应的伪造响应，你可以使用 `preventStrayImages`。如果在没有定义伪造响应的情况下生成图像，将抛出异常：

```php
Image::fake()->preventStrayImages();
```

<a name="testing-audio"></a>
### 音频

可以通过在 `Audio` 类上调用 `fake` 方法来伪造音频生成。一旦音频已被伪造，就可以对记录的音频生成提示执行各种断言：

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Prompts\AudioPrompt;
use Laravel\Ai\Prompts\QueuedAudioPrompt;

// Automatically generate a fixed response for every prompt...
Audio::fake();

// Provide a list of prompt responses...
Audio::fake([
    base64_encode($firstAudio),
    base64_encode($secondAudio),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Audio::fake(function (AudioPrompt $prompt) {
    return base64_encode('...');
});
```

生成音频后，你可以对收到的提示进行断言：

```php
Audio::assertGenerated(function (AudioPrompt $prompt) {
    return $prompt->contains('Hello') && $prompt->isFemale();
});

Audio::assertNotGenerated(
    fn (AudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingGenerated();
```

对于队列中的音频生成，请使用队列断言方法：

```php
Audio::assertQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Hello')
);

Audio::assertNotQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingQueued();
```

要确保所有音频生成都有对应的伪造响应，你可以使用 `preventStrayAudio`。如果在没有定义伪造响应的情况下生成音频，将抛出异常：

```php
Audio::fake()->preventStrayAudio();
```

<a name="testing-transcriptions"></a>
### 转录

可以通过在 `Transcription` 类上调用 `fake` 方法来伪造转录生成。一旦转录已被伪造，就可以对记录的转录生成提示执行各种断言：

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Prompts\TranscriptionPrompt;
use Laravel\Ai\Prompts\QueuedTranscriptionPrompt;

// Automatically generate a fixed response for every prompt...
Transcription::fake();

// Provide a list of prompt responses...
Transcription::fake([
    'First transcription text.',
    'Second transcription text.',
]);

// Dynamically handle prompt responses based on the incoming prompt...
Transcription::fake(function (TranscriptionPrompt $prompt) {
    return 'Transcribed text...';
});
```

生成转录后，你可以对收到的提示进行断言：

```php
Transcription::assertGenerated(function (TranscriptionPrompt $prompt) {
    return $prompt->language === 'en' && $prompt->isDiarized();
});

Transcription::assertNotGenerated(
    fn (TranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingGenerated();
```

对于队列中的转录生成，请使用队列断言方法：

```php
Transcription::assertQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->isDiarized()
);

Transcription::assertNotQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingQueued();
```

要确保所有转录生成都有对应的伪造响应，你可以使用 `preventStrayTranscriptions`。如果在没有定义伪造响应的情况下生成转录，将抛出异常：

```php
Transcription::fake()->preventStrayTranscriptions();
```

<a name="testing-embeddings"></a>
### 嵌入

可以通过在 `Embeddings` 类上调用 `fake` 方法来伪造嵌入生成。一旦嵌入已被伪造，就可以对记录的嵌入生成提示执行各种断言：

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Prompts\EmbeddingsPrompt;
use Laravel\Ai\Prompts\QueuedEmbeddingsPrompt;

// Automatically generate fake embeddings of the proper dimensions for every prompt...
Embeddings::fake();

// Provide a list of prompt responses...
Embeddings::fake([
    [$firstEmbeddingVector],
    [$secondEmbeddingVector],
]);

// Dynamically handle prompt responses based on the incoming prompt...
Embeddings::fake(function (EmbeddingsPrompt $prompt) {
    return array_map(
        fn () => Embeddings::fakeEmbedding($prompt->dimensions),
        $prompt->inputs
    );
});
```

生成嵌入后，你可以对收到的提示进行断言：

```php
Embeddings::assertGenerated(function (EmbeddingsPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->dimensions === 1536;
});

Embeddings::assertNotGenerated(
    fn (EmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingGenerated();
```

对于队列中的嵌入生成，请使用队列断言方法：

```php
Embeddings::assertQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Laravel')
);

Embeddings::assertNotQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingQueued();
```

要确保所有嵌入生成都有对应的伪造响应，你可以使用 `preventStrayEmbeddings`。如果在没有定义伪造响应的情况下生成嵌入，将抛出异常：

```php
Embeddings::fake()->preventStrayEmbeddings();
```

<a name="testing-reranking"></a>
### 重排序

可以通过在 `Reranking` 类上调用 `fake` 方法来伪造重排序操作：

```php
use Laravel\Ai\Reranking;
use Laravel\Ai\Prompts\RerankingPrompt;
use Laravel\Ai\Responses\Data\RankedDocument;

// Automatically generate a fake reranked responses...
Reranking::fake();

// Provide custom responses...
Reranking::fake([
    [
        new RankedDocument(index: 0, document: 'First', score: 0.95),
        new RankedDocument(index: 1, document: 'Second', score: 0.80),
    ],
]);
```

重排序后，你可以对执行的操作进行断言：

```php
Reranking::assertReranked(function (RerankingPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->limit === 5;
});

Reranking::assertNotReranked(
    fn (RerankingPrompt $prompt) => $prompt->contains('Django')
);

Reranking::assertNothingReranked();
```

<a name="testing-classification"></a>
### 分类

可以通过在 `Classification` 类上调用 `fake` 方法来伪造分类。如果未提供自定义响应，Laravel 将自动生成与每个问题的结构相匹配的答案：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Prompts\ClassificationPrompt;
use Laravel\Ai\Responses\Data\BooleanAnswer;
use Laravel\Ai\Responses\Data\ChoiceAnswer;

// Automatically generate fake answers...
Classification::fake();

// Provide answers for specific questions...
Classification::fake([
    [
        'urgent' => new BooleanAnswer(0.94),
        'department' => new ChoiceAnswer('technical', [
            'billing' => 0.08,
            'technical' => 0.87,
            'sales' => 0.05,
        ], confidence: 0.82),
    ],
]);

// Build answers from the prompt...
Classification::fake(fn (ClassificationPrompt $prompt) => [
    'urgent' => new BooleanAnswer($prompt->contains('ASAP') ? 1.0 : 0.0),
]);
```

伪造响应中省略的问题仍会收到生成的答案，因此你的测试只需提供需要断言的答案。

分类后，你可以对执行的操作进行断言：

```php
Classification::assertClassified(function (ClassificationPrompt $prompt) {
    return $prompt->contains('refund') && $prompt->asks('department');
});

Classification::assertNotClassified(
    fn (ClassificationPrompt $prompt) => $prompt->asks('sentiment')
);

Classification::assertNothingClassified();
```

<a name="testing-files"></a>
### 文件

可以通过在 `Files` 类上调用 `fake` 方法来伪造文件操作：

```php
use Laravel\Ai\Files;

Files::fake();
```

一旦文件操作已被伪造，就可以对发生的上传和删除进行断言：

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

// Store files...
Document::fromString('Hello, Laravel!', mimeType: 'text/plain')
    ->as('hello.txt')
    ->put();

// Make assertions...
Files::assertStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, Laravel!' &&
        $file->mimeType() === 'text/plain'
);

Files::assertNotStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, World!'
);

Files::assertNothingStored();
```

要对文件删除进行断言，你可以传递文件 ID：

```php
Files::assertDeleted('file-id');
Files::assertNotDeleted('file-id');
Files::assertNothingDeleted();
```

<a name="testing-vector-stores"></a>
### 向量存储

可以通过在 `Stores` 类上调用 `fake` 方法来伪造向量存储操作。伪造存储也会自动伪造[文件操作](#files)：

```php
use Laravel\Ai\Stores;

Stores::fake();
```

一旦存储操作已被伪造，就可以对创建或删除的存储进行断言：

```php
use Laravel\Ai\Stores;

// Create store...
$store = Stores::create('Knowledge Base');

// Make assertions...
Stores::assertCreated('Knowledge Base');

Stores::assertCreated(fn (string $name, ?string $description) =>
    $name === 'Knowledge Base'
);

Stores::assertNotCreated('Other Store');

Stores::assertNothingCreated();
```

要对存储删除进行断言，你可以提供存储 ID：

```php
Stores::assertDeleted('store_id');
Stores::assertNotDeleted('other_store_id');
Stores::assertNothingDeleted();
```

要断言文件已添加到存储或从存储中移除，请使用给定 `Store` 实例上的断言方法：

```php
Stores::fake();

$store = Stores::get('store_id');

// Add / remove files...
$store->add('added_id');
$store->remove('removed_id');

// Make assertions...
$store->assertAdded('added_id');
$store->assertRemoved('removed_id');

$store->assertNotAdded('other_file_id');
$store->assertNotRemoved('other_file_id');
```

如果文件存储于服务提供者的[文件存储](#files)并在同一请求中添加到了向量存储，你可能不知道文件的提供者 ID。在这种情况下，你可以向 `assertAdded` 方法传递闭包，对添加文件的内容进行断言：

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

$store->add(Document::fromString('Hello, World!', 'text/plain')->as('hello.txt'));

$store->assertAdded(fn (StorableFile $file) => $file->name() === 'hello.txt');
$store->assertAdded(fn (StorableFile $file) => $file->content() === 'Hello, World!');
```

伪造存储操作时，添加到存储的文件会由存储的 `documents` 方法返回，而已移除的文件则不会返回。你还可以使用 `withDocuments` 方法为伪造存储填充文档，该方法接受文件 ID 或 `StoreDocument` 实例：

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;
use Laravel\Ai\Stores;

Stores::fake()->withDocuments('store_id', [
    'file_id',
    new StoreDocument('document_id', status: StoreDocumentStatus::Pending),
]);

$documents = Stores::get('store_id')->documents();
```

<a name="events"></a>
## 事件

Laravel AI SDK 会分发各种[事件](/docs/{{version}}/events)，包括：

- `AddingFileToStore`
- `AddingFileToStoreFailed`
- `AgentFailed`
- `AgentFailedOver`
- `AgentPrompted`
- `AgentStreamed`
- `AudioFailed`
- `AudioGenerated`
- `ClassificationFailed`
- `Classified`
- `Classifying`
- `CreatingStore`
- `CreatingStoreFailed`
- `EmbeddingsFailed`
- `EmbeddingsGenerated`
- `FileAddedToStore`
- `FileDeleted`
- `FileRemovedFromStore`
- `FileStored`
- `GeneratingAudio`
- `GeneratingEmbeddings`
- `GeneratingImage`
- `GeneratingTranscription`
- `ImageFailed`
- `ImageGenerated`
- `InvokingTool`
- `PromptingAgent`
- `ProviderFailedOver`
- `RemovingFileFromStore`
- `RemovingFileFromStoreFailed`
- `Reranked`
- `Reranking`
- `RerankingFailed`
- `StartingStep`
- `StepCompleted`
- `StepFailed`
- `StoreCreated`
- `StoreDeleted`
- `StoringFile`
- `StoringFileFailed`
- `StreamingAgent`
- `ToolApprovalRequested`
- `ToolApprovalResolved`
- `ToolFailed`
- `ToolInvoked`
- `TranscriptionFailed`
- `TranscriptionGenerated`

你可以监听这些事件中的任何一个，以记录或存储 AI SDK 的使用信息。
