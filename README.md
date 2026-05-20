# 🤖 Hermes Agent 無料 AI プロバイダー比較ガイド

Hermes Agentで無料で利用できるAIプロバイダーを徹底比較。各プロバイダーの無料利用制限、利用可能なモデル、推奨ユースケースを詳細に調査・まとめました。

> **最終更新**: 2026-05-21 | **調査日**: 2026年5月時点の情報に基づく

---

## 📊 一覧比較表

| # | プロバイダー | 無料枠 | 上限 | 必要カード | 主要モデル | ベストユースケース |
|---|-------------|--------|------|-----------|-----------|-------------------|
| 1 | **Cerebras** | 1Mトークン/日 | 30 RPM, 60K TPM/分 | ❌ なし | Llama 4 Scout, Qwen3 32B, DeepSeek R1 Distill | 長時間コンテキスト、バッチ処理、大量テキスト |
| 2 | **Groq** | 制限内無制限 | 30 RPM, 6K TPM, 1K req/日 | ❌ なし | Llama 4 Scout/Maverick, Mixtral, Gemma 2 | 超低遅延用途、音声、ストリーミング |
| 3 | **Google Gemini** | 1,500 req/日 | 15-30 RPM, 1M TPM | ❌ なし | Gemini 2.5 Flash/Pro, Gemma 3 | 汎用チャット、マルチモーダル、長時間コンテキスト |
| 4 | **OpenRouter** | 29モデル無償化 | 20 RPM, 200 req/日 | ❌ なし | Owl Alpha, Nemotron 3, GLM 5.1, DeepSeek V4 Flash | モデル比較、ツール使用、開発・学習 |
| 5 | **DeepSeek** | 月500万トークン | 動態制限 | ❌ なし（新規登録時500万トークン付与） | V4 Flash, R1（推論） | コーディング、長期推論 |
| 6 | **NVIDIA NIM** | 1,000 credits | 40 RPM | ❌ なし（アカウントだけ） | 80+ モデル（Llama, Mistral, Gemma等） | 新アーキテクチャのテスト |
| 7 | **Ollama** | ローカル実行無制限 | ハードウェア依存 | なし | 50+ モデル（Llama, Mistral, Qwen, Gemma等） | プライバシー優先、オフライン利用 |
| 8 | **Hugging Face** | 試聴版トークン | 300 req/時 | ❌ なし | 1000+ open weights | オープンモデル推論テスト |
| 9 | **Cohere** | Trial API（制限付き） | Trialキーで制限 | ❌ なし | Command R/R+, Embed v4.0, Rerank v4.0 | RAG検索、エンベディング |

---

## 各プロバイダー詳細

---

### 1. 🚀 Cerebras — 最も generous な無料枠

**無料枠の詳細:**
- **日次制限:** **1,000,000 トークン/日**（全プロバイダー中最慷慨）
- **レート制限:** 30 RPM（リクエスト/分）, 60K-100K TPM（トークン/分）
- **必要なもの:** アカウントのみ。クレカ不要
- **コンテキスト:** 制限内は長文コンテキスト可能（制限は動的）

**利用可能なモデル:**
- Llama 4 Scout (Meta)
- Qwen3 32B
- DeepSeek R1 Distill
- その他 Llama/Mixtral シリーズ

**制限事項:**
- 無料枠のコンテキストキャップ（8,192トークン程度に制限される場合あり）
- 429 エラーでレート制限超過通知
- 毎日自動リセット
- プロダクション利用には推奨されていない（利用条件による）

**Hermes Agent での設定:**
```yaml
model:
  provider: cerebras
  api_key: ${CEREBRAS_API_KEY}  # CEREBRAS_API_KEY を .env に設定
```

**ベストユースケース:** ドキュメント解析、バッチ処理、大量テキストの生成

---

### 2. ⚡ Groq — 最速の推論速度

**無料枠の詳細:**
- **日次制限:** 1,000 req/日
- **レート制限:** 30 RPM, 6,000 TPM（トークン/分）
- **必要なもの:** アカウントのみ。クレカ不要
- **モデルアクセス:** **全モデル**にアクセス可能（制限内）

**利用可能なモデル:**
- **Llama 4 Scout** (最高性能)
- **Llama 4 Maverick**
- **Llama 3.1 8B / 70B**
- **Mixtral 8x7B**
- **Gemma 2 27B**
- **Whisper**（音声認識）

**推論速度:**
- Llama 3.1 8B: **840 tok/s**（業界最速クラス）
- Qwen3 32B: **662 tok/s**
- Llama 4 Scout: **594 tok/s**
- TTFT: **~50ms**（超低遅延！）

**制限事項:**
- 5.5K TPM（= 毎分5,500トークン）の制限が実質ボトルネック
- 推論速度は早いが、1リクエストあたりのトークン数が多いと制限に抵触
- 拡張時は Developer Tier（10倍レート制限、25%割引）へアップグレード可能

**Hermes Agent での設定:**
```yaml
model:
  provider: groq
  api_key: ${GROQ_API_KEY}  # GROQ_API_KEY を .env に設定
  base_url: https://api.groq.com/openai/v1
```

**ベストユースケース:** 超低遅延が求められる用途、ストリーミング、リアルタイム対話

---

### 3. 🧠 Google Gemini — 最もアクセシブルな無料枠

**無料枠の詳細:**
- **日次制限:** **1,500 req/日**（モデルごと）
- **レート制限:** 15 RPM (Flash) / 30 RPM (Flash-Lite) / 5 RPM (Pro)
- **TPM:** 1,000,000（100万トークン/分）
- **必要なもの:** アカウントのみ。**クレカ不要**
- **有効期限:** **永久無料**（期限なし）

**利用可能なモデル:**
- **Gemini 2.5 Flash**（メイン推奨）: 1Mコンテキスト, 1,500 req/日, 15 RPM
- **Gemini 2.5 Flash-Lite**: 1Mコンテキスト, 1,500 req/日, 30 RPM（最速）
- **Gemini 2.5 Pro**: 1Mコンテキスト, **50 req/日**（制限厳しい）、5 RPM
- **Gemini 2.0 Flash**: 汎用モデル
- **Gemma 3**: 32Kコンテキスト, 30 RPM
- **Imagen 3**: 画像生成（500 req/日）
- **Embeddings**: text-embedding-004

**マルチモーダル機能（無料枠含む）:**
- ✅ テキスト生成
- ✅ 画像認識・分析
- ✅ 音声認識
- ✅ 動画理解
- ✅ PDF処理
- ✅ JSON フォーマット出力
- ✅ Function/Tool Calling
- ✅ Google Search グルーディング

**制限事項:**
- ⚠️ **無料枠のデータはGoogleのモデル改善に利用される**（重要！）
- Sensitive/Proprietary データには無料枠を使わない
- SLA なし（稼働率保証なし）
- ピーク時にデプロライズされる可能性
- 15 RPM はバースト時に 429 エラー

**Hermes Agent での設定:**
```yaml
model:
  provider: gemini
  api_key: ${GOOGLE_API_KEY}  # GOOGLE_API_KEY または GEMINI_API_KEY を .env に設定
```

**ベストユースケース:** 汎用チャット、マルチモーダル処理、1Mトークン長時間コンテキスト

---

### 4. 🌐 OpenRouter — 最も多くの無料モデル

**無料枠の詳細:**
- **モデル数:** **29モデル**が完全に無料
- **レート制限:** 20 RPM, **200 req/日**
- **必要なもの:** アカウントのみ。クレカ不要
- **特別機能:** `openrouter/free` で自動ルータが最適な無料モデルを選択

**利用可能な無料モデル（主要29モデル）:**

| モデル | プロバイダー | コンテキスト | 備考 |
|--------|------------|-------------|------|
| **Owl Alpha** | OpenRouter | 1.05M | エージェントワークロード、ツール使用 |
| **NVIDIA Nemotron 3 Super** | NVIDIA | 1M | 120B/12B MoE, 完全オープン |
| **Z.ai GLM 5.1** | Z.ai | 203K | コーディング/長尺、8+時間連続実行 |
| **Poolside Laguna M.1** | Poolside | 131K | コーディングエージェント、fp8 |
| **OpenAI gpt-oss-120b** | OpenAI | 131K | 117B/5.1B MoE、単一H100最適化 |
| **Z.ai GLM 4.5 Air** | Z.ai | 131K | 軽量MoE、推論/非推論切替可能 |
| **DeepSeek V4 Flash** | DeepSeek | 1M | 284B/13B MoE、高スループット |
| **MiniMax M2.5** | MiniMax | 205K | SWE-Bench 80.2% |
| **Qwen3 Coder** | Qwen | 1M | コーディング特化 |
| **Llama 3.3 70B** | Meta | 131K | 汎用性能 |
| **Nous Research Hermes 3** | Nous | 131K | Hermes Agent 開発元 |
| **Gemma 4 31B** | Google | 256K | 262K 利用可能、Apache 2.0 |
| その他: gpt-oss-20b, Nemotron Nano, Poolside Laguna XS.2 等 | | | |

**ライセンス:**
- Apache 2.0: Poolside Laguna XS.2, OpenAI gpt-oss-20b, Google Gemma 4
- NVIDIA Open License: Nemotron 3 Super/Nano 30B
- Poolside EULA: Laguna M.1/XS.2

**制限事項:**
- プロダクション利用には非推奨（レート制限と利用条件による）
- 無料モデルは削除・制限変更が可能（事先通知なし）
- 20 RPM = 1秒間に約0.33リクエスト（バースト不可）
- 200 req/日 = 約1分あたり2.8回（均等分散）

**Hermes Agent での設定:**
```yaml
model:
  provider: openrouter
  api_key: ${OPENROUTER_API_KEY}  # OPENROUTER_API_KEY を .env に設定
  default: openrouter/free  # 自動ルータ（推奨）
  # または特定モデル:
  # default: deepseek/deepseek-v4-flash:free
```

**ベストユースケース:** 開発・テスト、モデル比較、ツール使用、エージェントワークフロー

---

### 5. 🔵 DeepSeek — 推論に強い無料枠

**無料枠の詳細:**
- **新規登録ボーナス:** **5,000,000 トークン**（一回限り付与）
- **月次無料:** 既存ユーザーは **500万トークン/月**（無料枠が継続付与される場合あり）
- **レート制限:** 動的（サーバー負荷に応じて変動）
- **必要なもの:** アカウント。カード不要

**利用可能なモデル:**
- **DeepSeek V4 Flash**: ハイブリッド注意機構、284B/13B MoE、1M コンテキスト
- **DeepSeek R1**: 推論特化型、長尺チェーン・オブ・Thought
- **DeepSeek V3.2**: チャットに最適化

**制限事項:**
- 無料枠の用完後は有料（ただし月額課金ではなく従量制）
- 出力トークン: $0.42/MTok（最安クラス）
- サーバー負荷に依る動的制限（ピーク時にスロットリング）

**Hermes Agent での設定:**
```yaml
model:
  provider: deepseek
  api_key: ${DEEPSEEK_API_KEY}  # DEEPSEEK_API_KEY を .env に設定
```

**ベストユースケース:** コーディング、推論タスク、コスト最適化

---

### 6. 🟢 NVIDIA NIM — 最も多くのモデルを試せる

**無料枠の詳細:**
- **新規登録ボーナス:** **1,000 インファレンス credits**（初期付与）
- **最大credit:** リクエストで **5,000 credits** まで可能
- **レート制限:** 40 RPM
- **必要なもの:** NVIDIA アカウント（クレカ不要）
- **利用条件:** 試聴用途。プロダクション利用には商用ライセンス必要

**利用可能なモデル（80+ モデル）:**
- Llama 3/3.1 シリーズ（7B〜405B）
- Mistral シリーズ（Small, Large）
- Gemma シリーズ
- Vision モデル
- エンベディングモデル
- 他の AI モデル（会話、抽出、分類等）

**制限事項:**
- credit 制（トークン制ではない）: 1 credit = 1 API呼び出し（目安）
- 試聴用途のみ
- プロダクション利用には有料
- API キーはクレカ不要（アカウント登録だけ）

**Hermes Agent での設定:**
```yaml
model:
  provider: nvidia
  api_key: ${NVIDIA_API_KEY}  # NVIDIA_API_KEY を .env に設定
  base_url: https://integrate.api.nvidia.com/v1
```

**ベストユースケース:** 新アーキテクチャのテスト、多様なモデルの試聴、PoC

---

### 7. 🟣 Ollama — ローカル実行（完全無料・無制限）

**無料枠の詳細:**
- **料金は完全無料**: ランニングコストは電気代のみ
- **レート制限: なし**: ハードウェア性能に依存
- **必要なもの:** インストールのみ。APIキー不要

**利用可能なモデル（50+ モデル）:**
- Llama 3/3.1/3.2 シリーズ（8B, 70B, 405B）
- Mistral シリーズ
- Qwen シリーズ
- Gemma シリーズ
- Phi シリーズ
- DeepSeek-R1-Distill シリーズ
- Dolphin, CodeLlama 等のフインチュードモデル

**インストール:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2          # モデルをダウンロード
ollama serve                    # サーバー起動
```

**Hermes Agent での設定:**
```yaml
model:
  provider: ollama
  base_url: http://localhost:11434/v1
  default: llama3.2  # または任意のモデル名
```

**制限事項:**
- ハードウェア性能がボトルネック（VRAM, CPU, RAM）
- GPU なしで large model を動かすのは現実的ではない
- オフラインで動作 = プライバシー最高

**ベストユースケース:** プライバシー優先、オフライン利用、開発中の反復テスト

---

### 8. 🤗 Hugging Face — オープンモデルの最大手

**無料枠の詳細:**
- **試聴版インファレンス:** APIキー不要で試せる（制限付き）
- **登録ユーザー:** 300 req/時（Inference API）
- **必要なもの:** アカウント（カード不要）

**利用可能なモデル:**
- 100万+ オープンウェイトモデル
- テキスト生成、画像、音声等
- Serverless Inference API（無料枠）

**制限事項:**
- 試聴用途のみ（サーバーレス）
- 遅延が高い（キューイングされる）
- 安定稼働は期待しない（Serverless）
- Proダッシュボード: 1,000 API calls/日（制限あり）

**Hermes Agent での設定:**
```yaml
model:
  provider: huggingface
  api_key: ${HF_TOKEN}  # HF_TOKEN (Hugging Face Token) を .env に設定
```

**ベストユースケース:** オープンモデルのテスト、カスタムウェイトの確認、研究

---

### 9. 📦 Cohere — RAG/検索特化

**無料枠の詳細:**
- **Trial APIキー:** 制限付き無料
- **必要なもの:** アカウント（カード不要）
- **制限:** 使用量に応じた制限

**利用可能なモデル:**
- **Command R/R+**: エンタープライズ向
- **Embed v4.0**: エンベディング
- **Rerank v4.0**: 検索結果のリランク

**制限事項:**
- Trial キーは限定的（本番利用には Production キー必要=有料）
- RAG/検索に特化したモデル群

**Hermes Agent での設定:**
```yaml
model:
  provider: cohere
  api_key: ${COHERE_API_KEY}  # COHERE_API_KEY を .env に設定
```

**ベストユースケース:** RAGパイプライン、セマンティック検索、エンベディング

---

## 📈 戦略的スタッキング推奨

無料で本格的なAI活用をするための推奨組み合わせ:

```
1. デフォルト: Google Gemini Flash → 一般チャット
2. 高速処理: Groq → テキスト生成に特化
3. 大量処理: Cerebras → バッチ処理・ドキュメント解析
4. モデル比較: OpenRouter → 実験・評価
5. プライバシー: Ollama → ローカル実行
6. 推論強化: DeepSeek V4 Flash → 複雑な推論タスク
```

**複数プロバイダーを組み合わせる**と、各制限が独立なので実質的キャパシティが増大。

---

## 🔧 Hermes Agent での設定方法

### 1. APIキーの設定（`.env` ファイル）

```bash
# ~/.hermes/.env に追加
OPENROUTER_API_KEY=your_key
GROQ_API_KEY=your_key
GOOGLE_API_KEY=your_key
CEREBRAS_API_KEY=your_key
DEEPSEEK_API_KEY=your_key
NVIDIA_API_KEY=your_key
HF_TOKEN=your_key
```

### 2. プロバイダーの切り替え

```bash
# インタラクティブにプロバイダーを選択
hermes model

# または config.yaml を直接編集
hermes config edit
```

### 3. config.yaml 例

```yaml
model:
  provider: openrouter
  default: openrouter/free  # 無料モデル自動ルータ
  # model: meta-llama/llama-3.3-70b-instruct:free  # 特定モデル
  api_key: ${OPENROUTER_API_KEY}
```

---

## ⚠️ 注意事項

- **情報は2026年5月時点**。各プロバイダーの無料枠は変更される可能性があります。
- **無料枠のデータはモデル改善に使用される**場合があります（特にGoogle/Meta系）。
- プライベート/機密データには常に**ローカル実行（Ollama）**を推奨。
- プロダクション利用には有料プランを想定してください。
- レート制限超過時は `429 Too Many Requests` エラーが発生します。

---

## 📚 リソース

- [Hermes Agent 公式サイト](https://hermes-agent.nousresearch.com/docs/)
- [Hermes Agent GitHub](https://github.com/NousResearch/hermes-agent)
- [OpenRouter 無料モデル一覧](https://openrouter.ai/collections/free-models)
- [Groq Cloud ドキュメント](https://console.groq.com/docs/)
- [Google Gemini API ドキュメント](https://ai.google.dev/gemini-api)
- [Cerebras Inference API](https://inference.docs.cerebras.ai/)
- [NVIDIA NIM](https://build.nvidia.com/)

---

*MIT License*
