# React × axios で JSON を取得する練習

[JSONPlaceholder](https://jsonplaceholder.typicode.com/) の API から axios でユーザー情報(JSON)を取得し、ブラウザのコンソールに表示する React の学習用アプリです。

## 機能

| ボタン | リクエスト先 | 内容 |
| --- | --- | --- |
| `users` | `GET /users` | ユーザー一覧を取得 |
| `id=1のuser` | `GET /users/3` | ユーザー1件を取得 |

取得した結果は画面には表示されず、ブラウザの開発者ツールのコンソールに `console.log` で出力されます。

## 使用技術

- React 19
- Vite 8
- axios
- Oxlint

## セットアップ

```bash
npm install
npm run dev
```

起動したら、ターミナルに表示される URL(通常は http://localhost:5173 )をブラウザで開いてください。

## スクリプト

| コマンド | 内容 |
| --- | --- |
| `npm run dev` | 開発サーバーを起動 |
| `npm run build` | 本番用にビルド(`dist/` に出力) |
| `npm run preview` | ビルド結果をローカルで確認 |
| `npm run lint` | Oxlint でコードをチェック |

## ディレクトリ構成

```
.
├── index.html
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx      # API を呼び出すボタン
│   ├── main.jsx     # エントリーポイント
│   └── styles.css
├── vite.config.js
└── package.json
```
