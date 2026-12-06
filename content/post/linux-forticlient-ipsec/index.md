---
title: "Linux版FortiClientでIPSec-VPNを使う方法"
date: "2026-12-07T00:00:00+09:00"
description: "Linux版FortiClientでIPSec-VPN方式を使って通信をする方法を解説"
tags:
    - "Linux"
    - "FortiClient"
    - "IPSec-VPN"
categories:
    - "アドカレ"
draft: false
---

## はじめに

この記事は私が所属している大阪工業大学 HxSコンピュータ部のアドベントカレンダー [HxS Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hxs) 7日目の記事になります。

私が所属している大阪工業大学では、キャンパス内ネットワークへの接続にFortiClientのSSL-VPN方式を利用していたのですが、セキュリティを理由にIPSec-VPN方式に切り替えられることになりました。
ただそこで問題になるのがLinux版FortiClientで、Linux版ではIPSec-VPN方式の設定画面が無く設定が不可能な状態でした。
私のメインノートPCはFedoraなので、早急に解決策を見つける必要がありました。
今回はその解決策を発見することが出来たので、解説します。

## 環境

- OS: Fedora Linux 45 (Workstation Edition)
- FortiClient VPN: 7.4.3.5411 (`forticlient-7.4.3.5411-1.el7.x86_64`)

大学のIPsec-VPNは次の方式です。設定値は大学の [VPN案内ページ](https://www.oit.ac.jp/center/vpn.html) にあるWindows / Mac向けのものを使っています。

- IKEv2 + 事前共有鍵 (PSK)
- 利用者の認証はSAML (Microsoftアカウント)

## 設定方法

### GUIで設定できない理由

Linux版FortiClientの「VPN設定」で新しい接続を作ろうとすると、選択肢には「SSL-VPN」と「XML」しかありません。
FortiClientの内部 (`iked`) はIKEv2やSAMLに対応しているのですが、FortinetはLinux版での個人によるIPsecの設定をサポートしておらず、GUIから設定項目が外されています。

そこで、IPsecの接続設定をXMLファイルで書き、「XML」から読み込むことにしました。
XMLの書式は [FortiClient XML Reference Guide](https://docs.fortinet.com/document/forticlient/7.4.4/xml-reference-guide/739387) に載っています。

### 事前共有鍵を変換する

XMLの`<preshared_key>`には、事前共有鍵を平文のまま書くことはできません。
平文で書いても読み込み自体は成功しますが、接続時に`/var/log/forticlient/ipsecvpn.log`に`failed to decrypt pre-shared key`と出て、認証の段階で失敗し続けます。

FortiClientは`Enc <hex>`という独自の形式で暗号化された値を要求します。
この形式は公開されていませんが、[themetalleg/forticlient-linux-ipsec-sso](https://github.com/themetalleg/forticlient-linux-ipsec-sso) で解析されています。
これを参考に、変換用のPythonスクリプトを書きました。
スクリプト中の`FORMAT_KEY`はFortiClientに埋め込まれた固定の文字列です。記事には載せていないので、値は上記のリポジトリを参照して書き換えてください。

```python
#!/usr/bin/env python3
"""Encode a plaintext secret into FortiClient's "Enc <hex>" format.

Usage: fct_enc.py SECRET   /   fct_enc.py --decode "Enc ..."
"""
import hashlib
import hmac
import os
import subprocess
import sys

# See themetalleg/forticlient-linux-ipsec-sso for the actual value.
FORMAT_KEY = b"<FortiClient built-in key>"


def derive(salt):
    m = hashlib.pbkdf2_hmac("sha1", FORMAT_KEY, salt, 1000, 50)
    return m[:24], m[24:48], m[48:]


def keystream(key, length):
    blocks = b"".join((i + 1).to_bytes(16, "little") for i in range((length + 15) // 16))
    # stdlib has no AES; use the openssl CLI for raw AES-192-ECB.
    out = subprocess.run(
        ["openssl", "enc", "-aes-192-ecb", "-nopad", "-K", key.hex()],
        input=blocks, capture_output=True, check=True,
    ).stdout
    return out[:length]


def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))


def encode(plain):
    data = plain.encode()
    salt = os.urandom(12)
    key, mac_key, verifier = derive(salt)
    enc = xor(data, keystream(key, len(data)))
    tag = hmac.new(mac_key, enc, hashlib.sha1).digest()[:10]
    return "Enc " + (salt + verifier + enc + tag).hex()


def decode(value):
    if not value.startswith("Enc "):
        raise ValueError("value must start with 'Enc '")
    raw = bytes.fromhex(value[4:])
    salt, verifier, enc, tag = raw[:12], raw[12:14], raw[14:-10], raw[-10:]
    key, mac_key, expected = derive(salt)
    if verifier != expected or not hmac.compare_digest(
        tag, hmac.new(mac_key, enc, hashlib.sha1).digest()[:10]
    ):
        raise ValueError("verifier/tag mismatch")
    return xor(enc, keystream(key, len(enc))).decode()


if __name__ == "__main__":
    if len(sys.argv) == 3 and sys.argv[1] == "--decode":
        print(decode(sys.argv[2]))
    elif len(sys.argv) == 2:
        v = encode(sys.argv[1])
        assert decode(v) == sys.argv[1]
        print(v)
    else:
        sys.exit(__doc__)
```

事前共有鍵を引数に渡すと、`Enc`から始まる文字列が出力されます。

```bash
python3 fct_enc.py '<事前共有鍵>'
```

FortiClientに埋め込まれた固定の文字列から鍵を作っているので、この暗号化は秘匿の役には立ちません。
変換後の値も平文と同じように扱ってください。

### XMLを読み込んで接続する

1. 次の章のXMLを`oit-ipsec.xml`として保存し、`<preshared_key>`と`<localid>`を書き換える
2. FortiClientの「VPN設定」で「XML」を選び、`oit-ipsec.xml`を読み込む
3. 一覧に出る`OIT_IPsec-VPN`を選んで接続する
4. FortiClientのウィンドウでMicrosoftのログイン画面が開くので、大学のアカウントでログインする

接続が完了するとFortiClientのウィンドウは自動で閉じますが、これは正常な動作です。
状態はCLIから確認できます。

```bash
/opt/forticlient/forticlient-cli vpn status
```

同じ名前の接続がある状態でXMLを読み込むと、上書きされます。
GUIにはXMLで作った接続を削除するボタンが無いので、不要になった場合はCLIから削除します。

```bash
/opt/forticlient/forticlient-cli vpn disconnect
/opt/forticlient/forticlient-cli vpn remove OIT_IPsec-VPN
```

### 接続後にハマったところ

私の環境では、接続後に次の2つの問題がありました。環境によっては起きないと思いますが、参考までに書いておきます。

- **Dockerとのアドレスの衝突**: VPNで割り当てられるIP (`172.22.128.x`) がDockerのネットワークと重なっていて、通信がトンネルに入っていませんでした。Dockerの`default-address-pools`を`10.200.0.0/16`に変更し、衝突していたネットワークを作り直して解決しました
- **学内向けの名前が引けない**: FortiClientは大学のDNSサーバーを`/etc/resolv.conf`に書き込みますが、systemd-resolvedはそれを読みません。さらにTailscaleがすべての名前解決を引き受けていたため、`lms.oit.ac.jp`のような学内専用の名前が引けませんでした。`/etc/resolv.conf`の変更をsystemdのpath unitで監視し、VPN接続中だけ`*.oit.ac.jp`を大学のDNSに回す設定 (`Domains=~oit.ac.jp`) をsystemd-resolvedに追加するようにしました

## 設定ファイルの内容

実際に読み込んでいるXMLです。
事前共有鍵とローカルIDは伏せています。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<forticlient_configuration>
  <vpn>
    <options>
      <enabled>1</enabled>
    </options>
    <ipsecvpn>
      <options>
        <enabled>1</enabled>
      </options>
      <connections>
        <connection>
          <name>OIT_IPsec-VPN</name>
          <type>manual</type>
          <ui>
            <show_remember_password>0</show_remember_password>
            <show_alwaysup>0</show_alwaysup>
            <show_autoconnect>0</show_autoconnect>
            <save_username>0</save_username>
          </ui>
          <ike_settings>
            <version>2</version>
            <prompt_certificate>0</prompt_certificate>
            <server>vpn.oit.ac.jp</server>
            <authentication_method>Preshared Key</authentication_method>
            <auth_data>
              <preshared_key>Enc xxxxxxxx...</preshared_key>
            </auth_data>
            <mode>main</mode>
            <dhgroup>20</dhgroup>
            <key_life>86400</key_life>
            <localid>xxxxxxxx</localid>
            <nat_traversal>1</nat_traversal>
            <mode_config>1</mode_config>
            <enable_local_lan>0</enable_local_lan>
            <fgt>1</fgt>
            <dpd>1</dpd>
            <dpd_retry_count>3</dpd_retry_count>
            <dpd_retry_interval>5</dpd_retry_interval>
            <enable_ike_fragmentation>0</enable_ike_fragmentation>
            <sso_enabled>1</sso_enabled>
            <use_external_browser>0</use_external_browser>
            <ike_saml_port>10428</ike_saml_port>
            <eap_method>1</eap_method>
            <xauth>
              <enabled>1</enabled>
              <prompt_username>1</prompt_username>
              <attempts_allowed>3</attempts_allowed>
            </xauth>
            <proposals>
              <proposal>AES128|SHA256</proposal>
              <proposal>AES256|SHA256</proposal>
            </proposals>
          </ike_settings>
          <ipsec_settings>
            <remote_networks>
              <network>
                <addr>0.0.0.0</addr>
                <mask>0.0.0.0</mask>
              </network>
            </remote_networks>
            <dhgroup>20</dhgroup>
            <key_life_type>seconds</key_life_type>
            <key_life_seconds>43200</key_life_seconds>
            <key_life_Kbytes>5120</key_life_Kbytes>
            <replay_detection>1</replay_detection>
            <pfs>1</pfs>
            <use_vip>1</use_vip>
            <virtualip>
              <type>modeconfig</type>
            </virtualip>
            <proposals>
              <proposal>AES128|SHA1</proposal>
              <proposal>AES256|SHA256</proposal>
            </proposals>
          </ipsec_settings>
        </connection>
      </connections>
    </ipsecvpn>
  </vpn>
</forticlient_configuration>
```

### 全体の構造

```text
forticlient_configuration          ルート要素
└── vpn
    ├── options/enabled            VPN 機能の有効化
    └── ipsecvpn
        ├── options/enabled        IPsec VPN の有効化
        └── connections
            └── connection         接続 1 件
                ├── name, type
                ├── ui             GUI の表示設定
                ├── ike_settings   Phase 1 (IKE SA) と認証
                └── ipsec_settings Phase 2 (IPsec SA)
```

`<connection>`直下の`<name>`がFortiClientに表示される接続名で、`<type>`は`manual` (手動接続) です。
`<ui>`ではパスワードの保存や常時接続の項目をすべて`0`にしています。SAMLで認証するので、パスワードは使いません。

### ike_settings: 接続先とIKE

| タグ | 値 | 意味 |
| --- | --- | --- |
| `version` | `2` | IKEv2 |
| `server` | `vpn.oit.ac.jp` | VPNゲートウェイ |
| `mode` | `main` | IKEv1用の項目なので、IKEv2では使われない |
| `nat_traversal` | `1` | NAT越え。自宅のルーターの配下でもESPをUDP 4500で通す |
| `mode_config` | `1` | ゲートウェイからIPアドレスやDNSを受け取る |
| `fgt` | `1` | 接続先がFortiGateであることを示す |
| `enable_local_lan` | `0` | 接続中にローカルLANへのアクセスを許可しない |
| `dpd`など | `1`, `3`, `5` | Dead Peer Detection (ゲートウェイの死活監視) |

### ike_settings: 認証

| タグ | 値 | 意味 |
| --- | --- | --- |
| `authentication_method` | `Preshared Key` | 事前共有鍵でIKE SAを認証する |
| `auth_data/preshared_key` | `Enc <hex>` | 事前共有鍵。前の章で変換した値 |
| `localid` | (大学から配布された値) | 自分のID。FortiGateはこの値で学生用などの接続設定を選ぶ |
| `sso_enabled` | `1` | SAMLで利用者を認証する |
| `ike_saml_port` | `10428` | SAMLのログインページを提供するゲートウェイのポート |
| `use_external_browser` | `0` | FortiClient内のウィンドウでログインする |
| `eap_method` | `1` | SAMLで得たトークンをIKE_AUTH内のEAPで送る |
| `xauth/enabled`, `xauth/prompt_username` | `1`, `1` | 利用者の認証を行う |

接続は次の流れで進みます。

1. FortiClientが`https://vpn.oit.ac.jp:10428/saml_login`を開き、Microsoftのログイン画面に転送される
2. ログインすると、ゲートウェイがトークンとユーザー名を返す
3. `iked`がIKE_SA_INITを送り、続くIKE_AUTHで事前共有鍵とEAP (トークン) を使って認証する

最初は`use_external_browser`を`1`にして外部のブラウザでログインしていましたが、トークンがFortiClientに戻らず「Connecting」のまま止まってしまいました。
`0`にしてFortiClient内のウィンドウを使うと、正常に接続できました。

### ike_settings: Phase 1の暗号

| タグ | 値 | 意味 |
| --- | --- | --- |
| `proposals/proposal` | `AES128\|SHA256`, `AES256\|SHA256` | 暗号と認証の組み合わせ。`暗号\|認証`の形式で1つずつ書く |
| `dhgroup` | `20` | Diffie-Hellmanグループ (ECP-384) |
| `key_life` | `86400` | IKE SAの有効期間 (秒) |

### ipsec_settings: Phase 2

| タグ | 値 | 意味 |
| --- | --- | --- |
| `remote_networks/network` | `0.0.0.0` / `0.0.0.0` | トンネルに流す宛先。すべての宛先 (フルトンネル) |
| `proposals/proposal` | `AES128\|SHA1`, `AES256\|SHA256` | ESPの暗号と認証 |
| `dhgroup` | `20` | PFSで使うDHグループ |
| `pfs` | `1` | Perfect Forward Secrecy。鍵の更新のたびにDH交換を行う |
| `key_life_type` | `seconds` | 有効期間を秒数で指定する |
| `key_life_seconds` | `43200` | IPsec SAの有効期間 (秒) |
| `replay_detection` | `1` | リプレイ攻撃を検出する |
| `use_vip`, `virtualip/type` | `1`, `modeconfig` | ゲートウェイから仮想IPをMode Configで受け取る |

Phase 1とPhase 2の暗号の値は、ゲートウェイとのネゴシエーションが成功したことをログで確認しています。
それ以外のタグ (`fgt`や`xauth`配下など) はXMLのリファレンスと大学の手順をもとに設定したもので、どれが必須なのかは個別に検証していません。

なお、この方法はFortinetがサポートしていない非公式な方法です。FortiClientのアップデートで使えなくなる可能性があります。

## 最後に

余談ですが、FortiClientはAndroid版もロクにメンテンナスされていないので、今回で非常に嫌いになりました ()
情報学部なんだから、しっかりとメンテナンスしているソリューションを使ってほしいものです...
