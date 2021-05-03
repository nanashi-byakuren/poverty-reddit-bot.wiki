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

導入出来たらSlackのアプリ一覧部分にRSSというものがあるので、「インストール」を実行（以下、参考画像）

<img src="https://user-images.githubusercontent.com/78057723/116847607-d7d8a900-ac25-11eb-98e4-d143b9262075.png" width="320">

1. RSSの設定画面でフィードの取得対象を設定する（以下、参考画像）
<img src="https://user-images.githubusercontent.com/78057723/116847700-09517480-ac26-11eb-9a5b-38f72fbd4f38.png" width="320">

1. フィードの追加にて「フィードURL」「チャンネルへの投稿」を設定すると、対象のRSSからだいたい15分おきにチャンネルに対してリンクを投稿するようになるので、しばらく待ってみてリンク投稿ができることを確認する。

ここまでを実行しても個人用Slackなので、誰も見てないし困らない。Slackの設定は以上。