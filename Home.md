Welcome to the OpenHybrid-JP-UG wiki!

# object server

## Install

### Macにインストールする方法

OpenHybridはnode.jsのv0.12.9でなければ動かない。

nvmでNode.jsのv0.12.9を利用するのが良い。

1. [object server](https://github.com/openhybrid/object/archive/master.zip)をダウンロードし解凍する。
2. 解凍したフォルダにて```npm install```を実行する。
3. ```node server.js```を実行し、サーバを起動する。
4. ```http://localhost:8080```にアクセスする。



## dataPointInterfaces

データポイントをつなぐモードで表示されるUI

## hardwareInterfaces

ハードウェアとのインターフェース。

Arduino YUMとシリアルポートで通信する例：https://github.com/openhybrid/object/blob/master/hardwareInterfaces/arduinoYun/index.js

## オブジェクトとマーカ

基本的には以下のURL通りだが、

http://openhybrid.org/adding-object-and-marker.html

Vufoiraからダウンロードしたzipと、マーカの元画像を両方、順番に、object serverにアップロードしないといけない。

## interface

ARで表示するUser Interface。HTML/CSS+JSで開発する。
objectIO.jsで定義されている、HybridObjectというObjectを使って実装する。

|メソッド名|内容|
|:-----------|------------:|:------------:|
|write|HybridObjectに対して、データを書き込む|
|readRequest|HybridObjectからデータを読み込み要求を行う|
|read|HybridObjectからデータを読む|


write時に設定するwriteModeの意味

- Mode "f": 0から1の間の浮動小数
- Mode "d": 0か1のブーリアン値
- Mode "p": 浮動小数でのインクリメント
- Mode "n": 浮動小数でのデクリメント


# HybridObject

ハードウェア側のSDK。Arduino YUM用がある。

https://github.com/openhybrid/HybridObject

# RealityEditor

github:https://github.com/openhybrid/editor

iOS用のエディタ、[QRリーダ](https://github.com/openhybrid/ofxQCAR)を[Android向けに移植できない問題](http://forum.openhybrid.org/t/reality-editor-source-availability-android-version/237)で、iOSのみの提供らしい。

最初使い方に戸惑う、objectサーバはUDP通信によって自動認識する。


