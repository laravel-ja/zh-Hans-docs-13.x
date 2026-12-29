# Laravel Head

- [简介](#introduction)
- [安装](#installation)
- [快速开始](#quickstart)
- [解析优先级](#resolution-precedence)
- [定义元数据](#defining-metadata)
    - [默认值](#defaults)
    - [路由元数据](#route-metadata)
    - [运行时元数据](#runtime-metadata)
    - [错误页面](#error-pages)
- [Open Graph](#open-graph)
    - [X / Twitter 卡片](#twitter-cards)
- [主题颜色](#theme-colors)
- [应用程序元数据与图标](#app-metadata-and-icons)
- [渐进式 Web 应用](#progressive-web-apps)
- [性能与发现](#performance-and-discovery)
- [自定义标签](#custom-tags)
- [Schemas](#schemas)
    - [面包屑导航](#breadcrumbs)
    - [常见问题](#faqs)
    - [自定义 Schemas](#custom-schemas)
- [渲染](#rendering)
    - [Blade](#blade)
    - [Livewire](#livewire)
    - [Inertia](#inertia)

<a name="introduction"></a>
## 简介

[Laravel Head](https://github.com/laravel/head) 提供了流畅的 API，用于管理应用程序的文档 `<head>` 元素，包括标题和 meta 标签、Open Graph 元数据、规范 URL、robots 指令、性能提示以及结构化数据。它适用于 Blade、Livewire 和 Inertia。

<a name="installation"></a>
## 安装

你可以使用 Composer 包管理器安装 Laravel Head：

```shell
composer require laravel/head
```

<a name="quickstart"></a>
## 快速开始

在服务提供者中注册站点级默认值：

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->title('Laravel', suffix: ' - Laravel')
    ->description('Build something great.'));
```

在运行时设置页面特定的元数据：

```php
Head::title($post->title)
    ->description($post->description);
```

在布局中渲染解析后的标签：

```blade
<head>
    @head
</head>
```

<a name="resolution-precedence"></a>
## 解析优先级

页面元数据由五个层级解析而来，按优先级从低到高列出：

1. 页面默认值
2. 路由组元数据
3. 路由元数据
4. 运行时元数据
5. 错误元数据

较高层会逐字段替换较低层。例如，运行时标题会替换路由标题，但不会替换路由描述。后续各节将介绍如何在每个层设置元数据。有关在 Blade、Livewire 和 Inertia 中渲染解析后元数据的信息，请参阅[渲染](#rendering)。

<a name="defining-metadata"></a>
## 定义元数据

Laravel Head 允许你使用站点级默认值、路由元数据、运行时调用和错误页面定义来定义元数据。

<a name="defaults"></a>
### 默认值

在服务提供者中注册页面默认值：

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(function (HeadBuilder $head) {
    $head
        ->title('Laravel', suffix: ' - Laravel')
        ->description('Build something great.')
        ->canonical()
        ->og(siteName: 'Laravel', type: OgType::Website)
        ->searchableByRobots()
        ->preconnect('https://fonts.example.com');
});
```

默认值是优先级最低的页面元数据层。如果没有路由、运行时或错误元数据设置标题，则 `Laravel` 会按原样渲染。当较高层设置页面标题时，会应用继承的后缀，因此 `Head::title('About')` 会渲染为 `About - Laravel`。对于应忽略继承前缀或后缀的标题，请传递 `exact: true`。

调用 `Head::canonical()` 会使用当前请求 URL 渲染规范 URL。要设置显式 URL，请传递字符串，例如 `Head::canonical('/about')`。规范 URL 默认会被规范化为 `https`；请传递 `forceHttps: false` 以保留请求的协议。

robots 指令可以作为原始字符串、`RobotsRule` 枚举项，或混合两种形式的列表传递。列表会渲染为以逗号分隔的指令，因此 `Head::robots([RobotsRule::NoIndex, RobotsRule::NoFollow])` 会渲染为 `noindex, nofollow`。

为方便起见，`searchableByRobots` 方法渲染 `all`，而 `hiddenFromRobots` 方法渲染 `none`。

<a name="route-metadata"></a>
### 路由元数据

你可以直接在路由上定义元数据，这对于元数据可预先确定的半静态页面尤为有用。

<a name="routes-and-groups"></a>
#### 路由与路由组

```php
Route::view('/contact', 'contact')
    ->name('contact')
    ->withHead(
        title: 'Contact Us',
        description: 'Get in touch.',
    );
```

共享的路由元数据可以在链中的任意位置应用到路由组：

```php
Route::withHead(robots: 'noindex, nofollow')
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', DashboardController::class)
            ->name('dashboard')
            ->withHead(title: 'Dashboard');
    });
```

你还可以为资源路由和单例路由定义元数据：

```php
Route::resource('posts', PostController::class)->withHead(
    robots: 'index, follow',
);

Route::singleton('profile', ProfileController::class)->withHead(
    title: 'Your Profile',
);
```

`withHead` 方法通过 Laravel 原生的路由元数据 API 存储普通数组。它等价于调用 `metadata` 方法并将属性嵌套在 `head` 键下，因此该元数据仍与缓存的路由兼容。

命名参数有意仅限于 Laravel Head 内置的路由属性，以便编辑器和静态分析能够捕获拼写错误的名称。由自定义标签构建器注册的路由属性可以通过 `extensions` 传递：

```php
Route::get('/article', ArticleController::class)->withHead(
    title: 'Article',
    extensions: ['readingTime' => 4],
);
```

<a name="supported-properties"></a>
#### 支持的属性

受支持的路由属性与流畅构建器方法的名称一一对应：

| 类别 | 属性 |
| --- | --- |
| 文档 | `title`, `description`, `canonical`, `robots` |
| 应用程序元数据 | `themeColor`, `applicationName`, `colorScheme`, `referrer`, `viewport`, `appleWebAppTitle`, `webAppCapable`, `appleWebAppStatusBarStyle` |
| 社交 | `og`, `ogImage`, `ogVideo`, `ogAudio`, `twitter`, `twitterImage` |
| 性能 | `preload`, `prefetch`, `preconnect`, `dnsPrefetch` |
| 发现 | `alternates`, `feed`, `icon`, `favicon`, `appleTouchIcon`, `appleTouchStartupImage`, `maskIcon`, `manifest` |
| 结构化数据 | `schema` |
| 自定义标签 | `meta`, `link` |

嵌套选项名称使用与流畅 API 相同的 `camelCase` 命名，例如 `forceHttps`、`siteName` 和 `secureUrl`。

可重复的属性（例如 `ogImage`、`preload`、`feed`、`schema`、`icon` 和 `appleTouchStartupImage`）接受单个值或列表。

<a name="runtime-metadata"></a>
### 运行时元数据

如果某个值要等到请求到达时才能确定（例如正在查看的文章的标题），你可以在运行时设置它：

```php
use Laravel\Head\Facades\Head;

public function __invoke(Post $post): Response
{
    Head::title($post->title);

    // ...
}
```

对于依赖请求的数据，通过 `Head` 门面进行的运行时调用会覆盖路由元数据。控制器和操作是进行这些调用最常见的位置：

```php
use App\Models\Post;
use Laravel\Head\Facades\Head;

public function show(Post $post)
{
    Head::title($post->title)
        ->description($post->description);

    return view('posts.show', ['post' => $post]);
}
```

多个运行时调用会按运行顺序合并。对于标题、描述、规范 URL 和 robots 指令等单值字段，后进行的调用优先。可重复字段会保留多个条目，但再次添加相同的键会更新先前的条目。对于 `ogImage` 方法，URL 就是键：

```php
Head::ogImage('/images/cover.jpg', alt: 'Draft cover')
    ->ogImage('/images/gallery.jpg', alt: 'Gallery image')
    ->ogImage('/images/cover.jpg', alt: 'Final cover', width: 1200, height: 630);
```

```html
<meta property="og:image" content="/images/cover.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Final cover">
<meta property="og:image" content="/images/gallery.jpg">
<meta property="og:image:alt" content="Gallery image">
```

从默认值继承的 Open Graph 媒体充当回退项。当路由、运行时或错误元数据定义了相同类型的媒体时，默认媒体会被替换而不是合并，因此页面的 `og:image` 优先于站点范围的默认图像。

你可以使用 `when` 和 `unless` 方法以流畅方式定义条件元数据：

```php
Head::title($post->title)
    ->when($post->isDraft(), fn ($head) => $head->hiddenFromRobots());
```

<a name="error-pages"></a>
### 错误页面

通常，你应该在应用程序的 `AppServiceProvider` 类的 `boot` 方法中注册错误元数据：

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Head::errors(function (ErrorPages $errors) {
        $errors->defaults(robots: 'noindex, follow');

        $errors->status(
            404,
            title: 'Page Not Found',
            description: 'The page you are looking for could not be found.',
        );
    });
}
```

`defaults` 和 `status` 方法也接受 `Head::defaults()` 所使用的同一种流畅构建器回调：

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::errors(function (ErrorPages $errors) {
    $errors->status(404, fn (HeadBuilder $head) => $head
        ->title('Page Not Found')
        ->description('The page you are looking for could not be found.'));
});
```

当为已注册的错误状态渲染响应时，该元数据的优先级高于所有其他层。

当渲染错误视图或执行响应阶段的钩子（例如 Inertia 的 `handleExceptionsUsing()` 方法）时，Laravel 会自动检测响应状态。如果你在 `$exceptions->render()` 回调内渲染错误响应，请在渲染前调用 `Head::status(404)`，以便应用错误元数据。

<a name="open-graph"></a>
## Open Graph

你可以使用 `og` 方法设置 Open Graph 属性。可重复的媒体可以使用顶层方法添加，这些方法直接接受命名参数：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\OgType;

Head::og(type: OgType::Article, title: $post->title)
    ->ogImage($post->hero_image_url)
    ->ogImage(
        $post->gallery_image_url,
        alt: $post->gallery_image_alt,
        width: 1200,
        height: 630,
        type: ImageType::Jpeg,
    );
```

`ogImage`、`ogVideo` 和 `ogAudio` 方法接受 URL 作为第一个参数，以及可选命名参数（例如 `alt`、`width`、`height`、`type` 和 `secureUrl`），前提是 Open Graph 规范支持这些参数。

在 API 接受图像 `type` 的任何位置，你都可以将图像 MIME 类型作为 `ImageType` 枚举项传递，例如 `ImageType::Svg`、`ImageType::Png`、`ImageType::Jpeg` 和 `ImageType::Webp`。

对于没有其他属性的单个 Open Graph 图像，你可以将 `image` 命名参数传递给 `og` 方法：

```php
Head::og(
    type: OgType::Website,
    title: $page->title,
    description: $page->description,
    image: $page->og_image_url,
);
```

`og(image: ...)` 和 `ogImage(...)` 调用会写入相同的底层图像列表，因此你可以根据调用处的表达需要选择任一种形式。对于自定义 Open Graph 扩展（例如产品或文章属性），你可以使用 [`meta`](#custom-tags) 方法。

> [!NOTE]
> 文档 `title` 和 `description` 会自动填充缺失的 `og:title` 和 `og:description` 值。

当页面渲染的 Open Graph 标签没有 `url` 时，Laravel Head 会使用页面的[规范 URL](#defaults) 作为 `og:url` 值。由于规范 URL 是为每个请求解析的，你可以在默认值中同时注册两者：

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->canonical()
    ->og(siteName: 'Laravel', type: OgType::Website));
```

对于发往 `/pricing` 的请求，这会渲染：

```html
<link rel="canonical" href="https://example.com/pricing">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:url" content="https://example.com/pricing">
```

如果未设置规范 URL，则省略 `og:url`。传递给 `og` 方法的显式 `url` 始终优先于规范 URL。

<a name="twitter-cards"></a>
### X / Twitter 卡片

要使用 Open Graph 所用的相同标题、描述和图像渲染 X / Twitter 卡片，请在默认值中注册 `twitter()`：

```php
use Laravel\Head\Enums\TwitterCard;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head->twitter(
    card: TwitterCard::SummaryWithLargeImage,
));
```

然后设置页面级元数据：

```php
Head::title('Introducing Laravel Head')
    ->description('A fluent API for Laravel document head metadata.')
    ->ogImage('https://example.com/social.jpg', alt: 'Introducing Laravel Head');
```

这会渲染匹配的 Twitter 标签：

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing Laravel Head">
<meta name="twitter:description" content="A fluent API for Laravel document head metadata.">
<meta name="twitter:image" content="https://example.com/social.jpg">
<meta name="twitter:image:alt" content="Introducing Laravel Head">
```

你可以使用显式的 Twitter 值自定义单个页面：

```php
Head::twitter(title: $post->social_title)
    ->twitterImage($post->social_image_url, alt: $post->title);
```

路由元数据接受 `twitter` 和 `twitterImage`。

<a name="theme-colors"></a>
## 主题颜色

你可以全局、按路由或在运行时设置主题颜色：

```php
Head::themeColor('#0f172a');
```

这会渲染 `<meta name="theme-color">` 标签。对于针对特定媒体的主题颜色，你可以使用 `Media` 枚举：

```php
use Laravel\Head\Enums\Media;

Head::themeColor('#ffffff', media: Media::Light)
    ->themeColor('#111827', media: Media::Dark);
```

`Media` 枚举还包含 `Portrait` 和 `Landscape`。`media` 参数也接受自定义媒体查询字符串。

路由元数据通过相同的 `camelCase` 键支持单个主题颜色：

```php
Route::view('/dashboard', 'dashboard')->withHead(
    themeColor: '#0f172a',
);
```

<a name="app-metadata-and-icons"></a>
## 应用程序元数据与图标

Laravel Head 包含用于常见浏览器和应用程序元数据的方法：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Head::applicationName('Laravel')
    ->colorScheme('light dark')
    ->referrer('strict-origin-when-cross-origin')
    ->viewport('width=device-width, initial-scale=1')
    ->appleWebAppTitle('Laravel')
    ->webAppCapable()
    ->appleWebAppStatusBarStyle('black')
    ->favicon('/favicon.svg', type: ImageType::Svg)
    ->icon('/favicon-32x32.png', type: ImageType::Png, sizes: '32x32')
    ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
    ->appleTouchStartupImage('/launch.png', media: Media::Portrait)
    ->maskIcon('/safari-pinned-tab.svg', color: '#111827')
    ->manifest('/site.webmanifest');
```

`favicon` 方法是 `icon` 方法的别名，并接受相同的 `type`、`sizes` 和 `media` 参数。

路由元数据使用相同的名称：

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Route::view('/dashboard', 'dashboard')->withHead(
    applicationName: 'Laravel',
    colorScheme: 'light dark',
    appleWebAppTitle: 'Laravel',
    webAppCapable: true,
    appleWebAppStatusBarStyle: 'black',
    favicon: [
        ['href' => '/favicon.svg', 'type' => ImageType::Svg],
        ['href' => '/favicon-32x32.png', 'type' => ImageType::Png, 'sizes' => '32x32'],
    ],
    appleTouchIcon: ['href' => '/apple-touch-icon.png', 'sizes' => '180x180'],
    appleTouchStartupImage: ['href' => '/launch.png', 'media' => Media::Portrait],
    manifest: '/site.webmanifest',
);
```

<a name="progressive-web-apps"></a>
## 渐进式 Web 应用

`pwa` 方法配置可安装 Web 应用所需的常见文档 `<head>` 标签：

```php
Head::pwa(
    name: 'Laravel',
    manifest: '/site.webmanifest',
    themeColor: '#0f172a',
    appleTouchIcon: '/apple-touch-icon.png',
    appleWebAppStatusBarStyle: 'black',
);
```

这会渲染应用程序名称、Web 应用清单链接和 iOS 独立模式元数据。如果提供了主题颜色、Apple 状态栏样式和 Apple 触摸图标，也会一并渲染。创建 Web 应用清单并注册 service worker 仍需要由你的应用程序负责。

你可以在默认值或运行时元数据中使用 `pwa` 方法。路由元数据支持上面显示的各个属性。

<a name="performance-and-discovery"></a>
## 性能与发现

Laravel Head 渲染性能提示、分页链接、不同区域设置的替代链接以及 feed 发现：

```php
Head::preload(asset('fonts/inter.woff2'), as: 'font', crossorigin: true)
    ->prefetch(asset('images/next.webp'))
    ->preconnect('https://cdn.example.com')
    ->dnsPrefetch('https://analytics.example.com')
    ->paginate($posts)
    ->alternates([
        'en' => 'https://example.com/en/about',
        'fr' => 'https://example.com/fr/about',
        'x-default' => 'https://example.com/about',
    ])
    ->feed('/feed', title: 'Laravel RSS')
    ->feed('/feed.atom', type: 'atom', title: 'Laravel Atom');
```

对于本地资源，`preloadAsset()` 和 `prefetchAsset()` 通过 `asset()` 辅助函数解析 URL，并根据文件扩展名检测 `as` 属性。字体预加载会自动包含 `crossorigin`，这是预加载规范所必需的，即使对于同源字体也是如此：

```php
Head::preloadAsset('fonts/inter.woff2')
    ->prefetchAsset('images/next.webp');
```

```html
<link rel="preload" href="https://example.com/fonts/inter.woff2" as="font" crossorigin>
<link rel="prefetch" href="https://example.com/images/next.webp" as="image">
```

你可以显式传递 `as` 以覆盖检测结果。当无法从扩展名检测到 `as` 属性时，`preloadAsset` 方法会抛出异常，因为浏览器会忽略没有该属性的预加载；而 `prefetchAsset` 方法则会简单地省略它。

<a name="custom-tags"></a>
## 自定义标签

对于没有专用方法的标签，请使用 `meta()` 和 `link()`：

```php
Head::meta('format-detection', 'telephone=no')
    ->meta('article:author', $post->author->name)
    ->link('search', '/opensearch.xml', [
        'type' => 'application/opensearchdescription+xml',
        'title' => 'Laravel Search',
    ])
    ->link('me', 'https://social.example.com/@laravel');
```

当浏览器只应在匹配条件时才应用 meta 标签时，你可以在该 meta 标签上包含媒体查询：

```php
use Laravel\Head\Enums\Media;

Head::meta('theme-color', '#ffffff', media: Media::Light)
    ->meta('theme-color', '#111827', media: Media::Dark);
```

`meta` 方法对常规 meta 标签使用 `name` 属性。对于通常使用 `property` 属性的键（例如 Open Graph（`og:`）或文章元数据（`article:`）），该方法会自动切换：

```php
Head::meta('description', 'About Laravel')
    ->meta('og:title', 'About Laravel');
```

```html
<meta name="description" content="About Laravel">
<meta property="og:title" content="About Laravel">
```

你可以传递 `property: true` 或 `property: false` 来显式选择任一属性。

<a name="schemas"></a>
## Schemas

内置的 schema 构建器涵盖常见的 JSON-LD 类型：

```php
use Laravel\Head\Enums\OfferAvailability;
use Laravel\Head\Facades\Schema;

Head::schema(
    Schema::product()
        ->name($product->name)
        ->offers(
            Schema::offer()
                ->price($product->price)
                ->currency('USD')
                ->availability(OfferAvailability::InStock)
        )
);
```

内置的工厂方法有 `article`、`blogPosting`、`product`、`offer`、`brand`、`breadcrumbs`、`faq`、`organization`、`person`、`webPage` 和 `webSite`。未知的工厂方法会创建一个通用 schema 对象，因此你仍可以表达自定义的 schema.org 类型。

当 JSON-LD schema 数据无效时，Laravel Head 在非生产环境中抛出异常，并在生产环境中记录警告。

<a name="breadcrumbs"></a>
### 面包屑导航

面包屑条目可以逐个添加，也可以批量添加。位置会按条目添加的顺序自动分配：

```php
Head::schema(
    Schema::breadcrumbs()->items([
        'Home' => route('home'),
        'Shop' => route('shop.index'),
        'Shoes' => route('shop.category', 'shoes'),
    ])
);
```

你可以使用 `item` 方法追加单个面包屑条目：

```php
Schema::breadcrumbs()
    ->item('Home', route('home'))
    ->item('Shop', route('shop.index'));
```

<a name="faqs"></a>
### 常见问题

常见问题条目遵循相同的模式。你可以使用 `question` 方法逐个添加，或使用 `questions` 方法批量添加：

```php
Head::schema(
    Schema::faq()->questions([
        'What is Laravel Head?' => 'A fluent API for managing the document head.',
        'Is it free?' => 'Yes, it is open source.',
    ])
);
```

<a name="custom-schemas"></a>
### 自定义 Schemas

你可以显式注册自定义 schema 类型：

```php
use DateTimeInterface;
use Laravel\Head\Facades\Schema;
use Laravel\Head\Schema\SchemaObject;
use Laravel\Head\SchemaType;

#[SchemaType('JobPosting')]
class JobPosting extends SchemaObject
{
    public function title(string $title): static
    {
        return $this->set('title', $title);
    }

    public function datePosted(DateTimeInterface|string $date): static
    {
        return $this->date('datePosted', $date);
    }
}

Schema::register(JobPosting::class);

Head::schema(
    Schema::jobPosting()
        ->title('Senior Laravel Developer')
        ->datePosted(now())
);
```

<a name="rendering"></a>
## 渲染

Laravel Head 会将页面元数据解析为当前响应的标签。这些标签的渲染方式取决于你的应用程序技术栈。

HTML 渲染器负责生成 `@head` 指令以及 Laravel Head 通过 `head` prop 与 Inertia 共享的已渲染元素。数组渲染器负责支撑 `Head::toArray()`，供需要将解析后元数据作为结构化数据的应用程序使用。

<a name="blade"></a>
### Blade

使用 `@head` 指令在布局的 `<head>` 中渲染累积的标签：

```blade
<head>
    <meta charset="utf-8">
    @head
</head>
```

`@head` 指令是同步渲染的，因此你应在布局渲染之前定义页面元数据。

<a name="livewire"></a>
### Livewire

Livewire 应用程序在其文档布局中使用相同的 `@head` 指令：

```blade
<head>
    @head
</head>

<body>
    {{ $slot }}

    @livewireScripts
</body>
```

无需任何 Livewire 特定的配置。Laravel Head 元数据是按请求解析的，且解析器是请求作用域的。因此，每次 `wire:navigate` 访问都会获取一个新的文档，其 `@head` 输出反映目标路由的元数据。使用 `wire:navigate` 访问的页面会获得相应的路由、运行时和错误元数据，无需组件级的 head 代码。

<a name="inertia"></a>
### Inertia

在 Inertia 根模板中，与 Inertia 自己的组件一起使用相同的 `@head` 指令：

```blade
<html>
<head>
    <meta charset="utf-8">
    @head

    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.tsx'])
    <x-inertia::head />
</head>
<body>
    <x-inertia::app />
</body>
</html>
```

安装 Inertia 后，Laravel Head 会自动将页面管理的 head 以已渲染元素字符串数组的形式，共享为每个页面对象上的 `head` prop：

```json
{
    "props": {
        "head": [
            "<title data-inertia=\"title\">Dashboard - Laravel</title>",
            "<meta data-inertia=\"description\" name=\"description\" content=\"Your application overview.\">"
        ]
    }
}
```

在你的应用程序调用 `createInertiaApp()` 的地方启用 Inertia 的 `serverHead` 选项。该选项在 Inertia 3.5 及更高版本中可用：

```js
createInertiaApp({
    // ...
    serverHead: true,
});
```

每个由页面管理的元素都有一个稳定的 `data-inertia` 键。`@head` 指令渲染初始文档，之后 Inertia 会接管这些元素，并在标准访问、[即时访问](https://inertiajs.com/docs/v3/the-basics/instant-visits) 以及后退和前进导航期间保持它们同步。这些元素存在于初始 HTML 响应中，因此爬虫和链接预览机器人无需执行 JavaScript 即可读取它们。无需客户端 `<Head>` 组件。

无论是否使用[服务器端渲染（SSR）](https://inertiajs.com/docs/v3/advanced/server-side-rendering)，这都适用。如果你的应用程序有单独的 SSR 入口点，请在那里也启用 `serverHead`。Laravel Head 会自动在 `@head` 和 `<x-inertia::head />` 之间对由页面管理的元素去重（无论它们的顺序如何），同时保留由 JavaScript SSR 生成的其他 head 元素。

> [!NOTE]
> 将 Laravel Head 添加到现有 Inertia 应用程序时，请从 `resources/js/app.tsx` 和 `resources/js/ssr.tsx` 中移除任何标题回调，以便 Laravel Head 可以管理最终的文档标题，并将由 Inertia 的 [`<Head>` 组件](https://inertiajs.com/docs/v3/the-basics/title-and-meta) 管理的标签迁移到 Laravel Head，以免两者定义同一个元素。

`head` prop 会从部分重新加载响应中省略，因此 Inertia 会保留上一次完整页面的 head。即时访问同样会保留当前的 head，直到后台响应到达。如果你的应用程序已经使用 `head` prop，请在服务提供者中更改其名称：

```php
use Laravel\Head\Facades\Head;

public function boot(): void
{
    Head::inertia(prop: '_head');
}
```

然后使用 `serverHead: '_head'` 让 Inertia 指向同一个 prop。

<a name="static-inertia-tags"></a>
#### 静态 Inertia 标签

大多数标签应位于默认值、路由元数据或运行时元数据中，以便 Laravel Head 为每个页面解析正确的值。仅将 Inertia 全局项用于在首次 HTML 响应中渲染、并在会话剩余时间内由 Inertia 保持不变的文档标签。

使用 `Head::inertiaGlobals()` 在服务提供者中注册它们：

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::inertiaGlobals(function (HeadBuilder $head) {
    $head
        ->viewport('width=device-width, initial-scale=1')
        ->colorScheme('light dark')
        ->icon('/favicon.svg', type: 'image/svg+xml')
        ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
        ->manifest('/site.webmanifest');
});
```

Inertia 全局项会从 `head` prop 中排除，渲染时不带 `data-inertia` 归属属性，并且在首次响应后永不再更新。这些全局项适用于稳定的浏览器提示，例如 viewport、配色方案、favicon、触摸图标和清单。如果标签是页面特定的、与 SEO 相关的或之后可能被覆盖，请将其放入 `defaults`、路由元数据或运行时元数据中。

需要将解析后的元数据作为结构化数据（而非已渲染标签）的应用程序可以调用 `Head::toArray()`。返回的数据包括标题、Open Graph 值、JSON-LD schema 以及其他解析后的元数据。
