このプロジェクトを作成した時のメモ

### プロジェクト作成

```
mkdir webpack-ts-react-sample
```

### npmコマンドを叩く

- --save-dev
  - 開発時にだけ使うパッケージは--devが必要
  - また、package.jsonに記載するには--saveが必要


```
npm init
npm install webpack --save-dev
npm install webpack-cli --save-dev
npm install typescript --save-dev
npm install awesome-typescript-loader --save-dev
npm install tslint -g
```

babelは使ってない

### tsconfig.json

```json:tsconfig.json
{  
  "compilerOptions": {  
  "noImplicitAny": true,  
  "target": "es5"  
  }  
}
```
- "noImplicitAny": true
  - any型がエラーになる

### webpack.config.js

```js:webpack.config.js
const path = require('path');

module.exports = {
    entry: './src/index.ts',
    output: {
        filename: '\[name\].bundle.js',
        path: path.resolve(__dirname, 'dist'),
    },
    module: {
        rules: \[
            {
                test: /\\.ts$/,
                loader: 'awesome-typescript-loader'
            },
        \]
    },
};
```
