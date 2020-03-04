# ISC DHCPのかわりにdnsmsaqを使う

Raspberry Piをネットワークブートするさいに
DHCPサーバーとしてdnsmasqを使えばネットワークブートは可能であったが
DHCPサーバーとしてISC DHCPを使うと
一部ブートしないなどの挙動があった[参照](https://github.com/h-sendai/RaspberryPi/wiki/NetworkBoot-using-ISC-DHCPD)。

PCとRaspberry Piの両方をネットワークブートするという構成にする場合、
DHCPサーバーとしてISC DHCPとdnsmasqは同時には稼働できないのでどちらかを
選択する必要がある。上記Raspberry Piのネットワークブートを考えた場合、
PCもdnsmasqを使ってネットワークブートできるようにする必要がある。

ここではdnsmasqを使ってPCおよびRaspberry Piをネットワークブートする
方法を検討する。

## dnsmasqの準備と設定

CentOS 8でdnsmasqをインストールする:

    yum install dnsmasq

設定ファイルは/etc/dnsmasq.confおよび/etc/dnsmasq.d/ディレクトリ以下に
おいた*.confファイルになる。/etc/dnsmasq.d/networkboot.confに以下のように
書く。

    port=0
    bogus-priv
    interface=exp0
    dhcp-range=192.168.10.100,192.168.10.150,255.255.255.0,12h
    pxe-service=X86PC,"PXE",/centos8/pxelinux/pxelinux.0
    pxe-service=0,"Raspberry Pi Boot"
    pxe-prompt="MyPrompt",5
    enable-tftp
    tftp-root=/var/tftpboot
    log-dhcp

Raspberry Piのネットワークブートと比べて増えたのは

    pxe-service=X86PC,"PXE",/centos8/pxelinux/pxelinux.0
    pxe-prompt="MyPrompt",5

の2行である。pxe-prompt=を設定しないとPCをネットワークブートする
ときにモニターに

    PXE
    Raspberry Pi Boot

と表示されどちらかを選択するようになる。pxe-prompt="MyPrompt",5の5は
タイムアウトまでの時間で、これを設定すると

    MyPrompt(5)
    MyPrompt(4)
    MyPrompt(3)
    MyPrompt(2)
    MyPrompt(1)

とカウントダウンが表示されるようになる。

## CentOS 8 PXE bootファイルの準備

tftpbootディレクトリはdnsmasq.d/networkboot.confの設定で
/var/tftpboot/と設定しているのでこの下にpxeブート用の
ファイルを置く。pxe-serviceで指定した/centos8/pxelinux/pxelinux.0は
/var/tftpboot/ディレクトリからの相対パスになる。
ディレクトリを以下のように作る。

    /var/tftpboot
    /var/tftpboot/centos8
    /var/tftpboot/centos8/pxelinux
    /var/tftpboot/centos8/pxelinux/pxelinux.cfg

ファイルもいっしょに書くと

    /var/tftpboot/
    /var/tftpboot/pxelinux.0 (ファイル)
    /var/tftpboot/centos8
    /var/tftpboot/centos8/pxelinux
    /var/tftpboot/centos8/pxelinux/cat.c32
    /var/tftpboot/centos8/pxelinux/chain.c32
    /var/tftpboot/centos8/pxelinux/cmd.c32
    :
    /var/tftpboot/centos8/pxelinux/pxelinux.cfg
    /var/tftpboot/centos8/pxelinux/pxelinux.cfg/default
    /var/tftpboot/centos8/pxelinux/initrd.img
    /var/tftpboot/centos8/pxelinux/vmlinuz

という配置になる。pxelinux.0などはsyslinux-tftpbootパッケージに
入っている。

    yum install yum-utils
    yumdownload syslinux-tftpboot
    rpm2cpio syslinux-tftpboot-6.0X-Y.el8.noarch.rpm | cpio -id
    tftpbootディレクトリができ
    cat.c32
    chain.c32
    :
    pxelinux.0
    :
    zzjson.c32
    というファイルが入っている。これらを全部/var/tftpboot/centos8/pxelinux/へ
    コピーする
    cd tftpboot
    cp * /var/tftpboot/centos8/pxelinux/
    cp pxelinux.0 /var/tftpboot

pxelinux用設定ファイルを作る。場所は/var/tftpboot/centos8/pxelinux/pxelinux.cfg/
ディレクトリ以下。ファイル名はdefault

    default rhel8

    label rhel8
    kernel vmlinuz
    append initrd=initrd.img root=nfs:192.168.10.201:/home/diskless-root/192.168.10.30 ip=192.168.10.30:::24:diskless00:enp0s3:none rw selinux=0 console=tty0 console=ttyS0,38400n8

ここでは起動後は固定IPアドレス(192.168.10.30)を使うことにし、nfsrootを
提供するサーバーは192.168.10.201であるとした。ip=パラメーターの
enp0s3はNIC名、その後ろのnoneはDHCPを使わないことを示している。
またシリアルコンソールを使うようにconsole=tty0 console=ttyS0,38400n8を
指定した。

## rootファイルシステムの用意

rootファイルシステムのディレクトリを作り(ここでは/home/diskless-root/192.168.10.30/とした)、
パッケージをインストールする。

    mkdir /home/diskless-root/192.168.10.30
    yum -y groupinstall 'Minimal Install' --installroot=/home/diskless-root/192.168.10.30 --releasever=/
    yum -y install kernel dracut-network nfs-utils --installroot=/home/diskless-root/192.168.10.30 --releasever=/

dracutでinitramfsを作る(ISC DHCPサーバーを使ったときと同様)。

サーバー側でnfs-utilsパッケージを入れ、/etc/exportsを編集し
nfsサーバーを起動させる。

    yum install nfs-utils
    vi /etc/exports (中身は次の行)
    /home/diskless-root 192.168.33.0/24(rw,no_root_squash)
    systemctl start nfs-server
    systemctl enable nfs-server
    systemctl restart dnsmasq





