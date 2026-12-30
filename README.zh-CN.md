# jekyll-docs-template

这款轻量级 Jekyll 模板支持自定义，方便你在 GitHub Pages 上搭建多语言文档网站。

## [阅读博客](./blogs/)

## 使用方法

### 撰写博客文章

在 `blogs/` 目录下新建一个 `.md` 文件，用 Markdown 语法撰写文章。然后将文章标题和文件路径添加到 `_data/navigation.yml`，文章就会显示在侧边栏中。

### 侧边栏

侧边栏的配置文件是 `_data/navigation.yml`。

### 多语言支持

要设置网站支持的语言，请修改 [`assets/js/prepare.js`](assets/js/prepare.js) 中的 `pattern` 值：

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

同时修改 [`404.html`](404.html) 中的 `pattern` 值：

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

要设置语言切换菜单中的选项，请修改 [`_layouts/default.html`](_layouts/default.html) 中的以下代码：

```html
<option class="btn option-lang" value="en-US">
English (United States)
</option>
```

要更改“返回”按钮显示的文字，请修改同一文件中的以下代码：

```javascript
switch (paths[lang_index]) {
    case 'zh-CN':
    backPageLink.innerText = '返回';
    break;
    case 'fr-FR':
    backPageLink.innerText = 'Retour';
    break;
    default:
    backPageLink.innerText = 'Back';
    break;
}
```

如果某篇文档缺少特定语言的版本，可以在 [`404.html`](404.html) 中设置重定向规则：

```javascript
// 定义语言重定向表
const lang_redirects = {
    // 网站优先支持的主要语言
    'root': 'zh-CN',
    // 如果表中没有列出源语言，
    // 则重定向到默认语言。
    'default': 'en-US',

    // '源语言': '目标语言'
    'en-US': 'zh-CN',
    'zh-TW': 'zh-CN',
    'fr-FR': 'en-US',
};
if (lang_index !== -1) {
    const lang = paths[lang_index];

    if (lang === lang_redirects.root) {
        window.location.href = paths.slice(0, 4).join('/') + '/unavailable.html';
    } else {
        const new_paths = [...paths];
        new_paths[lang_index] = lang_redirects[lang] ?? lang_redirects.default;
        window.location.href = new_paths.join('/').replace(/\.md$/, '.html');
    }
}
```

## 许可证

Copyright (C) 2026 Timothy Liu Xuefeng

[查看许可证](./LICENSE.md)

## 支持我

感谢你的赞助！

+ [支付宝](./assets/payment/alipay.jpg)
+ [微信支付](./assets/payment/wechat-pay.png)
+ [PayPal](https://paypal.me/timothyliuxf)
+ ……
