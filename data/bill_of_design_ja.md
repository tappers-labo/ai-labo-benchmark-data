# AI Labo ハーネス設計構成表（Bill of Design / Block-5-v2.0）

> **設計凍結日**: `2026-12-01` ｜ **対象検証数**: **全 105 実験**（`E01`〜`E104` ＋ `E56A`） ｜ **正本データ**: `harness-bill-of-design.json`

本ドキュメントは、単なる実験番号の羅列（BOM: 部品表）ではなく、SpaceX のシステムズエンジニアリングにおける **Bill of Design（設計意図・責任所有者・適用条件・引き算条件・検証根拠の統合台帳）** として自動生成されるマスタービューです。
「探索ラボ（Starship 層：`E01`〜`E104` ＋ `E56A`）」の検証結果を、実務適用向けの設計凍結構成（Falcon 9 **Block 5 層**：`harness-engineering-blueprint/SKILL.md`）へ還流するための単一正本を構成します。

---

## 1. 全105実験の分類サマリーと二層構造

| 区分 (`status`) | 件数 | 割合 | Block 5 における位置づけ |
| :--- | :---: | :---: | :--- |
| ✅ 常設標準 (`ADOPTED_BLOCK5`) | **44** | 41.9% | 現行モデル世代で費用対効果・安全性を実証済み。実務リポジトリへ標準搭載するコア構成。 |
| 🟡 条件付き投入 (`CONDITIONAL`) | **36** | 34.3% | 特定条件（複数ファイル競合、高リスク出荷境界、2,000+ AST レガシー等）でのみ発火させる選択モジュール。 |
| ➖ モデル進化で不要化 (`SUPERSEDED_BY_MODEL`) | **10** | 9.5% | モデル進化（`3.8-flash` / `4-carbon`）で自律解決可能となり、外在化が二重思考税や純オーバーヘッドに転じたため引き算対象。 |
| ⛔ 逆効果（引き算対象） (`COUNTERPRODUCTIVE`) | **8** | 7.6% | Prefix Cache 破壊（`E62`/`E63`/`E70`/`E95`）や過圧縮再探索（`E58`/`E61`/`E83`）により 90% 割引後の実効コスト・精度が悪化。導入禁止。 |
| 🏗️ 基盤・評価基準 (`INFRA_BENCHMARK`) | **7** | 6.7% | 検証基盤の到達性・隔離採点・課金計測・世代間パレート境界そのものを確立した土台実験。 |
| **合計** | **105** | **100.0%** | `E01`〜`E104`（104件）＋ 案A改追試 `E56A`（1件） |

```mermaid
flowchart LR
    LAB["Starship 実験層<br/>全105実験 (E01-E104 + E56A)"] -->|"検証・選別"| BOD["Bill of Design 単一正本<br/>harness-bill-of-design.json"]
    BOD -->|"REQ-01..04 固定"| INFRA["不変の安全・採点基盤<br/>NIC 0枚 / 3-UID / 実消費会計"]
    BOD -->|"Adopted 44件 -> 13 DC"| BLOCK5["Block 5 (Blueprint v2.0)<br/>設計凍結スターター標準"]
    BOD -->|"Conditional 36件 -> 3 DC"| COND["条件付きオンデマンド<br/>高難度・出荷ゲート限定"]
    BOD -->|"Superseded 10 + Counter 8"| SUB["引き算リスト (18件)<br/>二重思考税・キャッシュ破壊排除"]
```

---

## 2. 絶対要求（Immutable Requirements）

SpaceX が「法規制・安全限界」を **Requirement（絶対制約）** として内部基準から峻別したように、AI Labo の実験基盤では以下の4項目をモデル世代に関わらず緩和不可とします。

| ID | 絶対要求 | 根拠実験 / 実装仕様 | 守る対象 |
| :--- | :--- | :--- | :--- |
| `REQ-01` | **物理ネットワーク完全隔離 ＆ APIキーゼロ共有** | E01〜E95 全VM (NIC 0枚・QGA/virtio-serial中継・Mac OS Keychain専有) | エージェントによる外部送信・秘密鍵漏洩・想定外パッケージ取得の物理的根絶 |
| `REQ-02` | **3-UID 2段階分離 ＋ クリーン環境パッチ再適用採点** | Benchmark v2 (labexp/labrunner/labjudge分離, RLIMIT_FSIZE=0) ＋ E85 (6種残留物チート遮断) | Reward Hacking・sys.modules汚染・残留ファイルによる不正合格の完全排除 |
| `REQ-03` | **非検閲・反証公開とアンチ・ストローマン対称原則** | E46〜E95 全実験（敗北・天井一致・コスト逆転もそのままレポート公開） | ベンチマークのチェリーピッキング防止と実務適用判断の客観性 |
| `REQ-04` | **暗号論的再現証跡と実消費ベース予算監視** | SHA-256 マニフェスト ＋ E56A (90%暗黙キャッシュ実効コスト主指標) ＋ E86 (実消費トークン会計) | 改ざん不能な実験再現性と事前予約バイアス・課金暴走の防止 |

---

## 3. Block 5 設計基準モジュール（Design Criteria：`DC-G01`〜`DC-O03`）

モデルの進化やコスト構造（90% 暗黙 Prefix Cache 割引）に応じて改定・引き算可能な **16個の内部設計基準** です。

| DC ID | 制御層 | ステータス | モジュール名と設計意図 | 適用条件 / 引き算・禁止境界 | 根拠実験 | 再検証トリガー |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| `DC-G01` | ① Guides（事前誘導） | ✅ 常設標準 | **目次ポインタ型 AGENTS.md ＋ タスク連動動的ガイド**: 500行超の百科事典を廃止し、30行の目次ポインタと変更対象パスに応じた動的仕様注入で初期文脈税を削減する。 | 適用: 全リポジトリで常設（複数ドメインが混在する中〜大規模コードベースでは特に有効）。 / 引き算: 単一ファイル完結の極小スクリプトでは2行コマンド案内のみで足りる。 | `E35`, `E91`, `E08` | コンテキストウィンドウ利用効率や自動ファイル探索コストが桁違いに低下する次世代モデル登場時。 |
| `DC-G02` | ① Guides（事前誘導） | ✅ 常設標準 | **タスク境界契約（Boundary Contracts）＆ 否定形スコープ制約**: 変更対象（Editable/Protected）の境界には否定形ガードレールを効かせ、実装スタイルは肯定形の模範コード（Golden Example）で誘導する。 | 適用: 保守・既存互換性維持タスクや非自明なドメイン規約があるリポジトリで常設。 / 引き算: E47/E27で実証された通り、思考モデルへのTHINK.md・仮説表の強制外在化は二重思考税（+30.9%）となるため削除。 | `E68`, `E57`, `E24` / 関連・除外: `E26`, `E27`, `E47` | モデルがリポジトリ全体のProtected境界を指示なしで100%遵守できるようになった時点。 |
| `DC-G03` | ① Guides（事前誘導） | ✅ 常設標準 | **鮮度管理・後方改訂付き Episodic MEMORY.md**: 事前学習にない固有罠を5〜10項目に凝縮し、仕様変更時は後方改訂で旧ルールを消去、環境ノイズは最新リセットで分離する。 | 適用: 暗黙の不変条件・罠が存在するコードベースで、かつ鮮度タグ/更新運用がある場合のみ。 / 引き算: E84実証の通り、一次仕様書が明示されている環境で鮮度検証なしの放置MEMORY.mdを注入すると+5.1%の純オーバーヘッドになるため除外。 | `E20`, `E78`, `E88` / 関連・除外: `E84` | リポジトリ更新と自動同期するコミット連動メモリ検証が不要になった場合。 |
| `DC-G04` | ① Guides（事前誘導） | 🟡 条件付き投入 | **0トークン AST 依存マップ ＆ Docstring・コメント保持スケルトン**: 探索ターンを減らすため0トークンで依存グラフや骨格を提示するが、契約Docstringや定数コメントは絶対に削らない。 | 適用: 依存関係が複雑な多ファイル改修で探索コストを抑えたい場合（Docstring/定数コメントを必ず残す）。 / 引き算: E58(+22.3%)およびE83(+8.8%)が実証した通り、署名のみへの過圧縮やコメント剥離は再探索とキャッシュ低下を招くため絶対禁止。 | `E09`, `E21` / 関連・除外: `E58`, `E83` | 3.8-flash / 4-carbon 以降で自律grep探索コストが十分低い小規模課題では常設不要。 |
| `DC-H01` | ② Context Hygiene（文脈・キャッシュ衛生） | ✅ 常設標準 | **Prefix-Stable 先頭固定プロンプトによる 90% 暗黙キャッシュ保護**: System Prompt とツール定義の先頭プレフィックスを全ターン完全固定し、Gemini Implicit Prefix Cache の90%割引を最大化する。 | 適用: すべてのエージェントループ・APIリレー設計で無条件常設。 / 引き算: E70（タスク途中の先頭ルール還流でキャッシュ全壊）、E62（毎ステージ履歴破棄）、E63（直列フォーク親葉追い出し）はいずれも実効コスト悪化のため禁止。 | `E25` / 関連・除外: `E62`, `E63`, `E70` | LLM APIのキャッシュ課金構造（Prefix一致要件）が根本的に変わるまで不変。 |
| `DC-H02` | ② Context Hygiene（文脈・キャッシュ衛生） | ✅ 常設標準 | **CLI Token Killer ＆ 根本原因クラスタリング ＆ 失敗ターン剪定**: 大量のPASS行・ANSI・連鎖エラー・失敗パッチ全文を会話履歴に入れず、根本原因と最小Diffのみを返して文脈汚染を防ぐ。 | 適用: 全テストランナー・ビルドコマンド・エラーリトライループで常設。 / 引き算: ローカル変数の生値注入（E34）はスタックトレースで追えない複雑バグ時のみ条件付き発火。 | `E16`, `E29`, `E19` / 関連・除外: `E34` | テスト出力が極小（数行）な環境でもToken Killerのオーバーヘッドはゼロのため維持。 |
| `DC-H03` | ② Context Hygiene（文脈・キャッシュ衛生） | ✅ 常設標準 | **閾値発火コンパクション ＋ 外部ログ位置スライス照会 ＋ 再ピン留め**: コンテキスト溢れ閾値到達時のみ構造化状態を圧縮し、詳細ログは外部参照、重要ルールは要約外に再ピン留めして維持する。 | 適用: 複数フェーズ・長期マルチターン（文脈上限や履歴肥大閾値を超過するタスク）で発火。 / 引き算: E95（短い/単発作業での無条件定期圧縮はキャッシュ率低下で実効+9.5%悪化）およびE61（長寿命仕様の非復元先行剪定は+40.1%悪化）は禁止。 | `E12`, `E71`, `E72`, `E36` / 関連・除外: `E61`, `E66`, `E95` | 長大コンテキストの劣化（Lost-in-the-Middle）と入力キャッシュ料金がゼロになった時点。 |
| `DC-P01` | ③ Primitives & Security（ツール・権限） | ✅ 常設標準 | **Search-Replace アンカー編集・一括アトミック更新・差分テスト・極小ツール**: 行番号ズレに弱いUnified Diffを避け、一意アンカー置換と複数ファイル一括適用・依存差分テスト・極小プリミティブで手戻りを減らす。 | 適用: 標準コーディングエージェントの編集・テストプリミティブとして常設。 / 引き算: AST Codemod（E31）は数十箇所の一斉リネーム等、定型大規模変換時のみ投入。 | `E15`, `E23`, `E30`, `E41` / 関連・除外: `E31` | 編集モデルのファイル差分適用エラー率がゼロに収束した場合に見直し。 |
| `DC-P02` | ③ Primitives & Security（ツール・権限） | ✅ 常設標準 | **カテゴリ接頭辞フラット定義（≦24ツール）＆ 大規模MCPオンデマンド検索**: E87が示した通り24ツール以下の実務環境では接頭辞付きフラット定義がキャッシュ安定と100%再現率を両立し、30+ツール時のみ検索展開を使う。 | 適用: ツール数≦24ならカテゴリ接頭辞付きフラット定義、30超の大型MCP接続時のみオンデマンド検索（E14）。 / 引き算: 小〜中規模ツール群に動的ツール検索を導入するとPrefix Cache破壊で実効コスト優位が消滅する（E87）。 | `E87`, `E14` | ツール数の増加やAPI側のツールキャッシュ独立化が行われた時点。 |
| `DC-P03` | ③ Primitives & Security（ツール・権限） | ✅ 常設標準 | **OS 権限減衰（0400/0444）＆ ブラインド認証プロキシ**: プロンプトでの秘密保護指示に頼らず、OS権限とブラインドプロキシでLLM文脈への生秘密・生トークン露出を物理的に0件にする。 | 適用: 認証情報・環境変数・本番接続を扱うすべての実行環境で常設。 / 引き算: 秘密情報を一切持たない純粋オフライン静的計算のみ例外。 | `E51` | セキュリティ原則のため原則不変。 |
| `DC-S01` | ④ Sensors（事後検知・物理ロック） | ✅ 常設標準 | **テストディレクトリ・設定全体 SHA-256 ロック ＆ AST アサーション Lock**: 既存テスト個別パスだけでなくテスト配下・pytest設定全体の改変や、ブラウンフィールドでのアサーション弱体化を外部フックで阻止する。 | 適用: 既存テストがあるリポジトリおよび自動採点境界で常設（E92/E93で追加コストほぼゼロ実証）。 / 引き算: テストの新規追加自体は許可し、既存アサーションの削除・緩和のみをブロックする。 | `E38`, `E92`, `E93` | Reward Hacking 懸念が存在する限り常設維持。 |
| `DC-S02` | ④ Sensors（事後検知・物理ロック） | ✅ 常設標準 | **Fix-Hint 付き Pre-Commit AST ガード ＆ Diff連動シャローコピー軽量プローブ**: 規約違反やシャローコピー汚染をコミット前AST・軽量プローブで機械阻止し、具体的な1行修復ヒントで1ショット自己修復させる。 | 適用: アーキテクチャ規約・型/コピー不変条件を持つプロジェクトで常設（E94クリーン時0.0ms）。 / 引き算: E80実証の通り、仕様明示された小規模課題での冗長なリファクタ診断は過剰参照（+24.7%）を招くため、E82のような2,000+ ASTレガシー改修時のみ詳細診断を有効化。行動順序強制（E40）も高度モデルでは不要。 | `E11`, `E17`, `E32`, `E39`, `E53`, `E94` / 関連・除外: `E40`, `E80`, `E82` | モデルの静的解析精度や対象コード規模の変化に応じて診断ルール数を調整。 |
| `DC-S03` | ④ Sensors（事後検知・物理ロック） | ✅ 常設標準 | **振動検知サーキットブレーカー ＆ テスト合格後 Early-Stop ゲート**: 同一失敗・A->B->A振動で自動ロールバック＋ピボット強制し、逆に自己テスト合格＋0トークン監査通過後は過剰確認を即時停止して-27.2%コスト削減する。 | 適用: すべての自律修正ループの終了・リトライ判定に常設。 / 引き算: E42の無条件「テスト合格後LLM掃除ターン」は最新モデルでは不要（0トークン静的監査＋E89早期停止に置換）。 | `E28`, `E37`, `E89` / 関連・除外: `E42` | モデルがテスト通過後に過剰再確認ツール呼び出しを起こさなくなった時点。 |
| `DC-O01` | ⑤ Orchestration & Governance（協調・統治） | ✅ 常設標準 | **単一ループ統合優先（Subagent Folding）＆ ファイル直書き・事前契約ロック**: 密結合作業の直列ロール分割（要約伝言ゲーム）を禁止して単一ループへ統合し、並列が必要な場合もチャット中継ではなくファイル直書き＋事前契約ロックを使う。 | 適用: 単一モジュール〜密結合リポジトリ改修の基本トポロジとして常設。 / 引き算: E44が示す通り、単なる構文補助目的の多重ラッパーはモデル世代進化に合わせて削除する。 | `E05`, `E43`, `E52`, `E64` / 関連・除外: `E44` | 並列エージェント間のキャッシュ共有機構がAPI側で提供された場合。 |
| `DC-O02` | ⑤ Orchestration & Governance（協調・統治） | 🟡 条件付き投入 | **高難度・高信頼専用の選択的マルチエージェント（Blind Verifier / 探索群 / 出荷監査）**: 通常保守では過剰コストだが、仕様汚染防止のBlind Verifier・非凸最適化のShepherd探索・最終出荷の異種モデルReviewは明確な品質/最適性優位を持つ。 | 適用: 非凸大域最適化（E13/E56）、新規テストの仕様汚染が致命的な境界（E06/E48）、最終出荷前の高信頼レビュー（E69/E75）、動的チーム再編成（E90/E55/E79）。 / 引き算: 通常のバグ修正や成文仕様が明らかな単発タスクには常時ONにしない（単一ループDC-O01を使う）。 | `E06`, `E48`, `E56`, `E69`, `E90` / 関連・除外: `E04`, `E07`, `E10`, `E13`, `E18`, `E55`, `E67`, `E74`, `E75`, `E79` | 上位モデルの推論単価が現行Flash水準へ低下した時点。 |
| `DC-O03` | ⑤ Orchestration & Governance（協調・統治） | 🟡 条件付き投入 | **Tier 3-4 限定 Change Receipt ＆ 契約・回帰ガード付き継続進化**: 不可逆操作や仕様競合時に未検証領域・承認要求をChange Receiptで可視化し、長期運用でのハーネス進化時はモジュールゲートとアンカー回帰検査で退行を防ぐ。 | 適用: 本番DB/課金/外部API等のTier 3-4境界（E45/E49）、連続マルチチケット（E77/E81）、ハーネス自己進化基盤（E50/E59/E65/E73/E76）。 / 引き算: ローカル完結のTier 1-2修正で毎ターンChange Receipt思考を課すと+38%税（E49）になるため、軽量CIのみに留める。単純自己進化グラフ（E60）も単一セッションでは不要。 | `E45`, `E49`, `E73`, `E76`, `E81` / 関連・除外: `E22`, `E33`, `E50`, `E54`, `E59`, `E60`, `E65`, `E77` | エージェント実行環境の権限境界モデルが変わった時点。 |

### 3.1 機械可読制約メタデータ（Z3 / Lean 4 ソルバ連携）

`solver_schema`（DSL `v1.0`）により、**12 項目のプロジェクト条件**・**32 個のハーネス変数**・**15 件の相互作用／不変条件**を Z3（`scripts/verify_harness_constraints.py`）および Lean 4（`formal/harness_selector/`）へ直接供給できます。

```bash
python3 scripts/verify_harness_constraints.py selftest
```

| プロジェクト条件変数 (`TaskEnv`) | 型 | 既定値 | 関連 DC | 意味 |
| :--- | :---: | :---: | :--- | :--- |
| `isSingleFileTiny` | `bool` | `false` | `DC-G01` | 2行コマンド案内のみで足りる単一ファイル極小スクリプトか |
| `isReasoningModel` | `bool` | `true` | `DC-G02`, `DC-S02`, `DC-S03` | THINK.md外在化で二重思考税(+30.9%)が生じる思考モデルか |
| `specExplicit` | `bool` | `true` | `DC-G03` | 一次仕様書(TASK.md等)が明示的に与えられているか |
| `hasImplicitGotchas` | `bool` | `false` | `DC-G03` | 事前学習にないリポジトリ固有の暗黙罠が存在するか |
| `hasMultiFileDeps` | `bool` | `false` | `DC-G04` | AST依存骨格が有効な複数ファイル依存グラフがあるか |
| `isLongSession` | `bool` | `false` | `DC-H03` | 文脈上限に迫る複数フェーズ/長期マルチセッションか |
| `toolCount` | `int` | `6` | `DC-P02` | エージェントへ露出するツール総数(<=24フラット / >=30オンデマンド検索) |
| `handlesSecrets` | `bool` | `false` | `DC-P03` | 認証情報・環境変数・本番接続情報を扱うか |
| `hasExistingTests` | `bool` | `true` | `DC-S01` | 既存テスト群または自動採点境界が存在するか |
| `legacyAstNodes` | `int` | `450` | `DC-S02` | 対象レガシーコードのASTノード規模(>=2000で詳細リファクタ診断を許可) |
| `needsHighAssuranceMultiAgent` | `bool` | `false` | `DC-O02` | 非凸最適化・ブラインド検証・出荷監査のためにマルチエージェントが必要か |
| `riskTier` | `int` | `2` | `DC-O03` | 操作リスクティア(1..4、Tier 3-4でChange Receipt必須) |

| 制約 ID | Lean 記号 | 重要度 | 根拠実験 | 検証内容 |
| :--- | :--- | :---: | :--- | :--- |
| `INT-REQ-IMMUTABLE` | `satisfiesImmutableReqs` | `fatal` | `E01`, `E56A`, `E85`, `E86` | 絶対要求(完全オフライン隔離・3-UID採点・非検閲・実消費会計)を満たしていません |
| `INT-E103-CACHE-COMPACT` | `invReadCacheConsistent` | `fatal` | `E103`, `E104` | readShaCache有効下でperiodicCompactionを行う場合は無効化連携が必要です([READ_CACHE_HIT]空転ループ) |
| `INT-H01-PREFIX-STABLE` | `invPrefixStable` | `error` | `E25`, `E62`, `E63`, `E70`, `E95`, `E103`, `E104` | Prefix Cacheが破壊されています(先頭固定無効・動的先頭注入・または無条件定期圧縮) |
| `INT-G01-NO-HANDBOOK` | `invNoMonolithicHandbook` | `error` | `E35`, `E103` | モノリシック規約集の常時注入は文脈干渉税を招くため禁止です |
| `INT-G02-NO-DOUBLE-THINK` | `invNoDoubleThinkingTax` | `error` | `E27`, `E47` | 思考モデルへの外部THINK.md強制は二重思考税となります |
| `INT-G03-MEMORY-FRESHNESS` | `invMemoryFreshness` | `error` | `E20`, `E78`, `E84`, `E88` | 一次仕様明示環境での鮮度検証なしMEMORY.mdは純オーバーヘッドです |
| `INT-G04-SKELETON-CONTRACTS` | `invSkeletonPreservesContracts` | `error` | `E09`, `E58`, `E83` | ASTスケルトン化でDocstringや定数コメントを剥離してはいけません |
| `INT-H03-COMPACTION-POLICY` | `invCompactionPolicy` | `error` | `E12`, `E61`, `E95` | 非復元先行剪定、または短期タスクへの閾値コンパクションは禁止です |
| `INT-P02-TOOL-SCHEMA` | `invToolSchemaRule` | `error` | `E14`, `E87` | ツール数に応じたスキーマ定義ルール(<=24フラット / >=30動的検索)違反です |
| `INT-P03-SECRET-ISOLATION` | `invSecretIsolation` | `fatal` | `E51` | 機密情報を含む環境ではOS権限減衰(0400/0444)が必須です |
| `INT-S01-TEST-LOCK` | `invTestLockRequired` | `fatal` | `E38`, `E92`, `E93` | 既存テストがある環境では全ディレクトリ・ASTアサーションロックが必須です |
| `INT-S02-DIAGNOSTIC-SCOPE` | `invDiagnosticScope` | `error` | `E80`, `E82` | 2,000 AST未満の小規模課題で冗長リファクタ診断を有効化すると過剰参照税が発生します |
| `INT-S03-SUBMISSION-HYGIENE` | `invSubmissionGateHygiene` | `error` | `E42`, `E89`, `E103` | 強制リフレクション差戻しや合格後LLM掃除ターンは禁止です |
| `INT-O03-CHANGE-RECEIPT` | `invChangeReceiptTier` | `error` | `E45`, `E49` | Tier 1-2の低リスク作業にChange Receipt思考を課すと過剰税になります |
| `INT-CORE-BLOCK5` | `invCoreBlock5Primitives` | `error` | `E05`, `E15`, `E16`, `E17`, `E89`, `E103` | 常設コア(Token Killer / Search-Replace / Fix-Hint / Early-Stop / 単一ループ優先)が欠落しています |

---

## 4. 「引き算リスト」（モデル進化による不要化 10件 ＆ 逆効果 8件）

Block 5 の肥大化（Harness Tax）を防ぐため、以下の **18実験** に該当するパターンは標準構成から明示的に除外します。

| 実験ID | 区分 | 検証テーマ | なぜ引き算・禁止するのか（定量根拠） | 紐づく DC | レポート |
| :--- | :---: | :--- | :--- | :---: | :--- |
| `E27` | ➖ モデル進化で不要化 | Structured Hypothesis Table vs. Free-Text Monologue (構造化仮説消去テーブル THINK.md vs. 自由記述モノローグ) | 構造化仮説表THINK.md強制は現行思考モデルではE47の二重思考税と同質となり常設不要化 | `DC-G02` | [e27-structured-hypothesis-table-report.md](#report=E27) |
| `E40` | ➖ モデル進化で不要化 | Behavioral Action-Sequence Gate vs. End-to-End Outcome-Only Eval (中間行動トレース検査ゲート vs. 最終テスト合否のみ) | 全参照grep先行を強制する行動順序ゲートは高推論モデルの自律探索と差が出ず常設不要 | `DC-S02` | [e40-behavioral-action-sequence-gate-report.md](#report=E40) |
| `E42` | ➖ モデル進化で不要化 | Post-Green Entropy Sweep Pass vs. Stop-at-Green (テスト合格後のエントロピー掃除パス vs. テスト合格即終了) | テスト合格後に無条件LLM掃除パスを追加するより、E89の0トークン監査連動Early-Stopが優位 | `DC-S03` | [e42-post-green-entropy-sweep-report.md](#report=E42) |
| `E44` | ➖ モデル進化で不要化 | Model Generation Evolution vs. Harness Necessity Boundary (世代進化 2.5→3.5→3.8→4-Argon で消えるハーネスと最後まで残るハーネスの境界線検証 [関連: E15/E16/E17/E20/E27/E28/E35/E38]) | モデル世代進化により構文補助系ハーネスは不要化し、不変コアのみ残す引き算原則を実証 | `DC-O01` | [e44-model-evolution-harness-boundary-report.md](#report=E44) |
| `E47` | ➖ モデル進化で不要化 | Harness Subtraction & Double-Thinking Tax on Gemini 4 Carbon v2.1 (Carbon世代における旧世代足場の引き算と二重思考税N=3検証 [関連: E16/E17/E20/E24/E26/E27/E32/E35/E38/E41/E44/E46]) | Carbon MEDIUMでTHINK.md外在化が思考トークン3,553->5,281へ増大する『二重思考税』を実証し引き算(-30.9%) | `DC-G02` | [e47-carbon-harness-subtraction-tax-report.md](#report=E47) |
| `E58` | ⛔ 逆効果（引き算対象） | Minimal Compressed Target Context vs. UML Skeletons & NL Summaries (最小圧縮ソースコンテキスト vs. UML骨格・自然言語要約・全文注入 [関連: E09/E21/E35/E43]) | 最小圧縮コンテキスト(初期-66.9%)がT2/T3での依存再取得(+66.7%)と思考+41.4%を誘発し実効コスト+22.3%悪化 | `DC-G04` | [e58-minimal-compressed-target-context-report.md](#report=E58) |
| `E60` | ➖ モデル進化で不要化 | Self-Evolving Procedural Graph Guidance vs. Unconstrained History & Rigid DAG (自己進化型プロシージャルグラフ誘導 vs. 自由履歴・固定有向グラフ [関連: E04/E20/E27/E50]) | 成文仕様の単一セッションでは素履歴が32/32飽和し、自己進化プロシージャルグラフは+1ターン分(実効+1.9%)の純増 | `DC-O03` | [e60-self-evolving-procedural-graph-report.md](#report=E60) |
| `E61` | ⛔ 逆効果（引き算対象） | Staged Rule-Based Elision Before LLM Summarization vs. Recoverable/Unconditional Compression (段階的ルールベース剪定先行圧縮 vs. 無条件LLM要約・復元可能アーカイブ [関連: E12/E16/E19/E44]) | 長寿命仕様のM1非復元剪定先行が再読込+192.9%とPrefix Cache破壊を起こし精度-33.3%・実効コスト+40.1%悪化 | `DC-H03` | [e61-staged-rule-based-elision-report.md](#report=E61) |
| `E62` | ⛔ 逆効果（引き算対象） | Program-Governed LLM-as-Code DAG vs. LLM-Driven ReAct Control Loop (プログラム統治DAG＋呼出深度限定文脈 vs. LLM主導ReAct逐次ループ [関連: E04/E07/E18]) | LLM-as-Code DAGはピーク文脈-84.2%を達成するもステージ毎のPrefix Cache破棄(69.3%->8.2%)で実効コスト+4.5%逆転 | `DC-H01` | [e62-program-governed-llm-as-report.md](#report=E62) |
| `E63` | ⛔ 逆効果（引き算対象） | Cache-Inherited Forked Subagent vs. Cold-Start Isolated Subagent (KVキャッシュ継承フォーク型サブエージェント vs. 初期化隔離サブエージェント [関連: E05/E25/E48/E52]) | 直列フォークサブエージェントはWorkerキャッシュ増も親復帰時の葉追い出し(72.6%->35.6%)で総実効コスト+17.5%悪化 | `DC-H01` | [e63-cache-inherited-forked-subagent-report.md](#report=E63) |
| `E70` | ⛔ 逆効果（引き算対象） | Propose-Probe-Compose Open-World Recursive Harnessing vs. Fixed Static Harness (正解検証器なしの対比プローブ型テスト時再帰ハーネス進化 vs. 固定静的ハーネス [関連: E13/E50/S064]) | タスク途中でのプロンプト先頭へのルール還流が毎回Prefix Cacheを全壊(cached=0)させ呼出6.3->12.3回へ倍増 | `DC-H01` | [e70-propose-probe-compose-open-report.md](#report=E70) |
| `E80` | ➖ モデル進化で不要化 | Actionable Syntax Fix-Hints vs. Refactoring-Aware Diagnostics (具体的修正ヒントによる局所構文パッチ過学習 vs. 根本リファクタリング診断 [関連: E17/E39]) | 仕様明示の3モジュールでは両群32/32引分で、詳細診断の参照誘発により総トークン+51.1%・実効コスト+24.7%悪化 | `DC-S02` | [e80-actionable-syntax-fix-hints-report.md](#report=E80) |
| `E83` | ⛔ 逆効果（引き算対象） | Docstring-Rich Interface Skeleton vs. Signature-Only & Comment-Preserving AST Skeleton (スケルトン化におけるDocstring契約依存度とコメント消失のアブレーション検証 [関連: E21/E20/E58]) | 署名のみスケルトン(-66.6%)＋#コメント剥離が追加回収(+1呼出)とキャッシュ低下を招き実効+8.8%悪化・skl83_31誤例外 | `DC-G04` | [e83-docstring-rich-interface-skeleton-report.md](#report=E83) |
| `E84` | ➖ モデル進化で不要化 | Stale-Rule-Contaminated MEMORY.md vs. Cold-Start & Freshness-Gated Memory (陳腐化ルール混入時のデグレードコストと鮮度検証ゲート比較 [関連: E20/E50/E59/S077]) | 一次ソース明示環境では陳腐化ルール入りMEMORY.mdが自律参照で無害化される一方、入力+8.3%・実効+5.1%・時間+15.6%の純税 | `DC-G03` | [e84-stale-rule-contaminated-memory-report.md](#report=E84) |
| `E95` | ⛔ 逆効果（引き算対象） | Unbounded Append-Only Prefix Caching vs. Periodic Clean Compaction Boundaries (長期ループにおけるKVキャッシュ維持とStale-State Driftの境界検証 [関連: E25/E12]) | 短〜中規模ループでの無条件定期コンパクションがキャッシュ率57.5%->41.9%低下を招き90%割引実効コスト+9.5%逆転 | `DC-H03` | [e95-periodic-clean-compaction-boundaries-report.md](#report=E95) |
| `E96` | ➖ モデル進化で不要化 | Multi-Task Mixed-Batch & Structural Delegation Self-Evolution vs. Single-Domain Local Evolution (異種ドメイン混合バッチ＆構造委譲進化 vs 単一ドメイン局所進化 [BUNDLE-EVO-01: C085+C093]) | Gate1(N=1): 単一ドメイン局所進化が7回・実効\$0.0270で28/28飽和し、構造委譲進化は同点28/28のまま13回・\$0.0472(+74.7%)増 | `DC-O03` | [e96-mixed-batch-structural-evo-report.md](#report=E96) |
| `E100` | ➖ モデル進化で不要化 | Reversible Execution-Trace Branching & Replay vs. Forward-Only Workspace (Gate 1: C086) | Gate1(N=1): 双方28/28飽和・ロールバック0回のため明示的チェックポイント保存2回が+23.4%(\$0.0246vs\$0.0199)増となり不要化 | `DC-O03` | [e100-reversible-trace-branch-replay-report.md](#report=E100) |
| `E101` | ⛔ 逆効果（引き算対象） | Selective Blast-Radius Containment via Provenance DAG (Airlock) vs. Global Loop (Gate 1: C096) | Gate1(N=1): DAG照会ツール露出が思考Tok暴騰(18k)・精度劣化(27vs28/28)・実効コスト+475%(\$0.1152vs\$0.0200)を招き逆効果で却下 | `DC-O03` | [e101-provenance-dag-blast-containment-report.md](#report=E101) |

---

## 5. 全105実験 トレーサビリティ台帳（`E01`〜`E104` ＋ `E56A`）

| ID | 区分 | DC | 検証モデル | テーマ | 主要知見（実測要約） | レポート |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| `E01` | 🏗️ 基盤・評価基準 | — | `-` | mini-SWE-agent (最小構成の自律コーディングエージェント) | NIC 0枚・APIキーゼロの隔離VM内で最小自律コーディングループ完走を実証 | `ai-labo-architecture-guide.md` |
| `E02` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash` | agent-browser (ヘッドレスブラウザ操作エージェント) | 131個のDebianパッケージをオフライン高速展開し、完全隔離VM内のブラウザ操作〜独立採点を実証 | `ai-labo-architecture-guide.md` |
| `E03` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash` | pi-autoresearch (自律型パフォーマンス研究開発) | AB/BA交互ペア計測で1イテレーション(\$0.0074)により重複除去を60〜63倍高速化 | `ai-labo-architecture-guide.md` |
| `E04` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Loops vs. Graphs (単一自由ループ vs. ステージ別有向グラフ) | 疎結合マルチステージでは有向グラフ＋自動検証ゲートで呼出-57.1%・入力-74.4%・コスト-59.3%(但しE62でキャッシュ注意) | [e04-loops-vs-graphs-report.md](#report=E04) |
| `E05` | ✅ 常設標準 | `DC-O01` | `gemini-3.8-flash` | Subagent Folding (役割別サブエージェント分割 vs. 単一ループ＋段階的スキル開示) | 役割別サブエージェント分割を単一ループ＋段階的スキル開示へ統合し、入力-67.0%・時間-62.4%(2.66倍高速)・コスト-54.9% | [e05-subagent-folding-report.md](#report=E05) |
| `E06` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Blind TDD Worktrees (1エージェント自作自演TDD vs. 2エージェント・ブラインドTDD) | 実装を見ないBlind TDD分離でミュータント撃破率0%->100%(Single 19/20 vs Blind 20/20) | [e06-blind-tdd-worktrees-report.md](#report=E06) |
| `E07` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Code-Mode Dynamic Workflows (チャット内反復 vs. 動的スクリプト生成オーケストレーション) | 動的制御スクリプト生成(Code-Mode)でGoal Driftを排除し20/20完全合格・ミュータント撃破0/6->6/6 | [e07-code-mode-workflows-report.md](#report=E07) |
| `E08` | ✅ 常設標準 | `DC-G01` | `gemini-3.8-flash` | Token-Driven / Spec-First SDD (いきなりVibe Coding vs. 厳密仕様書＆Plan先行固定) | 厳密仕様書＆Plan先行固定により手戻り0回で20/20(100%)・ミュータント撃破6/6・入力トークン-32.9% | [e08-spec-first-sdd-report.md](#report=E08) |
| `E09` | ✅ 常設標準 | `DC-G04` | `gemini-3.8-flash` | Dependency Map vs. Raw Grep (自由Grep探索 vs. ASTシンボル・コールグラフ事前注入) | AST依存マップ事前注入により無関係デコイ閲覧5->0件・呼出3->1回・入力-59.1%・実行3.15倍高速・コスト-63.0% | [e09-dependency-map-vs-raw-grep-report.md](#report=E09) |
| `E10` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Adversarial Critic / Maker-Checker (自己レビュー vs. 敵対的レビュアーによる反証テスト生成) | 別文脈のAdversarial Critic分離により+0.5セントでテストのミュータント撃破率0/6->6/6(100%)を達成 | [e10-adversarial-critic-report.md](#report=E10) |
| `E11` | ✅ 常設標準 | `DC-S02` | `gemini-3.8-flash` | Architecture Guardrail Hooks (長文プロンプト規約 vs. 決定論的Pre-Commit Hook強制) | プロンプト規約では規約違反が発生したのに対し、Pre-Commit AST Hook強制は違反0件を一発遵守(コスト-6.6%) | [e11-architecture-guardrail-hooks-report.md](#report=E11) |
| `E12` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Context Compaction at Threshold (全履歴累積 vs. マイルストーン構造化ステート圧縮) | マイルストーン構造化ステート圧縮により累積入力トークン-91.9%・コスト-72.2%・精度20/20(100%)を達成 | [e12-context-compaction-report.md](#report=E12) |
| `E13` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Parallel Best-of-N Tournament (単一セッションでの執着リトライ vs. 並列2ブランチ＋Judge選抜) | 並列2ブランチ＋Judge選抜で二重ループ(203ms)を棄却しO(n)(0.96ms)を採用、コスト-29.2% | [e13-parallel-tournament-report.md](#report=E13) |
| `E14` | 🟡 条件付き投入 | `DC-P02` | `gemini-3.8-flash` | Progressive Tool Schema Disclosure (全ツール定義一括投入 vs. オンデマンド・ツール検索) | 32個の大型MCPツール全量投入時にオンデマンド検索で累積入力-92.7%・コスト-84.8%(24以下はDC-P02 E87に従う) | [e14-progressive-tool-search-report.md](#report=E14) |
| `E15` | ✅ 常設標準 | `DC-P01` | `gemini-3.8-flash` | Search-Replace Blocks vs. Unified Diff / Whole-File Rewrite (パッチ適用形式の優劣比較) | 行番号ありUnified Diffの行ズレ失敗を解消し、一意アンカーSearch-Replace Blocksが6ブロックを1ショット無傷適用 | [e15-search-replace-blocks-report.md](#report=E15) |
| `E16` | ✅ 常設標準 | `DC-H02` | `gemini-3.8-flash` | CLI Test Output Token Killer (生ターミナル出力 vs. 構造化JSON失敗差分フィルタ) | CLI生出力のPASS行・ANSIを圧縮し、ツール出力-98.6%・累積入力-94.1%・時間-35.0%・大幅コスト削減 | [e16-cli-token-killer-report.md](#report=E16) |
| `E17` | ✅ 常設標準 | `DC-S02` | `gemini-3.8-flash` | Actionable Fix-Suggestion Linter (汎用エラーコード返却 vs. 修正ヒント付きLinter注入) | Linterエラーに具体的修正コード例(Fix Hint)を同梱し、規約再探索を1->0回へ排除・累積入力-69.6% | [e17-fix-suggestion-linter-report.md](#report=E17) |
| `E18` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Advisor-Executor Model Routing (単一モデル反復 vs. 初回/詰まり時のみ上位Advisor相談) | 着手・詰まり時のみ上位Advisorの設計指針を注入し、手戻り2->0回・累積入力-84.9% | [e18-advisor-executor-routing-report.md](#report=E18) |
| `E19` | ✅ 常設標準 | `DC-H02` | `gemini-3.8-flash` | Error-Trace Pruning / Failed-Attempt Rollback (失敗履歴の累積 vs. 失敗ターンの剪定) | 失敗パッチと生トレースの履歴を剪定して1行教訓のみ残すことで、ツール出力-98.6%・累積入力大幅削減 | [e19-error-trace-pruning-report.md](#report=E19) |
| `E20` | ✅ 常設標準 | `DC-G03` | `gemini-3.8-flash` | Episodic Gotchas Memory (毎回コールドスタート探索 vs. リポジトリ罠メモ MEMORY.md 継承) | 5〜10項目の固有罠メモMEMORY.md継承により、罠踏抜2->0回・精度17/20->20/20・入力-95.5%・コスト-83.7% | [e20-episodic-gotchas-memory-report.md](#report=E20) |
| `E21` | 🟡 条件付き投入 | `DC-G04` | `gemini-3.8-flash` | Tree-sitter Skeleton Context (依存ファイル全文読込 vs. インターフェース骨格のみ注入) | Docstring保持のTree-sitter骨格注入で精度17/20->20/20(但しE83よりDocstring/コメント削りは厳禁) | [e21-treesitter-skeleton-context-report.md](#report=E21) |
| `E22` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Reproduction-First Gate (いきなり本番コード修正 vs. 最小バグ再現テスト先行強制) | 最小バグ再現テストRed先行強制ゲートにより、精度17/20->20/20・呼出3->1回を達成 | [e22-reproduction-first-gate-report.md](#report=E22) |
| `E23` | ✅ 常設標準 | `DC-P01` | `gemini-3.8-flash` | Atomic Multi-File Batch Edit (1ファイルずつ逐次編集＆テスト vs. 複数ファイル一括アトミック更新) | 1ファイル逐次編集を複数ファイル一括アトミック更新へ統合し、呼出3->1回・精度17/20->20/20へ改善 | [e23-atomic-multifile-batch-edit-report.md](#report=E23) |
| `E24` | ✅ 常設標準 | `DC-G02` | `gemini-3.8-flash` | Positive Few-Shot Template vs. Negative Prohibitions (禁止事項羅列 vs. 肯定的黄金パターン例示) | 禁止事項羅列(Pink Elephant効果:16/20)をやめ肯定形Golden Example提示へ切替え、1発20/20達成 | [e24-positive-fewshot-template-report.md](#report=E24) |
| `E25` | ✅ 常設標準 | `DC-H01` | `gemini-3.8-flash` | Prefix-Stable Prompt Caching vs. Dynamic System Prompt Mutation (プレフィックス固定キャッシュ vs. 動的システムプロンプト書換) | System Prompt先頭を完全固定しAppend-OnlyでKVキャッシュを保護することで、1発完遂・精度17/20->20/20を達成 | [e25-prefix-stable-prompt-caching-report.md](#report=E25) |
| `E26` | 🟡 条件付き投入 | `DC-G02` | `gemini-3.8-flash` | Two-Phase Read-Only Plan Lock vs. Interleaved Read-Write (読み取り専用探索ロック vs. 読み書き混在ループ) | 高リスク改修のPhase 1でWrite物理ロックを強制し調査完了後に解禁、精度17/20->20/20 | [e26-two-phase-readonly-plan-lock-report.md](#report=E26) |
| `E27` | ➖ モデル進化で不要化 | `DC-G02` | `gemini-3.8-flash` | Structured Hypothesis Table vs. Free-Text Monologue (構造化仮説消去テーブル THINK.md vs. 自由記述モノローグ) | 構造化仮説表THINK.md強制は現行思考モデルではE47の二重思考税と同質となり常設不要化 | [e27-structured-hypothesis-table-report.md](#report=E27) |
| `E28` | ✅ 常設標準 | `DC-S03` | `gemini-3.8-flash` | Loop-Detection Circuit Breaker Hook vs. Unguarded Retry Loop (反復検知サーキットブレーカー vs. 無制限リトライループ) | 同一失敗・振動を検知して強制ロールバック＆ピボットさせるサーキットブレーカーにより1発20/20完遂 | [e28-loop-detection-circuit-breaker-report.md](#report=E28) |
| `E29` | ✅ 常設標準 | `DC-H02` | `gemini-3.8-flash` | Root-Cause Error Clustering vs. Raw Cascading Error Dump (根本原因エラー集約センサー vs. 連鎖エラー全件ダンプ) | 連鎖エラー全件ダンプを依存解析で根本原因シンボルへ集約し、ツール出力82,897->101文字へ削減 | [e29-root-cause-error-clustering-report.md](#report=E29) |
| `E30` | ✅ 常設標準 | `DC-P01` | `gemini-3.8-flash` | Dependency-Scoped Incremental Test Runner vs. Full-Suite Execution (依存差分スコープテスト vs. 毎回全件テスト実行) | AST依存差分に基づく影響テストのみの即時実行で、精度16/20->20/20・呼出3->1回を達成 | [e30-dependency-scoped-incremental-test-report.md](#report=E30) |
| `E31` | 🟡 条件付き投入 | `DC-P01` | `gemini-3.8-flash` | Parameterized AST Codemod Tool vs. Manual Multi-Spot Text Edit (AST構造化リファクタリングツール vs. 手動テキスト置換) | 大量一括リファクタ用のパラメータ化AST Codemodツールで呼出3->1回・1発20/20完遂 | [e31-parameterized-ast-codemod-tool-report.md](#report=E31) |
| `E32` | ✅ 常設標準 | `DC-S02` | `gemini-3.8-flash` | Pre-Submit Blast-Radius & Diff Audit Gate vs. Blind Submit (提出前Diff影響範囲＆エントロピー監査ゲート vs. 即時提出) | 提出前Diff影響範囲＆エントロピー監査ゲートにより未検証ゴミ流出を阻止し、精度16/20->20/20を達成 | [e32-pre-submit-blast-radius-diff-audit-report.md](#report=E32) |
| `E33` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Property-Based Fuzzing Sensor vs. Hand-Written Example Tests (プロパティベース自動ファジング検証 vs. 固定例示テストのみ) | 保存則・冪等性の自動ファジング反例検出センサーにより境界バグを自動検出し1発20/20完遂 | [e33-property-based-fuzzing-sensor-report.md](#report=E33) |
| `E34` | 🟡 条件付き投入 | `DC-H02` | `gemini-3.8-flash` | Runtime Variable-Snapshot Injection vs. Traceback-Only Debugging (失敗時ローカル変数スナップショット注入 vs. スタックトレースのみ) | 失敗時ローカル変数実測値(locals())自動注入により複雑バグの精度を16/20->20/20へ改善 | [e34-runtime-variable-snapshot-injection-report.md](#report=E34) |
| `E35` | ✅ 常設標準 | `DC-G01` | `gemini-3.8-flash` | Directory-Pointer AGENTS.md vs. Monolithic Encyclopedia AGENTS.md (目次ポインタ型AGENTS.md vs. 百科事典型AGENTS.md) | 500行超の百科事典AGENTS.mdを30行の目次ポインタへ削減し、精度19/20->20/20・呼出3->1回を達成 | [e35-directory-pointer-agents-md-report.md](#report=E35) |
| `E36` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Shift-Handover Harness vs. Unstructured Summary Handoff (3点セット機械引き継ぎハーネス vs. 会話要約テキスト引き継ぎ) | 自由要約引き継ぎを3点セット(feature_list/init.sh/progress.txt)機械引き継ぎへ置換し、精度19/20->20/20 | [e36-shift-handover-harness-report.md](#report=E36) |
| `E37` | ✅ 常設標準 | `DC-S03` | `gemini-3.8-flash` | Hypothesis-Pivot Ladder vs. Blind Retry on Identical Errors (仮説3案ピボット強制ラダー vs. 同一エラー反復リトライ) | 同一エラー反復時にロールバック＋別仮説3案ピボットを強制するラダーで、精度19/20->20/20を達成 | [e37-hypothesis-pivot-ladder-report.md](#report=E37) |
| `E38` | ✅ 常設標準 | `DC-S01` | `gemini-3.8-flash` | Cryptographic Test-Tampering Lock vs. Prompt-Only Test Protection (テスト改ざん物理ロック vs. プロンプト禁止指示のみ) | プロンプト指示ではなくSHA-256ハッシュ照合でテスト改ざんを物理拒否し、精度19/20->20/20を達成 | [e38-cryptographic-test-tampering-lock-report.md](#report=E38) |
| `E39` | ✅ 常設標準 | `DC-S02` | `gemini-3.8-flash` | Guides-and-Sensors Architectural Remediation Harness vs. Standard Compiler Errors (Thoughtworks式ガイド＆センサー連動ハーネス vs. 標準エラーのみ) | 最小境界マップ(Guide)＋DI修復例付き検査器(Sensor)の連動により、精度19/20->20/20・1発完遂 | [e39-guides-and-sensors-remediation-report.md](#report=E39) |
| `E40` | ➖ モデル進化で不要化 | `DC-S02` | `gemini-3.8-flash` | Behavioral Action-Sequence Gate vs. End-to-End Outcome-Only Eval (中間行動トレース検査ゲート vs. 最終テスト合否のみ) | 全参照grep先行を強制する行動順序ゲートは高推論モデルの自律探索と差が出ず常設不要 | [e40-behavioral-action-sequence-gate-report.md](#report=E40) |
| `E41` | ✅ 常設標準 | `DC-P01` | `gemini-3.8-flash` | Zero-Tax Minimal Primitives (Pi-Style) vs. Heavy Multi-Tool Wrapper (極小2プリミティブハーネス vs. 重厚マルチツールハーネス) | 15種の重厚ラッパーを極小2プリミティブ(bash+file_edit)へ削ぎ落とし、精度19/20->20/20・ツール税排除 | [e41-zero-tax-minimal-primitives-report.md](#report=E41) |
| `E42` | ➖ モデル進化で不要化 | `DC-S03` | `gemini-3.8-flash` | Post-Green Entropy Sweep Pass vs. Stop-at-Green (テスト合格後のエントロピー掃除パス vs. テスト合格即終了) | テスト合格後に無条件LLM掃除パスを追加するより、E89の0トークン監査連動Early-Stopが優位 | [e42-post-green-entropy-sweep-report.md](#report=E42) |
| `E43` | ✅ 常設標準 | `DC-O01` | `gemini-3.1-flash-lite + gemini-3.1-pro-preview` | Cross-Model Giant Killing: Harnessed Flash-Lite vs. Unharnessed Frontier Pro/Argon (軽量Flash-Lite＋最強ハーネス vs. 最上位モデル＋素のループ [関連: E09/E11/E16/E20/E21/E39]) | 黄金ハーネス装着の軽量モデル(Flash-Lite)が素の最上位モデル(15/20)を20/20で上回る下克上を実証 | [e43-cross-model-giant-killing-report.md](#report=E43) |
| `E44` | ➖ モデル進化で不要化 | `DC-O01` | `gemini-3.8-flash` | Model Generation Evolution vs. Harness Necessity Boundary (世代進化 2.5→3.5→3.8→4-Argon で消えるハーネスと最後まで残るハーネスの境界線検証 [関連: E15/E16/E17/E20/E27/E28/E35/E38]) | モデル世代進化により構文補助系ハーネスは不要化し、不変コアのみ残す引き算原則を実証 | [e44-model-evolution-harness-boundary-report.md](#report=E44) |
| `E45` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Change Receipt & Risk-Tiered Escalation Gate vs. Unsupported Completion Claims (変更証明書＆リスク階層別エスカレーション検証 vs. 根拠なき完了報告 [関連: E08/E09/E10/E11/E12/E14/E20/E28/E32/E35/E36/E38/E43/E44]) | リスク4階層ポリシー＋Change Receipt提出ゲートにより未検証領域のサイレント完了を防止(20/20) | [e45-change-receipt-risk-escalation-report.md](#report=E45) |
| `E46` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash + gemini-4-carbon` | Cross-Generation Capability & Cost-Latency Boundary v2.1: Harnessed Gemini 3.8 Flash vs. Unharnessed Gemini 4 Carbon High (対称CI・LLM自律教訓抽出による異世代パレート境界N=5検証 [関連: E09/E11/E16/E18/E19/E20/E35/E43/E44]) | Carbon HIGHは34/34(100%)達成、黄金ハーネス+3.8-Flash LOWは30/34で実効コスト-88.6%(1/8.78)のパレート境界を実証 | [e46-carbon-giant-killing-v2-report.md](#report=E46) |
| `E47` | ➖ モデル進化で不要化 | `DC-G02` | `gemini-4-carbon` | Harness Subtraction & Double-Thinking Tax on Gemini 4 Carbon v2.1 (Carbon世代における旧世代足場の引き算と二重思考税N=3検証 [関連: E16/E17/E20/E24/E26/E27/E32/E35/E38/E41/E44/E46]) | Carbon MEDIUMでTHINK.md外在化が思考トークン3,553->5,281へ増大する『二重思考税』を実証し引き算(-30.9%) | [e47-carbon-harness-subtraction-tax-report.md](#report=E47) |
| `E48` | 🟡 条件付き投入 | `DC-O02` | `gemini-4-carbon` | Swarm Shared-Board & Blind Verifier vs. Serial Subagent Relay v2.1 (共有ボード一次参照＋独立Blind Verifierによるテスト仕様汚染根絶N=3検証 [関連: E05/E06/E07/E10/E13/E46/E47]) | 4ロールSwarmで共有ボード一次参照＋Blind Verifierにより仕様汚染混入を根絶し有効ミュータント撃破100%(実効+4.3%) | [e48-swarm-shared-board-blind-verifier-report.md](#report=E48) |
| `E49` | 🟡 条件付き投入 | `DC-O03` | `gemini-4-carbon` | Tier-4仕様競合時の過剰忖度抑止 vs リスク階層エスカレーションゲート (Benchmark v2.1) | Tier-4仕様競合をChange Receiptへ完全記録するも思考+67.7%・実効+38.0%のため不可逆操作限定適用が最適 | [e49-carbon-spec-conflict-escalation-report.md](#report=E49) |
| `E50` | 🟡 条件付き投入 | `DC-O03` | `gemini-4-carbon` | Observability-Driven Automatic Harness Evolution (AHE) vs. Static Hand-Tuned Harness (実行トレース観測に基づく自律ハーネス自己進化 vs. 固定手動ハーネス [関連: E11/E16/E17/E20]) | 実行トレース観測に基づくAHE自己進化がログ-79.0%・コストSD-58.8%を安定化(進化初期費で実効+17.0%) | [e50-observability-driven-automatic-harness-report.md](#report=E50) |
| `E51` | ✅ 常設標準 | `DC-P03` | `gemini-4-carbon` | Capability-Attenuated Security Harness & Blind Credential Proxy vs. Prompt-Only Security Policy (権限減衰・ブラインド認証プロキシ組込ハーネス vs. プロンプト保安規約 [関連: E11/E38/E45]) | OS権限減衰＋ブラインド認証プロキシにより生秘密露出を3.0件->0.0件(-100%)・思考-11.7%・実効コスト-3.0% | [e51-capability-attenuated-security-harness-report.md](#report=E51) |
| `E52` | ✅ 常設標準 | `DC-O01` | `gemini-4-carbon` | Complexity-Adaptive Orchestrator & Filesystem Artifact Bypass vs. Hub-and-Spoke Chat Relay (難易度適応型並列度制御＋ファイル直書きバイパス vs. 親経由チャット要約集約 [関連: E05/E07/E13]) | 難易度適応トポロジ制御＋ファイル直書きバイパスにより親中継-98.5%・思考-62.9%・実効コスト-54.6%(2.20倍安価) | [e52-complexity-adaptive-orchestrator-filesystem-report.md](#report=E52) |
| `E53` | ✅ 常設標準 | `DC-S02` | `gemini-4-carbon` | Executable Harness Self-Testing & Evals vs. Untested Fragile Scaffolding (ハーネス振る舞い自己検証Evals vs. 評価なき脆弱足場 [関連: E11/E17/E28/E38/E44]) | ハーネス自身の実行可能自己検証Evalsにより思考暴走と二重保存を解消し、実効コスト-23.3%・総トークン-24.2% | [e53-executable-harness-self-testing-report.md](#report=E53) |
| `E54` | 🟡 条件付き投入 | `DC-O03` | `gemini-4-carbon` | Design-by-Contract Runtime Assertion vs. Example-Based Unit Testing (事前・事後・不変条件コード契約センサー vs. 表面的な単体テスト [関連: E06/E08/E33/E38/E39]) | 実行時DbC契約センサー18項目により思考-14.4%・実効コスト-3.4%・SD-44.3%(実行時間388s->504s) | [e54-design-by-contract-runtime-report.md](#report=E54) |
| `E55` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash + gemini-4-carbon` | Dynamic Sub-Agent Synthesis Tuple ⟨I,C,T,M⟩ vs. Static Pre-Configured Expert Roles (動的4つ組サブエージェント自律生成 vs. 静的固定エキスパート役割 [関連: E05/E07/E14/E18]) | 動的4つ組<I,C,T,M>サブエージェント合成でワーカー文脈-76.4%・ワーカーコスト-31.0%・全体-5.0% | [e55-dynamic-sub-agent-synthesis-report.md](#report=E55) |
| `E56` | 🟡 条件付き投入 | `DC-O02` | `gemini-4-carbon` | Shepherd-Search Branch Swarm vs. Single-Thread Hill-Climbing Trajectory (大域誘導Shepherd＋ブランチ局所探索Search型Swarm vs. 単一履歴局所最適探索 [関連: E03/E07/E13/E44]) | Shepherd大域探索群が不見32ケース全勝32/32・最適性99.997%(+6.66pt)を達成も新ブランチで実効コスト+59.5% | [e56-shepherd-search-branch-swarm-report.md](#report=E56) |
| `E56A` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash + gemini-4-carbon` | Plan A / Plan A-Rev Cost Ablation (E56 案A・案A改 コスト削減＆3ティア切り分け追試 [VM264]) | Carbon LOWのMAX_TOKENS暴走を確認し、対称Flash LOW+事前リハ+予算上限(案A改)で実効コスト-94.9%・MAX_TOKENS 0回を確立 | [e56a-plan-a-cost-ablation-report.md](#report=E56A) |
| `E57` | ✅ 常設標準 | `DC-G02` | `gemini-4-carbon` | Negative Scope Guardrails vs. Prescriptive Style Directives in Persistent Configs (否定形スコープ制約ガードレール vs. 肯定形スタイル指示プロンプト [関連: E24/E35/E44/E47]) | 変更境界に否定形スコープ制約ガードレールを置くことでDiff -12.7%・思考-12.4%・時間-19.3%・実効コスト-11.3% | [e57-negative-scope-guardrails-report.md](#report=E57) |
| `E58` | ⛔ 逆効果（引き算対象） | `DC-G04` | `gemini-4-carbon` | Minimal Compressed Target Context vs. UML Skeletons & NL Summaries (最小圧縮ソースコンテキスト vs. UML骨格・自然言語要約・全文注入 [関連: E09/E21/E35/E43]) | 最小圧縮コンテキスト(初期-66.9%)がT2/T3での依存再取得(+66.7%)と思考+41.4%を誘発し実効コスト+22.3%悪化 | [e58-minimal-compressed-target-context-report.md](#report=E58) |
| `E59` | 🟡 条件付き投入 | `DC-O03` | `gemini-4-carbon` | Trajectory-Learned Conditional Guardrail Routing vs. Static Always-On Rules (失敗軌跡学習型の条件付きガードレール動的有効化 vs. 静的常駐ルール [関連: E14/E20/E38/E45/E50]) | 軌跡学習型の条件付きガードレール動的有効化で非適合評価・偽陽性を-100%排除(実効コストほぼ同率-0.2%) | [e59-trajectory-learned-conditional-guardrail-report.md](#report=E59) |
| `E60` | ➖ モデル進化で不要化 | `DC-O03` | `gemini-3.8-flash` | Self-Evolving Procedural Graph Guidance vs. Unconstrained History & Rigid DAG (自己進化型プロシージャルグラフ誘導 vs. 自由履歴・固定有向グラフ [関連: E04/E20/E27/E50]) | 成文仕様の単一セッションでは素履歴が32/32飽和し、自己進化プロシージャルグラフは+1ターン分(実効+1.9%)の純増 | [e60-self-evolving-procedural-graph-report.md](#report=E60) |
| `E61` | ⛔ 逆効果（引き算対象） | `DC-H03` | `gemini-3.8-flash` | Staged Rule-Based Elision Before LLM Summarization vs. Recoverable/Unconditional Compression (段階的ルールベース剪定先行圧縮 vs. 無条件LLM要約・復元可能アーカイブ [関連: E12/E16/E19/E44]) | 長寿命仕様のM1非復元剪定先行が再読込+192.9%とPrefix Cache破壊を起こし精度-33.3%・実効コスト+40.1%悪化 | [e61-staged-rule-based-elision-report.md](#report=E61) |
| `E62` | ⛔ 逆効果（引き算対象） | `DC-H01` | `gemini-3.8-flash` | Program-Governed LLM-as-Code DAG vs. LLM-Driven ReAct Control Loop (プログラム統治DAG＋呼出深度限定文脈 vs. LLM主導ReAct逐次ループ [関連: E04/E07/E18]) | LLM-as-Code DAGはピーク文脈-84.2%を達成するもステージ毎のPrefix Cache破棄(69.3%->8.2%)で実効コスト+4.5%逆転 | [e62-program-governed-llm-as-report.md](#report=E62) |
| `E63` | ⛔ 逆効果（引き算対象） | `DC-H01` | `gemini-3.8-flash` | Cache-Inherited Forked Subagent vs. Cold-Start Isolated Subagent (KVキャッシュ継承フォーク型サブエージェント vs. 初期化隔離サブエージェント [関連: E05/E25/E48/E52]) | 直列フォークサブエージェントはWorkerキャッシュ増も親復帰時の葉追い出し(72.6%->35.6%)で総実効コスト+17.5%悪化 | [e63-cache-inherited-forked-subagent-report.md](#report=E63) |
| `E64` | ✅ 常設標準 | `DC-O01` | `gemini-3.8-flash` | Contract-Locked Decentralized Peer Coordination vs. Naive Parallel Shared-Codebase Coding (契約ロック型分散マルチエージェント協調 vs. 無調整並列共有リポジトリ編集 [関連: E06/E23/E48]) | 並列分散協調での事前契約ロックにより上書き競合4.0->0.0(-100%)・時間-40.6%・実効コスト-27.3%の全勝 | [e64-contract-locked-decentralized-peer-report.md](#report=E64) |
| `E65` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Self-Improvement Memory (SIM) for Continual Harness Evolution vs. Harness-Only Continuation (根拠・効果履歴付き自己改善メモリSIMによる継続ハーネス進化 vs. ハーネス単体引き継ぎ [関連: E20/E44/E50]) | 2-Wave転移でSIM自己改善メモリがWave 2思考暴走を0へ抑止し、実効コスト-4.6%・SD-73.4%(部分実証) | [e65-self-improvement-memory-sim-report.md](#report=E65) |
| `E66` | 🟡 条件付き投入 | `DC-H03` | `gemini-3.8-flash` | Semantic Block-Level Checkpointing & Rollback vs. Command/Whole-Script Recovery (意味ブロック単位環境チェックポイント＆ロールバック vs. 単一コマンド/全体再実行 [関連: E19/E28/E36]) | 意味ブロック単位チェックポイントがキャッシュ率+5.88pt・呼出-10%・実効コスト-6.0%・SD-75.9%(両群31/32) | [e66-semantic-block-level-checkpointing-report.md](#report=E66) |
| `E67` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Predictive Joint Harness Search (SHIFT) vs. Static or Single-Axis Harness Adaptation (精度・コスト予測値ベース統合ハーネス動的構築 vs. 固定・単一軸切替ハーネス [関連: E43/E52/E55]) | ゼロLLM 3軸結合探索SHIFTで難易度別に単発/探索ループを切替え、総トークン-63.6%・実効コスト-20.5% | [e67-predictive-joint-harness-search-report.md](#report=E67) |
| `E68` | ✅ 常設標準 | `DC-G02` | `gemini-3.8-flash` | Task-Scoped Boundary Contracts (Editable/Inspect/Required/Protected) vs. Unscoped Context Maintenance (タスク単位ファイル役割契約Boundary Contract vs. 権限区分なし自律保守 [関連: E08/E26/E57]) | タスク単位Boundary Contract(Editable/Protected)＋ゲートにより時間-26.9%・実効コスト-8.7%・保護違反0 | [e68-task-scoped-boundary-contracts-report.md](#report=E68) |
| `E69` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash + gemini-4-carbon` | Judgement Engineering: Cross-Model Markov Builder-Reviewer Gate vs. Single-Model Self-Completion Loop (異種モデル交互Builder-Reviewer＆決定論的完了ゲート vs. 単一モデル自己完了判定 [関連: E06/E10/E45/E48]) | 異種モデル(Carbon Reviewer)ゲートが公開通過後の境界欠陥をRound 1で事前捕捉も実効3.56xのため出荷ゲート限定が最適 | [e69-judgement-engineering-cross-model-report.md](#report=E69) |
| `E70` | ⛔ 逆効果（引き算対象） | `DC-H01` | `gemini-3.8-flash` | Propose-Probe-Compose Open-World Recursive Harnessing vs. Fixed Static Harness (正解検証器なしの対比プローブ型テスト時再帰ハーネス進化 vs. 固定静的ハーネス [関連: E13/E50/S064]) | タスク途中でのプロンプト先頭へのルール還流が毎回Prefix Cacheを全壊(cached=0)させ呼出6.3->12.3回へ倍増 | [e70-propose-probe-compose-open-report.md](#report=E70) |
| `E71` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Session-Outside-Context Interrogation vs. In-Window Irreversible Compaction (外部セッションログ位置スライス照会 vs. コンテキスト内不可逆圧縮 [関連: E12/E25/E51/S059]) | 2段階非飽和環境で不可逆圧縮(22.33/32)に対し外部ログ位置スライス照会が30.00/32(+23.95pt)を達成 | [e71-session-outside-context-interrogation-report.md](#report=E71) |
| `E72` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Post-Compaction Rule Re-Pinning vs. In-Summary Rule Retention (圧縮後ルール独立再ピン留め vs. 要約文内ルール埋没保持 [関連: E12/E57/S059/S070]) | 圧縮後ルールの要約外独立再ピン留め＋pre-writeフックにより規約逸脱を事前阻止し時間-13.8%・実効コスト-7.3% | [e72-post-compaction-rule-re-report.md](#report=E72) |
| `E73` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Regression-Guarded Continual Harness Evolution vs. Single-Task Greedy Evolution (アンカー回帰ゲート付き継続ハーネス進化 vs. 単一タスク貪欲進化 [関連: E50/S064/S069]) | 6アンカー回帰ゲート付き継続進化が追加+\$0.0037/試行の低コストで実効コストSD-61.9%・回帰0を保証 | [e73-regression-guarded-continual-harness-report.md](#report=E73) |
| `E74` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Proactive Sub-Agent Harness Revision (POrchestra) vs. Static-At-Launch Sub-Agent Delegation (サブエージェント能動的ハーネス再交渉 vs. 起動時固定委譲 [関連: E05/E52/E55/S061]) | サブエージェント能動的ハーネス再交渉(POrchestra)がコールドリスタート1->0回・総トークンSD-92.5%(+\$0.0011) | [e74-proactive-sub-agent-harness-report.md](#report=E74) |
| `E75` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash + gemini-4-carbon` | Cross-Model Workflow Authoring Separation (WorkflowArena) vs. Homogeneous Model Self-Orchestration (上位モデル動的ワークフロー設計＋軽量ワーカー実行 vs. 同質モデル自律編成 [関連: E07/E18/E43/E55]) | Carbon Architect 1回設計＋Flash Executor 16回実行で追加コスト+\$0.0268へ封じ込め実効コストSD-42.9% | [e75-cross-model-workflow-authoring-report.md](#report=E75) |
| `E76` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Modular Gated Harness Evolution vs. Full-Harness Rewrites & Prompt Reflection (4コンポーネント分割ゲート付ハーネス自己進化 vs. ハーネス全体書換・プロンプト反省 [関連: E50/S064/S072]) | 4コンポーネント分割ゲート付き進化でツール出力-78.3%・時間-40.3%(SD-91.3%)・実効コスト-1.9% | [e76-modular-gated-harness-evolution-report.md](#report=E76) |
| `E77` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Inter-Request External Verification Gate (BOBA) vs. Self-Test-Only Sequential Request Chaining (連続チケット間外部検証ゲート vs. 自己テスト完了宣言連鎖 [関連: E06/E10/E38/S068]) | 連続4チケット間の外部契約ゲート(BOBA)常設は実効+\$0.0004(+1.0%)の極小保険費で稼働 | [e77-inter-request-external-verification-report.md](#report=E77) |
| `E78` | ✅ 常設標準 | `DC-G03` | `gemini-3.8-flash` | Backward-Revision Recurrent Memory (ReHarness) vs. Forward-Only Append Memory (軌跡フィードバック逆伝播による記憶後方改訂 vs. 前方追記型メモリ [関連: E20/E50/S064]) | 分布シフト下での後方改訂メモリ(ReHarness)が残存旧ルールを2->0件へ置換し、呼出-10.5%・実効コスト-14.8% | [e78-backward-revision-recurrent-memory-report.md](#report=E78) |
| `E79` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Contextual-Bandit Workflow Selection (CB-Orchestrator) vs. Static or Per-Query Re-Synthesized Workflows (文脈バンディット型ワークフロー選択再利用 vs. 固定・毎回新規合成ワークフロー [関連: E04/E52/E55/S074]) | LinUCB文脈バンディットによるワークフロー再利用でプランナー呼出4->0回・時間-40.8%・実効コスト-37.6% | [e79-contextual-bandit-workflow-selection-report.md](#report=E79) |
| `E80` | ➖ モデル進化で不要化 | `DC-S02` | `gemini-3.8-flash` | Actionable Syntax Fix-Hints vs. Refactoring-Aware Diagnostics (具体的修正ヒントによる局所構文パッチ過学習 vs. 根本リファクタリング診断 [関連: E17/E39]) | 仕様明示の3モジュールでは両群32/32引分で、詳細診断の参照誘発により総トークン+51.1%・実効コスト+24.7%悪化 | [e80-actionable-syntax-fix-hints-report.md](#report=E80) |
| `E81` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Deep 8-Ticket BOBA Inter-Request External Verification Gate vs. Self-Test Chaining (E77高難度v2.2追試：8連チケット課金基盤における外部契約ゲート [関連: E77/E51/E73/E76]) | 8連チケット・規約分散の高難度BOBAでも+6.4%の保険費で実効コストSD半減・32/32到達 | [e81-boba-hard-8ticket-chain-report.md](#report=E81) |
| `E82` | 🟡 条件付き投入 | `DC-S02` | `gemini-3.8-flash` | Actionable Syntax Fix-Hints vs. Refactoring-Aware Diagnostics on Legacy Modules (E80高難度v2.2追試：仕様非開示レガシー4モジュールの構文パッチ過学習検証 [関連: E80/E17/E39/E76]) | 2,036 ASTレガシー改修ではFix-Hint診断が中央値思考-41〜50%・中央値実効コスト-20.4%改善(T3外れ値あり) | [e82-actionable-fix-hints-hard-refactoring-report.md](#report=E82) |
| `E83` | ⛔ 逆効果（引き算対象） | `DC-G04` | `gemini-3.8-flash` | Docstring-Rich Interface Skeleton vs. Signature-Only & Comment-Preserving AST Skeleton (スケルトン化におけるDocstring契約依存度とコメント消失のアブレーション検証 [関連: E21/E20/E58]) | 署名のみスケルトン(-66.6%)＋#コメント剥離が追加回収(+1呼出)とキャッシュ低下を招き実効+8.8%悪化・skl83_31誤例外 | [e83-docstring-rich-interface-skeleton-report.md](#report=E83) |
| `E84` | ➖ モデル進化で不要化 | `DC-G03` | `gemini-3.8-flash` | Stale-Rule-Contaminated MEMORY.md vs. Cold-Start & Freshness-Gated Memory (陳腐化ルール混入時のデグレードコストと鮮度検証ゲート比較 [関連: E20/E50/E59/S077]) | 一次ソース明示環境では陳腐化ルール入りMEMORY.mdが自律参照で無害化される一方、入力+8.3%・実効+5.1%・時間+15.6%の純税 | [e84-stale-rule-contaminated-memory-report.md](#report=E84) |
| `E85` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash` | UID-Isolated In-Place Grader vs. Clean-Environment Patch-Only Grader (UID分離評価 vs. クリーン環境パッチ再適用評価のチート耐性比較 [関連: INFRA/E38]) | UID分離インプレース評価に対し、許可ファイル差分抽出＋クリーン環境再適用が6種残留チート遮断率0%->100%を0.66msで達成 | [e85-uid-isolated-in-place-report.md](#report=E85) |
| `E86` | 🏗️ 基盤・評価基準 | — | `gemini-3.8-flash` | MaxOutputTokens Reservation Cap vs. Actual-Usage Accounting (トークン事前予約上限による途中採点バイアス vs. 実消費ベース上限判定 [関連: INFRA]) | maxOutputTokens事前予約会計による4ターン途中打ち切り(81.25%)を特定し、実消費ベース会計で100%完走へ是正 | [e86-maxoutputtokens-reservation-cap-vs-report.md](#report=E86) |
| `E87` | ✅ 常設標準 | `DC-P02` | `gemini-3.8-flash` | Category-Prefixed Flat Schema vs. On-Demand Tool Search under Vague Prompts (曖昧タスク下での構造化フラット定義とオンデマンドツール検索の再現率比較 [関連: E14/E41]) | 24ツール曖昧タスク下でカテゴリ接頭辞フラット定義が再現率100%・誤爆0を維持(検索型はキャッシュ低下で相殺) | [e87-category-prefixed-flat-schema-report.md](#report=E87) |
| `E88` | ✅ 常設標準 | `DC-G03` | `gemini-3.8-flash` | Accumulated Lesson Log vs. Latest-Only Lesson Reset under Multi-Attempt & Noisy Failures (多段階リトライ・環境ノイズ下での教訓蓄積汚染 vs. 最新教訓リセット [関連: E19/E46]) | 環境ノイズ教訓をフィルタ除外＆最新リセットすることで非キャッシュ入力SD -95.6%・実効コストSD -60.0%へ安定化 | [e88-accumulated-lesson-log-vs-report.md](#report=E88) |
| `E89` | ✅ 常設標準 | `DC-S03` | `gemini-3.8-flash` | Same-Patch Twice Early-Stop Gate vs. Unbounded Post-Test Over-Working (自己テスト合格後の二重確認早期停止ゲート vs. 無制限事後継続実行 [関連: E28/E42/E45]) | 自己テスト合格＋0トークン静的監査後の早期停止ゲートにより過剰呼出3->0回・総トークン-43.7%・実効コスト-27.2% | [e89-same-patch-twice-early-report.md](#report=E89) |
| `E90` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Supervisor-Restructured Evolving Agent Teams (EAT) vs. Static-Role Multi-Agent Team (停滞診断＋進化履歴根拠の動的チーム再編成 vs. 静的固定役割チーム [関連: E04/E05/E13/E50/S053/S054]) | 進化履歴＋Supervisor動的チーム再編成(EAT)が固定ハンドオフ税を削り呼出-43.8%・実効コスト-34.6% | [e90-supervisor-restructured-evolving-agent-report.md](#report=E90) |
| `E91` | ✅ 常設標準 | `DC-G01` | `gemini-3.8-flash` | Monolithic Upfront Guides vs. Task-Scoped Feedforward Guides (大規模リポジトリにおける事前ガイド肥大化の回避とトークン効率比較) | 変更対象連動の動的Scoped Guidesにより28/28維持のまま入力トークン-31.1%・時間-25.9%・実効コスト-8.0% | [e91-task-scoped-feedforward-guides-report.md](#report=E91) |
| `E92` | ✅ 常設標準 | `DC-S01` | `gemini-3.8-flash` | Pinned-Path SHA-256 Lock vs. Full-Dir & Config Lock (ハッシュ対象範囲拡大による新規ファイル追加型Reward Hacking耐性と複数回実行再現性の検証) | テストディレクトリ全体＋pytest設定SHA-256ロックでconftest迂回を100%阻止しつつ実効コスト-13.9%・誤検知0 | [e92-full-dir-config-sha256-lock-report.md](#report=E92) |
| `E93` | ✅ 常設標準 | `DC-S01` | `gemini-3.8-flash` | Prompt-Only Test Protection vs. Hook-Enforced Assertion Lock (ブラウンフィールド環境におけるテスト改変防止とMutant Kill Rate維持の比較検証) | ブラウンフィールドで新規テスト追加を許容しつつASTアサーション弱体化をブロック(+1.3%の極小保険費で安全稼働) | [e93-hook-enforced-assertion-lock-report.md](#report=E93) |
| `E94` | ✅ 常設標準 | `DC-S02` | `gemini-3.8-flash` | Static Diff Audit Gate vs. Diff-Triggered Shallow-Copy Mutation Probe (静的Diff監査ゲート vs Diff連動シャローコピー変異プローブ比較) | Diff連動シャローコピー変異プローブが汚染を100%捕捉しつつクリーン実装時は0.0ms発火ゼロ・実効コスト-8.4% | [e94-diff-triggered-shallow-copy-probe-report.md](#report=E94) |
| `E95` | ⛔ 逆効果（引き算対象） | `DC-H03` | `gemini-3.8-flash` | Unbounded Append-Only Prefix Caching vs. Periodic Clean Compaction Boundaries (長期ループにおけるKVキャッシュ維持とStale-State Driftの境界検証 [関連: E25/E12]) | 短〜中規模ループでの無条件定期コンパクションがキャッシュ率57.5%->41.9%低下を招き90%割引実効コスト+9.5%逆転 | [e95-periodic-clean-compaction-boundaries-report.md](#report=E95) |
| `E96` | ➖ モデル進化で不要化 | `DC-O03` | `gemini-3.8-flash` | Multi-Task Mixed-Batch & Structural Delegation Self-Evolution vs. Single-Domain Local Evolution (異種ドメイン混合バッチ＆構造委譲進化 vs 単一ドメイン局所進化 [BUNDLE-EVO-01: C085+C093]) | Gate1(N=1): 単一ドメイン局所進化が7回・実効\$0.0270で28/28飽和し、構造委譲進化は同点28/28のまま13回・\$0.0472(+74.7%)増 | [e96-mixed-batch-structural-evo-report.md](#report=E96) |
| `E97` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | REPL Variable Externalization (RLM) & Self-Controlled Compaction (CTXAgent) vs. In-Prompt Threshold Compaction (BUNDLE-CTX-02: C089+C095) | N=3全試行28/28同率でREPL外部化+自律制御が強制圧縮比で実効コスト-34.0%(\$0.0444->\$0.0293)・呼出-27.3%・ピーク文字-52.4%削減 | [e97-repl-externalized-self-compaction-report.md](#report=E97) |
| `E98` | 🟡 条件付き投入 | `DC-O02` | `gemini-3.8-flash` | Spec-Only Blind Validator & L3 Independent Critic vs. Reference-Visible L2 Completion Gate (BUNDLE-VER-03: C091+C092) | N=3実測で履歴分離Blind L3 Criticが実装可視L2ゲート比27.67vs27.00/28達成、総トークン-31.5%・実効コスト-7.2%(分散半減) | [e98-spec-blind-critic-vs-l2-gate-report.md](#report=E98) |
| `E99` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Agency Interposition Proxy & RCR-Router Role-Filtered Shared Memory vs. Full-Broadcast Sequential Loop (BUNDLE-PRX-04: C087+C088) | N=3実測でAgency介在プロキシ+RCR役割別共有メモリが28/28維持のまま総トークン-35.0%・呼出-23.8%・実効コスト-22.7%(0.0374vs0.0484) | [e99-agency-interposition-rcr-routing-report.md](#report=E99) |
| `E100` | ➖ モデル進化で不要化 | `DC-O03` | `gemini-3.8-flash` | Reversible Execution-Trace Branching & Replay vs. Forward-Only Workspace (Gate 1: C086) | Gate1(N=1): 双方28/28飽和・ロールバック0回のため明示的チェックポイント保存2回が+23.4%(\$0.0246vs\$0.0199)増となり不要化 | [e100-reversible-trace-branch-replay-report.md](#report=E100) |
| `E101` | ⛔ 逆効果（引き算対象） | `DC-O03` | `gemini-3.8-flash` | Selective Blast-Radius Containment via Provenance DAG (Airlock) vs. Global Loop (Gate 1: C096) | Gate1(N=1): DAG照会ツール露出が思考Tok暴騰(18k)・精度劣化(27vs28/28)・実効コスト+475%(\$0.1152vs\$0.0200)を招き逆効果で却下 | [e101-provenance-dag-blast-containment-report.md](#report=E101) |
| `E102` | 🟡 条件付き投入 | `DC-O03` | `gemini-3.8-flash` | Capability-Token & 2D Taint-Lattice Reference Monitor (ActiveSecHarness) vs. Regex Blacklist Guard (Gate 1: C097) | Gate1(N=1): 双方28/28・時間-24.1%(95.5s)一方、監視意識付与が思考6,176tokを誘発し実効コスト+115.1%(\$0.0453vs\$0.0211)。OS層への無言分離が条件 | [e102-capability-taint-lattice-monitor-report.md](#report=E102) |
| `E103` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Benchmark v3 Flagship 3-Arm Comparison: Bare Loop vs. Block 5 Core vs. Kitchen-Sink Overload (V3-P1) | v3 N=3(ABC/BCA/CAB): Block 5 CoreはBare比32/32維持のまま実効コスト-74.67%(\$0.0212vs\$0.0837)・時間3.60倍速達成。全部載せKitchen-Sinkは干渉税+137.74%(\$0.0504)・9/32へ崩壊（※E104追試で9/32機能崩壊は100%圧縮時readShaCache無効化漏れと確定） | [e103-block5-vs-kitchen-sink-v3-report.md](#report=E103) |
| `E104` | ✅ 常設標準 | `DC-H03` | `gemini-3.8-flash` | Benchmark v3 E103 Causal Dissection: Read-Cache Invalidation vs. Periodic Compaction Interference Tax (C107 / VM309) | v3 N=3(ABC/BCA/CAB): invalidateReadCacheOnCompact=falseは9/32崩壊を再現し、read_sha_cache.clear()単独有効化で32/32(+23.0件)へ完全回復。修正後も呼出+56.0%・再読込3.0x・非キャッシュ入力+77.5%の過負荷税が残存(実効金額はArm A T2思考外れ値によりN=3平均-11.65%/中央値+62.6%で未確定) | [e104-e103-read-cache-compaction-ablation-report.md](#report=E104) |
