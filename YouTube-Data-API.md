# Web API

# YouTube Data API
動画を検索するためにYouTube Data Apiを用います。通常のYoutubeと同様にして、キーワードを用いて検索を実施し、Youtubeで該当する条件をJSON形式で返却してくれるAPIです。

# API_KEY取得方法

# API_KEY設定方法
config/secrets.ymlファイルに取得したAPIキーを下記のように設定します。

```
...
shared:
  youtube_data_api_key: [API_KEY]

development:
  secret_key_base: [API_KEY]
...
```