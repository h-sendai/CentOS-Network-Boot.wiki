# Initramfs 

ネットワークブートにはたぶん不要だが、外部ハードディスクなどの
ストレージ無しに、initramfs内で完結するシステムというのも
作ることができるようだ。

実機で実験するのは手間なのでqemuを使ってエミュレートすることを
考える。

## 参考URL

[Linuxカーネルのテスト実行とデバッグ (1) ：QEMU編](http://proc-cpuinfo.fixstars.com/2017/07/test-and-debug-linux-kernel-with-qemu/)

## qemuのインストール

CentOS 7でkvm環境を作れるようにしておくとqemu-kvmパッケージが入るが
このパッケージに含まれている/usr/libexec/qemu-kvmがコマンドとしても
使える。qemu-kvm --helpとするとヘルプがでる。Red Hatは、直接起動するのは
サポートしないというのがでてくるがとりあえずこれで試してみる。

    % /usr/libexec/qemu-kvm --version
    QEMU emulator version 1.5.3 (qemu-kvm-1.5.3-160.el7_6.2), Copyright (c) 2003-2008 Fabrice Bellard
    % /usr/libexec/qemu-kvm --help
    QEMU emulator version 1.5.3 (qemu-kvm-1.5.3-160.el7_6.2), Copyright (c) 2003-2008 Fabrice Bellard
    WARNING: Direct use of qemu-kvm from the command line is not supported by Red Hat.
    WARNING: Use libvirt as the stable management interface.
    WARNING: Some command line options listed here may not be available in future releases.

## Linux kernelの準備

[The Linux Kernel Archive](https://www.kernel.org/)から最新版を
持ってくる(試すだけなら最新版でなくてもよい)。
左側黄色い大きなボタン(?)のLatest stable kernelというのをクリック
するとダウンロードできる。CDNになっているようであっというまに
ダウンロードが完了する。
展開してcd linux-5.x.y; make defconfigしてmake menuconfigし、
loadable moduleを不可にしてmake -j $(nproc)する。
arch/x86/boot/bzImageができてこれを使う。

    mkdir somewhere/qemu
    cd qemu
    cp /path/to/bzImage .

## initramfsの用意

適当なディレクトリに以下のディレクトリを作りinitramfsの
rootとする。

    mkdir rootfs
    cd rootfs
    mkdir bin dev etc lib64 sbin usr
    ln -s lib64 lib

rootfsにinitシェルスクリプトを用意する:

    #!/bin/sh
    [ -d /dev ] || mkdir -m 0755 /dev
    [ -d /proc ] || mkdir -m 0755 /proc
    [ -d /sys ] || mkdir -m 0755 /sys
    echo "Mounting filesystems."
    mount -a
    mkdir /dev/pts
    mount /dev/pts
    exec /sbin/init

busyboxをダウンロードしてシンボリックリンクすることで各コマンドを
作る。busybox --listで使えるコマンド一覧が出てくるのでそれを
利用する:

    cd bin
    wget https://busybox.net/downloads/binaries/1.28.1-defconfig-multiarch/busybox-x86_64
    mv busybox-x86_64 busybox
    chmod +x busybox
    ./busybox --install . (コマンド最後に "." (dot)があります)

最後のbusybox --install . でカレントディレクトリに使えるbusyboxアプレット
のハードリンクが作られる(たとえばlsとかcatとか)。

デバイスファイルを作る:

    % sudo
    root# cd ../dev
    root# cp -rpdf /dev/{console,null,tty[1-4],ttyS0} .
    (もっと必要かもしれない)

cpio | gzip でinitramfsを作る:

    % cd ..
    % sudo
    root# find . | cpio --quiet -H newc -o | gzip > ../initrd.img

## qemuの起動

bzImageとinitrd.imgがあるディレクトリで以下のようにコマンドを
実行する。最後にリターンキーを叩くとシェルのプロンプトがでる。
いろいろエラーはでてくるがいちおうコマンドの投入はできる。

    /usr/libexec/qemu-kvm -m 256 -nographic -kernel bzImage \
    -append console=ttyS0 -initrd initrd.img

起動後poweroffとするとshutdownすることができる。
qemu側で停止させるにはCtrl-aのあとにxを押す。

上のように-m 256で256MBで起動して、dd if=/dev/zero of=fileでファイル
を作ると115367936 = 110.MB 書いたところでNo space left on deviceとなった。
-m 512だと236MBまで書けた。

    / # dd if=/dev/zero of=test.file bs=1024k
    dd: writing 'test.file': No space left on device
    238+0 records in
    236+1 records out
    247488512 bytes (236.0MB) copied, 0.153570 seconds, 1.5GB/s
    / # ls -lh test.file
    -rw-r--r--    1 0        0         236.0M May 27 07:09 test.file

起動にかかる時間は約1秒:

    [    0.714666] cfg80211: failed to load regulatory.db
    [    0.716174] Freeing unused kernel image memory: 1284K
    [    0.719266] Write protecting the kernel read-only data: 20480k
    [    0.720813] Freeing unused kernel image memory: 2008K
    [    0.722020] Freeing unused kernel image memory: 1372K
    [    0.723014] Run /init as init process
    [    0.898567] random: fast init done
    [    1.281823] input: ImExPS/2 Generic Explorer Mouse as /devices/platform/i8042/serio1/input/input3

## PCでのテスト

以下PCでのテスト。

qemuではなくてPCハードウェアでのテスト。
年代物HP xw4400 (tg3とe100のNICが付いている。メモリ3GB)をテストに
使用した。
pxebootを使ったネットワークブートでブートした。
pxelinuxの設定ファイルは次のとおり:

    default rhel7
    label rhel7
        kernel bzImage-5.1.5
        append initrd=initrd.img-5.1.5 console=ttyS0,38400n8

ビデオディスプレイのほうには最後に

    Decompressing Linux... Parsing ELF ... Performing relocations ... done.
    Booting the kernel.

と表示されてからなにもでなくなる(console=ttyS0を指定しているから)。
ttyS0のほうにはqemuと同様カーネルが起動する様子などがでる:

    [    7.444154] Freeing unused kernel image memory: 1284K
    [    7.463131] Write protecting the kernel read-only data: 20480k
    [    7.481709] Freeing unused kernel image memory: 2008K
    [    7.497594] Freeing unused kernel image memory: 1372K
    [    7.512709] Run /init as init process
    Mounting filesystems.
    can't run '/etc/init.d/rcS': No such file or directory
    Please press Enter to activate this console.
    \/ #
    / # [   16.666254] random: fast init done
    / #

make defconfigでLinux kernelの設定ファイルを作っていたので
tg3とe100のドライバが入っているため認識されていた:

    / # ip a
    1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
        link/ether 00:1c:c4:XX:XX:XX brd ff:ff:ff:ff:ff:ff
    3: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
        link/ether 00:90:27:XX:XX:XX brd ff:ff:ff:ff:ff:ff

ddでファイルを作るとPCに搭載されているメモリ3GBの半分 1.5 GBまで
ファイルを作ることができた:

    / # dd if=/dev/zero of=test.file
    dd: writing 'test.file': No space left on device
    3063785+0 records in
    3063784+0 records out
    1568657408 bytes (1.5GB) copied, 9.047723 seconds, 165.3MB/s
    / # ls -lh test.file
    -rw-r--r--    1 0        0           1.5G May 28 00:36 test.file

echo hello > /dev/tty0とするとビデオディスプレイのほうにhelloとでる。
pxelinuxの設定でkernel command lineをconsole=tty0 console=ttyS0,38400n8
とすると起動時のカーネルメッセージがビデオディスプレイのほうにもでるように
なった。

## Loginプロンプトを出す

ビデオディスプレイのほうにlogin:プロンプトを出す。
busyboxのソースコードのexamples/inittabを参考にrootfsとなるディレクトリ
(上の例ではrootfs)でetc/initabを作る:

    ::sysinit:/etc/init.d/rcS
    ::askfirst:-/bin/sh
    tty1::respawn:/sbin/getty 38400 tty1
    tty2::respawn:/sbin/getty 38400 tty2
    ::restart:/sbin/init
    ::ctrlaltdel:/sbin/reboot
    ::shutdown:/bin/umount -a -r
    ::shutdown:/sbin/swapoff -a

/etc/passwdを書く。とりあえずrootのパスワードは空にしておく:

    root::0:0:root:/root:/bin/sh

これでinitramfsを作ってカーネルコマンドラインは
console=tty0 console=ttyS0,38400n8でpxelinuxでブートする。
ビデオモニターにはlogin:プロンプトがでる。
rootと入力するとパスワードなしでログインできる。
ALT-F2を押すとtty2が開いてそちらにもlogin:プロンプトがでている。
ttyS0のシリアルの方は
Please press Enter to activate this console.
とでて、login:プロンプトはでない(予定どおり)。

(註) /dev/tty0というのは

[LinuxソースのDocumentation/admin-guide/devices.txt](https://www.kernel.org/doc/Documentation/admin-guide/devices.txt)
によると

    /dev/tty     Current TTY device
    /dev/tty0    Current virtual console
    /dev/console System console

となっている。ALT-F2を押してtty2に移動してecho hello > /dev/tty0とすると
いま開いているvirutal consoleに表示される。

## ネットワーク

起動時にはドライバが入っているおかげでNICの認識はされているが
loにすらIPアドレスが付いていない状態である。

    / # ip a
    1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN qlen 1000
        link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    2: eth0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN qlen 1000
        link/ether 00:1c:c4:XX:XX:XX brd ff:ff:ff:ff:ff:ff

ip linkコマンドでloをupさせるとloに自動的に127.0.0.1/8が付いた:

    ip link set dev lo up

eth0のEthernetのほうはlinkupさせてもIPアドレスはつかないので
手動で付けた:

    / # ip link set dev eth0 up
    [  110.519527] tg3 0000:3f:00.0 eth0: Link is up at 1000 Mbps, full duplex
    [  110.539378] tg3 0000:3f:00.0 eth0: Flow control is on for TX and on for RX
    [  110.560020] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
    / # ip a add 192.168.10.205/24 dev eth0
    / # ping 192.168.10.201
    返答がありOK
