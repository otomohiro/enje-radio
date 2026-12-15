# enje-radio

縁寿のラジオ3番組（毎日のセキュリティ注意ニュース／今朝の架空新聞／平和ニュース）の
自前ポッドキャストRSS置き場。GitHub Pagesで公開している。

- security.xml / newspaper.xml / peaceful.xml: RSSフィード
- audio/*.mp3.b64, covers/*.jpg.b64: base64化した音声・カバー
  （push経路がUTF-8テキスト専用のため。GitHub Actionsがデコードしてgh-pagesへ配置する）
