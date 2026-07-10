# Claude Code 調査・執筆ワークフロースキル

[Claude Code](https://claude.com/claude-code) 用の調査・執筆ワークフロースキル2種。いずれも5工程の線形フローで成果物を積み上げ、各工程の成果物を会話履歴を持たない独立サブエージェントが批判的にレビューし、疑義があれば上流工程へ巻き戻す。**機械的な検証ゲート**(引用・引用特許の実在確認、主張と根拠の整合判定、結論の強さ≦証拠の強さ)を工程に組み込み、生成AIの引用捏造・過剰主張を構造的に排除する。明示起動のみ(自動起動しない)。内容は日本語。

姉妹リポジトリ: [claude-problem-solving-skills](https://github.com/MJKudo/claude-problem-solving-skills)(問題解決系6工程スキル3種)/ [verify-refs](https://github.com/MJKudo/verify-refs)(参照-引用整合性の検証コマンド)

## 収録スキル

### manuscript-writing-workflow

学術原稿・技術原稿を5工程(**分野リサーチと素材の取り込み → 全体設計 → 主張の反復検証 → 執筆 → 推敲と検証引き渡し**)で執筆する。すべての主張に出所タグ(〔自データ〕/〔文献〕/〔推論〕)を付け、4つの検証ゲートで確定稿への昇格を機械的に判定する:

- **実在ゲート** — 引用は権威的な学術API(Crossref/OpenAlex 等)での実在確認・DOI 解決を通過したものだけ採録
- **支持ゲート** — 引用が主張を支持するかの4値整合(Supported/Partially Supported/Unsupported/Uncertain)で Supported のみ通過
- **強度ゲート** — 主張の強さが根拠の強さを超える過剰主張を差し戻し
- **推論ゲート** — 推論主張は上流主張の確定まで保留

[verify-refs](https://github.com/MJKudo/verify-refs) の執筆側カウンターパートで、完成原稿(本文+参照リストの単独ファイル)を `/verify-refs` に引き渡して二重チェックする。

### patent-search-workflow

特許調査を5工程(**調査設計 → 検索戦略の構築 → 本検索とスクリーニング → 対比評価 → 報告書**)で行う。4モード(**先行技術調査(出願前)/無効資料調査/FTO(侵害予防)/技術動向調査**)がテンプレート観点を切り替え、5つの検証ゲートを機械的に効かせる:

- **実在ゲート** — 引用特許は公報番号の書誌解決(Google Patents / Espacenet)を通過したものだけ採録
- **網羅性ゲート** — 既知文献ベンチマーク(known-item test)を通過するまで検索式を確定しない
- **対比ゲート** — 構成要件×文献開示の4値充足判定。「充足」には開示箇所(段落番号・図番号)の特定が必須
- **法的地位ゲート** — FTO では生死・満了・審査状況、無効資料調査では基準日前公知の確認が必須
- **強度ゲート** — 断定表現(「侵害していない」「無効にできる」)を禁止し限定表現を使用。限界・免責(再現率の限界、直近18ヶ月の未公開出願、専門家確認の推奨)を必ず記載

検索は英語圏(Google Patents / Espacenet / PATENTSCOPE / Lens.org)を Claude が実行し、J-PlatPat(FI/Fターム検索)は検索式・手順を提示してユーザーが実行するハイブリッド方式。成果物は**社内一次調査**の報告書であり、法的判断は弁理士・専門調査会社への引き継ぎを前提とする。設計は INPIT(工業所有権情報・研修館)研修テキスト・特許庁審査基準・WIPO/EPO ガイドラインの標準プロセスに基づく。

## 共通の設計

- 5工程の線形フロー + 疑義時の巻き戻し(上流の合意も再オープン可)
- 各工程で独立サブエージェントによる重大度付き(CRITICAL/HIGH/MEDIUM/LOW)レビュー
- 成果物の合意ステータス遷移(draft → reviewed → agreed)。agreed まで次工程に進まない
- すべての主張・事実に出所を明示。出所のない記述は成果物に書かない
- 難解用語・独自定義語のラベリング禁止(初出時に平易な言葉で定義)
- AI 支援の使用開示(manuscript は ICMJE/COPE 準拠、patent は報告書に注記)

## インストール

各スキルフォルダを `~/.claude/skills/` 配下にコピーする:

```bash
cp -r manuscript-writing-workflow ~/.claude/skills/
cp -r patent-search-workflow ~/.claude/skills/
```

Claude Code で `/manuscript-writing-workflow` または `/patent-search-workflow` として起動する。

## 構成

```text
manuscript-writing-workflow/
  SKILL.md                        # 5工程フロー・出所タグ・4検証ゲート・行動規範
  references/
    stage-templates.md            # 各工程の成果物テンプレート
    review-prompt.md              # 独立レビュワー用プロンプト
    handoff-templates.md          # 引継書テンプレート
patent-search-workflow/
  SKILL.md                        # 5工程フロー・4モード・5検証ゲート・ハイブリッド検索
  references/
    stage-templates.md            # 各工程の成果物テンプレート(モード別観点表付き)
    search-guide.md               # 検索技法ガイド(検索式構築・分類逆引き・DB/API・出典)
    review-prompt.md              # 独立レビュワー用プロンプト
    handoff-templates.md          # 弁理士向け引き継ぎ書・NotebookLM 指示書テンプレート
```

## ライセンス

両スキルとも [MIT License](LICENSE)。各スキルフォルダにも同一の LICENSE を同梱しているため、フォルダ単位でコピーしてもライセンスが携行される。
