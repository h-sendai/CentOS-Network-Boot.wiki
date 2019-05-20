# RootFSの検討

ディスクレスクライアントのためにNFSサーバー側で提供する
root filesystemを構成する方法を検討する。

## 利用可能な関連技術

Linuxではmount --bindでディレクトリをマウントすることが可能だ。

    mount --bind /home/orig /home/new

とすると/home/origのディレクトリ、ファイルが/home/newとして
アクセス可能になる。また/home/newにディレクトリ、ファイルを
作ると/home/orig側でもアクセス可能になる。マウント状態を
みるにはfindmntコマンドを使う。-Dオプションを使うとdfコマンド風の
出力になる。

    mount --bind /home/usr-master /home/root/usr

でマウントしたディレクトリをNFS exportするときに/etc/exportsを
以下のように書く:

    /home/root     192.168.10.0/24(rw,no_root_squash,nohide)
    /home/root/usr 192.168.10.0/24(rw,no_root_squash,nohide)

NFS mountする側では

    mount server-ip:/home/root /mnt

とすると/mnt/usr/内のファイルが見えるようになる。
これはNFSv4の機能なのでNFSv3しか使えないRaspberry Piディスクレス
クライアントでは使えない。

上記/etc/exportsの2行目がないと/mnt/usrは空のディレクトリになる。
