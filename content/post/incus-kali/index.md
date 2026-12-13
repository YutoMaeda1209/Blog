---
title: "Kali LinuxをIncus (LXC)で動かしてみた"
date: 2026-12-14
categories:
  - アドカレ
tags:
  - Linux
  - Incus
  - Kali Linux
---

<!--
下書きメモ（公開前に消してください）
- コマンドはIncus公式ドキュメント、Kali公式ドキュメント、images.linuxcontainers.org（2026/12/11時点）をもとにしています。手元の手順と違うところがあれば直してください。
-->

## はじめに

この記事は私が所属している大阪工業大学HxSコンピュータ部のアドベントカレンダー14日目の記事です。

最近、しいたまさんという方の、サイバーセキュリティについて学べるYouTubeの動画講座をやってみることにしました。講座ではKali Linuxのツールを使うので、まずはKali Linuxの環境を用意する必要がありました。

そこで今回は、LXDのフォークであるIncusを使って、Kali Linuxをシステムコンテナとして動かしてみました。その手順と、ハマったところをまとめます。

## 環境

- ホストOS: Fedora 45 (Workstation Edition)
- ゲスト: Kali Linux（`images:kali/current/amd64`）

## Incusとは

Incusは、Linux Containersプロジェクトが開発しているシステムコンテナと仮想マシンの管理ツールです。

Dockerが「アプリケーションを1つ動かすためのコンテナ」なのに対して、Incus（LXC）のコンテナは「OS全体を動かすためのコンテナ」です。中でsystemdが動き、ユーザーを作ったりaptでパッケージを入れたりと、ほぼVMと同じ感覚で扱えます。

| 方式 | 起動の速さ・軽さ | 中の環境 | 向いている用途 |
| --- | --- | --- | --- |
| VM | 重い | 完全なOS（カーネルも別） | GUI込みでがっつり使う、カーネルに触る |
| Docker | 軽い | アプリ1つ分（systemdなし） | 特定のツールを1つだけ使う |
| Incus（LXC） | 軽い | OS全体（カーネルはホストと共有） | 普通のLinuxとして使い捨てで遊ぶ |

## Incusのセットアップ（Fedora）

Fedoraでは公式リポジトリにIncusがあるので、dnfで入れられます。

```bash
sudo dnf install -y incus incus-tools
sudo systemctl enable --now incus.socket incus-startup.service
```

sudoなしで`incus`コマンドを使えるように、自分を`incus-admin`グループに追加します。反映には再ログインが必要です。

```bash
sudo usermod -aG incus-admin $USER
```

最後に初期化します。ストレージプールやネットワークブリッジ（`incusbr0`）は既定値のままで問題ありません。

```bash
incus admin init
```

## Kali Linuxのコンテナを起動する

Incusの公式イメージサーバー（images.linuxcontainers.org）にはKali Linuxのイメージがあるので、1行で起動できます。

イメージ一覧の取得は下記のコマンドで出来ます。

```bash
incus image list images:
```

Kali Linuxの立ち上げは下記のコマンドです。

```bash
incus launch images:kali/current/amd64 kali
```

ちなみに、このイメージはコンテナ用のみで、IncusのVM用（`--vm`）は提供されていません。VMで動かしたい場合は、Kali公式のQEMUイメージを使うなど別の方法が必要です。

起動したら、中に入ってみます。

```bash
incus list
incus exec kali -- bash
```

## ハマったところ：ツールが入っていない

ここで1つハマりました。Incusで入れられるKali Linuxのイメージには、最低限のパッケージしか入っていません。Kali Linuxといえば最初からツールが一通り入っているイメージがありますが、このイメージではそのままではツールが使えませんでした。

そこで、Kaliのメタパッケージ`kali-linux-large`を別途インストールしました。

```bash
apt update
apt install -y kali-linux-large
```

メタパッケージはほかにも用意されていて、GUIなしのツール一式なら`kali-linux-headless`、通常のデスクトップ版と同じツールなら`kali-linux-default`が使えます。`kali-linux-large`はそれよりも多くのツールが入るぶん、ダウンロードには時間がかかります。

rootのまま使い続けるのは良くないので、作業用のユーザーも作っておきます。

```bash
adduser kali
usermod -aG sudo kali
```

## 動かしてみる

ツールを入れたあと、nmapとWiresharkを試してみました。

```bash
nmap -sV <スキャン対象>
```

nmapは問題なく動きました。

WiresharkもGUIで起動でき、問題なく使えました。

### GUIアプリはSSHのX11 Forwardingで表示する

普段Kali Linuxを使うときは、コンテナを起動したあとSSHでアクセスしています（コンテナ側でSSHサーバーが動いている必要があります）。

```conf
Host kali
    HostName 10.2.172.87
    User kali
    IdentityFile ~/.ssh/id_ed25519
    ForwardX11 yes
    ForwardAgent yes
```

sshのconfigファイルで`ForwardX11`を付けてX11 Forwardingを有効にしておくと、そのまま`wireshark`と打つだけで、アプリの画面だけがホストのデスクトップに表示されます。

```bash
wireshark
```

デスクトップ環境ごと用意しなくても、使いたいGUIアプリだけを手元の画面で使えるのが便利です。

### SSHで利用する際のIPアドレス固定方法

incusのコンテナのIPアドレスはDHCPで配られるので、SSHでアクセスする場合は固定をする必要があります。

```bash
incus config device add kali eth0 nic ipv4.address=<任意のIPアドレス>
```

## 最後に

余談ですが、Kali Linuxの環境づくりというとVMを立てるイメージが強かったものの、Incusなら1行で起動できます。非常に動作が軽いので、気軽にツールを動かせそうです。
