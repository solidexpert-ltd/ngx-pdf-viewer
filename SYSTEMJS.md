Historical SystemJS notes from [VadimDez/ng2-pdf-viewer](https://github.com/VadimDez/ng2-pdf-viewer). Angular 22 applications do not use this setup. The maintained package name is `@solidexpert/ngx-pdf-viewer`.

```js
var map = {
    '@solidexpert/ngx-pdf-viewer': 'node_modules/@solidexpert/ngx-pdf-viewer/bundles',
    'pdfjs-dist': 'node_modules/pdfjs-dist'
}
```

```js
var packages = {
    '@solidexpert/ngx-pdf-viewer': { defaultExtension: 'js', format: 'cjs' },
    'pdfjs-dist': { defaultExtension: 'js' }
}
```
