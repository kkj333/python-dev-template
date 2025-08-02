# Python 開発テンプレート

uv と mise を使った現代的な Python プロジェクトテンプレート

## 概要

このテンプレートは、高速なパッケージマネージャー `uv` とバージョン管理ツール `mise` を使用した Python プロジェクトの開発環境を提供します。新しいプロジェクトを素早く開始するための最適化された設定とベストプラクティスを含んでいます。

## 必要なツール

- **mise**: 複数言語のバージョンマネージャー
- **uv**: 高速な Python パッケージマネージャー
- **task**: タスクランナー（オプション）

## セットアップ

### 1. 必要なツールのインストール

```bash
# mise のインストール（macOS の場合）
curl https://mise.run | sh

# uv のインストール
curl -LsSf https://astral.sh/uv/install.sh | sh

# task のインストール（オプション）
brew install go-task/tap/go-task
```

### 2. プロジェクトのセットアップ

```bash
# リポジトリをクローン
git clone <this-repository>
cd python-dev-template

# mise で Python バージョンをインストール
mise install

# uv で依存関係をインストール
uv sync
```

## 使い方

### 基本的なコマンド

```bash
# アプリケーションの実行
uv run python src/main.py

# パッケージの追加
uv add <package-name>

# 開発用パッケージの追加
uv add --dev <package-name>

# 依存関係の同期
uv sync

# 仮想環境の有効化
source .venv/bin/activate
```

### Task コマンド

```bash
# 利用可能なタスクの一覧表示
task

# uv の基本情報とヘルプの表示
task uv-info
```

## プロジェクト構造

```
python-dev-template/
├── README.md              # このファイル
├── mise.toml              # mise バージョン設定
├── pyproject.toml         # プロジェクト設定と依存関係
├── taskfile.yml           # タスク定義
├── src/
│   └── main.py           # メインアプリケーション
├── tests/                 # テストファイル
└── .venv/                # 仮想環境（自動生成）
```

## 設定ファイル

### mise.toml
```toml
[tools]
python = "3.13.5"
```

### pyproject.toml
プロジェクトのメタデータと依存関係を定義します：
- Python 3.13以上が必要
- uv による依存関係管理
- プロジェクトの基本情報

## 開発ワークフロー

1. **新機能の開発**:
   ```bash
   # 必要なパッケージを追加
   uv add <new-package>
   
   # コードを編集
   # src/ ディレクトリ内でコーディング
   
   # アプリケーションをテスト
   uv run python src/main.py
   ```

2. **テストの実行**:
   ```bash
   # テストフレームワークの追加（例：pytest）
   uv add --dev pytest
   
   # テストの実行
   uv run pytest
   ```

3. **依存関係の管理**:
   ```bash
   # 依存関係の同期
   uv sync
   
   # 不要なパッケージの削除
   uv remove <package-name>
   ```

## 特徴

- **高速なパッケージ管理**: uv による超高速なパッケージインストールと依存関係解決
- **バージョン管理**: mise による Python バージョンの統一管理
- **現代的なツールチェーン**: 最新のベストプラクティスに基づく設定
- **シンプルな構造**: 理解しやすく拡張可能なプロジェクト構造

## カスタマイズ

このテンプレートは以下のようにカスタマイズできます：

1. **pyproject.toml** でプロジェクト名、説明、依存関係を変更
2. **taskfile.yml** で独自のタスクを追加
3. **src/** ディレクトリ内にモジュール構造を構築
4. **tests/** ディレクトリにテストファイルを追加

## トラブルシューティング

### よくある問題

1. **Python バージョンが見つからない**:
   ```bash
   mise install python@3.13.5
   ```

2. **uv が見つからない**:
   ```bash
   # PATH を再読み込み
   source ~/.bashrc  # または ~/.zshrc
   ```

3. **依存関係の競合**:
   ```bash
   # ロックファイルを削除して再生成
   rm uv.lock
   uv sync
   ```

