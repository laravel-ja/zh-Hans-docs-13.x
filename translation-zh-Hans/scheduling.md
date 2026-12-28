# 任务调度

- [简介](#introduction)
- [定义调度](#defining-schedules)
    - [调度 Artisan 命令](#scheduling-artisan-commands)
    - [调度队列任务](#scheduling-queued-jobs)
    - [调度 Shell 命令](#scheduling-shell-commands)
    - [调度频率选项](#schedule-frequency-options)
    - [时区](#timezones)
    - [防止任务重叠](#preventing-task-overlaps)
    - [在单台服务器上运行任务](#running-tasks-on-one-server)
    - [后台任务](#background-tasks)
    - [维护模式](#maintenance-mode)
    - [暂停计划任务](#pausing-scheduled-tasks)
    - [调度组](#schedule-groups)
- [运行调度器](#running-the-scheduler)
    - [亚分钟计划任务](#sub-minute-scheduled-tasks)
    - [在本地运行调度器](#running-the-scheduler-locally)
- [任务输出](#task-output)
- [任务钩子](#task-hooks)
- [事件](#events)

<a name="introduction"></a>
## 简介

过去，你可能需要为服务器上每个需要调度的任务编写一条 cron 配置项。然而，这会很快变得令人头疼，因为你的任务调度不再处于源代码控制之下，而且你必须通过 SSH 登录服务器才能查看现有的 cron 条目或添加新条目。

Laravel 的命令调度器提供了一种全新的方式来管理服务器上的计划任务。调度器让你可以在 Laravel 应用程序内部流畅而富有表现力地定义命令调度。使用调度器时，你的服务器上只需要一条 cron 条目。你的任务调度通常定义在应用程序的 `routes/console.php` 文件中。

<a name="defining-schedules"></a>
## 定义调度

你可以在应用程序的 `routes/console.php` 文件中定义所有计划任务。首先，让我们看一个示例。在这个示例中，我们将调度一个每天午夜调用的闭包。在闭包中，我们将执行一个数据库查询来清空一张表：

```php
<?php

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->daily();
```

除了使用闭包进行调度之外，你还可以调度[可调用对象](https://secure.php.net/manual/en/language.oop5.magic.php#object.invoke)。可调用对象是包含 `__invoke` 方法的简单 PHP 类：

```php
Schedule::call(new DeleteRecentUsers)->daily();
```

如果你希望将 `routes/console.php` 文件只用于命令定义，可以在应用程序的 `bootstrap/app.php` 文件中使用 `withSchedule` 方法来定义计划任务。该方法接受一个闭包，该闭包会收到一个调度器实例：

```php
use Illuminate\Console\Scheduling\Schedule;

->withSchedule(function (Schedule $schedule) {
    $schedule->call(new DeleteRecentUsers)->daily();
})
```

如果你想查看计划任务的概览以及它们下次计划运行的时间，可以使用 `schedule:list` Artisan 命令：

```shell
php artisan schedule:list
```

<a name="scheduling-artisan-commands"></a>
### 调度 Artisan 命令

除了调度闭包之外，你还可以调度 [Artisan 命令](/docs/{{version}}/artisan)和系统命令。例如，你可以使用 `command` 方法，通过命令的名称或类来调度 Artisan 命令。

使用命令的类名调度 Artisan 命令时，你可以传入一个额外的命令行参数数组，这些参数将在命令被调用时提供给它：

```php
use App\Console\Commands\SendEmailsCommand;
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send Taylor --force')->daily();

Schedule::command(SendEmailsCommand::class, ['Taylor', '--force'])->daily();
```

<a name="scheduling-artisan-closure-commands"></a>
#### 调度 Artisan 闭包命令

如果你想调度由闭包定义的 Artisan 命令，可以在命令定义之后链式调用与调度相关的方法：

```php
Artisan::command('delete:recent-users', function () {
    DB::table('recent_users')->delete();
})->purpose('Delete recent users')->daily();
```

如果你需要向闭包命令传递参数，可以将参数提供给 `schedule` 方法：

```php
Artisan::command('emails:send {user} {--force}', function ($user) {
    // ...
})->purpose('Send emails to the specified user')->schedule(['Taylor', '--force'])->daily();
```

<a name="scheduling-queued-jobs"></a>
### 调度队列任务

`job` 方法可用于调度[队列任务](/docs/{{version}}/queues)。该方法提供了一种便捷的方式来调度队列任务，而无需使用 `call` 方法定义对任务进行入队的闭包：

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

Schedule::job(new Heartbeat)->everyFiveMinutes();
```

可以向 `job` 方法提供可选的第二个和第三个参数，用于指定对任务进行入队时应使用的队列名称和队列连接：

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

// Dispatch the job to the "heartbeats" queue on the "sqs" connection...
Schedule::job(new Heartbeat, 'heartbeats', 'sqs')->everyFiveMinutes();
```

<a name="scheduling-shell-commands"></a>
### 调度 Shell 命令

`exec` 方法可用于向操作系统发出命令：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::exec('node /home/forge/script.js')->daily();
```

<a name="schedule-frequency-options"></a>
### 调度频率选项

我们已经看到了一些如何配置任务按指定间隔运行的示例。但是，你可以分配给任务的调度频率还有很多：

<div class="overflow-auto">

| 方法                               | 描述                                                     |
| ---------------------------------- | -------------------------------------------------------- |
| `->cron('* * * * *');`             | 按自定义 cron 计划运行任务。                  |
| `->everySecond();`                 | 每秒运行一次任务。                               |
| `->everyTwoSeconds();`             | 每两秒运行一次任务。                          |
| `->everyFiveSeconds();`            | 每五秒运行一次任务。                         |
| `->everyTenSeconds();`             | 每十秒运行一次任务。                          |
| `->everyFifteenSeconds();`         | 每十五秒运行一次任务。                      |
| `->everyTwentySeconds();`          | 每二十秒运行一次任务。                       |
| `->everyThirtySeconds();`          | 每三十秒运行一次任务。                       |
| `->everyMinute();`                 | 每分钟运行一次任务。                               |
| `->everyTwoMinutes();`             | 每两分钟运行一次任务。                          |
| `->everyThreeMinutes();`           | 每三分钟运行一次任务。                        |
| `->everyFourMinutes();`            | 每四分钟运行一次任务。                         |
| `->everyFiveMinutes();`            | 每五分钟运行一次任务。                         |
| `->everyTenMinutes();`             | 每十分钟运行一次任务。                          |
| `->everyFifteenMinutes();`         | 每十五分钟运行一次任务。                      |
| `->everyThirtyMinutes();`          | 每三十分钟运行一次任务。                       |
| `->hourly();`                      | 每小时运行一次任务。                                 |
| `->hourlyAt(17);`                  | 每小时的第 17 分钟运行一次任务。     |
| `->everyOddHour($minutes = 0);`    | 每个奇数小时运行一次任务。                             |
| `->everyTwoHours($minutes = 0);`   | 每两小时运行一次任务。                            |
| `->everyThreeHours($minutes = 0);` | 每三小时运行一次任务。                          |
| `->everyFourHours($minutes = 0);`  | 每四小时运行一次任务。                           |
| `->everySixHours($minutes = 0);`   | 每六小时运行一次任务。                            |
| `->daily();`                       | 每天午夜运行任务。                      |
| `->dailyAt('13:00');`              | 每天 13:00 运行任务。                         |
| `->twiceDaily(1, 13);`             | 每天在 1:00 和 13:00 运行任务。                      |
| `->twiceDailyAt(1, 13, 15);`       | 每天在 1:15 和 13:15 运行任务。                      |
| `->daysOfMonth([1, 10, 20]);`      | 在每月指定的日期运行任务。              |
| `->weekly();`                      | 每周日 00:00 运行任务。                      |
| `->weeklyOn(1, '8:00');`           | 每周一 8:00 运行任务。               |
| `->monthly();`                     | 在每月第一天的 00:00 运行任务。   |
| `->monthlyOn(4, '15:00');`         | 每月 4 日 15:00 运行任务。            |
| `->twiceMonthly(1, 16, '13:00');`  | 每月 1 日和 16 日 13:00 运行任务。       |
| `->lastDayOfMonth('15:00');`       | 在每月最后一天 15:00 运行任务。      |
| `->quarterly();`                   | 在每季度第一天的 00:00 运行任务。 |
| `->quarterlyOn(4, '14:00');`       | 每季度 4 日 14:00 运行任务。          |
| `->yearly();`                      | 在每年第一天的 00:00 运行任务。    |
| `->yearlyOn(6, 1, '17:00');`       | 每年 6 月 1 日 17:00 运行任务。            |
| `->timezone('America/New_York');`  | 设置任务的时区。                           |

</div>

这些方法可以与其他约束条件组合，创建更精细的调度，使其只在星期的特定几天运行。例如，你可以调度一个命令在每周一运行：

```php
use Illuminate\Support\Facades\Schedule;

// Run once per week on Monday at 1 PM...
Schedule::call(function () {
    // ...
})->weekly()->mondays()->at('13:00');

// Run hourly from 8 AM to 5 PM on weekdays...
Schedule::command('foo')
    ->weekdays()
    ->hourly()
    ->timezone('America/Chicago')
    ->between('8:00', '17:00');
```

下面列出了其他一些调度约束条件：

<div class="overflow-auto">

| 方法                                     | 描述                                                   |
| ---------------------------------------- | ------------------------------------------------------ |
| `->weekdays();`                          | 将任务限制在工作日。                            |
| `->weekends();`                          | 将任务限制在周末。                            |
| `->sundays();`                           | 将任务限制在星期日。                              |
| `->mondays();`                           | 将任务限制在星期一。                              |
| `->tuesdays();`                          | 将任务限制在星期二。                             |
| `->wednesdays();`                        | 将任务限制在星期三。                           |
| `->thursdays();`                         | 将任务限制在星期四。                            |
| `->fridays();`                           | 将任务限制在星期五。                              |
| `->saturdays();`                         | 将任务限制在星期六。                            |
| `->days(array\|mixed);`                  | 将任务限制在特定日期。                       |
| `->between($startTime, $endTime);`       | 将任务限制在开始时间和结束时间之间运行。     |
| `->unlessBetween($startTime, $endTime);` | 将任务限制为在开始时间和结束时间之间不运行。 |
| `->when(Closure);`                       | 基于真值测试限制任务。                  |
| `->environments($env);`                  | 将任务限制在特定环境。               |

</div>

<a name="day-constraints"></a>
#### 日期约束

`days` 方法可用于将任务的执行限制在一周的特定几天。例如，你可以调度一个命令在周日和周三每小时运行：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->hourly()
    ->days([0, 3]);
```

或者，在定义任务应在哪些天运行时，你可以使用 `Illuminate\Console\Scheduling\Schedule` 类上可用的常量：

```php
use Illuminate\Support\Facades;
use Illuminate\Console\Scheduling\Schedule;

Facades\Schedule::command('emails:send')
    ->hourly()
    ->days([Schedule::SUNDAY, Schedule::WEDNESDAY]);
```

<a name="between-time-constraints"></a>
#### 时间区间约束

`between` 方法可用于根据一天中的时间限制任务的执行：

```php
Schedule::command('emails:send')
    ->hourly()
    ->between('7:00', '22:00');
```

同样，`unlessBetween` 方法可用于排除任务在某段时间内的执行：

```php
Schedule::command('emails:send')
    ->hourly()
    ->unlessBetween('23:00', '4:00');
```

<a name="truth-test-constraints"></a>
#### 真值测试约束

`when` 方法可用于根据给定的真值测试结果来限制任务的执行。换句话说，如果给定的闭包返回 `true`，那么只要没有其他约束条件阻止该任务运行，它就会执行：

```php
Schedule::command('emails:send')->daily()->when(function () {
    return true;
});
```

`skip` 方法可以看作 `when` 的反面。如果 `skip` 方法返回 `true`，计划任务将不会被执行：

```php
Schedule::command('emails:send')->daily()->skip(function () {
    return true;
});
```

使用链式 `when` 方法时，只有所有 `when` 条件都返回 `true` 时，计划命令才会执行。

<a name="environment-constraints"></a>
#### 环境约束

`environments` 方法可用于只在给定环境中执行任务（由 `APP_ENV` [环境变量](/docs/{{version}}/configuration#environment-configuration)定义）：

```php
Schedule::command('emails:send')
    ->daily()
    ->environments(['staging', 'production']);
```

<a name="timezones"></a>
### 时区

使用 `timezone` 方法，你可以指定计划任务的时间应在给定的时区中解释：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->timezone('America/New_York')
    ->at('2:00');
```

如果你发现自己反复为所有计划任务分配相同的时区，可以通过在应用程序的 `app` 配置文件中定义 `schedule_timezone` 选项，指定应分配给所有调度的时区：

```php
'timezone' => 'UTC',

'schedule_timezone' => 'America/Chicago',
```

> [!WARNING]
> 请记住，某些时区使用夏令时。当夏令时发生变化时，你的计划任务可能会运行两次，甚至完全不运行。因此，我们建议尽可能避免使用时区调度。

<a name="preventing-task-overlaps"></a>
### 防止任务重叠

默认情况下，即使任务的上一实例仍在运行，计划任务也会运行。为防止这种情况，你可以使用 `withoutOverlapping` 方法：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')->withoutOverlapping();
```

在这个示例中，如果 `emails:send` [Artisan 命令](/docs/{{version}}/artisan)尚未运行，它就会每分钟运行一次。当你的任务执行时间差异很大、无法准确预测给定任务需要多长时间时，`withoutOverlapping` 方法尤其有用。

如有需要，你可以指定在“无重叠”锁过期之前必须经过多少分钟。默认情况下，锁将在 24 小时后过期：

```php
Schedule::command('emails:send')->withoutOverlapping(10);
```

在幕后，`withoutOverlapping` 方法利用应用程序的[缓存](/docs/{{version}}/cache)来获取锁。如有必要，你可以使用 `schedule:clear-cache` Artisan 命令清除这些缓存锁。通常只有在任务因意外的服务器问题而卡住时，才需要这样做。

<a name="running-tasks-on-one-server"></a>
### 在单台服务器上运行任务

> [!WARNING]
> 要使用此功能，你的应用程序必须使用 `database`、`memcached`、`dynamodb` 或 `redis` 缓存驱动作为应用程序的默认缓存驱动。此外，所有服务器必须与同一个中央缓存服务器通信。

如果应用程序的调度器在多台服务器上运行，你可以将计划任务限制为只在单台服务器上执行。例如，假设你有一个计划任务，每周五晚上生成一份新报告。如果任务调度器在三台 worker 服务器上运行，该计划任务将在所有三台服务器上运行，并生成三次报告。这可不太好！

要表明任务应只在一台服务器上运行，请在定义计划任务时使用 `onOneServer` 方法。第一个获得该任务的服务器会在作业上获取原子锁，以防止其他服务器同时运行同一个任务：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->fridays()
    ->at('17:00')
    ->onOneServer();
```

要将 `onOneServer` 应用于所有计划任务，可以在应用程序的 `AppServiceProvider` 的 `boot` 方法中调用 `alwaysOnOneServer` 方法：

```php
use Illuminate\Support\Facades\Schedule;

public function boot(): void
{
    Schedule::alwaysOnOneServer();
}
```

没有[名称](#naming-unique-jobs)的计划闭包会被排除，并会继续在每台服务器上运行。

你可以使用 `useCache` 方法自定义调度器用于获取单服务器任务所需原子锁的缓存存储：

```php
Schedule::useCache('database');
```

<a name="naming-unique-jobs"></a>
#### 为单服务器任务命名

有时你可能需要调度同一个作业以不同的参数分发，同时仍然指示 Laravel 在单台服务器上运行该作业的每种排列。为此，你可以通过 `name` 方法为每个调度定义分配唯一的名称：

```php
Schedule::job(new CheckUptime('https://laravel.com'))
    ->name('check_uptime:laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();

Schedule::job(new CheckUptime('https://vapor.laravel.com'))
    ->name('check_uptime:vapor.laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();
```

同样，如果计划闭包打算在一台服务器上运行，也必须为它们分配名称：

```php
Schedule::call(fn () => User::resetApiRequestCount())
    ->name('reset-api-request-count')
    ->daily()
    ->onOneServer();
```

<a name="background-tasks"></a>
### 后台任务

默认情况下，同时调度的多个任务将按照它们在 `schedule` 方法中的定义顺序依次执行。如果你有长时间运行的任务，这可能导致后续任务比预期晚得多才开始。如果你希望在后台运行任务以便它们都能同时运行，可以使用 `runInBackground` 方法：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('analytics:report')
    ->daily()
    ->runInBackground();
```

> [!WARNING]
> `runInBackground` 方法只能在使用 `command` 和 `exec` 方法调度任务时使用。

<a name="maintenance-mode"></a>
### 维护模式

当应用程序处于[维护模式](/docs/{{version}}/configuration#maintenance-mode)时，应用程序的计划任务将不会运行，因为我们不希望你的任务干扰你可能正在服务器上进行的尚未完成的维护工作。但是，如果你希望即使在维护模式下也强制任务运行，可以在定义任务时调用 `evenInMaintenanceMode` 方法：

```php
Schedule::command('emails:send')->evenInMaintenanceMode();
```

<a name="pausing-scheduled-tasks"></a>
### 暂停计划任务

你可以使用 `schedule:pause` Artisan 命令暂时暂停计划任务处理，而无需更改已部署的代码：

```shell
php artisan schedule:pause
```

调度器暂停期间，不会运行任何计划任务。你可以使用 `schedule:continue` 命令恢复计划任务处理：

```shell
php artisan schedule:continue
```

如果某个任务在调度器暂停时仍应运行，可以使用 `evenWhenPaused` 方法标记它：

```php
Schedule::command('emails:send')->evenWhenPaused();
```

<a name="schedule-groups"></a>
### 调度组

在定义多个具有相似配置的计划任务时，你可以使用 Laravel 的任务分组功能，避免为每个任务重复相同的设置。对任务进行分组可以简化代码，并确保相关任务之间的一致性。

要创建一组计划任务，请先调用所需的任务配置方法，然后调用 `group` 方法。`group` 方法接受一个闭包，该闭包负责定义共享指定配置的任务：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::daily()
    ->onOneServer()
    ->timezone('America/New_York')
    ->group(function () {
        Schedule::command('emails:send --force');
        Schedule::command('emails:prune');
    });
```

<a name="running-the-scheduler"></a>
## 运行调度器

现在我们已经学会了如何定义计划任务，接下来讨论如何实际在服务器上运行它们。`schedule:run` Artisan 命令会评估你的所有计划任务，并根据服务器当前时间确定它们是否需要运行。

因此，使用 Laravel 的调度器时，我们只需在服务器上添加一条 cron 配置项，每分钟运行 `schedule:run` 命令。如果你不知道如何向服务器添加 cron 条目，可以考虑使用托管平台，例如 [Laravel Cloud](https://cloud.laravel.com)，它可以为你管理计划任务的执行：

```shell
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

<a name="sub-minute-scheduled-tasks"></a>
### 亚分钟计划任务

在大多数操作系统上，cron 作业最多只能每分钟运行一次。然而，Laravel 的调度器允许你以更频繁的间隔调度任务，甚至可以每秒运行一次：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->everySecond();
```

当应用程序中定义了亚分钟任务时，`schedule:run` 命令会持续运行直到当前分钟结束，而不是立即退出。这使得该命令能够在这一分钟内调用所有必需的亚分钟任务。

由于执行时间超出预期的亚分钟任务可能会延迟后续亚分钟任务的执行，因此建议所有亚分钟任务分发队列任务或后台命令来处理实际的任务处理：

```php
use App\Jobs\DeleteRecentUsers;

Schedule::job(new DeleteRecentUsers)->everyTenSeconds();

Schedule::command('users:delete')->everyTenSeconds()->runInBackground();
```

<a name="interrupting-sub-minute-tasks"></a>
#### 中断亚分钟任务

当定义了亚分钟任务时，由于 `schedule:run` 命令会在调用的整个一分钟内运行，你在部署应用程序时有时可能需要中断该命令。否则，已经在运行的 `schedule:run` 命令实例会继续使用应用程序之前部署的代码，直到当前分钟结束。

要中断正在进行的 `schedule:run` 调用，你可以将 `schedule:interrupt` 命令添加到应用程序的部署脚本中。该命令应在应用程序部署完成后调用：

```shell
php artisan schedule:interrupt
```

<a name="running-the-scheduler-locally"></a>
### 在本地运行调度器

通常，你不会在本地开发机器上添加调度器 cron 条目。相反，你可以使用 `schedule:work` Artisan 命令。该命令会在前台运行，并每分钟调用一次调度器，直到你终止该命令。当定义了亚分钟任务时，调度器会在每一分钟内持续运行以处理这些任务：

```shell
php artisan schedule:work
```

<a name="task-output"></a>
## 任务输出

Laravel 调度器提供了几个便捷的方法来处理计划任务生成的输出。首先，使用 `sendOutputTo` 方法，你可以将输出发送到文件以便稍后检查：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->sendOutputTo($filePath);
```

如果你希望将输出追加到给定文件，可以使用 `appendOutputTo` 方法：

```php
Schedule::command('emails:send')
    ->daily()
    ->appendOutputTo($filePath);
```

使用 `emailOutputTo` 方法，你可以将输出通过电子邮件发送到你选择的电子邮件地址。在通过电子邮件发送任务输出之前，你应该配置 Laravel 的[邮件服务](/docs/{{version}}/mail)：

```php
Schedule::command('report:generate')
    ->daily()
    ->sendOutputTo($filePath)
    ->emailOutputTo('taylor@example.com');
```

如果你只想在计划 Artisan 命令或系统命令以非零退出码终止时才通过电子邮件发送输出，请使用 `emailOutputOnFailure` 方法：

```php
Schedule::command('report:generate')
    ->daily()
    ->emailOutputOnFailure('taylor@example.com');
```

> [!WARNING]
> `emailOutputTo`、`emailOutputOnFailure`、`sendOutputTo` 和 `appendOutputTo` 方法仅适用于 `command` 和 `exec` 方法。

<a name="task-hooks"></a>
## 任务钩子

使用 `before` 和 `after` 方法，你可以指定在计划任务执行之前和之后要执行的代码：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->before(function () {
        // The task is about to execute...
    })
    ->after(function () {
        // The task has executed...
    });
```

`onSuccess` 和 `onFailure` 方法允许你指定在计划任务成功或失败时要执行的代码。失败表示计划 Artisan 命令或系统命令以非零退出码终止：

```php
Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function () {
        // The task succeeded...
    })
    ->onFailure(function () {
        // The task failed...
    });
```

如果你的命令有可用的输出，你可以在 `after`、`onSuccess` 或 `onFailure` 钩子中访问它：在钩子的闭包定义中，将 `Illuminate\Support\Stringable` 实例类型提示为 `$output` 参数即可：

```php
use Illuminate\Support\Stringable;

Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function (Stringable $output) {
        // The task succeeded...
    })
    ->onFailure(function (Stringable $output) {
        // The task failed...
    });
```

<a name="pinging-urls"></a>
#### Ping URL

使用 `pingBefore` 和 `thenPing` 方法，调度器可以在任务执行之前或之后自动 ping 给定的 URL。该方法对于通知外部服务（例如 [Envoyer](https://envoyer.io)）你的计划任务即将开始或已经执行完毕很有用：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBefore($url)
    ->thenPing($url);
```

`pingOnSuccess` 和 `pingOnFailure` 方法可用于仅在任务成功或失败时才 ping 给定的 URL。失败表示计划 Artisan 命令或系统命令以非零退出码终止：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccess($successUrl)
    ->pingOnFailure($failureUrl);
```

`pingBeforeIf`、`thenPingIf`、`pingOnSuccessIf` 和 `pingOnFailureIf` 方法可用于仅在给定条件为 `true` 时才 ping 给定的 URL：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBeforeIf($condition, $url)
    ->thenPingIf($condition, $url);

Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccessIf($condition, $successUrl)
    ->pingOnFailureIf($condition, $failureUrl);
```

<a name="events"></a>
## 事件

Laravel 在调度过程中会分发各种[事件](/docs/{{version}}/events)。你可以为以下任何事件[定义监听器](/docs/{{version}}/events)：

<div class="overflow-auto">

| 事件名称                                                  |
| ----------------------------------------------------------- |
| `Illuminate\Console\Events\ScheduledTaskStarting`           |
| `Illuminate\Console\Events\ScheduledTaskFinished`           |
| `Illuminate\Console\Events\ScheduledBackgroundTaskFinished` |
| `Illuminate\Console\Events\ScheduledTaskSkipped`            |
| `Illuminate\Console\Events\ScheduledTaskFailed`             |

</div>
