# 贡献指南

- [Bug 报告](#bug-reports)
- [支持问题](#support-questions)
- [使用哪个分支？](#which-branch)
- [编译资源](#compiled-assets)
- [AI 生成的贡献](#ai-generated-contributions)
- [安全漏洞](#security-vulnerabilities)
- [编码风格](#coding-style)
    - [PHPDoc](#phpdoc)
    - [StyleCI](#styleci)
- [行为准则](#code-of-conduct)

<a name="bug-reports"></a>
## Bug 报告

为了鼓励积极的协作，Laravel 强烈鼓励通过提交 pull request 来解决问题，而不是通过 GitHub issue。我们的大多数第一方软件包都已禁用 GitHub issue。

如果您发现了问题，请创建一个解决该问题的 pull request。您的 pull request 应包含标题以及对问题及其解决方案的清晰描述。您还应尽可能多地包含相关信息，以及一个演示该问题的代码示例。pull request 的目标是让您自己以及其他人能够轻松理解问题并验证修复。

如果您不知道如何修复问题，请向编程智能体描述该问题，并使用它尝试提交 pull request。

仅当 pull request 被标记为 "ready for review"（而非 "draft" 状态）且新功能的测试全部通过时，才会对其进行审查。长期处于 "draft" 状态的、不活跃的 pull request 将在几天后关闭。

Laravel 源代码托管在 GitHub 上，每个 Laravel 项目都有对应的仓库：

<div class="content-list" markdown="1">

- [Laravel AI SDK](https://github.com/laravel/ai)
- [Laravel Application](https://github.com/laravel/laravel)
- [Laravel Art](https://github.com/laravel/art)
- [Laravel Boost](https://github.com/laravel/boost)
- [Laravel Documentation](https://github.com/laravel/docs)
- [Laravel Dusk](https://github.com/laravel/dusk)
- [Laravel Cashier Stripe](https://github.com/laravel/cashier)
- [Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle)
- [Laravel Echo](https://github.com/laravel/echo)
- [Laravel Envoy](https://github.com/laravel/envoy)
- [Laravel Folio](https://github.com/laravel/folio)
- [Laravel Framework](https://github.com/laravel/framework)
- [Laravel Horizon](https://github.com/laravel/horizon)
- [Laravel Passport](https://github.com/laravel/passport)
- [Laravel Pennant](https://github.com/laravel/pennant)
- [Laravel Pint](https://github.com/laravel/pint)
- [Laravel Prompts](https://github.com/laravel/prompts)
- [Laravel Reverb](https://github.com/laravel/reverb)
- [Laravel Sail](https://github.com/laravel/sail)
- [Laravel Sanctum](https://github.com/laravel/sanctum)
- [Laravel Scout](https://github.com/laravel/scout)
- [Laravel Socialite](https://github.com/laravel/socialite)
- [Laravel Telescope](https://github.com/laravel/telescope)
- [Laravel Starter Kits (Maestro)](https://github.com/laravel/maestro)

</div>

<a name="support-questions"></a>
## 支持问题

Laravel 的 GitHub issue 跟踪器并非用于提供 Laravel 帮助或支持。请改为使用以下渠道之一：

<div class="content-list" markdown="1">

- [GitHub Discussions](https://github.com/laravel/framework/discussions)
- [Laracasts Forums](https://laracasts.com/discuss)
- [Laravel.io Forums](https://laravel.io/forum)
- [StackOverflow](https://stackoverflow.com/questions/tagged/laravel)
- [Larachat](https://larachat.co)
- [IRC](https://web.libera.chat/?nick=artisan&channels=#laravel)

</div>

<a name="which-branch"></a>
## 使用哪个分支？

**所有** Bug 修复都应发送到支持 Bug 修复的最新版本（目前为 `13.x`）。除非修复仅存在于即将发布的版本中的功能，否则 Bug 修复**绝不应**发送到 `master` 分支。

与当前版本**完全向后兼容**的**次要**功能可以发送到最新的稳定分支（目前为 `13.x`）。

**主要**新功能或包含破坏性变更的功能应始终发送到 `master` 分支，该分支包含即将发布的版本。

<a name="compiled-assets"></a>
## 编译资源

如果您提交的更改会影响编译后的文件，例如 `laravel/laravel` 仓库中 `resources/css` 或 `resources/js` 中的大多数文件，请不要提交这些编译后的文件。由于其体积庞大，维护者无法切实地对它们进行审查。这可能被利用来向 Laravel 注入恶意代码。为了防御性地防止这种情况，所有编译后的文件都将由 Laravel 维护者生成并提交。

<a name="ai-generated-contributions"></a>
## AI 生成的贡献

我们感谢提交给 Laravel 的每一个 pull request。但是，主要由 AI 生成、且未经人工仔细审查和思考的重大贡献是不可接受的。

如果您选择使用 AI 工具来协助对框架进行大型或复杂的贡献，那么在提交之前，生成的代码**必须**由您彻底审查、测试并理解。

pull request 的描述**必须**完全由贡献者撰写。带有 AI 生成描述的 pull request 将被关闭。

**大量开启完全由 AI 生成的 issue 或 pull request 将不会被容忍。** 此类 pull request 将被关闭且不进行审查，贡献用户可能会被该仓库封禁。

我们鼓励贡献者熟悉现有的代码库，与社区互动，并提交反映其自身理解以及对所解决问题的仔细思考的 pull request。

<a name="security-vulnerabilities"></a>
## 安全漏洞

如果您在 Laravel 中发现安全漏洞，请发送电子邮件至我们的安全团队 <a href="mailto:security@laravel.com">security@laravel.com</a>。所有安全漏洞都将得到及时处理。

<a name="coding-style"></a>
## 编码风格

Laravel 遵循 [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) 编码标准和 [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) 自动加载标准。

<a name="phpdoc"></a>
### PHPDoc

以下是一个有效的 Laravel 文档块的示例。请注意，`@param` 属性后跟两个空格、参数类型、再两个空格，最后是变量名：

```php
/**
 * Register a binding with the container.
 *
 * @param  string|array  $abstract
 * @param  \Closure|string|null  $concrete
 * @param  bool  $shared
 * @return void
 *
 * @throws \Exception
 */
public function bind($abstract, $concrete = null, $shared = false)
{
    // ...
}
```

当由于使用原生类型而使 `@param` 或 `@return` 属性显得多余时，可以将它们移除：

```php
/**
 * Execute the job.
 * [tl! remove]
 * @return void [tl! remove]
 */
public function handle(AudioProcessor $processor): void
{
    // ...
}
```

但是，当原生类型是泛型时，请通过使用 `@param` 或 `@return` 属性来指定泛型类型：

```php
/**
 * Get the attachments for the message.
 * [tl! add]
 * @return array<int, \Illuminate\Mail\Mailables\Attachment> [tl! add]
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

<a name="styleci"></a>
### StyleCI

如果您的代码风格不完美，请不要担心！[StyleCI](https://styleci.io/) 会在 pull request 合并后自动将任何风格修复合并到 Laravel 仓库中。这让我们能够专注于贡献的内容，而不是代码风格。

<a name="code-of-conduct"></a>
## 行为准则

Laravel 行为准则源自 Ruby 行为准则。任何违反行为准则的行为都可以报告给 Taylor Otwell（taylor@laravel.com）：

<div class="content-list" markdown="1">

- 参与者将对不同的观点保持宽容。
- 参与者必须确保其语言和行为不包含人身攻击和贬损性的人身评论。
- 在解读他人的言语和行为时，参与者应始终假设其出于善意。
- 不会容忍可被合理视为骚扰的行为。

</div>
