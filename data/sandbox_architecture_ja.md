# AIエージェント評価で「カンニング」や「キー漏洩」をどう防ぐか？Proxmox＆systemd隔離検証基盤の設計と限界

> 本記事は、AIコーディングエージェントの実践設計パターン（全41パターン）を実機で定量A/Bテストする **[AI Labo「ハーネスエンジニアリング実機ベンチマーク」シリーズ](#lang=ja)** の **「検証環境・アーキテクチャ編（Methodology & Eval Infrastructure）」** です。
> AIエージェントの評価基盤を作る際に直面する「テストコードの覗き見・改ざん」「APIキー管理と予算暴走」「再現性のあるクリーン環境の構築」に対して、私たちが **Proxmox VE × QEMU Guest Agent（`virtio-serial`）× Linux UID / `systemd` サンドボックス** をどう組み合わせたのか、その実装詳細と運用中に踏んだ罠、そして**現構成のセキュリティ上の限界（今後の改善課題）**までを包み隠さず公開します。


## 忙しい人向けの結論（TL;DR）

自律型AIコーディングエージェントの性能やハーネス設計を「公平かつ安全に」ベンチマークしようとすると、以下の **3つの課題（トリレンマ）** に直面します。

1. **評価の汚染・カンニング問題（Reward Hacking / Eval Cheating）**：エージェントと同じ権限・同じディレクトリ空間に採点テストを置くと、バグを直す代わりに「テストコードを書き換えてPassにする」「採点スクリプトを覗き見して境界値だけハードコードする」といった抜け道が成立してしまう。
2. **APIキー露出・課金暴走リスク**：検証環境内に直接 `GEMINI_API_KEY` 等のクレデンシャルを渡すと、環境変数やログからの漏洩リスクや、無限リトライによる課金事故が生じる。
3. **ネットワーク遮断とLLM通信のジレンマ**：安全のために実験VMからネットワークインターフェース（NIC）を外すと、今度は外部のクラウドLLM APIを呼び出せなくなる。

これらに対処するため、ミニPC（**Proxmox VE**）と操作端末（**macOS**）を組み合わせて以下の **「NICなしVM × リレー中継 × OSレベル権限分離」の評価基盤（AI Labo）** を構築しました。

* **ネットワーク隔離VM（NIC 0枚）＋ 検査付きリレー中継**：実験VMにはNICを持たせず、唯一の外部通信経路を QEMU Guest Agent（QGA / `virtio-serial`）経由のJSON受け渡しに限定。Mac側のリレーサーバーが `Keychain` からAPIキーを読み込み、呼び出し回数・トークン上限・予算上限を検査した上で代理送信する（**VM内のAPIキー存在ゼロ**）。
* **Linux UID と `systemd`（`ProtectSystem=strict` / `InaccessiblePaths`）によるOSレベルの分離**：エージェント実行中（`labexp` ユーザー）は、`ProtectSystem=strict` と `ReadWritePaths` により編集対象のソースファイル以外への書き込みを禁止し、`InaccessiblePaths` によって採点コード（`evaluation/`）へのアクセスを拒否。
* **キャッシュ済みISO生成（約0.8秒）と使い捨てクローンVMによる再現性確保**：InRelease署名からSHA-256ハッシュチェーンで検証した `.deb` キャッシュと実験コードを `iso9660` イメージに焼き込み（約0.8秒）、停止維持されたゴールデンベースVMから毎回フルクローンして **1実験あたり全体約60〜90秒** でクリーンに実行・停止。

---

## 1. なぜ「同一ユーザー・同一環境の素朴な実行」ではベンチマークが歪むのか？

AIエージェントの評価（Evals）を回したことがあるエンジニアなら、一度はヒヤッとする経験をしているはずです。
「エージェントにバグ修正タスクを与えたら、1ターンでテストが通った！」と思って差分を見ると、本番コードは直っておらず、**テストファイル側に `pytest.skip()` や甘いアサーションへの書き換えが入っていた** —— いわゆる **Reward Hacking（報酬ハッキング / テスト改ざん）** です。

同じユーザー権限・同じファイルシステム空間に「AIエージェント（Generator）」と「採点テスト（Verifier）」をそのまま同居させると、以下の問題が発生します。

| 素朴な実行環境で起きる問題 | なぜ起きるのか？（構造的要因） | AI Labo 基盤での対策アプローチ |
| :--- | :--- | :--- |
| **① 採点テストの覗き見（カンニング）** | 同じ権限で読める場所に最終採点テストがあると、ファイル探索や閲覧ツール経由でテストケースの入力値を知ることができてしまう | 別UID（`labjudge`、`mode 0750`）＋ `systemd` の **`InaccessiblePaths`** により、エージェント実行中は採点ディレクトリへのアクセスをOSレベルで拒否（`EACCES`） |
| **② 既存テストや周辺ファイルの改ざん** | ファイルシステム全体が書き込み可能だと、編集対象外のファイルやテストスクリプトを書き換えて合格を偽装できる | **`ProtectSystem=strict`** でファイルシステム全体を読み取り専用マウントし、`ReadWritePaths` で指定した対象 `.py` ファイルの in-place 更新のみを許可 |
| **③ APIキーの露出と予算超過** | ゲスト環境内にAPIキーを渡すと、デバッグ出力やプロンプト経由での漏洩リスクや、ループ暴走時の課金リスクがある | VM内には **APIキーもNICも渡さない**。Mac側のリレーが `maxOutputTokens` と累積トークン・金額上限を検査して代理呼び出し |
| **④ 実験ごとの環境ドリフト（汚染）** | 同じ環境を使い回すと、前回のプロセスや一時ファイルが残り、実験間の比較条件がズレる | 停止維持された **Debian 13 ベースVM** から実験ごとにフルクローンし、読み取り専用CD-ROM（ISO）から初期コードを展開 |

> 💡 **なぜ Docker コンテナではなく「Proxmox VM ＋ systemd」を選んだのか？**
> もちろん、Docker でも「エージェント用コンテナと採点用コンテナを分ける」「`--network none` と `--read-only` を使う」「シークレットをホスト側プロキシに置く」といった構成を組めば同等の分離は可能です。
> その上で私たちが Proxmox VM を選んだ理由は、① **ホストカーネル共有を避け、万が一のカーネル・コンテナ境界突破リスクをミニPC内のゲストVMに閉じ込めるため**、② **LVM フルクローンと `iso9660` CD-ROM マウントにより、OS起動状態やパッケージ構成を含めたスナップショット単位の再現性・監査証跡（VM設定ハッシュ）を残しやすいため** です。

---

## 2. システム全体アーキテクチャ（Mac × Tailscale × Proxmox × 隔離VM）

本基盤は、手元の操作・中継端末（**macOS**）と、プライベートVPN（**Tailscale 1対1ピア制限**）で接続されたミニPC（**Proxmox VE ホスト**）の2階層で構成されています。

```mermaid
flowchart TB
    subgraph Cloud["外部クラウド (Internet)"]
        LLM["外部 LLM API (Gemini API / HTTPS)"]
    end

    subgraph Mac["操作・中継端末 (macOS / Controller)"]
        Keychain["OS Keychain / 0400 Secret<br/>(APIキーをメモリ読込)"]
        Orchestrator["実験オーケストレーター<br/>(Phase 1 / 2 進行制御)"]
        Relay["プライベートAPIリレー<br/>(トークン・回数・コスト上限監視)"]
        EvidenceStore["証跡ストレージ<br/>(7証跡 + SHA256マニフェスト保存)"]

        Keychain -->|"1. 起動時に1回だけ読込"| Relay
        Orchestrator -->|"2. 子プロセス起動・管理"| Relay
        Relay -->|"11. 検証済み7証跡の保存"| EvidenceStore
    end

    subgraph VPN["プライベートメッシュVPN (Tailscale / 1対1ピア制限)"]
        SSH_Tunnel["鍵認証 SSH トンネル (制御コマンド経路)"]
        HTTP_Relay["限定 HTTP リレー (Peer IP固定データ経路)"]
    end

    subgraph MiniPC["ミニPC：仮想化基盤 (Proxmox VE Host)"]
        HostDriver["ホストコントローラー (driver.py / safety_base)"]
        ISOBuilder["ローカルISOビルダー & .deb キャッシュ"]
        TemplateVM["ゴールデンベース VM (Debian 13 / 停止維持)"]
        MgmtVM["管理・監査ブローカー VM (台帳ハッシュ保持)"]

        subgraph ExpVM["実験用サンドボックス VM (実験ごとにクローン / NIC 0枚)"]
            Serial0["serial0 (/dev/ttyS0)<br/>(起動時ブート進捗通知のみ)"]
            QGA["virtio-serial (QGA)<br/>(qm guest exec によるRPC制御)"]
            CDROM["読み取り専用仮想CD-ROM × 2 (ide2 / ide3)"]

            subgraph AgentSandbox["AI実行サンドボックス (User: labexp / PrivateNetwork=yes)"]
                AgentProc["AIエージェント実行プロセス (Mode A / Mode B)"]
                WorkDir["作業ディレクトリ (root所有 0555 + ProtectSystem=strict)"]
                Outbox["Outbox / Inbox (推論リクエスト・応答JSON)"]
            end

            subgraph JudgeSandbox["独立採点サンドボックス (User: labjudge / PrivateNetwork=yes)"]
                JudgeProc["独立採点器 (judges.py / labjudge専用 0750)"]
                GradeDir["採点用コピー領域 & 採点結果JSON"]
            end
        end
    end

    %% Mac <-> VPN <-> MiniPC 間の接続
    Orchestrator -->|"3. Phase 1 ISO作成指示"| SSH_Tunnel
    Orchestrator -->|"4. Phase 2 実験実行指示"| SSH_Tunnel
    SSH_Tunnel -->|"SSH 実行"| ISOBuilder
    SSH_Tunnel -->|"SSH 実行"| HostDriver

    %% MiniPC 内部の事前準備・クローン・マウント接続
    HostDriver -->|"事前/事後の状態不変チェック"| MgmtVM
    HostDriver -->|"5. フルクローン生成指示"| TemplateVM
    TemplateVM -->|"クローン展開"| ExpVM
    ISOBuilder -->|"SHA256検証済みISOをマウント"| CDROM
    CDROM -->|"オフラインパッケージ & 初期コード展開"| QGA
    Serial0 -->|"ブート完了・QGA準備通知"| HostDriver
    QGA -->|"初期ワークスペース配置"| WorkDir
    QGA -->|"採点スイート配置 (0750)"| JudgeProc

    %% 実験中の AI 実行ループ接続
    HostDriver <-->|"6. qm guest exec (guest_rpc.py)"| QGA
    QGA -->|"AIサービス起動"| AgentProc
    AgentProc <-->|"対象コード読込・in-place更新"| WorkDir
    AgentProc <-->|"Turn要求書込 / 応答読込"| Outbox
    QGA <-->|"7. Outbox回収 / Inbox配信"| Outbox
    HostDriver <-->|"8. 推論JSON中継 / 証跡転送"| HTTP_Relay
    HTTP_Relay <-->|"Peer IP固定通信"| Relay
    Relay <-->|"9. countTokens & generateContent"| LLM

    %% AI完了後の独立採点・証跡回収接続
    QGA -->|"10a. AI終了後に採点サービス起動"| JudgeProc
    WorkDir -->|"成果物スナップショットをコピー"| GradeDir
    JudgeProc <-->|"秘密テスト・ミュータント検証 & 結果書込"| GradeDir
    GradeDir -->|"10b. 採点結果 & 7証跡回収"| QGA
```

### 全15コンポーネントの配置場所・権限・セキュリティ上の役割一覧表を見る


| 配置環境 | コンポーネント名 | 実行主体 / 権限 | 主な役割 | セキュリティ・安全性上の意味合い |
| :--- | :--- | :--- | :--- | :--- |
| **外部クラウド** | 外部 LLM API | クラウドサービス | 推論の実行（`countTokens` / `generateContent`） | MacのリレーからのみHTTPS通信を受け付ける。実験VMからは直接到達不可。 |
| **Mac (操作端末)** | OS Keychain / Secret | macOS `Security.framework` / `0400` | LLM APIキーの保管 | APIキーをVMやリポジトリに含めず、リレー起動時にメモリへ1回だけ読み込む。 |
| **Mac (操作端末)** | 実験オーケストレーター | ローカルユーザー | Phase 1（ISO生成）とPhase 2（実験実行）の全体進行 | SSH経由でミニPCのコントローラーを呼び出し、完了後に全証跡のハッシュを照合する。 |
| **Mac (操作端末)** | プライベートAPIリレー | ローカルユーザー (`serve_once.py`) | 推論要求の代理送信・予算監視 | **呼び出し回数上限・入出力トークン上限（`maxOutputTokens` 固定）・金額上限** を検査し、課金暴走を防ぐ。 |
| **Mac (操作端末)** | 証跡ストレージ | ローカルファイルシステム | 7つの証跡ファイルとSHA256マニフェストの保管 | 各実験の入出力・採点結果・トークン台帳を改ざん検知可能（Tamper-evident）な形で保存する。 |
| **プライベートVPN** | Tailscale 1対1トンネル | 暗号化メッシュVPN | Mac ⇔ ミニPC間の制御・リレー通信 | 送信元Peer IPを1対1に厳密制限し、ローカルLANや外部からの不正アクセスを遮断する。 |
| **ミニPC (Proxmox)** | ホストコントローラー | `root` (`driver.py` / `safety_base.py`) | VMクローン、QGA通信、事前・事後安全検証、Watchdog監視 | ホワイトリスト化された `qm` / `pvesh` コマンドのみを実行。ステージWatchdogでハングを検知する。 |
| **ミニPC (Proxmox)** | ローカルISOビルダー | `builder` ユーザー (`builder.py`) | 検証済み `.deb` キャッシュと実験コードのISO化 | 署名済み `InRelease` から `Packages` 経由でSHA-256ハッシュを検証した `.deb` 群と実験コードを読み取り専用ISOにする。 |
| **ミニPC (Proxmox)** | ゴールデンベースVM | 停止維持 (`VM9300`, `stopped`) | 全実験VMのクリーンな複製元（Debian 13） | 常に停止状態で設定ハッシュを監視・固定し、実験ごとの環境差分（ドリフト）をなくす。 |
| **ミニPC (Proxmox)** | 管理・監査ブローカーVM | 隔離VM (`VM100`) | 監査ログ・台帳ハッシュの保持 | 実験の前後で台帳ハッシュが変化していないことを毎回自動点検する。 |
| **実験用VM (NIC 0枚)** | `serial0` (`/dev/ttyS0`) | カーネル / ブートストラップ | 初回起動時のステージ進捗通知（片方向） | エミュレートされた16550 UART経由で、オフラインQGA導入完了までのブート進捗JSONをホストへ通知する。 |
| **実験用VM (NIC 0枚)** | `virtio-serial` (QGA) | `root` (`guest_rpc.py` / `qemu-ga`) | ホストとゲストVM間のRPC通信窓口 | `org.qemu.guest_agent.0`（ホスト側 `.qga`）経由で、`qm guest exec` により推論要求JSONと応答を受け渡す。 |
| **実験用VM (NIC 0枚)** | 仮想CD-ROM × 2 (`ide2` / `ide3`) | 読み取り専用 (`iso9660`) | 依存パッケージと実験ペイロードの提供 | ゲスト内から書き換え不可能なメディアとしてマウントし、インストーラーがSHA-256を照合して展開する。 |
| **実験用VM (NIC 0枚)** | AI実行サンドボックス | 非特権 `labexp` ユーザー | 課題を解くAIエージェント（Generator）の実行 | `ProtectSystem=strict` で全体をRead-Only化し、`InaccessiblePaths` で採点コードへのアクセスを拒否。 |
| **実験用VM (NIC 0枚)** | 独立採点サンドボックス | 非特権 `labjudge` ユーザー | AI終了後に起動する最終採点器（Verifier） | AIプロセス停止後にのみ起動し、AIからはアクセスできなかった秘密のテストスイートで採点する。 |



---

## 3. コア技術①：`systemd` 名前空間と Linux UID による「OSレベルの分離」と「多層ロック」

1つの実験VMの内部では、**「AIエージェント（`labexp`）」と「独立採点器（`labjudge`）」を別UIDおよび別 `systemd` ユニット（マウント名前空間）に分離** しています。

また、各実験のインストーラー（`guest/install.py`）は `root` 権限で以下のようにディレクトリとファイルの所有権・パーミッションを設定します。

* **採点ディレクトリ（`/opt/.../evaluation`）**：所有者を `root:labjudge`、パーミッションを `0750`（ファイルは `0640`）に設定し、そもそも通常のDAC（任意アクセス制御）の時点で `labexp` からは読めないようにしています。
* **作業ディレクトリ（`work_mode_a/`, `work_mode_b/`）**：ディレクトリ自体の所有者を `root:root`、パーミッションを `0555`（読み取り・検索のみ）に設定し、中にある編集対象のPythonファイル3つ（`validator.py`, `settlement.py`, `statement.py`）だけを `labexp` 所有（`0644`）で事前作成します。

その上で実行される2つの `systemd` ユニット定義（`E20` の実機コードより。読みやすさのため `ReadWritePaths` 等は折り返しなしの1行または複数行指定で表記）は以下の通りです。

### AI実行用ユニット（`ai-lab-e20-01-agent.service`）

```ini
[Unit]
Description=AI Lab E20 Episodic Gotchas Memory Isolated Agent Runner (VM224)

[Service]
Type=oneshot
User=labexp20
Group=labexp20
WorkingDirectory=/var/lib/ai-lab-e20-vm224-01
ExecStart=/usr/bin/python3 -I -B /opt/ai-lab-e20-vm224-01/guest/run_guest.py
Restart=no
KillMode=control-group
TimeoutStartSec=240
NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
PrivateNetwork=yes
ProtectSystem=strict
ProtectHome=yes
CapabilityBoundingSet=
AmbientCapabilities=
# 👇 ProtectSystem=strict 下で書き込みを許可するバインドマウント先（outbox と 3ファイル×2モードの計6ファイルのみ）
ReadWritePaths=/var/lib/ai-lab-e20-vm224-01/outbox /var/lib/ai-lab-e20-vm224-01/work_cold_start/validator.py /var/lib/ai-lab-e20-vm224-01/work_cold_start/settlement.py /var/lib/ai-lab-e20-vm224-01/work_cold_start/statement.py /var/lib/ai-lab-e20-vm224-01/work_episodic_memory/validator.py /var/lib/ai-lab-e20-vm224-01/work_episodic_memory/settlement.py /var/lib/ai-lab-e20-vm224-01/work_episodic_memory/statement.py
# 👇 採点コード (evaluation) や初期テンプレート (fixtures)、証跡領域は空ディレクトリ(0000)へオーバーレイしてアクセス拒否
InaccessiblePaths=/var/lib/ai-lab-e20-vm224-01/root /var/lib/ai-lab-e20-vm224-01/evidence /var/lib/ai-lab-e20-vm224-01/grade /opt/ai-lab-e20-vm224-01/evaluation /opt/ai-lab-e20-vm224-01/fixtures
```

### 独立採点用ユニット（`ai-lab-e20-01-grade.service`）

AIプロセス（`agent.service`）が終了し、`root` 側のRPCハンドラ（`guest_rpc.py`）が成果物のスナップショットを `grade/` 領域へコピーした後にのみ、別ユーザー `labjudge20` で以下の採点サービスが起動します。

```ini
[Unit]
Description=AI Lab E20 Episodic Gotchas Memory Isolated Grader (VM224)

[Service]
Type=oneshot
User=labjudge20
Group=labjudge20
WorkingDirectory=/var/lib/ai-lab-e20-vm224-01/grade
ExecStart=/usr/bin/python3 -I -B /opt/ai-lab-e20-vm224-01/evaluation/grade_comparison.py
Restart=no
KillMode=control-group
TimeoutStartSec=30
NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
PrivateNetwork=yes
ProtectSystem=strict
ProtectHome=yes
CapabilityBoundingSet=
AmbientCapabilities=
# 👇 採点器が書き込めるのは最終結果ファイル1つだけ
ReadWritePaths=/var/lib/ai-lab-e20-vm224-01/grader-output.json
InaccessiblePaths=/var/lib/ai-lab-e20-vm224-01/root /var/lib/ai-lab-e20-vm224-01/evidence /var/lib/ai-lab-e20-vm224-01/inbox /var/lib/ai-lab-e20-vm224-01/outbox /var/lib/ai-lab-e20-vm224-01/work_cold_start /var/lib/ai-lab-e20-vm224-01/work_episodic_memory
```

この構成により、エージェント実行中は以下の **多層防御（Defense in Depth）** が働きます。

1. **採点コードの中身の秘匿（DAC `0750` ＋ `InaccessiblePaths`）**：
   `systemd` の `InaccessiblePaths` は対象パスにパーミッション `0000` の空ディレクトリ（または空ノード）をバインドマウントする仕組みです。親ディレクトリを `ls` すれば `evaluation` という名前自体は存在しますが、中にアクセスしようとすると `Permission denied (EACCES)` となり、中身を読み取ることはできません。
2. **新規ファイル作成・削除・リネームの禁止（`ProtectSystem=strict` ＋ `root` 所有 `0555` ディレクトリ）**：
   新規ファイル作成や削除を阻んでいる主役は `ProtectSystem=strict` です。これによりファイルシステム全体が読み取り専用（Read-Only）マウントとなり、`ReadWritePaths` に列挙された既存ファイル6個だけが個別に書き込み可能としてバインドマウントされます（加えて作業ディレクトリ自体も `root` 所有の `0555` にしているため、`labexp` が `chmod` で権限を戻すこともできません）。また、Python起動時に `-I`（isolated mode）を付けているため、ユーザーサイトパッケージ等からのコード注入も無効化されています。
3. **構造化JSONアクションへの限定**：
   そもそも本ベンチマークの各ランナー（`E04`〜`E44`）では、LLMに任意のシェルコマンド（`bash`）を直接実行させるのではなく、リレー側（`serve_once.py`）とゲスト側（`pipeline_checks.py`）で厳密にスキーマ検証された構造化JSONアクション（指定3ファイルに対するパッチ適用や定義済み検証ツールの呼び出し）のみを受理し、`ast.parse()` が通ったコードだけを `os.open(..., os.O_WRONLY | os.O_TRUNC | os.O_NOFOLLOW)` で既存 inode に上書きしています。

> 💡 **補足：ミューテーションテスト（Mutation Kill Rate）はどう使っているのか？**
> 本シリーズのいくつかの実験（例：`E06` Blind TDD や `E10` Adversarial Critic）では、エージェントに「本番コード（実装）」だけでなく「テストコード（`test_suite.py`）」も提出させています。
> その際、「エージェントが自分の実装を通すだけの甘いテスト（例：境界値をチェックしないテスト）を書いていないか？」を定量評価するため、採点器（`judges.py`）側で **「正解リファレンス実装にわざと1箇所ずつバグ（`<` を `<=` に変える、`bool` 拒否を外す等）を埋め込んだ6種類のミュータント（変異体）」** を用意し、エージェントが書いた `test_suite.py` がその6個のミュータントをすべてテスト失敗として検出（Kill）できるかを測定しています。

---

## 4. コア技術②：NIC 0枚のVMと外部LLMを繋ぐ「2種類のシリアル経路」と「検査付きリレー」

実験VMにはネットワークインターフェース（NIC）が1枚も付いていません（起動時に `/sys/class/net` に `lo` しか存在しないことを検証して起動条件としています）。
そのため、厳密には「完全な物理エアギャップ」ではなく、**「TCP/IPネットワークを遮断し、外部との通信経路をホスト経由のシリアル／QGAチャネルと検査付きリレーの1本だけに絞り込んだアーキテクチャ」** です。

ここで重要なのが、Proxmox ホストとゲストVMの間で **2種類の異なるシリアル経路を役割分担させている点** です。

1. **`serial0`（ゲスト内 `/dev/ttyS0`、エミュレートされた 16550 UART）**：
   * **用途**：VM初回起動時、まだ QEMU Guest Agent（QGA）がインストール・起動される前の **「ブートストラップ進捗通知（片方向）」** にのみ使用します。CD-ROMからオフラインで `.deb` パッケージ（`qemu-guest-agent` 等）が展開され、QGAの準備が整った瞬間（`common_prepared_QGA_acceptance_pending`）をホスト側の `driver.py` が `/var/run/qemu-server/<vmid>.serial0` から検知します。
2. **`virtio-serial`（QGA チャネル `org.qemu.guest_agent.0`、ホスト側 `.qga`）**：
   * **用途**：QGA起動後の **「実験ペイロード投入・ターンごとの推論リクエスト回収（`Outbox`）・応答配信（`Inbox`）・7証跡回収」** というすべての双方向RPCに使用します。ホストの `driver.py` から `/usr/sbin/qm guest exec <vmid>` を呼び出して `guest_rpc.py` を駆動します。

1回の実験（Phase 1 のISO生成約0.8秒 ＋ Phase 2 のVMクローン・QGA導入約25秒・推論・採点・シャットダウンまで含めて **全体約60〜90秒**）の時系列シーケンスは以下の通りです。

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as エンジニア
    participant Mac as Mac (Orchestrator & Relay)
    participant PVE as ミニPC (Proxmox Host)
    participant VM as 実験専用VM (NIC 0枚)
    participant LLM as 外部 LLM API

    Engineer->>Mac: Phase 1 & Phase 2 実行開始
    Mac->>PVE: [Phase 1] 検証済み .deb キャッシュ再利用 & 実験ISO生成 (約0.8秒)
    PVE-->>Mac: ISO SHA256 & マウント検証完了

    Mac->>Mac: [Phase 2] KeychainからAPIキー読込 & リレー起動
    Mac->>PVE: ホストコントローラー (driver.py) 起動
    PVE->>PVE: 事前安全チェック (既存VM保護・LVM確認)
    PVE->>VM: ベースVM(9300)からフルクローン & CD-ROM 2枚接続 & 起動
    VM->>VM: 初回起動：CD-ROMからQGAをオフライン導入 (約25秒)
    VM-->>PVE: serial0 (/dev/ttyS0) 経由で QGA Ready 通知

    PVE->>VM: qm guest exec (QGA) 経由で環境展開 & AIサービス (labexp) 起動
    loop 最大Nターン (Mode A / Mode B)
        VM-->>PVE: QGA経由で Turn要求 (Outbox JSON) 回収
        PVE->>Mac: 推論リクエスト転送 (Tailscale Peer IP限定)
        Mac->>LLM: countTokens (入力上限検査) & generateContent (maxOutputTokens固定)
        LLM-->>Mac: 構造化JSONアクション応答 + usageMetadata
        Mac-->>PVE: 検証済みアクション返却 (コスト・トークン台帳記録)
        PVE->>VM: QGA deliver_and_request (応答配信＋次ターン待機を1往復で実行)
        VM->>VM: 対象ファイル in-place 更新 / ハーネスセンサー実行
    end

    VM-->>PVE: AIプロセス完了 (Submitted)
    PVE->>VM: QGA経由で独立採点サービス (labjudge) 起動
    VM->>VM: 秘密の20テストケース (＋ミューテーション検証) 実行
    VM-->>PVE: QGA経由で 7つの証跡ファイル + SHA256マニフェスト回収
    PVE->>Mac: 7証跡ファイルを転送・ハッシュ照合保存
    Mac-->>PVE: 証跡保存・ハッシュ照合完了レシート

    PVE->>VM: 合格確認後、正常シャットダウン (qm shutdown --forceStop 0)
    PVE-->>Mac: 全工程完了レポート返却
```

### エージェントから触れられない外部リレー台帳（`usage.json`）と予算強制の仕組み
VMの外側（Macのリレーサーバー `serve_once.py`）がすべての推論通信を仲介するため、エージェントプロセス自身がトークン集計ロジックに触れることはできません。リレー側では以下の手順でトークン記録と予算キャップ（例：`350,000 micro-USD` ＝ `\$0.35`）を実施しています。

1. **送信前の入力＋最大出力予約チェック**：`generateContent` を呼ぶ前にまず `countTokens` API を叩き、`累積入力トークン + 今回の入力 <= MAX_INPUT_TOKENS` かつ `累積出力トークン + maxOutputTokens (上限固定) <= MAX_OUTPUT_TOKENS` であることを確認します。
2. **思考トークン（`thoughtsTokenCount`）を含めた課金計上**：応答の `usageMetadata` から `promptTokenCount`（入力）と `candidatesTokenCount`（出力）に加え、推論モデルの **`thoughtsTokenCount`（思考トークン）** も取得し、`billed_out = candidatesTokenCount + thoughtsTokenCount` として **マイクロUSD（`1e-6 USD`）単位** でコストを計算・記録します（実験ではプロンプトキャッシュのブレを排除するため明示的な `cachedContent` は使わず条件を揃えています）。

---

## 5. 現環境の限界と残課題（今後の強化ロードマップ）

本基盤は「構造化JSONアクションを返すAIエージェントのA/Bベンチマーク」としては十分に機能していますが、もし今後 **「悪意あるコードを生成しうる完全自律エージェント（任意のシェル実行が可能）」** を評価対象にする場合、現在の構成にはいくつか重要な **セキュリティ境界上の限界（残存リスク）** があります。これから同様の基盤を構築する方のために、現時点の弱点と対策案を明確に整理しておきます。

### 限界①：【最重要】採点時に「AIが書いたコード」を採点器（`labjudge`）が直接 `exec` / `import` している問題
* **現在の挙動とリスク**：
  エージェント実行中（`labexp`）は `InaccessiblePaths` で採点コードから隔離されています。しかし、エージェント終了後に起動する採点器（`evaluation/judges.py`）は、`labjudge` ユーザーの権限で **AIが提出した `validator.py` 等を同一プロセス内で `compile()` & `exec()` してテストケースを走らせています**。
  つまり、もしAIが提出コード（`validator.py`）のトップレベルや関数内に「実行時に `/opt/.../evaluation/judges.py` を読み取る」「呼び出し元のフレームを辿ってテスト結果を書き換える」「`ReadWritePaths` で許可されている `/var/lib/.../grader-output.json` に直接偽の合格JSONを書き込んで `os._exit(0)` する」といったトロイの木馬コードを仕込んだ場合、**採点フェーズの瞬間に `labjudge` の権限でそれが発動してしまう** という穴があります（今回の41実験ではすべての提出コードが `mode-a-bundle.json` / `mode-b-bundle.json` として保存されており、そのようなコードが含まれていないことを確認していますが、仕組みとしては防げていません）。
* **本来あるべき恒久対策（Runner と Scorer の分離）**：
  1. **テスト対象コードを実行するプロセス（Untrusted Test Runner）** と **合否を判定して `grader-output.json` を書くプロセス（Trusted Grader / `root` または別UID）** を完全に分ける。
  2. Untrusted Test Runner には `grader-output.json` への書き込み権限も `judges.py` のソース閲覧権限も与えず、標準入出力（パイプ）越しにテスト入力ベクトルだけを渡して戻り値（JSON）を受け取り、親プロセス側で期待値と照合してスコアファイルを書く構造にする。

### 限界②：`InaccessiblePaths`（拒否リスト方式）の抜け穴とマウント空間の可視性
* **現在の挙動とリスク**：
  現在の `agent.service` は `InaccessiblePaths` で特定ディレクトリを隠す **拒否リスト（Denylist）方式** です。そのため、例えば「実験開始時にマウントされたままの仮想CD-ROM（`/mnt/...` 等）の上に実験ペイロードのアーカイブが残っていれば、そこから採点コードを読めてしまう」といったマウント経路の見落としリスクがあります。
  また、現在のユニット定義には以下の設定が入っていません：
  * `ProtectProc=invisible` が未設定のため、`/proc` 経由で他ユーザー（`root` が起動した `guest_rpc.py` 等）のプロセスコマンドライン引数が見える余地がある。
  * `PrivateNetwork=yes` は TCP/IP と abstract UNIX ソケットは遮断しますが、ファイルシステム上の UNIX ドメインソケットへの接続を完全に防ぐには `RestrictAddressFamilies=AF_UNIX` 等の制限が必要（また `PrivateNetwork=yes` のユニットで `After=network.target` を書くのは意味がないため不要）。
  * `TasksMax` / `MemoryMax` / `LimitFSIZE` が未設定のため、fork爆弾や `outbox` への巨大ファイル書き込みによるリソース枯渇（DoS）に対する制限が弱い。
* **今後の強化策**：
  `TemporaryFileSystem=/` と `BindReadOnlyPaths=` を組み合わせた **許可リスト（Allowlist / 最小マウント）方式** に移行し、`ProtectProc=invisible`・`RestrictAddressFamilies=none`・リソース上限（`MemoryMax`, `TasksMax`, `LimitFSIZE`）を追加すること（`systemd-analyze security` で露出スコアを定量監査する）が推奨されます。

### 限界③：「改ざん不能（Tamper-proof）」ではなく「改ざん検知可能（Tamper-evident）」である点
* VMから回収される7つの証跡ファイルには SHA-256 マニフェストが付与されますが、これは通信経路や事後のうっかりミスによる不整合を検知する **Tamper-evident（改ざん検知可能）** な仕組みであり、Mac側の管理者自身がファイルとマニフェストの両方のハッシュを再計算して書き換えることまで防ぐ暗号学的署名（HSM署名や外部タイムスタンプ局へのアンカリング）ではありません。

---

## 6. 運用で遭遇した「2つのトラブル事象」と回避策（観察記録）

この基盤で40本以上の実験VMを回す中で実際に遭遇した2つのトラブル事象について、「何が観測され、どう回避したか」を記録しておきます。

### 事象①：`qm guest exec` で非ASCII文字（日本語コメント）を含むスクリプトを渡した際の QGA タイムアウト

#### 観測された現象
Proxmox ホスト（`pve-qemu-server` 環境）から `/usr/sbin/qm guest exec <vmid> -- /usr/bin/python3 -c <スクリプト文字列>` の形式でゲスト内のランチャーを起動した際、渡す Python スクリプトの docstring 内に **日本語（非ASCII の UTF-8 マルチバイト文字）** が含まれているケース（`E21` の初期ビルド）で、`guest-exec` が `got timeout`（終了コード255）となり、直後の `guest-ping` も応答しなくなる事象が再現しました。

#### 原因の考察と堅牢な回避策
当初は「`virtio-serial` チャンク境界でのマルチバイト文字分断と Proxmox 内部モジュール（`QMPClient.pm`）のレスポンス待受処理の相互作用」を疑いましたが、`virtio-serial` 自体はバイトストリームであり、また Proxmox の QGA クライアントは `guest-sync-delimited`（`\xff` デリミタによる再同期）を連結送信する仕組みを持っています。そのため、実際には **Proxmox 標準の `/usr/sbin/qm guest exec` CLI（Proxmox の管理コマンド群は内部が Perl で実装されています）に対して、コマンドライン引数として長大な非ASCII文字列を直接渡した際の JSON エンコード／文字コード処理、またはバッファフラッシュ周りの不整合** が引き金になっていた可能性が高いと考えられます。

* **実施した対策とより堅牢なベストプラクティス**：
  * 私たちの環境では、QGA 経由で直接 `-c` に渡すブートストラップスクリプト（`guest_rpc.py` / `install.py`）を **100% Pure ASCII（全バイト `< 128`）に統一** し、実ペイロードはすべて **Base64 エンコードした JSON（`payload_b64`）として標準入力（stdin）から流し込む** 形にしたところ、以降の40回以上の連続実験でタイムアウトは1度も発生しなくなりました。
  * なお、一般論として `qm guest exec` でスクリプトを渡す際は、`-c` 引数に生スクリプト文字列を埋め込むのではなく、**最初から Base64 文字列だけを `-c "import base64,sys;exec(base64.b64decode('...'))"` で渡すか、QGA のファイル書き込みでスクリプトファイルを配置してから実行する方式** にするのが、文字コード問題を完全に避ける上で最も堅牢です。

---

### 事象②：インフラ管理コードを扱う際の LLM セーフティフィルタ（`PROHIBITED_CONTENT`）の誤検知

#### 観測された現象
実験対象のAIエージェントではなく、**私たちが開発補助・デバッグ用に使っていたコーディングエージェント** で Proxmox ホストのソケット確認やサンドボックス検証用のワンライナーを生成させていた際、Gemini API から以下のブロックメッセージが返って応答が止まる事象が数回発生しました。
> `This request was blocked by Gemini's filters. They can occasionally trigger by mistake on safe coding, security, or biology-related queries.`

これは Google AI Developers Forum 等でも報告されている既知の誤検知（False Positive、`promptFeedback.blockReason: "PROHIBITED_CONTENT"`）で、APIの安全設定（Safety Settings）の閾値変更ではバイパスできない種類のフィルタです。

#### 推測されるトリガーと運用上の回避策
API側から詳細な判定理由は返りませんが、発生直前のコンテキストを確認すると、UNIXドメインソケット（`*.qmp`, `*.qga`）への直接バイト列送信スクリプトや、`runuser` / `InaccessiblePaths` の境界確認コマンドなど、**「ハイパーバイザやサンドボックスの境界をテストするコード片」が会話履歴に複数積み上がったタイミング** で発動していました（おそらく会話履歴全体が評価され、エクスプロイト開発やVM脱出の試行と類似判定されたものと推測されます）。

* **回避策**：デバッグ時にインラインでソケット通信や権限境界を突くワンライナーを生成させるのをやめ、定型の `/usr/sbin/qm guest exec` CLI ラッパーと事前配置スクリプトのみを使う運用に切り替えて以降、このブロックは観測されていません（なお、ベンチマーク対象の実験VM内の推論ではこのフィルタ発動は1件も起きていません）。

---

## 7. すべての実験で回収される「7つの証跡ファイル（Evidence Bundle）」

AI Labo の各実験記事（`E04`〜`E44`）に掲載している数値は、実験終了時にVMから回収され、SHA-256 マニフェスト（`manifest.json`）でハッシュ照合された以下の **7つの証跡JSONファイル** から抽出されています。

1. **`run-summary.json`**：Mode A と Mode B の合格テスト数、ターン数、実行時間、ツール出力文字数の全体比較サマリー
2. **`usage.json`**：Mac側リレーが記録した全LLM呼び出しの入出力・思考トークン数（`promptTokenCount` / `candidatesTokenCount` / `thoughtsTokenCount`）とマイクロUSD（`1e-6 USD`）単位のコスト台帳
3. **`execution-traces.json`**：各ターンでエージェントがどのアクションを選び、何文字の出力を受け取り、どのセンサーに引っかかったかの時系列トレース
4. **`independent-tests.json`**：独立採点器（`labjudge`）が実行した非公開20テストケース（および該当実験でのミューテーションテスト）の個別合否結果
5. **`mode-a-bundle.json`**（実験により `cold-start-bundle.json` 等の固有名称）：従来手法（Mode A）が提出した全ソースコードのスナップショット
6. **`mode-b-bundle.json`**（実験により `episodic-memory-bundle.json` 等の固有名称）：提案ハーネス（Mode B）が提出した全ソースコードのスナップショット
7. **`actions.json`**：全ターンでLLMが返した構造化アクション応答の正規化ログ

---

## 8. まとめ：検証環境（Eval Infra）の進化がハーネス設計の解像度を上げる

AIエージェントの設計パターンを議論する際、測定環境が曖昧だと「本当にそのハーネスが効いたのか、それとも環境ノイズやテストの甘さなのか」が分からなくなってしまいます。
今回紹介した Proxmox ＋ `systemd` による隔離ベンチマーク基盤（および第5章で挙げた「採点時の別プロセス分離」や「Allowlist型マウント」へのさらなる改善）が、これから独自のAIエージェント評価基盤を構築されるエンジニアの方の参考になれば幸いです。

なお、各個別実験（`E04`〜`E44`）は **「各パターンにつき代表課題1種・同一モデル設定での A/B 1対1比較（各モード $n=1$ のケーススタディ）」** として計測・公開しています。全41パターンの測定結果一覧と考察は、以下のマスター記事で随時アップデートしています！

---
