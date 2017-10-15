## Production Server
http://kouhosha.info/

## Deploy のされ方

Production branch に push をすると、Circle CI を通じて上記サーバが最新状態に変更されます。

環境としては、Circle CI と Capistrano を使っています。

サーバ側は、nginx + unicorn です。

詳しくは [How to Deploy](Deployment) を参照のこと