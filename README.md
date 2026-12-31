# Laravel 13.x 官方文档的简体中文翻译仓库

本仓库将 Laravel 13.x 的官方英文文档翻译成简体中文。本文档也计划发布到 readouble.com。

This is a Simplified Chinese translation repository for the Laravel 13.x official documentation.

> 说明：Laravel 的开发者 Taylor Otwell 是英语母语者，且只懂英语。
> 由于他表示无法对自己不理解的内容负责，
> 官方文档只有英文版。因此，**请勿将简体中文翻译称为“官方文档”**。
> 请使用合适的称呼，例如“简体中文文档”或“简体中文翻译”。

## 运营说明

- 原文与最新的官方文档及其他语言翻译保持同步，避免任何语言版本落后于其他版本。
- `original-en/` 与 `translation-zh-Hans/` 之间保持逐行对应（1 行 = 1 行，行数与结构相同）。代码行等保持英文原文。

## 赞助请求

本翻译项目由个人维护，费用来自 readouble.com 的广告收入。为了使翻译工作能够持续进行，期待有愿意赞助本项目的个人和企业的支持。

可以通过 GitHub Sponsors 或 PayPal 支持：

* 通过 GitHub Sponsors 支持

<https://github.com/sponsors/HiroKws>

支持分为按月赞助和一次性赞助两种。金额由您自由决定，没有任何约束。GitHub Sponsors 是 GitHub 用于支持全球开源贡献者的平台。

* 通过 PayPal 支持

<https://paypal.me/hirokws>

PayPal 界面会以您的浏览器语言显示。旧的“Donate”按钮已不可用，请以“个人间转账”的方式捐赠。

### 报告误译、错字等

> 翻译尚未完成之前，请勿提交报告。

* 报告误译、错字、未翻译部分时，请提供以下信息：（从 readouble.com 的页面报告时，页面、原文和当前译文会自动填入。）
    * 页面（章节）：GitHub 或 readouble.com 的 URL、页面标题（如“队列”“认证”）等。格式不限，只要能识别页面即可。（不需要粘贴带行号的链接，那样反而增加麻烦。）
    * 错误的简体中文文本，以及可能的正确文本建议（请在编辑器中搜索该片段）。
* 对于技术术语的不一致，会在整个项目中进行搜索，因此无需指明页面。对于其他拼写或表达差异，请指出对应页面。（表达差异无法一次性修正，会在发现时逐步调整。）
* 本仓库仅管理 13.x 版本的简体中文翻译。发布到 readouble.com 的简体中文版信息将另行通知。

#### 报告方式

请通过以下任一方式报告。

* 从 readouble.com 的页面报告

  在对应页面的段落上打开右键菜单（上下文菜单），选择“报告翻译错误／改进建议”。会打开已自动填入页面 URL、原文和当前译文的表单，请填写推荐译文和理由后提交。提交的内容会作为报告用 issue 创建。

* 通过本仓库的 Issue 报告

  在页面 <https://github.com/laravel-ja/zh-Hans-docs-13.x/issues> 点击“New issue”并提交报告。

> 内置于官方文档的第三方包文档（如 Cashier-mollie 等）既不在英文原文中，也不在本翻译仓库中。由于这些文档的用户较少，原则上不翻译 mollie 等第三方包的文档。

#### 通过 Pull Request 报告

* 只修改 translation-zh-Hans 文件夹中的简体中文 Markdown 翻译文件，不要修改其他文件。
* 翻译所依据的原文位于 original-en 文件夹。请注意它不是 Laravel 文档仓库的最新版本。
* 不要修改文件夹或文件的结构。
* 保持文本结构与原文完全一致。原文与译文保持逐行相同的结构（空行、标题等）。这样便于找出每段译文对应原文的哪一部分，也有助于自动应用原文的变更。
