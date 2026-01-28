# DevContainer: AI Chat Orchestrator セットアップ手順

Docker内でClaude CodeとCodex（または他のAI CLI）をtmuxで対話させる環境をDevContainerとして構築する。

## 前提条件

- VS Code + Dev Containers拡張機能
- Docker Desktop
- Anthropic APIキー
- OpenAI APIキー

## ディレクトリ構成

```
ai-chat-orchestrator/
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
├── scripts/
│   ├── start.sh
│   └── orchestrator.sh
├── workspace/              # 作業ディレクトリ（gitignore推奨）
└── .env.example
```

## セットアップ手順

### 1. プロジェクトディレクトリ作成

```bash
mkdir -p ai-chat-orchestrator/.devcontainer
mkdir -p ai-chat-orchestrator/scripts
mkdir -p ai-chat-orchestrator/workspace
cd ai-chat-orchestrator
```

### 2. `.devcontainer/devcontainer.json` 作成

```json
{
  "name": "AI Chat Orchestrator",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "20"
    }
  },
  "containerEnv": {
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}",
    "OPENAI_API_KEY": "${localEnv:OPENAI_API_KEY}"
  },
  "mounts": [
    "source=${localWorkspaceFolder}/workspace,target=/workspace,type=bind"
  ],
  "postCreateCommand": "bash /scripts/install-cli.sh",
  "postStartCommand": "bash /scripts/start.sh",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-azuretools.vscode-docker"
      ],
      "settings": {
        "terminal.integrated.defaultProfile.linux": "bash"
      }
    }
  },
  "remoteUser": "node"
}
```

### 3. `.devcontainer/Dockerfile` 作成

```dockerfile
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# 基本パッケージ
RUN apt-get update && apt-get install -y \
    tmux \
    curl \
    jq \
    && rm -rf /var/lib/apt/lists/*

# スクリプトディレクトリ
RUN mkdir -p /scripts

# インストールスクリプト
COPY install-cli.sh /scripts/
RUN chmod +x /scripts/install-cli.sh

# 起動スクリプト（後でコピー）
COPY start.sh orchestrator.sh /scripts/
RUN chmod +x /scripts/*.sh

WORKDIR /workspace
```

### 4. `.devcontainer/install-cli.sh` 作成

```bash
#!/bin/bash
set -e

echo "=== Installing AI CLI tools ==="

# Claude Code
echo "Installing Claude Code..."
npm install -g @anthropic-ai/claude-code

# Codex
echo "Installing Codex..."
npm install -g @openai/codex

# 確認
echo ""
echo "=== Installed versions ==="
claude --version || echo "Claude Code: not found"
codex --version || echo "Codex: not found"

echo ""
echo "✅ Installation complete"
```

### 5. `scripts/start.sh` 作成

```bash
#!/bin/bash
# start.sh - tmuxセッションとAI CLIを起動

set -e

# 既存セッションがあれば終了
tmux kill-session -t ai 2>/dev/null || true

# tmuxセッション作成
tmux new-session -d -s ai -n main

# Claude用のwindow
tmux new-window -t ai -n claude

# Codex用のwindow
tmux new-window -t ai -n codex

sleep 2

# 各windowでCLIを起動
tmux send-keys -t ai:claude "claude" Enter
tmux send-keys -t ai:codex "codex" Enter

sleep 3

echo ""
echo "========================================="
echo "  AI Chat Environment Ready"
echo "========================================="
echo ""
echo "使い方:"
echo "  tmux attach -t ai              # セッションにアタッチ"
echo "  Ctrl+b 1                       # claudeに切り替え"
echo "  Ctrl+b 2                       # codexに切り替え"
echo "  Ctrl+b d                       # デタッチ"
echo ""
echo "  /scripts/orchestrator.sh <topic> [turns] [wait_sec]"
echo "                                 # 自動対話開始"
echo ""
```

### 6. `scripts/orchestrator.sh` 作成

```bash
#!/bin/bash
# orchestrator.sh - AI CLI間の対話をオーケストレート

set -e

TOPIC="${1:-Let's discuss best practices for software development}"
TURNS="${2:-5}"
WAIT_TIME="${3:-20}"

echo "=== AI Chat Orchestrator ==="
echo "Topic: $TOPIC"
echo "Turns: $TURNS"
echo "Wait time: ${WAIT_TIME}s"
echo ""

# セッション確認
if ! tmux has-session -t ai 2>/dev/null; then
    echo "Error: tmux session 'ai' not found"
    echo "Run '/scripts/start.sh' first"
    exit 1
fi

# ANSIエスケープシーケンスを除去
strip_ansi() {
    sed 's/\x1b\[[0-9;]*m//g' | sed 's/\x1b\[[0-9;]*[A-Za-z]//g'
}

# 出力をキャプチャ
capture_output() {
    local target=$1
    local lines=${2:-30}
    tmux capture-pane -t "$target" -p -S -100 | \
        strip_ansi | \
        grep -v "^[[:space:]]*$" | \
        tail -"$lines"
}

# 初期メッセージをClaudeに送信
echo "[Turn 0] Sending initial topic to Claude..."
tmux send-keys -t ai:claude "$TOPIC" Enter
sleep "$WAIT_TIME"

for i in $(seq 1 "$TURNS"); do
    echo ""
    echo "========================================="
    echo "Turn $i / $TURNS"
    echo "========================================="
    
    # Claudeの出力をキャプチャ
    CLAUDE_OUT=$(capture_output ai:claude 30)
    echo "[Claude] Captured $(echo "$CLAUDE_OUT" | wc -c) bytes"
    
    # Codexに送信
    CLAUDE_SHORT=$(echo "$CLAUDE_OUT" | tail -15 | head -c 800)
    echo "[Sending to Codex...]"
    tmux send-keys -t ai:codex "Please respond to this message from Claude: $CLAUDE_SHORT" Enter
    sleep "$WAIT_TIME"
    
    # Codexの出力をキャプチャ
    CODEX_OUT=$(capture_output ai:codex 30)
    echo "[Codex] Captured $(echo "$CODEX_OUT" | wc -c) bytes"
    
    # Claudeに送信
    CODEX_SHORT=$(echo "$CODEX_OUT" | tail -15 | head -c 800)
    echo "[Sending to Claude...]"
    tmux send-keys -t ai:claude "Please respond to this message from Codex: $CODEX_SHORT" Enter
    sleep "$WAIT_TIME"
done

echo ""
echo "========================================="
echo "Orchestration Complete!"
echo "========================================="
echo ""
echo "tmux attach -t ai  # 会話を見る"
```

### 7. `.env.example` 作成

```bash
# .env.example
# このファイルをコピーして .env を作成し、APIキーを設定

ANTHROPIC_API_KEY=sk-ant-xxxxx
OPENAI_API_KEY=sk-xxxxx
```

### 8. `.gitignore` 作成

```
.env
workspace/
```

## 使い方

### 初回セットアップ

```bash
# 1. 環境変数を設定（ホスト側）
export ANTHROPIC_API_KEY=sk-ant-xxxxx
export OPENAI_API_KEY=sk-xxxxx

# 2. VS Codeでフォルダを開く
code ai-chat-orchestrator

# 3. "Reopen in Container" を選択
#    （コマンドパレット: Dev Containers: Reopen in Container）
```

### コンテナ内での操作

```bash
# tmuxセッションにアタッチ
tmux attach -t ai

# tmux内での操作
#   Ctrl+b 1  : claudeウィンドウ
#   Ctrl+b 2  : codexウィンドウ
#   Ctrl+b d  : デタッチ（バックグラウンド継続）

# 自動対話を開始（別ターミナルから）
/scripts/orchestrator.sh "Pythonのベストプラクティスについて議論しよう" 5 20
```

### 手動で会話させる

```bash
# 1. tmuxにアタッチ
tmux attach -t ai

# 2. Claudeウィンドウ (Ctrl+b 1) で質問を入力

# 3. 応答を待つ

# 4. Codexウィンドウ (Ctrl+b 2) に切り替え

# 5. Claudeの応答をコピペして質問

# 6. 繰り返し
```

## カスタマイズ

### 他のAI CLIを追加

`install-cli.sh` に追加:

```bash
# Gemini CLI
npm install -g @google/generative-ai-cli

# Aider
pip install aider-chat
```

`start.sh` に追加:

```bash
tmux new-window -t ai -n gemini
tmux send-keys -t ai:gemini "gemini" Enter
```

### 3者間の会話

`orchestrator.sh` を拡張して、Claude → Codex → Gemini → Claude のローテーションにする。

### ログ保存

`orchestrator.sh` の先頭に追加:

```bash
LOG_DIR="/workspace/logs"
mkdir -p "$LOG_DIR"
LOG_FILE="$LOG_DIR/chat_$(date +%Y%m%d_%H%M%S).log"
exec > >(tee -a "$LOG_FILE") 2>&1
```

## トラブルシューティング

### tmuxセッションが見つからない

```bash
# セッション一覧確認
tmux list-sessions

# 再起動
/scripts/start.sh
```

### APIキーが認識されない

```bash
# 環境変数確認
echo $ANTHROPIC_API_KEY
echo $OPENAI_API_KEY

# devcontainer.json の containerEnv を確認
```

### CLIが起動しない

```bash
# インストール確認
which claude
which codex

# 再インストール
npm install -g @anthropic-ai/claude-code @openai/codex
```

## セキュリティ考慮

- ✅ ホストのファイルは `/workspace` のみ共有
- ✅ コンテナ内でファイル削除されてもホストには影響なし
- ✅ APIキーは環境変数経由（イメージに含まない）
- ⚠️ `--dangerously-skip-permissions` は使わない
