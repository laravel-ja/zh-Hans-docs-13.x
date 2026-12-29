# 图像处理

- [简介](#introduction)
- [安装](#installation)
    - [配置](#configuration)
- [读取图像](#reading-images)
    - [上传的文件](#uploaded-files)
    - [存储文件](#storage-files)
    - [其他来源](#other-sources)
- [处理图像](#manipulating-images)
    - [调整图像尺寸](#resizing-images)
    - [其他转换](#other-transformations)
- [编码图像](#encoding-images)
- [存储图像](#storing-images)
- [检查图像](#inspecting-images)
- [图像驱动程序](#image-drivers)
    - [自定义图像驱动程序](#custom-image-drivers)
    - [自定义转换](#custom-transformations)

<a name="introduction"></a>
## 简介

Laravel 提供了一套流畅的图像处理 API，让你可以使用与整个框架一致的、富有表现力的约定来调整、裁剪、编码和存储图像。Laravel 的图像功能由 [Intervention Image](https://image.intervention.io/) 驱动，并支持 GD 和 Imagick PHP 扩展。

图像 API 在处理上传的文件、存储在 Laravel [文件系统磁盘](/docs/{{version}}/filesystem) 上的文件、本地文件、远程 URL 或原始图像字节时非常有用：

```php
use Illuminate\Support\Facades\Image;

$path = Image::fromStorage('avatars/photo.jpg', 'public')
    ->cover(400, 400)
    ->toWebp()
    ->quality(80)
    ->storePublicly('avatars', 'public');
```

> [!NOTE]
> 图像处理可能会消耗大量 CPU 和内存。考虑将大型图像处理工作负载放在[队列任务](/docs/{{version}}/queues)中执行，而不是在接收上传的 HTTP 请求期间进行。

<a name="installation"></a>
## 安装

在使用 Laravel 的图像处理功能之前，请通过 Composer 安装 Intervention Image 包：

```shell
composer require intervention/image:^4.0
```

你还应确保你的 PHP 环境中已安装 GD 或 Imagick 扩展，具体取决于你的应用程序将使用哪个驱动程序。

<a name="configuration"></a>
### 配置

Laravel 的图像配置文件位于 `config/images.php`。如果你的应用程序没有 `images` 配置文件，你可以使用 `config:publish` Artisan 命令发布它：

```shell
php artisan config:publish images
```

图像配置文件允许你指定应用程序的默认图像驱动程序。你还可以使用 `IMAGE_DRIVER` 环境变量指定默认驱动程序。支持的驱动程序有 `gd` 和 `imagick`：

```ini
IMAGE_DRIVER=imagick
```

<a name="reading-images"></a>
## 读取图像

`Image` 门面提供了若干用于从常见来源读取图像的方法。图像内容是延迟加载的，因此通常直到图像被处理或需要其字节数据时才会读取来源。

<a name="uploaded-files"></a>
### 上传的文件

你可以使用 `image` 方法从传入的请求中检索上传的图像。该方法会返回上传文件对应的 `Illuminate\Image\Image` 实例，如果文件不存在则返回 `null`：

```php
use Illuminate\Http\Request;

Route::post('/avatar', function (Request $request) {
    $request->validate(['avatar' => ['required', 'image']]);

    $path = $request->image('avatar')
        ->cover(400, 400)
        ->toWebp()
        ->storePublicly('avatars', 'public');

    // ...
});
```

或者，你可以使用 `fromUpload` 方法从 `Illuminate\Http\UploadedFile` 实例创建图像实例：

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromUpload($request->file('avatar'));
```

当从上传的文件创建图像时，你可以使用 `file` 方法检索底层的上传文件：

```php
$file = $image->file();
```

<a name="storage-files"></a>
### 存储文件

你可以使用 `fromStorage` 方法从存储在应用程序某个[文件系统磁盘](/docs/{{version}}/filesystem)上的文件创建图像实例。第一个参数是文件的路径，第二个参数是磁盘名称：

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromStorage('avatars/photo.jpg', disk: 'public');
```

你还可以使用 `image` 方法直接从文件系统磁盘实例创建图像实例：

```php
use Illuminate\Support\Facades\Storage;

$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="other-sources"></a>
### 其他来源

`Image` 门面还包含用于从原始字节、本地文件路径、远程 URL 和 Base64 编码字符串创建图像实例的方法：

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromBytes($contents);
$image = Image::fromBase64($base64);
$image = Image::fromPath(storage_path('app/avatars/photo.jpg'));
$image = Image::fromUrl('https://example.com/photo.jpg');
```

<a name="manipulating-images"></a>
## 处理图像

图像实例是不可变的。每个处理方法都会返回一个新的图像实例，并将该转换追加到其处理管道中，从而允许流畅地链式调用方法：

```php
$image = $request->image('avatar')
    ->orient()
    ->cover(400, 400)
    ->sharpen(10);
```

转换按照添加到图像管道的顺序进行处理，图像只在最后编码一次。

<a name="resizing-images"></a>
### 调整图像尺寸

`resize` 方法将图像调整为给定的尺寸。你可以同时提供宽度和高度，也可以使用命名参数只提供其中一个尺寸：

```php
$image = $image->resize(800, 600);
$image = $image->resize(width: 800);
$image = $image->resize(height: 600);
```

`scale` 方法按比例缩小图像，使其适应给定的尺寸。此方法绝不会增大图像的尺寸：

```php
$image = $image->scale(800, 600);
$image = $image->scale(width: 800);
$image = $image->scale(height: 600);
```

`cover` 方法调整并裁剪图像，使其完全覆盖给定的尺寸：

```php
$image = $image->cover(400, 400);
```

`contain` 方法调整图像尺寸，使其适应给定的尺寸，同时保留整个图像。如有必要，将使用可选的背景色填充空白区域：

```php
$image = $image->contain(400, 400);
$image = $image->contain(400, 400, '#ffffff');
$image = $image->contain(400, 400, 'dominant');
```

你可以指定 `dominant` 作为背景色，以使用图像的主色调填充空白区域。

你可以使用 `crop` 方法裁剪图像。前两个参数是所需的宽度和高度，可选的第三个和第四个参数指定裁剪的 `x` 和 `y` 坐标：

```php
$image = $image->crop(300, 200);
$image = $image->crop(300, 200, x: 50, y: 25);
```

<a name="other-transformations"></a>
### 其他转换

Laravel 还提供了各种额外的图像转换方法：

```php
$image = $image->orient();
$image = $image->rotate(90);
$image = $image->rotate(90, '#ffffff');
$image = $image->rotate(90, 'dominant');
$image = $image->blur(5);
$image = $image->grayscale();
$image = $image->sharpen(10);
$image = $image->flipVertically();
$image = $image->flipHorizontally();
```

`orient` 方法根据图像的 EXIF 方向数据旋转图像。`rotate` 方法按给定角度顺时针旋转图像，并接受可选的背景色。`blur` 和 `sharpen` 方法接受 `0` 到 `100` 之间的值。

<a name="conditional-transformations"></a>
#### 条件转换

图像实例支持 Laravel 的 `Conditionable` trait，允许你使用 `when` 和 `unless` 方法有条件地应用转换：

```php
$image = $request->image('avatar')
    ->when($request->boolean('crop'), fn ($image) => $image->cover(400, 400))
    ->unless($request->boolean('preserve_format'), fn ($image) => $image->toWebp());
```

<a name="encoding-images"></a>
## 编码图像

默认情况下，处理后的图像使用其原始格式编码。但是，你可以在检索或存储图像之前将其转换为其他受支持的格式：

```php
$image = $image->toWebp();
$image = $image->toJpg();
$image = $image->toJpeg();
$image = $image->toPng();
$image = $image->toGif();
$image = $image->toAvif();
$image = $image->toBmp();
```

你可以使用 `quality` 方法设置输出质量。质量将被限制在 `1` 到 `100` 之间：

```php
$image = $image->toWebp()->quality(80);
```

`optimize` 方法是一个便捷的方式，用于将图像转换为给定格式并设置其质量。默认情况下，图像会被优化为质量为 `70` 的 WebP 图像：

```php
$image = $image->optimize();

$image = $image->optimize(format: 'jpg', quality: 85);
```

你可以以字节字符串、base64 编码字符串或 data URI 的形式检索处理后的图像内容：

```php
$bytes = $image->toBytes();
$base64 = $image->toBase64();
$dataUri = $image->toDataUri();
```

还可以将图像实例转换为字符串以检索 data URI：

```php
$dataUri = (string) $image;
```

<a name="storing-images"></a>
## 存储图像

`store` 方法将处理后的图像存储到应用程序的某个文件系统磁盘上。与上传的文件一样，Laravel 会生成唯一的文件名并返回存储路径。第二个参数可用于指定磁盘：

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars', disk: 's3');
```

你可以使用 `storeAs` 方法指定存储的文件名：

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storeAs(path: 'avatars', name: 'avatar.jpg', disk: 'public');
```

`storePublicly` 和 `storePubliclyAs` 方法以 `public` 可见性存储图像：

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePublicly(path: 'avatars', disk: 'public');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePubliclyAs(path: 'avatars', name: 'avatar.webp', disk: 'public');
```

如果图像无法存储，存储方法将返回 `false`。

<a name="inspecting-images"></a>
## 检查图像

你可以使用以下方法检索图像的 MIME 类型、扩展名、尺寸、宽度、高度和主色调：

```php
$mimeType = $image->mimeType();
$extension = $image->extension();

[$width, $height] = $image->dimensions();
$width = $image->width();
$height = $image->height();

$dominantColor = $image->dominantColor();
```

这些方法作用于处理后的图像。例如，在 `cover(400, 400)` 之后调用 `width` 将返回 `400`。

<a name="image-drivers"></a>
## 图像驱动程序

<a name="custom-image-drivers"></a>
### 自定义图像驱动程序

Laravel 的图像管理器继承自 Laravel 的基础 `Illuminate\Support\Manager` 类。这意味着你可以使用图像管理器和 `Image` 门面上可用的 `extend` 方法来注册自定义图像驱动程序。

自定义图像驱动程序应实现 `Illuminate\Contracts\Image\Driver` 接口。`process` 方法接收原始图像内容和应作用于图像的有序 `Illuminate\Image\ImagePipeline`，并应返回处理后的图像字节。`dimensions` 方法应返回图像的宽度和高度，而 `dominantColor` 方法应以十六进制字符串返回图像的平均颜色：

```php
<?php

namespace App\Images;

use Illuminate\Contracts\Image\Driver;
use Illuminate\Image\ImagePipeline;

class VipsDriver implements Driver
{
    /**
     * Process the given image contents with the specified pipeline.
     */
    public function process(string $contents, ImagePipeline $pipeline): string
    {
        // Apply the pipeline's transformations and output options...

        return $contents;
    }

    /**
     * Get the dimensions of the given image contents.
     */
    public function dimensions(string $contents): array
    {
        // Read the image's width and height...

        return [0, 0];
    }

    /**
     * Get the dominant (average) color of the image as a hex string.
     */
    public function dominantColor(string $contents): string
    {
        // Calculate the image's average color...

        return '#000000';
    }

    /**
     * Register a transformation handler.
     */
    public function transformUsing(string $transformation, callable $callback): static
    {
        // Store the handler so it may be applied while processing the pipeline...

        return $this;
    }
}
```

实现自定义驱动程序后，你可以使用 `Image` 门面的 `extend` 方法注册它。通常，这应在服务提供者的 `boot` 方法中完成。如果你的应用程序使用队列 worker，请使用 `Image::resolved()` 注册自定义驱动程序，以便在任务之间刷新作用域实例后重新应用它们：


```php
use App\Images\VipsDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Image;
use Illuminate\Image\ImageManager;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Image::resolved(function (ImageManager $images) {
        $images->extend('vips', function (Application $app) {
            return new VipsDriver;
        });
    });
}
```

注册驱动程序后，你可以使用 `using` 方法为特定图像指定该驱动程序：

```php
$image = $request->image('avatar')
    ->using('vips')
    ->cover(400, 400);
```

你还可以使用应用程序的 `config/images.php` 配置文件中的 `default` 选项或 `IMAGE_DRIVER` 环境变量，将自定义驱动程序配置为应用程序的默认图像驱动程序：

```ini
IMAGE_DRIVER=vips
```

<a name="custom-transformations"></a>
### 自定义转换

应用程序和包可以通过创建实现 `Illuminate\Contracts\Image\Transformation` 契约的类来定义自定义转换。然后可以使用 `transform` 方法将自定义转换添加到图像管道：

```php
<?php

namespace App\Images\Transformations;

use Illuminate\Contracts\Image\Transformation;

class Pixelate implements Transformation
{
    public function __construct(
        public readonly int $size,
    ) {
        //
    }
}
```

接下来，使用 `Image` 门面的 `transformUsing` 方法为转换和驱动程序注册处理器。通常，这应在服务提供者的 `boot` 方法中完成。如果你的应用程序使用队列 worker，请使用 `Image::resolved()` 注册转换处理器，以便在任务之间刷新作用域实例后重新应用它们：

```php
use App\Images\Transformations\Pixelate;
use Illuminate\Image\ImageManager;
use Illuminate\Support\Facades\Image;
use Intervention\Image\Interfaces\ImageInterface;

Image::resolved(function (ImageManager $images) {
    $images->transformUsing('gd', Pixelate::class, function (ImageInterface $image, Pixelate $transformation) {
        return $image->pixelate($transformation->size);
    });
});
```

注册转换处理器后，你可以将该转换应用于图像：

```php
use App\Images\Transformations\Pixelate;

$image = $request->image('avatar')
    ->transform(new Pixelate(12))
    ->store('avatars');
```
