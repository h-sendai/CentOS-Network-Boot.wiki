# CentOS-Network-Boot

Intel PXE (PreBoot eXecution Environment)を使ってCentOS 7を
ネットワークブートする方法。Intel PXEは大抵のNICファームウェアに
入っている。

- [Red Hatドキュメント](#redhat-document)
- [ネットワークブート動作原理](#operating-principle)
- [構成モデル](#model)
- [サーバーセットアップ](#server-setup)
- [initramfsの作りかた](#initramfs)
- [CentOS7に入っていないドライバをinitramfsにいれる](#initramfs-not-in-centos7)
- [/varパーティションをtmpfsに](#var-part-tmpfs)
- [ssh_keysグループid](#ssh_keys-gid)

## <a name="redhat-document">Red Hat Document</a>

- [Red Hat Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [Chapter 24 Setting up a Remote Diskless System](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)
- [同日本語訳 ストレージ管理ガイド](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [第24章 リモートディスクレスシステムの設定](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)

その他

- [Diskless Installation of CentOS 7 (pdf)](http://www.iram.fr/~blanchet/tutorials/diskless-centos-7.pdf)
- [PXE Boot: サーバーの設定](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=1)
- [PXE Boot: ディスクレスクライアント](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=4)

## <a name="operating-principle">ネットワークブート動作原理</a>

- NICのfirmwareに入っているIntel PXE (Pre eXecution Environment)が
  ブートローダ pxelinux.0 をtftpで取得し、走らせる
- pxelinux.0がlinux kernelおよびinitramfsをtftpを使ってダウンロードし
  メモリにロードする
- linuxがメモリ上のinitramfsに含まれるドライバ、コマンドを使って
  起動する。起動途中にroot filesystemをNFSでマウントする。

## <a name="model">構成モデル</a>

ネットワーク構成などいろいろ考えられるので、ここでは以下のような方法で
ネットワークブートするディスクレスクライアント、サーバーを考える。

- ネットワークはプライベートネットワーク (192.168.10.0/24)を使う。
- ディスクレスクライアントは192.168.10.0/24以外とは通信しない。
- ディスクレスクライアントには固有のIPアドレスを割り当てる。
- Linux起動時にstaticにIPアドレスを割り当てる(註: PXEではdhcpで
IPアドレスを割り当てる必要があるが、Linuxが起動してしまえば
dhcpでrenewalする必要がないようにセットする)。

IPアドレスは以下のものを使用する:

- サーバー: 192.168.10.204/24
- ディスクレスクライアント: 192.168.10.110/24

以下の機器で動作確認を行った。

- サーバー: Dell precision Workstation T3400
- クライアント: HP xw4400 (NICはbroadcomでLinuxのドライバ名はtg3。Linuxを起動するとenp63s0
として認識される。)

## <a name="server-setup">サーバーセットアップ</a>

以下のものがサーバー側で必要。

- DHCPD (PXEがtftpを使ってブートローダをダウンロードするために
  IPv4で通信できることが必要で、IPv4通信のためにはIPアドレスが
  必要。その他pxelinux.0を提供するサーバー、ファイルパスもdhcpで
  取得する）。
- tftpd (pxelinux.0およびlinux kernel, initramfsの取得に必要)
- NFSサーバー (disklessクライアントのroot filesystemその他アプリケーション
  プログラム供給用に必要)
- クライアント用ルートファイルシステム

### サーバー側パッケージのインストール

Red Hatのドキュメントにしたがいサーバー側でのパッケージのインストール:

    yum install tftp-server xinetd dhcp syslinux dracut-network nfs-utils

/etc/dracut.confに追加:

    # /etc/dracut.conf
    add_dracutmodules+="nfs"

### SELinux

まずはお試しということでselinuxはoffにした。

    /etc/selinux/configでSELINUX=disabledに変更してリブート。

### tftpdの設定とpxelinux.0のコピー

    # systemctl enable --now tftp
    (enable --nowでenable化およびstartが行われる)
    # cp /usr/share/syslinux/pxelinux.0 /var/lib/tftpboot
    # mkdir -p /var/lib/tftpboot/pxelinux.cfg
    
### dhcpdの設定

    default-lease-time 180;
    max-lease-time 180;
    subnet 192.168.10.0 netmask 255.255.255.0 {
            range 192.168.10.120 192.168.10.130;
    }
    allow booting;
    allow bootp;
    class "pxeclients" {
       match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
       next-server 192.168.10.204;
       # filename "pxelinux.0";
    }
    # 固定IPアドレスの割り当て
    host diskless00 {
        hardware ethernet 01:02:03:04:05:06;
        fixed-address 192.168.10.110;
        option host-name "diskless00";
        filename "pxelinux.0";
    }

設定解説:

- lease-timeを極端に短め(3分)にして不具合がないかどうかあぶりだす設定に
しておく。実運用なら86400秒(1日)以上の長めがよい。
- MACアドレスを使って固定IPアドレスをわりあてる。
- 192.168.10.110 - 192.168.10.120はMACアドレスが不明なPCでも
ブート可能なように割り当てた。
- filenameは今後RasPiのネットワークブートの設定を入れられるように
hostブロックに入れた。
- option host-nameの値はネットワークブートしたときに自動的にホスト名と
して割り当てられる(hostnameコマンドで表示されるホスト名となる)。

### NFS rootの準備

/home/diskless-root/以下をnfsrootとなるようにした。
/home/diskless-root/192.168.10.110/を192.168.10.110用rootとする。

    # mkdir /home/diskless-root/192.168.10.110
    # yum -y groupinstall 'Minimal Install' --installroot=/home/diskless-root/192.168.10.110 --releasever=/
    # yum -y install kernel dracut-network nfs-utils --installroot=/home/diskless-root/192.168.10.110 --releasever=/

(註: Linux起動後もdhcpでアドレスを取得し、ときどきrenewalするなら
NetworkManagerを入れておく。
この解説文書では「構成モデル」で書いたように固定IPアドレスを割り当てるので
NetworkManagerは必要ない。固定IPアドレスを割り当てる方法については
下のip=カーネルコマンドラインを見よ)。

(註: CentOSではなくScientific Linuxの場合には--installrootで指定したディレクトリ
の下に$installroot/etc/yum/vars/を作り、/etc/yum/vars/{releasever,slreleasever}
ファイルをコピーしておく必要がある)。

セットアップ後、パッケージをインストールする、アップデートするときは同様に
--installroot、--releaseverを指定する:

    # yum install package_name --installroot=/home/diskless-root/192.168.10.110 --releasever=/
    # yum update --installroot=/home/diskless-root/192.168.10.110 --releasever=/

ディスクレスクライアント側のrootパスワードを付けるにはchrootして

    # chroot /home/diskless-root/192.168.10.110 /bin/bash
    # passwd

のようにする。一般ユーザーの設定もchrootするとできる。

(註: SELinuxが有効になっているとpasswdコマンドが失敗する。)

サーバーのNFS exportsの設定は/etc/exportsに書く。

    /home/diskless-root 192.168.10.0/24(rw,no_root_squash)
    # /home/diskless-home 192.168.10.0/24(rw,no_root_squash)

diskless clientを複数個、起動するときで/homeを共有化する場合は
/etc/exportsファイルに追加しておく。クライアント側はふつうに
/etc/fstabにかいておけばよい。

nfsサーバーの起動

    # systemctl enable nfs-server
    # systemctl start nfs-server

### kernel versionと/lib/modules/kernel/の下のバージョン

上記のように--installroot=を指定してNFS Rootを用意すると
/lib/modules/kernel/の下に入るドライバ類も最新カーネルの
ものが入る。

ネットワークブートで起動するカーネルのバージョンと/lib/modules/
の下にあるドライバのカーネルバージョンは同一である必要があるので
ホスト環境のカーネルバージョンとネットワークブートさせるカーネルの
バージョンが違う場合には/lib/modulesの下におかれる
バージョンに気をつける必要がある。

たとえばネットワークブートするvmlinuzが
vmlinuz-3.10.0-693.11.6の場合は
/lib/modules/3.10.0-693.11.6.el7.x86_64/
が存在する必要がある(バージョンが違うものがあるとドライバとして
ロードされない)。

dracutでinitrd.imgを作るときも同様にカーネルのバージョンに
気をつける必要がある。

### kernelとinitramfs

まずはテストのためpxeブート用に作られたinitramfsを使ってテスト
を行う。
http://ftp.riken.jp/Linux/centos/7.6.1810/os/x86_64/images/pxeboot/
からvmlinuzとinitrd.imgを取得し、/var/lib/tftpboot/{vmlinuz, initrd.img}
としてコピー。chmod 6444 vmlinuz initrd.imgしてtftpdプロセスが読めるように
しておく。

### pxelinux設定ファイル

デフォルトのpxelinux設定ファイルは/var/lib/tftpboot/pxelinux.cfg/default
ファイルに書いておく。
あるいはpxelinux.0が利用したIPアドレスを16進に変換したファイルに
書いておくことが可能である。たとえば192.168.10.110なら
/var/lib/tftpboot/pxelinux.cfg/C0A80A6Eに書く。

appendはカーネルコマンド行になる。長くなるので
(->)で折り返しているが1行で書く。

    default rhel7

    label rhel7
        kernel vmlinuz
        append initrd=initrd.img root=nfs:192.168.10.204:/home/diskless-root/192.168.10.110 (->)
        ip=192.168.10.110:::24:diskless00:enp63s0:none rw selinux=0 console=ttyS0,38400n8

pxelinuxの出力をserialに出すにはkernel、appendのインデントのレベルで
serial 0 38400を追加する(0はttyS0、38400bps)。

ip=のフォーマットはman dracut.cmdlineを見ると書いてある。

    ip=<client-IP>:[<peer>]:<gateway-IP>:<netmask>:<client_hostname>:<interface>:{none|off|dhcp|on|any|dhcp6|auto6|ibft}

peer, gateway-IPは必要ない場合は指定しなくてよい。
dhcpを使わない場合は最後に none を指定する(autoconfigurationなしの意味)。

192.168.10.204はサーバーのIPアドレス。
console=の行はシリアルポートがコンソールになるように追加した。

複数のNICがある場合はip=を複数かけばよい。

ip=については他のフォーマットもあって
P=の行でeno1のようにデバイス名で指定する他に

    ip=192.168.1.1:::24:diskless00::none::00:01:02:03:04:05

と最後にMACアドレスで指定できるようになっているとman dracut.cmdlineに書いてあるが、
設定できるNICとできないNICがある。リンクがあがらないと設定できないんだろうか
(以前はバグがあったようだ:https://bugzilla.redhat.com/show_bug.cgi?id=1271656)。

ディスクレスマシンごとに設定することも可能（マシンごとに/varを変えるなどするときに
使う）。ディスクレスマシンのMACアドレスか、IPアドレスをファイル名にする。

    /var/lib/tftpboot/pxelinux.cfg/default
                                  /C0A80A6E (192.168.10.110を16進表記。A-Fは大文字)
                                  /01-88-99-aa-bb-cc-dd (MACアドレスで指定。最初の01はARP type 01を示す。a-fは小文字)

その他UUIDを使うことも可能。詳細は
[pxelinux configuration](https://wiki.syslinux.org/wiki/index.php?title=PXELINUX#Configuration)
に書いてある。

### firewalldの停止

firewalldの設定でtftpd、nfsdのアクセス許可をだすのが普通だが、まずは
起動確認を優先してfirewalldを停止する:

    # systemctl stop firewalld
    # systemctl disable firewalld

### 時刻サーバーの設定

CentOS 7では従来のntpdのかわりにchronyが入っている。アクセス許可の設定はntpdより
chronyのほうが簡単なのでchronyを起動する。

    # /etc/chronyd.conf
    server の行に近場のntpサーバーを指定(ホスト名でもIPアドレスでもよい)
    allow 192.168.10.0/24 (chronydにアクセスを許可するIPアドレスを書く)

    root# systemctl enable chronyd
    root# systemctl start  chronyd
    (状態確認など)
    root# systemctl status chronyd
    root# chronyc tracking

### diskless clientの起動

これでdiskless client側でPXEで起動するとdiskless clientとして起動する。

## <a name="initramfs">initramfsの作りかた</a>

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

### initramfsの作り方

kernelが起動するときには、initramfsをメモリにロードして、そのなかに入っている
ドライバなどを利用することになる。
initramfsはディスクがある環境ではyum updateなどでカーネルがアップデートされる
ときにdracutコマンドで作られる。

基本的には

    sudo dracut initrd.img
    chmod 644 initrd.img

とするとカレントディレクトリに、コマンド実行時に稼働中のバージョンの
カーネル用initrd.imgファイルができる。
カーネルのバージョンを指定したい場合は

    sudo dracut initrd.img 3.10.0-957.10.1.el7.x86_64

のようにしてカーネルバージョンを指定する。利用可能なバージョンは

    ls /lib/modules

するとわかる(古いカーネルはyum update時に消去されることがある)。

dracutコマンドのデフォルトでは、各PCの環境にあわせたドライバがinitramfsに
入れられるようになっている。たとえばIntelの10GbE NICが付いているPCでは
initramfsにixgbe.koが入っているが、そのNICが付いていないPCではinitramfsに
ixgbe.koは入っていない。

全部入りinitramfsを作るには

    dracut --no-hostonly initrd.img

とする。

入れるドライバを指定したい場合は--addで指定する。diskless用にnfsドライバを
入れたいときは

    dracut --add nfs initrd.img

とする。

Diskless用initramfsにはdisklessクライアントで使うEthernetドライバが必要となる。
initramfsを作るPCと違うNICを使っている場合は注意が必要で、全部入りinitramfsを
作ったほうが安全か?

3.10.0-957.10.1.el7.x86_64が最新カーネルのPCで

    dracut --no-hostonly initrd.img

として作った全部入りinitramfsとvmlinuz-3.10.0-957.10.1.el7.x86_64の組合せ
でdiskless clientを起動することができた。

## <a name="initramfs-not-in-centos7"> CentOSに入っていないドライバをinitrd.imgに入れる</a>

CentOS 7に入っていないドライバの例としてIntel 100Mbps NICのドライバ
e100を入れたinitrd.imgを作って、e100 NICが付いているPCをネットワーク
ブートしてみた。

e100ドライバはelrepoのkmod-e100パッケージに含まれている。
elrepoからパッケージをインストールする設定は
[ELRepo: Home Page](http://elrepo.org/tiki/tiki-index.php) に
書かれている。設定後、yum install kmod-e100でe100ドライバを
インストールした。e100パッケージを作ったカーネルバージョンと
kmod-e100をインストールしたカーネルのバージョン(3.10.0-957.10.1.el7.x86_64)
が違うようでrpm -qlで見ると

    /etc/depmod.d/kmod-e100.conf
    /lib/modules/3.10.0-862.el7.x86_64
    /lib/modules/3.10.0-862.el7.x86_64/extra
    /lib/modules/3.10.0-862.el7.x86_64/extra/e100
    /lib/modules/3.10.0-862.el7.x86_64/extra/e100/e100.ko
    /usr/share/doc/kmod-e100-3.5.24
    /usr/share/doc/kmod-e100-3.5.24/GPL-v2.0.txt

とファイルが配置された。/lib/modules/3.10.0-862.el7.x86_64/
には今回インストールしたe100ドライバの他にはなにもない。
使用中のカーネルバージョンモジュールの下にweak-updatesというディレクトリ
が作られ、下のようにシンボリックリンクが張ってあった:

    /lib/modules/3.10.0-957.10.1.el7.x86_64/weak-updates/e100/e100.ko ->
    /lib/modules/3.10.0-862.el7.x86_64/extra/e100/e100.ko

このあと

    root# dracut --no-hostonly initrd.img

でinitramfsを作成するとe100ドライバも含まれたinitramfsができた。
lsinitrd initrd.imgで見ると

    usr/lib/modules/3.10.0-862.el7.x86_64/extra/e100/e100.ko
    usr/lib/modules/3.10.0-957.10.1.el7.x86_64/weak-updates/e100/e100.ko ->
    ../../../3.10.0-862.el7.x86_64/extra/e100/e100.ko

のようになっていた。

e100が入ったinitrdでネットワークブートしてみると無事e100 NICが使える
ようになっていて、実際にIPアドレスを割り当て、ping、sshで通信が
できることを確認した。

## Homeの共有化

複数のdiskless clientがあって/homeを共有化したいときは
NFSサーバー側でexportしておいて、クライアントの/etc/fstabに
書いておけばよい。

    192.168.10.204:/home /home nfs defaults 0 0

## /etc/sysconfig/network-scripts/ifcfg-*

network-scripts/ifcfg-enp63sは次のようになっていた。
dracut initrdが作ったようだ。
このファイルはリブートするごとに作られる。
作られる理由については
[Network configuration ifcfg files are overwritten at boot and
contain a comment "Generated by dracut initrd"](https://access.redhat.com/solutions/3017441)
に書かれている(ログインしないと読めない)。

    # Generated by dracut initrd
    NAME="enp63s0"
    DEVICE="enp63s0"
    ONBOOT=yes
    NETBOOT=yes
    UUID="db3b8436-7dd7-4d42-8206-6f036dcedb5e"
    IPV6INIT=yes
    BOOTPROTO=none
    IPADDR="192.168.10.110"
    PREFIX="24"
    TYPE=Ethernet

## routing

上のようにして起動したシステムのルーティングテーブルは以下のように
なっている:

    # ip r
    192.168.10.0/24 dev enp63s0 proto kernel scope link src 192.168.10.110

## Linux起動後、staticではなくdhcpでIPアドレスをつける方法

Linux起動後もdhcpでIPアドレスを付ける場合はpxelinuxの設定
(/var/lib/tftpboot/pxelinux.cfg/{default,C0A80A6Eなど}でip=の部分をのぞき、

    default rhel7

    label rhel7
        kernel vmlinuz
        append initrd=initrd.img root=nfs:192.168.10.204:/home/diskless-root/192.168.10.110 (->)
        rw selinux=0 console=ttyS0,38400n8

と書く。さらにdiskless clientのroot filesystemの用意でNetworkManagerをインストール
しておくことが必要。

    # yum install @Base kernel dracut-network nfs-utils NetworkManager
      --installroot=/home/diskless-root/192.168.10.110 --releasever=/

## swap

ネットワークブートしてもディスクがあるなら普通にsdaなどとしてアクセスできるので
swapが必要ならswapのみのディスクを付けるというのが現実的解か?
その他zram, zswapなど圧縮してメモリ上に確保というのもあるようだ。

## /usrの分離

CentOS 7では@Baseその他若干のパッケージをいれたところで
以下のようにディスクを使用している:

    0       bin
    0       home
    0       lib
    0       lib64
    0       media
    0       mnt
    0       opt
    0       proc
    0       run
    0       sbin
    0       srv
    0       sys
    4       dev
    4       tmp
    11976   etc
    28508   root
    65880   boot
    405424  var
    906188  usr

/usrはマシンの設定ファイルなどはないので各diskless client間で
共有することができる。

/home/diskless-usrに/usr以下のファイルを全部コピーして
/etc/exportsでexportし、diskless client側の/etc/fstabに相当する
ファイルに

    192.168.10.204:/home/diskless-usr /usr nfs defaults 0 0

と書けばdiskless client側で/usrはnfs mountされたものが使える
ようになる。

## mount --bindの利用

Linuxではディレクトリをmountすることができる。

    mount --bind /0/dir-a /1/dir-b

dir-aとdir-bの中身は同一になる。さらに/1/dir-bをnfs exportすることも
できる。

dfコマンドではマウントしていることがわからない。findmntコマンドを
使う。dfに似せるにはfindmnt -Dとする:

    root@hspc00# findmnt -D
    SOURCE                 FSTYPE     SIZE   USED  AVAIL USE% TARGET
    devtmpfs               devtmpfs   7.3G      0   7.3G   0% /dev
    tmpfs                  tmpfs      7.3G      0   7.3G   0% /dev/shm
    tmpfs                  tmpfs      7.3G   768K   7.3G   0% /run
    tmpfs                  tmpfs      7.3G      0   7.3G   0% /sys/fs/cgroup
    /dev/sda3              xfs      913.1G    32G 881.1G   4% /
    /dev/sda1              xfs          2G 233.5M   1.8G  11% /boot
    tmpfs                  tmpfs      1.5G      0   1.5G   0% /run/user/5001
    /dev/sda3[/home/dir-a] xfs      913.1G    32G 881.1G   4% /home/dir-b

fstabに書くには

    /home/dir-a /home/dir-b none bind 0 0

と書く。3番目のフィールドはfilesystem typeで、mount --bindする
場合はnoneでよい。

この機能を使うと/usrの共有が楽になるかもしれない。

## <a name="var-part-tmpfs">/varパーティションをtmpfsに</a>

/varパーティションをtmpfs(メモリ上のファイルシステム)に作るには
/etc/fstabに次の行を追加する:

    tmpfs /var tmpfs rw,size=64m 0 0

size=でパーティションサイズを指定できる。メモリ上のファイルシステム
なので再起動すると消える。

/var/log, /var/cache, /var/libなどはsystemd-tmpfiles-setup.service
で自動で作られる。

CentOS 7では/var/empty/sshd/ディレクトリが作られないので(CentOS 8では
作られる)、/varをtmpfsにするとsshdが起動できない。
/etc/tmpfiles.d/openssh.confを次の内容で書いておくと起動時に
systemd-tmpfiles-setup.serviceを通じて作られる:

    d /var/empty/sshd 711 root root -

openssh.confをセットした状態で/varには次のようなディレクトリが
作られていた(LANG=C tree -adFの出力):

    /var
    |-- cache
    |-- empty
    |   `-- sshd
    |-- lib
    |   |-- NetworkManager
    |   |-- dhclient
    |   |-- machines
    |   `-- systemd
    |       `-- coredump
    |-- lock -> ../run/lock
    |-- log
    |   `-- tuned
    |-- run -> ../run
    |-- spool
    |   `-- cron
    `-- tmp

/varパーティション全体ではなく/var/log/だけtmpfsにするには/etc/fstabに

    tmpfs /var/log tmpfs rw,size=64m 0 0

と書く。起動後の/var/logは

    /var/log:
    |-- boot.log
    |-- btmp
    |-- cron
    |-- dmesg
    |-- firewalld
    |-- maillog
    |-- messages
    |-- secure
    |-- tuned
    |   `-- tuned.log
    |-- wtmp
    `-- yum.log

というファイル、ディレクトリができている。tunedディレクトリは
/usr/lib/tmpfiles.d/tuned.conf設定ファイルで作られる。

## <a name="ssh_keys-gid">/etc/groupのssh_keysグループ番号について</a>

/etc/ssh/*keyの所有者、グループ、パーミッションは以下のように
なっている:

    -rw-r--r--  1 root root     moduli
    -rw-r--r--  1 root root     ssh_config
    -rw-r-----. 1 root ssh_keys ssh_host_ecdsa_key
    -rw-r--r--. 1 root root     ssh_host_ecdsa_key.pub
    -rw-r-----. 1 root ssh_keys ssh_host_ed25519_key
    -rw-r--r--. 1 root root     ssh_host_ed25519_key.pub
    -rw-r-----. 1 root ssh_keys ssh_host_rsa_key
    -rw-r--r--. 1 root root     ssh_host_rsa_key.pub
    -rw-------  1 root root     sshd_config

*keyのグループがssh_keysになっているが、gidはインストールに
決まるようで選択した"Software Environment" (minimal, GNOME Desktop,
Creative WorkStationなど)が違うと番号が違っている。
他のホストから/etc/groupを持ってくるとssh_keysグループの番号が
違っていて、*keyの所有グループがssh_keys以外のものとなり、sshdが
起動しなくなる。
## 不要なサービスを起動しないようにする

上のように/home/diskless-root/以下にクライアント用ファイルを置く
場合はchrootして不要なサービスを停止させることができる。

    # chroot /home/diskless-root/192.168.10.110 /bin/bash
    # systemctl disable cups
    Removed /etc/systemd/system/multi-user.target.wants/cups.service.
    Removed /etc/systemd/system/multi-user.target.wants/cups.path.
    Removed /etc/systemd/system/sockets.target.wants/cups.socket.
    Removed /etc/systemd/system/printer.target.wants/cups.service.

上のcupsのように複数のunitを削除することがあるので
/home/diskless/192.168.10.110/etc/systemd/system/multi-user.target.wants/
以下のシンボリックリンクをひとつづつ消さないほうがよいかと思う。

chrootする方法の場合はdbusが動いていないのでsystemctl statusは失敗する。
systemctl list-unit-filesはできる。

## NFSとLinux capabilities

ネットワークブートとは直接は関係しないが、ネットワーク
ブートで使うNFSの話とLinux capabilityの話。

Linuxにはcapabilityという機能があり、たとえば従来は
rootにsetuidしないと動作しなかったpingプログラムが
rootにsetuidされていなくても一般ユーザーで動作する
ようになっている:

    % ls -l /usr/bin/ping
    -rwxr-xr-x. 1 root root 66176 Aug  3  2017 /usr/bin/ping*
    % getcap /usr/bin/ping
    /usr/bin/ping = cap_net_admin,cap_net_raw+p

NFS v4ではlinux capabilityがサポートされていないので
NFSクライアント側で動作しないプログラム(たとえばping)
がでてくる。https://access.redhat.com/solutions/2117321 参照。

yum installするとインストールされるファイルにcapabilityをセットする
ものがある(例: wiresharkパッケージの/usr/sbin/dumpcapでは
cap_set_fileがセットされる)。このようなパッケージをNFS client側で
yum installするとcapabilityがセットできなくてyum installが
失敗する。
