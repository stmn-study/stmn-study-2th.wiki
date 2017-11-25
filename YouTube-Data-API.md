# Web API
Web APIを使用することで、他のサービスの機能を自分のサービスに取り込む(連携）ことが可能となります。

![](https://qiita-image-store.s3.amazonaws.com/0/35834/fb12499e-3a29-1b31-cf39-e6c8c9dbadcd.png)

# JSONデータ
現在、大半のサービスでは、JSON形式というデータ方式でレスポンスと返すことが一般的です。JOSNデータ形式では、下記のデータの記述の仕方をします。

```
{
 "hogehoge": "piyopiyo",
 "年齢": "20歳"
}
```
基本的に、key(項目)とvalue(値)の対でデータを表現し、階層構造を表現することも容易なため、多くのサービスで利用されています。
ちなみに、今回使用するYouTube Data Apiでは下記のようなレスポンスが想定されています。

```
{
 "kind": "youtube#videoListResponse",
 "etag": "\"UCBpFjp2h75_b92t44sqraUcyu0/sDAlsG9NGKfr6v5AlPZKSEZdtqA\"",
 "videos": [
  {
   "id": "7lCDEYXw3mM",
   "kind": "youtube#video",
   "etag": "\"UCBpFjp2h75_b92t44sqraUcyu0/iYynQR8AtacsFUwWmrVaw4Smb_Q\"",
   "snippet": {
    "publishedAt": "2012-06-20T22:45:24.000Z",
    "channelId": "UC_x5XG1OV2P6uZZ5FSM9Ttw",
    "title": "Google I/O 101: Q&A On Using Google APIs",
    "description": "Antonio Fuentes speaks to us and takes questions on working with Google APIs and OAuth 2.0.",
    "thumbnails": {
     "default": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/default.jpg"
     },
     "medium": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/mqdefault.jpg"
     },
     "high": {
      "url": "https://i.ytimg.com/vi/7lCDEYXw3mM/hqdefault.jpg"
     }
    },
    "categoryId": "28"
   },
   "contentDetails": {
    "duration": "PT15M51S",
    "aspectRatio": "RATIO_16_9"
   },
   "statistics": {
    "viewCount": "3057",
    "likeCount": "25",
    "dislikeCount": "0",
    "favoriteCount": "17",
    "commentCount": "12"
   },
   "status": {
    "uploadStatus": "STATUS_PROCESSED",
    "privacyStatus": "PRIVACY_PUBLIC"
   }
  }
 ]
}
```

# YouTube Data API
動画を検索するためにYouTube Data Apiを用います。通常のYoutubeと同様にして、キーワードを用いて検索を実施し、Youtubeで該当する条件をJSON形式で返却してくれるAPIです。

# API_KEY取得方法
APIを使用するための鍵を取得します。API_KEYを誰でもアクセス出来る場所に置いておくと、第三者が悪用した場合勝手にAPIリクエストが送信されてしまうため、　注意してください。（無料アカウントであれば
、APIリクエスト制限掛かるので、過度に注意する必要ないですが)

下記を参考にして、進めてください。

https://developers.google.com/youtube/v3/getting-started?hl=ja

# API_KEY設定方法
config/secrets.ymlファイルに取得したAPIキーを下記のように設定します。

```
...
shared:
  youtube_data_api_key: [API_KEY]

development:
  secret_key_base: [secret_key_base]
...
```

# class YouTubeDataApi
API通信をするクラスとして、lib/utils配下にyoutube_data_api.rbを作成する。

```
require 'rubygems'
require 'google/api_client'
require 'trollop'

class YoutubeDataAPI
...
end
```

# config設定
config配下のapplication.rbのclass内に下記を記述。
```
config.autoload_paths += %W(#{config.root}/lib/utils)
```

# 完成イメージ
![](https://user-images.githubusercontent.com/10794217/32976804-87efa048-cc62-11e7-9881-b90b732c9e88.png)