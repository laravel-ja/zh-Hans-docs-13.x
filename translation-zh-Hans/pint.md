# Laravel Pint

- [介绍](#introduction)
- [安装](#installation)
- [运行 Pint](#running-pint)
- [配置 Pint](#configuring-pint)
    - [预设](#presets)
    - [规则](#rules)
    - [排除文件 / 文件夹](#excluding-files-or-folders)
- [持续集成](#continuous-integration)
    - [GitHub Actions](#running-tests-on-github-actions)

<a name="introduction"></a>
## 介绍

[Laravel Pint](https://github.com/laravel/pint) 是一个面向极简主义者、有主见的 PHP 代码风格修复工具。Pint 构建在 [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) 之上，让你能轻松确保你的代码风格保持整洁一致。

Pint 会随所有新的 Laravel 应用程序自动安装，因此你可以立即开始使用它。默认情况下，Pint 不需要任何配置，它会按照 Laravel 有主见的编码风格来修复你代码中的代码风格问题。

<a name="installation"></a>
## 安装

Pint 已包含在 Laravel 框架的近期版本中，因此通常无需安装。不过，对于较旧的应用程序，你可以通过 Composer 安装 Laravel Pint：

```shell
composer require laravel/pint --dev
```

<a name="running-pint"></a>
## 运行 Pint

你可以运行项目 `vendor/bin` 目录中可用的 `pint` 二进制文件，让 Pint 修复代码风格问题：

```shell
./vendor/bin/pint
```

如果你希望 Pint 以并行模式（实验性）运行以获得更好的性能，可以使用 `--parallel` 选项：

```shell
./vendor/bin/pint --parallel
```

并行模式还允许你通过 `--max-processes` 选项指定要运行的最大进程数。如果未提供此选项，Pint 将使用你机器上的所有可用核心：

```shell
./vendor/bin/pint --parallel --max-processes=4
```

你还可以对特定的文件或目录运行 Pint：

```shell
./vendor/bin/pint app/Models

./vendor/bin/pint app/Models/User.php
```

默认情况下，Pint 不会格式化 Blade 模板。如果你希望同时格式化你的 `.blade.php` 文件，可以使用 `--blade` 选项，它会在当前运行中启用 [`Pint/laravel_blade`](#laravel-blade) 规则，而不会修改你的 `pint.json` 文件：

```shell
./vendor/bin/pint --blade
```

Pint 会显示它所更新的所有文件的详细列表。在调用 Pint 时提供 `-v` 选项，你可以查看有关 Pint 所做更改的更多细节：

```shell
./vendor/bin/pint -v
```

如果你希望 Pint 仅检查代码中的风格错误而不实际更改文件，可以使用 `--test` 选项。如果发现任何代码风格错误，Pint 将返回非零退出码：

```shell
./vendor/bin/pint --test
```

如果你希望 Pint 只修改按 Git 判断与所提供分支存在差异的文件，可以使用 `--diff=[branch]` 选项。这可以有效地用于你的 CI 环境（如 GitHub Actions）中，通过仅检查新增或修改的文件来节省时间：

```shell
./vendor/bin/pint --diff=main
```

如果你希望 Pint 只修改在 Git 中存在未提交更改的文件，可以使用 `--dirty` 选项：

```shell
./vendor/bin/pint --dirty
```

如果你希望 Pint 修复所有存在代码风格错误的文件，同时在修复了任何错误的情况下以非零退出码退出，可以使用 `--repair` 选项：

```shell
./vendor/bin/pint --repair
```

<a name="configuring-pint"></a>
## 配置 Pint

如前所述，Pint 不需要任何配置。不过，如果你希望自定义预设、规则或检查的文件夹，可以通过在项目根目录中创建 `pint.json` 文件来实现：

```json
{
    "preset": "laravel"
}
```

此外，如果你希望使用特定目录中的 `pint.json`，可以在调用 Pint 时提供 `--config` 选项：

```shell
./vendor/bin/pint --config vendor/my-company/coding-style/pint.json
```

<a name="presets"></a>
### 预设

预设定义了一组可用于修复你代码中的代码风格问题的规则。默认情况下，Pint 使用 `laravel` 预设，它按照 Laravel 有主见的编码风格来修复问题。不过，你可以通过向 Pint 提供 `--preset` 选项来指定不同的预设：

```shell
./vendor/bin/pint --preset psr12
```

如果你愿意，也可以在项目的 `pint.json` 文件中设置预设：

```json
{
    "preset": "psr12"
}
```

Pint 目前支持的预设包括：`laravel`、`per`、`psr12`、`symfony` 和 `empty`。

<a name="rules"></a>
### 规则

规则是 Pint 用来修复你代码中的代码风格问题的风格指南。如前所述，预设是预定义的规则组，对大多数 PHP 项目来说应该都很合适，因此你通常不需要担心其中包含的个别规则。

不过，如果你愿意，可以在 `pint.json` 文件中启用或禁用特定规则，或者使用 `empty` 预设从头定义规则：

```json
{
    "preset": "laravel",
    "rules": {
        "simplified_null_return": true,
        "array_indentation": false,
        "new_with_parentheses": {
            "anonymous_class": true,
            "named_class": true
        }
    }
}
```

Pint 构建在 [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) 之上。因此，你可以使用它的任何规则来修复你项目中的代码风格问题：[PHP CS Fixer 配置器](https://mlocati.github.io/php-cs-fixer-configurator)。

<a name="custom-rules"></a>
#### 自定义规则

除了 PHP CS Fixer 规则之外，Pint 还提供了以 `Pint/` 为前缀的自定义规则。这些规则默认不启用，但你可以在你的 `pint.json` 文件中启用它们。

<a name="laravel-blade"></a>
##### `Pint/laravel_blade`

此规则会格式化你的 Blade 模板，为你的 `.blade.php` 文件应用一致的缩进、间距和属性格式。默认情况下，Pint 不会格式化 Blade 文件，因此你必须在 `pint.json` 文件中启用此规则才能开启该功能：

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/laravel_blade": true
    }
}
```

一旦启用，Pint 每次运行时都会在格式化你的 PHP 文件之外，一并格式化你的 Blade 模板：

```shell
./vendor/bin/pint
```

或者，如果你希望在不修改 `pint.json` 文件的情况下为单次运行启用此规则，可以使用 `--blade` 选项：

```shell
./vendor/bin/pint --blade
```

在底层，此规则使用 [Prettier](https://prettier.io) 以及 `prettier-plugin-blade` 和 `prettier-plugin-tailwindcss` 插件，因此你机器上必须安装 [Node.js](https://nodejs.org)。首次在启用此规则的情况下运行 Pint 时，Pint 会检测是否存在缺失的 Prettier 依赖，并提示你安装它们。

> [!NOTE]
> 此规则会自动跳过那些通常依赖自身格式化的文件，例如 [Laravel Boost](https://github.com/laravel/boost) 指南以及位于 `resources/views/emails` 和 `resources/views/mail` 目录中的电子邮件视图。

<a name="phpdoc-type-annotations-only"></a>
##### `Pint/phpdoc_type_annotations_only`

此规则会移除你代码中的所有注释以及文档注释中的说明文字，只保留包含 `@` 注解的行，例如 `@param`、`@return`、`@var`、`@phpstan-type` 等：

```php
/**
 * Get the posts for the user. [tl! remove]
 * [tl! remove]
 * @return HasMany<Post, $this>
 */
public function posts(): HasMany
```

不带 `@` 注解的单行注释和块注释会被完全移除。如果你希望保留特定的注释，可以在其前面加上 `@note`、`@warning` 或 `@todo`：

```php
// @note This comment will be preserved.
```

要启用此规则，请将其添加到你的 `pint.json` 文件中：

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/phpdoc_type_annotations_only": true
    }
}
```

> [!NOTE]
> 此规则会自动跳过 `config` 目录中的文件，因为配置文件通常依赖注释作为文档。

<a name="excluding-files-or-folders"></a>
### 排除文件 / 文件夹

默认情况下，Pint 会检查你项目中的所有 `.php` 文件，但 `vendor` 目录中的文件除外。如果你希望排除更多文件夹，可以使用 `exclude` 配置选项：

```json
{
    "exclude": [
        "my-specific/folder"
    ]
}
```

如果你希望排除所有文件名包含给定名称模式的文件，可以使用 `notName` 配置选项：

```json
{
    "notName": [
        "*-my-file.php"
    ]
}
```

如果你希望通过提供文件的精确路径来排除文件，可以使用 `notPath` 配置选项：

```json
{
    "notPath": [
        "path/to/excluded-file.php"
    ]
}
```

<a name="continuous-integration"></a>
## 持续集成

<a name="running-tests-on-github-actions"></a>
### GitHub Actions

要使用 Laravel Pint 自动对你的项目进行代码风格检查，你可以配置 [GitHub Actions](https://github.com/features/actions)，使其在每次有新代码推送到 GitHub 时运行 Pint。首先，请确保在 GitHub 中于 **Settings > Actions > General > Workflow permissions** 处为工作流授予 "Read and write permissions"。然后，创建一个包含以下内容的 `.github/workflows/lint.yml` 文件：

```yaml
name: Fix Code Style

on: [push]

jobs:
  lint:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: true
      matrix:
        php: [8.4]

    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          tools: pint

      - name: Run Pint
        run: pint

      - name: Commit linted files
        uses: stefanzweifel/git-auto-commit-action@v6
```
