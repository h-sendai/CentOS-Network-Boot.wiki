# CentOS-Network-Boot

とりあえず情報メモ

Red Hat Document 

- [Red Hat Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [Chapter 24 Setting up a Remote Diskless System](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)
- [同日本語訳 ストレージ管理ガイド](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [第23章 リモートディスクレスシステムの設定](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems) 英語と日本語とで章番号が違うが。

その他

- [PXE Boot: サーバーの設定](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=1)
- [PXE Boot: ディスクレスクライアント](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=4)

# log

だいたい上のRed Hatのストレージ管理ガイドどおりでよいようだが、
kernelとinitramfs(とくにinitramfs)の作成の習得ができていなくて
ブートしなかった。
server worldのページは
http://ftp.riken.jp/Linux/centos/7.6.1810/os/x86_64/images/pxeboot/
からvmlinuzとinitrd.imgを持ってくるとなっていたのでこれらを使うと
うまくブートすることができた(カーネルが古いのでなんとかしないといけない)。

あとdhcpのリース時間を600秒とセットしていたらどうもre-leaseするタイミングで
NFSにアクセスできなくなっているような(今後の課題)。
