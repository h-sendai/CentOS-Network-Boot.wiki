# CentOS-Network-Boot

とりあえず情報メモ

Red Hat Document 

- [Red Hat Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [Chapter 24 Setting up a Remote Diskless System](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)
- [同日本語訳 ストレージ管理ガイド](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [第23章 リモートディスクレスシステムの設定](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems) 英語と日本語とで章番号が違うが。

その他

- [PXE Boot: サーバーの設定](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=1)
- [PXE Boot: ディスクレスクライアント](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=4)

# initramfsの取り扱い

initramfsは従来は単一構成になっていて

    gzip -f -cd initramfs.img | cpio -it

とするとinitramfsのなかみのリストをとることができたが、現在のinitramfsは

    (CPUのfirmware) + (従来型initramfs(各種ドライバなど))

というハイブリッド構成になっているので単純にcpioコマンドでは取り出せない。

dracutパッケージをインストールすると/usr/lib/skipcpio、/bin/lsinitrdが
入るのでこれらを使う。

initramfsに入っているファイル一覧を見るにはlsinitrdコマンドを使えばよい。

    lsinitrd initramfs-version.img

中身も取り出すには

    /usr/lib/skipcpio initramfs-version.img | gzip -cd | cpio -id

とする。

# initramfsの作り方

kernelが起動するときには、initramfsをメモリにロードして、そのなかに入っている
ドライバなどを利用することになる。
initramfsはディスクがある環境ではyum updateなどでカーネルがアップデートされる
ときにdracutコマンドで作られる。

基本的には

    sudo dracut myinitrd.img

とするとカレントディレクトリに、コマンド実行時に稼働中のバージョンの
カーネル用initramfs.imgファイルができる。
カーネルのバージョンを指定したい場合は

    sudo dracut myinitrd.img 3.10.0-957.10.1.el7.x86_64

のようにしてカーネルバージョンを指定する。利用可能なバージョンは

    ls /lib/modules

するとわかる(古いカーネルはyum update時に消去されることがある)。

dracutコマンドのデフォルトでは、各PCの環境にあわせたドライバがinitramfsに
入れられるようになっている。たとえばIntelの10GbE NICが付いているPCでは
initramfsにixgbe.koが入っているが、そのNICが付いていないPCではinitramfsに
ixgbe.koは入っていない。

全部入りinitramfsを作るには

    dracut --no-hostonly myinitrd.img

とする。

入れるドライバを指定したい場合は--addで指定する。diskless用にnfsドライバを
入れたいときは

    dracut --add nfs myinitrd.img

とする。

Diskless用initramfsにはdisklessクライアントで使うEthernetドライバが必要となる。
initramfsを作るPCと違うNICを使っている場合は注意が必要で、全部入りinitramfsを
作ったほうが安全か?

3.10.0-957.10.1.el7.x86_64が最新カーネルのPCで

    dracut --no-hostonly myinitrd.img

として作った全部入りinitramfsとvmlinuz-3.10.0-957.10.1.el7.x86_64の組合せ
でdiskless clientを起動することができた。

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

次の日試してみたらつぶれなくなった。理由は不明。
