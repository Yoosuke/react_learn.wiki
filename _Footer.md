# React 環境構築

## nodist install
[https://github.com/marcelklehr/nodist/releases](https://github.com/marcelklehr/nodist/releases)

### versionの確認
```$  nodist -v　```
※　＄は打たない＄はコマンドプロンプトの先頭を意味する

### node.js install
``` $ nodist dist ```

### バージョンを選んでNodeのインストール
``` $ nodist + 10.11.0 ```

### 使うバージョンを指定する
 ```$ nodist 10.11.0 ```

### Nodeのバージョンを確認する
```$ node -v ```

## npmのアップデート

### npm のバージョン確認
``` $ npm --version ```

### npm のアップデート
 ``` $ npm update -g  npm ```

 ## LTS (Long-term Support)とは
 LTSとは「Long-term Support」のことで、長期間（Maintenanceモードを含めて2年半）にわたってサポートされることを意味しています。
[LTSリンク](https://github.com/nodejs/Release)

## yarnインストール
``` $ npm install -g yarn ```

## create-react-app インストール
``` $ npm install -g create-react-app ```

## react 構築
``` $ create-react-app projectname ```

### 移動
``` $ cd projectname ```

### テスト実行
``` $ npm start ```

## Gitの管理を始める
```projectname $ git init ```

## Git の管理するファイルを追加する
``` projectname $ git add . ```


## 編集する

## Gitにコミットする
``` git commit ```

##  Git にPsuhする
``` git push ```

## 本番環境用にビルドする
``` npm run build ```
