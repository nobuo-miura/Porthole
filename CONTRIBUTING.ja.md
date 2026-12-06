# Porthole への貢献

[English](CONTRIBUTING.md) | [日本語](CONTRIBUTING.ja.md)

関心を持っていただきありがとうございます。Porthole は小さく目的の絞られたツールで、
変更の判断基準は「接続のデバッグが速くなるか」の一点です。

## 始める前に

- **バグを見つけた場合** — バグ報告フォームから Issue を立ててください。バージョンと、
  実際に実行したチェックの内容が何より重要です。
- **プロトコルや機能を追加したい場合** — まず Issue を立ててください。意図的に対象外に
  しているものがあるため（後述）、コードを書く前に確認したほうが早く済みます。
- **セキュリティ上の問題を見つけた場合** — Issue は立てないでください。
  [SECURITY.ja.md](SECURITY.ja.md) をご覧ください。

### 対象外のもの

Porthole は認証を持たず、指示されたとおりに接続します。これは意図的な設計で、結果として
いくつかの方向性は対象外になります。ユーザーアカウント、チェック結果の永続化、定期実行や
常時監視、アラート通知です。それらが必要な場合に必要なのは監視システムであって、
Porthole ではありません。

## 環境構築

起動に必要なのは Go だけです。必要なバージョンは [go.mod](go.mod) に記載しており、CI も
`go-version-file` で参照します。実行するチェックに応じて、次のツールも必要です。

| ツール | 必要になる場面 |
|--------|----------------|
| [golangci-lint](https://golangci-lint.run/docs/welcome/install/local/) | `make lint` |
| Node（`npx` 経由） | `make tailwind`。UIを触る場合のみ |
| Docker | `make docker-build`、`make docker-up` |

```bash
git clone https://github.com/nobuo-miura/Porthole.git
cd Porthole
make run          # http://localhost:8080
```

## 通す必要があるチェック

```bash
make check        # Go側のCIゲート: gofmt、go mod tidy、build、vet、lint、テスト
make check-all    # 上記 + Tailwind CSS の同期確認（Nodeが必要）
make vulncheck    # 依存ツリーの既知脆弱性
```

`make check-all` で CI の Go と CSS のチェックをローカルでも実行できます。CI では
Docker イメージのビルド、スモークテスト、脆弱性スキャンも実行します。

`make fmt` はファイルを書き換えますが、`make fmt-check` は報告のみです。`check` は後者を
使うため、整形されていないコードを黙って直すのではなく失敗します。

## ディレクトリ構成

```
main.go                    HTTPサーバー、環境変数による設定
cli.go                     `porthole check` サブコマンド
internal/api/              HTTPハンドラ、リクエスト検証、履歴
internal/checker/          プロトコルごとに1ファイル + 共通のTLS/DSNヘルパー
web/                       index.html、app.js、生成された tailwind.css
tailwind/                  Tailwind の設定と、その入力になるカスタムCSS
docker/                    Dockerfile
deploy/ecs/                ECSタスク定義のサンプル
```

## プロトコルチェッカーを追加する

1. `internal/checker/<protocol>.go` を追加し、`Checker` を実装した型を定義します。

   ```go
   type FooChecker struct{}

   func (c *FooChecker) Check(ctx context.Context, req CheckRequest) CheckResult
   ```

2. [internal/checker/registry.go](internal/checker/registry.go) のマップに登録します。
   `mysql` と `mariadb` が同じチェッカーを共有しているように、別名があればそれも
   ここに追加します。
3. **`req.SSLMode` を尊重してください。** `tls.Config` を自分で組み立てるのではなく、
   [internal/checker/checker.go](internal/checker/checker.go) の `resolveSSLMode` と
   `tlsConfigForMode` を使います。そのプロトコルが対応するモードを宣言し、それ以外は
   平文で黙って接続せずエラーを返してください。リクエストに `uri` が含まれる場合は
   `checkSSLModeAgainstURI` で確認し、URI が `ssl_mode` と矛盾できないようにします。
   ここは最も差し戻しになりやすい箇所です。
4. **DSN / URI の組み立ては専用の関数に切り出してください。** `pgDSN`、`mysqlDSN`、
   `sqlServerDSN`、`amqpURI` と同じ形にし、
   [internal/checker/dsn_test.go](internal/checker/dsn_test.go) のようなテーブル
   ドリブンテストを付けます。接続文字列の形式に合わせてエスケープしてください。
   URL には `net/url`、ドライバに専用 API がある場合はその API を使います。`host:port` の
   形式を組み立てるときは、IPv6 アドレスを角括弧で囲む `req.Addr` を使ってください。
5. **適切な `Outcome` を返してください。** `OutcomeOK` には到達性の肯定的な証拠が必要です。
   UDP のように「開いている」と「フィルタされている」を区別できない場合は、
   `OutcomeOK` ではなく `OutcomeIndeterminate` を使います。
6. **`Detail` や `Error` にパスワードを入れないでください。** これらはUIに表示され、
   履歴にも残ります。
7. テストは同じディレクトリに追加してください。既存のテストは実サーバーではなく
   ローカルリスナーとフェイクを使っています。CI にデータベースはないので、その方針を
   維持してください。
8. **`README.ja.md` と `README.md` の両方**で、機能一覧と `type` の表を更新してください。

## フロントエンドのCSS

生成された `web/tailwind.css` はコミットしてあります。これにより `go build` も Docker
ビルドも Node を必要とせず、外向き通信のない Private Subnet でもUIが表示されます。
`tailwind/input.css` や `web/` 配下のマークアップを編集したら `make tailwind` を実行し、
生成されたCSSをコミットしてください。古いままだとCIが失敗します。

カスタムCSSは [tailwind/input.css](tailwind/input.css) にあり、必ず `@tailwind utilities`
より**前**に置く必要があります。順序が逆になると `hidden` などのユーティリティが
コンポーネント側のルールに負けます。

## ドキュメント

`README.ja.md` を正とし、`README.md` はその英語訳として扱います。`CONTRIBUTING` と
`SECURITY` も同じです。両方を同じコミットで同期してください。日本語の文章は
です・ます調で書きます。

## コミットとプルリクエスト

- コミットメッセージは [Conventional Commits](https://www.conventionalcommits.org/) に
  従います。`feat:` `fix:` `docs:` `refactor:` `test:` `chore:` `ci:` `deps:` `docker:` など。
- 利用者が気づく変更であれば、[CHANGELOG.md](CHANGELOG.md) の `## [Unreleased]`
  セクションに1行追加してください。依存の更新や内部リファクタリングは不要です。
- 1つのプルリクエストは1つの関心事に絞ってください。プロトコルチェッカーの追加とUIの
  刷新は別のプルリクエストです。
- 緑にするために lint ルールを無効化したり `//nolint` を足したり、テストをskipしたり
  アサーションを緩めたりしないでください。ルール自体が実態に合っていない場合は
  プルリクエストでそう書いてください。ルール側を直します。

## リリース

リリースはタグ起点で、メンテナのみが行います。`tag-release` ruleset がタグの作成者を
制限し、かつタグへの署名を要求するため、リリースには ruleset を bypass できる
リポジトリロールと、設定済みの署名鍵が必要です。

1. [CHANGELOG.md](CHANGELOG.md) の `## [Unreleased]` の内容を
   `## [X.Y.Z] - YYYY-MM-DD` の新しい見出しに移し、ファイル末尾の比較リンクを追加します。
2. 変更をリリース先の `main` に反映し、そのコミットをチェックアウトします。
3. `make release VERSION=vX.Y.Z` で署名付きタグを打ち、push します。送信先はローカルの
   `main` に設定したリモートで、未設定なら `origin` です。送信先を指定する場合は
   `RELEASE_REMOTE=github` のように渡してください。push に失敗した場合は、同じコミットから
   同じコマンドを再実行できます。

`v*.*.*` タグの push で Release ワークフローが動きます。`main` 上の安定版タグ
（`vX.Y.Z`）を対象に、
`linux/amd64` と `linux/arm64` のイメージを1回ビルドして
`ghcr.io/nobuo-miura/porthole` と `nobuomiura/porthole` の**両方**に push し、
provenance と SBOM を添付します。GHCR から匿名で pull できることを確認してから
GitHub Release を公開します。リリースノートには CHANGELOG の該当セクションを使い、
該当する内容がなければ GitHub が生成したノートを使います。

### 匿名 pull の確認が失敗した場合

ワークフローが `GITHUB_TOKEN` で公開したパッケージはこのリポジトリに紐付けられ、その
可視性を継承します。したがってリポジトリが public である限り、GHCR のパッケージは初回
push の時点で public になり、確認は自動的に通ります。

それでも失敗することはあります。リポジトリを private にした場合や、パッケージの可視性を
手で変更した場合です。その時点でイメージの push は完了しており、欠けているのは GitHub
Release だけです。GHCR のパッケージ設定で可視性を **public** に戻し、Actions の
**Re-run failed jobs** を実行してください。

## ライセンス

Porthole は MIT ライセンスです。貢献していただく場合、その内容も同じライセンスで
公開されることに同意したものとして扱います。
