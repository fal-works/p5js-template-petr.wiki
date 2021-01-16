# p5.js Template PETR

## 概要

[p5.js](https://p5js.org/) のスケッチを作るためのテンプレートです。以下のツールを使います。

- コードエディター： [Visual Studio Code](https://code.visualstudio.com/)
- その他： [Prettier](https://prettier.io/)、[ESLint](https://eslint.org/)、[TypeScript](https://www.typescriptlang.org/)、[Rollup](https://rollupjs.org/)

[ほかのテンプレート](https://fal-works.github.io/p5js-templates/ja/)も見てみてください。


## 使いかた

### 環境の準備

一般的に、以下は1回だけやれば大丈夫です。

1. 次のソフトウェアをインストールします。

   - [Visual Studio Code](https://code.visualstudio.com/) (VS Code in short)
   - [Node.js](https://nodejs.org/)

2. 次の VS Code 拡張機能をインストールします。

    - [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)  
    （コマンドラインでやる場合： `code --install-extension esbenp.prettier-vscode`）
    - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)  
    （コマンドラインでやる場合： `code --install-extension dbaeumer.vscode-eslint`）

### スケッチの作成

このテンプレートを使って新しいスケッチを作るたびに、以下を行ってください。

1. このテンプレートをコピーして、自分のスケッチのフォルダーを作ります。

2. スケッチのフォルダーを VS Code で開きます。  
そして、次のコマンドラインを実行します。これは各種依存パッケージをインストールしてくれます。

    ```shell
    npm install
    ```

3. Prettier と ESLint 用の VS Code 拡張機能（上記参照）がもし無効化されてたら、有効化します。

これで、ソースコードを編集・保存するたびに ESLint や Prettier が自動的に動作します。  
うまく動いていないように感じたら、VS Code のウィンドウをリロードしてみてください。

### スケッチの編集

1. `src` ディレクトリーのなかのコードを編集します。

    - もし `main.ts` のファイル名を変えるときは、それを `rollup.config.js` にも反映させる必要があります。
    - ほかはなんでも自由に変えてよいです。

2. 次のコマンドラインを実行します。

    ```shell
    npm run build
    ```

    これは、まず `*.ts` ファイルを `*.js` ファイルに変換したものを `tsc-out` ディレクトリーのなかに生成します。その後、それらをバンドルして `dist/script.js` として保存します。

3. 結果を見るには `dist/index.html` を開きます。
