# ZapierによるRedditのサブミ投稿bot作成方法

## 概要
- 全体の流れ
- Slack導入
- Zapier導入
- Reddit投稿

## 全体の流れ

- 概念図
  - データがどのように流れて最終的なサブミ投稿まで実施されるのか図にした

```
[ (1) RSS ] -> [ (2) Slack ] -> [ (3) Zapier ] -> [ (4) Reddit ]

(1) RSSやTwitter
(2) Slack (もしくはDiscord)
(3) Zapier (もしくはIFTTT)
(4) Reddit
```

- (1) 定期的にニュースを取得する媒体を選ぶ、Slackに連携出来るものであればなんでもいい。RSSやTwitterはSlackにプラグインがあるため導入が簡単。
- (2) (1)で取得されたデータをSlackにためる、ここでSlackやDiscordを使うのはZapierその他に連携するため
- (3) Redditへの実際の投稿を実施する部分、コードを書かなくてもいいので便利
- (4) Redditにサブミ投稿する。テスト目的ならばユーザーのプロフィールか、適当なサブレディットに投稿したほうがいいだろう。

## Slack導入

- 以下のリンクを見て個人用のSlackアカウントを作成する
  - [Slackをはじめたい方へ。アカウント開設からチャンネル、アプリケーション設定まで](https://wakupaku.hmup.jp/blog/0)

- 導入出来たらSlackのアプリ一覧部分にRSSというものがあるので、「インストール」を実行（以下、参考画像）

<img src="https://user-images.githubusercontent.com/78057723/116847607-d7d8a900-ac25-11eb-98e4-d143b9262075.png" width="320">

- (1) RSSの設定画面でフィードの取得対象を設定する（以下、参考画像）
  - RSSのサンプルとして下記のようなGoogle NewsのRSSのURLを紹介しておきます(参考: [Google News Rss(API)](https://qiita.com/KMD/items/872d8f4eed5d6ebf5df1))
  - `https://news.google.com/news/rss/headlines/section/topic/WORLD?hl=ja&gl=JP&ceid=JP%3Aja&oc=11`
  - `https://news.google.com/news/rss/headlines/section/topic/NATION?hl=ja&gl=JP&ceid=JP%3Aja&oc=11`
  - `https://news.google.com/news/rss/headlines/section/topic/POLITICS?hl=ja&gl=JP&ceid=JP%3Aja&oc=11`
  - `https://news.google.com/news/rss/headlines/section/topic/SCIENCE?hl=ja&gl=JP&ceid=JP%3Aja&oc=11`
  - `https://news.google.com/news/rss/headlines/section/topic/ENTERTAINMENT?hl=ja&gl=JP&ceid=JP%3Aja&oc=11`

<img src="https://user-images.githubusercontent.com/78057723/116847700-09517480-ac26-11eb-9a5b-38f72fbd4f38.png" width="320">

(2) フィードの追加にて「フィードURL」「チャンネルへの投稿」を設定すると、対象のRSSからだいたい15分おきにチャンネルに対してリンクを投稿するようになるので、しばらく待ってみてリンク投稿ができることを確認する。

ここまでを実行しても個人用Slackなので、誰も見てないし困らない。Slackの設定は以上。

## Zapier導入

- Zapierでアカウントを作る　→　https://zapier.com
  - アカウントを作ると、zapというものが作れる。zapは要は自動化用のタスクのこと。

zapの作成からアクションを検索して以下のようにタスクを連結させる
- (1) Trigger (=New Message Posted to Channel in Slack) ... Slackにメッセージが投稿されたら起動
- (2) Action (=Run Python) ... Pythonで要らないテキストを削る)
- (3) Action (=New Link Post in Reddit) ...Redditにサブミを投稿

<img src="https://user-images.githubusercontent.com/78057723/116873237-4b90ab00-ac52-11eb-95b4-d9302146fd6b.png" width="640">

上記設定を次に詳細に書く

### Trigger (=New Message Posted to Channel in Slack)

- Zapierのトリガーにて「New Message Posted to Channel in Slack」を選ぶ
  - 画面の「＋」ボタンを押すと検索窓が出てくるので、↑上記名前で検索する。

- (1-a) Choose app & event 
  - 検索窓からSlackを検索、Trigger eventの部分は **「New Message Posted to Channel」** を選ぶ（もしかしたら最初から選ばれているかも）
  - これはSlackのチャンネルにメッセージがPOSTされたときのイベントを意味する。
- (1-b) Choose account
  - 利用する個人用のSlackを設定する。初回の場合、Slackへのログインを求められるので実施する。
- (1-c) Setup trigger
  - **Channel**: zapierが監視するチャンネル名を設定する（ **重要** ）
  - **Trigger For Bot Messages?** : yes
- (1-d) Test trigger
  - 上記設定をテストできる。うまく連携できていればSlackにあるメッセージをzapier上で見られる。
  - うまく連携できていれば **「Continue」** ボタンを押して続行

### Action (=Run Python)

- Zapierのトリガーにて「Run Python」を選ぶ
  - 画面の「＋」ボタンを押すと検索窓が出てくるので、↑上記名前で検索する。
  - ここではSlack投稿されたリンクからタイトルとURLを抽出している、そしてちょっとコードを書く必要があるのですみません。。。

- ここでやりたいことは、(1)のイベントに存在する記事タイトルとURLを抜きとることで
- GoogleNewsをニュースソースにしてたのでSlackに投稿された文字列を加工する必要があります

- (1-a) Choose app & event 
  - 検索窓からRedditを検索、Trigger eventの部分は **「Code by zapier」** 、Action eventは **「Run Python」** を選ぶ
  - これはZapierのタスクの中で前の結果を受け取ってPythonで加工して次のタスクに出力することを意味する。
- (1-b) Setup action
  - Input data: 名称に「text」を指定して、選択肢から「Text」を選ぶ（要はSlackに投稿された文字列そのままをPythonに渡す）
  - Code: 以下の「import」〜「output」までをコピペする、ソースコードの説明をコメントで記載する

```python
import urllib.request
import re
import html

text = input_data["text"]                   # input_data はzapier側の連想配列なので、その「text」を取り出す
regex = re.compile(r"([^>]*)?oc=.([^>]*)>") # テキストからタイトルとURLを抜き出す正規表現
short_url = regex.match(text).group(1)      # 正規表現で抜き出した短縮URL部分を変数に設定
title = regex.match(text).group(2)          # 正規表現で抜き出したタイトル部分を変数に設定

opener = urllib.request.build_opener()
req = urllib.request.Request(short_url)     # 短縮URLを実際のURLに変換する準備

output = [{'title': html.unescape(title), 'url': opener.open(req).geturl()}]  # 後続タスクにタイトルとURLを渡してる
```

- (1-c) Test trigger
  - 上記設定をテストできる。

### Action (=New Link Post in Reddit)

- Zapierのトリガーにて「New Link Post in Reddit」を選ぶ
  - 画面の「＋」ボタンを押すと検索窓が出てくるので、↑上記名前で検索する。

- (1-a) Choose app & event 
  - 検索窓からRedditを検索、Trigger eventの部分は「New link post」を選ぶ
  - これはRedditの特定のサブレディットにサブミをPOSTすることを意味する。
- (1-b) Choose account
  - 利用するbot用のRedditアカウントを設定する。初回の場合、Redditへのログインを求められるので実施する。
- (1-c) Setup action
  - Title: サブミのタイトル指定、前のアクションで取得できたものが選択できる
  - Subreddit: 投稿したいサブレディット名称
  - Url: リンクポストのサブミのURL指定、前のアクションで取得できたものが選択できる
- (1-d) Test trigger
  - 上記設定をテストできる。うまく連携できていれば上記で設定したサブレディットに投稿できる。

**注意**
- ここで初めてRedditへの投稿がマジで発生するので注意すること
- 最初はユーザープロフィールかテスト用サブミへの投稿でテストしよう

うまく連携できていれば「Turn on zap」ボタンを押して、このZap（自動化タスク）を有効化する。
zapier設定以上ここまで

## Reddit投稿

- ここまでがしっかり設定できていればRSSの内容をRedditにそのまま定期的にPOSTする仕組みができる
- 最初は「Action (=New Link Post in Reddit)」の(1-c)の部分で投稿したいサブレディット名称をテスト用にしておくことを強くおすすめする
- うまく動き出して、もうOKだとわかったら上記設定を本番向け（newsokurにするなど）にしてzapを起動する