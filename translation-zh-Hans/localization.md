# 本地化

- [介绍](#introduction)
    - [发布语言文件](#publishing-the-language-files)
    - [配置区域设置](#configuring-the-locale)
    - [复数化语言](#pluralization-language)
- [定义翻译字符串](#defining-translation-strings)
    - [使用短键](#using-short-keys)
    - [使用翻译字符串作为键](#using-translation-strings-as-keys)
- [获取翻译字符串](#retrieving-translation-strings)
    - [替换翻译字符串中的参数](#replacing-parameters-in-translation-strings)
    - [复数化](#pluralization)
- [覆盖软件包语言文件](#overriding-package-language-files)

<a name="introduction"></a>
## 介绍

> [!NOTE]
> 默认情况下，Laravel 应用程序骨架不包含 `lang` 目录。如果你想自定义 Laravel 的语言文件，可以通过 `lang:publish` Artisan 命令发布它们。

Laravel 的本地化功能提供了一种便捷的方式，用于获取各种语言的字符串，使你能够轻松地在应用程序中支持多种语言。

Laravel 提供了两种管理翻译字符串的方式。首先，语言字符串可以存储在应用程序的 `lang` 目录内的文件中。在此目录中，可以为应用程序支持的每种语言建立子目录。这是 Laravel 用来管理内置功能（如验证错误消息）翻译字符串的方式：

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

或者，翻译字符串可以定义在放置于 `lang` 目录内的 JSON 文件中。采用这种方式时，应用程序支持的每种语言都会在该目录中有一个对应的 JSON 文件。对于拥有大量可翻译字符串的应用程序，推荐使用这种方式：

```text
/lang
    en.json
    es.json
```

我们将在本文档中讨论管理翻译字符串的每种方式。

<a name="publishing-the-language-files"></a>
### 发布语言文件

默认情况下，Laravel 应用程序骨架不包含 `lang` 目录。如果你想自定义 Laravel 的语言文件或创建自己的语言文件，你应该通过 `lang:publish` Artisan 命令搭建 `lang` 目录。`lang:publish` 命令将在你的应用程序中创建 `lang` 目录，并发布 Laravel 使用的默认语言文件集合：

```shell
php artisan lang:publish
```

<a name="configuring-the-locale"></a>
### 配置区域设置

你的应用程序的默认语言存储在 `config/app.php` 配置文件的 `locale` 配置选项中，该选项通常通过 `APP_LOCALE` 环境变量设置。你可以自由修改此值以满足应用程序的需要。

你还可以配置一个“回退语言”，当默认语言不包含给定的翻译字符串时将使用它。与默认语言一样，回退语言也在 `config/app.php` 配置文件中配置，其值通常通过 `APP_FALLBACK_LOCALE` 环境变量设置。

你可以在运行时使用 `App` 门面提供的 `setLocale` 方法为单个 HTTP 请求修改默认语言：

```php
use Illuminate\Support\Facades\App;

Route::get('/greeting/{locale}', function (string $locale) {
    if (! in_array($locale, ['en', 'es', 'fr'])) {
        abort(400);
    }

    App::setLocale($locale);

    // ...
});
```

<a name="determining-the-current-locale"></a>
#### 确定当前区域设置

你可以使用 `App` 门面上的 `currentLocale` 和 `isLocale` 方法来确定当前区域设置，或检查区域设置是否为给定值：

```php
use Illuminate\Support\Facades\App;

$locale = App::currentLocale();

if (App::isLocale('en')) {
    // ...
}
```

<a name="pluralization-language"></a>
### 复数化语言

<style>
.code-list-no-flex-break code {
    display: contents !important;
}
</style>

<div class="code-list-no-flex-break">

你可以指示 Laravel 的“单复数转换器”（Eloquent 和框架的其他部分用它把单数字符串转换为复数字符串）使用英语以外的语言。这可以通过在应用程序某个服务提供者的 `boot` 方法中调用 `useLanguage` 方法来实现。该单复数转换器当前支持的语言有：`french`、`norwegian-bokmal`、`portuguese`、`spanish` 和 `turkish`：

</div>

```php
use Illuminate\Support\Pluralizer;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pluralizer::useLanguage('spanish');

    // ...
}
```

> [!WARNING]
> 如果你自定义了单复数转换器的语言，你应该显式定义 Eloquent 模型的[表名](/docs/{{version}}/eloquent#table-names)。

<a name="defining-translation-strings"></a>
## 定义翻译字符串

<a name="using-short-keys"></a>
### 使用短键

通常，翻译字符串存储在 `lang` 目录中的文件里。在此目录中，应该为应用程序支持的每种语言建立一个子目录。这是 Laravel 用来管理内置功能（如验证错误消息）翻译字符串的方式：

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

所有语言文件都返回一个以键为索引的字符串数组。例如：

```php
<?php

// lang/en/messages.php

return [
    'welcome' => 'Welcome to our application!',
];
```

> [!WARNING]
> 对于按地区区分的语言，你应该根据 ISO 15897 命名语言目录。例如，英国英语应使用 "en_GB" 而不是 "en-gb"。

<a name="using-translation-strings-as-keys"></a>
### 使用翻译字符串作为键

对于拥有大量可翻译字符串的应用程序，用“短键”定义每个字符串，在视图中引用这些键时可能会变得令人困惑，而且为应用程序支持的每个翻译字符串不断想出新的键也很繁琐。

因此，Laravel 还支持使用字符串的“默认”翻译作为键来定义翻译字符串。使用翻译字符串作为键的语言文件以 JSON 文件的形式存储在 `lang` 目录中。例如，如果你的应用程序有西班牙语翻译，你应该创建一个 `lang/es.json` 文件：

```json
{
    "I love programming.": "Me encanta programar."
}
```

#### 键 / 文件冲突

你不应定义与其他翻译文件名冲突的翻译字符串键。例如，当存在 `nl/action.php` 文件但不存在 `nl.json` 文件时，为 "NL" 区域设置翻译 `__('Action')` 会导致翻译器返回 `nl/action.php` 的全部内容。

<a name="retrieving-translation-strings"></a>
## 获取翻译字符串

你可以使用 `__` 辅助函数从语言文件中获取翻译字符串。如果你使用“短键”定义翻译字符串，你应该使用“点”语法将包含键的文件和键本身传递给 `__` 函数。例如，让我们从 `lang/en/messages.php` 语言文件中获取 `welcome` 翻译字符串：

```php
echo __('messages.welcome');
```

如果指定的翻译字符串不存在，`__` 函数将返回该翻译字符串键。因此，沿用上面的示例，如果翻译字符串不存在，`__` 函数将返回 `messages.welcome`。

如果你使用[默认翻译字符串作为翻译键](#using-translation-strings-as-keys)，你应该将字符串的默认翻译传递给 `__` 函数；

```php
echo __('I love programming.');
```

同样，如果翻译字符串不存在，`__` 函数将返回传给它的翻译字符串键。

如果你使用 [Blade 模板引擎](/docs/{{version}}/blade)，你可以使用 `{{ }}` 回显语法来显示翻译字符串：

```blade
{{ __('messages.welcome') }}
```

<a name="replacing-parameters-in-translation-strings"></a>
### 替换翻译字符串中的参数

如有需要，你可以在翻译字符串中定义占位符。所有占位符都以 `:` 为前缀。例如，你可以定义带有名称占位符的欢迎消息：

```php
'welcome' => 'Welcome, :name',
```

要在获取翻译字符串时替换占位符，你可以将替换数组作为第二个参数传递给 `__` 函数：

```php
echo __('messages.welcome', ['name' => 'dayle']);
```

如果你的占位符全部为大写字母，或者只有首字母大写，则翻译后的值将相应地大写：

```php
'welcome' => 'Welcome, :NAME', // Welcome, DAYLE
'goodbye' => 'Goodbye, :Name', // Goodbye, Dayle
```

> [!WARNING]
> `__` 函数不会转义翻译字符串或其替换值。在 Blade 模板中显示翻译字符串时，你应该使用 `{{ }}` 回显语法，以便对输出进行转义。`@lang` 和 `@choice` Blade 指令显示翻译字符串时不进行转义，就像 `{!! !!}` 语法一样，因此你应该自行转义任何用户提供的替换值：`@lang('messages.welcome', ['name' => e($user->name)])`。

<a name="object-replacement-formatting"></a>
#### 对象替换格式化

如果你尝试将对象作为翻译占位符提供，则会调用该对象的 `__toString` 方法。[__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) 方法是 PHP 内置的“魔术方法”之一。然而，有时你可能无法控制给定类的 `__toString` 方法，例如当你与之交互的类属于第三方库时。

在这些情况下，Laravel 允许你为该特定类型的对象注册自定义格式化处理器。为此，你应该调用翻译器的 `stringable` 方法。`stringable` 方法接受一个闭包，该闭包应使用类型提示声明其负责格式化的对象类型。通常，`stringable` 方法应在应用程序的 `AppServiceProvider` 类的 `boot` 方法中调用：

```php
use Illuminate\Support\Facades\Lang;
use Money\Money;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Lang::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

<a name="pluralization"></a>
### 复数化

复数化是一个复杂的问题，因为不同的语言有各种复杂的复数化规则；不过，Laravel 可以帮助你根据你定义的复数化规则以不同方式翻译字符串。使用 `|` 字符，你可以区分字符串的单数和复数形式：

```php
'apples' => 'There is one apple|There are many apples',
```

当然，当使用[翻译字符串作为键](#using-translation-strings-as-keys)时也支持复数化：

```json
{
    "There is one apple|There are many apples": "Hay una manzana|Hay muchas manzanas"
}
```

你甚至可以创建更复杂的复数化规则，为多个值范围指定翻译字符串：

```php
'apples' => '{0} There are none|[1,19] There are some|[20,*] There are many',
```

在定义具有复数化选项的翻译字符串后，你可以使用 `trans_choice` 函数来获取给定 "count" 对应的行。在此示例中，由于计数大于一，因此返回翻译字符串的复数形式：

```php
echo trans_choice('messages.apples', 10);
```

你还可以在复数化字符串中定义占位符属性。这些占位符可以通过将一个数组作为第三个参数传递给 `trans_choice` 函数来替换：

```php
'minutes_ago' => '{1} :value minute ago|[2,*] :value minutes ago',

echo trans_choice('time.minutes_ago', 5, ['value' => 5]);
```

如果你想显示传递给 `trans_choice` 函数的整数值，你可以使用内置的 `:count` 占位符：

```php
'apples' => '{0} There are none|{1} There is one|[2,*] There are :count',
```

<a name="overriding-package-language-files"></a>
## 覆盖软件包语言文件

有些软件包可能自带语言文件。与其为了调整这些文本而修改软件包的核心文件，你可以将文件放置在 `lang/vendor/{package}/{locale}` 目录中来覆盖它们。

因此，例如，如果你需要覆盖名为 `skyrim/hearthfire` 的软件包的 `messages.php` 中的英文翻译字符串，你应该将语言文件放置在：`lang/vendor/hearthfire/en/messages.php`。在此文件中，你只应定义你想要覆盖的翻译字符串。任何未覆盖的翻译字符串仍将从软件包的原始语言文件中加载。
