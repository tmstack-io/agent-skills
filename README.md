# agent-skills

自作コーディングエージェント用の**汎用**スキルの正本リポジトリ。基本のベース運用は Claude Code（`~/.claude/skills/` からは各スキルディレクトリへのシンボリックリンクで参照する）で、codex 等の他ハーネスでも動く。Claude Code 専用スキル（memory-dream）は [claude-skills](https://github.com/tmstack-io/claude-skills) を参照。

## 使い方（新しいマシンでの展開）

### Claude Code（シンボリックリンク運用）

```sh
git clone git@github.com:tmstack-io/agent-skills.git <任意のパス>
cd <任意のパス>
for s in "$PWD"/*/; do
  [ -f "${s}SKILL.md" ] && ln -s "${s%/}" ~/.claude/skills/"$(basename "$s")"
done
```

### Claude Code 以外のハーネス（codex / grok 等・シンボリックリンク運用）

Claude Code 以外のハーネスは、Antigravity を除き、ハーネス横断の標準配置 `~/.agents/skills/` を参照する。ここに張れば codex / grok 等が共通で読める:

```sh
cd <クローン先のパス>
for s in "$PWD"/*/; do
  [ -f "${s}SKILL.md" ] && ln -s "${s%/}" ~/.agents/skills/"$(basename "$s")"
done
```

### Antigravity（agy・シンボリックリンク運用）

Antigravity（`agy`）は `~/.agents/skills/` を読まず、`~/.gemini/config/skills/` を読む（`npx skills` の Antigravity 向けインストール先と同じ）。Antigravity で使う場合はこちらに張る。`~/.gemini/skills/` に張ったスキルは、`~/.gemini/config/skills/` にスキルが入ると読まれなくなる:

```sh
cd <クローン先のパス>
mkdir -p ~/.gemini/config/skills
for s in "$PWD"/*/; do
  [ -f "${s}SKILL.md" ] && ln -s "${s%/}" ~/.gemini/config/skills/"$(basename "$s")"
done
```

### npx skills（パッケージマネージャ配布）

[vercel-labs/skills](https://github.com/vercel-labs/skills) の `npx skills` でもインストールできる（GitHub がレジストリ。Claude Code / Codex を含む多数のハーネスに対応）:

```sh
npx skills add tmstack-io/agent-skills                    # 対話ピッカーで選択
npx skills add tmstack-io/agent-skills --skill plainify   # 単体指定
```

注意: `npx skills add` は**スキルディレクトリ単体のコピー**を配置する。シンボリックリンク運用と併用すると同名エントリが衝突するため、マシンごとにどちらか一方の運用に統一する。

## 収録スキル

| スキル | 概要 |
|---|---|
| code-sweep | 書きたてのコードから不要なコメント・docstring（自明コメント・変更ナラティブ・開発時の事情等）を検出・削除。引数なしでセッション生成物の後処理（文書の整形は publish-polish） |
| deep-pr-review | GitHub PR の高精度レビュー（多エージェント＋ハーネス、モデルの順で選ぶ異系統モデルの外部独立レビュー＋architect メタ検証を統合レビュー1本に集約。固定既定なし・TUI マルチプレクサ内または T3 Code 上で実行・投稿は pr-comment） |
| figma-to-code | Figma デザインをコードベースへ 1:1 実装（PC/SP の対応表と一括キャッシュを先に作り、セクション単位で実装と実機スクリーンショット照合を反復） |
| grounded-review | 現行の要求仕様・改定趣旨・既存フレームワーク構造に根ざし、過剰設計や趣旨逸脱を抑止しながらコード変更と仕様文書（要件定義書・設計書・仕様書・ADR等）を2軸分離でレビュー（前提ブリーフ固定＋不確定時の停止ガードレール＋出口の抑止ゲート・読み取り専用・他スキル依存なし） |
| impact-investigation | CVE・指摘・バグ報告起点の影響範囲調査レポート生成（調査と修正を分離。`--for <読者>` で指定読者向けの平易なレポートに） |
| maestro | 実行エージェント本体を非実装の指揮者に固定し、実装・調査を奏者（サブエージェント、無い環境では指揮者と同系統ハーネスのペイン。ロールの値を `<CLI名>=<モデル>[@<エフォート>]` とすれば指定ハーネスのペイン。TUI マルチプレクサの外で T3 Code 上なら T3 Code の委譲）へ委譲するセッションモード（`--deep` / `--fast` で検収深度を上書き） |
| matt-flow | mattpocock/skills の開発フロー（grill-with-docs → to-spec → to-tickets → implement）を grilling 後の規模判定で振り分けて実行するルーター（保留あり→案内して停止、複数チケット規模→spec とチケット作成まで、1セッション規模→seam と検証方法の合意・軽量 spec・実装・2軸レビューまで。`--ticket` でチケット1枚を実装。setup 有無を問わず稼働・コミットはしない） |
| plainify | AI 生成の難解な文章を平易化する事後リライト（言語非依存の普遍規則＋言語別規則。言語別規則は現在日本語を収録。既定は意味厳守、`--for <読者>` で指定読者への読者適応、`--auto` で整形前確認を自動確定。GitHub PR / issue も入力可） |
| pr-comment | 同一セッションの deep-pr-review 統合レビューから、ユーザーが選んだ指摘だけを GitHub PR のレビューコメントとして投稿（publish-polish → plainify の2段で公開整形・行アンカー／会話コメント） |
| pr-recheck | 投稿済みの指摘コメントが PR の新しい head で解消されているかを検証（修正検証）し、判定つきの返信を投稿（既定は推奨を自動実行、`--confirm` で二段確認。解消・方針了承は resolve 併実施。セッションを跨いで動作） |
| pr-respond | 自分が著者の PR に付いたレビュー指摘（人間・bot）を対処判定（妥当 / 不当 / 要判断）し、妥当分をレビュー指摘ごとに修正・軽量検証・自律レビュー＆修正ループ（既定は独立サブエージェント、`--cli` で外部モデル・TUI/T3 経路対応、`--max-rounds` で上限指定）・コミット・push、妥当分には修正コミット、不当分には理由の返信を投稿する著者側スキル（既定は推奨を自動実行、`--confirm` で二段確認。要判断は報告のみ。resolve はしない。セッションを跨いで動作） |
| publish-polish | 公開予定のドキュメント・コードコメントを初見の読者に成立する公開品質へ書き換え（漏えい疑いは警告のみ。`--style` で文体・体裁・構成の磨き込みも提案、`--auto` で承認を自動化） |
| review-loop | 実装者とは別ハーネス（別 provider）かつ別モデル系統のレビュアーへ grounded-review を委譲し、指定重要度以上（既定 medium＝C/H/M）がゼロ（GREEN）になるまでレビュー→指摘監査・修正・検証→再レビューを反復する品質ゲート（TUI 経路優先・T3 経路両対応・同系統縮退なし・不確定停止の質問転送・作業ツリー汚染検査・`--cli` と自然文モデル指定・`--resume` 再開・コミットはしない） |
| session-to-prompt | セッションの決定事項から宛先別の自己完結実装プロンプトを生成 |
| sidebar | 実行中と別系統のモデルへセッションの文脈を添えて問いを投げ、以後の壁打ちをそのペインでユーザーに引き渡す別席相談（TUI マルチプレクサ環境専用。片道委譲・1席・工程非依存。前回のペインが生きていれば差分だけを添えて追問できる） |
| skill-create | 新規スキルを固定工程で作成するフロー（grill-with-docs で機能を詰めて決定事項を設計メモに残す → writing-for-agents・skill-refine の査読基準・作業先の規約に従って執筆し、設計メモとの対応と自己点検で閉じる → skill-refine を `--auto 推奨` で収束まで回す → 査読後のスキルが決定事項を保っているかを照合し、判断が要る食い違いだけを確認。`--myself` / `--project` で適用範囲を指定し skill-refine にそのまま渡す。`--max N` も skill-refine へ。コミットはしない） |
| skill-feedback | 同一セッションで実際に使ったスキルの実行の証跡（逸脱・補完・介入・空振り）から問題点を洗い出し、汎化テストを通った修正だけを承認後に SKILL.md へ適用（skill-refine の静的査読と別系統のセッション駆動改善。汎化の地平は対象の適用範囲で切替 — `--myself` でハーネス軸、`--project` でプロジェクト軸を免除） |
| skill-refine | 既存スキルの査読→承認→洗練を行うメタスキル（点検は独立3体の多重点検で過半数指摘のみ正規受理。craft 基準は writing-for-agents（`mattpocock/skills`）を正本として適用。既定は汎用スキル基準。`--myself` で実行ハーネス専用基準、`--project` でプロジェクト専用基準に切り替え。`--auto [推奨|must|全件]` で承認範囲を指定値で自動確定して無人で周回（`--max N` で上限、既定5）） |
| slack-research | プロジェクトに紐づく Slack ワークスペースの読み取り専用調査（`.slack-research-env` の User Token で curl から Web API を直接呼ぶ。MCP 不要・複数ワークスペースはプロジェクト毎のトークンで切り替え） |
| smart-commit | 未コミット変更を論理単位の atomic コミットへ自動分割・登録（規約検出・単位ごと軽量検証つき） |
| t3-harness | T3 Code（Claude Code や codex 等のハーネスを GUI から駆動するホスト）の委譲ツールで別 provider のモデル（能力一覧で委譲可能な全 provider。codex / claude / antigravity / opencode 等）へ作業を委譲し、結果を回収する基盤（利用スキルが Read して適用。単発利用なし・T3 Code 上でのみ成立・手動確認手順は `tests/t3-harness/`） |
| tandem | 実行エージェントが著者として課題を進めながら、ハーネス1ペインを相談役に立て、指摘・意見の往復を収束（LGTM）まで中継する二人三脚協働（TUI マルチプレクサ環境専用。相談では異系統を推奨・`--pane` で稼働中の既存ペインを採用可・`--direct` で初回ブリーフ以後の追問をペインへ直接送る直送モード・`--invoke` で依頼文に名指しした明示起動スキルをペインで代理実行する代理実行型） |
| to-chat | 会話の内容を Slack・Teams・Google Chat に貼り付ける投稿文にまとめる（plainify で読者適応・既定はどのチャットでも崩れないチャット共通記法。`--for <読者>` で読者指定、`--plain` でプレーンテキスト、`--bold` で太字（`**太字**`）を許可、`--table` で表を許可。投稿はユーザーが行う） |
| tui-harness | TUI マルチプレクサのペインで他 LLM ハーネス（codex / cursor-agent / agy / claude / grok / hermes）を起動・委譲・回収する基盤（`mux.sh` / `catalog.sh` / モデル系統の照合 / ハーネス別 transports。現行バックエンド herdr / cmux / Rex） |

## スキル間の依存

smart-commit・to-chat と impact-investigation（`--for` 時のみ）は plainify に依存する。deep-pr-review / sidebar / tandem は tui-harness に依存し（必須）、deep-pr-review は T3 経路（TUI マルチプレクサの外で T3 Code 上で実行した場合）でのみ t3-harness にも依存する。maestro はペイン経路（サブエージェント機構が無い実行ハーネス、またはハーネス指定のロール）でのみ tui-harness に依存し、T3 経路（ハーネス指定のロールを TUI マルチプレクサの外で T3 Code 上で立てる場合）でのみ t3-harness に依存する。deep-pr-review は plainify にも依存する（必須）。skill-refine はサブエージェント機構が無い環境の点検ペイン経路でのみ tui-harness に依存する（TUI 環境も無ければ自己実行へ縮退）。pr-comment / pr-recheck / pr-respond は publish-polish と plainify に依存し（pr-recheck / pr-respond は pr-comment 同梱の公開整形契約も参照する）、pr-respond はさらに `--cli` 指定時の外部モデルレビューで tui-harness に依存し、T3 経路（TUI マルチプレクサの外で T3 Code 上で実行した場合）では t3-harness にも依存する。review-loop は grounded-review と tui-harness に依存し（必須）、T3 経路（TUI マルチプレクサの外で T3 Code 上で実行した場合）では t3-harness にも依存する。matt-flow はリポジトリ外の `mattpocock/skills`（grill-with-docs / grilling / domain-modeling / codebase-design / to-spec / to-tickets / implement / tdd / code-review）に依存する（必須。導入は `npx skills add mattpocock/skills`）。skill-create は skill-refine と、リポジトリ外の `mattpocock/skills`（grill-with-docs / grilling / domain-modeling / writing-for-agents）に依存する（必須。導入は `npx skills add mattpocock/skills`）。各スキルは実行前に依存先を「自スキルの隣 → 実行ハーネス自身のスキルディレクトリ（プロジェクト側 → グローバル側）」の順で探し、見つからなければ復旧手順を案内して中止する。部分インストールする場合は依存先も併せて導入すること。

## アーカイブ

`archive/` 配下は利用を停止したスキルの保管場所。シンボリックリンクを張らず、`npx skills` での配布対象にもしない。
