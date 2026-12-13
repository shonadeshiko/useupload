# lib/

`kepler-react19-deps.min.js` は、kepler.gl 3.3 の書き出しページが以前 esm.sh から読み込んでいた
React 19.1.0 / react-dom 19.1.0 / redux 5.0.1 / react-redux 9.3.0 / styled-components 6.1.19 を
1 つにまとめたファイルです（npm の公式パッケージから esbuild でビルド、本番用）。
外部 CDN の中身が書き換えられても地図ページに影響しないよう、このリポジトリに置いています。

読み込むと `window.React` / `window.ReactDOM` / `window.Redux` / `window.ReactRedux` / `window.styled`
が設定され、そのあと kepler.gl 本体を unpkg から改ざん検知（integrity）付きで読み込みます。

作り直す手順:

```sh
npm i react@19.1.0 react-dom@19.1.0 redux@5.0.1 react-redux@9.3.0 styled-components@6.1.19 esbuild
npx esbuild entry.js --bundle --minify --format=iife --target=es2020 \
  --define:process.env.NODE_ENV='"production"' --legal-comments=eof \
  --outfile=kepler-react19-deps.min.js
```

`entry.js` の中身:

```js
import * as React from 'react';
import * as ReactDOM from 'react-dom';
import * as ReactDOMClient from 'react-dom/client';
import * as Redux from 'redux';
import * as ReactRedux from 'react-redux';
import * as StyledComponents from 'styled-components';
window.React = React.default || React;
window.ReactDOM = Object.assign({}, ReactDOM.default || ReactDOM, ReactDOMClient);
window.Redux = Redux.default || Redux;
window.ReactRedux = ReactRedux.default || ReactRedux;
window.styled = Object.assign(StyledComponents.default, StyledComponents);
```
