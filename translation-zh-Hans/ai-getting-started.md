# AI：入门

- [简介](#ai-introduction)
- [为现有应用程序添加 AI](#adding-ai-to-an-existing-application)
- [构建新的智能体](#building-a-new-agent)

<a name="ai-introduction"></a>
## 简介

Laravel 提供用于在应用程序中构建 AI 的第一方软件包，无论是为现有应用程序添加单个 AI 功能，还是从头构建独立的智能体。每个软件包负责其中一部分工作，你可以单独使用它们，也可以一起使用：

<div class="content-list" markdown="1">

- [Laravel AI SDK](/docs/{{version}}/ai-sdk) 为 OpenAI、Anthropic 和 Gemini 等 AI 提供者提供统一的 API。你可以用它构建智能体及其工具、生成图像、转录音频、创建嵌入等。
- [Laravel Converse](/docs/{{version}}/converse) 将你的智能体连接到 Slack、Telegram、GitHub、Microsoft Teams 以及你自己页面上的网页聊天。
- [Laravel MCP](/docs/{{version}}/mcp) 让 ChatGPT 和 Claude 等 AI 客户端与你的应用程序交互，也让你的智能体可以调用外部 MCP 服务器上的工具。
- [Laravel Boost](/docs/{{version}}/boost) 为 Claude Code 和 Cursor 等编程智能体提供 Laravel 指南、文档和工具，使它们编写准确的 Laravel 代码。

</div>

从哪里开始取决于你是在为现有应用程序添加 AI，还是在构建新的智能体。

<a name="adding-ai-to-an-existing-application"></a>
## 为现有应用程序添加 AI

如果你想为现有 Laravel 应用程序添加 AI，请从 [AI SDK](/docs/{{version}}/ai-sdk) 开始。无论是总结文档、分类支持工单，还是针对你自己的数据回答问题，它都提供了从 PHP 代码中调用模型所需的全部功能。

当你希望用户在 Slack、Telegram、GitHub、Microsoft Teams 或你自己页面上的聊天小部件中与你的智能体聊天时，请添加 [Laravel Converse](/docs/{{version}}/converse)。Converse 是可选的，因此你可以在需要聊天集成时随时安装它。

要让 ChatGPT 和 Claude 等 AI 客户端读取你应用程序的数据或代表你的用户执行操作，请添加 [Laravel MCP](/docs/{{version}}/mcp)。Laravel MCP 让你可以将应用程序的某些部分暴露为工具、资源和提示，供 MCP 客户端调用。它还可以反向工作：你的智能体可以[连接到外部 MCP 服务器](/docs/{{version}}/mcp#client)，例如 GitHub 或 Linear，并使用这些服务器提供的工具。

<a name="building-a-new-agent"></a>
## 构建新的智能体

如果你要构建新的智能体，请从 [Agent Kit](/docs/{{version}}/agent-kit) 开始。Agent Kit 是一个 Laravel 入门套件，已安装并连接好 AI SDK、Converse、Laravel MCP 和 Laravel Boost。对话记忆、webhook 路由和队列处理均已配置好，因此你可以用一条命令创建应用程序，并立即开始编写你的智能体。

Agent Kit 不包含 Web 前端或用户认证。如果你希望用户在自己应用程序的页面上与你的智能体聊天，请从 Laravel 的全栈[入门套件](/docs/{{version}}/starter-kits)开始，并添加 AI SDK 和 Converse。
