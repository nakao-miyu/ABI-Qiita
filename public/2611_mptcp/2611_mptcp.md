---
title: Linuxカーネル脆弱性の暫定対策でMPTCPを無効化したのでCassandraの影響を確認してみた
tags: 
  - 'Cassandra'
  - 'Linux' 
  - 'TCP'
  - 'security'
private: false
updated_at: ''
id: null
organization_url_name: abi-tech
slide: false
ignorePublish: false
---
## はじめに
最近は脆弱性対応に追われる日々を過ごしています:joy_cat:
先日、[LinuxカーネルのTCP関連脆弱性](https://ubuntu.com/security/CVE-2026-98432)への対応を行いました。

影響の受けるカーネルを使用していたため、修正パッチが公開されるまでの間、暫定対応を行う必要がありました。  
CassandraサーバでもLinuxカーネルを使用しているため、対応を通して「Cassandraのノード間通信、tcpとmptcpの違い」について改めて学習したうえで、MPTCPの無効化がCassandraに影響がないことを確認する一連の流れを備忘録として残します📝

結論から言うと、 今回調査した環境ではMPTCPの利用は確認できず、 MPTCP無効化後もCassandraにクラスタ状態に異常はありませんでした！

## 脆弱性の暫定対応
今回の脆弱性は、LinuxカーネルのIPv4 TCP接続処理におけるUse-After-Free（解放済みメモリの不正使用）に関する問題です。

TCP接続の処理が並行して実行された際に、使用中のメモリが解放されてしまう競合状態が発生する可能性があります。その結果、解放済みのメモリを不正に参照し、メモリ破壊やシステムのクラッシュなどにつながる恐れがあります。

この脆弱性を根本的に解決するには、修正パッチが適用されたカーネルへのアップデートが必要です。しかし、修正パッチが公開されるまでの間も、脆弱性の影響を受けるカーネルを使用し続けることになります。

そこで、修正パッチが適用されるまでの暫定対応として、以下の設定変更を行いました。

```bash
sudo sysctl -w net.mptcp.enabled=0 # MPTCPソケットの作成を許可しない
sudo sysctl -w net.ipv4.tcp_migrate_req=0 # TCP接続要求ソケットの移行を無効化
```

ただし、これらの設定変更は、MPTCPの利用やTCP接続要求ソケットの移行を制限するものです。しかし、脆弱性そのものが修正されるわけではありません。根本的な解決には脆弱性が修正されたカーネルへのアップデートが必要です。

今回の対応を行うにあたり、自分の中でCassandraサーバにどのような影響があるのか、もしくは影響がないのかを説明することができず、調べてみました

## MPTCPとは何か？
まず、MPTCP（MultiPath TCP）とは何かを調べました。  
TCPは基本的に１つの通信経路を使いデータを送受信します。  
一方で、MPTCPは複数の通信経路を利用して1つのTCP接続を構成できる仕組みです。  
TCPを拡張した仕組みであり、MPTCPを無効化しても通常のTCP通信まで無効になるわけではありませんでした  

そのため、自分たちの環境でMPTCPを利用しているのか、CassandraがどのようなTCP通信を実行しているのか確認する必要がありました

## CassandraはどこでTCPを利用しているのか

Apache Cassandraは、複数のサーバ（ノード）でデータを分散して管理するNoSQLデータベースです。
各ノードが連携してクラスタを構成しており、データの複製やノードの状態共有などを行うために、ノード間で通信を行っています。

調べてみると、Cassandraは様々な用途でTCP通信を利用しています。
例えば以下の通りです。

| ポート | 用途 | 備考 |
|----------|----------| ----- |
| 7000 | ノード間通信 | -  |
| 7001 | TLS付きノード間通信 | - |
| 9042 | クライアント接続（CQL） | ※一般的には9042を使用しているが、ユーザスイッチ経由でユーザ指定ポートを開放する場合もある |

各ノードは、
- Gossip：ほかのノードの生存状態などを共有する
- Repair：ノード間のデータの不整合を検出し、レプリカ間のデータを修復する
- Streaming：ノードの追加・削除やデータの再配置などでデータを転送する

などの処理を実行しながら、各ノードで定期的に通信を行っています。

## 確認したこと
### MPTCP が実際に使用されているか確認
```bash
ss -M -a -n -p -e
```
実行結果が空であったため、コマンドの実行時点ではMPTCPソケットは確認できませんでした

### CassandraがどのTCPポートで待ち受けているのかを確認
```bash
ss -lntp
```
出力結果（一部抜粋）
```bash
State    Recv-Q   Send-Q      Local Address:Port              Peer Address:Port         Process
LISTEN   0        512          xxx.xxx.xxx.xxx:7000            0.0.0.0:* # Cassandra ノード間通信
LISTEN   0        4096            127.0.0.1:9100                0.0.0.0:* # Node Exporter（ローカル）
LISTEN   0        3                 0.0.0.0:9500                0.0.0.0:* # JMX Exporter
LISTEN   0        4096              0.0.0.0:9042                0.0.0.0:* # CQL Native Transport
```
7000番ポートで、Cassandraのノード間通信を、
9042番ポートでCQL接続を受け付けていることが確認できました。  
MPTCPソケットの確認と合わせて、本環境ではMPTCPの利用を示すような情報は確認しておりません

### MPTCP無効化後もCassandraのクラスタが正常であるか状態確認
```bash
nodetool status
```
出力結果（一部抜粋）
```bash
Datacenter: xxx
================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address       Load        Tokens  Owns (effective)  Host ID                               Rack
UN  xxx.xxx.xxx.x  xxx KiB     16      xx.x%             xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  rack-x
...
```

このように、各ノードが`UN`になっていました  
確認時点では、Cassandraのクラスタ上でノードが正常状態で動いていると判断できます

今回の対象となるCassandraサーバでの調査では、
- MPTCPソケットが存在しないこと
- Cassandraが7000番ポートでノード間通信を、9042番ポートでCQL接続を待ち受けていること
- Cassandraのクラスタ状態に異常がないこと

が確認できました。
そのため、今回の調査範囲ではMPTCP無効化によるCassandraへの影響は確認されませんでした

## おわりに
暫定対応の後、パッチが公開されてからカーネルのアップデートと再起動は無事に完了しました❄️  
今回の脆弱性を通して、なぜ影響がないと言えるのかを確認する重要性を感じました  
今後の脆弱性対応でも、どのようにシステムに影響するのか、もしくは影響がない理由を調査・考えたうえで対応を行っていきたいと思います！