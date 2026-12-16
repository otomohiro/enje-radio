# enje-radio

縁寿のラジオ3番組（毎日のセキュリティ注意ニュース／今朝の架空新聞／平和ニュース）の
自前ポッドキャストRSS置き場。GitHub Pagesで公開している。

- security.xml / newspaper.xml / peaceful.xml: RSSフィード
- audio/*.mp3.b64.NNN, covers/*.jpg.b64.NNN: base64化して分割した音声・カバー
  （push経路がUTF-8テキスト専用でサイズ上限もあるため。GitHub Actionsが
  チャンクを連結・デコードしてgh-pagesへ配置する）
