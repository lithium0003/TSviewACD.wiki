#使い方

##ポータブル版
zipファイルを任意の場所に展開して実行してください。

* bin/:   64bit実行ファイルフォルダ
* bin32/: 32bit実行ファイルフォルダ

展開する前に、zipのプロパティでセキュリティのブロックの解除を行ってください。
ブロックを解除しないと、dllの読み込み時にエラーが出ます。

##インストーラ版
64bitもしくは32bitの、setup.exeを実行してシステムにインストールしてください。
msiファイルを実行することによってもインストールできますが、runtimeのインストールを手動で行う必要があります。

* 64bit/:   64bitインストーラ
* 32bit/:   32bitインストーラ

##実行ファイルの構成
+ SDL2.dll
+ SDL2_ttf.dll
+ avcodec-57.dll
+ avdevice-57.dll
+ avfilter-6.dll
+ avformat-57.dll
+ swresample-2.dll
+ swscale-4.dll
+ avutil-55.dll
+ libfreetype-6.dll
+ zlib1.dll
+ ipaexg.ttf
+ ffmodule.dll
+ **ffmodule_conf.dll (必須DLL)**
+ **TSviewACD.exe (本体)**
+ ja/TSviewACD.resources.dll (日本語リソースファイル)

TSviewACD.exeとffmodule_conf.dllは、起動に必須のファイルです。
ja/TSviewACD.resources.dllは日本語で表示する場合に必要です。ない場合は英語で表示されます。
これ以外のDLLは、内部プレーヤー機能を使わない場合ロードされません

TSviewACD.exeを実行すると、最初にAmazon Driveへのログイン画面が出ます。
ログインが成功すると、ログインウインドウが消え自動的に起動します。

