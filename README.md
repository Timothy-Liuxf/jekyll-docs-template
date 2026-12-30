# jekyll-docs-template

[中文（大陆简体）](./README.zh-CN.md) | [中文（台灣繁體）](./README.zh-TW.md) | [Français (France)](./README.fr-FR.md)

A lightweight, customizable Jekyll template for building multilingual documentation sites on GitHub Pages.

## [Read Blogs](./blogs/)

## How to Use

### Write Blogs

You can write blogs in Markdown syntax in a `.md` file in the `blogs/` directory, and add the title and the path of the `.md` file into `_data/navigation.yml` to add it into the sidebar.

### Sidebar

The configuration of the sidebar is in `_data/navigation.yml`.

### Multilingual Support

To define the language to support, change the value of `pattern` in [`assets/js/prepare.js`](assets/js/prepare.js):

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

and [`404.html`](404.html):

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

And to define the button to change language, modify the code in [`_layouts/default.html`](_layouts/default.html):

```html
<option class="btn option-lang" value="en-US">
English (United States)
</option>
```

And to change the text of the button to return to back page:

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

If a speific language version of some document does not exists, you can defined the redirect logic in [`404.html`](404.html):

```javascript
// Define redirect table
const lang_redirects = {
    // The root language, supported as the first citizen
    'root': 'zh-CN',
    // If the origin language is not defined in this table,
    //   redirect to the default language.
    'default': 'en-US',

    // 'origin language': 'target language'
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

## License

Copyright (C) 2026 Timothy Liu Xuefeng

[View license](./LICENSE.md)

## Support me

Thank you for sponsorship!

+ [Alipay](./assets/payment/alipay.jpg)
+ [WeChat Pay](./assets/payment/wechat-pay.png)
+ [PayPal](https://paypal.me/timothyliuxf)
+ ……

