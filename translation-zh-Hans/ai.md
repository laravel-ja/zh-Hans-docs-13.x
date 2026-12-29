# AI 辅助开发

 - [简介](#introduction)
     - [为什么选择 Laravel 进行 AI 开发？](#why-laravel-for-ai-development)
 - [Laravel Boost](#laravel-boost)
     - [安装](#installation)
     - [可用的工具](#available-tools)
     - [AI 指南](#ai-guidelines)
     - [智能体技能](#agent-skills)
     - [文档搜索](#documentation-search)
     - [智能体集成](#agents-integration)

<a name="introduction"></a>
## 简介

Laravel 具有独特的优势，可以成为 AI 辅助开发与智能体开发的最佳框架。像 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)、[OpenCode](https://opencode.ai)、[Cursor](https://cursor.com) 和 [GitHub Copilot](https://github.com/features/copilot) 这样的 AI 编程智能体的兴起，已经改变了开发者编写代码的方式。这些工具能够以前所未有的速度生成完整功能、调试复杂问题并重构代码——但它们的有效性在很大程度上取决于它们对你的代码库的理解程度。

<a name="why-laravel-for-ai-development"></a>
### 为什么选择 Laravel 进行 AI 开发？

Laravel 有主见的约定和定义明确的结构，使其成为 AI 辅助开发的理想框架。当你要求 AI 智能体添加一个控制器时，它确切地知道该把控制器放在哪里。当你需要一个新的迁移时，命名约定和文件位置是可预测的。这种一致性消除了在更灵活的框架中经常让 AI 工具出错的猜测。

除了文件组织之外，Laravel 富有表现力的语法和全面的文档还为 AI 智能体提供了生成准确、地道代码所需的上下文。Eloquent 关系、表单请求和中间件等功能遵循智能体能够可靠理解和复制的模式。其结果是 AI 生成的代码看起来像是由经验丰富的 Laravel 开发者编写的，而不是由通用 PHP 片段拼凑而成的。

<a name="laravel-boost"></a>
## Laravel Boost

[Laravel Boost](https://github.com/laravel/boost) 在 AI 编程智能体与你的 Laravel 应用程序之间架起桥梁。Boost 是一个 MCP（Model Context Protocol）服务器，配备了 15 个以上的专用工具，为 AI 智能体提供对应用程序结构、数据库、路由等的深入洞察。安装 Boost 后，你的 AI 智能体就会从通用代码助手转变为理解你特定应用程序的 Laravel 专家。

Boost 提供三大核心能力：一套用于检查应用程序并与之交互的 MCP 工具、专为 Laravel 生态系统打造的全面 AI 指南，以及一个包含超过 17,000 条 Laravel 专属知识的强大文档 API。

<a name="installation"></a>
### 安装

Boost 可以安装在运行 PHP 8.1 或更高版本的 Laravel 10、11、12 和 13 应用程序中。要开始使用，请将 Boost 作为开发依赖安装：

```shell
composer require laravel/boost --dev
```

安装完成后，请运行交互式安装程序：

```shell
php artisan boost:install
```

安装程序会自动检测你的 IDE 和 AI 智能体，让你选择适合项目的集成。Boost 将生成必要的配置文件，例如用于兼容 MCP 的编辑器的 `.mcp.json`，以及用于 AI 上下文的指南文件。

> [!NOTE]
> 如果你希望每位开发者自行配置自己的环境，可以放心地将生成的配置文件（如 `.mcp.json`、`CLAUDE.md` 和 `boost.json`）添加到 `.gitignore` 中。

<a name="available-tools"></a>
### 可用的工具

Boost 通过 Model Context Protocol 向 AI 智能体公开一套全面的工具。这些工具让智能体能够深入了解你的 Laravel 应用程序并与之交互：

<div class="content-list" markdown="1">

- **应用程序内省** - 查询 PHP 和 Laravel 版本、列出已安装的包，并检查应用程序的配置和环境变量。
- **数据库工具** - 检查数据库 schema、执行只读查询，无需离开对话即可了解数据结构。
- **路由检查** - 列出所有已注册的路由及其中间件、控制器和参数。
- **Artisan 命令** - 发现可用的 Artisan 命令及其参数，使智能体能够为你的任务建议并执行正确的命令。
- **日志分析** - 读取并分析应用程序的日志文件，帮助调试问题。
- **浏览器日志** - 在使用 Laravel 前端工具开发时，访问浏览器控制台日志和错误。
- **Tinker 集成** - 通过 Laravel Tinker 在应用程序上下文中执行 PHP 代码，使智能体能够测试假设并验证行为。
- **文档搜索** - 搜索 Laravel 生态系统的文档，结果根据你已安装的包版本进行定制。

</div>

<a name="ai-guidelines"></a>
### AI 指南

Boost 包含一套专为 Laravel 生态系统打造的全面 AI 指南。这些指南教会 AI 智能体如何编写地道的 Laravel 代码、遵循框架约定并避免常见陷阱。指南是可组合且能感知版本的，这意味着智能体会收到与你所用包版本完全匹配的指令。

指南适用于 Laravel 本身以及 Laravel 生态系统中超过 16 个包，包括：

<div class="content-list" markdown="1">

- Livewire（2.x、3.x 和 4.x）
- Inertia.js（React、Svelte 和 Vue 变体）
- Tailwind CSS（3.x 和 4.x）
- Filament（3.x 和 4.x）
- PHPUnit
- Pest PHP
- Laravel Pint
- 以及更多

</div>

当你运行 `boost:install` 时，Boost 会自动检测你的应用程序使用了哪些包，并将相关指南汇集到项目的 AI 上下文文件中。

<a name="agent-skills"></a>
### 智能体技能

[智能体技能](https://agentskills.io/home) 是轻量级、有针对性的知识模块，智能体在处理特定领域时可按需激活。与预先加载的指南不同，技能允许仅在相关时才加载详细的模式和最佳实践，从而减少上下文膨胀并提高 AI 生成代码的相关性。

技能适用于 Livewire、Inertia、Tailwind CSS、Pest 等流行的 Laravel 包。当你运行 `boost:install` 并选择技能作为功能时，技能会根据在 `composer.json` 中检测到的包自动安装。

<a name="documentation-search"></a>
### 文档搜索

Boost 包含一个强大的文档 API，可让 AI 智能体访问超过 17,000 条 Laravel 生态系统文档。与通用网络搜索不同，这些文档经过索引、向量化，并根据你所用的确切包版本进行过滤。

当智能体需要了解某项功能的工作方式时，它可以搜索 Boost 的文档 API，并获得准确的、特定于版本的信息。这消除了 AI 智能体建议已弃用的方法或旧框架版本语法这一常见问题。

<a name="agents-integration"></a>
### 智能体集成

Boost 可与支持 Model Context Protocol 的流行 IDE 和 AI 工具集成。有关 Cursor、Claude Code、Codex、Gemini CLI、GitHub Copilot 和 Junie 的详细设置说明，请参阅 Boost 文档的[设置你的智能体](/docs/{{version}}/boost#set-up-your-agents)部分。
