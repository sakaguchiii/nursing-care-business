# GitHub Pagesへのデプロイ手順

このWebサイトを無料で公開する方法を説明します。

## 方法1：GitHub Pages（推奨・最も簡単）

### 準備完了
✅ Gitリポジトリの初期化完了
✅ ファイルのコミット完了

### 次のステップ

#### Step 1: GitHubでリポジトリを作成

1. GitHubにログイン（アカウントがない場合は https://github.com で作成）
2. 右上の「+」をクリック → 「New repository」を選択
3. リポジトリ情報を入力：
   - **Repository name**: `nursing-care-business`（または任意の名前）
   - **Description**: `介護業界新規事業研究サイト`
   - **Public** を選択（誰でも閲覧可能にするため）
   - **「Initialize this repository with a README」のチェックは外す**（既にファイルがあるため）
4. 「Create repository」をクリック

#### Step 2: リポジトリをGitHubにプッシュ

GitHubがリポジトリ作成後に表示するコマンドをコピーするか、以下のコマンドを実行してください：

```bash
# リモートリポジトリを追加（YOUR_USERNAMEは自分のGitHubユーザー名に置き換え）
git remote add origin https://github.com/YOUR_USERNAME/nursing-care-business.git

# プッシュ
git push -u origin main
```

**GitHubのユーザー名とパスワード（またはPersonal Access Token）の入力を求められます。**

#### Step 3: GitHub Pagesを有効化

1. GitHubのリポジトリページで「Settings」タブをクリック
2. 左サイドバーの「Pages」をクリック
3. 「Source」セクションで：
   - **Branch**: `main` を選択
   - **Folder**: `/ (root)` を選択
4. 「Save」をクリック

#### Step 4: 公開URLを確認

数分後、同じページに以下のような緑色のメッセージが表示されます：

```
Your site is published at https://YOUR_USERNAME.github.io/nursing-care-business/
```

このURLにアクセスすると、あなたのWebサイトが公開されています！

---

## 方法2：ラズベリーパイで公開

ラズベリーパイで自宅サーバーとして公開することも可能ですが、以下の設定が必要です：

### 必要な作業

1. **固定IPまたはDDNS設定**
   - 自宅のインターネット接続が動的IPの場合、DDNS（Dynamic DNS）サービスを使用
   - 無料DDNSサービス：No-IP、DuckDNSなど

2. **ルーターのポート転送設定**
   - ポート80（HTTP）または443（HTTPS）をラズベリーパイに転送
   - ルーターの管理画面で設定（機種により異なる）

3. **Webサーバーのセットアップ**
   ```bash
   # Nginxのインストール（推奨）
   sudo apt update
   sudo apt install nginx

   # ファイルをWebルートにコピー
   sudo cp /path/to/NursingCare/* /var/www/html/

   # Nginxを起動
   sudo systemctl start nginx
   sudo systemctl enable nginx
   ```

4. **セキュリティ設定**
   - ファイアウォール設定（ufw）
   - HTTPS化（Let's Encryptで無料SSL証明書取得）

### ラズベリーパイのメリット・デメリット

**メリット：**
- 完全に自分で管理できる
- カスタマイズの自由度が高い
- サーバー管理の勉強になる

**デメリット：**
- 設定が複雑
- 電気代がかかる（わずかですが）
- 自宅のインターネット回線に依存
- 停電やルーター再起動でダウンする可能性
- セキュリティ対策を自分で行う必要

---

## 推奨：GitHub Pagesを使用してください

以下の理由から、GitHub Pagesを強く推奨します：

1. **完全無料** - 費用ゼロ
2. **設定が簡単** - 5分で完了
3. **高速** - GitHubのCDNを使用
4. **安定** - 99.9%以上の稼働率
5. **HTTPS対応** - 自動でSSL証明書が設定される
6. **メンテナンス不要** - GitHubが全て管理
7. **グローバル配信** - 世界中から高速アクセス可能

---

## トラブルシューティング

### Q: GitHubにプッシュできない（認証エラー）

A: Personal Access Token（PAT）が必要です：

1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. 「Generate new token」をクリック
3. 権限で「repo」にチェック
4. トークンを生成してコピー
5. プッシュ時のパスワード入力でトークンを使用

### Q: GitHub Pagesが表示されない

A: 以下を確認：
- リポジトリが「Public」になっているか
- GitHub Pages設定で正しいブランチ（main）が選択されているか
- 数分待つ（初回は5-10分かかることがある）

### Q: CSSが適用されない

A: index.htmlは相対パスを使用しているため、通常は問題ありませんが、もし表示がおかしい場合は、リポジトリのIssueで報告してください。

---

## サポート

何か問題があれば、以下を確認してください：

- [GitHub Pages Documentation](https://docs.github.com/ja/pages)
- [GitHub Community Forum](https://github.community/)

---

## 次のステップ

公開後、以下のようなことができます：

1. **独自ドメインの設定**
   - GitHub Pagesは独自ドメイン（例：nursing-care.com）にも対応
   - 設定方法：Settings → Pages → Custom domain

2. **継続的な更新**
   - ファイルを修正 → git add → git commit → git push
   - 自動的にサイトが更新されます

3. **アクセス解析**
   - Google Analyticsなどを追加してアクセス数を追跡

4. **SNSシェア**
   - Twitter、LinkedInなどでシェアして広める

---

頑張ってください！
