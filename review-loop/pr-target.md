# review-loop PR 対象時の前提確認と差分取得（正本）

`SKILL.md` Step 1 のポインタから、対象が PR（番号または URL）のときに読む。

1. **git 環境と `gh` の確認**: PR 対象は git リポジトリ内での実行を前提とする。非 git 環境（`git rev-parse --git-dir` が失敗）なら対象リポジトリのチェックアウト内で再実行するよう案内して止める。git 環境なら続けて `gh` の存在と認証を確認し（`command -v gh` と `gh auth status`）、不可なら導入（Homebrew 環境では `brew install gh`、それ以外は GitHub CLI 公式の導入手順）とログイン（`gh auth login`）を案内して止める。いずれかで止める場合も、初回実行なら `SKILL.md` Step 1 手順 1 の途中中止規定に従って中止し、`--resume` 実行中なら `$REVIEW_DIR` を残置する失敗停止として `SKILL.md` Step 6 へ進む。
2. **PR 情報の取得**: `gh pr view <番号または URL> --json title,body,headRefName,baseRefName,url` で PR の題名・本文・head/base ブランチ・URL を取得する。題名と本文は Step 1 手順 4 の前提材料（要求仕様・改定趣旨の根拠）としてブリーフへ渡す。コマンドが失敗した場合は、初回実行ならエラー内容と復旧手順を示して中止（PR 指定誤りが疑われる場合は散文提示で再指定を確認）し、`--resume` 実行中なら `$REVIEW_DIR` を残置する失敗停止として `SKILL.md` Step 6 へ進む。
3. **初回と修正以降の差分取得**:
   - 修正には PR ブランチのチェックアウトが前提であり、`headRefName` と `git branch --show-current` が一致すればチェックアウト済みとみなす。未チェックアウト時の終了判定と優先順位の正本は `SKILL.md` Step 3 手順 3 に従う。
   - 初回（`--resume` かつ PR ブランチチェックアウト済みの場合を除く）は `gh pr diff <番号または URL>` で差分を取得して `$REVIEW_DIR/round-1.patch` へ書き出す（未チェックアウト時は `--resume` でも `gh pr diff` を使う）。`gh pr diff` が失敗した場合は手順 2 と同じ失敗分岐に従う。
   - 修正を行った以降のラウンド（およびチェックアウト済みでの `--resume` Round 1）は、`gh pr diff` がローカルの未 push 修正を含まないため、base ブランチとの分岐点比の差分へ切り替える。手順: 既存の git remote が PR のリポジトリを指していればその remote を使い、無ければ PR の `url` のホスト部を維持したリポジトリ URL（`https://<host>/<owner>/<repo>`）から `git fetch <remote または URL> <baseRefName>` を実行する（`git fetch` に失敗した場合は失敗停止として `SKILL.md` Step 6 へ進む）。取得後、`git merge-base FETCH_HEAD HEAD` を求め、`git diff <分岐点>` ＋未追跡ファイルを `$REVIEW_DIR/round-<r>.patch` へ書き出す（base の進行分を差分に混入させない）。

完了条件: `gh` の認証が確認され、PR の前提情報・差分ファイル・チェックアウト状態が確定している。または復旧手順を示して中止しているか、失敗停止として `SKILL.md` Step 6 へ進んでいる。
