# devcontainer-typescript

Node.js・TypeScript のサンプルと、VS Code / Dev Container で共通に使える開発環境です。
ロックファイルを共有し、ローカル・コンテナ・CI で同じ依存関係を使います。

## 構成

| 項目           | 採用構成                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| Node.js        | 26.15.0（Active LTS、`.nvmrc`）                                                                               |
| npm            | 11.21.3（Node.js 同梱、`packageManager`）                                                                     |
| TypeScript     | 6.0.3、strict、NodeNext / ESM                                                                                 |
| テスト         | Vitest 5、V8 カバレッジ                                                                                       |
| 静的解析・整形 | ESLint 10 flat config / typescript-eslint / Prettier 3                                                        |
| コンテナ       | 公式 TypeScript / Node.js 26 + Debian 13 Trixie、非 root の `node` ユーザー                                   |
| CI             | GitHub Actions、`npm ci` → `npm run check` → `npm audit`（Linux / Windows / macOS、コンテナは amd64 / arm64） |

バージョンの選定理由・公式資料・脆弱性対応・検証状況は [開発環境の選定と検証](docs/toolchain.md) を参照してください。

## セットアップ

### VS Code / Dev Container（macOS / Windows / Linux）

1. Docker（macOS / Windows は Docker Desktop など）と VS Code **1.145.0 以降の安定版**（2026-11-05時点の最新版）、Microsoft の **Dev Containers** 拡張（`ms-vscode-remote.remote-containers`）を導入します。
2. リポジトリをクローンして VS Code で開きます。
3. コマンドパレットから **Dev Containers: Reopen in Container** を実行します。
4. `updateContentCommand` の `npm ci` が完了してから、拡張が利用可能になります。
5. **TypeScript: Select TypeScript Version → Use Workspace Version** でローカルの TypeScript を選択します。

コンテナは digest まで固定しています。設定やイメージを変更したときは **Dev Containers: Rebuild Container** を実行します。VS Code の設定は `.vscode/settings.json` に集約し、コンテナ固有の拡張導入だけを `.devcontainer/devcontainer.json` で指定しています。

ホストの OS による違い:

- **macOS**: Apple シリコンでは arm64、Intel では amd64 のイメージがビルドされます。どちらも CI でビルドと全チェックを実行しています。
- **Windows**: Docker Desktop の WSL 2 バックエンドを使います。リポジトリは WSL 側（例: `~/src`）にクローンして `code .` で開くか、**Dev Containers: Clone Repository in Container Volume** を使うと、ファイル操作と変更の監視（`npm run test:watch`）が安定します。Windows 側（`C:\`）に置いたままでも動作しますが、遅くなります。
- **改行コード**: `.gitattributes` で全ファイルを LF に固定しています。`core.autocrlf` の設定に関係なく、Windows でも LF でチェックアウトされます（CI で確認）。
- **`node_modules`**: 一部の依存は OS ごとのネイティブバイナリを含みます。ホストで `npm ci` したあとにコンテナで開いた場合（またはその逆）は、使う側でもう一度 `npm ci` を実行してください。コンテナの作成時には自動で実行されます。

### Live Share で共同編集する

コンテナには **Live Share**（`ms-vsliveshare.vsliveshare`）を導入済みです。誰かひとりがホストになり、ほかの人はゲストとして参加します。ホストは、手元の Dev Container（macOS / Windows / Linux）でも、GitHub Codespaces でも構いません。

ホストの手順:

1. 上の手順で Dev Container を開きます。Codespaces の場合は、GitHub のリポジトリページで **Code → Codespaces → Create codespace** を実行します（2コア / 4GB 以上）。
2. コマンドパレットから **Live Share: Start Collaboration Session** を実行し、GitHub か Microsoft のアカウントでサインインします。
3. 表示された招待リンクをゲストに共有します。
4. ゲストの参加時にはホストの承認が必要です（`liveshare.guestApprovalRequired`）。

ゲスト側に必要なのは Live Share 拡張を入れた VS Code（またはブラウザー）だけで、Docker や Node.js は不要です。ゲストの OS も問いません。補完・型エラー・ESLint 診断は、ホストのコンテナの言語サービスから提供されます。

- `.vsls.json` により、`.env` 系のファイルはゲストに公開されません。
- ゲストにデバッグやタスクの操作を許可する設定は、既定で無効です。ターミナルは読み取り専用で共有されます。
- コミットと push はホストが行います。Git と GitHub への認証はホストのコンテナのものが使われます（[Git と GitHub CLI](#git-と-github-cli)）。
- 保存時の整形（Prettier）と ESLint の自動修正は、ゲストの保存では動かない可能性があります。同じ構成の [devcontainer-python](https://github.com/tomohiroJin/devcontainer-python) では、ゲストの保存で整形が動かないことを確認済みです。このリポジトリでは未確認のため、コミット前にホストが `npm run format` と `npm run lint:fix` を実行してください。

設定の理由と未検証項目は [Codespaces と Live Share のホスト構成](docs/toolchain.md#codespaces-と-live-share-のホスト構成) を参照してください。

### Git と GitHub CLI

コンテナには Git、OpenSSH クライアント、**GitHub CLI（`gh`）**、curl、jq、less、nano、make、bash の補完が入っています。Git などは公式イメージに含まれるもので、`gh` だけを GitHub 公式の apt リポジトリから追加しています。

- **名前とメールアドレス**: VS Code がホストの `~/.gitconfig` をコンテナにコピーします。ホストで未設定の場合（Windows で設定が WSL と Windows の片側にしかない場合を含む）は、コンテナで `git config --global user.name` / `user.email` を設定してください。コンテナを作り直すと消えるので、ホスト側にも設定しておくと確実です。
- **HTTPS の認証**: VS Code がホストの認証情報をコンテナに中継します。うまくいかないときは、コンテナで `gh auth login` を実行し、続けて `gh auth setup-git` を実行すると、Git が `gh` の認証を使います。Codespaces では認証情報が最初から用意されています。
- **SSH でクローンした場合**: `/etc/gitconfig` で、`git@github.com:` の URL を HTTPS に読み替えています。ホストに SSH エージェントがなくても、上の HTTPS の認証で push できます。`.git/config` の URL は書き換えないので、ホスト側は SSH のままです。コンテナでも SSH を使う場合は、ホストで SSH エージェントに鍵を登録したうえで、`export GIT_CONFIG_SYSTEM=/etc/devcontainer/gitconfig-ssh` を設定します。github.com のホスト鍵は `/etc/ssh/ssh_known_hosts` に登録済みです。
- **既定値**: 日本語のファイル名をそのまま表示（`core.quotepath=false`）、`init.defaultBranch=main`、`diff.algorithm=histogram` など。ホストからコピーされた `~/.gitconfig` とリポジトリの設定が優先されます。
- **シェルの履歴**: 名前付きボリューム（`/commandhistory`）に保存するので、コンテナを作り直しても残ります。エイリアスは `gs`（`git status --short --branch`）、`gd`（`git diff`）、`gl`（`git log` の1行グラフ表示）です。
- **タイムゾーン**: ホストに環境変数 `TZ` があればその値、なければ `Asia/Tokyo` です。

### ローカル / クラウド環境

Docker を使わない場合も、Node.js と npm があれば開発できます。nvm を使う場合:

```bash
cd devcontainer-typescript
nvm install
nvm use
node --version # v26.15.0
npm --version  # 11.21.3
npm ci
npm run check
```

Node.js 26.15.0 に同梱の npm 11.21.3 を基準とします。npm のバージョンを変更済みなら `npm install --global npm@11.21.3` で揃えてください。`.npmrc` の `engine-strict` により、対象外の Node.js では通常のインストールに失敗します。npm は `packageManager` で指定し、`npm run check:runtime` と CI でバージョンの一致を検証します。クラウド環境でも、同じ Node.js / npm とロックファイルを使ってセットアップできます。

`engines.node` の `>=26.15.0 <27` は依存導入を許容する範囲です。一方、再現性を確保するため、`npm run check` は **Node.js が `.nvmrc` とパッチまで完全一致し、npm が `packageManager` と完全一致すること**を要求します。たとえば Node.js 26.16.0 では `npm ci` が通っても `npm run check` は失敗します。開発時は `nvm use` で指定版へ揃え、採用バージョンを更新するときは関連設定をまとめて変更してください。

## 開発コマンド

```bash
npm run build         # src の実装だけを dist/ に出力（宣言・ソースマップ付き）
npm run typecheck     # 実装・テスト・Vitest 設定の型チェック
npm test              # 全テストを1回実行
npm run test:watch    # 変更を監視
npm test -- src/index.test.ts # 特定ファイルの実行
npm run test:coverage # text / coverage/index.html / lcov.info
npm run lint
npm run lint:fix
npm run format
npm run format:check
npm run check:runtime # .nvmrc / packageManager と実行環境の一致を確認
npm run check         # 実行環境・型・Lint・整形・テスト/カバレッジ・ビルド
npm audit             # 開発依存を含む監査
```

TypeScript は `npm run typecheck` または `npx tsc` で実行してください。コンテナには別バージョンのグローバル `tsc` も含まれるため、`tsc` の直接実行は避けます。

カバレッジの最低値は statements / branches / functions / lines 各90%です。Jest から移行しているため、`--runInBand` などの Jest 固有オプションは使いません。

Node.js でそのまま実行できる ESM を生成します。TypeScript の相対 import にも出力先の `.js` 拡張子を指定します（例: `import { add } from './index.js'`）。テストでは `vitest` から `test` / `expect` / `vi` 等を明示的に import します。

## VS Code から実行・デバッグ

コンテナに必須拡張として ESLint、Prettier、公式 **Vitest**（`vitest.explorer`）を導入します。補完にはワークスペースの TypeScript を使い、保存時の整形は Prettier、修正は ESLint に統一しています。VS Code 1.145.0 の公式設定定義に合わせ、非推奨の `typescript.tsdk` などから `js/ts.tsdk.path` / `js/ts.tsdk.promptToUseWorkspaceVersion` へ移行しています。自動 import は相対パスと `.js` 拡張子に揃え、ファイル移動時には import を自動更新します。

- **Testing** ビュー: テストの検出、単体実行、Debug Test、継続実行、カバレッジ付き実行を利用します。
- **Tasks: Run Task**: `npm: typecheck` / `npm: test` / `npm: check`。ビルドは既定の Build Task でも実行できます。
- テストファイルを開いて **Run and Debug → Debug current test (Vitest)**: 現在のテストをブレークポイント付きで実行します。
- **Debug compiled entry**: ビルド後の `dist/index.js` を起動し、ソースマップで `src/index.ts` に対応付けます。サンプルは関数の export のみなので出力はありません。開始位置で停止する設定です。

cSpell と markdownlint は任意の推奨拡張です。Live Share はコンテナに導入済みで、ローカルでは推奨拡張として案内します。日本語言語パック、Excel viewer、Git 履歴表示等は個人の必要に応じて導入してください。Git / npm scripts / import 補完 / Markdown プレビューは、まず VS Code の標準機能を使います。以前の Jest 拡張2種とその設定は撤去しました。

GUI のテスト検出・ブレークポイント停止等の確認手順と未検証項目は [検証状況](docs/toolchain.md#検証状況) に記載しています。

## 依存関係とセキュリティの保守

- `package.json` と `package-lock.json` は一緒に更新・コミットします。通常の導入は `npm ci`、意図した更新時だけ `npm install` を使います。
- Dependabot は npm / GitHub Actions / Dockerfile を週次確認します。Vitest と coverage provider、ESLint 関連をまとめて更新します。
- CI はホスト側のチェックを Linux / Windows / macOS で実行し、Dev Container のビルド・非 root 実行・Node.js 本体/ヘッダー/npm の整合性・同梱ツール（Git / GitHub CLI）を amd64 と arm64 で検証します。Dockerfile のイメージ更新で `.nvmrc` 等とバージョンがずれた場合は CI が失敗するため、関連設定を同じ PR で更新してください。
- Dependabot は Node.js イメージと `.nvmrc` を同時には更新しません。Node.js イメージ更新 PR では、必要に応じて `.nvmrc`・`packageManager`・関連設定を手動で揃え、CI が成功してからマージします。digest だけの更新など、実行バージョンが変わらなければ整合性チェックは通ります。
- Node.js イメージの更新時は `/usr/local/` のファイル構成・権限・シンボリックリンクの変更も確認します。配布物全体をコピーして本体・ヘッダー・npm を揃えていますが、将来追加されるファイルによる開発ツールへの影響を CI だけですべて検出できるとは限りません。
- 更新 PR では公式の互換性表を確認し、`npm ci && npm run check && npm audit` を実行します。Node.js の変更時は `.nvmrc`・`engines`・`@types/node`・コンテナ・README の整合性も確認します。
- npm の `overrides` は使っていません（minimatch 用の一時 override は上流対応により2026-12-16に削除）。override は Dependabot で更新されないため、追加する場合は削除条件を記録します。経緯は [脆弱性対応](docs/toolchain.md#脆弱性対応) を参照してください。
- GitHub の Dependabot alerts / security updates はリポジトリ設定で有効化してください。設定ファイルの追加だけでは有効化を保証しません。

## ライセンス

[MIT](LICENSE)
