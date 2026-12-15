# pr-respond 一時 worktree モードの規定（正本）

`SKILL.md` 前提ゲート 6-2 で現在のブランチが PR の `headRefName` と一致しなかった場合（別ブランチまたは detached HEAD）にこの時点で Read し、以後の取得・衝突確認・一時 worktree 作成・状態確認・push 後の fast-forward 更新・後始末はすべて本ファイルに従う。`SKILL.md` の「散文提示」等の定義を引き継いだ同一コンテキストで適用する。

---

## 1. 取得と OID 照合

1. `git remote -v` から URL が `headRepositoryOwner.login/headRepository.name`（フォーク PR ではフォーク側）を指す remote を探し、`<remote>` として確定する。該当する remote が無ければその旨を示して中止する。
2. `git fetch <remote> refs/heads/<headRefName>` を実行し、失敗したら git の出力を示して中止する。
3. `git rev-parse FETCH_HEAD` と `headRefOid` を照合する。不一致なら `gh pr view <PR番号> --repo <owner>/<repo> --json headRefOid` を 1 回だけ取り直して再照合する（一致したら `headRefOid` を取り直した値で更新する）。再照合でも不一致ならリモート更新中の競合として中止する。

---

## 2. 衝突確認と一時 worktree 作成

1. `git worktree list --porcelain` で `refs/heads/<headRefName>` をチェックアウトしている別 worktree の有無を調べる。該当する別 worktree があればそのパスを控え、`git -C <別worktreeパス> rev-parse HEAD` と `git -C <別worktreeパス> status --porcelain` を確認する:
   - `git merge-base --is-ancestor <別worktreeのHEAD> <headRefOid>` が偽（先行または分岐）なら、未 push コミットと `headRefOid` 基準の判定が食い違うため中止する。
   - 一致または遅延かつ `status --porcelain` が非空（未コミット変更あり）なら、「別 worktree に未コミット変更があり、push 後に相手側で pull すると衝突しうる」旨を示し、「続行する」「中止する」の二択を散文提示で確認する（推奨は「中止する」— 相手側の作業との衝突を避けるため。`--confirm` の有無によらず回答を待つ）。
   - 一致または遅延かつ clean なら確認なしで続行し、最終報告で `git -C <別worktreeパス> pull --ff-only` を案内する。別 worktree 側への書き込みや `update-ref` は行わない。
2. どの worktree でも開かれていないローカルの `refs/heads/<headRefName>` が存在する場合、フォーク PR で名前だけ一致する無関係なブランチ（upstream が `<remote>` 以外を指すもの）を除いて `git merge-base --is-ancestor refs/heads/<headRefName> <headRefOid>` を確認し、偽（先行または分岐）なら中止する。ローカルの `refs/heads/<headRefName>` が `headRefOid` と一致していれば、push 成功後に fast-forward 更新する候補として記録する（遅れている・無関係・存在しない場合は更新対象にしない）。
3. 元の作業ツリーの実パス（`git rev-parse --show-toplevel`）、開始時の `HEAD`（`git rev-parse HEAD`）、`git status --porcelain` の出力を控える（後始末で元の作業ツリーが不変であることを検証するため）。
4. 一時領域に detached HEAD の一時 worktree を作成し、`$WT_DIR` の実パスを確定して**作業ルート**とする（以降のコマンド・プロンプトでは `$WT_DIR` を常に実パスへ展開して書く）:
   ```sh
   WT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/pr-respond-wt.XXXXXX")"
   git worktree add --detach "$WT_DIR" "<headRefOid>"
   ```
   作成に失敗した場合は、空ディレクトリが残っていれば削除し、git の出力を示して中止する。実行環境の権限・サンドボックス制約で作業ルート配下への編集が行えない場合も、後始末で削除して中止する。

---

## 3. 状態確認

次を満たすことを確認する。満たさなければ後始末を実行して中止する:

- `git -C "$WT_DIR" rev-parse HEAD` が `headRefOid` と一致し、`git -C "$WT_DIR" status --porcelain` が空である。
- push 先は第1節で確定した `<remote>` と `refs/heads/<headRefName>` とする。

---

## 4. push 成功後のローカル同名ブランチ fast-forward 更新

`SKILL.md`「push」節で push が成功して `headRefOid` と `git -C <作業ルート> rev-parse HEAD` の一致が確認できた場合、第2節で「どの worktree でも開かれておらず、開始時に `headRefOid` と一致していたローカル `refs/heads/<headRefName>`」が記録されていれば次で fast-forward 更新する:

```sh
git -C <作業ルート> update-ref refs/heads/<headRefName> <新HEADのSHA> <開始時のheadRefOid>
```

旧値指定により途中で他から更新されていれば安全に失敗するため、失敗時は無理に更新せず報告に記す。いずれかの worktree で開かれているブランチには `update-ref` を行わない。

---

## 5. 一時 worktree の後始末

前提ゲート 6 で一時 worktree を作成した場合のみ実行する。途中で止まった手順があれば、それ以降の手順を行わず、止まった手順・現在の状態・手動復旧手順を報告に書いて終了する。

1. **未 push コミットの保存**: push が成功しておらず、かつ一時 worktree 上に開始時の `headRefOid` から積まれた未 push コミットが残っている場合（`git -C "$WT_DIR" rev-parse HEAD` が開始時の `headRefOid` と異なる場合）、worktree 削除前に保存用ブランチを作成する（保存用ブランチ名の正本）:
   ```sh
   git -C "$WT_DIR" branch "pr-respond/<PR番号>-<HEADの7桁短SHA>" HEAD
   ```
   同名ブランチが既に存在する場合は末尾に `-<日時>`（`%Y%m%d%H%M%S`）を付けて作成する。ブランチ作成に失敗した場合は、未 push コミットの紛失を防ぐため worktree を削除せず止まり、`$WT_DIR` の実パスと `HEAD` SHA を報告する。
2. **一時 worktree の削除**: `git -C "$WT_DIR" status --porcelain` が空であることを確認する（空でなければ止まり、`$WT_DIR` の実パスと未コミット内容を報告する）。空であれば `git worktree remove "$WT_DIR"` で削除する。失敗した場合は止まり、`$WT_DIR` の実パスと git の出力を報告する。
3. **元の作業ツリーの不変確認**: 元の作業ツリーで `git -C <元作業ツリーパス> rev-parse HEAD` と `git -C <元作業ツリーパス> status --porcelain` を再取得し、第2節で控えた開始時の値と一致することを確認する。差分があれば「実行中に元の作業ツリーが変化した」警告を最終報告に明記する。

完了条件: 未 push コミットがあれば保存用ブランチが作成済みで、一時 worktree が削除済みであり、元の作業ツリーが不変であることが確認されている（または、止まった手順と手動復旧手順が報告に入っている）。
