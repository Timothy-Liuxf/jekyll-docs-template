# jekyll-docs-template

Ce modèle Jekyll léger et personnalisable vous permet de créer des sites de documentation multilingues sur GitHub Pages.

## [Lire les articles du blog](./blogs/)

## Mode d’emploi

### Rédiger un article de blog

Dans le répertoire `blogs/`, créez un fichier `.md` et rédigez votre article en Markdown. Pour que l’article apparaisse dans la barre latérale, ajoutez son titre et le chemin du fichier dans `_data/navigation.yml`.

### Barre latérale

La barre latérale se configure dans le fichier `_data/navigation.yml`.

### Prise en charge de plusieurs langues

Pour définir les langues prises en charge, modifiez la valeur de `pattern` dans [`assets/js/prepare.js`](assets/js/prepare.js) :

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

Faites de même dans [`404.html`](404.html) :

```javascript
const pattern = /^(zh-CN|zh-TW|en-US|fr-FR)$/;
```

Pour définir les options du sélecteur de langue, modifiez le code suivant dans [`_layouts/default.html`](_layouts/default.html) :

```html
<option class="btn option-lang" value="en-US">
English (United States)
</option>
```

Pour changer le libellé du bouton « Retour », modifiez le code suivant dans le même fichier :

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

Si un document n’est pas disponible dans la langue demandée, vous pouvez définir les règles de redirection dans [`404.html`](404.html) :

```javascript
// Définir la table de redirection
const lang_redirects = {
    // Langue principale du site, prise en charge en priorité
    'root': 'zh-CN',
    // Si la langue d’origine ne figure pas dans cette table,
    // rediriger vers la langue par défaut.
    'default': 'en-US',

    // 'langue d’origine': 'langue cible'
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

## Licence

Copyright (C) 2026 Timothy Liu Xuefeng

[Consulter la licence](./LICENSE.md)

## Me soutenir

Merci pour votre soutien !

+ [Alipay](./assets/payment/alipay.jpg)
+ [WeChat Pay](./assets/payment/wechat-pay.png)
+ [PayPal](https://paypal.me/timothyliuxf)
+ …
