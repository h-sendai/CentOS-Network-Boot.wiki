# VirtualBoxでテストする

VirtualBoxでもテスト可能だ。

設定 -> ネットワーク -> 「内部ネットワーク」 を選ぶ。内部ネットワークはVirtualBox Guest間でのみ通信可能になる
ネットワーク。VirtualBoxのDHCPは動いていないのでdisklessのテストにはちょうどよい。