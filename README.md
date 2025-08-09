## Gemma SFT for PubMed Search

医療系質問を PubMed 検索式へ変換するタスク向けに、Google Gemma 2B を LoRA で SFT するプロジェクトです。学習は Unsloth を用いた高速学習構成です。

### Hugging Face モデルカード
- 公開モデル（LoRA 形式）: [iishiken/gemma-2b-pubmed-questions_lora](https://huggingface.co/iishiken/gemma-2b-pubmed-questions_lora)
- Developed by: iishiken
- License: Apache-2.0
- Finetuned from: `google/gemma-2b`
- 備考: Unsloth と Hugging Face TRL を用いて学習（高速化）。


### 概要
- **目的**: 日本語の臨床疑問から PubMed 検索式を生成するモデルを作成
- **ベースモデル**: `google/gemma-2b`
- **出力モデル例**: `iishiken/gemma2-2b-pubmed-questions`（ノートブック内で指定）
- **学習フレームワーク**: Unsloth（LoRA, 16-bit へのマージもサポート）


### 前提環境
- OS: Linux（テスト済）
- Python: 3.10 推奨（例: conda 環境）
- GPU: 推奨（FlashAttention 使用想定）。CPU でも動作自体は可能ですが学習は非現実的です。


### セットアップ
1) 仮想環境の作成（例: conda）

```bash
conda create -n unsloth python=3.10 -y
conda activate unsloth
```

2) 依存パッケージのインストール（FlashAttention あり）

```bash
pip install --no-deps packaging ninja einops "flash-attn>=2.6.3"
pip install unsloth transformers datasets accelerate peft huggingface_hub
pip install jupyter jupyterlab ipywidgets
```

3) Hugging Face トークン設定（必要に応じて）

```bash
export HF_TOKEN="<あなたのHFトークン>"
```

ノートブック内では `HF_TOKEN` 環境変数の存在チェックがあります。必須の場合は上記の通り設定してください。


### データ仕様（SFT）
- ファイル: `sft_dataset/pubmed-question.jsonl`
- 形式: JSON Lines（1行1サンプル）。各行は以下の3キーを含みます。
  - `instruction`: モデルへの指示（例: 「次の臨床疑問をpubmed検索式に変換してください。」）
  - `input`: 日本語の臨床疑問文
  - `output`: PubMed 検索式（英語、MeSH/tiab 等を含む）

例:

```json
{"output": "(\"hypertension\"[MeSH Terms] OR \"hypertension\"[tiab]) AND ...", "instruction": "次の臨床疑問をpubmed検索式に変換してください。", "input": "高血圧患者において、ACE阻害薬とARBは腎保護効果に関して差があるか？"}
```

推論用に `task/pubmed_question_task.jsonl` を読み、生成結果は `task/result/` 配下に `samples{N}_{timestamp}.jsonl` として保存されます。


### 使い方（ノートブック実行）
1) Jupyter でノートブックを開く

```bash
jupyter lab
```

2) `Unsloth_LoRA_gemma.ipynb` を開き、上から順に実行

- 依存関係の確認・インストール
- `HF_TOKEN` の設定確認（必要な場合）
- モデル/トークナイザーのロード（`google/gemma-2b`）
- SFT 用のフォーマット関数・ハイパーパラメータ設定
- データ読み込み（`sft_dataset/pubmed-question.jsonl`）
- 学習（LoRA）と、必要に応じて16-bitへのマージ
- 推論/評価の実行（`task/pubmed_question_task.jsonl`）
- 出力の保存（`task/result/`）


### 結果の保存先
- 生成結果: `task/result/*.jsonl`
- 学習成果物: ノートブックの設定に応じてローカル保存または Hugging Face Hub へ push（例: `iishiken/gemma2-2b-pubmed-questions`）。


### ディレクトリ構成

```
.
├── Unsloth_LoRA_gemma.ipynb              # 学習・推論ノートブック
├── sft_dataset/
│   └── pubmed-question.jsonl             # SFT 用データ（instruction/input/output）
├── task/
│   ├── pubmed_question_task.jsonl        # 推論タスク（入力）
│   └── result/
│       └── samples{N}_{timestamp}.jsonl  # 生成結果
└── unsloth_compiled_cache/               # Unsloth のコンパイル済みトレーナ（自動生成/キャッシュ）
```
