# CLI チートシート

よく使うコマンドのクイックリファレンス。迷ったらここを見る。

## 目次

- [Git 基本操作](#git-基本操作)
- [GitHub CLI (`gh`)](#github-cli-gh)
- [ファイルシステム操作](#ファイルシステム操作)
- [テキスト検索・加工](#テキスト検索加工)
- [パッケージマネージャ](#パッケージマネージャ)
- [Python](#python)
- [Docker](#docker)
- [ネットワーク・通信](#ネットワーク通信)
- [シェルのテクニック](#シェルのテクニック)
- [CodeRabbit](#coderabbitコードレビュー)
- [Claude Code スキル](#claude-code-スキル)
- [プロジェクトパス](#プロジェクトパス)

---

## Git 基本操作

### ステータス確認

| コマンド | 説明 |
|---|---|
| `git status` | ワーキングツリーの状態を表示 |
| `git status -s` | 短縮形式で状態を表示 |
| `git diff` | 未ステージの変更を表示 |
| `git diff --cached` | ステージ済みの変更を表示 |
| `git diff --stat` | 変更ファイルの統計情報（ファイル名+行数） |
| `git log --oneline -5` | 直近5件のコミットを1行表示 |
| `git log --oneline --graph` | ブランチのグラフ付きログ |
| `git log --all --oneline --graph` | 全ブランチのグラフ表示 |
| `git remote -v` | リモートリポジトリのURL一覧 |

### ブランチ操作

| コマンド | 説明 |
|---|---|
| `git branch` | ローカルブランチ一覧 |
| `git branch -a` | 全ブランチ（リモート含む）一覧 |
| `git checkout -b feat/xxx` | 新しいブランチを作成して切り替え |
| `git switch feat/xxx` | ブランチを切り替え（新しい書き方） |
| `git switch -c feat/xxx` | 新しいブランチを作成して切り替え（新しい書き方） |
| `git branch -d feat/xxx` | マージ済みブランチを削除 |
| `git branch -D feat/xxx` | ブランチを強制削除（未マージでも） |

### コミット

| コマンド | 説明 |
|---|---|
| `git add ファイル名` | 特定ファイルをステージング |
| `git add -p` | 変更を部分的にステージング（hunk単位） |
| `git commit -m "メッセージ"` | コミット作成 |
| `git commit --amend` | 直前のコミットを修正（未プッシュ時のみ） |
| `git reset HEAD ファイル名` | ステージングを取り消し |
| `git stash` | 変更を一時退避 |
| `git stash pop` | 退避した変更を復元 |
| `git stash list` | 退避リスト一覧 |

> **Conventional Commits 形式**
> `<type>(<scope>): <description>`
> type: `feat` / `fix` / `refactor` / `test` / `docs` / `chore` / `style` / `perf`

### リモート操作

| コマンド | 説明 |
|---|---|
| `git push origin main` | mainブランチをプッシュ |
| `git push -u origin feat/xxx` | 新ブランチをプッシュ＋追跡設定 |
| `git pull --rebase` | リモートの変更を取り込み（リベース方式） |
| `git fetch --prune` | リモート情報を取得＋削除済みブランチを掃除 |
| `git clone URL` | リポジトリをクローン |

### 別ディレクトリのリポジトリ操作

> `git -C /path/to/repo` を使うと、cdせずに別ディレクトリのリポジトリを操作できる

| コマンド | 説明 |
|---|---|
| `git -C ~/dotfiles status` | dotfilesの状態確認 |
| `git -C ~/dotfiles log --oneline -5` | dotfilesの直近ログ |
| `git -C ~/dotfiles add file && git -C ~/dotfiles commit -m "msg"` | 別ディレクトリでadd→commit |

### 取り消し・復元

| コマンド | 説明 | 危険度 |
|---|---|---|
| `git checkout -- ファイル名` | ファイルの変更を破棄 | ⚠️ 中 |
| `git reset --soft HEAD~1` | 直前のコミットを取消（変更はステージに残る） | 低 |
| `git reset --hard HEAD~1` | 直前のコミットと変更を完全に破棄 | 🔴 高 |
| `git revert HEAD` | 直前のコミットを打ち消す新コミットを作成（安全） | 安全 |
| `git reflog` | HEAD の移動履歴を表示（復元の手がかり） | 安全 |

---

## GitHub CLI (`gh`)

| コマンド | 説明 |
|---|---|
| `gh auth status` | 認証状態を確認 |
| `gh repo clone owner/repo` | リポジトリをクローン |
| `gh repo view --web` | ブラウザでリポジトリを開く |
| `gh pr create --title "title" --body "body"` | PRを作成 |
| `gh pr list` | PR一覧を表示 |
| `gh pr view 123` | 特定PRの詳細を表示 |
| `gh pr checkout 123` | PRのブランチをチェックアウト |
| `gh pr merge 123 --squash` | PRをスカッシュマージ |
| `gh issue create --title "title" --body "body"` | Issueを作成 |
| `gh issue list` | Issue一覧を表示 |
| `gh run list` | GitHub Actions のワークフロー実行一覧 |
| `gh run view RUN_ID` | 特定のワークフロー実行の詳細 |
| `gh api repos/owner/repo/pulls/123/comments` | PRのコメントをAPIで取得 |

---

## ファイルシステム操作

| コマンド | 説明 |
|---|---|
| `ls -la` | 隠しファイル含む詳細一覧 |
| `ls -la ファイル 2>/dev/null` | ファイル存在確認（エラー非表示） |
| `mkdir -p path/to/dir` | 親ディレクトリごと再帰作成 |
| `cp src dst` | ファイルコピー |
| `cp -r src/ dst/` | ディレクトリを再帰コピー |
| `mv old new` | ファイル移動/リネーム |
| `rm ファイル` | ファイル削除 |
| `rm -rf ディレクトリ` | ディレクトリを強制再帰削除 ⚠️ |
| `find . -name "*.ts" -type f` | パターンでファイル検索 |
| `du -sh *` | 各ファイル/ディレクトリのサイズ |
| `df -h` | ディスク使用量を表示 |
| `tree -L 2` | ディレクトリ構造を2階層まで表示 |
| `wc -l ファイル` | 行数カウント |

---

## テキスト検索・加工

| コマンド | 説明 |
|---|---|
| `grep -r "pattern" .` | カレント以下を再帰検索 |
| `grep -rn "pattern" --include="*.ts"` | 特定拡張子のみ行番号付き検索 |
| `grep -i "pattern"` | 大文字小文字を無視して検索 |
| `rg "pattern"` | ripgrep（高速grep代替） |
| `rg "pattern" -t ts` | ripgrepでTypeScriptファイルのみ検索 |
| `cat file \| head -20` | 最初の20行を表示 |
| `cat file \| tail -20` | 最後の20行を表示 |
| `cat file \| sort \| uniq -c \| sort -rn` | 出現回数でソート（頻度分析） |
| `sed -i '' 's/old/new/g' file` | ファイル内の文字列を一括置換（macOS） |
| `jq '.key'` | JSONを整形・フィルタ |
| `jq '.data[]'` | JSON配列の各要素を展開 |

---

## パッケージマネージャ

### npm

| コマンド | 説明 |
|---|---|
| `npm install` | 依存パッケージをインストール |
| `npm install パッケージ` | パッケージを追加 |
| `npm install -D パッケージ` | devDependencyとして追加 |
| `npm run dev` | 開発サーバー起動 |
| `npm run build` | ビルド実行 |
| `npm test` | テスト実行 |
| `npm run test -- path/to/file` | 単一テストファイルのみ実行 |
| `npx パッケージ` | パッケージを一時的に実行 |

### Homebrew (macOS)

| コマンド | 説明 |
|---|---|
| `brew install パッケージ` | パッケージをインストール |
| `brew update` | Homebrew自体を更新 |
| `brew upgrade` | 全パッケージを更新 |
| `brew list` | インストール済みパッケージ一覧 |
| `brew search キーワード` | パッケージを検索 |
| `brew info パッケージ` | パッケージ情報を表示 |
| `brew uninstall パッケージ` | パッケージを削除 |
| `brew cleanup` | 古いバージョンのキャッシュを掃除 |

---

## Python

| コマンド | 説明 |
|---|---|
| `python3 -m venv myenv` | 仮想環境を作成 |
| `source myenv/bin/activate` | 仮想環境を有効化 |
| `deactivate` | 仮想環境を無効化 |
| `pip install パッケージ` | パッケージをインストール |
| `pip install -r requirements.txt` | requirements.txtから一括インストール |
| `pip freeze > requirements.txt` | 現在の依存を書き出し |
| `python3 -m pytest path/to/test.py` | 特定テストファイルを実行 |
| `python3 -m pytest -x` | 最初の失敗で停止 |

---

## Docker

| コマンド | 説明 |
|---|---|
| `docker ps` | 実行中のコンテナ一覧 |
| `docker ps -a` | 停止中含む全コンテナ一覧 |
| `docker images` | ローカルのイメージ一覧 |
| `docker build -t name .` | イメージをビルド |
| `docker run -it name` | コンテナを対話モードで起動 |
| `docker run -d -p 3000:3000 name` | バックグラウンドでポート公開して起動 |
| `docker exec -it container bash` | 実行中コンテナにシェルで入る |
| `docker logs container` | コンテナのログを表示 |
| `docker logs -f container` | ログをリアルタイム追跡 |
| `docker compose up -d` | docker-compose でサービス群を起動 |
| `docker compose down` | サービス群を停止・削除 |
| `docker system prune` | 未使用リソースを一括削除 |

---

## ネットワーク・通信

| コマンド | 説明 |
|---|---|
| `curl -s URL` | URLの内容を取得（サイレントモード） |
| `curl -s URL \| jq '.'` | APIレスポンスをJSON整形 |
| `curl -X POST -H "Content-Type: application/json" -d '{"key":"val"}' URL` | POSTリクエスト送信 |
| `curl -o file URL` | ファイルとしてダウンロード |
| `ssh user@host` | SSH接続 |
| `scp file user@host:/path/` | リモートにファイル転送 |
| `lsof -i :3000` | ポート3000を使っているプロセスを特定 |
| `kill -9 PID` | プロセスを強制終了 |

---

## シェルのテクニック

### リダイレクト・パイプ

| パターン | 説明 |
|---|---|
| `cmd > file` | 出力をファイルに書き出し（上書き） |
| `cmd >> file` | 出力をファイルに追記 |
| `cmd 2>/dev/null` | エラー出力を捨てる |
| `cmd 2>&1` | エラーを標準出力にリダイレクト |
| `cmd1 \| cmd2` | cmd1の出力をcmd2の入力に渡す |
| `cmd1 && cmd2` | cmd1成功時のみcmd2を実行 |
| `cmd1 \|\| cmd2` | cmd1失敗時のみcmd2を実行 |
| `cmd1; cmd2` | cmd1の結果に関係なくcmd2を実行 |

### 便利なショートカット

| パターン | 説明 |
|---|---|
| `!!` | 直前のコマンドを再実行 |
| `sudo !!` | 直前のコマンドをsudoで再実行 |
| `!$` | 直前のコマンドの最後の引数 |
| `Ctrl+R` | コマンド履歴を検索 |
| `Ctrl+C` | 実行中のコマンドを中断 |
| `Ctrl+Z` | プロセスを一時停止（`fg`で復帰） |
| `Ctrl+L` | 画面クリア |

---

## CodeRabbit（コードレビュー）

| コマンド | 説明 |
|---|---|
| `coderabbit --version` | バージョン確認 |
| `coderabbit auth status` | 認証状態を確認 |
| `coderabbit review --plain -t all` | 全変更をプレーンテキストでレビュー |

---

## Claude Code スキル

| コマンド | 説明 |
|---|---|
| `/blog-workflow` | ブログ管理ダッシュボード |
| `/blog-idea` | ブログアイデアを対話で具体化→Notion登録 |
| `/blog-draft` | インタビュー形式でブログ記事を執筆 |
| `/blog-review` | 文体・構成・AI表現のレビュー |
| `/blog-publish` | パーソナルサイト＋Zennに投稿 |
| `/save-session` | セッション内容をNotionに保存 |
| `/commit` | 変更をコミット |
| `/create-pr` | ドラフトPRを作成 |
| `/create-issue` | 変更内容からGitHub Issueを作成 |

---

## プロジェクトパス

| パス | 用途 |
|---|---|
| `~/dotfiles/` | dotfiles リポジトリ |
| `~/.claude/` | Claude Code の設定ディレクトリ |
| `~/.claude/CLAUDE.md` | グローバル指示ファイル |
| `~/.claude/rules/` | ルールファイル群 |
| `~/Documents/TatsuyaNambu/zenn-content/` | Zenn記事リポジトリ |
