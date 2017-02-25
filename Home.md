#TS viewer for Amazon Cloud Drive

![logo](wiki/images/logo_TSvACD.png)

Amazon Driveに保存した動画や音楽ファイルをストリーミング再生するソフト。
20分制限に関係なくダウンロードしながら再生できます。
再生できる形式はFFmpegがデコードできる形式ですので、一般的なフォーマットにはすべて対応しています。

TSファイル(MPEG-2 Transport Stream)は、UDPで送信できます。
この機能を使うと、TVtestなどのTSファイル視聴に適したソフトを使用して、Amazon Driveの動画をストリーミング再生できます。

AES-256 CTR modeまたはCBC mode([CarotDAV](http://www.rei.to/carotdav.html "CarotDAV")互換) で暗号化することができます。このソフト上では透過的に操作できます。
暗号化したファイルでも、ストリーミング再生が可能です。

ファイルのアップロードやダウンロード、フォルダの作成などのファイル操作が可能です。
コマンドラインからアップロードできますので、バッチジョブで上げることも可能です。
ローカルとリモートのフォルダを指定して、一致しているかどうかチェックする機能があります。
正常にダウンロードできるかテストできます。

##スクリーンショット
![main window](wiki/images/main.jpg)
![CUI mode](wiki/images/cmd.jpg)

