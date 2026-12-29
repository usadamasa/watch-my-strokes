# watch-my-strokes

Webカメラで手元の紙を見守り、描画・手書きの練習にリアルタイムで短いコーチングを返すAIコーチのプロトタイプ。
[Issue #1](https://github.com/usadamasa/watch-my-strokes/issues/1) の原案に基づく。

```
映像(Webカメラ | シミュレーション)
  → 1〜2秒毎のJPEGスナップショット
  → 変化検知で足切り → クールダウン
  → マルチモーダルLLM(または モックコーチ)
  → 1つだけの短いアドバイス → TTSで読み上げ
```

- 要件の深掘り: [docs/requirements.md](./docs/requirements.md)
- 実行プラン: [docs/plan.md](./docs/plan.md)
- E2Eシミュレーション結果: [docs/simulation/report.md](./docs/simulation/report.md)

## セットアップ

必要なもの: [Bun](https://bun.sh) 1.4+(CIは `.github/actions/setup-bun` でピン留め)

```bash
bun install
```

Claude Code の sandbox 内では `bun install` が `tempdir: EPERM` で失敗する。
キャッシュをリポジトリ配下へ向けると通る。
`./tmp` は `.gitignore` に無く `biome ci` が走査するため、install 後にキャッシュを消す。

```bash
BUN_INSTALL_CACHE_DIR=./tmp/bun-cache bun install
rm -rf ./tmp/bun-cache
```

## 起動

```bash
# ターミナル1: APIサーバー (http://localhost:8787)
bun run dev:server

# ターミナル2: フロントエンド (http://localhost:5173)
bun run dev:web
```

ブラウザで http://localhost:5173 を開き、映像ソース(Webカメラ / シミュレーション)を選んで「開始」。
プレビュー上をドラッグすると紙領域をクロップできる。

### ポートが埋まっているとき

8787 は別のプロセスが常時 LISTEN していることがある。
サーバーが `EADDRINUSE` で起動しないときは、`lsof -nP -iTCP:8787 -sTCP:LISTEN` で使っているプロセスを確かめる。
Bun はポートの衝突も bind の拒否も同じ `EADDRINUSE` で報告するので、エラーだけでは見分けられない。
別のプロセスが使っていれば、サーバーのポートを `PORT` で変える。
フロントエンドのプロキシ先は `SERVER_PORT` に同じ値を渡して合わせる。
8791 と 5179 は E2E シミュレーションが使うので避ける。

```bash
# ターミナル1
PORT=8788 bun run dev:server

# ターミナル2
SERVER_PORT=8788 bun run dev:web
```

### コーチのプロバイダ

サーバー起動時に Anthropic SDK の認証情報が解決できるかを判定し、既定プロバイダを決める。

| 認証情報                                                                                                           | 挙動                                                                     |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `ANTHROPIC_API_KEY` または `ANTHROPIC_AUTH_TOKEN` を設定                                                           | Claude(既定 `claude-opus-5`)が画像を見てコーチングする                   |
| [`ant auth login`](https://github.com/anthropics/anthropic-cli) 済み(`~/.config/anthropic/` の OAuth プロファイル) | 同上。API キーを環境変数に置かずに済む。ログイン後はサーバーを再起動する |
| どちらもなし                                                                                                       | 決定論的なモックコーチ(開発・CI・シミュレーション用)                     |

| 環境変数                         | 挙動                                   |
| -------------------------------- | -------------------------------------- |
| `COACH_MODEL`                    | 使用モデルの上書き                     |
| `COACH_PROVIDER=mock\|anthropic` | 自動判定を無視してプロバイダを強制指定 |

`ANTHROPIC_API_KEY` が export されたままだと OAuth プロファイルより優先される。`ant auth status` でどの認証情報が使われるか確認できる。

## テスト・型チェック・リント

```bash
bun test           # 変化検知 / クールダウン / コーチエンジンの単体テスト
bun run typecheck  # tsgo (@typescript/native-preview) による型チェック
bun run lint       # Biome (リント + フォーマットチェック)
bun run format     # Biome による自動整形
bun audit          # bun.lock にある依存(推移的依存も含む)の既知の脆弱性の検査
```

## CI

`.github/workflows/ci.yaml` が Pull Request / merge queue で実行される:

| ジョブ          | 内容                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| Build           | tsgo 型チェック + Vite ビルド                                                                                |
| Test            | `bun test --coverage`(カバレッジはジョブサマリーに出力)                                                      |
| Lint            | `biome ci`(リント + フォーマットチェック)と `bun audit`(依存の脆弱性検査)                                    |
| Code Metrics    | scc による行数・複雑度の計測(ジョブサマリーに出力)                                                           |
| ci-status-check | 上記のいずれかが失敗したときだけ起動して失敗する集約ジョブ。ブランチ保護の required check にはこれを指定する |

`.github/workflows/vulncheck.yaml` は毎週月曜 9:00(日本時間)と手動起動で `bun audit` を実行する。
PR が無い間に公開された脆弱性を拾うためのもの。

## E2Eシミュレーション

カメラ・APIキー・人間の操作なしで全ループを検証する:

```bash
bun run simulate
```

ヘッドレスの Chrome がシミュレーション映像(徐々に描き進む線画/手書き)でセッションを実行し、
スクリーンショット・セッションログ・レポートを `docs/simulation/` に出力する。
サーバーは 8791、フロントエンドは 5179 で固定なので、どちらも空けておく。

ブラウザはマシンにインストールされた Google Chrome を使う(playwright-core の `channel: "chrome"`)。
Chrome の security fix はマシンの Chrome の更新で取り込む。playwright-core 同梱の Chromium は
修正版への追従が遅れるため使わない。別のブラウザを使うときは `CHROMIUM_PATH` に実行ファイルのパスを指定する:

```bash
CHROMIUM_PATH=/path/to/chrome bun run simulate
```

## Claude Code の sandbox 内で開発するとき

- サーバーの bind は `.claude/settings.json` の `sandbox.network.allowLocalBinding: true` で許可している。
  この設定は新しいセッションからしか効かない。設定を変えた後も `EADDRINUSE` が出るときは、セッションを開き直す
- node が無い環境では、型チェックとリントを次のコマンドで検証する

  ```bash
  bun ./node_modules/.bin/tsgo --noEmit -p apps/server/tsconfig.json
  bun ./node_modules/.bin/tsgo --noEmit -p apps/web/tsconfig.json
  bun ./node_modules/.bin/tsgo --noEmit -p scripts/tsconfig.json
  bun ./node_modules/.bin/biome ci .
  ```

- `bun run simulate` はマシンの Chrome を使うので、sandbox 内では起動できない。
  完走の確認は、ユーザーに `! bun run simulate` を打ってもらう
- ブラウザでの確認は chrome-devtools MCP を第一候補にする
