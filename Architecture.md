## Production Server
http://kouhosha.info/

AWS の EBS 上のWebサーバです。
ログインアカウントが必要な方は @halsk に聞いてください。

本番環境には、rails 以外に td-agent が導入され、ログローテーションされています。
S3 にアクセスするためのIAMユーザキー、パスワードは
/etc/environment に記述されています。
production.log は、S3 の kouhosha.info-logs バケットに保存されています。

## Deploy のされ方

Production branch に push をすると、Circle CI を通じて上記サーバが最新状態に変更されます。

環境としては、Circle CI と Capistrano を使っています。

サーバ側は、nginx + unicorn です。

詳しくは [How to Deploy](Deployment) を参照のこと