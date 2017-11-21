IFrame Player API を使うと、YouTube 動画プレーヤーをウェブサイトに埋め込み、JavaScript でプレーヤーを制御できます。
ウェブページに Flash オブジェクトを埋め込む Flash や JavaScript のプレーヤー API とは異なり、IFrame API はコンテンツをページの <iframe> タグに投稿します。この方法は従来の API よりも柔軟で、Flash をサポートしていないモバイル デバイスの場合に、Flash プレーヤーではなく HTML5 プレーヤーで YouTube を利用できます。

![](https://i.pinimg.com/originals/da/1e/54/da1e549c5051becea9a9df4fec901dfa.png)

# IFrame playerの組み込み方
IFrameのPlayer組み込み方は、以下のようになる。

```
<iframe class="youtube_video" id="popup-YouTube-player" width="854" height="480" src="https://www.YouTube.com/embed/5pkBqmX2ymc?enablejsapi=1" frameborder="0" allowfullscreen></iframe>
```

リクエストURLは、以下のようになる。
```
https://www.YouTube.com/embed/5pkBqmX2ymc?enablejsapi=1
```

上記をHTML内に埋め込めば、あら。簡単。できあがり！

# 完成イメージ
![](https://user-images.githubusercontent.com/10794217/32976691-e934e4e2-cc5f-11e7-9c3c-cbd2767216ea.png)