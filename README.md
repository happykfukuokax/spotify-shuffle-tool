# Spotify Playlist Shuffle Tool (PKCE, single-file)

A tiny, server-less tool that merges tracks from multiple Spotify playlists, shuffles them, and saves the result as a new playlist. It runs entirely in your browser as a single HTML file, using the Spotify Web API with the Authorization Code with PKCE flow — no client secret, no backend. Each user supplies their own Spotify Developer app Client ID.

日本語の説明は以下をご覧ください。

---

# Spotify プレイリスト横断シャッフルツール（PKCE版・単一HTML）

複数のSpotifyプレイリストの曲を全部集めてシャッフルし、新しいプレイリストとしてSpotifyに保存するツールです。

サーバー不要で、HTMLファイル1枚だけで動きます。認証は **Authorization Code with PKCE** 方式で、Client Secretは使いません。利用する方それぞれが、ご自身のSpotify開発者アプリの **Client ID** を入力して使います。

## 必要なもの

- Spotifyアカウント
  - 開発モードの仕様上、アプリの持ち主には **Spotify Premium** への加入が必要です（2026年2月時点のSpotify側仕様）
  - 読めるのは、ご自身が作った（または共同編集している）プレイリストのみです
- パソコンのブラウザ（Chrome / Edge / Firefox / Safari など）
- Spotify for Developers での無料のアプリ登録（下記セットアップ参照）

## セットアップ手順

### 1. Spotify for Developers でアプリを作る

1. [Spotify for Developers Dashboard](https://developer.spotify.com/dashboard) にログインし、「Create app」でアプリを作成します
2. アプリの設定で **Redirect URIs** に、このツールを開くURLを登録します
   - ローカルで使う場合の例：簡易サーバーで開いた `http://127.0.0.1:8000/` など
   - GitHub Pagesで公開する場合の例：`https://<ユーザー名>.github.io/<リポジトリ名>/`
   - ツールの画面上部にも、登録すべきURLがそのまま表示されます。それをコピーして登録してください
3. ダッシュボードに表示される **Client ID** を控えます（Client Secretは使いません）

> 注意：ファイルをダブルクリックして `file://` で開くと、ログイン後に戻ってくることができません。ローカルでは簡易サーバー経由で開いてください。
> 例：このファイルのあるフォルダで `python3 -m http.server 8000` を実行し、ブラウザで `http://127.0.0.1:8000/` を開く。

### 2. ツールを開いてログイン

1. `index.html` を上記の方法で開きます
2. 「あなたの Client ID」欄に、手順1の Client ID を入力します
3. 「Spotifyでログイン」を押し、Spotifyの画面で許可します

## 使い方

1. ログインすると、あなたのプレイリスト一覧が表示されます
2. 混ぜたいプレイリストにチェックを入れます
3. 必要に応じてオプションを選びます
   - 「複数プレイリストに入っている同じ曲を1曲にまとめる」（重複除去）
   - 「作成するプレイリストを公開にする」
   - 新しいプレイリスト名（初期値は `Shuffled Mix`）
4. 「シャッフルして新規プレイリスト作成」を押すと、全曲取得 → 重複除去 → シャッフル → 新規プレイリスト作成・曲の追加まで自動で行われます
5. 完了すると、新しく作られたプレイリストへのリンクが表示されます

作成されるのは通常のSpotifyプレイリストなので、Spotifyアプリや連携アプリ（djayなど）からそのまま聴けます。

なお、作成時点の曲目を写し取る仕組みです。元のプレイリストに後から曲を足しても自動では増えません。新しい曲も混ぜたいときは、もう一度シャッフルを実行してください。

## セキュリティについて

- 認証はPKCE方式で、**Client Secretは一切使いません・不要です**
- アクセストークン／リフレッシュトークンは**メモリ内でのみ保持**し、保存しません。ページを再読み込みするとログアウト状態に戻ります
- Client IDだけは、次回入力の手間を省くため、このブラウザの localStorage に保存されます（Client IDは公開されても問題ない情報です）
- 通信はSpotify公式のエンドポイント（accounts.spotify.com / api.spotify.com）とのみ行います。第三者のサーバーには何も送信しません

## 注意事項

- このツールは **Spotify公式のものではありません**（Spotifyの公認・後援を受けていません）
- 各ユーザーがご自身のClient IDで、ご自身のアカウントに対して使う個人向けツールです
- Spotify側の仕様変更（APIのエンドポイント名変更など）により、将来動かなくなる可能性があります
- 開発モードの条件（Premium必須、読み取り可能なプレイリストの範囲など）はSpotify側の仕様に従います

## ライセンス

（ライセンス文面はここに記載予定です。公開時に MIT License 等から選んで差し替えてください。）

## クレジット

元のツールは Claude Code と一緒に作った個人用Webアプリ（Node.js / Express版）が原型です。本リポジトリの版は、GitHub公開用にサーバー不要の単一HTML＋PKCE方式へ作り替えたものです。
