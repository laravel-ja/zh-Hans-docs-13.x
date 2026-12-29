# HTTP 响应

- [创建响应](#creating-responses)
    - [向响应附加标头](#attaching-headers-to-responses)
    - [向响应附加 Cookie](#attaching-cookies-to-responses)
    - [Cookie 与加密](#cookies-and-encryption)
- [重定向](#redirects)
    - [重定向到命名路由](#redirecting-named-routes)
    - [重定向到控制器动作](#redirecting-controller-actions)
    - [重定向到外部域名](#redirecting-external-domains)
    - [携带闪存会话数据进行重定向](#redirecting-with-flashed-session-data)
- [其他响应类型](#other-response-types)
    - [视图响应](#view-responses)
    - [JSON 响应](#json-responses)
    - [Markdown 响应](#markdown-responses)
    - [文件下载](#file-downloads)
    - [文件响应](#file-responses)
- [流式响应](#streamed-responses)
    - [消费流式响应](#consuming-streamed-responses)
    - [流式 JSON 响应](#streamed-json-responses)
    - [事件流 (SSE)](#event-streams)
    - [流式下载](#streamed-downloads)
- [响应宏](#response-macros)

<a name="creating-responses"></a>
## 创建响应

<a name="strings-arrays"></a>
#### 字符串与数组

所有路由和控制器都应返回要发送回用户浏览器的响应。Laravel 提供了多种不同的方式来返回响应。最基本的响应是从路由或控制器返回一个字符串。框架会自动将该字符串转换为完整的 HTTP 响应：

```php
Route::get('/', function () {
    return 'Hello World';
});
```

除了从路由和控制器返回字符串之外，你还可以返回数组。框架会自动将该数组转换为 JSON 响应：

```php
Route::get('/', function () {
    return [1, 2, 3];
});
```

> [!NOTE]
> 你知道还可以从路由或控制器返回 [Eloquent 集合](/docs/{{version}}/eloquent-collections)吗？它们会自动被转换为 JSON。不妨试一试！

<a name="response-objects"></a>
#### 响应对象

通常，你不会只是从路由动作返回简单的字符串或数组。相反，你将返回完整的 `Illuminate\Http\Response` 实例或[视图](/docs/{{version}}/views)。

返回完整的 `Response` 实例允许你自定义响应的 HTTP 状态码和标头。`Response` 实例继承自 `Symfony\Component\HttpFoundation\Response` 类，该类提供了多种用于构建 HTTP 响应的方法：

```php
Route::get('/home', function () {
    return response('Hello World', 200)
        ->header('Content-Type', 'text/plain');
});
```

<a name="eloquent-models-and-collections"></a>
#### Eloquent 模型与集合

你还可以直接从路由和控制器返回 [Eloquent ORM](/docs/{{version}}/eloquent) 模型和集合。这样做时，Laravel 会自动将模型和集合转换为 JSON 响应，同时遵循模型的[隐藏属性](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)设置：

```php
use App\Models\User;

Route::get('/user/{user}', function (User $user) {
    return $user;
});
```

<a name="attaching-headers-to-responses"></a>
### 向响应附加标头

请记住，大多数响应方法都是可链式调用的，从而允许流畅地构建响应实例。例如，你可以使用 `header` 方法在将响应发送回用户之前向其添加一系列标头：

```php
return response($content)
    ->header('Content-Type', $type)
    ->header('X-Header-One', 'Header Value')
    ->header('X-Header-Two', 'Header Value');
```

或者，你可以使用 `withHeaders` 方法指定要添加到响应的标头数组：

```php
return response($content)
    ->withHeaders([
        'Content-Type' => $type,
        'X-Header-One' => 'Header Value',
        'X-Header-Two' => 'Header Value',
    ]);
```

你可以使用 `withoutHeader` 方法从发出的响应中移除特定的标头：

```php
return response($content)->withoutHeader('X-Debug');

return response($content)->withoutHeader(['X-Debug', 'X-Powered-By']);
```

<a name="cache-control-middleware"></a>
#### 缓存控制中间件

Laravel 包含一个 `cache.headers` 中间件，可用于快速为一组路由设置 `Cache-Control` 标头。指令应使用对应 cache-control 指令的“蛇形命名”（snake case）形式提供，并以分号分隔。如果指令列表中指定了 `etag`，则响应内容的 xxh128 哈希将自动被设置为 ETag 标识符：

```php
Route::middleware('cache.headers:public;max_age=30;s_maxage=300;stale_while_revalidate=600;etag')->group(function () {
    Route::get('/privacy', function () {
        // ...
    });

    Route::get('/terms', function () {
        // ...
    });
});
```

<a name="attaching-cookies-to-responses"></a>
### 向响应附加 Cookie

你可以使用 `cookie` 方法将 Cookie 附加到发出的 `Illuminate\Http\Response` 实例。你应该向该方法传递名称、值以及该 Cookie 应保持有效的分钟数：

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes
);
```

`cookie` 方法还接受一些较少使用的额外参数。通常，这些参数的用途和含义与传递给 PHP 原生 [setcookie](https://secure.php.net/manual/en/function.setcookie.php) 方法的参数相同：

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes, $path, $domain, $secure, $httpOnly
);
```

如果你希望确保 Cookie 随发出的响应一起发送，但你还没有该响应的实例，你可以使用 `Cookie` 门面将 Cookie 加入队列，以便在响应发送时将其附加到该响应上。`queue` 方法接受创建 Cookie 实例所需的参数。这些 Cookie 将在响应发送到浏览器之前附加到发出的响应：

```php
use Illuminate\Support\Facades\Cookie;

Cookie::queue('name', 'value', $minutes);
```

<a name="generating-cookie-instances"></a>
#### 生成 Cookie 实例

如果你希望生成一个可以在稍后附加到响应实例的 `Symfony\Component\HttpFoundation\Cookie` 实例，你可以使用全局 `cookie` 辅助函数。除非该 Cookie 被附加到响应实例，否则它不会被发送回客户端：

```php
$cookie = cookie('name', 'value', $minutes);

return response('Hello World')->cookie($cookie);
```

<a name="expiring-cookies-early"></a>
#### 提前使 Cookie 过期

你可以通过发出的响应的 `withoutCookie` 或 `withoutCookies` 方法使 Cookie 过期来移除它：

```php
return response('Hello World')->withoutCookie('name');

return response('Hello World')->withoutCookies([
    'name',
    'email',
    'preferences',
]);
```

如果你还没有发出的响应的实例，你可以使用 `Cookie` 门面的 `expire` 方法使 Cookie 过期：

```php
Cookie::expire('name');
```

<a name="cookies-and-encryption"></a>
### Cookie 与加密

默认情况下，得益于 `Illuminate\Cookie\Middleware\EncryptCookies` 中间件，Laravel 生成的所有 Cookie 都会经过加密和签名，因此客户端无法修改或读取它们。如果你希望为应用程序生成的某一部分 Cookie 禁用加密，你可以在应用程序的 `bootstrap/app.php` 文件中使用 `encryptCookies` 方法：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->encryptCookies(except: [
        'cookie_name',
    ]);
})
```

> [!NOTE]
> 通常情况下，绝不应禁用 Cookie 加密，因为这会使得你的 Cookie 面临潜在的客户端数据泄露和篡改风险。

<a name="redirects"></a>
## 重定向

重定向响应是 `Illuminate\Http\RedirectResponse` 类的实例，包含将用户重定向到另一个 URL 所需的适当标头。有几种方法可以生成 `RedirectResponse` 实例。最简单的方法是使用全局 `redirect` 辅助函数：

```php
Route::get('/dashboard', function () {
    return redirect('/home/dashboard');
});
```

有时你可能希望将用户重定向回之前所在的位置，例如当提交的表单无效时。你可以使用全局 `back` 辅助函数来实现。由于此功能利用了[会话](/docs/{{version}}/session)，请确保调用 `back` 函数的路由使用了 `web` 中间件组：

```php
Route::post('/user/profile', function () {
    // Validate the request...

    return back()->withInput();
});
```

<a name="redirecting-named-routes"></a>
### 重定向到命名路由

当你不带参数调用 `redirect` 辅助函数时，会返回一个 `Illuminate\Routing\Redirector` 实例，允许你在该 `Redirector` 实例上调用任何方法。例如，要生成指向命名路由的 `RedirectResponse`，你可以使用 `route` 方法：

```php
return redirect()->route('login');
```

如果你的路由带有参数，你可以将其作为第二个参数传递给 `route` 方法：

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', ['id' => 1]);
```

<a name="populating-parameters-via-eloquent-models"></a>
#### 通过 Eloquent 模型填充参数

如果你要重定向到带有“ID”参数且该参数由 Eloquent 模型填充的路由，你可以直接传递该模型。ID 将被自动提取：

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', [$user]);
```

如果你希望自定义填充到路由参数中的值，你可以在路由参数定义中指定列（`/profile/{id:slug}`），或者覆盖 Eloquent 模型上的 `getRouteKey` 方法：

```php
/**
 * Get the value of the model's route key.
 */
public function getRouteKey(): mixed
{
    return $this->slug;
}
```

<a name="redirecting-controller-actions"></a>
### 重定向到控制器动作

你还可以重定向到[控制器动作](/docs/{{version}}/controllers)。为此，请将控制器和动作名称传递给 `action` 方法：

```php
use App\Http\Controllers\UserController;

return redirect()->action([UserController::class, 'index']);
```

如果你的控制器路由需要参数，你可以将其作为第二个参数传递给 `action` 方法：

```php
return redirect()->action(
    [UserController::class, 'profile'], ['id' => 1]
);
```

<a name="redirecting-external-domains"></a>
### 重定向到外部域名

有时你可能需要重定向到应用程序之外的域名。你可以通过调用 `away` 方法来实现，该方法会创建一个 `RedirectResponse`，而不会进行任何额外的 URL 编码、验证或校验：

```php
return redirect()->away('https://www.google.com');
```

<a name="redirecting-with-flashed-session-data"></a>
### 携带闪存会话数据进行重定向

重定向到新 URL 和[将数据闪存到会话](/docs/{{version}}/session#flash-data)通常同时进行。通常，这是在成功执行某个动作后将成功消息闪存到会话时完成的。为了方便，你可以在单个流畅的方法链中创建 `RedirectResponse` 实例并将数据闪存到会话：

```php
Route::post('/user/profile', function () {
    // ...

    return redirect('/dashboard')->with('status', 'Profile updated!');
});
```

用户被重定向后，你可以显示来自[会话](/docs/{{version}}/session)的闪存消息。例如，使用 [Blade 语法](/docs/{{version}}/blade)：

```blade
@if (session('status'))
    <div class="alert alert-success">
        {{ session('status') }}
    </div>
@endif
```

<a name="redirecting-with-input"></a>
#### 携带输入进行重定向

你可以使用 `RedirectResponse` 实例提供的 `withInput` 方法，在将用户重定向到新位置之前将当前请求的输入数据闪存到会话。如果用户遇到了验证错误，通常会这样做。一旦输入被闪存到会话，你就可以在下一个请求期间轻松地[检索它](/docs/{{version}}/requests#retrieving-old-input)以重新填充表单：

```php
return back()->withInput();
```

<a name="other-response-types"></a>
## 其他响应类型

`response` 辅助函数可用于生成其他类型的响应实例。当不带参数调用 `response` 辅助函数时，会返回一个 `Illuminate\Contracts\Routing\ResponseFactory` [契约](/docs/{{version}}/contracts)的实现。该契约提供了几个有用的方法来生成响应。

<a name="view-responses"></a>
### 视图响应

如果你需要控制响应的状态和标头，同时也需要返回一个[视图](/docs/{{version}}/views)作为响应的内容，你应该使用 `view` 方法：

```php
return response()
    ->view('hello', $data, 200)
    ->header('Content-Type', $type);
```

当然，如果你不需要传递自定义的 HTTP 状态码或自定义标头，你可以使用全局 `view` 辅助函数。

<a name="json-responses"></a>
### JSON 响应

`json` 方法会自动将 `Content-Type` 标头设置为 `application/json`，并使用 PHP 的 `json_encode` 函数将给定的数组转换为 JSON：

```php
return response()->json([
    'name' => 'Abigail',
    'state' => 'CA',
]);
```

如果你想创建 JSONP 响应，你可以将 `json` 方法与 `withCallback` 方法结合使用：

```php
return response()
    ->json(['name' => 'Abigail', 'state' => 'CA'])
    ->withCallback($request->input('callback'));
```

<a name="markdown-responses"></a>
### Markdown 响应

`markdown` 方法可用于返回 Markdown 内容，并将 `Content-Type` 标头设置为 `text/markdown`：

```php
return response()->markdown("# Hello\n\nWorld");
```

你可以将自定义的 HTTP 状态码和额外标头数组作为第二个和第三个参数传递：

```php
return response()->markdown('# Not Found', 404, ['X-Custom-Header' => 'Value']);
```

<a name="file-downloads"></a>
### 文件下载

`download` 方法可用于生成一个响应，强制用户的浏览器下载给定路径下的文件。`download` 方法接受一个文件名作为该方法的第二个参数，它将决定用户下载文件时看到的文件名。最后，你可以将 HTTP 标头数组作为该方法的第三个参数传递：

```php
return response()->download($pathToFile);

return response()->download($pathToFile, $name, $headers);
```

> [!WARNING]
> 负责管理文件下载的 Symfony HttpFoundation 要求被下载的文件具有 ASCII 文件名。

<a name="file-responses"></a>
### 文件响应

`file` 方法可用于直接在用户的浏览器中显示文件（例如图像或 PDF），而不是启动下载。该方法接受文件的绝对路径作为第一个参数，以及标头数组作为第二个参数：

```php
return response()->file($pathToFile);

return response()->file($pathToFile, $headers);
```

<a name="streamed-responses"></a>
## 流式响应

通过在数据生成时将其流式传输到客户端，你可以显著减少内存使用并提高性能，尤其是对于非常大的响应。流式响应允许客户端在服务器完成发送之前就开始处理数据：

```php
Route::get('/stream', function () {
    return response()->stream(function (): void {
        foreach (['developer', 'admin'] as $string) {
            echo $string;
            ob_flush();
            flush();
            sleep(2); // Simulate delay between chunks...
        }
    }, 200, ['X-Accel-Buffering' => 'no']);
});
```

为了方便，如果你提供给 `stream` 方法的闭包返回一个 [Generator](https://www.php.net/manual/en/language.generators.overview.php)，Laravel 会自动在生成器返回的字符串之间刷新输出缓冲区，并禁用 Nginx 的输出缓冲：

```php
Route::post('/chat', function () {
    return response()->stream(function (): Generator {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

<a name="consuming-streamed-responses"></a>
### 消费流式响应

可以使用 Laravel 的 `stream` npm 包来消费流式响应，它提供了一个方便的 API 来与 Laravel 响应和事件流交互。首先，安装 `@laravel/stream-react`、`@laravel/stream-vue` 或 `@laravel/stream-svelte` 包：

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

然后，可以使用 `useStream` 来消费事件流。提供流 URL 后，当你的 Laravel 应用程序返回内容时，该钩子会自动用拼接后的响应更新 `data`：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, isFetching, isStreaming, send } = useStream("chat");

    const sendMessage = () => {
        send({
            message: `Current timestamp: ${Date.now()}`,
        });
    };

    return (
        <div>
            <div>{data}</div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
            <button onClick={sendMessage}>Send Message</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, isFetching, isStreaming, send } = useStream("chat");

const sendMessage = () => {
    send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
        <button @click="sendMessage">Send Message</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");

const sendMessage = () => {
    stream.send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<div>
    <div>{$stream.data}</div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
    <button onclick={sendMessage}>Send Message</button>
</div>
```

通过 `send` 向流发送数据时，会在发送新数据之前取消与流的活动连接。所有请求都以 JSON `POST` 请求的形式发送。

> [!WARNING]
> 由于 `useStream` 钩子会向你的应用程序发出 `POST` 请求，因此需要一个有效的 CSRF 令牌。提供 CSRF 令牌的最简单方法是[通过应用程序布局的 head 中的 meta 标签包含它](/docs/{{version}}/csrf#csrf-x-csrf-token)。

传递给 `useStream` 的第二个参数是一个选项对象，你可以用它来自定义流的消费行为。该对象的默认值如下所示：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        id: undefined,
        initialInput: undefined,
        headers: undefined,
        csrfToken: undefined,
        onResponse: (response: Response) => void,
        onData: (data: string) => void,
        onCancel: () => void,
        onFinish: () => void,
        onError: (error: Error) => void,
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response: Response) => void,
    onData: (data: string) => void,
    onCancel: () => void,
    onFinish: () => void,
    onError: (error: Error) => void,
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response) => {},
    onData: (data) => {},
    onCancel: () => {},
    onFinish: () => {},
    onError: (error) => {},
});
</script>

<div>{$stream.data}</div>
```

`onResponse` 在流成功返回初始响应后触发，原始 [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) 会被传递给回调。`onData` 在接收到每个块时调用——当前块会被传递给回调。`onFinish` 在流完成时以及获取 / 读取周期中抛出错误时调用。

默认情况下，初始化时不会向流发出请求。你可以使用 `initialInput` 选项向流传递初始载荷：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        initialInput: {
            message: "Introduce yourself.",
        },
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<div>{$stream.data}</div>
```

要手动取消流，你可以使用钩子返回的 `cancel` 方法：

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, cancel } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <button onClick={cancel}>Cancel</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, cancel } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <button @click="cancel">Cancel</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <button onclick={() => stream.cancel()}>Cancel</button>
</div>
```

每次使用 `useStream` 钩子时，都会生成一个随机 `id` 来标识该流。它会在每次请求中通过 `X-STREAM-ID` 标头发送回服务器。当在多个组件中消费同一个流时，你可以通过提供自己的 `id` 来读写该流：

```tsx tab=React
// App.tsx
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, id } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <StreamStatus id={id} />
        </div>
    );
}

// StreamStatus.tsx
import { useStream } from "@laravel/stream-react";

function StreamStatus({ id }) {
    const { isFetching, isStreaming } = useStream("chat", { id });

    return (
        <div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
        </div>
    );
}
```

```vue tab=Vue
<!-- App.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";
import StreamStatus from "./StreamStatus.vue";

const { data, id } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <StreamStatus :id="id" />
    </div>
</template>

<!-- StreamStatus.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const props = defineProps<{
    id: string;
}>();

const { isFetching, isStreaming } = useStream("chat", { id: props.id });
</script>

<template>
    <div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
    </div>
</template>
```

```svelte tab=Svelte
<!-- App.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";
import StreamStatus from "./StreamStatus.svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <StreamStatus id={stream.id} />
</div>

<!-- StreamStatus.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";

let { id } = $props();

const stream = useStream("chat", { id });
</script>

<div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
</div>
```

<a name="streamed-json-responses"></a>
### 流式 JSON 响应

如果你需要增量地流式传输 JSON 数据，可以使用 `streamJson` 方法。该方法特别适用于需要以易于被 JavaScript 解析的格式逐步发送到浏览器的大型数据集：

```php
use App\Models\User;

Route::get('/users.json', function () {
    return response()->streamJson([
        'users' => User::cursor(),
    ]);
});
```

`useJsonStream` 钩子与 [useStream 钩子](#consuming-streamed-responses)相同，不同之处在于它会在流式传输完成后尝试将数据解析为 JSON：

```tsx tab=React
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

function App() {
    const { data, send } = useJsonStream<{ users: User[] }>("users");

    const loadUsers = () => {
        send({
            query: "taylor",
        });
    };

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li>
                        {user.id}: {user.name}
                    </li>
                ))}
            </ul>
            <button onClick={loadUsers}>Load Users</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useJsonStream } from "@laravel/stream-vue";

type User = {
    id: number;
    name: string;
    email: string;
};

const { data, send } = useJsonStream<{ users: User[] }>("users");

const loadUsers = () => {
    send({
        query: "taylor",
    });
};
</script>

<template>
    <div>
        <ul>
            <li v-for="user in data?.users" :key="user.id">
                {{ user.id }}: {{ user.name }}
            </li>
        </ul>
        <button @click="loadUsers">Load Users</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useJsonStream } from "@laravel/stream-svelte";

const stream = useJsonStream("users");

const loadUsers = () => {
    stream.send({
        query: "taylor",
    });
};
</script>

<div>
    <ul>
        {#if $stream.data?.users}
            {#each $stream.data.users as user (user.id)}
                <li>{user.id}: {user.name}</li>
            {/each}
        {/if}
    </ul>
    <button onclick={loadUsers}>Load Users</button>
</div>
```

<a name="event-streams"></a>
### 事件流 (SSE)

`eventStream` 方法可通过 `text/event-stream` 内容类型返回服务器发送事件（SSE）流式响应。`eventStream` 方法接受一个闭包，该闭包应在响应可用时向流 [yield](https://www.php.net/manual/en/language.generators.overview.php) 响应：

```php
Route::get('/chat', function () {
    return response()->eventStream(function () {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

如果你想自定义事件的名称，可以 yield 一个 `StreamedEvent` 类的实例：

```php
use Illuminate\Http\StreamedEvent;

yield new StreamedEvent(
    event: 'update',
    data: $response->choices[0],
);
```

<a name="consuming-event-streams"></a>
#### 消费事件流

可以使用 Laravel 的 `stream` npm 包来消费事件流，它提供了一个方便的 API 来与 Laravel 事件流交互。首先，安装 `@laravel/stream-react`、`@laravel/stream-vue` 或 `@laravel/stream-svelte` 包：

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

然后，可以使用 `useEventStream` 来消费事件流。提供流 URL 后，当你的 Laravel 应用程序返回消息时，该钩子会自动用拼接后的响应更新 `message`：

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/chat");

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat");
</script>

<template>
  <div>{{ message }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat");
</script>

<div>{$eventStream.message}</div>
```

传递给 `useEventStream` 的第二个参数是一个选项对象，你可以用它来自定义流的消费行为。该对象的默认值如下所示：

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/stream", {
    eventName: "update",
    onMessage: (message) => {
      //
    },
    onError: (error) => {
      //
    },
    onComplete: () => {
      //
    },
    endSignal: "</stream>",
    glue: " ",
  });

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat", {
  eventName: "update",
  onMessage: (message) => {
    // ...
  },
  onError: (error) => {
    // ...
  },
  onComplete: () => {
    // ...
  },
  endSignal: "</stream>",
  glue: " ",
});
</script>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat", {
    eventName: "update",
    onMessage: (event) => {
        //
    },
    onError: (error) => {
        //
    },
    onComplete: () => {
        //
    },
    endSignal: "</stream>",
    glue: " ",
    replace: false,
});
</script>
```

事件流也可以由应用程序的前端通过 [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource) 对象手动消费。`eventStream` 方法会在流完成时自动向事件流发送一个 `</stream>` 更新：

```js
const source = new EventSource('/chat');

source.addEventListener('update', (event) => {
    if (event.data === '</stream>') {
        source.close();

        return;
    }

    console.log(event.data);
});
```

要自定义发送到事件流的最终事件，你可以向 `eventStream` 方法的 `endStreamWith` 参数提供一个 `StreamedEvent` 实例：

```php
return response()->eventStream(function () {
    // ...
}, endStreamWith: new StreamedEvent(event: 'update', data: '</stream>'));
```

<a name="streamed-downloads"></a>
### 流式下载

有时你可能希望将给定操作的字符串响应转换为可下载的响应，而无需将该操作的内容写入磁盘。在这种情况下，你可以使用 `streamDownload` 方法。该方法接受回调、文件名和可选的标头数组作为参数：

```php
use App\Services\GitHub;

return response()->streamDownload(function () {
    echo GitHub::api('repo')
        ->contents()
        ->readme('laravel', 'laravel')['contents'];
}, 'laravel-readme.md');
```

<a name="response-macros"></a>
## 响应宏

如果你希望定义一个可以在各种路由和控制器中复用的自定义响应，你可以在 `Response` 门面上使用 `macro` 方法。通常，你应该从应用程序的某个[服务提供者](/docs/{{version}}/providers)的 `boot` 方法中调用此方法，例如 `App\Providers\AppServiceProvider` 服务提供者：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Response;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Response::macro('caps', function (string $value) {
            return Response::make(strtoupper($value));
        });
    }
}
```

`macro` 函数接受一个名称作为第一个参数，以及一个闭包作为第二个参数。当从 `ResponseFactory` 实现或 `response` 辅助函数调用该宏名称时，宏的闭包将被执行：

```php
return response()->caps('foo');
```
