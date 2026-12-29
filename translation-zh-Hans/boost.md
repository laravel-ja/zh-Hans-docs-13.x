# Laravel Boost

- [简介](#introduction)
- [安装](#installation)
    - [设置你的智能体](#set-up-your-agents)
    - [保持 Boost 资源最新](#keeping-boost-resources-updated)
- [MCP 服务器](#mcp-server)
    - [可用的 MCP 工具](#available-mcp-tools)
    - [手动注册 MCP 服务器](#manually-registering-the-mcp-server)
- [AI 指南](#ai-guidelines)
    - [可用的 AI 指南](#available-ai-guidelines)
    - [添加自定义 AI 指南](#adding-custom-ai-guidelines)
    - [覆盖 Boost 的 AI 指南](#overriding-boost-ai-guidelines)
    - [第三方包的 AI 指南](#third-party-package-ai-guidelines)
- [智能体技能](#agent-skills)
    - [可用的技能](#available-skills)
    - [自定义技能](#custom-skills)
    - [覆盖技能](#overriding-skills)
    - [第三方包技能](#third-party-package-skills)
- [指南与技能对比](#guidelines-vs-skills)
- [项目规则](#project-rules)
    - [记录规则](#recording-rules)
    - [推断你的应用程序约定](#inferring-your-applications-conventions)
    - [禁用项目规则](#disabling-project-rules)
- [文档 API](#documentation-api)
- [扩展 Boost](#extending-boost)
    - [添加对其他 IDE / AI 智能体的支持](#adding-support-for-other-ides-ai-agents)

<a name="introduction"></a>
## 简介

Laravel Boost 通过提供必要的指南和智能体技能来加速 AI 辅助开发，帮助 AI 智能体编写遵循 Laravel 最佳实践的高质量 Laravel 应用程序。

Boost 还提供了一个强大的 Laravel 生态系统文档 API，它将内置的 MCP 工具与包含超过 17,000 条 Laravel 专属信息的大型知识库相结合，并借助基于嵌入的语义搜索能力加以增强，以提供精确且具备上下文感知的结果。Boost 会指示 Claude Code 和 Cursor 等 AI 智能体使用此 API 来了解最新的 Laravel 功能和最佳实践。

<a name="installation"></a>
## 安装

Laravel Boost 可以通过 Composer 安装：

```shell
composer require laravel/boost --dev
```

接下来，安装 MCP 服务器和编码指南：

```shell
php artisan boost:install
```

`boost:install` 命令会为你在安装过程中选择的编程智能体生成相关的智能体指南和技能文件。如果 `CLAUDE.md` 或 `AGENTS.md` 之类的指南文件已经存在，Boost 只会替换其 `<laravel-boost-guidelines>` 块内部的内容，因此你在该块之外编写的任何内容都会被保留。

安装 Laravel Boost 后，你就可以开始使用 Cursor、Claude Code 或你选择的 AI 智能体进行编码了。

> [!NOTE]
> 你可以放心地将生成的 MCP 配置文件（`.mcp.json`）、指南文件（`CLAUDE.md`、`AGENTS.md`、`junie/` 等）以及 `boost.json` 配置文件添加到应用程序的 `.gitignore` 中，因为运行 `boost:install` 和 `boost:update` 时这些文件会自动重新生成。

<a name="set-up-your-agents"></a>
### 设置你的智能体

```text tab=Cursor
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "/open MCP Settings"
3. Turn the toggle on for `laravel-boost`
```

```text tab=Claude Code
Claude Code support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

claude mcp add -s local -t stdio laravel-boost php artisan boost:mcp
```

```text tab=Codex
Codex support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

codex mcp add laravel-boost -- php "artisan" "boost:mcp"
```

```text tab=GitHub Copilot (VS Code)
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "MCP: List Servers"
3. Arrow to `laravel-boost` and press `enter`
4. Choose "Start server"
```

```text tab=Junie
1. Press `shift` twice to open the command palette
2. Search "MCP Settings" and press `enter`
3. Check the box next to `laravel-boost`
4. Click "Apply" at the bottom right
```

<a name="keeping-boost-resources-updated"></a>
### 保持 Boost 资源最新

你可能希望定期更新本地的 Boost 资源（AI 指南和技能），以确保它们反映你已安装的 Laravel 生态系统包的最新版本。为此，你可以使用 `boost:update` Artisan 命令。

```shell
php artisan boost:update
```

你还可以通过将其添加到 Composer 的 "post-update-cmd" 脚本中来自动执行此过程：

```json
{
  "scripts": {
    "post-update-cmd": [
      "@php artisan boost:update --ansi"
    ]
  }
}
```

默认情况下，`boost:update` 命令还会扫描你的应用程序中任何新安装的包，并提示是否发布相应的指南和技能。当命令以非交互方式运行时（例如从 Composer 脚本运行），此提示会被跳过。如果你希望 Boost 只更新已在应用程序中发布的现有 Boost 资源，可以使用 `--no-discover` 选项：

```shell
php artisan boost:update --no-discover
```

<a name="mcp-server"></a>
## MCP 服务器

Laravel Boost 提供了一个 MCP（Model Context Protocol）服务器，它提供工具供 AI 智能体与你的 Laravel 应用程序交互。这些工具使智能体能够检查应用程序结构、查询数据库、执行代码等。

<a name="available-mcp-tools"></a>
### 可用的 MCP 工具

<div class="overflow-auto">

| 名称                 | 说明                                                                                                        |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| 浏览器日志           | 从浏览器读取日志和错误                                                                                      |
| 数据库连接           | 检查可用的数据库连接，包括默认连接                                                                          |
| 数据库查询           | 对数据库执行查询                                                                                            |
| 数据库 Schema        | 读取数据库 schema                                                                                           |
| 获取绝对 URL         | 将相对路径 URI 转换为绝对 URI，以便智能体生成有效的 URL                                                      |
| 最近错误           | 从应用程序的日志文件中读取最近一条错误                                                                      |
| 读取日志条目         | 读取最后 N 条日志条目，可选择特定的日志通道                                                                  |
| 记录规则             | 将持久的[项目规则](#project-rules)记录到 `.ai/rules` 中，以便后续智能体继承它                                |
| 搜索文档             | 查询 Laravel 托管的文档 API 服务，根据已安装的包检索文档                                                    |

</div>

<a name="manually-registering-the-mcp-server"></a>
### 手动注册 MCP 服务器

有时你可能需要手动将 Laravel Boost MCP 服务器注册到你选择的编辑器中。你应使用以下详细信息注册 MCP 服务器：

<table>
<tr><td><strong>Command</strong></td><td><code>php</code></td></tr>
<tr><td><strong>Args</strong></td><td><code>artisan boost:mcp</code></td></tr>
</table>

JSON 示例：

```json
{
    "mcpServers": {
        "laravel-boost": {
            "command": "php",
            "args": ["artisan", "boost:mcp"]
        }
    }
}
```

<a name="ai-guidelines"></a>
## AI 指南

AI 指南是可组合的指令文件，它们在启动时预先加载，为 AI 智能体提供关于 Laravel 生态系统包的必要上下文。这些指南包含核心约定、最佳实践以及特定于框架的模式，帮助智能体生成一致、高质量的代码。

<a name="available-ai-guidelines"></a>
### 可用的 AI 指南

Laravel Boost 为以下包和框架提供了 AI 指南。`core` 指南为 AI 提供针对给定包的通用、概括性建议，适用于所有版本。

<div class="overflow-auto">

| 包                | 支持的版本             |
| ----------------- | ---------------------- |
| Core & Boost      | core                   |
| Laravel Framework | core, 10.x, 11.x, 12.x, 13.x |
| Livewire          | core, 2.x, 3.x, 4.x    |
| Flux UI           | core, free, pro        |
| Folio             | core                   |
| Herd              | core                   |
| Inertia Laravel   | core, 1.x, 2.x, 3.x    |
| Inertia React     | core, 1.x, 2.x, 3.x    |
| Inertia Vue       | core, 1.x, 2.x, 3.x    |
| Inertia Svelte    | core, 1.x, 2.x, 3.x    |
| MCP               | core                   |
| Pennant           | core                   |
| Pest              | core, 3.x, 4.x         |
| PHPUnit           | core                   |
| Pint              | core                   |
| Sail              | core                   |
| Tailwind CSS      | core, 3.x, 4.x         |
| Livewire Volt     | core                   |
| Wayfinder         | core                   |
| Enforce Tests     | conditional            |

</div>

> **注意：** 要保持 AI 指南为最新，请参阅[保持 Boost 资源最新](#keeping-boost-resources-updated)部分。

<a name="adding-custom-ai-guidelines"></a>
### 添加自定义 AI 指南

要使用你自己的自定义 AI 指南来增强 Laravel Boost，请将 `.blade.php` 或 `.md` 文件添加到应用程序的 `.ai/guidelines/*` 目录。当你运行 `boost:install` 时，这些文件将自动包含在 Laravel Boost 的指南中。

<a name="overriding-boost-ai-guidelines"></a>
### 覆盖 Boost 的 AI 指南

你可以通过创建具有匹配文件路径的自定义指南来覆盖 Boost 内置的 AI 指南。当你创建的自定义指南与现有 Boost 指南路径匹配时，Boost 将使用你的自定义版本而不是内置版本。

例如，要覆盖 Boost 的 "Inertia React v2 Form Guidance" 指南，请在 `.ai/guidelines/inertia-react/2/forms.blade.php` 创建文件。当你运行 `boost:install` 时，Boost 将包含你的自定义指南而不是默认指南。

<a name="third-party-package-ai-guidelines"></a>
### 第三方包 AI 指南

如果你维护第三方包并希望 Boost 为其包含 AI 指南，可以通过向包中添加 `resources/boost/guidelines/core.blade.php` 文件来实现。当你的包的用户运行 `php artisan boost:install` 时，Boost 将自动加载你的指南。

AI 指南应简要概述你的包的功能，概述任何必需的文件结构或约定，并说明如何创建或使用其主要功能（附带示例命令或代码片段）。请保持指南简明、可操作，并专注于最佳实践，以便 AI 能为你的用户生成正确的代码。以下是一个示例：

```markdown
## Package Name

This package provides [brief description of functionality].

### Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

@verbatim
<code-snippet name="How to use Feature 2" lang="php">
$result = PackageName::featureTwo($param1, $param2);
</code-snippet>
@endverbatim
```

<a name="agent-skills"></a>
## 智能体技能

[Agent Skills](https://agentskills.io/home) 是轻量级、有针对性的知识模块，智能体在处理特定领域时可以按需激活。与预先加载的指南不同，技能允许仅在相关时才加载详细的模式和最佳实践，从而减少上下文膨胀并提高 AI 生成代码的相关性。

当你运行 `boost:install` 并选择技能作为功能时，技能会根据 `composer.json` 中检测到的包自动安装。例如，如果你的项目包含 `livewire/livewire`，将自动安装 `livewire-development` 技能。Boost 附带的技能（例如 `infer-conventions`）无论你拥有哪些包都会被安装。

<a name="available-skills"></a>
### 可用的技能

<div class="overflow-auto">

| 技能                       | 包             |
| -------------------------- | -------------- |
| fluxui-development         | Flux UI        |
| folio-routing              | Folio          |
| infer-conventions          | Boost          |
| inertia-react-development  | Inertia React  |
| inertia-svelte-development | Inertia Svelte |
| inertia-vue-development    | Inertia Vue    |
| livewire-development       | Livewire       |
| mcp-development            | MCP            |
| pennant-development        | Pennant        |
| pest-testing               | Pest           |
| tailwindcss-development    | Tailwind CSS   |
| volt-development           | Volt           |
| wayfinder-development      | Wayfinder      |

</div>

> **注意：** 要保持技能为最新，请参阅[保持 Boost 资源最新](#keeping-boost-resources-updated)部分。

<a name="custom-skills"></a>
### 自定义技能

要创建你自己的自定义技能，请将 `SKILL.md` 文件添加到应用程序的 `.ai/skills/{skill-name}/` 目录。当你运行 `boost:update` 时，你的自定义技能将与 Boost 内置技能一起安装。

例如，要为应用程序的领域逻辑创建自定义技能：

```
.ai/skills/creating-invoices/SKILL.md
```

<a name="overriding-skills"></a>
### 覆盖技能

你可以通过创建名称匹配的自定义技能来覆盖 Boost 内置的技能。当你创建的自定义技能与现有 Boost 技能名称匹配时，Boost 将使用你的自定义版本而不是内置版本。

例如，要覆盖 Boost 的 `livewire-development` 技能，请在 `.ai/skills/livewire-development/SKILL.md` 创建文件。当你运行 `boost:update` 时，Boost 将包含你的自定义技能而不是默认技能。

<a name="third-party-package-skills"></a>
### 第三方包技能

如果你维护第三方包并希望 Boost 为其包含技能，可以通过向包中添加 `resources/boost/skills/{skill-name}/SKILL.md` 文件来实现。当你的包的用户运行 `php artisan boost:install` 时，Boost 将根据用户偏好自动安装你的技能。

Boost 技能支持 [Agent Skills 格式](https://agentskills.io/what-are-skills)，并且应组织为一个包含 `SKILL.md` 文件的文件夹，其中带有 YAML frontmatter 和 Markdown 指令。`SKILL.md` 文件必须包含必需的 frontmatter（`name` 和 `description`），并可选择性地包含脚本、模板和参考资料。

技能应概述任何必需的文件结构或约定，并说明如何创建或使用其主要功能（附带示例命令或代码片段）。请保持它们简明、可操作并专注于最佳实践，以便 AI 能为你的用户生成正确的代码：

```markdown
---
name: package-name-development
description: Build and work with PackageName features, including components and workflows.
---

# Package Name Development

## When to use this skill
Use this skill when working with PackageName features...

## Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

$result = PackageName::featureTwo($param1, $param2);
```

<a name="guidelines-vs-skills"></a>
## 指南与技能对比

Laravel Boost 提供了两种不同的方式向 AI 智能体提供有关你的应用程序的上下文：**指南**和**技能**。

**指南**在 AI 智能体启动时预先加载，提供关于 Laravel 约定和最佳实践的必要上下文，这些约定和最佳实践广泛适用于你的代码库。

**技能**在处理特定任务时按需激活，包含针对特定领域的详细模式（例如 Livewire 组件或 Pest 测试）。仅在相关时加载技能可以减少上下文膨胀并提高代码质量。

<div class="overflow-auto">

| 方面        | 指南                              | 技能                             |
| ----------- | --------------------------------- | -------------------------------- |
| **加载时机** | 预先加载，始终存在              | 按需，在相关时加载               |
| **范围**    | 广泛、基础性                      | 聚焦、特定于任务                 |
| **目的**    | 核心约定与最佳实践                | 详细的实现模式                   |

</div>

指南和技能都描述 Laravel 生态系统。要记录你自己应用程序的约定，你应使用[项目规则](#project-rules)。

<a name="project-rules"></a>
## 项目规则

指南和技能教智能体如何编写 Laravel，而项目规则教它们如何编写你的应用程序。规则指的是原本在每个新会话中你都需要重新解释的任何内容：

<div class="content-list" markdown="1">

- 你、你的智能体或你的队友在过程中做出的决策。
- 难以让智能体遵循的风格指南和偏好。
- 无法从周围代码推断出的陷阱和约束。

</div>

规则以 Markdown 文件形式存储在应用程序的 `.ai/rules` 目录中，并应提交到源代码管理。与智能体自己的记忆（它是个人的且限定于会话）不同，你的规则与你的团队以及每个处理你应用程序的智能体共享。

每个规则文件在其 frontmatter 中声明它适用的文件 glob：

```markdown
---
paths:
  - app/Http/Controllers/**
---

# Http Controllers

## Extend BaseController for tenant scoping

All controllers must extend `App\Http\Controllers\BaseController`, which applies the
current tenant's query scope. Extending Laravel's base controller directly will leak
data across tenants.
```

此外，Boost 维护一个 `.ai/rules/index.md` 文件，它将 glob 映射到其规则文件。智能体会按照指示在规划或编辑任何文件之前查阅此索引，因此规则仅在相关时才会被加载：

```markdown
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Http/Controllers/** | .ai/rules/controllers.md |
| app/Models/** | .ai/rules/models.md |
```

> [!NOTE]
> 与 `.mcp.json` 和生成的指南文件不同，`.ai/rules` 目录应提交到源代码管理，以便你的规则与你的团队共享。

<a name="recording-rules"></a>
### 记录规则

要记录规则，你只需请你的智能体记住它：

```text
Remember that all money values are stored as integer cents, never as floats.
```

智能体会使用 `glob`、简短的 `title` 和 `note` 调用 Boost 的 `record-rule` MCP 工具。然后 Boost 会将该规则归档到匹配的区域下，如果需要则创建规则文件，并更新索引。

你应始终使用 `record-rule` 工具记录规则，而不是手动创建规则文件。Boost 在记录规则时会重新生成 `.ai/rules/index.md`，智能体依赖该索引来发现哪些规则适用于它们正在处理的文件。手动添加的规则文件在索引下次重新生成之前不会被发现。

<a name="inferring-your-applications-conventions"></a>
### 推断你的应用程序约定

今后逐一记录规则是可行的；然而，现有的应用程序已经积累了多年的约定。`infer-conventions` 技能将根据你已经编写的代码来引导生成你的规则。要开始使用，请让你的智能体使用该技能：

```text
Use the infer-conventions skill
```

该技能会按照 Laravel 约定维度的清单扫描你的应用程序，包括验证、控制器、授权、模型、架构、测试、前端、数据库和控制台，随后还会进行一次开放式遍历，寻找诸如基类、共享 trait 和模块布局等模式。

该技能记录的是你的代码实际做了什么，而不是它应该做什么。它只记录有充分支持的非默认约定，跳过框架默认值以及 Pint 或 Rector 已经强制执行的任何内容，并且对于真正混合的模式会报告出来而不是记录下来。在编写任何规则之前，该技能会呈现它发现的每个约定及其支持证据，供你批准。如果你希望该技能在未经确认的情况下记录所有发现的约定，可以告诉它 "yolo"。

<a name="disabling-project-rules"></a>
### 禁用项目规则

项目规则默认启用。要完全禁用它们，请定义以下环境变量。这会移除 `record-rule` MCP 工具，并阻止 Boost 管理 `.ai/rules` 目录：

```ini
BOOST_RULES_ENABLED=false
```

<a name="documentation-api"></a>
## 文档 API

Laravel Boost 包含一个文档 API，让 AI 智能体能够访问包含超过 17,000 条 Laravel 专属信息的大型知识库。该 API 使用带嵌入的语义搜索来提供精确、具备上下文感知的结果。

`Search Docs` MCP 工具允许智能体查询 Laravel 托管的文档 API 服务，根据你已安装的包检索文档。Boost 的 AI 指南和技能会自动指示你的编程智能体使用此 API。

<div class="overflow-auto">

| 包                | 支持的版本         |
| ----------------- | ------------------ |
| Laravel Framework | 10.x, 11.x, 12.x, 13.x |
| Filament          | 2.x, 3.x, 4.x, 5.x |
| Flux UI           | 2.x Free, 2.x Pro  |
| Inertia           | 1.x, 2.x           |
| Livewire          | 1.x, 2.x, 3.x, 4.x |
| Nova              | 4.x, 5.x           |
| Pest              | 3.x, 4.x           |
| Tailwind CSS      | 3.x, 4.x           |

</div>

<a name="extending-boost"></a>
## 扩展 Boost

Boost 开箱即与许多流行的 IDE 和 AI 智能体配合使用。如果你的编码工具尚未得到支持，你可以创建自己的智能体并将其与 Boost 集成。

<a name="adding-support-for-other-ides-ai-agents"></a>
### 添加对其他 IDE / AI 智能体的支持

要添加对新 IDE 或 AI 智能体的支持，请创建一个继承 `Laravel\Boost\Install\Agents\Agent` 的类，并根据你的需要实现以下一个或多个契约：

- `Laravel\Boost\Contracts\SupportsGuidelines` - 添加对 AI 指南的支持。
- `Laravel\Boost\Contracts\SupportsMcp` - 添加对 MCP 的支持。
- `Laravel\Boost\Contracts\SupportsSkills` - 添加对智能体技能的支持。

<a name="writing-the-agent"></a>
#### 编写智能体

```php
<?php

declare(strict_types=1);

namespace App;

use Laravel\Boost\Contracts\SupportsGuidelines;
use Laravel\Boost\Contracts\SupportsMcp;
use Laravel\Boost\Contracts\SupportsSkills;
use Laravel\Boost\Install\Agents\Agent;

class CustomAgent extends Agent implements SupportsGuidelines, SupportsMcp, SupportsSkills
{
    // Your implementation...
}
```

有关示例实现，请参阅 [ClaudeCode.php](https://github.com/laravel/boost/blob/main/src/Install/Agents/ClaudeCode.php)。

<a name="registering-the-agent"></a>
#### 注册智能体

在你应用程序的 `App\Providers\AppServiceProvider` 的 `boot` 方法中注册你的自定义智能体：

```php
use Laravel\Boost\Boost;

public function boot(): void
{
    Boost::registerAgent('customagent', CustomAgent::class);
}
```

注册后，你的智能体将在运行 `php artisan boost:install` 时可供选择。
