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

/nfs-masterディレクトリ以下にディスクレスクライアントのrootfsの雛型となる
ファイル群をyumでセットする。プログラムとしてsetup-nfs-masterを置いた。
/nfs-masterというディレクトリは決め打ちになっているので必要なら書き換えて
利用する。

次にsetup-diskless-clientを使ってディスクレスクライアントのrootfsを
作る。ディレクトリは

    /nfs/192.168.10.110/bin
                       /usr
                        : (以下略)
        /192.168.10.111/bin
                       /usr
                        : (以下略)

としてある。IPアドレスはip_listに書いておく。
実行ディレクトリは上のディレクトリ構成だと/nfsで実行する。

必要なディレクトリを作り、最近は/binは/bin -> /usr/binという
シンボリックリンクになっているので他にもあるそのようなシンボリック
リンクを作成する。

/usrは/nfs-masterでセットした/usrをbind mountする。
/etcのコピーはrsyncで行う。
/varのコピーはtarで行う。
(理由)rsyncでは上位ディレクトリ方向へのシンボリックリンクが
デフォルトでは作れなく、/var/run -> /runのシンボリックリンクが作れず
ディスクレスブートに失敗するから。と思ったんだが再現しなくなった。
なにか他に間違いがあったかも。rsync -a /nfs-master/var/ var/でも
いいようだ。あとでまた確認しよう。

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


