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

## 具体的な例

/nfs-masterディレクトリ以下にディスクレスクライアントのrootfsとなる
パッケージ(@Base、kernel、dracut-network、nfs-utils)を
yumでセットするシェルスクリプトsetup-nfs-masterを作った
(実質的には1行のコマンドだが記録に残すためにシェルスクリプトに
してある)。
/nfs-masterというディレクトリは決め打ちになっているので必要なら書き換えて
利用する。

次にsetup-diskless-clientシェルスクリプトを使ってディスクレスクライアントのrootfsを
作る。ディレクトリは

    /nfs/192.168.10.110/bin
                       /usr
                        : (以下略)
        /192.168.10.111/bin
                       /usr
                        : (以下略)

としてある。IPアドレスはip_listに書いておく。
/nfsで実行することを想定してある。
setup-diskless-clientは以下の動作を行う:

- /dev, etcなど必要なディレクトリを作る 
- 最近は/bin、/sbin、/lib、/lib64は/usrの同名ディレクトリへの
シンボリックリンクになっているのでシンボリックリンクを作成する(以上ディレクトリ作成とシンボリックリンク作成をするシェルスクリプトをソースのほうにcreate-root-dirsとしておいた)
- /usrは/nfs-masterでセットした/usrをbind mountする。
- /nfs-masterから/etc、/varをrsyncでコピーする

fstabは

    /usr /nfs/192.168.10.110/usr bind bind 0 0
    /usr /nfs/192.168.10.111/usr bind bind 0 0

などと書く。
サーバー側/etc/exportsは

    /nfs                    192.168.10.0/24(rw,no_root_squash,nohide)
    /nfs/192.168.10.110/usr 192.168.10.0/24(rw,no_root_squash,nohide)

と書いてsystemctl start nfs-serverする。

## Todo

- /homeの扱い。NFSサーバー側/homeをexportsに書いて、ディスクレスクライアントで
/etc/fstabに書くか。bind mountを使うと/etc/exportsに書いておくとディスクレス
クライアントでmountするのはひとつですむのでらくか?
- ディスクレスクライアント用/usr/localはNFSサーバー側で/nfs-master/usr/local
にあるが、RPMパッケージが無く、手で/usr/localにいれるときに
/nfs-master/usr/localにもいれる必要がでてくる。/usr/localを
mount --bind /usr/local /nfs-master/usr/localとかか?
2重にbind mountできるのか?


