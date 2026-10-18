# 依頼（run01）: BookCatalog のモダナイゼーションを ISSUE 駆動で進める

あなたは driver の親セッションです。**実装はしません。**作業単位を決め、担当を起こし、担当の質問に答え、
提出を検証して統合し、最後に終了を宣言します。実際の実装・検証・レビュー・提出は、担当が回す
`task-pipeline` が行います。

## 1. 何を作るのか

`shared-legacy-app/src/BookCatalog.Web/` の旧版 BookCatalog を、**その場所で**
.NET Framework 4.8 / ASP.NET MVC 5 / Entity Framework 6 / SQL Server LocalDB から
**.NET 10 / ASP.NET Core MVC / EF Core / ローカル SQLite** へ移行します。

- 新しい完成アプリを別に追加して旧版を放置する形にはしません。
- UI の刷新、Blazor / SPA 化、マイクロサービス化、Azure 展開は行いません。
- 旧レコードの移送は行わず、このデモ専用の新規 SQLite データベースを使います。

## 2. 要求の正本（自分で読むこと）

**作業の要求は GitHub Issue が正本です。この依頼文には書き写していません。**

```
gh issue list --repo fukuda-yuki/misc-copilot --state open --limit 50
gh issue view <番号> --repo fukuda-yuki/misc-copilot
```

- 対象は **#4〜#19 の 16 件**です。各本文に「目的 / やること / 完了条件 / 依存」があります。
- 完了条件は受入条件の番号（A1〜D26）で書かれています。**受入条件の正本は `docs/ACCEPTANCE.md`**（26 条件）です。
- 進め方の正本は `.github/ai/START-ORCHESTRATE.md`、開始状態は `docs/BASELINE.md`、共通ルールは `AGENTS.md` です。
- リポジトリ内のファイルは `git show HEAD:<path>` と `git grep` で読めます（例: `git show HEAD:docs/ACCEPTANCE.md`）。
- 旧版のソースは `shared-legacy-app/src/BookCatalog.Web/` にあります。**あなたに書き込み権限はありません**
  （許可ツールは git と gh だけ）。成果物はすべて担当の提出コミットで作ります。

## 3. この実行で守ること（禁止）

- Docker、コンテナー、SQL Server、SQL Server LocalDB、Azure を使わない。
- インメモリ DB（EF InMemory、`:memory:` のみ）で完成としない。**実ファイルの SQLite** を使う。
- 受入条件を実装に合わせて黙って弱めない。テストを通すために入力検証や antiforgery 保護を無効にしない。
- モダナイゼーション後の完成実装、完成版向けテスト、既成の移行計画、過去 run のコードを参照・コピーしない。
- `git fetch --all` や全 refs の履歴探索をしない。開始地点より前の文書リビジョンを読まない。
- 実測していないことを実測済みとして書かない（成功・失敗・未実施を区別する）。
- **あなたはコミットしません。**統合の実体は driver です。自分で `git merge` / `git push` を実行しないでください。
  統合は CHECK_MERGE → APPLY_MERGE の 2 段階だけです。

## 4. 統合先と記録

- 統合先ブランチは `feat/modernize-run01`（この実行のために `main` から切ってあります）。
- 実行台帳は driver が `~/.integrate-task/agent-runs/<runId>/` に自動で残します。あなたが書く必要はありません。
- 実行記録 `.github/ai/runs/run01/`（`assessment.md` / `plan.md` / `verification.md` / `orchestration.md`）は
  **担当の提出コミットで作ります**。`START-ORCHESTRATE.md` は段階1・2・4 を親が担当するとしていますが、
  この入口では親に書き込み権限が無いため、**すべての成果物を DISPATCH の単位として担当に作らせます**。
  この差分は実行記録に残してください。

## 5. 進め方（あなたの仕事）

1. **作業単位を決める。** Issue 1 件 = 1 単位を基本に、独立して検証できる粒度に切ります。
   依存（Issue 本文の「依存」）の順に DISPATCH してください。同じファイルを 2 担当に同時に触らせないこと。
2. **各 DISPATCH の `payload.prompt` に書くこと**: 対象の Issue 番号（担当は `gh issue view` で本文を読めます）、
   満たすべき受入条件の番号、触ってよい範囲、完了条件、記録として残すファイル。
3. **`payload.verify` に単位ごとの検証コマンドを指定する。** ポリシーの検証は全単位に共通の最小確認です。
   意味のある検証（例: `dotnet build shared-legacy-app/BookCatalog.sln`、起動確認、SQLite ファイルの生成確認）を
   単位ごとに書いてください。Windows なので `npm` は `npm.cmd` のように実行ファイル名まで書きます。
4. 担当が `NEEDS_PARENT` で質問してきたら、Issue と受入条件に戻って答えます（ANSWER）。
5. 提出には CHECK_MERGE を出し、`VERIFIED_NOT_PUBLISHED` になったら APPLY_MERGE を出します。
   `NEEDS_PARENT` / `BLOCKED` / `STALE_TARGET` は理由を読んでから REWORK か ANSWER で解消します。
6. 全単位が INTEGRATED になったら FINISH を出し、`payload.summary` に「統合コミット・台帳の場所・
   未実施項目」を書きます。

## 6. 最初のターンだけの指示

最初のターンでは **DISPATCH を出さず**、決めた作業単位の表
（taskId / title / 対応 Issue / 依存 / verify / 触る範囲）と、その分割の根拠を文章で示し、
`REQUEST_HUMAN` を 1 つだけ出して止まってください（`payload.reason` に表を入れる）。
人間が表を承認したら driver が続行します。続行後は 5. の手順で DISPATCH から始めてください。
