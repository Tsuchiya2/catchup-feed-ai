# catchup-feed-ai

**catchup-feed**(ニュースアグリゲータだった初代 catchup-feed の後継)の Python コンポーネント。catchup-feed は「毎朝10〜15分の音声ラジオ番組をポッドキャストアプリに配信する個人向けシステム」で、目的は **手と目が塞がった時間に、毎朝のキャッチアップを耳で届ける** こと。

このリポジトリはその **YouTube / ポッドキャストの文字起こし** を担い、M3 Mac 上で夜間バッチ(launchd)として動く。Pi 上の Go backend とは Postgres 経由でのみ連携する(内部 RPC なし)。

設計の正は親リポジトリの `docs/pulse-phase2-design.md`(特に §5・§7)と `docs/decisions.md`。実装がこれらと食い違う場合は実装が間違っている。

![Catchup Feed の処理フロー。RSS・YouTube・ポッドキャスト・Web の各ソースから自動収集し、AI が日本語化・要約・台本生成を行い、VOICEVOX で音声化して各プラットフォームへ届ける](docs/images/system-overview.webp)

図のうち本リポジトリが担うのは **左端の YouTube / ポッドキャストを記事と同じ土俵に載せる部分**で、faster-whisper で文字起こしして `articles.content` に入れたあとは backend の既存要約連鎖に合流する。中央の要約・台本生成・音声合成は [catchup-feed-backend](https://github.com/Tsuchiya2/catchup-feed-backend) の担当。

## このリポジトリの役割

**transcribe worker**(`src/pulse_transcribe/`)が Pi の Postgres の `jobs` テーブルを poll する。claim するのは `kind='transcribe'` だけで、他の kind には触れない。YouTube / ポッドキャストを **faster-whisper** で文字起こしして `articles.content` に保存し、以降は backend の既存要約連鎖が処理して毎朝のラジオに記事と同列で合流する。

### 設計原則(catchup-feed から継承)

- **単一ユーザー右サイズ**: gRPC / Prometheus / マイクロサービス分割などの過剰な基盤は持たない。プロセス間連携は Postgres 経由のみ(C-4)。
- **ゼロ円運用**: 有料 API・有料 SaaS 禁止。文字起こしはローカル faster-whisper のみ。
- **プライバシー分界(C-12)**: 無料クラウド API に流してよいのは公開動画・公開ポッドキャスト由来のデータのみ。このリポジトリが扱うのは公開データだけで、文字起こしもローカルで完結する。

## 技術スタック

`pyproject.toml` を正とする。

| 項目 | 内容 |
|---|---|
| 言語 | Python **3.14**(`.python-version` / `requires-python >=3.14`) |
| パッケージ管理 | [uv](https://docs.astral.sh/uv/) |
| 文字起こし | faster-whisper `>=1.2.1`(モデル: large-v3-turbo, D-11) |
| メディア取得 | yt-dlp `>=2026.7.4`(YouTube 字幕 + 音声ダウンロード) |
| DB ドライバ | psycopg[binary] `>=3.3.4`(Pi PostgreSQL) |
| 設定 | pydantic-settings `>=2.14.2` |
| ロギング | structlog `>=26.1.0` |
| Lint / 型 | ruff `>=0.15.21` / mypy `>=2.2.0`(strict) |
| テスト | pytest `>=9.1.1` + pytest-cov |
| CI | GitHub Actions(uv + ruff + mypy strict + pytest) |

## セットアップ

```sh
make dev     # uv sync --all-extras(dev 依存込み)
```

環境変数はプロセス環境変数、またはカレントディレクトリの `.env` から `pydantic-settings` が読み込む(`.env` は gitignore 済み)。

```sh
cp .env.example .env   # DATABASE_URL 等を記入(キー一覧とコメントは .env.example 参照)
```

> 注意: 旧 catchup-feed 時代の `.env`(gRPC/OpenAI 系の変数入り)が残っていると
> それが読まれて `database_url Field required` で落ちる。心当たりがあれば退避・削除する。

## 実行

### transcribe worker

```
jobs poll(SKIP LOCKED claim、意味論は backend internal/jobs が正)
 ├─ youtube:  字幕取得(公式→自動生成)→ 取れなければ yt-dlp 音声 + faster-whisper
 └─ podcast:  enclosure ダウンロード + faster-whisper
 → articles.content に UPDATE → MarkDone(失敗は attempts 上限3で failed)
```

**運用・手動検証の正は deploy 資材のラッパー**(catchup-feed-backend の `deploy/ai.md` 5章):
`~/pulse/bin/transcribe-run.sh --deadline <近い時刻>` — `~/pulse/.env` を読み込むのでこのリポジトリ側に `.env` を置く必要はない。

`make run` は **開発用ショートカット**で、設定はカレントディレクトリの `.env`(なければ環境変数)から読む。

```sh
make run                        # = uv run pulse-transcribe(--deadline 04:15)
make run ARGS="--deadline 06:00"
```

- モデルは faster-whisper **large-v3-turbo**(D-11)。初回実行時に自動ダウンロード(無料)
- **D-14**: 1回の実行で文字起こしする音源は合計2時間まで(`NIGHTLY_BUDGET_SECONDS`)。残予算に収まらないジョブは **attempts を消費せず** pending に戻し、その夜は以降 claim せず正常終了(翌夜は先頭からフル予算で処理)。単体で2時間を超える長尺は足切りで failed(§5.3)
- **実行時間ガード**: `--deadline HH:MM`(既定 04:15)を過ぎたら新規 claim を止めて終了。処理途中のジョブは完遂する(radio 04:30 を侵食しない)
- 音声・動画ファイルは一時ディレクトリで完結し、成功・失敗どちらでも削除される

## 環境変数

詳細とコメントは `.env.example` が正。

| 変数 | 既定 | 説明 |
|---|---|---|
| `DATABASE_URL` | (必須) | Pi の PostgreSQL(Tailscale 経由、radio と同じ方式) |
| `WHISPER_MODEL` | `large-v3-turbo` | faster-whisper モデル(D-11) |
| `WHISPER_DEVICE` / `WHISPER_COMPUTE_TYPE` | `auto` / `auto` | CTranslate2 実行設定(CPU 高速化は `int8`) |
| `NIGHTLY_BUDGET_SECONDS` | `7200` | D-14: 1夜の音源合計上限(秒) |
| `POLL_INTERVAL_SECONDS` | `10` | jobs poll 間隔 |
| `LOG_LEVEL` | `INFO` | ログレベル |
| `TEST_DATABASE_URL` | (未設定で skip) | 実 Postgres 統合テストのゲート |

`--deadline HH:MM`(既定 04:15)は環境変数ではなく CLI 引数。

## 開発

```sh
make dev     # uv sync --all-extras
make test    # pytest -v --cov=src
make lint    # ruff check + mypy(strict)
make format  # ruff check --fix + ruff format
```

テストは DB・ネットワーク・Whisper モデルをモックした単体テストが基本。実 Postgres での検証(`tests/test_db_integration.py`)は backend と同じ流儀で `TEST_DATABASE_URL` 設定時のみ実行される(専用スキーマを作るため開発用 DB を指してよい)。

CI(`.github/workflows/ci.yml`)は uv で依存を同期し、ruff + mypy(strict)+ pytest を実行する。DB 統合テストは `TEST_DATABASE_URL` 未設定のため CI では graceful skip される。

## ライセンス

本リポジトリは **GNU AGPL-3.0(or later)** で公開する。

| ファイル | 内容 |
|---|---|
| [`LICENSE`](LICENSE) | AGPL-3.0 の全文(**逐語のまま**。GitHub 等の自動ライセンス判定を通すため一切加筆しない) |
| [`NOTICE`](NOTICE) | 本プロジェクトの著作権表示と AGPL 適用告知 |

パッケージメタデータにも `license = "AGPL-3.0-or-later"`(PEP 639)として宣言しており、ビルドした wheel には `LICENSE` と `NOTICE` が同梱される。

旧 catchup-ai(Cloud Run 上の gRPC AI サービス)のコードは Phase 2 の減量で削除済み。経緯は親リポジトリの `docs/ai-inventory.md` を、必要なら git 履歴を参照。
