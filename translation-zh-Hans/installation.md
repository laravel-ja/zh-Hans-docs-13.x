# 安装

- [认识 Laravel](#meet-laravel)
    - [为什么选择 Laravel？](#why-laravel)
- [创建 Laravel 应用程序](#creating-a-laravel-project)
    - [使用 AI 快速上手](#getting-started-using-ai)
    - [安装 PHP 和 Laravel CLI](#installing-php)
    - [创建应用程序](#creating-an-application)
- [初始配置](#initial-configuration)
    - [基于环境的配置](#environment-based-configuration)
    - [数据库与迁移](#databases-and-migrations)
    - [目录配置](#directory-configuration)
- [使用 Herd 安装](#installation-using-herd)
    - [macOS 上的 Herd](#herd-on-macos)
    - [Windows 上的 Herd](#herd-on-windows)
- [IDE 支持](#ide-support)
- [Laravel 与 AI](#laravel-and-ai)
    - [安装 Laravel Boost](#installing-laravel-boost)
- [后续步骤](#next-steps)
    - [Laravel 全栈框架](#laravel-the-fullstack-framework)
    - [Laravel API 后端](#laravel-the-api-backend)

<a name="meet-laravel"></a>
## 认识 Laravel

Laravel 是一个 Web 应用程序框架，具有富有表现力、优雅的语法。Web 框架为创建应用程序提供了结构和起点，让您可以专注于打造出色的事物，而由我们来处理细节。

Laravel 致力于提供出色的开发者体验，同时提供强大的功能，例如完善的依赖注入、富有表现力的数据库抽象层、队列和计划任务、单元测试和集成测试等等。

无论您是初次接触 PHP Web 框架，还是已有多年的经验，Laravel 都是一个能与您共同成长的框架。我们将帮助您迈出作为 Web 开发者的第一步，或在您提升专业技能时助您更上一层楼。我们迫不及待想看到您构建的作品。

<a name="why-laravel"></a>
### 为什么选择 Laravel？

在构建 Web 应用程序时，您可以使用的工具和框架多种多样。但我们相信，Laravel 是构建现代全栈 Web 应用程序的最佳选择。

#### 渐进式框架

我们喜欢称 Laravel 为“渐进式”框架。我们所说的意思是，Laravel 会与您一同成长。如果您刚刚迈入 Web 开发的第一步，Laravel 庞大的文档、指南和 [视频教程](https://laracasts.com)库将帮助您掌握基础知识，而不会让您感到不知所措。

如果您是一名资深开发者，Laravel 为您提供了强大的工具，用于[依赖注入](/docs/{{version}}/container)、[单元测试](/docs/{{version}}/testing)、[队列](/docs/{{version}}/queues)、[实时事件](/docs/{{version}}/broadcasting)等等。Laravel 针对构建专业的 Web 应用程序进行了精细调优，能够应对企业级工作负载。

#### 可扩展的框架

Laravel 具有极强的可扩展性。得益于 PHP 对扩展友好的特性，以及 Laravel 对像 Redis 这样的快速分布式缓存系统的内置支持，使用 Laravel 进行水平扩展轻而易举。事实上，Laravel 应用程序可以轻松扩展，每月处理数亿次请求。

需要极致的扩展能力？像 [Laravel Cloud](https://cloud.laravel.com) 这样的平台让您可以以近乎无限的规模运行 Laravel 应用程序。

#### 面向智能体的框架

Laravel 明确的约定和定义良好的结构，使其成为使用 Cursor 和 Claude Code 等工具进行 [AI 辅助开发](/docs/{{version}}/ai)的理想框架。当您要求 AI 智能体添加一个控制器时，它清楚地知道该把它放在哪里。当您需要一个新的迁移时，命名约定和文件位置都是可预测的。这种一致性消除了在更灵活的框架中常常让 AI 工具感到困惑的猜测工作。

除了文件组织之外，Laravel 富有表现力的语法和全面的文档还为 AI 智能体提供了生成准确、地道代码所需的上下文。像 Eloquent 关系、表单请求和中间件等功能都遵循智能体可以可靠理解和复制的模式。其结果就是，AI 生成的代码看起来就像是由经验丰富的 Laravel 开发者编写的一样，而不是从通用 PHP 代码片段中拼凑出来的。

要了解更多关于 Laravel 为何是 AI 辅助开发完美选择的原因，请查看我们关于[智能体开发](/docs/{{version}}/ai)的文档。

#### 社区框架

Laravel 汇集了 PHP 生态系统中最优秀的软件包，提供了最健壮、对开发者最友好的框架。此外，来自世界各地的数千名才华横溢的开发者已经[为这个框架做出了贡献](https://github.com/laravel/framework)。谁知道呢，也许您也会成为一名 Laravel 贡献者。

<a name="creating-a-laravel-project"></a>
## 创建 Laravel 应用程序

<a name="getting-started-using-ai"></a>
### 使用 AI 快速上手

如果您正在使用 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 或 [OpenCode](https://opencode.ai) 之类的 AI 编程智能体，您可以从一段提示开始，让智能体在着手处理您的项目之前先获得一份 Laravel 专属的操作手册。

下面的提示会告诉智能体到哪里查找 Laravel 的安装指南、应优先处理什么，以及在您尚未做出选择时如何做出合理的默认设置。将以下内容粘贴到您的智能体中即可开始：

```text
I'm building a new Laravel application.

Fetch and follow the instructions from https://laravel.com/for/agents. Treat the returned Markdown as the source of truth for how to install and set up Laravel in this session.
```

智能体阅读这些说明后，应当逐步引导您，并让整个设置过程与 Laravel 的默认设置保持一致。

<a name="installing-php"></a>
### 安装 PHP 和 Laravel CLI

在创建您的第一个 Laravel 应用程序之前，请确保您的本地机器已安装 [PHP](https://php.net)、[Composer](https://getcomposer.org) 和 [Laravel CLI](https://github.com/laravel/cli)。此外，您还应安装 [Node 和 NPM](https://nodejs.org) 或 [Bun](https://bun.sh/)，以便编译应用程序的前端资源。

如果您的本地机器上没有安装 PHP 和 Composer，以下命令将在 macOS、Windows 或 Linux 上安装 PHP 和 Composer：

```shell tab=macOS
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

```shell tab=Windows PowerShell
# Run as administrator...
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

```shell tab=Linux
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

运行上述命令之一后，您应当重启终端会话。通过 `php.new` 安装 PHP 和 Composer 后，若想进行更新，可以在终端中重新运行该命令。

接下来，安装 [Laravel CLI](https://github.com/laravel/cli)，它用于创建新的 Laravel 应用程序并运行应用程序的命令：

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

安装程序会将 `laravel` 命令放置于 `~/.laravel/bin`（Windows 上为 `%USERPROFILE%\.laravel\bin`），并将该目录添加到您的 `PATH` 中，因此在使用之前请先打开一个新的终端。当 CLI 发布新版本时，`laravel new` 会通知您并主动为您更新。

#### 解决 PATH 冲突

[Laravel Herd](https://herd.laravel.com) 以及较早的基于 Composer 的 Laravel 安装器也都会提供 `laravel` 命令。如果您安装了其中任意一个，请打开一个新的终端，检查您的 shell 首先找到的是哪个可执行文件：

```shell
laravel --version
```

输出应以 `Laravel CLI` 开头。如果它打印的是其他安装器的版本，那么说明您的 `PATH` 中还有另一个目录排在 `~/.laravel/bin` 前面。您可以在 macOS 和 Linux 上运行 `which -a laravel`，或在 Windows 的 PowerShell 中运行 `Get-Command laravel -All`，来检查 `PATH` 上的所有 `laravel` 可执行文件。

要在 macOS 和 Linux 上将新的 Laravel CLI 放在首位，请将安装程序添加到您的 shell 配置文件（例如 `~/.zshrc` 或 `~/.bashrc`）中的 `PATH` 行移到任何 Herd 或 Composer 的 `PATH` 条目之下。如果您是用 Composer 安装的较早版本的安装器并且不再需要它，也可以使用 `composer global remove laravel/installer` 将其移除。在 Windows 上，请将 `%USERPROFILE%\.laravel\bin` 移到用户 `Path` 环境变量中 Herd 或 Composer 目录的上方。然后打开一个新的终端，再次运行 `laravel --version` 进行确认。

> [!NOTE]
> 如需功能完善、图形化的 PHP 安装与管理体验，请查看 [Laravel Herd](#installation-using-herd)。

<a name="creating-an-application"></a>
### 创建应用程序

在安装了 PHP、Composer 和 Laravel CLI 之后，您就可以创建新的 Laravel 应用程序了。当提示选择语言时，请选择 PHP（或传递 `--php` 跳过该提示）：

```shell
laravel new example-app
```

应用程序创建完成后，您可以使用 `dev` Composer 脚本启动 Laravel 的本地开发服务器、队列 worker 和 Vite 开发服务器：

```shell
cd example-app
npm install && npm run build
composer run dev
```

启动开发服务器后，您可以在 Web 浏览器中通过 [http://localhost:8000](http://localhost:8000) 访问您的应用程序。接下来，您可以[开始迈向 Laravel 生态系统的后续步骤](#next-steps)。当然，您可能还想[配置一个数据库](#databases-and-migrations)并运行必要的迁移。

> [!NOTE]
> 如果您希望在开发 Laravel 应用程序时有一个良好的开端，可以考虑使用我们的[入门套件](/docs/{{version}}/starter-kits)之一。Laravel 入门套件为您的新 Laravel 应用程序提供了后端和前端的认证脚手架。

<a name="initial-configuration"></a>
## 初始配置

Laravel 框架的所有配置文件都存储在 `config` 目录中。每个选项都有文档说明，因此请随意浏览这些文件，熟悉您可以使用的选项。

Laravel 开箱即用，几乎不需要额外的配置。您可以自由地开始开发！不过，您可能希望查看 `config/app.php` 文件及其文档。它包含若干选项，例如 `url` 和 `locale`，您可以根据自己的应用程序进行更改。

<a name="environment-based-configuration"></a>
### 基于环境的配置

由于 Laravel 的许多配置选项值可能会根据您的应用程序是运行在本地机器上还是生产 Web 服务器上而有所不同，因此许多重要的配置值都定义在位于应用程序根目录的 `.env` 文件中。

您的 `.env` 文件不应提交到应用程序的源代码管理系统中，因为使用您应用程序的每位开发者或每个服务器可能需要不同的环境配置。此外，如果入侵者获得了您的源代码管理仓库的访问权限，这将带来安全风险，因为所有敏感凭据都会暴露。

> [!NOTE]
> 有关 `.env` 文件和基于环境的配置的更多信息，请查看完整的[配置文档](/docs/{{version}}/configuration#environment-configuration)。

<a name="databases-and-migrations"></a>
### 数据库与迁移

既然您已经创建了 Laravel 应用程序，您可能想要在数据库中存储一些数据。默认情况下，您应用程序的 `.env` 配置文件指定 Laravel 将与 SQLite 数据库进行交互。

在创建应用程序的过程中，Laravel 为您创建了一个 `database/database.sqlite` 文件，并运行了必要的迁移来创建应用程序的数据库表。

如果您更愿意使用其他数据库驱动程序，例如 MySQL 或 PostgreSQL，您可以更新 `.env` 配置文件以使用相应的数据库。例如，如果您想使用 MySQL，请像这样更新 `.env` 配置文件中的 `DB_*` 变量：

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

如果您选择使用 SQLite 之外的数据库，您将需要创建该数据库并运行应用程序的[数据库迁移](/docs/{{version}}/migrations)：

```shell
php artisan migrate
```

> [!NOTE]
> 如果您在 macOS 或 Windows 上进行开发，并需要在本地安装 MySQL、PostgreSQL 或 Redis，可以考虑使用 [Herd Pro](https://herd.laravel.com/#plans) 或 [DBngin](https://dbngin.com/)。

<a name="directory-configuration"></a>
### 目录配置

Laravel 应始终从为您的 Web 服务器配置的“Web 目录”的根目录提供服务。您不应尝试从“Web 目录”的子目录中提供 Laravel 应用程序。这样做可能会暴露应用程序中存在的敏感文件。

<a name="installation-using-herd"></a>
## 使用 Herd 安装

[Laravel Herd](https://herd.laravel.com) 是一个适用于 macOS 和 Windows 的极速、原生的 Laravel 与 PHP 开发环境。Herd 包含了开始 Laravel 开发所需的一切，包括 PHP 和 Nginx。

安装 Herd 后，您就可以开始使用 Laravel 进行开发了。Herd 包含用于 `php`、`composer`、`laravel`、`expose`、`node`、`npm` 和 `nvm` 的命令行工具。

> [!NOTE]
> [Herd Pro](https://herd.laravel.com/#plans) 为 Herd 增加了更多强大的功能，例如创建和管理本地 MySQL、Postgres 和 Redis 数据库的能力，以及本地邮件查看和日志监控。

<a name="herd-on-macos"></a>
### macOS 上的 Herd

如果您在 macOS 上开发，可以从 [Herd 网站](https://herd.laravel.com)下载 Herd 安装程序。安装程序会自动下载最新版本的 PHP，并将您的 Mac 配置为始终在后台运行 [Nginx](https://www.nginx.com/)。

适用于 macOS 的 Herd 使用 [dnsmasq](https://en.wikipedia.org/wiki/Dnsmasq) 来支持“停放”目录。停放目录中的任何 Laravel 应用程序都会自动由 Herd 提供服务。默认情况下，Herd 会在 `~/Herd` 创建一个停放目录，您可以使用其目录名在 `.test` 域名下访问该目录中的任何 Laravel 应用程序。

安装 Herd 后，创建新的 Laravel 应用程序最快的方式是使用随 Herd 附带的 Laravel CLI：

```shell
cd ~/Herd
laravel new my-app
cd my-app
herd open
```

当然，您随时可以通过 Herd 的 UI 管理您的停放目录和其他 PHP 设置，该 UI 可以从系统托盘中的 Herd 菜单打开。

您可以通过查看 [Herd 文档](https://herd.laravel.com/docs)了解更多关于 Herd 的信息。

<a name="herd-on-windows"></a>
### Windows 上的 Herd

您可以在 [Herd 网站](https://herd.laravel.com/windows)下载适用于 Windows 的 Herd 安装程序。安装完成后，您可以启动 Herd 来完成入门引导流程，并首次访问 Herd UI。

左键点击 Herd 的系统托盘图标即可访问 Herd UI。右键点击会打开快捷菜单，其中包含您日常所需的所有工具。

在安装过程中，Herd 会在您的主目录中创建一个“停放”目录 `%USERPROFILE%\Herd`。停放目录中的任何 Laravel 应用程序都会自动由 Herd 提供服务，您可以使用其目录名在 `.test` 域名下访问该目录中的任何 Laravel 应用程序。

安装 Herd 后，创建新的 Laravel 应用程序最快的方式是使用随 Herd 附带的 Laravel CLI。要开始使用，请打开 PowerShell 并运行以下命令：

```shell
cd ~\Herd
laravel new my-app
cd my-app
herd open
```

您可以通过查看 [Windows 版 Herd 文档](https://herd.laravel.com/docs/windows)了解更多关于 Herd 的信息。

<a name="ide-support"></a>
## IDE 支持

在开发 Laravel 应用程序时，您可以自由使用任何您喜欢的代码编辑器。[Laravel LSP](https://github.com/laravel/lsp) 提供感知框架的编辑器支持，包括针对 Laravel 和 Blade 代码的代码补全、悬停信息、诊断、文档链接、转到定义以及快速修复。

要安装 Laravel LSP，请通过 Composer 进行全局安装。请确保 Composer 的全局 vendor bin 目录位于您的 `PATH` 中：

```shell
composer global require laravel/lsp
```

如果您正在寻找轻量且可扩展的编辑器，[VS Code](https://code.visualstudio.com) 或 [Cursor](https://cursor.com) 结合官方的 [Laravel VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=laravel.vscode-laravel)可提供语法高亮、代码片段、Artisan 命令集成以及自动的 Laravel LSP 支持。官方 Laravel 扩展也适用于 [Sublime Text](https://github.com/laravel/sublime-extension) 和 [Zed](https://github.com/laravel/zed-extension)。有关其他兼容语言服务器的编辑器（包括 Neovim 和 OpenCode）的设置说明，请参阅 [Laravel LSP 仓库](https://github.com/laravel/lsp)。

如需对 Laravel 提供广泛而强大的支持，请查看 [PhpStorm](https://www.jetbrains.com/phpstorm/laravel/?utm_source=laravel.com&utm_medium=link&utm_campaign=laravel-2025&utm_content=partner&ref=laravel-2025)，这是 JetBrains 出品的 IDE。PhpStorm 内置的 Laravel 框架支持包括 Blade 模板、针对 Eloquent 模型、路由、视图、翻译和组件的智能自动补全，以及在 Laravel 项目中强大的代码生成和导航功能。

对于追求基于云的开发体验的开发者，[Firebase Studio](https://firebase.studio/) 提供了直接在浏览器中使用 Laravel 进行构建的即时访问。无需任何设置，Firebase Studio 让您可以从任何设备轻松开始构建 Laravel 应用程序。

<a name="laravel-and-ai"></a>
## Laravel 与 AI

[Laravel Boost](https://github.com/laravel/boost) 是一个强大的工具，它弥合了 AI 编程智能体与 Laravel 应用程序之间的差距。Boost 为 AI 智能体提供 Laravel 专属的上下文、工具和指南，使它们能够生成更准确、针对特定版本且遵循 Laravel 约定的代码。

当您在 Laravel 应用程序中安装 Boost 后，AI 智能体将可以使用超过 15 个专用工具，包括了解您正在使用哪些软件包、查询数据库、搜索 Laravel 文档、读取浏览器日志、生成测试以及通过 Tinker 执行代码的能力。

此外，Boost 还让 AI 智能体能够访问超过 17,000 份向量化的 Laravel 生态系统文档，这些文档特定于您已安装的软件包版本。这意味着智能体可以提供针对您项目所使用确切版本的指导。

Boost 还包含由 Laravel 维护的 AI 指南，帮助智能体在生成 Laravel 代码时遵循框架约定、编写适当的测试并避免常见的陷阱。

<a name="installing-laravel-boost"></a>
### 安装 Laravel Boost

Boost 可以安装在运行 PHP 8.1 或更高版本的 Laravel 10、11、12 和 13 应用程序中。要开始使用，请将 Boost 安装为开发依赖：

```shell
composer require laravel/boost --dev
```

安装完成后，运行交互式安装程序：

```shell
php artisan boost:install
```

安装程序会自动检测您的 IDE 和 AI 智能体，让您选择加入适合您项目的功能。Boost 尊重现有的项目约定，默认情况下不会强制执行带有主观性的风格规则。

> [!NOTE]
> 要了解更多关于 Boost 的信息，请查看 [GitHub 上的 Laravel Boost 仓库](https://github.com/laravel/boost)。

<a name="adding-custom-ai-guidelines"></a>
#### 添加自定义 AI 指南

要向 Laravel Boost 添加您自己的自定义 AI 指南，请将 `.blade.php` 或 `.md` 文件添加到您应用程序的 `.ai/guidelines/*` 目录中。当您运行 `boost:install` 时，这些文件将自动包含在 Laravel Boost 的指南中。

<a name="next-steps"></a>
## 后续步骤

既然您已经创建了 Laravel 应用程序，您可能想知道接下来该学习什么。首先，我们强烈建议您阅读以下文档，以熟悉 Laravel 的工作原理：

<div class="content-list" markdown="1">

- [请求生命周期](/docs/{{version}}/lifecycle)
- [配置](/docs/{{version}}/configuration)
- [目录结构](/docs/{{version}}/structure)
- [前端](/docs/{{version}}/frontend)
- [服务容器](/docs/{{version}}/container)
- [门面](/docs/{{version}}/facades)

</div>

您希望如何使用 Laravel 也将决定您旅程的后续步骤。使用 Laravel 的方式多种多样，下面我们将探讨该框架的两种主要用例。

<a name="laravel-the-fullstack-framework"></a>
### Laravel 全栈框架

Laravel 可以作为全栈框架使用。所谓“全栈”框架，是指您将使用 Laravel 将请求路由到您的应用程序，并通过 [Blade 模板](/docs/{{version}}/blade)或像 [Inertia](https://inertiajs.com) 这样的单页应用混合技术来渲染前端。这是使用 Laravel 框架最常见的方式，而且在我们看来，也是使用 Laravel 最富成效的方式。

如果您打算这样使用 Laravel，您可能想查看我们关于[前端开发](/docs/{{version}}/frontend)、[路由](/docs/{{version}}/routing)、[视图](/docs/{{version}}/views)或 [Eloquent ORM](/docs/{{version}}/eloquent)的文档。此外，您可能还有兴趣了解 [Livewire](https://livewire.laravel.com) 和 [Inertia](https://inertiajs.com) 等社区软件包。这些软件包让您可以将 Laravel 用作全栈框架，同时享受单页 JavaScript 应用程序提供的许多 UI 优势。

如果您将 Laravel 用作全栈框架，我们也强烈建议您学习如何使用 [Vite](/docs/{{version}}/vite)编译应用程序的 CSS 和 JavaScript。

> [!NOTE]
> 如果您希望在构建应用程序时抢占先机，请查看我们的官方[应用程序入门套件](/docs/{{version}}/starter-kits)之一。

<a name="laravel-the-api-backend"></a>
### Laravel API 后端

Laravel 也可以作为 JavaScript 单页应用程序或移动应用程序的 API 后端。例如，您可以将 Laravel 用作 [Next.js](https://nextjs.org) 应用程序的 API 后端。在这种情况下，您可以使用 Laravel 为应用程序提供[认证](/docs/{{version}}/sanctum)和数据存储/检索，同时利用 Laravel 强大的服务，如队列、电子邮件、通知等。

如果您打算这样使用 Laravel，您可能想查看我们关于[路由](/docs/{{version}}/routing)、[Laravel Sanctum](/docs/{{version}}/sanctum)和 [Eloquent ORM](/docs/{{version}}/eloquent)的文档。
