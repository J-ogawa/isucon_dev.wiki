## /initialize

ベンチで使う用の初期化エンドポイント

## /

ログインしてれば `/channel/1` へ
そうでなければ多分固定ページ

## /channel/:channel_id

## /register

登録ページ。固定

## post /register

登録処理

## /login

ログインページ。固定

## post /login

ログイン処理。nameで引っ張る

## /logout

セッション消して/へ

## post /message

db_add_message

## get /message

param: channel_id
チャンネルのメッセージ一覧

## get /fetch

なんか定期的に走ってる変なやつ


## get /history/:channel_id

チャンネルの書き込み一覧

## get /profile/:user_name

ユーザページ

## get /add_channel

## post /add_channel

## post /profile

## get /icons/:file_name

image から file_name の画像を探してきて返してる
たぶんnginxにできる










