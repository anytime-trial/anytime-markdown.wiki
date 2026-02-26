# VS Code 拡張機能リリース

anytime-markdown VS Code 拡張機能のリリース手順。

## 手順

### Step 1: 事前確認

```bash
git branch --show-current   # develop ブランチであること
git status                  # 未コミット変更がないこと
git pull origin develop     # 最新化
```

未コミット変更がある場合は先にコミットまたは stash する。

### Step 2: バージョン更新

```bash
# ルート package.json のバージョンを更新
npm version <patch|minor|major> --no-git-tag-version

# 全パッケージ（editor-core, vscode-extension）に同期
npm run version:sync -- <new-version>
```

更新後、以下のファイルでバージョンが統一されていることを確認:
- `package.json` (root)
- `packages/editor-core/package.json`
- `packages/vscode-extension/package.json`
- `packages/editor-core/src/version.ts` の `APP_VERSION` はルート package.json を動的参照するため手動更新不要

### Step 3: CHANGELOG 更新

`packages/vscode-extension/CHANGELOG.md` に新バージョンのエントリを追加する。

形式は [Keep a Changelog](https://keepachangelog.com/):

```markdown
## [x.y.z] - YYYY-MM-DD

### Added
- 新機能

### Changed
- 変更

### Fixed
- バグ修正
```

### Step 4: ビルド検証

```bash
npx tsc --noEmit
cd packages/vscode-extension && npx webpack --mode production
```

### Step 5: VSIX パッケージ作成

```bash
cd packages/vscode-extension
npx vsce package --no-dependencies
```

### Step 6: ローカルテスト

```bash
code --install-extension packages/vscode-extension/anytime-markdown-<version>.vsix
```

または VS Code のコマンドパレットから「Extensions: Install from VSIX...」で指定。

### Step 7: コミット・push

```bash
git add -A
git commit -m "release: v<version>"
git push origin develop
```

### Step 8: PR 作成・マージ

develop → master の PR を作成してマージする。

master へのマージ後、GitHub Actions が自動で以下を実行する:
- ビルド・型チェック
- VSIX パッケージ作成
- Marketplace に公開
- git タグ (`v<version>`) を自動作成・push

### Step 9: 公開確認

GitHub Actions の実行結果を確認する:
- リポジトリの Actions タブで「Publish VS Code Extension」ワークフローの成功を確認
- 失敗した場合はログを確認して対処

## GitHub Actions 自動公開

ワークフロー: `.github/workflows/publish-vscode-extension.yml`

- **トリガー**: master ブランチへの push（PR マージ時）
- **処理**: バージョン取得 → 既存タグチェック → npm ci → tsc → webpack build → vsce package → vsce publish → タグ作成
- **スキップ条件**: 同一バージョンのタグが既に存在する場合はスキップ
- **必要な Secret**: `VSCE_PAT`（Azure DevOps Personal Access Token）

### VSCE_PAT の設定手順

1. [Azure DevOps](https://dev.azure.com/) にアクセス
2. User Settings → Personal Access Tokens → New Token
3. Organization: `All accessible organizations`、Scopes: `Marketplace > Manage`
4. トークンをコピー
5. GitHub リポジトリ → Settings → Secrets and variables → Actions → New repository secret
6. Name: `VSCE_PAT`、Value: コピーしたトークン
