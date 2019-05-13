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
## <a name="redhat-document">Red Hat Document</a>

- [Red Hat Storage Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [Chapter 24 Setting up a Remote Diskless System](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems)
- [同日本語訳 ストレージ管理ガイド](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/index) [第23章 リモートディスクレスシステムの設定](https://access.redhat.com/documentation/ja-jp/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disklesssystems) 英語と日本語とで章番号が違うが。

その他

- [Diskless Installation of CentOS 7 (pdf)](http://www.iram.fr/~blanchet/tutorials/diskless-centos-7.pdf)
- [PXE Boot: サーバーの設定](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=1)
- [PXE Boot: ディスクレスクライアント](https://www.server-world.info/query?os=CentOS_7&p=pxe&f=4)

## <a name="operating-principle">ネットワークブート動作原理</a>

- NICのfirmwareに入っているIntel PXE (Pre eXecution Environment)を
  使ってブートローダ(pxelinux.0)をロードする
- pxelinux.0がlinux kernelおよびinitramfsをメモリにロードする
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

lease-timeを極端に短め(3分)にして不具合がないかどうかあぶりだす設定に
しておく。実運用なら86400秒(1日)以上の長めがよい。

MACアドレスを使って固定IPアドレスをわりあてる。

192.168.10.110 - 192.168.10.120はMACアドレスが不明なPCでも
ブート可能なように割り当てた。

filenameは今後RasPiのネットワークブートの設定を入れられるように
hostブロックに入れた。

option host-nameの値はネットワークブートしたときに自動的にホスト名と
して割り当てられる(hostnameコマンドで表示されるホスト名となる)。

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

### NFS rootの準備

/home/diskless-root/以下をnfsrootとなるようにした。
/home/diskless-root/192.168.10.110/を192.168.10.110用rootとする。

    # mkdir /home/diskless-root/192.168.10.110
    # yum install @Base kernel dracut-network nfs-utils
      --installroot=/home/diskless-root/192.168.10.110 --releasever=/

(註: Linux起動後もdhcpでアドレスを取得し、ときどきrenewalするなら
NetworkManagerを入れておく。
この解説文書では「構成モデル」で書いたように固定IPアドレスを割り当てるので
NetworkManagerは必要ない。固定IPアドレスを割り当てる方法については
下のip=カーネルコマンドラインを見よ)。

セットアップ後、パッケージをインストールする、アップデートするときは同様に
--installroot、--releaseverを指定する:

    # yum install package_name --installroot=/home/diskless-root/192.168.10.110 --releasever=/
    # yum update --installroot=/home/diskless-root/192.168.10.110 --releasever=/

ディスクレスクライアント側のrootパスワードを付けるにはchrootして

    # chroot /home/diskless-root/192.168.10.110 /bin/bash
    # passwd

のようにする。一般ユーザーの設定もchrootするとできる。

サーバーのNFS exportsの設定は/etc/exportsに書く。

    /home/diskless-root 192.168.10.0/24(rw,no_root_squash)
    # /home/diskless-home 192.168.10.0/24(rw,no_root_squash)

diskless clientを複数個、起動するときで/homeを共有化する場合は
/etc/exportsファイルに追加しておく。クライアント側はふつうに
/etc/fstabにかいておけばよい。

nfsサーバーの起動

    # systemctl enable nfs-server
    # systemctl start nfs-server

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

# disklessクライアント側dhclientのコマンド

ps コマンドでみると次のようになっている:

    PID TTY      STAT   TIME COMMAND
    3788 ?        S      0:00 /sbin/dhclient -d -q -sf /usr/libexec/nm-dhcp-helper -pf
    /var/run/dhclient-enp63s0.pid -lf /var/lib/NetworkManager/
    dhclient-f1db6d45-aa4e-44d1-aa63-24fa69ae9d5a-enp63s0.lease
    -cf /var/lib/NetworkManager/dhclient-enp63s0.conf enp63s0
    (長いので途中で折り返し)

# dhclientのログ

テスト用にサーバー側default-lease-time 180、max-lease-time 180とした
ときのdiskless client側dhclientのログ(journalctl --since=today | grep dhclient):

    Apr 26 12:48:08 localhost dhclient[1838]: DHCPDISCOVER on enp63s0 to 255.255.255.255 port 67 interval 5 (xid=0x3fd2ca28)
    Apr 26 12:48:08 localhost dhclient[1838]: DHCPREQUEST on enp63s0 to 255.255.255.255 port 67 (xid=0x3fd2ca28)
    Apr 26 12:48:08 localhost dhclient[1838]: DHCPOFFER from 192.168.10.204
    Apr 26 12:48:08 localhost dhclient[1838]: DHCPACK from 192.168.10.204 (xid=0x3fd2ca28)
    Apr 26 12:48:10 localhost dhclient[1838]: bound to 192.168.10.110 -- renewal in 71 seconds.
    Apr 26 12:48:17 localhost.localdomain NetworkManager[3648]: <info>  [1556282897.8181] dhcp-init: Using DHCP client 'dhclient'
    Apr 26 12:48:18 localhost.localdomain NetworkManager[3648]: <info>  [1556282898.4392] dhcp4 (enp63s0): dhclient started with pid 3788
    Apr 26 12:48:18 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 255.255.255.255 port 67 (xid=0x693cc60c)
    Apr 26 12:48:18 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:48:18 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 87 seconds.
    Apr 26 12:49:45 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 192.168.10.204 port 67 (xid=0x693cc60c)
    Apr 26 12:49:46 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:49:46 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 89 seconds.
    Apr 26 12:51:15 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 192.168.10.204 port 67 (xid=0x693cc60c)
    Apr 26 12:51:15 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:51:15 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 92 seconds.
    Apr 26 12:52:47 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 192.168.10.204 port 67 (xid=0x693cc60c)
    Apr 26 12:52:47 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:52:47 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 88 seconds.
    Apr 26 12:54:15 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 192.168.10.204 port 67 (xid=0x693cc60c)
    Apr 26 12:54:15 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:54:15 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 86 seconds.
    Apr 26 12:55:41 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 to 192.168.10.204 port 67 (xid=0x693cc60c)
    Apr 26 12:55:41 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10.204 (xid=0x693cc60c)
    Apr 26 12:55:41 localhost.localdomain dhclient[3788]: bound to 192.168.10.110 -- renewal in 84 seconds.

# pstreeの出力

    systemd-+-NetworkManager-+-dhclient
            |                `-2*[{NetworkManager}]
            |-abrt-dbus---2*[{abrt-dbus}]
            |-abrt-watch-log
            |-abrtd
            |-atd
            |-chronyd
            |-crond
            |-dbus-daemon
            |-gssproxy---5*[{gssproxy}]
            |-2*[login---bash]
            |-lsmd
            |-lvmetad
            |-polkitd---6*[{polkitd}]
            |-rngd
            |-rpcbind
            |-smartd
            |-sshd---sshd---bash---pstree
            |-systemd-journal
            |-systemd-logind
            `-systemd-udevd

# systemctl status NetworkManagerの出力

    -bash-4.2# systemctl status NetworkManager
    ● NetworkManager.service - Network Manager
       Loaded: loaded (/usr/lib/systemd/system/NetworkManager.service; enabled; vendor preset: enabled)
       Active: active (running) since Fri 2019-04-26 12:48:17 UTC; 2h 36min ago
         Docs: man:NetworkManager(8)
     Main PID: 3648 (NetworkManager)
       CGroup: /system.slice/NetworkManager.service
               ├─3648 /usr/sbin/NetworkManager --no-daemon
               └─3788 /sbin/dhclient -d -q -sf /usr/libexec/nm-dhcp-helper -pf /v...
    
    Apr 26 15:23:14 localhost.localdomain NetworkManager[3648]: <info>  [15562921...
    Apr 26 15:23:14 localhost.localdomain NetworkManager[3648]: <info>  [15562921...
    Apr 26 15:23:14 localhost.localdomain dhclient[3788]: bound to 192.168.10.110...
    Apr 26 15:24:24 localhost.localdomain dhclient[3788]: DHCPREQUEST on enp63s0 ...
    Apr 26 15:24:24 localhost.localdomain dhclient[3788]: DHCPACK from 192.168.10...
    Apr 26 15:24:24 localhost.localdomain NetworkManager[3648]: <info>  [15562922...
    Apr 26 15:24:24 localhost.localdomain NetworkManager[3648]: <info>  [15562922...
    Apr 26 15:24:24 localhost.localdomain NetworkManager[3648]: <info>  [15562922...
    Apr 26 15:24:24 localhost.localdomain NetworkManager[3648]: <info>  [15562922...
    Apr 26 15:24:24 localhost.localdomain dhclient[3788]: bound to 192.168.10.110...
    Hint: Some lines were ellipsized, use -l to show in full.


# static IP address

以上の方法だと、dhcpのleaseが切れるまえにDHCPREQUESTをだして
IPアドレスを更新するようになる。
固定IPアドレスにするにはpxelinuxの設定ファイル
(/var/lib/tftpboot/pxelinux.cfg/C0A80A6Eなど)で指定する
カーネルコマンドラインにip=を追加する。
指定するパラメータはman dracut.cmdlineを見るとかいてある:

    ip=<client-IP>:[<peer>]:<gateway-IP>:<netmask>:<client_hostname>:<interface>:{none|off|dhcp|on|any|dhcp6|auto6|ibft}

peer, gateway-IPは必要ない場合は指定しなくてよい。
dhcpを使わない場合は最後に none を指定する(autoconfigurationなしの意味)。

例: 192.168.10.110/24をenp63s0に付ける場合

    ip=192.168.10.110:::24:diskless00:enp63s0:none

pxelinux.cfg/C0A80A6E全体は次のようになる。長くなるので(->)で折り返しているが
実際は1行で書く:

    default rhel7
    label rhel7
        kernel vmlinuz
        append initrd=initrd.img root=nfs:192.168.10.204:/home/diskless-root/192.168.10.110 (->)
        rw selinux=0 console=ttyS0,38400n8 ip=192.168.10.110:::24:diskless00:enp63s0:none
        serial 0 38400

最後のserial 0 38400はpxelinux.0の出力をシリアルに出すコマンドで、
0はttyS0 (com1)を表す。38400は38400bpsで出力するように指定している
もの。ただしあまり出力はされず、vmlinuzとinitramfsのダウンロード状況
を示す ... がプログレスバー風に表示されるのみである。

これでできる/etc/sysconfig/network-scripts/ifcfg-NICは次のとおり:

    # Generated by dracut initrd
    NAME="enp63s0"
    DEVICE="enp63s0"
    ONBOOT=yes
    NETBOOT=yes
    UUID="08f3da0f-daae-4d64-9355-76c8209f100b"
    IPV6INIT=yes
    BOOTPROTO=none
    IPADDR="192.168.10.110"
    PREFIX="24"
    TYPE=Ethernet

ip aコマンドで見ると、次のようにvalid_lft、perferred_lftがともに
foreverになっているのでこれでよいはず。

    2: enp63s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:1c:c4:a1:f4:e4 brd ff:ff:ff:ff:ff:ff
    inet 192.168.10.110/24 brd 192.168.10.255 scope global enp63s0
       valid_lft forever preferred_lft forever

宿題: ip rでroutingを見ると

    192.168.10.0/24 dev enp63s0 proto kernel scope link src 192.168.10.110
    192.168.10.0/24 dev enp63s0 proto kernel scope link src 192.168.10.110 metric 100

のように2行でてくるがこれでいいのか?

# swap

ネットワークブートしてもディスクがあるなら普通にsdaなどとしてアクセスできるので
swapが必要ならswapのみのディスクを付けるというのが現実的解か?
その他zram, zswapなど圧縮してメモリ上に確保というのもあるようだ。

# /usrの分離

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

# mount --bindの利用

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
そういえば手動でIPアドレスの設定ができるかどうか試そうと思って
NetworkManager-tui (nmtuiが入っている) をdiskless client側で
入れた気がする(あとで確認する)。このときNetworkManagerが
入ったか。

diskless client側でNetworkManagerが使えるようになっていないと
dhclientが走らず、dhcp leaseが切れたところで、re-leaseできずに
通信ができなくなるようだ。

    # yum install @Base kernel dracut-network nfs-utils

ではNetworkManagerがインストールされないのでNetworkManagerパッケージ
も入れる必要がある。
DHCPでとったIPアドレスのリースが切れるまでの時間はip aコマンドの

    valid_lft 124sec preferred_lft 124sec

の行でわかる。
ip-address(1)にリースが切れたらどうなるか書いてある:

    valid_lft LFT
    the valid lifetime of this address; see section 5.5.4 of RFC 4862. When it
    expires, the address is removed by the kernel.  Defaults to forever.

DHCPでIPアドレスをとったときには、foreverとはならないので、リースが切れたら
IPアドレスが削除されるようだ。

起動中に
[FAILED] Failed to start LSB: Bring up/down networking.
See 'systemctl status network.service' for details.
とでる。systemctl -l status network.serviceで次のようにでる。
NetworkManagerが起動しているからsystemctl disable network.serviceで
いいのか?

    -bash-4.2# systemctl -l status network.service
    ● network.service - LSB: Bring up/down networking
       Loaded: loaded (/etc/rc.d/init.d/network; bad; vendor preset: disabled)
       Active: failed (Result: exit-code) since Tue 2019-05-07 12:59:05 JST; 5min ago
         Docs: man:systemd-sysv-generator(8)
      Process: 3802 ExecStart=/etc/rc.d/init.d/network start (code=exited, status=6)
    
    May 07 12:59:05 diskless00 systemd[1]: Starting LSB: Bring up/down networking...
    May 07 12:59:05 diskless00 systemd[1]: network.service: control process exited, code=exited status=6
    May 07 12:59:05 diskless00 systemd[1]: Failed to start LSB: Bring up/down networking.
    May 07 12:59:05 diskless00 systemd[1]: Unit network.service entered failed state.
    May 07 12:59:05 diskless00 systemd[1]: network.service failed.
