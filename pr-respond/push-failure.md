# pr-respond push 失敗時の扱い（正本）

`SKILL.md`「push」節で push が失敗した（原因を問わない）場合にこの時点で Read し、原因別の再開案内を報告して中止する。

---

## 共通の扱い

「git への態度」どおり履歴操作をせず中止し、返信は 1 件も投稿しない（SHA が確定しないため）。その場モードではコミットがローカルブランチにそのまま残り、一時 worktree モードでは `temp-worktree-mode.md` 第5節「一時 worktree の後始末」で保存用ブランチ（`<保存用ブランチ名>`）へ保存してから一時 worktree を削除する。

## 原因別の再開案内

- **non-fast-forward（remote が先に進んでいる）**: remote の状態と再開手順を報告する（その場モードは `git pull --rebase` と push、一時 worktree モードは最新の `headRefName` へ後始末で作成した保存用ブランチのコミットを `cherry-pick` または rebase して push。リモート反映後に再実行すれば、当該スレッドは未対応のまま再び候補に出て、対処判定で妥当（修正済み）となり返信のみを行える）。
- **それ以外（認証切れ・push 権限なし・ブランチ保護・ネットワーク断）**: git の出力をそのまま示し、原因の解消後に再実行（一時 worktree モードで fast-forward 可能な状態なら `git push <remote> <保存用ブランチ名>:refs/heads/<headRefName>` してから再実行）するよう案内する。
