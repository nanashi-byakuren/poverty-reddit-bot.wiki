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