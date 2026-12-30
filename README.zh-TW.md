# jekyll-docs-template

這款輕量級的 Jekyll 範本可依需求自訂，方便你在 GitHub Pages 上架設多語系文件網站。

## [閱讀部落格](./blogs/)

## 使用方式

### 撰寫部落格文章

在 `blogs/` 目錄下建立一個 `.md` 檔案，用 Markdown 語法撰寫文章。接著將文章標題和檔案路徑加入 `_data/navigation.yml`，文章就會顯示在側邊欄中。

### 側邊欄

側邊欄的設定檔是 `_data/navigation.yml`。

### 多語系支援

若要設定網站支援的語言，請修改 [`assets/js/prepare.js`](assets/js/prepare.js) 中的 `pattern` 值：

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

同時修改 [`404.html`](404.html) 中的 `pattern` 值：

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

若要設定語言切換選單中的選項，請修改 [`_layouts/default.html`](_layouts/default.html) 中的下列程式碼：

```html
<option class="btn option-lang" value="en-US">
English (United States)
</option>
```

若要變更「返回」按鈕顯示的文字，請修改同一個檔案中的下列程式碼：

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

如果某篇文件缺少特定語言的版本，可以在 [`404.html`](404.html) 中設定重新導向規則：

```javascript
// 定義語言重新導向對照表
const lang_redirects = {
    // 網站優先支援的主要語言
    'root': 'zh-CN',
    // 如果對照表中未列出來源語言，
    // 就重新導向至預設語言。
    'default': 'en-US',

    // '來源語言': '目標語言'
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

## 授權條款

Copyright (C) 2026 Timothy Liu Xuefeng

[查看授權條款](./LICENSE.md)

## 支持我

感謝你的贊助！

+ [支付寶](./assets/payment/alipay.jpg)
+ [微信支付](./assets/payment/wechat-pay.png)
+ [PayPal](https://paypal.me/timothyliuxf)
+ ……
