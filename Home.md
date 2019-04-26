# CentOS-Network-Boot

とりあえず情報メモ

Red Hat Document 

- [Red Hat Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [Chapter 24 Setting up a Remote Diskless System](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)
- [同日本語訳 ストレージ管理ガイド](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [第23章 リモートディスクレスシステムの設定](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems) 英語と日本語とで章番号が違うが。

その他

- [PXE Boot: サーバーの設定](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=1)
- [PXE Boot: ディスクレスクライアント](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=4)

# 起動確認

CentOS 7.6をサーバーにして、CentOS 7.6をdiskless clientとして
起動してみた。ハードウェアはサーバー側はDell Precision Workstation T3400
(だいぶ年代物)、クライアント側はHP xw4400 (こちらもだいぶ年代物)で、
起動時にF12を押すとネットワークブートするようになっていた。
双方ともNICはtg3ドライバのものが付いている。

IPアドレスは
サーバー 192.168.10.204/24、クライアントには192.168.10.110/24を
割り当てた。

## サーバー側での設定

Red Hatのドキュメントにしたがいパッケージのインストール:

    yum install tftp-server xinetd dhcp syslinux dracut-network

/etc/dracut.confに追加(--no-hostonlyを指定したinitramfsを使うなら
必要ない)

    # /etc/dracut.conf
    add_dracutmodules+="nfs"

まずはお試しということでselinuxはoffにした。

    # systemctl enable --now tftp
    # cp /usr/share/syslinux/pxelinux.0 /var/lib/tftpboot
    # mkdir -p /var/lib/tftpboot/pxelinux.cfg
    
dhcpdの設定

    default-lease-time 180;
    max-lease-time 180;
    subnet 192.168.10.0 netmask 255.255.255.0 {
            range 192.168.10.110 192.168.10.120;
    }
    allow booting;
    allow bootp;
    class "pxeclients" {
       match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
       next-server 192.168.10.204;
       filename "pxelinux.0";
    }

NFS rootの準備

/home/export-root/以下をnfsrootとなるようにした。

    # mkdir /home/exported-root
    # yum install @Base kernel dracut-network nfs-utils
      --installroot=/home/exported-root --releasever=/

/etc/exportsの設定

    /home/exported-root 192.168.10.0/24(rw,no_root_squash)

nfsサーバーの起動

    # systemctl enable nfs-server
    # systemctl start nfs-server

kernelとinitramfs

http://ftp.riken.jp/Linux/centos/7.6.1810/os/x86_64/images/pxeboot/
からvmlinuzとinitrd.imgを取得し、/var/lib/tftpboot/{vmlinuz, initrd.img}
としてコピー。

pxelinux設定ファイル

    default rhel7

    label rhel7
        kernel vmlinuz
        append initrd=initrd.img root=nfs:192.168.10.204:/home/exported-root rw selinux=0 console=ttyS0,38400n8

console=の行はシリアルポートがコンソールになるようにしたもの。

    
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
