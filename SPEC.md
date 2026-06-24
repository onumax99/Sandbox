# （仮称: codeloop）仕様書 — DeepSeek / GLM / Kimi 対応 CLI コーディングエージェント

> Claude Code 相当のターミナル型エージェントを、DeepSeek / GLM / Kimi（随時追加）で動かす。自前GPUでのセルフホストにも対応。
> 本書は **v1（フル機能）の最終ターゲット仕様** と、**段階的なビルド順** を定義する。

---

## 0. 確定した方針（このセッションで決定）

| 項目 | 決定 |
|------|------|
| 形態 | **CLI / TUI**（ターミナル対話型） |
| 言語・スタック | **TypeScript / Node.js** |
| v1 スコープ | **フル機能**（MCP・サブエージェント・メモリ・長期コンテキストまで） |
| 対応モデル | **DeepSeek / GLM / Kimi 対応＋随時追加**（全て OpenAI 互換、DeepSeek 先行。モデルレジストリで拡張） |
| 推論バックエンド | **ホストAPI 既定 ＋ 自前GPU セルフホスト対応**（vLLM/SGLang を OpenAI 互換で、ルーター経由で混在） |
| 実行環境 | **Windows 11** を第一ターゲット（クロスプラットフォーム配慮） |

---

## 1. 目的・コンセプト

- ターミナルで動く対話型のコーディングエージェント。
- 自然言語の指示を受け、**ファイル読み書き・コマンド実行・検索** を自律的に行い、タスクを完了させる。
- 中身は **「LLM + function calling のエージェントループ」**。エディタ機能そのものより、このループとツール群、安全機構が本体。
- モデルはプロバイダ抽象層で差し替え可能（DeepSeek / GLM、将来は他も）。

### 非目標（v1 では作らない）
- GUI / エディタ統合（VS Code 拡張、Electron）。
- **モデルの学習・ファインチューニング**（既存オープンウェイトのセルフホスト配信は対象、§6.4）。
- **大規模マルチテナント運用**（個人〜小規模が対象。多人数共有は §6.5 の任意キューで将来対応）。

---

## 2. 全体アーキテクチャ

```
┌──────────────────────────────────────────────────────┐
│                       TUI (Ink)                        │
│   入力欄 / メッセージ表示 / 権限ダイアログ / 状態行     │
└───────────────────────────┬────────────────────────────┘
                            │ コマンド・イベント
┌───────────────────────────▼────────────────────────────┐
│                 Agent Loop (Orchestrator)               │
│   会話履歴 / tool_call 実行制御 / 中断・再試行・並列     │
└──┬──────────┬───────────┬───────────┬──────────┬────────┘
   │          │           │           │          │
   ▼          ▼           ▼           ▼          ▼
Provider    Tool       Permission   Context    Session
抽象層      Registry     Engine      Manager    Store
(DeepSeek  ┌──┴───┐   (read/edit/  (要約・     (履歴
 /GLM)     │      │    bash/net 分類 圧縮・    永続化・
           ▼      ▼    → 承認/拒否)  トークン   resume)
          MCP    Sub-               予算)
         Client  agents
```

- **TUI**: 入出力。表示と入力に専念し、ロジックは持たない。
- **Agent Loop**: 中核。履歴管理と tool_call の実行制御。
- **Provider 抽象層**: LLM 呼び出しを正規化（DeepSeek / GLM の差異を吸収）。
- **Tool Registry**: ツール定義（JSON schema）＋実行体を登録・解決。
- **Permission Engine**: ツール実行前の安全判定（自動許可 / 確認 / 拒否）。
- **Context Manager**: トークン予算管理と自動圧縮（要約）。
- **Session Store**: 会話・状態の永続化と resume。
- **MCP Client / Sub-agents**: 拡張ツール源とサブタスク委譲。

---

## 3. モジュール構成（責務分割）

| モジュール | 責務 |
|-----------|------|
| `core/agent` | エージェントループ、ターン管理、tool_call ディスパッチ |
| `core/provider` | LLM プロバイダ抽象（chat/stream/usage）、DeepSeek・GLM 実装 |
| `core/tools` | 各ツールの schema・実行体・権限分類 |
| `core/permission` | 権限モードとルール評価、承認フロー |
| `core/context` | トークン計上、圧縮（要約）、ファイルキャッシュ |
| `core/session` | 履歴の保存・読込、resume |
| `core/mcp` | MCP サーバ接続、ツール取り込み |
| `core/subagent` | サブエージェント生成・実行 |
| `core/memory` | プロジェクト/ユーザーメモリの読込・反映 |
| `core/config` | 設定の階層的読込（global / project / env） |
| `ui/tui` | Ink コンポーネント群、入力、レンダリング |
| `commands/slash` | スラッシュコマンド定義と実行 |
| `hooks` | イベントフック（pre/post tool 等）の実行 |
| `cli` | エントリポイント、引数解析、起動 |

---

## 4. エージェントループ仕様

```
1. ユーザー入力を messages に追加
2. context.fitToBudget(messages)   # 予算超過なら圧縮
3. provider.chat({ messages, tools, stream:true }) を呼ぶ
4. ストリームを受信しながら TUI に表示
5. 応答に tool_calls がある場合:
     for each tool_call:
        a. permission.evaluate(tool, args)  → allow / ask / deny
        b. ask の場合は TUI で承認を求める
        c. allow なら tool.execute(args) を実行（read系は並列可）
        d. 結果を role:"tool" メッセージとして messages に追加
     → 2 に戻る（ループ継続）
6. tool_calls が無い（最終応答）→ 表示してユーザー入力待ちへ
```

### 制御要件
- **最大反復回数**（暴走防止、デフォルト例: 50）。超過で停止し要約提示。
- **中断**: Esc / Ctrl+C で進行中のターンを安全に停止（実行中ツールは可能なら kill）。
- **再試行**: API エラー（429/5xx）は指数バックオフでリトライ。
- **並列実行**: read 系ツール（read/grep/glob/ls）は並列、mutating/exec は直列。
- **ストリーミング tool_calls**: delta の断片を tool_call 単位に組み立てる（プロバイダ差異に注意、§6）。

---

## 5. ツール仕様

各ツールは **(1) JSON schema（function calling 用）/ (2) 実行体 / (3) 権限分類** を持つ。

| ツール | 主な引数 | 権限分類 | 説明 |
|--------|---------|---------|------|
| `read_file` | `path, offset?, limit?` | read | ファイル読込（行番号付き） |
| `write_file` | `path, content` | **mutate** | 新規作成 / 全置換 |
| `edit_file` | `path, old_string, new_string, replace_all?` | **mutate** | 厳密一致での差分編集 |
| `shell` | `command, timeout?, background?` | **exec** | OS デフォルトシェルで実行（§18 Windows 注意） |
| `grep` | `pattern, path?, glob?, mode?` | read | ripgrep ベースの内容検索 |
| `glob` | `pattern, path?` | read | ファイル名パターン検索 |
| `ls` | `path` | read | ディレクトリ一覧 |
| `todo_write` | `todos[]` | read | タスク進捗の記録・表示 |
| `web_fetch` | `url` | net | URL 取得（任意・既定オフ可） |
| `web_search` | `query` | net | Web 検索（任意） |
| `dispatch_agent` | `agent, prompt` | meta | サブエージェント起動（§10） |
| （動的） | — | 可変 | MCP サーバ由来ツール（§9） |

### schema 例（`edit_file`）
```jsonc
{
  "name": "edit_file",
  "description": "ファイル内の old_string を new_string に置換する。old_string は一意に一致する必要がある。",
  "parameters": {
    "type": "object",
    "properties": {
      "path":        { "type": "string" },
      "old_string":  { "type": "string" },
      "new_string":  { "type": "string" },
      "replace_all": { "type": "boolean", "default": false }
    },
    "required": ["path", "old_string", "new_string"]
  }
}
```

### 設計方針
- schema は **zod で定義 → `zod-to-json-schema` で生成**（型と検証とドキュメントを一元化）。
- 実行結果は LLM 向けに整形（長すぎる出力は切り詰め＋「truncated」明示）。
- `edit_file` は一致が無い / 複数一致（replace_all=false）で **明確なエラー** を返し、モデルに再試行させる。

---

## 6. プロバイダ抽象層・モデル・推論バックエンド

> モデル情報は **2026-06-24 に一次ソースで確認**した値。各社の更新が速いので実装時に再確認すること。

### 6.1 共通インターフェース
すべてのプロバイダは **OpenAI 互換 Chat Completions** を最低基準とする。`openai` SDK の `baseURL` 差し替えで実装。
```ts
interface Provider {
  chat(req: ChatRequest): AsyncIterable<ChatChunk>;  // ストリーミング
  countTokens(messages): number;   // 近似でよい
  readonly contextWindow: number;  // モデル別の上限
  readonly supportsTools: boolean;
  readonly supportsThinking: boolean;
}
```

### 6.2 対応モデル（2026-06 時点の最新）

| プロバイダ | モデルID（例） | コンテキスト | tool | thinking | 互換形式 / baseURL |
|-----------|---------------|------------|------|----------|-------------------|
| DeepSeek | `deepseek-v4-flash` | 1M（出力384K） | ✓ | 切替✓ | OpenAI `https://api.deepseek.com` / Anthropic `.../anthropic` |
| DeepSeek | `deepseek-v4-pro` | 1M（出力384K） | ✓ | 切替✓ | 同上。高難度の推論/コーディング/エージェント向け |
| GLM (Z.ai) | `glm-5` | 大 | ✓ | ✓ | OpenAI `https://api.z.ai/api/paas/v4/`（国内 `open.bigmodel.cn`） |
| GLM (Z.ai) | `glm-4.6` | 200K | ✓ | — | 同上。Claude Code/Cline 実績、コーディング良好 |
| Kimi (Moonshot) | `kimi-k2.7`(Code) | 256K | ✓ | 強制✓ | OpenAI `https://api.moonshot.ai/v1`（国内 `.cn`）/ Anthropic 互換あり |
| Kimi (Moonshot) | `kimi-k2.6` | 256K | ✓（〜300step） | ✓ | 同上。1T MoE/32Bアクティブ、自律エージェントに強い |

> ⚠️ **DeepSeek `deepseek-chat` / `deepseek-reasoner` は 2026/07/24 15:59 UTC に廃止予定**（= `deepseek-v4-flash` の非思考/思考モードへ統合）。**新規実装では使わず、最初から `deepseek-v4-*` を使う。**

#### この調査でわかった設計上の重要変更
- **「reasoner は tool 不可だから計画専用」は撤回**。現行世代（V4 / GLM-5 / K2.7）は**単一モデルで thinking と tool calling を両立**。→ 計画役と実行役をモデルで分けず、**thinking のオン/オフで制御**する設計に統一。
- コンテキストが軒並み巨大（DeepSeek 1M / Kimi・GLM 200–256K）。圧縮の緊急度は下がるが、**コストはトークン量に比例**するため §8 の予算管理・圧縮は引き続き必要。
- DeepSeek・Kimi は **Anthropic 互換エンドポイント**も提供。OpenAI 形式を基準にしつつ将来差し込み可能。

### 6.3 モデルレジストリ（②「モデルを随時追加したい」への回答）
全て OpenAI 互換なので、**モデル追加＝設定エントリ追加**（コード変更ゼロを目標）。
```jsonc
{
  "providers": {
    "deepseek": { "baseURL": "https://api.deepseek.com",     "apiKeyEnv": "DEEPSEEK_API_KEY", "wire": "openai" },
    "glm":      { "baseURL": "https://api.z.ai/api/paas/v4",  "apiKeyEnv": "ZAI_API_KEY",      "wire": "openai" },
    "kimi":     { "baseURL": "https://api.moonshot.ai/v1",    "apiKeyEnv": "MOONSHOT_API_KEY", "wire": "openai" },
    "local":    { "baseURL": "http://gpu-pc.lan:8000/v1",     "apiKeyEnv": "LOCAL_API_KEY",    "wire": "openai" }
  },
  "models": {
    "deepseek-v4-pro":   { "provider": "deepseek", "contextWindow": 1000000, "tools": true, "thinking": true },
    "deepseek-v4-flash": { "provider": "deepseek", "contextWindow": 1000000, "tools": true, "thinking": true },
    "glm-4.6":           { "provider": "glm",      "contextWindow": 200000,  "tools": true },
    "kimi-k2.7":         { "provider": "kimi",     "contextWindow": 256000,  "tools": true, "thinking": true },
    "qwen-local":        { "provider": "local",    "contextWindow": 128000,  "tools": true }
  },
  "model": { "main": "deepseek-v4-pro", "fast": "deepseek-v4-flash" }
}
```
新モデル（Kimi 新版・他社・自前ノード）追加は **providers/models に1行**。これが拡張の基本動線。

### 吸収すべきプロバイダ差異
- **ストリーミング tool_calls の delta 形式**（index/id の付き方）。
- **thinking 出力**（`reasoning_content` 等）の有無・形式。
- **context window**（モデル別に registry で保持）。
- **usage（トークン/コスト）** の形式 → コスト表示に使用。
- トークナイザ差のため **近似カウント**（`js-tiktoken` 等）＋ API の `usage` を真値に併用。

### 6.4 推論バックエンド構成（①「別PCのGPUで推論」への回答）
2ケースに分ける。

- **A. ホスト型API（既定）**: DeepSeek/GLM/Kimi のクラウドを叩く。GPU・別PC不要、即ストリーミング。まずはこれ。
- **B. 自前GPUでセルフホスト**: 3社とも**オープンウェイト公開**。GPU PC で **vLLM** または **SGLang** を起動すると **OpenAI互換のストリーミング endpoint**（例 `:8000/v1`）が立つ。CLI は §6.3 の `local` プロバイダで `http://gpu-pc:8000/v1` を指すだけ。**専用コード不要**。

→ **「別PCのGPUで推論」は、OpenAI互換サーバを立てて baseURL を向けるだけで達成**。これが最小構成。

### 6.5 キュー / パイプライン（「Claude 的パイプラインに近づけたい」への回答）
混同しやすい点を整理:

- 本番LLMサービスの“束ね”は**ジョブキューではなく推論エンジン内部の継続的バッチング（continuous / in-flight batching）**。vLLM・SGLang・TensorRT-LLM が複数リクエストのトークンを毎フォワードで束ねつつ、各クライアントへ SSE でストリーミング返却する。**自作不要、vLLM/SGLang を使えば自動で得られる**。
- **アプリ層のジョブキュー（Redis/RabbitMQ 等）**が活きるのは、(a) GPU を多人数で共有する公平制御/バックプレッシャ、(b) 長時間・非同期・バッチ（夜間のサブエージェント大量実行等）、(c) 再試行・永続性。ただし**対話用途では submit→poll のレイテンシ増とストリーミング喪失**がデメリット。
- **結論**:
  - 対話パス（既定）= **CLI → ゲートウェイ → vLLM/SGLang に直接ストリーミング**。キューは挟まない。
  - 非同期パス（任意・後段）= **CLI → ジョブキュー → ワーカ → ノード**。バッチ/多人数用に追加。

#### ゲートウェイ / ルーター（①と②の合流点）
CLI と各バックエンドの間に薄い**ルーター**を置くと両要件を同時に満たせる:
- **モデルレジストリの一元管理**（モデル名 → 行き先: ホストAPI or GPUノード）
- 認証・レート制限・**フェイルオーバ/スピルオーバ**（GPU満杯ならホストAPIへ退避）
- 観測・コスト集計
- 既製の **LiteLLM Proxy** 等が OpenAI互換ルーターとして使える（自作も可）。

```
CLIクライアント ──OpenAI互換(SSEストリーム)──► ゲートウェイ/ルーター
                                                 │ (レジストリ/認証/ルーティング/フェイルオーバ)
                                                 ├─► GPUノードA: vLLM  = DeepSeek-V4 (継続的バッチング)
                                                 ├─► GPUノードB: SGLang = GLM / Kimi
                                                 └─► ホストAPI (DeepSeek/GLM/Kimi) … 退避/不足分
   (任意・非同期) CLI ──► ジョブキュー(Redis) ──► ワーカ群 ──► 各ノード   ※バッチ/多人数用
```

#### 現実的な注意（ハードウェア）
- フラッグシップは巨大: DeepSeek-V4 / Kimi K2(1T) / GLM-5(744B) は**フル重みで多GPU（例 8×H100/H200 級）必須**。一般的な1枚では動かない。
- **現実解**: 自前GPUは「中小モデル or INT4 等の量子化版」（例 GLM-4.6、各種 distill、量子化 K2）を vLLM/SGLang/Ollama で。**1T級フラッグシップはホストAPI**。ルーターで**両者を混在**が最もコスパ良。
- 少GPU・軽量なら **Ollama / llama.cpp**（OpenAI互換）でも可。性能重視は vLLM/SGLang。

---

## 7. 権限・安全機構

### 権限モード
| モード | 挙動 |
|--------|------|
| `default` | mutate/exec/net は **都度確認** |
| `acceptEdits` | ファイル編集は自動許可、exec/net は確認 |
| `plan` | **読み取り専用**（mutate/exec を拒否、計画のみ） |
| `bypass` | 全自動（**危険**・明示同意時のみ） |

### ルール評価
- ツールを `read / mutate / exec / net / meta` に分類。
- **allowlist / denylist**: 例 `allow: ["shell(npm run test:*)", "read_file(*)"]`、`deny: ["shell(rm -rf *)"]`。
- 評価順: deny → allow → モード既定。
- 承認 UI: 対象・引数（編集は **diff プレビュー**）を表示し、「許可 / 今回だけ / 拒否 / 常に許可」を選択。

### その他
- 危険コマンドの簡易検出（`rm -rf`、`format`、`:(){ :|:& };:` 等）で追加警告。
- 作業ディレクトリ外への書き込みは既定で警告。
- （任意・上級）サンドボックス実行。

---

## 8. コンテキスト管理

- **トークン予算**: モデルの contextWindow に対し、応答用バッファを引いた閾値で管理。
- **自動圧縮（compaction）**: 閾値超過で古いメッセージを LLM 要約に置換（直近 N ターンとシステム/メモリは保持）。
- **ファイル読み込みの最適化**: 同一ファイルの重複読込を抑制、巨大ファイルは範囲指定読み。
- **手動 `/compact`**: ユーザー任意で圧縮実行。

---

## 9. MCP 対応

- `@modelcontextprotocol/sdk` で **MCP クライアント** を実装。
- stdio（子プロセス起動）/ SSE・HTTP（接続）に対応。
- 接続後に `tools/list` を取得し、**動的ツール** として Tool Registry に登録 → 通常ツールと同様にモデルへ提示。
- 設定:
```jsonc
{
  "mcpServers": {
    "filesystem": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "."] }
  }
}
```
- MCP ツールにも §7 の権限分類を適用（既定は確認）。

---

## 10. サブエージェント

- `dispatch_agent(agent, prompt)` ツールで **独立コンテキストのサブエージェント** を起動。
- サブエージェントは「専用システムプロンプト / 使用可能ツールの部分集合 / モデル」を持ち、完了まで自走して **最終メッセージのみ** を親へ返す。
- 用途: 大規模検索、定型調査、並列タスク。
- 定義（ファイル/設定）:
```jsonc
{ "name": "explorer", "description": "コード探索専用", "tools": ["read_file","grep","glob","ls"], "model": "deepseek:deepseek-chat" }
```

---

## 11. メモリ / プロジェクトコンテキスト

- **プロジェクトメモリ**: ルートの `AGENTS.md`（または `CODELOOP.md`）を起動時にシステムプロンプトへ取り込む（規約・構成・コマンド等）。
- **ユーザーメモリ**: `~/.codeloop/memory/` にユーザー横断の事実を保存。
- **階層**: ユーザー → プロジェクト の順で読み込み、プロジェクトを優先。
- 実行中に学んだ事実を memory に追記する操作（任意ツール化）。

---

## 12. スラッシュコマンド / フック

### スラッシュコマンド
- `~/.codeloop/commands/*.md` および `.codeloop/commands/*.md` を読み込み、`/name` で起動。
- 本文はプロンプトのテンプレート（引数埋め込み可）。
- 組み込み: `/help` `/model` `/clear` `/compact` `/cost` `/init` `/resume` `/permissions` 等。

### フック
- イベント: `preToolUse` / `postToolUse` / `userPromptSubmit` / `stop` 等。
- 設定したシェルコマンドを発火（例: 編集後に `prettier` を自動実行、コミット前にテスト）。
- フック出力はフィードバックとしてループに反映可能。

---

## 13. TUI 設計

- **Ink（React for CLI）** で構築。
- コンポーネント:
  - メッセージリスト（ストリーミング表示、Markdown レンダリング）
  - 入力欄（複数行、履歴、`/` 補完）
  - 状態行（モデル / トークン使用 / 権限モード / cwd）
  - ツール呼び出し表示（コマンド・**diff** ・結果折りたたみ）
  - 権限ダイアログ（選択式）
  - スピナー / 進捗
- キーバインド: Enter 送信、Shift+Enter 改行、Esc 中断、Ctrl+C 終了、↑↓ 履歴。
- Markdown: `marked` + `marked-terminal`、コードは `cli-highlight`。差分は `diff` + 色付け。

---

## 14. 設定・永続化

### 設定の階層（後勝ち）
1. 組み込み既定
2. グローバル `~/.codeloop/config.json`
3. プロジェクト `.codeloop/config.json`
4. 環境変数（APIキー等）／ CLI フラグ

### 永続化
- **セッション**: `~/.codeloop/sessions/<id>.json` に履歴・状態を保存、`/resume` または `--continue` で再開。
- **APIキー**: 環境変数で受ける（ファイルに平文保存しない方針）。
- **ログ**: デバッグ用に任意で記録。

---

## 15. 技術選定（ライブラリ案）

| 用途 | 候補 |
|------|------|
| 言語/実行 | TypeScript, Node.js 20+（必要なら Bun も検討） |
| LLM SDK | `openai`（baseURL 差し替えで DeepSeek/GLM 両対応） |
| TUI | `ink` + `react`, `ink-text-input` |
| スキーマ/検証 | `zod` + `zod-to-json-schema` |
| 検索 | システム `ripgrep` or `@vscode/ripgrep` |
| プロセス実行 | `execa` |
| MCP | `@modelcontextprotocol/sdk` |
| Markdown 表示 | `marked` + `marked-terminal`, `cli-highlight` |
| 差分 | `diff` |
| トークン近似 | `js-tiktoken` / `gpt-tokenizer`（あくまで近似） |
| CLI 引数 | `commander` or `yargs` |
| ビルド | `tsup`（esbuild） |
| テスト | `vitest` |
| 色 | `chalk` |

---

## 16. ディレクトリ構成（案）

```
codeloop/
├─ src/
│  ├─ cli/            # エントリ・引数解析
│  ├─ core/
│  │  ├─ agent/       # ループ
│  │  ├─ provider/    # deepseek.ts / glm.ts / index.ts
│  │  ├─ tools/       # read.ts / edit.ts / shell.ts ...
│  │  ├─ permission/
│  │  ├─ context/
│  │  ├─ session/
│  │  ├─ mcp/
│  │  ├─ subagent/
│  │  ├─ memory/
│  │  └─ config/
│  ├─ commands/       # slash commands
│  ├─ hooks/
│  └─ ui/tui/         # Ink コンポーネント
├─ tests/
├─ package.json       # bin: { "codeloop": "dist/cli.js" }
├─ tsup.config.ts
└─ SPEC.md
```

---

## 17. 段階的マイルストーン（ビルド順）

> フル機能が最終形。下から順に積み上げる。各段階で「動く」状態を維持する。

| 段階 | 内容 | 完了条件 |
|------|------|---------|
| **M0 基盤** | scaffolding、config 読込、Provider 抽象（DeepSeek）、最小 REPL | DeepSeek に 1 往復できる |
| **M1 ループ+基本ツール** | エージェントループ、`read/write/edit/shell/grep/glob/ls` | 「ファイルを直して」が通る |
| **M2 安全+TUI** | 権限エンジン、Ink TUI、diff プレビュー、中断 | 編集前に承認・diff が出る |
| **M3 コンテキスト+永続化** | トークン予算、自動圧縮、セッション保存/resume | 長い会話が破綻しない |
| **M4 マルチプロバイダ** | モデルレジストリ、GLM/Kimi 追加、`/model` 切替 | DeepSeek/GLM/Kimi を設定で切替 |
| **M5 MCP** | MCP クライアント、動的ツール取り込み | 外部 MCP ツールが使える |
| **M6 サブエージェント** | `dispatch_agent`、エージェント定義 | 探索をサブに委譲できる |
| **M7 メモリ/コマンド/フック** | プロジェクト・ユーザーメモリ、slash、hooks | 規約自動読込・自動整形が動く |
| **M8 セルフホスト/ルーター** | vLLM・SGLang を `local` プロバイダ接続、ゲートウェイ(LiteLLM等)でフェイルオーバ | 別PCのGPUで推論でき、満杯時ホストAPIへ退避 |
| **M9 非同期キュー（任意）** | ジョブキュー＋ワーカでバッチ/多人数 | 非対話の大量実行をキュー投入できる |

---

## 18. リスク・注意点

- **Windows のシェル**: `shell` ツールは OS デフォルト（PowerShell/cmd、git-bash 任意）を使う。**システムプロンプトに OS とシェルを明示**し、モデルに正しい構文を使わせる。`rm` 等の UNIX 前提コマンドに注意。
- **reasoner 系の tool 制限**: `deepseek-reasoner` は function calling が弱い。tool 駆動の主役にしない（計画役に限定）。
- **ストリーミング tool_calls の差異**: DeepSeek/GLM で delta 形式が違う可能性。組み立て処理を抽象層で吸収＋テスト。
- **トークンカウント不正確**: 非 OpenAI トークナイザのため近似。圧縮閾値は安全側に。API の `usage` を真値として併用。
- **コスト/レート制限**: 反復回数上限・バックオフ・コスト表示で暴走を防ぐ。
- **安全性**: bypass モードの誤用、作業ディレクトリ外書き込み、危険コマンドに多層の歯止め。
- **モデルの世代交代が速い**: 例として DeepSeek 旧名 `deepseek-chat`/`deepseek-reasoner` は **2026/07/24 廃止**。モデルIDをコードに直書きせず **レジストリ(設定)で管理**し、定期的に各社docを確認。
- **セルフホストのハードウェア要件**: 1T級フラッグシップはフル重みで多GPU必須。自前GPUは量子化/中小モデルに割り切り、フラッグシップはホストAPI＋ルーター混在が現実的（§6.5）。

---

## 19. 未決事項（次に決める）

1. **プロジェクト名**（仮称 codeloop）。bin 名・設定ディレクトリ名に直結。
2. **メイン/計画モデルの既定**（例: main=`deepseek-chat`, plan=`deepseek-reasoner` の二段構成にするか）。
3. **`web_fetch` / `web_search` を v1 に含めるか**（含めると検索プロバイダ選定が必要）。
4. **メモリ形式**（単一 `AGENTS.md` か、構造化メモリディレクトリか）。
5. **サンドボックス実行**の要否（Windows でどこまでやるか）。
6. **配布形態**（npm パッケージ / 単一実行ファイル / npx）。
7. **推論バックエンドの優先度**: 当面ホストAPIのみで進めるか、早期に自前GPU(セルフホスト)も並行するか。
8. **ルーターを自作するか LiteLLM 等の既製を使うか**（②のモデル追加運用に直結）。
9. **非同期ジョブキューを v1 スコープに入れるか**（多人数/バッチ予定の有無で決まる）。
```