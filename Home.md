# pso2-fukidashi-mosaic

この Avisynth スクリプトは PSO2 の動画の吹き出しに自動でモザイクをかけます。他にも次のような機能があります。

* 画像で指定した範囲内の文字っぽいところにモザイクをかける(パーティーメンバー名やチャットウィンドウなど)
* その指定のための画像 (マスクといいます) を簡単に作る機能
* 防衛で wave 終了を検出し、自動でランキングを消す

サンプル動画 (まだ用意していない)

## 必要なもの

このスクリプトの動作には、Avisynth 2.6.0 以上と masktools 2.0 が必要です。まずはこの 2 つをインストールして下さい。

### Avisynth 2.6

[http://sourceforge.net/projects/avisynth2/files/AviSynth_Alpha_Releases/](http://sourceforge.net/projects/avisynth2/files/AviSynth_Alpha_Releases/)

ここから 2.6 系の最新のものをダウンロードしてインストールして下さい。構成は全てデフォルトで問題ありません。

有志が 64bit 版をビルドしたものを非公式で公開していますが 64bit 版での動作は確認していません。64bit OS でも 32bit 版をインストールして全く問題ありません。2.5 系では動きませんので、既に 2.5 系をインストールしている場合でも 2.6 系にして下さい。

### masktools 2

masktools 2 は Avisynth のプラグインです。 [http://manao4.free.fr/masktools-v2.0a48.zip](http://manao4.free.fr/masktools-v2.0a48.zip) がこれを書いている時点での最新です。

解凍して中にある mt_masktools-26.dll **だけ**を取り出し、Avisynth をインストールしたフォルダの中にある plugins フォルダの**直下**に入れて下さい。

mt_masktools-25.dll は Avisynth 2.5 系用なので使いません。間違って入れると 2.5 系では使えない機能があるのでエラーになります。64bit 版の Avisynth をインストールしたなら x64 ってついてるやつですが動作確認はしていません。

## すぐに使うには

### マスクを作る

### ファイル名を書く


