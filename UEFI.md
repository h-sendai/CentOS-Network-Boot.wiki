# UEFI PCのネットワークブート

UEFI PCではpxelinux.0を使ったPXE Bootは使えない。
かわりにgrubのbootx64.efi、grubx64.efiを使う。
grubx64.efiをロード後はgrub.cfgが必要になる。

## 検証環境の用意

UEFI PCのネットワークブート検証用にkvmを使ってやってみた。

CentOS 8ではedk2-ovmfパッケージをいれればvirt-managerで新規kvmマシン
作成時にUEFIを選ぶことができるようになるものの、手元の環境では
kvmマシンにCentOS 8をセットすることができなかった(まず手始めに
ディスクありkvmマシンを作り、普通にインストール用ISOイメージから起動
しようとしたんだが起動しなかった)。

かわりにArch Linux PCにkvm環境を入れて試してみた。
-    https://wiki.archlinux.jp/index.php/KVM
-    https://wiki.archlinux.jp/index.php/QEMU
を見てパッケージをセット:

    pacman -S libvirt
    pacman -S ebtables dnsmasq
    pacman -S openbsd-netcat
    pacman -S virt-manager virt-viewer
    pacman -S xterm xorg-xauth
    pacman -S qemu
    systemctl enable libvirtd.service
    pacman -S ovmf

これでvirt-managerを起動し、新規セットアップするときの最後の
"Custom before install"にチェックを入れOverviewのFirmwareで
UEFIを選択するとUEFIマシンができる。

CentOS 8のインストール用ISOイメージを使ってストレージありの
UEFI kvmマシンにインストールすることができた。

## ブートサーバー側の設定

virsh net-edit defaultでdefaultのNATネットワーク設定を
編集する。

    <network>
      <name>default</name>
      <uuid>XXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX</uuid>
      <forward mode='nat'>
        <nat>
          <port start='1024' end='65535'/>
        </nat>
      </forward>
      <bridge name='virbr0' stp='on' delay='0'/>
      <mac address='52:54:00:BE:EF:C0'/>
      <ip address='192.168.122.1' netmask='255.255.255.0'>
        <tftp root='/tftpboot'/> (この行を追加)
        <dhcp>
          <range start='192.168.122.2' end='192.168.122.254'/>
          <bootp file='bootx64.efi'/> (この行を追加)
        </dhcp>
      </ip>
    </network>

/tftpbootディレクトリを作りファイルをおく。まず既存CentOS 8 UEFIマシンにある

- /boot/efi/EFI/BOOT/BOOTX64.EFI
- /boot/efi/EFI/centos/grubx64.efi

をおく。

続けてgrub.cfgを以下の内容で作る:

    set timeout=60
    menuentry 'RHEL 8' {
        linuxefi vmlinuz ip=dhcp
        initrdefi initrd.img
    }

続いてvmlinuzとinitrd.imgを持ってくる。今回は
http://ftp.riken.jp/Linux/centos/8.1.1911/BaseOS/x86_64/os/images/pxeboot/
にあるものをもってきた。

これでサーバー側設定は終了。

## KVM Guestマシンの作成

virt-managerから新規作成する。インストール方法
"Choose how you would like to install the operating system"のところで
Network Boot (PXE)を選択する。

あとは起動するとbootx64.efi、grubx64.efi、grub.cfg、vmlinuz, initrd.img
の順でtftpを使ってファイルがダウンロードされCentOS 8が起動する。
rootファイルシステムを指定していないので起動途中で止まる。

tftpの様子はjournalctlでわかる: ログの抜粋

    Mar 10 10:12:08 systemd-udevd[998]: Using default interface naming scheme 'v243'.
    Mar 10 10:12:08 kernel: virbr0: port 2(vnet0) entered blocking state
    Mar 10 10:12:08 kernel: virbr0: port 2(vnet0) entered disabled state
    Mar 10 10:12:08 kernel: device vnet0 entered promiscuous mode
    Mar 10 10:12:08 kernel: virbr0: port 2(vnet0) entered blocking state
    Mar 10 10:12:08 kernel: virbr0: port 2(vnet0) entered listening state
    Mar 10 10:12:08 systemd-udevd[998]: ethtool: autonegotiation is unset or enabled, the speed and duplex are not writable.
    Mar 10 10:12:08 systemd-machined[332]: New machine qemu-2-centos8-uefi-netboot.
    Mar 10 10:12:08 systemd[1]: Started Virtual Machine qemu-2-centos8-uefi-netboot.
    Mar 10 10:12:10 kernel: virbr0: port 2(vnet0) entered learning state
    Mar 10 10:12:13 kernel: virbr0: port 2(vnet0) entered forwarding state
    Mar 10 10:12:13 kernel: virbr0: topology change detected, propagating
    Mar 10 10:12:13 dnsmasq-dhcp[667]: DHCPDISCOVER(virbr0) 52:54:00:b8:c8:03
    Mar 10 10:12:13 dnsmasq-dhcp[667]: DHCPOFFER(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:12:17 dnsmasq-dhcp[667]: DHCPREQUEST(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:12:17 dnsmasq-dhcp[667]: DHCPACK(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:12:17 dnsmasq-tftp[667]: error 8 User aborted the transfer received from 192.168.122.77
    Mar 10 10:12:17 dnsmasq-tftp[667]: failed sending /tftpboot/bootx64.efi to 192.168.122.77
    Mar 10 10:12:17 dnsmasq-tftp[667]: sent /tftpboot/bootx64.efi to 192.168.122.77
    Mar 10 10:12:17 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:17 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:17 dnsmasq-tftp[667]: sent /tftpboot/grubx64.efi to 192.168.122.77
    Mar 10 10:12:17 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:17 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-01-52-54-00-b8-c8-03 not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A87A4D not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A87A4 not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A87A not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A87 not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A8 not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0A not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C0 not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/grub.cfg-C not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: sent /tftpboot/grub.cfg to 192.168.122.77
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/EFI/centos/x86_64-efi/command.lst not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/EFI/centos/x86_64-efi/fs.lst not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/EFI/centos/x86_64-efi/crypto.lst not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: file /tftpboot/EFI/centos/x86_64-efi/terminal.lst not found
    Mar 10 10:12:17 dnsmasq-tftp[667]: sent /tftpboot/grub.cfg to 192.168.122.77
    Mar 10 10:12:17 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:17 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:17 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:17 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:22 dnsmasq-tftp[667]: sent /tftpboot/vmlinuz to 192.168.122.77
    Mar 10 10:12:22 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:22 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:27 dnsmasq-tftp[667]: sent /tftpboot/initrd.img to 192.168.122.77
    Mar 10 10:12:27 dnsmasq-script[667]: Unsupported action: tftp
    Mar 10 10:12:27 dnsmasq[667]: script process exited with status 1
    Mar 10 10:12:50 dnsmasq-dhcp[667]: DHCPDISCOVER(virbr0) 52:54:00:b8:c8:03
    Mar 10 10:12:50 dnsmasq-dhcp[667]: DHCPOFFER(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:12:50 dnsmasq-dhcp[667]: DHCPREQUEST(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:12:50 dnsmasq-dhcp[667]: DHCPACK(virbr0) 192.168.122.77 52:54:00:b8:c8:03
    Mar 10 10:13:44 kernel: virbr0: port 2(vnet0) entered disabled state
    Mar 10 10:13:44 kernel: device vnet0 left promiscuous mode
    Mar 10 10:13:44 kernel: virbr0: port 2(vnet0) entered disabled state
    Mar 10 10:13:44 systemd[1]: machine-qemu\x2d2\x2dcentos8\x2duefi\x2dnetboot.scope: Succeeded.
    Mar 10 10:13:44 systemd-machined[332]: Machine qemu-2-centos8-uefi-netboot terminated.


