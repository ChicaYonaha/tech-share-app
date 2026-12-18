# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

# TechShare ー　技術情報共有アプリ

## 概要
技術記事を投稿・閲覧・検索できるWebアプリケーションです。
学びをアウトプット・同じ志を持つ方たちと共有する場として設計しました。

## 主な機能
- 技術記事の一覧表示・詳細閲覧
- 記事の新規投稿・編集・削除
- タイトルや本文による記事検索
- Markdown形式での本文入力・プレビュー
- ログイン状態に応じた編集・削除操作の制御（簡易的なログイン機能）

## 画面(スクリーンショット)

###　記事一覧画面
![記事一覧画面](./docs/image/top.png)
### 記事詳細画面
![記事詳細画面](./docs/image/detail.png)
###　記事作成画面
![記事作成画面](./docs/image/create.png)

## 技術スタック
| 技術 | 選定理由・役割 |
|---|---|
| React | UIをコンポーネント単位で管理し、再利用しやすくするため |
| Vite | 開発サーバーの起動やビルドが高速で、開発効率を高められるため |
| Tailwind CSS | クラス名を使ってスタイルを効率よく記述できるため |
| React Router | ページ遷移やURLに応じた画面表示を実装するため |
| json-server | REST APIを使ったデータ取得・登録・更新・削除を実装するため |
| react-markdown | Markdown形式で入力された記事をHTMLとして表示するため |
| Context API | 複数のコンポーネントでログイン状態を共有するため |

## 工夫したポイント
- Atomic Designを意識したコンポーネント設計により、再利用性と保守性を高めた。
- カスタムフックに検索ロジックを分離し、コンポーネントの責務を整理した。
- Context APIを使用し、ログイン状態を複数のコンポーネントで共有できるようにした。
- ReactMarkdownを導入し、記事のMarkdown記法をプレビュー画面に反映できるようにした。
- 環境変数（VITE_API_URL）を利用し、ローカル環境と本番環境でAPI接続先を切り替えられるようにした。
- GitHubとVercelを連携し、ソースコードの更新に合わせて自動デプロイできる環境を構築した。

## 難しかったこと・解決したこと
| 課題 | 解決・対応 |
|---|---|
| Reactコンポーネント間のデータ受け渡し | propsやContext APIを使って状態を管理 |
| APIから取得したデータが表示されない | fetch処理やデータの状態を確認して修正 |
| 新規作成と編集の処理の違い | 三項演算子でURLとHTTPメソッドを切り替え |
| Markdownのリスト表示が崩れる | Tailwind Typographyを導入 |
| ローカルと本番環境でAPI接続先が異なる | 環境変数でURLを管理 |
| Vercel・Renderへのデプロイ | GitHubと連携し、フロントエンドとAPIをそれぞれ公開 |

## デモURL
- アプリ：[TechShare](https://tech-share-app-gules.vercel.app/)
- API：[記事データ](https://tech-share-app-6ma5.onrender.com/articles)

## ローカル環境での起動方法

### 1. リポジトリをクローン

```bash
git clone https://github.com/ChicaYonaha/tech-share-app
```
### 2. プロジェクトフォルダへ移動
```bash
cd tech-share-app
```
### 3.パッケージをインストール
```bash
npm install
```
### 4.環境変数を設定
プロジェクトのルートディレクトリに .env ファイルを作成し、以下を記述します。
```bash
VITE_API_URL=http://localhost:3000
```
### 5.APIサーバーを起動
ターミナルで以下を実行します。
```bash
npx json-server db.json
```
### 6.フロントエンドを起動
別のターミナルを開き、以下を実行します。
```bash
npm run dev
```
### 7.ブラウザでアクセス
以下のURLを開きます。
http://localhost:5173

##　今後追加したい機能
- いいね機能：記事一覧・詳細画面から記事を評価できる
- カテゴリー機能：React、CSS、JavaScriptなどで記事を分類する
- タグ機能：記事に複数のキーワードを付ける
- 並び替え機能：新着順・いいね順で記事を表示する
- ユーザー認証：ユーザーごとにログイン・投稿を管理する
- マイページ：自分が投稿した記事やいいねした記事を確認できる

**開発環境・動作環境**

- OS：Windows 11
- Node.js：v26系
- npm
- 使用エディタ：Visual Studio Code