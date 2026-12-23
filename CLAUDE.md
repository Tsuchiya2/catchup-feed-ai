# catchup-feed-ai — pulse transcribe worker(Phase 2 で解凍)

このリポジトリは pulse Phase 2 の Python 実装を担う。設計の正は親リポジトリの `docs/pulse-phase2-design.md`(特に §5・§7)と `docs/decisions.md`。実装がこれらと食い違う場合は実装が間違っている。ただし書籍 PDF の取り込み・検索は D-50 で廃止したため、設計書のその記述には従わない。

## 役割(運用中)

**transcribe worker**(`src/pulse_transcribe/`、CLI `pulse-transcribe`): Pi の Postgres の `jobs` テーブルを poll する。claim するのは **`kind='transcribe'` だけ**(起動時の再キューも同じ。他の kind の行には触れない)

- YouTube: 字幕取得(第2段)→ 失敗時 yt-dlp 音声取得 + faster-whisper(第3段)
- ポッドキャスト: enclosure mp3 ダウンロード + faster-whisper
- 結果を `articles.content` に保存(以降は backend の既存要約連鎖が処理)

## 制約(違反はレビューでブロック)

- **ゼロ円**: 有料 API・有料 SaaS 禁止。文字起こしはローカル faster-whisper(モデルは **large-v3-turbo**、D-11)のみ
- **プライバシー分界(C-12)**: 無料クラウド API に流してよいのは公開動画・公開ポッドキャスト由来のデータのみ
- **jobs 契約は backend が正**: status 遷移・attempts・SKIP LOCKED の意味論は backend の `internal/jobs` 実装に従う。Python 側で独自拡張しない
- **内部 RPC なし(C-4)**: プロセス間連携は Postgres 経由のみ。gRPC(proto/)は削除済みで、再導入しない
- **1夜の文字起こし上限は音源合計2時間**(D-14)。超過分は翌夜持ち越し。持ち越しは失敗ではなく **attempts を消費しない**(未着手ジョブを pending に戻す)。単体でフル予算を超える長尺だけ Permanent failed(足切り)
- **動画・音声の生ファイルは非永続**: 一時ディレクトリで完結し、成功・失敗どちらでも削除
- **このリポジトリは GitHub 公開・AGPL-3.0**。実 tailnet ホスト名・DSN・API キーをコミットしない(過去に実ホスト名の混入をレビューで差し戻した実績あり)。依存追加は AGPL-3.0 と両立するライセンスに限る
- コミットメッセージ・PR に Co-Authored-By 行を付けない

## 実行環境

- ホスト: M3 Mac(夜間バッチ、launchd。radio の 04:30 より前の 03:00 枠)。運用の起動は backend の `deploy/scripts/transcribe-run.sh`(`~/pulse/.env` を読む)が正で、`make run` は開発用ショートカット
- DB 接続: Tailscale 経由で Pi の Postgres(radio と同じ DATABASE_URL 方式)
- Python 3.14(`.python-version` / `requires-python >=3.14`)、パッケージ管理は uv 継続
- 完了条件は `make lint`(ruff + mypy strict)と `make test`。CI(`.github/workflows/ci.yml`)が同じ内容を回す。DB 統合テストは `TEST_DATABASE_URL` 未設定なら graceful skip
- デプロイ手順は `catchup-feed-backend/deploy/ai.md`(D-10 のユーザー要件: 他サービスとの連携方法まで含めて詳細に文書化)を正とする

## 旧コードの扱い(完了済み)

旧 EDAF 期の資産(proto/・cloudbuild.yaml・cloudrun-service.yaml・Dockerfile・旧 docs 等)は棚卸し(親リポジトリ `docs/ai-inventory.md`)に基づき **2026-07-06 に全削除済み**。復元が必要になったら git 履歴を参照する。コンセプトは継承、コードは選別。
