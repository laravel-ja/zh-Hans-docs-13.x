# Laravel Cashier (Stripe)

- [简介](#introduction)
- [升级 Cashier](#upgrading-cashier)
- [安装](#installation)
- [配置](#configuration)
    - [可计费模型](#billable-model)
    - [API 密钥](#api-keys)
    - [货币配置](#currency-configuration)
    - [税费配置](#tax-configuration)
    - [日志记录](#logging)
    - [使用自定义模型](#using-custom-models)
- [快速开始](#quickstart)
    - [销售产品](#quickstart-selling-products)
    - [销售订阅](#quickstart-selling-subscriptions)
- [客户](#customers)
    - [检索客户](#retrieving-customers)
    - [创建客户](#creating-customers)
    - [更新客户](#updating-customers)
    - [余额](#balances)
    - [税号](#tax-ids)
    - [将客户数据与 Stripe 同步](#syncing-customer-data-with-stripe)
    - [账单门户](#billing-portal)
- [支付方式](#payment-methods)
    - [存储支付方式](#storing-payment-methods)
    - [检索支付方式](#retrieving-payment-methods)
    - [支付方式是否存在](#payment-method-presence)
    - [更新默认支付方式](#updating-the-default-payment-method)
    - [添加支付方式](#adding-payment-methods)
    - [删除支付方式](#deleting-payment-methods)
- [订阅](#subscriptions)
    - [创建订阅](#creating-subscriptions)
    - [检查订阅状态](#checking-subscription-status)
    - [更改价格](#changing-prices)
    - [订阅数量](#subscription-quantity)
    - [包含多个产品的订阅](#subscriptions-with-multiple-products)
    - [多个订阅](#multiple-subscriptions)
    - [基于用量的计费](#usage-based-billing)
    - [订阅税费](#subscription-taxes)
    - [订阅锚定日期](#subscription-anchor-date)
    - [取消订阅](#cancelling-subscriptions)
    - [恢复订阅](#resuming-subscriptions)
- [订阅试用](#subscription-trials)
    - [预先提供支付方式](#with-payment-method-up-front)
    - [无需预先提供支付方式](#without-payment-method-up-front)
    - [延长试用](#extending-trials)
- [处理 Stripe Webhook](#handling-stripe-webhooks)
    - [定义 Webhook 事件处理器](#defining-webhook-event-handlers)
    - [验证 Webhook 签名](#verifying-webhook-signatures)
- [单次收费](#single-charges)
    - [简单收费](#simple-charge)
    - [通过发票收费](#charge-with-invoice)
    - [创建 Payment Intent](#creating-payment-intents)
    - [退款](#refunding-charges)
- [发票](#invoices)
    - [检索发票](#retrieving-invoices)
    - [即将到来的发票](#upcoming-invoices)
    - [预览订阅发票](#previewing-subscription-invoices)
    - [生成发票 PDF](#generating-invoice-pdfs)
- [Checkout](#checkout)
    - [产品 Checkout](#product-checkouts)
    - [单次收费 Checkout](#single-charge-checkouts)
    - [订阅 Checkout](#subscription-checkouts)
    - [收集税号](#collecting-tax-ids)
    - [访客 Checkout](#guest-checkouts)
- [处理失败的支付](#handling-failed-payments)
    - [确认支付](#confirming-payments)
- [强客户认证 (SCA)](#strong-customer-authentication)
    - [需要额外确认的支付](#payments-requiring-additional-confirmation)
    - [会话外支付通知](#off-session-payment-notifications)
- [Stripe SDK](#stripe-sdk)
- [测试](#testing)

<a name="introduction"></a>
## 简介

[Laravel Cashier Stripe](https://github.com/laravel/cashier-stripe) 为 [Stripe](https://stripe.com) 的订阅计费服务提供了富有表现力、流畅的接口。它几乎处理了您一直害怕编写的所有订阅计费样板代码。除了基本的订阅管理之外，Cashier 还可以处理优惠券、切换订阅、订阅“数量”、取消宽限期，甚至可以生成发票 PDF。

<a name="upgrading-cashier"></a>
## 升级 Cashier

将 Cashier 升级到新版本时，务必仔细查阅[升级指南](https://github.com/laravel/cashier-stripe/blob/16.x/UPGRADE.md)。

> [!WARNING]
> Cashier 使用的 Stripe API 版本由您安装的 `stripe/stripe-php` SDK 版本固定。例如，`stripe/stripe-php` 21.x 使用 Stripe API 版本 `2026-08-26.dahlia`。由于 Stripe SDK 的新主版本通常会针对新的 Stripe API 版本，因此在将 `stripe/stripe-php` 升级到新的主版本之前，您应查阅 [Stripe 的 API 变更日志](https://docs.stripe.com/changelog)。

<a name="installation"></a>
## 安装

首先，使用 Composer 包管理器安装用于 Stripe 的 Cashier 包：

```shell
composer require laravel/cashier
```

安装包后，使用 `vendor:publish` Artisan 命令发布 Cashier 的迁移：

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

然后，迁移您的数据库：

```shell
php artisan migrate
```

Cashier 的迁移会向您的 `users` 表添加若干列。它们还会创建一个新的 `subscriptions` 表来保存所有客户的订阅，以及一个 `subscription_items` 表用于包含多个价格的订阅。

如果愿意，您也可以使用 `vendor:publish` Artisan 命令发布 Cashier 的配置文件：

```shell
php artisan vendor:publish --tag="cashier-config"
```

最后，为确保 Cashier 正确处理所有 Stripe 事件，请记得[配置 Cashier 的 webhook 处理](#handling-stripe-webhooks)。

> [!WARNING]
> Stripe 建议用于存储 Stripe 标识符的任何列都应区分大小写。因此，使用 MySQL 时，您应确保 `stripe_id` 列的列排序规则（collation）设置为 `utf8_bin`。有关更多信息，请参阅 [Stripe 文档](https://stripe.com/docs/upgrades#what-changes-does-stripe-consider-to-be-backwards-compatible)。

<a name="configuration"></a>
## 配置

<a name="billable-model"></a>
### 可计费模型

在使用 Cashier 之前，请将 `Billable` trait 添加到您的可计费模型定义中。通常，这将是 `App\Models\User` 模型。该 trait 提供了各种方法，让您可以执行常见的计费任务，例如创建订阅、应用优惠券以及更新支付方式信息：

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

Cashier 假定您的可计费模型是 Laravel 随附的 `App\Models\User` 类。如果您希望更改，可以通过 `useCustomerModel` 方法指定不同的模型。该方法通常应在您的 `AppServiceProvider` 类的 `boot` 方法中调用：

```php
use App\Models\Cashier\User;
use Laravel\Cashier\Cashier;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useCustomerModel(User::class);
}
```

> [!WARNING]
> 如果您使用的模型不是 Laravel 提供的 `App\Models\User` 模型，则需要发布并修改提供的 [Cashier 迁移](#installation)，以匹配您的替代模型的表名。

<a name="api-keys"></a>
### API 密钥

接下来，您应在应用程序的 `.env` 文件中配置 Stripe API 密钥。您可以从 Stripe 控制面板获取 Stripe API 密钥：

```ini
STRIPE_KEY=your-stripe-key
STRIPE_SECRET=your-stripe-secret
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
```

> [!WARNING]
> 您应确保在应用程序的 `.env` 文件中定义了 `STRIPE_WEBHOOK_SECRET` 环境变量，因为该变量用于确保传入的 webhook 确实来自 Stripe。

<a name="currency-configuration"></a>
### 货币配置

Cashier 的默认货币是美元 (USD)。您可以通过在应用程序的 `.env` 文件中设置 `CASHIER_CURRENCY` 环境变量来更改默认货币：

```ini
CASHIER_CURRENCY=eur
```

除了配置 Cashier 的货币之外，您还可以指定一个区域设置（locale），用于在发票上格式化货币值以供显示。在内部，Cashier 使用 [PHP 的 `NumberFormatter` 类](https://www.php.net/manual/en/class.numberformatter.php)来设置货币区域设置：

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> 要使用 `en` 以外的区域设置，请确保您的服务器已安装并配置了 `ext-intl` PHP 扩展。

<a name="tax-configuration"></a>
### 税费配置

得益于 [Stripe Tax](https://stripe.com/tax)，可以为 Stripe 生成的所有发票自动计算税费。您可以在应用程序的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中调用 `calculateTaxes` 方法来启用自动计算税费：

```php
use Laravel\Cashier\Cashier;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::calculateTaxes();
}
```

一旦启用了税费计算，任何新订阅以及生成的任何一次性发票都将自动计算税费。

要使此功能正常工作，您客户的账单详细信息（例如客户的姓名、地址和税号）需要同步到 Stripe。您可以利用 Cashier 提供的[客户数据同步](#syncing-customer-data-with-stripe)和[税号](#tax-ids)方法来完成此操作。

<a name="logging"></a>
### 日志记录

Cashier 允许您指定在记录致命的 Stripe 错误时使用的日志通道。您可以通过在应用程序的 `.env` 文件中定义 `CASHIER_LOGGER` 环境变量来指定日志通道：

```ini
CASHIER_LOGGER=stack
```

对 Stripe 的 API 调用产生的异常将通过应用程序的默认日志通道记录。

<a name="using-custom-models"></a>
### 使用自定义模型

您可以自由地扩展 Cashier 内部使用的模型，方法是定义您自己的模型并继承相应的 Cashier 模型：

```php
use Laravel\Cashier\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

定义模型后，您可以通过 `Laravel\Cashier\Cashier` 类指示 Cashier 使用您的自定义模型。通常，您应在应用程序的 `App\Providers\AppServiceProvider` 类的 `boot` 方法中告知 Cashier 您的自定义模型：

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\SubscriptionItem;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useSubscriptionItemModel(SubscriptionItem::class);
}
```

<a name="quickstart"></a>
## 快速开始

<a name="quickstart-selling-products"></a>
### 销售产品

> [!NOTE]
> 在使用 Stripe Checkout 之前，您应该在 Stripe 仪表盘中定义具有固定价格的产品。此外，您还应[配置 Cashier 的 webhook 处理](#handling-stripe-webhooks)。

通过应用程序提供产品和订阅计费可能会令人望而生畏。但是，多亏了 Cashier 和 [Stripe Checkout](https://stripe.com/payments/checkout)，您可以轻松构建现代、稳健的支付集成。

要向客户收取非经常性的单次费用，我们将使用 Cashier 将客户引导至 Stripe Checkout，客户将在那里提供支付详细信息并确认购买。一旦通过 Checkout 完成支付，客户将被重定向到您在应用程序中选择的成功 URL：

```php
use Illuminate\Http\Request;

Route::get('/checkout', function (Request $request) {
    $stripePriceId = 'price_deluxe_album';

    $quantity = 1;

    return $request->user()->checkout([$stripePriceId => $quantity], [
        'success_url' => route('checkout-success'),
        'cancel_url' => route('checkout-cancel'),
    ]);
})->name('checkout');

Route::view('/checkout/success', 'checkout.success')->name('checkout-success');
Route::view('/checkout/cancel', 'checkout.cancel')->name('checkout-cancel');
```

如您在上例中所见，我们将使用 Cashier 提供的 `checkout` 方法，针对给定的“价格标识符”将客户重定向到 Stripe Checkout。使用 Stripe 时，“价格”指的是[为特定产品定义的价格](https://stripe.com/docs/products-prices/how-products-and-prices-work)。

如有必要，`checkout` 方法会自动在 Stripe 中创建客户，并将该 Stripe 客户记录连接到应用程序数据库中对应的用户。完成 checkout 会话后，客户将被重定向到一个专用的成功或取消页面，您可以在那里向客户显示一条信息消息。

<a name="providing-meta-data-to-stripe-checkout"></a>
#### 向 Stripe Checkout 提供元数据

销售产品时，通常通过您自己应用程序定义的 `Cart` 和 `Order` 模型来跟踪已完成的订单和已购买的产品。将客户重定向到 Stripe Checkout 以完成购买时，您可能需要提供现有的订单标识符，以便在客户被重定向回您的应用程序时，将已完成的购买与相应的订单关联起来。

为此，您可以向 `checkout` 方法提供一个 `metadata` 数组。假设当用户开始 checkout 流程时，我们的应用程序中会创建一个待处理的 `Order`。请记住，本示例中的 `Cart` 和 `Order` 模型仅用于说明，并非由 Cashier 提供。您可以根据自己应用程序的需求自由实现这些概念：

```php
use App\Models\Cart;
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/cart/{cart}/checkout', function (Request $request, Cart $cart) {
    $order = Order::create([
        'cart_id' => $cart->id,
        'price_ids' => $cart->price_ids,
        'status' => 'incomplete',
    ]);

    return $request->user()->checkout($order->price_ids, [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
        'metadata' => ['order_id' => $order->id],
    ]);
})->name('checkout');
```

如您在上例中所见，当用户开始 checkout 流程时，我们会将购物车 / 订单关联的所有 Stripe 价格标识符提供给 `checkout` 方法。当然，您的应用程序负责在客户添加商品时将这些项目与“购物车”或订单关联起来。我们还通过 `metadata` 数组将订单的 ID 提供给 Stripe Checkout 会话。最后，我们已将 `CHECKOUT_SESSION_ID` 模板变量添加到 Checkout 成功路由中。当 Stripe 将客户重定向回您的应用程序时，该模板变量将自动填充为 Checkout 会话 ID。

接下来，让我们构建 Checkout 成功路由。这是用户通过 Stripe Checkout 完成购买后将被重定向到的路由。在此路由中，我们可以检索 Stripe Checkout 会话 ID 和关联的 Stripe Checkout 实例，以便访问我们提供的元数据并相应地更新客户的订单：

```php
use App\Models\Order;
use Illuminate\Http\Request;
use Laravel\Cashier\Cashier;

Route::get('/checkout/success', function (Request $request) {
    $sessionId = $request->get('session_id');

    if ($sessionId === null) {
        return;
    }

    $session = Cashier::stripe()->checkout->sessions->retrieve($sessionId);

    if ($session->payment_status !== 'paid') {
        return;
    }

    $orderId = $session['metadata']['order_id'] ?? null;

    $order = Order::findOrFail($orderId);

    $order->update(['status' => 'completed']);

    return view('checkout-success', ['order' => $order]);
})->name('checkout-success');
```

请参阅 Stripe 的文档，了解有关 [Checkout 会话对象所包含的数据](https://stripe.com/docs/api/checkout/sessions/object)的更多信息。

<a name="quickstart-selling-subscriptions"></a>
### 销售订阅

> [!NOTE]
> 在使用 Stripe Checkout 之前，您应该在 Stripe 仪表盘中定义具有固定价格的产品。此外，您还应[配置 Cashier 的 webhook 处理](#handling-stripe-webhooks)。

通过应用程序提供产品和订阅计费可能会令人望而生畏。但是，多亏了 Cashier 和 [Stripe Checkout](https://stripe.com/payments/checkout)，您可以轻松构建现代、稳健的支付集成。

要了解如何使用 Cashier 和 Stripe Checkout 销售订阅，我们来看一个简单的场景：一个订阅服务提供基本的月度（`price_basic_monthly`）和年度（`price_basic_yearly`）计划。这两个价格可以在我们的 Stripe 仪表盘中归入一个“Basic”产品（`pro_basic`）。此外，我们的订阅服务可能还提供一个 Expert 计划，标识为 `pro_expert`。

首先，让我们了解客户如何订阅我们的服务。可以想象，客户可能会点击我们应用程序定价页面上 Basic 计划的“订阅”按钮。该按钮或链接应将用户引导到一个 Laravel 路由，该路由为所选计划创建 Stripe Checkout 会话：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_basic_monthly')
        ->trialDays(5)
        ->allowPromotionCodes()
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

如您在上例中所见，我们将把客户重定向到一个 Stripe Checkout 会话，使他们能够订阅我们的 Basic 计划。在成功结账或取消后，客户将被重定向回我们提供给 `checkout` 方法的 URL。为了了解他们的订阅何时真正开始（因为某些支付方式需要几秒钟来处理），我们还需要[配置 Cashier 的 webhook 处理](#handling-stripe-webhooks)。

现在客户可以开始订阅了，我们需要限制应用程序的某些部分，以便只有已订阅的用户才能访问它们。当然，我们始终可以通过 Cashier 的 `Billable` trait 提供的 `subscribed` 方法来确定用户当前的订阅状态：

```blade
@if ($user->subscribed())
    <p>You are subscribed.</p>
@endif
```

我们甚至可以轻松地确定用户是否订阅了特定的产品或价格：

```blade
@if ($user->subscribedToProduct('pro_basic'))
    <p>You are subscribed to our Basic product.</p>
@endif

@if ($user->subscribedToPrice('price_basic_monthly'))
    <p>You are subscribed to our monthly Basic plan.</p>
@endif
```

<a name="quickstart-building-a-subscribed-middleware"></a>
#### 构建已订阅中间件

为了方便，您可能希望创建一个[中间件](/docs/{{version}}/middleware)来判断传入请求是否来自已订阅的用户。定义此中间件后，您可以轻松地将其分配给路由，以阻止未订阅的用户访问该路由：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class Subscribed
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->user()?->subscribed()) {
            // Redirect user to billing page and ask them to subscribe...
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

定义中间件后，您可以将其分配给路由：

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### 允许客户管理其计费计划

当然，客户可能希望将其订阅计划更改为其他产品或“层级”。允许这一点的最简单方式是将客户引导至 Stripe 的[客户账单门户](https://stripe.com/docs/no-code/customer-portal)，它提供了一个托管的用户界面，允许客户下载发票、更新支付方式并更改订阅计划。

首先，在您的应用程序中定义一个链接或按钮，将用户引导到一个 Laravel 路由，我们将利用该路由来启动账单门户会话：

```blade
<a href="{{ route('billing') }}">
    Billing
</a>
```

接下来，让我们定义启动 Stripe 客户账单门户会话并将用户重定向到门户的路由。`redirectToBillingPortal` 方法接受用户在退出门户时应返回的 URL：

```php
use Illuminate\Http\Request;

Route::get('/billing', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('dashboard'));
})->middleware(['auth'])->name('billing');
```

> [!NOTE]
> 只要您已配置 Cashier 的 webhook 处理，Cashier 就会通过检查来自 Stripe 的传入 webhook，自动保持应用程序中与 Cashier 相关的数据库表同步。因此，例如，当用户通过 Stripe 的客户账单门户取消其订阅时，Cashier 将收到相应的 webhook，并在应用程序的数据库中将该订阅标记为“canceled”。

<a name="customers"></a>
## 客户

<a name="retrieving-customers"></a>
### 检索客户

您可以使用 `Cashier::findBillable` 方法通过客户的 Stripe ID 检索客户。该方法将返回可计费模型的一个实例：

```php
use Laravel\Cashier\Cashier;

$user = Cashier::findBillable($stripeId);
```

<a name="creating-customers"></a>
### 创建客户

有时，您可能希望创建一个 Stripe 客户而不开始订阅。您可以使用 `createAsStripeCustomer` 方法来完成：

```php
$stripeCustomer = $user->createAsStripeCustomer();
```

在 Stripe 中创建客户后，您可以在以后开始订阅。您可以提供一个可选的 `$options` 数组，以传入 [Stripe API 支持的任何其他客户创建参数](https://stripe.com/docs/api/customers/create)：

```php
$stripeCustomer = $user->createAsStripeCustomer($options);
```

如果您想返回可计费模型的 Stripe 客户对象，可以使用 `asStripeCustomer` 方法：

```php
$stripeCustomer = $user->asStripeCustomer();
```

如果您想检索给定可计费模型的 Stripe 客户对象，但不确定该可计费模型是否已经是 Stripe 中的客户，可以使用 `createOrGetStripeCustomer` 方法。如果尚不存在，该方法将在 Stripe 中创建一个新客户：

```php
$stripeCustomer = $user->createOrGetStripeCustomer();
```

<a name="updating-customers"></a>
### 更新客户

有时，您可能希望直接用其他信息更新 Stripe 客户。您可以使用 `updateStripeCustomer` 方法完成此操作。该方法接受一个 [Stripe API 支持的客户更新选项](https://stripe.com/docs/api/customers/update)数组：

```php
$stripeCustomer = $user->updateStripeCustomer($options);
```

<a name="balances"></a>
### 余额

Stripe 允许您为客户的“余额”存入贷方或借记。之后，该余额将在新发票中作为贷方或借记。要检查客户的总余额，您可以使用可计费模型上可用的 `balance` 方法。`balance` 方法将返回以客户货币表示的余额的格式化字符串：

```php
$balance = $user->balance();
```

要为客户的余额存入贷方，您可以向 `creditBalance` 方法提供一个值。如有需要，您还可以提供一个描述：

```php
$user->creditBalance(500, 'Premium customer top-up.');
```

向 `debitBalance` 方法提供一个值将对客户的余额进行借记：

```php
$user->debitBalance(300, 'Bad usage penalty.');
```

`applyBalance` 方法将为客户创建新的客户余额交易。您可以使用 `balanceTransactions` 方法检索这些交易记录，这在为客户提供贷方和借记记录以供查看时可能很有用：

```php
// Retrieve all transactions...
$transactions = $user->balanceTransactions();

foreach ($transactions as $transaction) {
    // Transaction amount...
    $amount = $transaction->amount(); // $2.31

    // Retrieve the related invoice when available...
    $invoice = $transaction->invoice();
}
```

<a name="tax-ids"></a>
### 税号

Cashier 提供了一种简单的方法来管理客户的税号。例如，`taxIds` 方法可用于以集合形式检索分配给客户的所有[税号](https://stripe.com/docs/api/customer_tax_ids/object)：

```php
$taxIds = $user->taxIds();
```

您还可以通过标识符检索客户的特定税号：

```php
$taxId = $user->findTaxId('txi_belgium');
```

您可以通过向 `createTaxId` 方法提供有效的[类型](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-type)和值来创建新的税号：

```php
$taxId = $user->createTaxId('eu_vat', 'BE0123456789');
```

`createTaxId` 方法会立即将 VAT ID 添加到客户的账户。[VAT ID 的验证也由 Stripe 完成](https://stripe.com/docs/invoicing/customer/tax-ids#validation)；但这是一个异步过程。您可以通过订阅 `customer.tax_id.updated` webhook 事件并检查 [VAT ID 的 `verification` 参数](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-verification)来获得验证更新通知。有关处理 webhook 的更多信息，请查阅[定义 webhook 处理器的文档](#handling-stripe-webhooks)。

您可以使用 `deleteTaxId` 方法删除税号：

```php
$user->deleteTaxId('txi_belgium');
```

<a name="syncing-customer-data-with-stripe"></a>
### 将客户数据与 Stripe 同步

通常，当您应用程序的用户更新其姓名、电子邮件地址或 Stripe 也存储的其他信息时，您应该将这些更新告知 Stripe。这样做后，Stripe 存储的信息副本将与您的应用程序保持同步。

为了实现自动化，您可以在可计费模型上定义一个事件监听器，以响应模型的 `updated` 事件。然后，在事件监听器中，您可以调用模型上的 `syncStripeCustomerDetails` 方法：

```php
use App\Models\User;
use function Illuminate\Events\queueable;

/**
 * The "booted" method of the model.
 */
protected static function booted(): void
{
    static::updated(queueable(function (User $customer) {
        if ($customer->hasStripeId()) {
            $customer->syncStripeCustomerDetails();
        }
    }));
}
```

现在，每当您的客户模型更新时，其信息都会与 Stripe 同步。为了方便，Cashier 会在最初创建客户时自动将客户信息与 Stripe 同步。

您可以通过覆盖 Cashier 提供的各种方法来自定义用于将客户信息同步到 Stripe 的列。例如，您可以覆盖 `stripeName` 方法，以自定义在 Cashier 将客户信息同步到 Stripe 时应被视为客户“姓名”的属性：

```php
/**
 * Get the customer name that should be synced to Stripe.
 */
public function stripeName(): string|null
{
    return $this->company_name;
}
```

同样，您可以覆盖 `stripeEmail`、`stripePhone`（最多 20 个字符）、`stripeAddress` 和 `stripePreferredLocales` 方法。在[更新 Stripe 客户对象](https://stripe.com/docs/api/customers/update)时，这些方法会将信息同步到相应的客户参数。如果您希望对客户信息同步过程拥有完全控制权，可以覆盖 `syncStripeCustomerDetails` 方法。

<a name="billing-portal"></a>
### 账单门户

Stripe 提供了[一种设置账单门户的简便方法](https://stripe.com/docs/billing/subscriptions/customer-portal)，以便您的客户可以管理其订阅、支付方式并查看其账单历史记录。您可以从控制器或路由调用可计费模型上的 `redirectToBillingPortal` 方法，将用户重定向到账单门户：

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal();
});
```

默认情况下，当用户完成订阅管理后，他们可以通过 Stripe 账单门户中的链接返回到您应用程序的 `home` 路由。您可以将 URL 作为参数传递给 `redirectToBillingPortal` 方法，以提供用户应返回的自定义 URL：

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('billing'));
});
```

如果您希望生成账单门户的 URL 而不生成 HTTP 重定向响应，可以调用 `billingPortalUrl` 方法：

```php
$url = $request->user()->billingPortalUrl(route('billing'));
```

<a name="payment-methods"></a>
## 支付方式

<a name="storing-payment-methods"></a>
### 存储支付方式

为了使用 Stripe 创建订阅或执行“一次性”收费，您的应用程序需要安全地从客户那里收集支付详细信息。完成此操作的方法取决于您是计划存储支付方式以供将来订阅还是立即处理单次收费，因此我们将在下面分别介绍这两种情况。

Stripe 的 [Payment Element](https://stripe.com/docs/payments/payment-element) 可用于支持多种支付方式，例如银行卡、Apple Pay、Google Pay 和 iDEAL。

<a name="payment-element-for-subscriptions"></a>
#### 用于订阅的 Payment Element

首先，创建一个 Setup Intent 并将其传递到您的视图：

```php
return view('subscribe', [
    'intent' => $user->createSetupIntent()
]);
```

使用 Setup Intent 的 `client_secret` 挂载 Payment Element：

```html
<div id="payment-element"></div>
<button id="submit">Subscribe</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $intent->client_secret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmSetup({
            elements,
            confirmParams: {
                return_url: '{{ route("subscription.complete") }}',
            },
        });

        if (error) {
            // Display "error.message" to the user...
        }
    });
</script>
```

在 Stripe 重定向到您的 `return_url` 后，`setup_intent` ID 将作为查询字符串参数可用。您可以使用此值来检索支付方式并创建订阅：

```php
use Illuminate\Http\Request;

Route::get('/subscription/complete', function (Request $request) {
    $setupIntent = $request->user()->findSetupIntent(
        $request->setup_intent
    );

    $paymentMethod = $setupIntent->payment_method;

    $request->user()
        ->newSubscription('default', 'price_xxx')
        ->create($paymentMethod);

    return redirect('/dashboard');
})->name('subscription.complete');
```

如果您使用 Payment Element 来更新客户的默认支付方式而不是创建订阅，可以将支付方式标识符传递给 [`updateDefaultPaymentMethod`](#updating-the-default-payment-method) 方法。

<a name="payment-element-for-single-charges"></a>
#### 用于单次收费的 Payment Element

对于一次性支付，使用 Cashier 的 `pay` 方法创建一个 Payment Intent。通常，您应将 Payment Intent ID 存储在应用程序对应的订单上，以便在 Stripe 将客户重定向回您的应用程序后可以检索该订单。以下示例假设您的应用程序有一个 `Order` 模型，包含 `user_id`、`amount`、`status` 和 `stripe_payment_intent_id` 列：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $amount = 1000;

    $payment = $request->user()->pay($amount);

    $order = Order::create([
        'user_id' => $request->user()->id,
        'amount' => $amount,
        'status' => 'pending',
        'stripe_payment_intent_id' => $payment->id,
    ]);

    return view('checkout', [
        'clientSecret' => $payment->client_secret,
        'order' => $order,
    ]);
});
```

然后，挂载 Payment Element 并确认支付：

```html
<div id="payment-element"></div>
<button id="submit">Pay Now</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $clientSecret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmPayment({
            elements,
            confirmParams: {
                return_url: '{{ route("payment.complete") }}',
            },
        });

        if (error) {
            // Display "error.message" to the user...
        }
    });
</script>
```

重定向后，您可以使用 `payment_intent` 查询字符串参数来检索相应的订单和 Payment Intent。在履行订单之前，您应验证该订单属于已认证的客户，并且 Payment Intent 属于已认证的客户且已成功：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/payment/complete', function (Request $request) {
    $order = Order::where('user_id', $request->user()->id)
        ->where('stripe_payment_intent_id', $request->payment_intent)
        ->firstOrFail();

    $paymentIntent = $request->user()
        ->stripe()
        ->paymentIntents
        ->retrieve($request->payment_intent);

    if ($paymentIntent->customer === $request->user()->stripe_id &&
        $paymentIntent->status === 'succeeded') {
        $order->update(['status' => 'paid']);

        // Fulfill the order...
    }

    return redirect('/dashboard');
})->name('payment.complete');
```

<a name="retrieving-payment-methods"></a>
### 检索支付方式

可计费模型实例上的 `paymentMethods` 方法返回 `Laravel\Cashier\PaymentMethod` 实例的集合：

```php
$paymentMethods = $user->paymentMethods();
```

默认情况下，该方法将返回所有类型的支付方式。要检索特定类型的支付方式，您可以将 `type` 作为参数传递给该方法：

```php
$paymentMethods = $user->paymentMethods('sepa_debit');
```

要检索客户的默认支付方式，可以使用 `defaultPaymentMethod` 方法：

```php
$paymentMethod = $user->defaultPaymentMethod();
```

您可以使用 `findPaymentMethod` 方法检索附加到可计费模型的特定支付方式：

```php
$paymentMethod = $user->findPaymentMethod($paymentMethodId);
```

<a name="payment-method-presence"></a>
### 支付方式是否存在

要判断可计费模型的账户上是否附加了默认支付方式，请调用 `hasDefaultPaymentMethod` 方法：

```php
if ($user->hasDefaultPaymentMethod()) {
    // ...
}
```

您可以使用 `hasPaymentMethod` 方法判断可计费模型的账户上是否至少附加了一种支付方式：

```php
if ($user->hasPaymentMethod()) {
    // ...
}
```

该方法将判断可计费模型是否存在任何支付方式。要判断该模型是否存在特定类型的支付方式，您可以将 `type` 作为参数传递给该方法：

```php
if ($user->hasPaymentMethod('sepa_debit')) {
    // ...
}
```

<a name="updating-the-default-payment-method"></a>
### 更新默认支付方式

`updateDefaultPaymentMethod` 方法可用于更新客户的默认支付方式信息。该方法接受 Stripe 支付方式标识符，并将新的支付方式指定为默认的计费支付方式：

```php
$user->updateDefaultPaymentMethod($paymentMethod);
```

要将您的默认支付方式信息与 Stripe 中客户的默认支付方式信息同步，您可以使用 `updateDefaultPaymentMethodFromStripe` 方法：

```php
$user->updateDefaultPaymentMethodFromStripe();
```

> [!WARNING]
> 客户的默认支付方式只能用于开具发票和创建新订阅。由于 Stripe 的限制，它不能用于单次收费。

<a name="adding-payment-methods"></a>
### 添加支付方式

要添加新的支付方式，您可以调用可计费模型上的 `addPaymentMethod` 方法，并传入支付方式标识符：

```php
$user->addPaymentMethod($paymentMethod);
```

> [!NOTE]
> 要了解如何检索支付方式标识符，请查阅[支付方式存储文档](#storing-payment-methods)。

<a name="deleting-payment-methods"></a>
### 删除支付方式

要删除支付方式，您可以调用要删除的 `Laravel\Cashier\PaymentMethod` 实例上的 `delete` 方法：

```php
$paymentMethod->delete();
```

`deletePaymentMethod` 方法将从可计费模型中删除特定的支付方式：

```php
$user->deletePaymentMethod('pm_visa');
```

`deletePaymentMethods` 方法将删除可计费模型的所有支付方式信息：

```php
$user->deletePaymentMethods();
```

默认情况下，该方法将删除所有类型的支付方式。要删除特定类型的支付方式，您可以将 `type` 作为参数传递给该方法：

```php
$user->deletePaymentMethods('sepa_debit');
```

> [!WARNING]
> 如果用户有活跃的订阅，您的应用程序不应允许他们删除其默认支付方式。

<a name="subscriptions"></a>
## 订阅

订阅提供了一种为客户设置定期付款的方式。由 Cashier 管理的 Stripe 订阅支持多个订阅价格、订阅数量、试用等。

<a name="creating-subscriptions"></a>
### 创建订阅

要创建订阅，首先检索可计费模型的一个实例，通常将是 `App\Models\User` 的实例。检索到模型实例后，您可以使用 `newSubscription` 方法创建模型的订阅：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription(
        'default', 'price_monthly'
    )->create($request->paymentMethodId);

    // ...
});
```

传递给 `newSubscription` 方法的第一个参数应为订阅的内部类型。如果您的应用程序仅提供单个订阅，您可能将其称为 `default` 或 `primary`。此订阅类型仅供应用程序内部使用，不应向用户显示。此外，它不应包含空格，并且在创建订阅后绝不应更改。第二个参数是用户要订阅的特定价格。该值应与 Stripe 中价格的标识符相对应。

`create` 方法接受 [Stripe 支付方式标识符](#storing-payment-methods) 或 Stripe `PaymentMethod` 对象，它将开始订阅，并使用可计费模型的 Stripe 客户 ID 和其他相关账单信息更新您的数据库。

> [!WARNING]
> 将支付方式标识符直接传递给 `create` 订阅方法也会自动将其添加到用户存储的支付方式中。

<a name="collecting-recurring-payments-via-invoice-emails"></a>
#### 通过发票电子邮件收取定期付款

您可以指示 Stripe 在每次客户的定期付款到期时向客户发送发票电子邮件，而不是自动收取客户的定期付款。然后，客户在收到发票后可以手动支付。通过发票收取定期付款时，客户无需预先提供支付方式：

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice();
```

客户在订阅被取消之前支付发票的时间长度由 `days_until_due` 选项决定。默认情况下为 30 天；但是，如果您愿意，可以为该选项提供特定值：

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice([], [
    'days_until_due' => 30
]);
```

<a name="subscription-quantities"></a>
#### 数量

如果您希望在创建订阅时为价格设置特定的[数量](https://stripe.com/docs/billing/subscriptions/quantities)，应在创建订阅之前在订阅构建器上调用 `quantity` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->quantity(5)
    ->create($paymentMethod);
```

<a name="additional-details"></a>
#### 附加详细信息

如果您想指定 Stripe 支持的额外[客户](https://stripe.com/docs/api/customers/create)或[订阅](https://stripe.com/docs/api/subscriptions/create)选项，可以将它们作为第二个和第三个参数传递给 `create` 方法：

```php
$user->newSubscription('default', 'price_monthly')->create($paymentMethod, [
    'email' => $email,
], [
    'metadata' => ['note' => 'Some extra information.'],
]);
```

<a name="coupons"></a>
#### 优惠券

如果您希望在创建订阅时应用优惠券，可以使用 `withCoupon` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->withCoupon('code')
    ->create($paymentMethod);
```

或者，如果您想应用 [Stripe 促销代码](https://stripe.com/docs/billing/subscriptions/discounts/codes)，可以使用 `withPromotionCode` 方法：

```php
$user->newSubscription('default', 'price_monthly')
    ->withPromotionCode('promo_code_id')
    ->create($paymentMethod);
```

给定的促销代码 ID 应是分配给该促销代码的 Stripe API ID，而不是面向客户的促销代码。如果您需要根据给定的面向客户的促销代码查找促销代码 ID，可以使用 `findPromotionCode` 方法：

```php
// Find a promotion code ID by its customer facing code...
$promotionCode = $user->findPromotionCode('SUMMERSALE');

// Find an active promotion code ID by its customer facing code...
$promotionCode = $user->findActivePromotionCode('SUMMERSALE');
```

在上例中，返回的 `$promotionCode` 对象是 `Laravel\Cashier\PromotionCode` 的实例。此类装饰一个底层的 `Stripe\PromotionCode` 对象。您可以通过调用 `coupon` 方法检索与促销代码相关的优惠券：

```php
$coupon = $user->findPromotionCode('SUMMERSALE')->coupon();
```

优惠券实例允许您确定折扣金额，以及优惠券表示固定折扣还是百分比折扣：

```php
if ($coupon->isPercentage()) {
    return $coupon->percentOff().'%'; // 21.5%
} else {
    return $coupon->amountOff(); // $5.99
}
```

您还可以检索当前应用于客户或订阅的折扣：

```php
$discount = $billable->discount();

$discount = $subscription->discount();
```

返回的 `Laravel\Cashier\Discount` 实例装饰一个底层的 `Stripe\Discount` 对象实例。您可以通过调用 `coupon` 方法检索与此折扣相关的优惠券：

```php
$coupon = $subscription->discount()->coupon();
```

如果您想为应用新的优惠券或促销代码到客户或订阅，可以通过 `applyCoupon` 或 `applyPromotionCode` 方法来实现：

```php
$billable->applyCoupon('coupon_id');
$billable->applyPromotionCode('promotion_code_id');

$subscription->applyCoupon('coupon_id');
$subscription->applyPromotionCode('promotion_code_id');
```

请记住，您应使用分配给促销代码的 Stripe API ID，而不是面向客户的促销代码。在任意给定时间，只能向客户或订阅应用一个优惠券或促销代码。

有关此主题的更多信息，请查阅 Stripe 关于[优惠券](https://stripe.com/docs/billing/subscriptions/coupons)和[促销代码](https://stripe.com/docs/billing/subscriptions/coupons/codes)的文档。

<a name="adding-subscriptions"></a>
#### 添加订阅

如果您想为已有默认支付方式的客户添加订阅，可以在订阅构建器上调用 `add` 方法：

```php
use App\Models\User;

$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->add();
```

<a name="creating-subscriptions-from-the-stripe-dashboard"></a>
#### 从 Stripe 仪表盘创建订阅

您也可以直接从 Stripe 仪表盘创建订阅。这样做时，Cashier 将同步新添加的订阅并为其分配 `default` 类型。要自定义分配给从仪表盘创建的订阅的订阅类型，请[定义 webhook 事件处理器](#defining-webhook-event-handlers)。

此外，您只能通过 Stripe 仪表盘创建一种类型的订阅。如果您的应用程序提供使用不同类型的多个订阅，则只能通过 Stripe 仪表盘添加一种类型的订阅。

最后，您应始终确保为应用程序提供的每种订阅类型只添加一个活跃的订阅。如果客户有两个 `default` 订阅，即使两者都会同步到您的应用程序数据库，Cashier 也只会使用最近添加的订阅。

<a name="checking-subscription-status"></a>
### 检查订阅状态

一旦客户订阅了您的应用程序，您就可以使用各种便捷方法轻松检查他们的订阅状态。首先，如果客户有活跃的订阅，`subscribed` 方法返回 `true`，即使该订阅当前处于试用期内。`subscribed` 方法接受订阅类型作为第一个参数：

```php
if ($user->subscribed('default')) {
    // ...
}
```

`subscribed` 方法也非常适合用作[路由中间件](/docs/{{version}}/middleware)，让您可以根据用户的订阅状态过滤对路由和控制器的访问：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsSubscribed
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->subscribed('default')) {
            // This user is not a paying customer...
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

如果您想判断用户是否仍处于试用期内，可以使用 `onTrial` 方法。该方法可用于判断是否应向用户显示其仍在试用期内的警告：

```php
if ($user->subscription('default')->onTrial()) {
    // ...
}
```

`subscribedToProduct` 方法可用于根据给定的 Stripe 产品标识符判断用户是否订阅了给定的产品。在 Stripe 中，产品是价格的集合。在本例中，我们将判断用户的 `default` 订阅是否正在订阅应用程序的“premium”产品。给定的 Stripe 产品标识符应与您在 Stripe 仪表盘中产品的标识符之一相对应：

```php
if ($user->subscribedToProduct('prod_premium', 'default')) {
    // ...
}
```

通过向 `subscribedToProduct` 方法传递数组，您可以判断用户的 `default` 订阅是否正在订阅应用程序的“basic”或“premium”产品：

```php
if ($user->subscribedToProduct(['prod_basic', 'prod_premium'], 'default')) {
    // ...
}
```

`subscribedToPrice` 方法可用于判断客户的订阅是否与给定的价格 ID 相对应：

```php
if ($user->subscribedToPrice('price_basic_monthly', 'default')) {
    // ...
}
```

`recurring` 方法可用于判断用户当前是否已订阅且不再处于试用期内：

```php
if ($user->subscription('default')->recurring()) {
    // ...
}
```

> [!WARNING]
> 如果用户有两个相同类型的订阅，`subscription` 方法将始终返回最近的订阅。例如，用户可能有两条类型为 `default` 的订阅记录；但是，其中一个订阅可能是旧的、已过期的订阅，而另一个是当前活跃的订阅。最近订阅将始终被返回，而较早的订阅则保留在数据库中以供历史审查。

<a name="cancelled-subscription-status"></a>
#### 已取消订阅状态

要判断用户曾经是活跃订阅者但已经取消了订阅，可以使用 `canceled` 方法：

```php
if ($user->subscription('default')->canceled()) {
    // ...
}
```

您还可以判断用户是否已取消订阅，但在订阅完全过期之前仍处于“宽限期”。例如，如果用户在 3 月 5 日取消了一个原定于 3 月 10 日到期的订阅，则该用户在 3 月 10 日之前都处于“宽限期”。请注意，在此时间内 `subscribed` 方法仍返回 `true`：

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

要判断用户是否已取消订阅且不再处于“宽限期”，可以使用 `ended` 方法：

```php
if ($user->subscription('default')->ended()) {
    // ...
}
```

<a name="incomplete-and-past-due-status"></a>
#### 未完成和逾期状态

如果订阅在创建后需要二次支付操作，该订阅将被标记为 `incomplete`。订阅状态存储在 Cashier 的 `subscriptions` 数据库表的 `stripe_status` 列中。

同样，如果在切换价格时需要二次支付操作，订阅将被标记为 `past_due`。当您的订阅处于这两种状态之一时，在客户确认支付之前，它不会处于活跃状态。可以使用可计费模型或订阅实例上的 `hasIncompletePayment` 方法来判断订阅是否有未完成的支付：

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

当订阅有未完成的支付时，您应将用户引导到 Cashier 的支付确认页面，并传入 `latestPayment` 标识符。您可以使用订阅实例上可用的 `latestPayment` 方法检索该标识符：

```html
<a href="{{ route('cashier.payment', $subscription->latestPayment()->id) }}">
    Please confirm your payment.
</a>
```

如果您希望订阅在处于 `past_due` 或 `incomplete` 状态时仍被视为活跃，可以使用 Cashier 提供的 `keepPastDueSubscriptionsActive` 和 `keepIncompleteSubscriptionsActive` 方法。通常，这些方法应在您的 `App\Providers\AppServiceProvider` 的 `register` 方法中调用：

```php
use Laravel\Cashier\Cashier;

/**
 * Register any application services.
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
    Cashier::keepIncompleteSubscriptionsActive();
}
```

> [!WARNING]
> 当订阅处于 `incomplete` 状态时，在支付被确认之前无法更改。因此，当订阅处于 `incomplete` 状态时，`swap` 和 `updateQuantity` 方法将抛出异常。

<a name="subscription-scopes"></a>
#### 订阅作用域

大多数订阅状态也可以作为查询作用域使用，以便您可以轻松地在数据库中查询处于给定状态的订阅：

```php
// Get all active subscriptions...
$subscriptions = Subscription::query()->active()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

下面提供了可用作用域的完整列表：

```php
Subscription::query()->active();
Subscription::query()->canceled();
Subscription::query()->ended();
Subscription::query()->incomplete();
Subscription::query()->notCanceled();
Subscription::query()->notOnGracePeriod();
Subscription::query()->notOnTrial();
Subscription::query()->onGracePeriod();
Subscription::query()->onTrial();
Subscription::query()->pastDue();
Subscription::query()->recurring();
```

<a name="changing-prices"></a>
### 更改价格

客户订阅您的应用程序后，他们有时可能希望更改为新的订阅价格。要将客户切换到新价格，请将 Stripe 价格的标识符传递给 `swap` 方法。切换价格时，假定用户希望在之前已取消的情况下重新激活其订阅。给定的价格标识符应与 Stripe 仪表盘中可用的 Stripe 价格标识符相对应：

```php
use App\Models\User;

$user = App\Models\User::find(1);

$user->subscription('default')->swap('price_yearly');
```

如果客户正在试用，试用期将保持不变。此外，如果订阅存在“数量”，该数量也将保持不变。

如果您想切换价格并取消客户当前所处的任何试用期，可以调用 `skipTrial` 方法：

```php
$user->subscription('default')
    ->skipTrial()
    ->swap('price_yearly');
```

如果您想切换价格并立即向客户开具发票，而不是等待下一个计费周期，可以使用 `swapAndInvoice` 方法：

```php
$user = User::find(1);

$user->subscription('default')->swapAndInvoice('price_yearly');
```

<a name="prorations"></a>
#### 按比例计费

默认情况下，Stripe 在价格之间切换时按比例计费。`noProrate` 方法可用于更新订阅的价格而不按比例计费：

```php
$user->subscription('default')->noProrate()->swap('price_yearly');
```

有关订阅按比例计费的更多信息，请查阅 [Stripe 文档](https://stripe.com/docs/billing/subscriptions/prorations)。

> [!WARNING]
> 在 `swapAndInvoice` 方法之前执行 `noProrate` 方法不会对按比例计费产生任何影响。始终会开具发票。

<a name="subscription-quantity"></a>
### 订阅数量

有时订阅会受到“数量”的影响。例如，一个项目管理应用程序可能每月每个项目收费 $10。您可以使用 `incrementQuantity` 和 `decrementQuantity` 方法轻松增加或减少您的订阅数量：

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->incrementQuantity();

// Add five to the subscription's current quantity...
$user->subscription('default')->incrementQuantity(5);

$user->subscription('default')->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription('default')->decrementQuantity(5);
```

或者，您可以使用 `updateQuantity` 方法设置特定数量：

```php
$user->subscription('default')->updateQuantity(10);
```

`noProrate` 方法可用于更新订阅的数量而不按比例计费：

```php
$user->subscription('default')->noProrate()->updateQuantity(10);
```

有关订阅数量的更多信息，请查阅 [Stripe 文档](https://stripe.com/docs/subscriptions/quantities)。

<a name="quantities-for-subscription-with-multiple-products"></a>
#### 包含多个产品的订阅的数量

如果您的订阅是[包含多个产品的订阅](#subscriptions-with-multiple-products)，应将您希望增加或减少数量的价格的 ID 作为第二个参数传递给增加 / 减少方法：

```php
$user->subscription('default')->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### 包含多个产品的订阅

[包含多个产品的订阅](https://stripe.com/docs/billing/subscriptions/multiple-products)允许您将多个计费产品分配给单个订阅。例如，假设您正在构建一个客户服务“帮助台”应用程序，其基础订阅价格为每月 $10，但提供每月额外 $15 的实时聊天附加产品。包含多个产品的订阅的信息存储在 Cashier 的 `subscription_items` 数据库表中。

您可以通过将价格数组作为第二个参数传递给 `newSubscription` 方法，为给定订阅指定多个产品：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', [
        'price_monthly',
        'price_chat',
    ])->create($request->paymentMethodId);

    // ...
});
```

在上例中，客户将有两个价格附加到其 `default` 订阅。这两个价格将分别在各自的计费间隔计费。如有必要，您可以使用 `quantity` 方法为每个价格指定特定数量：

```php
$user = User::find(1);

$user->newSubscription('default', ['price_monthly', 'price_chat'])
    ->quantity(5, 'price_chat')
    ->create($paymentMethod);
```

如果您想向现有订阅添加另一个价格，可以调用订阅的 `addPrice` 方法：

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat');
```

上例将添加新价格，客户将在下一个计费周期为其计费。如果您想立即向客户收费，可以使用 `addPriceAndInvoice` 方法：

```php
$user->subscription('default')->addPriceAndInvoice('price_chat');
```

如果您想添加具有特定数量的价格，可以将数量作为 `addPrice` 或 `addPriceAndInvoice` 方法的第二个参数传递：

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat', 5);
```

您可以使用 `removePrice` 方法从订阅中移除价格：

```php
$user->subscription('default')->removePrice('price_chat');
```

> [!WARNING]
> 您不能移除订阅上的最后一个价格。相反，您应直接取消该订阅。

<a name="swapping-prices"></a>
#### 切换价格

您也可以更改附加到包含多个产品的订阅的价格。例如，假设客户有一个 `price_basic` 订阅和一个 `price_chat` 附加产品，您想将客户从 `price_basic` 升级到 `price_pro` 价格：

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->swap(['price_pro', 'price_chat']);
```

执行上例时，底层带有 `price_basic` 的订阅项将被删除，而带有 `price_chat` 的订阅项将被保留。此外，将为 `price_pro` 创建一个新的订阅项。

您还可以通过向 `swap` 方法传递键 / 值对数组来指定订阅项选项。例如，您可能需要指定订阅价格数量：

```php
$user = User::find(1);

$user->subscription('default')->swap([
    'price_pro' => ['quantity' => 5],
    'price_chat'
]);
```

如果您想切换订阅上的单个价格，可以使用订阅项本身的 `swap` 方法。如果您希望保留订阅其他价格上所有现有的元数据，此方法特别有用：

```php
$user = User::find(1);

$user->subscription('default')
    ->findItemOrFail('price_basic')
    ->swap('price_pro');
```

<a name="proration"></a>
#### 按比例计费

默认情况下，Stripe 在向包含多个产品的订阅添加或移除价格时将按比例计费。如果您想在不按比例计费的情况下进行价格调整，应将 `noProrate` 方法链式调用到您的价格操作上：

```php
$user->subscription('default')->noProrate()->removePrice('price_chat');
```

<a name="swapping-quantities"></a>
#### 数量

如果您想更新各个订阅价格的数量，可以通过将价格的 ID 作为额外参数传递给方法来使用[现有的数量方法](#subscription-quantity)：

```php
$user = User::find(1);

$user->subscription('default')->incrementQuantity(5, 'price_chat');

$user->subscription('default')->decrementQuantity(3, 'price_chat');

$user->subscription('default')->updateQuantity(10, 'price_chat');
```

> [!WARNING]
> 当订阅有多个价格时，`Subscription` 模型上的 `stripe_price` 和 `quantity` 属性将为 `null`。要访问各个价格属性，您应使用 `Subscription` 模型上可用的 `items` 关系。

<a name="subscription-items"></a>
#### 订阅项

当订阅有多个价格时，它会有多个订阅“项”存储在您数据库的 `subscription_items` 表中。您可以通过订阅上的 `items` 关系访问这些项：

```php
use App\Models\User;

$user = User::find(1);

$subscriptionItem = $user->subscription('default')->items->first();

// Retrieve the Stripe price and quantity for a specific item...
$stripePrice = $subscriptionItem->stripe_price;
$quantity = $subscriptionItem->quantity;
```

您也可以使用 `findItemOrFail` 方法检索特定价格：

```php
$user = User::find(1);

$subscriptionItem = $user->subscription('default')->findItemOrFail('price_chat');
```

<a name="multiple-subscriptions"></a>
### 多个订阅

Stripe 允许您的客户同时拥有多个订阅。例如，您可能经营一家健身房，提供游泳订阅和举重订阅，每个订阅可能有不同的定价。当然，客户应该能够订阅其中一个或两个计划。

当您的应用程序创建订阅时，您可以向 `newSubscription` 方法提供订阅的类型。该类型可以是任何表示用户正在发起的订阅类型的字符串：

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $request->user()->newSubscription('swimming')
        ->price('price_swimming_monthly')
        ->create($request->paymentMethodId);

    // ...
});
```

在此示例中，我们为客户发起了一个月度游泳订阅。但是，他们可能希望在以后切换到年度订阅。在调整客户的订阅时，我们可以简单地切换 `swimming` 订阅上的价格：

```php
$user->subscription('swimming')->swap('price_swimming_yearly');
```

当然，您也可以完全取消该订阅：

```php
$user->subscription('swimming')->cancel();
```

<a name="usage-based-billing"></a>
### 基于用量的计费

[基于用量的计费](https://stripe.com/docs/billing/subscriptions/metered-billing)允许您根据客户在计费周期内的产品用量，向客户收费。例如，您可以根据客户每月发送的短信或电子邮件数量向客户收费。

要开始使用基于用量的计费，您首先需要在 Stripe 仪表盘中创建一个具有[基于用量的计费模型](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide)和[计量器](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage#configure-meter)的新产品。创建计量器后，存储关联的事件名称和计量器 ID，您将需要这些信息来报告和检索用量。然后，使用 `meteredPrice` 方法将计量价格 ID 添加到客户订阅：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default')
        ->meteredPrice('price_metered')
        ->create($request->paymentMethodId);

    // ...
});
```

您也可以通过 [Stripe Checkout](#checkout) 开始计量订阅：

```php
$checkout = Auth::user()
    ->newSubscription('default', [])
    ->meteredPrice('price_metered')
    ->checkout();

return view('your-checkout-view', [
    'checkout' => $checkout,
]);
```

<a name="reporting-usage"></a>
#### 报告用量

当您的客户使用您的应用程序时，您将向 Stripe 报告他们的用量，以便准确计费。要报告计量事件的用量，您可以使用 `Billable` 模型上的 `reportMeterEvent` 方法：

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent');
```

默认情况下，会向计费周期添加一个值为 1 的“用量数量”。或者，您可以传递特定的“用量”数量，以添加到客户在该计费周期的用量中：

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent', quantity: 15);
```

要检索客户针对某个计量器的事件摘要，可以使用 `Billable` 实例的 `meterEventSummaries` 方法：

```php
$user = User::find(1);

$meterUsage = $user->meterEventSummaries($meterId);

$meterUsage->first()->aggregated_value; // 10
```

有关计量事件摘要的更多信息，请参阅 Stripe 的[计量事件摘要对象文档](https://docs.stripe.com/api/billing/meter-event_summary/object)。

要[列出所有计量器](https://docs.stripe.com/api/billing/meter/list)，可以使用 `Billable` 实例的 `meters` 方法：

```php
$user = User::find(1);

$user->meters();
```

<a name="subscription-taxes"></a>
### 订阅税费

> [!NOTE]
> 无需手动计算税率，您可以[使用 Stripe Tax 自动计算税费](#tax-configuration)

要指定用户在订阅上支付的税率，您应在可计费模型上实现 `taxRates` 方法，并返回一个包含 Stripe 税率 ID 的数组。您可以在[您的 Stripe 仪表盘](https://dashboard.stripe.com/test/tax-rates)中定义这些税率：

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<int, string>
 */
public function taxRates(): array
{
    return ['txr_id'];
}
```

`taxRates` 方法使您能够根据每个客户应用税率，这对于跨越多个国家和税率的用户群可能很有帮助。

如果您提供包含多个产品的订阅，可以通过在可计费模型上实现 `priceTaxRates` 方法为每个价格定义不同的税率：

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<string, array<int, string>>
 */
public function priceTaxRates(): array
{
    return [
        'price_monthly' => ['txr_id'],
    ];
}
```

> [!WARNING]
> `taxRates` 方法仅适用于订阅收费。如果您使用 Cashier 进行“一次性”收费，则需要在那时手动指定税率。

<a name="syncing-tax-rates"></a>
#### 同步税率

当更改 `taxRates` 方法返回的硬编码税率 ID 时，用户任何现有订阅的税费设置将保持不变。如果您希望使用新的 `taxRates` 值更新现有订阅的税费值，应在用户的订阅实例上调用 `syncTaxRates` 方法：

```php
$user->subscription('default')->syncTaxRates();
```

这也会同步包含多个产品的订阅的任何订阅项税率。如果您的应用程序提供包含多个产品的订阅，您应确保您的可计费模型实现了[上文讨论的](#subscription-taxes) `priceTaxRates` 方法。

<a name="tax-exemption"></a>
#### 免税

Cashier 还提供了 `isNotTaxExempt`、`isTaxExempt` 和 `reverseChargeApplies` 方法，用于判断客户是否免税。这些方法将调用 Stripe API 来确定客户的免税状态：

```php
use App\Models\User;

$user = User::find(1);

$user->isTaxExempt();
$user->isNotTaxExempt();
$user->reverseChargeApplies();
```

> [!WARNING]
> 这些方法也可用于任何 `Laravel\Cashier\Invoice` 对象。但是，当在 `Invoice` 对象上调用时，这些方法将确定发票创建时的免税状态。

<a name="subscription-anchor-date"></a>
### 订阅锚定日期

默认情况下，计费周期锚定日期是订阅创建的日期，或者如果使用了试用期，则是试用结束的日期。如果您想修改计费锚定日期，可以使用 `anchorBillingCycleOn` 方法：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $anchor = Carbon::parse('first day of next month');

    $request->user()->newSubscription('default', 'price_monthly')
        ->anchorBillingCycleOn($anchor->startOfDay())
        ->create($request->paymentMethodId);

    // ...
});
```

有关管理订阅计费周期的更多信息，请查阅 [Stripe 计费周期文档](https://stripe.com/docs/billing/subscriptions/billing-cycle)

<a name="cancelling-subscriptions"></a>
### 取消订阅

要取消订阅，请调用用户订阅上的 `cancel` 方法：

```php
$user->subscription('default')->cancel();
```

当订阅被取消时，Cashier 会自动设置 `subscriptions` 数据库表中的 `ends_at` 列。该列用于确定 `subscribed` 方法何时应开始返回 `false`。

例如，如果客户在 3 月 1 日取消订阅，但该订阅原定于 3 月 5 日结束，则 `subscribed` 方法将继续返回 `true` 直到 3 月 5 日。这样做是因为通常允许用户在其计费周期结束之前继续使用应用程序。

您可以使用 `onGracePeriod` 方法判断用户是否已取消订阅但仍处于“宽限期”：

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

如果您希望立即取消订阅，请调用用户订阅上的 `cancelNow` 方法：

```php
$user->subscription('default')->cancelNow();
```

如果您希望立即取消订阅，并对任何剩余未开票的计量用量或新的 / 待处理的按比例计费发票项开具发票，请调用用户订阅上的 `cancelNowAndInvoice` 方法：

```php
$user->subscription('default')->cancelNowAndInvoice();
```

您也可以选择在特定时间点取消订阅：

```php
$user->subscription('default')->cancelAt(
    now()->plus(days: 10)
);
```

最后，您应始终在删除关联的用户模型之前取消用户订阅：

```php
$user->subscription('default')->cancelNow();

$user->delete();
```

<a name="resuming-subscriptions"></a>
### 恢复订阅

如果客户已取消订阅而您希望恢复它，可以在订阅上调用 `resume` 方法。客户必须仍处于其“宽限期”内才能恢复订阅：

```php
$user->subscription('default')->resume();
```

如果客户取消订阅，然后在订阅完全过期之前恢复该订阅，则不会立即向客户收费。相反，他们的订阅将被重新激活，并将按照原始计费周期收费。

<a name="subscription-trials"></a>
## 订阅试用

<a name="with-payment-method-up-front"></a>
### 预先提供支付方式

如果您想向客户提供试用期，同时预先收集支付方式信息，则应在创建订阅时使用 `trialDays` 方法：

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', 'price_monthly')
        ->trialDays(10)
        ->create($request->paymentMethodId);

    // ...
});
```

该方法将在数据库中的订阅记录上设置试用期结束日期，并指示 Stripe 在该日期之后才开始向客户收费。使用 `trialDays` 方法时，Cashier 将覆盖在 Stripe 中为价格配置的任何默认试用期。

> [!WARNING]
> 如果客户的订阅在试用期结束日期之前未被取消，他们将在试用期到期时立即被收费，因此您应确保通知用户其试用期结束日期。

`trialUntil` 方法允许您提供一个 `DateTime` 实例，用于指定试用期应在何时结束：

```php
use Illuminate\Support\Carbon;

$user->newSubscription('default', 'price_monthly')
    ->trialUntil(Carbon::now()->plus(days: 10))
    ->create($paymentMethod);
```

您可以使用用户实例的 `onTrial` 方法或订阅实例的 `onTrial` 方法来判断用户是否处于试用期内。下面两个示例是等效的：

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->subscription('default')->onTrial()) {
    // ...
}
```

您可以使用 `endTrial` 方法立即结束订阅试用：

```php
$user->subscription('default')->endTrial();
```

要判断现有试用是否已过期，可以使用 `hasExpiredTrial` 方法：

```php
if ($user->hasExpiredTrial('default')) {
    // ...
}

if ($user->subscription('default')->hasExpiredTrial()) {
    // ...
}
```

<a name="defining-trial-days-in-stripe-cashier"></a>
#### 在 Stripe / Cashier 中定义试用天数

您可以选择在 Stripe 仪表盘中定义您的价格获得多少试用天数，或者始终使用 Cashier 显式传递它们。如果您选择在 Stripe 中定义价格的试用天数，您应知道，新订阅（包括过去曾订阅过的客户的新订阅）将始终获得试用期，除非您显式调用 `skipTrial()` 方法。

<a name="without-payment-method-up-front"></a>
### 无需预先提供支付方式

如果您想在不预先收集用户支付方式信息的情况下提供试用期，可以将用户记录上的 `trial_ends_at` 列设置为您期望的试用结束日期。这通常在用户注册期间完成：

```php
use App\Models\User;

$user = User::create([
    // ...
    'trial_ends_at' => now()->plus(days: 10),
]);
```

> [!WARNING]
> 请确保在您的可计费模型的类定义中为 `trial_ends_at` 属性添加[日期转换](/docs/{{version}}/eloquent-mutators#date-casting)。

Cashier 将此类试用称为“通用试用”（generic trial），因为它不附加到任何现有订阅。如果当前日期未超过 `trial_ends_at` 的值，可计费模型实例上的 `onTrial` 方法将返回 `true`：

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

一旦您准备好为用户创建实际订阅，可以像往常一样使用 `newSubscription` 方法：

```php
$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->create($paymentMethod);
```

要检索用户的试用结束日期，可以使用 `trialEndsAt` 方法。如果用户正在试用，该方法将返回一个 Carbon 日期实例；如果不在试用，则返回 `null`。如果您想获取默认订阅以外特定订阅的试用结束日期，还可以传递一个可选的订阅类型参数：

```php
if ($user->onTrial()) {
    $trialEndsAt = $user->trialEndsAt('main');
}
```

如果您想明确知道用户处于其“通用”试用期内且尚未创建实际订阅，还可以使用 `onGenericTrial` 方法：

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extending-trials"></a>
### 延长试用

`extendTrial` 方法允许您在订阅创建后延长订阅的试用期。如果试用已经过期且客户已经在为订阅付费，您仍然可以为他们提供延长的试用。试用期内花费的时间将从客户的下一个发票中扣除：

```php
use App\Models\User;

$subscription = User::find(1)->subscription('default');

// End the trial 7 days from now...
$subscription->extendTrial(
    now()->plus(days: 7)
);

// Add an additional 5 days to the trial...
$subscription->extendTrial(
    $subscription->trial_ends_at->plus(days: 5)
);
```

<a name="handling-stripe-webhooks"></a>
## 处理 Stripe Webhook

> [!NOTE]
> 您可以在本地开发期间使用 [Stripe CLI](https://stripe.com/docs/stripe-cli) 来帮助测试 webhook。

Stripe 可以通过 webhook 向您的应用程序通知各种事件。默认情况下，Cashier 服务提供者会自动注册一个指向 Cashier 的 webhook 控制器的路由。该控制器将处理所有传入的 webhook 请求。

默认情况下，Cashier webhook 控制器将自动处理因过多收费失败（由您的 Stripe 设置定义）而取消订阅、客户更新、客户删除、订阅更新以及支付方式更改；但是，正如我们即将看到的，您可以扩展此控制器来处理您喜欢的任何 Stripe webhook 事件。

为确保您的应用程序能够处理 Stripe webhook，请务必在 Stripe 控制面板中配置 webhook URL。默认情况下，Cashier 的 webhook 控制器响应 `/stripe/webhook` URL 路径。您应在 Stripe 控制面板中启用的所有 webhook 的完整列表如下：

- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `customer.updated`
- `customer.deleted`
- `payment_method.automatically_updated`
- `invoice.payment_action_required`
- `invoice.payment_succeeded`

为了方便，Cashier 包含一个 `cashier:webhook` Artisan 命令。该命令将在 Stripe 中创建一个 webhook，监听 Cashier 所需的所有事件：

```shell
php artisan cashier:webhook
```

默认情况下，创建的 webhook 将指向由 `APP_URL` 环境变量定义的 URL 以及 Cashier 包含的 `cashier.webhook` 路由。如果您想使用不同的 URL，可以在调用命令时提供 `--url` 选项：

```shell
php artisan cashier:webhook --url "https://example.com/stripe/webhook"
```

创建的 webhook 将使用与 Cashier 相同的 Stripe API 版本，该版本由您安装的 `stripe/stripe-php` 版本决定。如果您想使用不同的 Stripe 版本，可以提供 `--api-version` 选项：

```shell
php artisan cashier:webhook --api-version="2019-12-03"
```

创建后，webhook 将立即处于活跃状态。如果您希望创建 webhook 但在准备就绪之前将其禁用，可以在调用命令时提供 `--disabled` 选项：

```shell
php artisan cashier:webhook --disabled
```

> [!WARNING]
> 请确保使用 Cashier 包含的 [webhook 签名验证](#verifying-webhook-signatures)中间件来保护传入的 Stripe webhook 请求。

<a name="webhooks-csrf-protection"></a>
#### Webhook 和 CSRF 保护

由于 Stripe webhook 需要绕过 Laravel 的 [CSRF 保护](/docs/{{version}}/csrf)，您应确保 Laravel 不会尝试为传入的 Stripe webhook 验证 CSRF 令牌。为此，您应在应用程序的 `bootstrap/app.php` 文件中将 `stripe/*` 排除在 CSRF 保护之外：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
    ]);
})
```

<a name="defining-webhook-event-handlers"></a>
### 定义 Webhook 事件处理器

Cashier 自动处理因收费失败导致的订阅取消以及其他常见的 Stripe webhook 事件。但是，如果您有想要处理的其他 webhook 事件，可以通过监听 Cashier 分派的以下事件来实现：

- `Laravel\Cashier\Events\WebhookReceived`
- `Laravel\Cashier\Events\WebhookHandled`

这两个事件都包含 Stripe webhook 的完整载荷。例如，如果您想处理 `invoice.payment_succeeded` webhook，可以注册一个将处理该事件的[监听器](/docs/{{version}}/events#defining-listeners)：

```php
<?php

namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;

class StripeEventListener
{
    /**
     * Handle received Stripe webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['type'] === 'invoice.payment_succeeded') {
            // Handle the incoming event...
        }
    }
}
```

<a name="verifying-webhook-signatures"></a>
### 验证 Webhook 签名

为了保护您的 webhook，您可以使用 [Stripe 的 webhook 签名](https://stripe.com/docs/webhooks/signatures)。为了方便，Cashier 自动包含一个中间件，用于验证传入的 Stripe webhook 请求是否有效。

要启用 webhook 验证，请确保在应用程序的 `.env` 文件中设置了 `STRIPE_WEBHOOK_SECRET` 环境变量。webhook `secret` 可以从您的 Stripe 账户仪表盘中获取。

<a name="single-charges"></a>
## 单次收费

<a name="simple-charge"></a>
### 简单收费

如果您想使用支付方式标识符向客户进行一次性收费，可以使用可计费模型实例上的 `charge` 方法。如果您需要在处理一次性收费之前从客户那里收集支付详细信息，请参阅[用于单次收费的 Payment Element](#payment-element-for-single-charges)文档：

```php
use Illuminate\Http\Request;

Route::post('/purchase', function (Request $request) {
    $payment = $request->user()->charge(
        100, $request->paymentMethodId
    );

    // ...
});
```

`charge` 方法接受数组作为第三个参数，允许您将任何选项传递给底层的 Stripe Payment Intent 创建。有关创建 Payment Intent 时可用选项的更多信息，可以在 [Stripe 文档](https://stripe.com/docs/api/payment_intents/create)中找到：

```php
$user->charge(100, $paymentMethod, [
    'custom_option' => $value,
]);
```

您也可以在不需要底层客户或用户的情况下使用 `charge` 方法。为此，请在应用程序可计费模型的新实例上调用 `charge` 方法：

```php
use App\Models\User;

$payment = (new User)->charge(100, $paymentMethod);
```

如果收费失败，`charge` 方法将抛出异常。如果收费成功，该方法将返回 `Laravel\Cashier\Payment` 的实例：

```php
try {
    $payment = $user->charge(100, $paymentMethod);
} catch (Exception $e) {
    // ...
}
```

> [!WARNING]
> `charge` 方法接受的支付金额以您的应用程序所用货币的最小单位表示。例如，如果客户使用美元支付，金额应以美分表示。

<a name="charge-with-invoice"></a>
### 通过发票收费

有时您可能需要进行一次性收费并向客户提供 PDF 发票。`invoicePrice` 方法正好可以做到这一点。例如，让我们为客户开具五件新衬衫的发票：

```php
$user->invoicePrice('price_tshirt', 5);
```

该发票将立即对用户的默认支付方式收费。`invoicePrice` 方法也接受数组作为其第三个参数。该数组包含发票项的计费选项。该方法接受的第四个参数也是一个数组，应包含发票本身的计费选项：

```php
$user->invoicePrice('price_tshirt', 5, [
    'discounts' => [
        ['coupon' => 'SUMMER21SALE']
    ],
], [
    'default_tax_rates' => ['txr_id'],
]);
```

与 `invoicePrice` 类似，您可以使用 `tabPrice` 方法，通过将多个项目（每张发票最多 250 个项目）添加到客户的“账单”（tab）中，然后向客户开具发票，来为多个项目创建一次性收费。例如，我们可以为客户开具五件衬衫和两个马克杯的发票：

```php
$user->tabPrice('price_tshirt', 5);
$user->tabPrice('price_mug', 2);
$user->invoice();
```

或者，您可以使用 `invoiceFor` 方法对客户的默认支付方式进行“一次性”收费：

```php
$user->invoiceFor('One Time Fee', 500);
```

尽管 `invoiceFor` 方法可供您使用，但建议您使用带有预定义价格的 `invoicePrice` 和 `tabPrice` 方法。这样，您就可以在 Stripe 仪表盘中获得有关按产品分类销售的更好的分析和数据。

> [!WARNING]
> `invoice`、`invoicePrice` 和 `invoiceFor` 方法将创建 Stripe 发票，该发票将重试失败的计费尝试。如果您不希望发票重试失败的收费，则需要在第一次收费失败后使用 Stripe API 关闭它们。

<a name="creating-payment-intents"></a>
### 创建 Payment Intent

您可以通过在可计费模型实例上调用 `pay` 方法创建新的 Stripe payment intent。调用该方法将创建一个包装在 `Laravel\Cashier\Payment` 实例中的 payment intent：

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->pay(
        $request->get('amount')
    );

    return $payment->client_secret;
});
```

创建 payment intent 后，您可以将 client secret 返回给应用程序的前端，以便用户可以在浏览器中完成支付。要阅读有关使用 Stripe payment intents 构建完整支付流程的更多信息，请查阅 [Stripe 文档](https://stripe.com/docs/payments/accept-a-payment?platform=web)。

使用 `pay` 方法时，在您的 Stripe 仪表盘中启用的默认支付方式将可供客户使用。或者，如果您只想允许使用某些特定的支付方式，可以使用 `payWith` 方法：

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->payWith(
        $request->get('amount'), ['card', 'bancontact']
    );

    return $payment->client_secret;
});
```

> [!WARNING]
> `pay` 和 `payWith` 方法接受的支付金额以您的应用程序所用货币的最小单位表示。例如，如果客户使用美元支付，金额应以美分表示。

<a name="refunding-charges"></a>
### 退款

如果您需要退还 Stripe 支付，可以使用 `refund` 方法。该方法接受 Stripe Payment Intent ID 作为其第一个参数：

```php
$payment = $user->charge(100, $paymentMethodId);

$user->refund($payment->id);
```

<a name="invoices"></a>
## 发票

<a name="retrieving-invoices"></a>
### 检索发票

您可以使用 `invoices` 方法轻松检索可计费模型的发票数组。`invoices` 方法返回 `Laravel\Cashier\Invoice` 实例的集合：

```php
$invoices = $user->invoices();
```

如果您想在结果中包含待处理的发票，可以使用 `invoicesIncludingPending` 方法：

```php
$invoices = $user->invoicesIncludingPending();
```

您可以使用 `findInvoice` 方法按其 ID 检索特定发票：

```php
$invoice = $user->findInvoice($invoiceId);
```

<a name="displaying-invoice-information"></a>
#### 显示发票信息

在为客户列出发票时，您可以使用发票的方法来显示相关的发票信息。例如，您可能希望在表格中列出每张发票，让用户可以轻松下载其中的任何一张：

```blade
<table>
    @foreach ($invoices as $invoice)
        <tr>
            <td>{{ $invoice->date()->toFormattedDateString() }}</td>
            <td>{{ $invoice->total() }}</td>
            <td><a href="/user/invoice/{{ $invoice->id }}">Download</a></td>
        </tr>
    @endforeach
</table>
```

<a name="upcoming-invoices"></a>
### 即将到来的发票

要检索客户的即将到来的发票，可以使用 `upcomingInvoice` 方法：

```php
$invoice = $user->upcomingInvoice();
```

同样，如果客户有多个订阅，您也可以检索特定订阅的即将到来的发票：

```php
$invoice = $user->subscription('default')->upcomingInvoice();
```

<a name="previewing-subscription-invoices"></a>
### 预览订阅发票

使用 `previewInvoice` 方法，您可以在进行价格更改之前预览发票。这使您可以确定进行给定价格更改时客户的发票会是什么样子：

```php
$invoice = $user->subscription('default')->previewInvoice('price_yearly');
```

您可以向 `previewInvoice` 方法传递价格数组，以预览包含多个新价格的发票：

```php
$invoice = $user->subscription('default')->previewInvoice(['price_yearly', 'price_metered']);
```

<a name="generating-invoice-pdfs"></a>
### 生成发票 PDF

在生成发票 PDF 之前，您应使用 Composer 安装 Dompdf 库，它是 Cashier 的默认发票渲染器：

```shell
composer require dompdf/dompdf
```

在路由或控制器中，您可以使用 `downloadInvoice` 方法生成给定发票的 PDF 下载。该方法将自动生成下载发票所需的正确 HTTP 响应：

```php
use Illuminate\Http\Request;

Route::get('/user/invoice/{invoice}', function (Request $request, string $invoiceId) {
    return $request->user()->downloadInvoice($invoiceId);
});
```

默认情况下，发票上的所有数据都来自存储在 Stripe 中的客户和发票数据。文件名基于您的 `app.name` 配置值。但是，您可以通过向 `downloadInvoice` 方法提供数组作为第二个参数来自定义其中的一些数据。该数组允许您自定义公司和产品详细信息等信息：

```php
return $request->user()->downloadInvoice($invoiceId, [
    'vendor' => 'Your Company',
    'product' => 'Your Product',
    'street' => 'Main Str. 1',
    'location' => '2000 Antwerp, Belgium',
    'phone' => '+32 499 00 00 00',
    'email' => 'info@example.com',
    'url' => 'https://example.com',
    'vendorVat' => 'BE123456789',
]);
```

`downloadInvoice` 方法还允许通过其第三个参数自定义文件名。该文件名将自动添加 `.pdf` 后缀：

```php
return $request->user()->downloadInvoice($invoiceId, [], 'my-invoice');
```

<a name="custom-invoice-render"></a>
#### 自定义发票渲染器

Cashier 还可以使用自定义发票渲染器。默认情况下，Cashier 使用 `DompdfInvoiceRenderer` 实现，它利用 [dompdf](https://github.com/dompdf/dompdf) PHP 库来生成 Cashier 的发票。但是，您可以通过实现 `Laravel\Cashier\Contracts\InvoiceRenderer` 接口来使用任何您喜欢的渲染器。例如，您可能希望使用对第三方 PDF 渲染服务的 API 调用来渲染发票 PDF：

```php
use Illuminate\Support\Facades\Http;
use Laravel\Cashier\Contracts\InvoiceRenderer;
use Laravel\Cashier\Invoice;

class ApiInvoiceRenderer implements InvoiceRenderer
{
    /**
     * Render the given invoice and return the raw PDF bytes.
     */
    public function render(Invoice $invoice, array $data = [], array $options = []): string
    {
        $html = $invoice->view($data)->render();

        return Http::get('https://example.com/html-to-pdf', ['html' => $html])->get()->body();
    }
}
```

实现发票渲染器契约后，您应更新应用程序的 `config/cashier.php` 配置文件中的 `cashier.invoices.renderer` 配置值。该配置值应设置为自定义渲染器实现的类名。

<a name="checkout"></a>
## Checkout

Cashier Stripe 还提供对 [Stripe Checkout](https://stripe.com/payments/checkout) 的支持。Stripe Checkout 通过提供预先构建的托管支付页面，消除了实现自定义页面以接受支付的麻烦。

以下文档包含有关如何开始将 Stripe Checkout 与 Cashier 一起使用的信息。要了解有关 Stripe Checkout 的更多信息，您还应考虑查看 [Stripe 自己的 Checkout 文档](https://stripe.com/docs/payments/checkout)。

<a name="product-checkouts"></a>
### 产品 Checkout

您可以对已在 Stripe 仪表盘中创建的现有产品执行 checkout，方法是使用可计费模型上的 `checkout` 方法。`checkout` 方法将启动一个新的 Stripe Checkout 会话。默认情况下，您必须传递 Stripe Price ID：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout('price_tshirt');
});
```

如有需要，您还可以指定产品数量：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 15]);
});
```

当客户访问此路由时，他们将被重定向到 Stripe 的 Checkout 页面。默认情况下，当用户成功完成或取消购买时，他们将被重定向到您应用程序的 `home` 路由位置，但您可以使用 `success_url` 和 `cancel_url` 选项指定自定义回调 URL：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

在定义 `success_url` checkout 选项时，您可以指示 Stripe 在调用您的 URL 时将 checkout 会话 ID 添加为查询字符串参数。为此，请将字面字符串 `{CHECKOUT_SESSION_ID}` 添加到您的 `success_url` 查询字符串中。Stripe 将用实际的 checkout 会话 ID 替换此占位符：

```php
use Illuminate\Http\Request;
use Stripe\Checkout\Session;
use Stripe\Customer;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
    ]);
});

Route::get('/checkout-success', function (Request $request) {
    $checkoutSession = $request->user()->stripe()->checkout->sessions->retrieve($request->get('session_id'));

    return view('checkout.success', ['checkoutSession' => $checkoutSession]);
})->name('checkout-success');
```

<a name="checkout-promotion-codes"></a>
#### 促销代码

默认情况下，Stripe Checkout 不允许[用户可兑换的促销代码](https://stripe.com/docs/billing/subscriptions/discounts/codes)。幸运的是，有一种简单的方法可以为您的 Checkout 页面启用这些功能。为此，您可以调用 `allowPromotionCodes` 方法：

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()
        ->allowPromotionCodes()
        ->checkout('price_tshirt');
});
```

<a name="single-charge-checkouts"></a>
### 单次收费 Checkout

您也可以为尚未在 Stripe 仪表盘中创建的自定义产品执行简单收费。为此，您可以使用可计费模型上的 `checkoutCharge` 方法，并向其传递可收费金额、产品名称和可选的数量。当客户访问此路由时，他们将被重定向到 Stripe 的 Checkout 页面：

```php
use Illuminate\Http\Request;

Route::get('/charge-checkout', function (Request $request) {
    return $request->user()->checkoutCharge(1200, 'T-Shirt', 5);
});
```

> [!WARNING]
> 使用 `checkoutCharge` 方法时，Stripe 将始终在您的 Stripe 仪表盘中创建新的产品和价格。因此，我们建议您预先在 Stripe 仪表盘中创建产品，并改用 `checkout` 方法。

<a name="subscription-checkouts"></a>
### 订阅 Checkout

> [!WARNING]
> 将 Stripe Checkout 用于订阅需要您在 Stripe 仪表盘中启用 `customer.subscription.created` webhook。此 webhook 将在您的数据库中创建订阅记录并存储所有相关的订阅项。

您也可以使用 Stripe Checkout 来发起订阅。使用 Cashier 的订阅构建器方法定义订阅后，您可以调用 `checkout `方法。当客户访问此路由时，他们将被重定向到 Stripe 的 Checkout 页面：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout();
});
```

与产品 checkout 一样，您可以自定义成功和取消 URL：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

当然，您也可以为订阅 checkout 启用促销代码：

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->allowPromotionCodes()
        ->checkout();
});
```

> [!WARNING]
> 遗憾的是，在启动订阅时，Stripe Checkout 并不支持所有订阅计费选项。在订阅构建器上使用 `anchorBillingCycleOn` 方法、设置按比例计费行为或设置支付行为，在 Stripe Checkout 会话期间都不会产生任何效果。请查阅 [Stripe Checkout 会话 API 文档](https://stripe.com/docs/api/checkout/sessions/create)以了解哪些参数可用。

<a name="stripe-checkout-trial-periods"></a>
#### Stripe Checkout 与试用期

当然，您可以在构建将通过 Stripe Checkout 完成的订阅时定义试用期：

```php
$checkout = Auth::user()->newSubscription('default', 'price_monthly')
    ->trialDays(3)
    ->checkout();
```

但是，试用期必须至少为 48 小时，这是 Stripe Checkout 支持的最短试用时间。

<a name="stripe-checkout-subscriptions-and-webhooks"></a>
#### 订阅与 Webhook

请记住，Stripe 和 Cashier 通过 webhook 更新订阅状态，因此在客户输入支付信息后返回应用程序时，订阅可能尚未处于活跃状态。要处理这种情况，您可能希望显示一条消息，告知用户其支付或订阅正在等待处理。

<a name="collecting-tax-ids"></a>
### 收集税号

Checkout 还支持收集客户的税号。要在 checkout 会话上启用此功能，请在创建会话时调用 `collectTaxIds` 方法：

```php
$checkout = $user->collectTaxIds()->checkout('price_tshirt');
```

调用此方法时，客户将看到一个可用的新复选框，允许他们表明是否以公司名义购买。如果是，他们将有机会提供其税号。

> [!NOTE]
> 如果您已经在应用程序的服务提供者中配置了[自动税费收集](#tax-configuration)，则此功能将自动启用，无需调用 `collectTaxIds` 方法。

<a name="guest-checkouts"></a>
### 访客 Checkout

使用 `Checkout::guest` 方法，您可以为没有“账户”的应用程序访客启动 checkout 会话：

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()->create('price_tshirt', [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

与为现有用户创建 checkout 会话时类似，您可以利用 `Laravel\Cashier\CheckoutBuilder` 实例上的其他方法来定制访客 checkout 会话：

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()
        ->withPromotionCode('promo-code')
        ->create('price_tshirt', [
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

访客 checkout 完成后，Stripe 可以分派 `checkout.session.completed` webhook 事件，因此请务必[配置您的 Stripe webhook](https://dashboard.stripe.com/webhooks)以实际将此事件发送到您的应用程序。一旦在 Stripe 仪表盘中启用了该 webhook，您可以[使用 Cashier 处理该 webhook](#handling-stripe-webhooks)。webhook 载荷中包含的对象是一个 [checkout 对象](https://stripe.com/docs/api/checkout/sessions/object)，您可以检查它以履行客户的订单。

<a name="handling-failed-payments"></a>
## 处理失败的支付

有时，订阅或单次收费的支付可能会失败。发生这种情况时，Cashier 将抛出一个 `Laravel\Cashier\Exceptions\IncompletePayment` 异常，通知您发生了这种情况。捕获此异常后，您可以有两种处理方式。

首先，您可以将客户重定向到 Cashier 随附的专用支付确认页面。此页面已经有一个通过 Cashier 服务提供者注册的关联命名路由。因此，您可以捕获 `IncompletePayment` 异常并将用户重定向到支付确认页面：

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $subscription = $user->newSubscription('default', 'price_monthly')
        ->create($paymentMethod);
} catch (IncompletePayment $exception) {
    return redirect()->route(
        'cashier.payment',
        [$exception->payment->id, 'redirect' => route('home')]
    );
}
```

在支付确认页面上，客户将被提示再次输入其信用卡信息，并执行 Stripe 要求的任何其他操作，例如“3D Secure”确认。确认支付后，用户将被重定向到上述 `redirect` 参数提供的 URL。重定向时，`message`（字符串）和 `success`（整数）查询字符串变量将被添加到 URL 中。支付页面目前支持以下支付方式类型：

<div class="content-list" markdown="1">

- 信用卡
- 支付宝
- Bancontact
- BECS Direct Debit
- EPS
- Giropay
- iDEAL
- SEPA Direct Debit

</div>

或者，您可以允许 Stripe 为您处理支付确认。在这种情况下，您无需重定向到支付确认页面，而是可以在 Stripe 仪表盘中[设置 Stripe 的自动账单电子邮件](https://dashboard.stripe.com/account/billing/automatic)。但是，如果捕获到 `IncompletePayment` 异常，您仍应告知用户他们将收到一封包含进一步支付确认说明的电子邮件。

以下方法可能抛出支付异常：使用 `Billable` trait 的模型上的 `charge`、`invoiceFor` 和 `invoice`。在与订阅交互时，`SubscriptionBuilder` 上的 `create` 方法，以及 `Subscription` 和 `SubscriptionItem` 模型上的 `incrementAndInvoice` 和 `swapAndInvoice` 方法可能抛出未完成支付异常。

判断现有订阅是否有未完成的支付，可以通过使用可计费模型或订阅实例上的 `hasIncompletePayment` 方法来完成：

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

您可以通过检查异常实例上的 `payment` 属性来推导未完成支付的具体状态：

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $user->charge(1000, 'pm_card_threeDSecure2Required');
} catch (IncompletePayment $exception) {
    // Get the payment intent status...
    $exception->payment->status;

    // Check specific conditions...
    if ($exception->payment->requiresPaymentMethod()) {
        // ...
    } elseif ($exception->payment->requiresConfirmation()) {
        // ...
    }
}
```

<a name="confirming-payments"></a>
### 确认支付

某些支付方式需要额外的数据才能确认支付。例如，SEPA 支付方式在支付过程中需要额外的“授权”（mandate）数据。您可以使用 `withPaymentConfirmationOptions` 方法将此数据提供给 Cashier：

```php
$subscription->withPaymentConfirmationOptions([
    'mandate_data' => '...',
])->swap('price_xxx');
```

您可以查阅 [Stripe API 文档](https://stripe.com/docs/api/payment_intents/confirm)以了解确认支付时接受的所有选项。

<a name="strong-customer-authentication"></a>
## 强客户认证

如果您的企业或您的某个客户位于欧洲，您将需要遵守欧盟的强客户认证 (SCA) 法规。这些法规由欧盟于 2019 年 9 月实施，旨在防止支付欺诈。幸运的是，Stripe 和 Cashier 已为构建符合 SCA 的应用程序做好了准备。

> [!NOTE]
> 在开始之前，请查阅 [Stripe 关于 PSD2 和 SCA 的指南](https://stripe.com/guides/strong-customer-authentication)以及他们[关于新 SCA API 的文档](https://stripe.com/docs/strong-customer-authentication)。

<a name="payments-requiring-additional-confirmation"></a>
### 需要额外确认的支付

SCA 法规通常要求额外的验证才能确认和处理支付。发生这种情况时，Cashier 将抛出一个 `Laravel\Cashier\Exceptions\IncompletePayment` 异常，告知您需要额外验证。有关如何处理这些异常的更多信息，请参阅[处理失败的支付](#handling-failed-payments)文档。

Stripe 或 Cashier 呈现的支付确认界面可能会针对特定银行或发卡机构的支付流程进行定制，可能包括额外的卡片确认、临时的小额收费、单独的设备认证或其他形式的验证。

<a name="incomplete-and-past-due-state"></a>
#### 未完成和逾期状态

当支付需要额外确认时，订阅将保持 `incomplete` 或 `past_due` 状态，如其 `stripe_status` 数据库列所示。一旦支付确认完成并且 Stripe 通过 webhook 通知您的应用程序其已完成，Cashier 将自动激活客户的订阅。

有关 `incomplete` 和 `past_due` 状态的更多信息，请参阅[我们关于这些状态的补充文档](#incomplete-and-past-due-status)。

<a name="off-session-payment-notifications"></a>
### 会话外支付通知

由于 SCA 法规要求客户即使在订阅活跃期间也偶尔验证其支付详细信息，Cashier 可以在需要会话外支付确认时向客户发送通知。例如，这可能发生在订阅续订时。可以通过将 `CASHIER_PAYMENT_NOTIFICATION` 环境变量设置为通知类来启用 Cashier 的支付通知。默认情况下，此通知处于禁用状态。当然，Cashier 包含一个可用于此目的的通知类，但如果需要，您也可以自由提供自己的通知类：

```ini
CASHIER_PAYMENT_NOTIFICATION=Laravel\Cashier\Notifications\ConfirmPayment
```

为确保会话外支付确认通知能够送达，请验证您的应用程序已[配置 Stripe webhook](#handling-stripe-webhooks)且在 Stripe 仪表盘中启用了 `invoice.payment_action_required` webhook。此外，您的 `Billable` 模型还应使用 Laravel 的 `Illuminate\Notifications\Notifiable` trait。

> [!WARNING]
> 即使客户是手动进行需要额外确认的支付，也会发送通知。遗憾的是，Stripe 无法知道支付是手动完成的还是“会话外”完成的。但是，如果客户在已经确认支付后访问支付页面，他们只会看到一个“Payment Successful”消息。客户将不会被允许意外确认同一笔支付两次并产生意外的第二次收费。

<a name="stripe-sdk"></a>
## Stripe SDK

Cashier 的许多对象是 Stripe SDK 对象的包装器。如果您想直接与 Stripe 对象交互，可以使用 `asStripe` 方法方便地检索它们：

```php
$stripeSubscription = $subscription->asStripeSubscription();

$stripeSubscription->application_fee_percent = 5;

$stripeSubscription->save();
```

您也可以使用 `updateStripeSubscription` 方法直接更新 Stripe 订阅：

```php
$subscription->updateStripeSubscription(['application_fee_percent' => 5]);
```

如果您想直接使用 `Stripe\StripeClient` 客户端，可以调用 `Cashier` 类上的 `stripe` 方法。例如，您可以使用此方法访问 `StripeClient` 实例并从您的 Stripe 账户中检索价格列表：

```php
use Laravel\Cashier\Cashier;

$prices = Cashier::stripe()->prices->all();
```

<a name="testing"></a>
## 测试

在测试使用 Cashier 的应用程序时，您可以模拟对 Stripe API 的实际 HTTP 请求；但是，这需要您部分重新实现 Cashier 自身的行为。因此，我们建议允许您的测试请求实际的 Stripe API。虽然这较慢，但它能提供更强的信心，确保您的应用程序按预期工作，任何较慢的测试可以放入它们自己的 Pest / PHPUnit 测试组中。

在测试时，请记住 Cashier 本身已经拥有一个出色的测试套件，因此您应只关注测试您自己应用程序的订阅和支付流程，而不是每一个底层的 Cashier 行为。

要开始使用，请将 Stripe 密钥的 **testing** 版本添加到您的 `phpunit.xml` 文件中：

```xml
<env name="STRIPE_SECRET" value="sk_test_<your-key>"/>
```

现在，每当您在测试时与 Cashier 交互，它都会向您的 Stripe 测试环境发送实际的 API 请求。为了方便，您应预先在 Stripe 测试账户中填充可在测试期间使用的订阅 / 价格。

> [!NOTE]
> 为了测试各种计费场景，例如信用卡拒绝和失败，您可以使用 Stripe 提供的众多[测试卡号和令牌](https://stripe.com/docs/testing)。
