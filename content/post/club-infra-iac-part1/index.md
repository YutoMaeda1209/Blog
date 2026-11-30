---
title: "部活のインフラを IaC にした件について"
date: "2026-11-27T12:00:00+09:00"
description: "部活のインフラを OpenTofu と Ansible で作り直した話の前編です。リポジトリの設計と、authentik による認証基盤について書きます。"
tags:
    - "IaC"
    - "OpenTofu"
    - "Ansible"
    - "authentik"
    - "Cloudflare"
categories:
    - "アドカレ"
draft: false
---

## はじめに

この記事は私が所属している大阪工業大学 HxS コンピュータ部のアドベントカレンダー [HxS Advent Calendar 2026](https://qiita.com/advent-calendar/2026/hxs) の記事になります。

所属している部活のインフラを、OpenTofu と Ansible を使って IaC (Infrastructure as Code) で作り直しました。
この記事では IaC を用いてどのような構成で構築したのかを紹介します。

内容が多いので、記事は前編と後編に分けます。
前編では、リポジトリの設計と authentik を中心にした認証基盤について書きます。
ネットワーク (Headscale) や監視、バックアップといった運用まわりは後編で後輩が投稿します。

## 背景と動機

HxS は、部室にある Proxmox VE のサーバーとさくらのクラウドを使って、Wiki やパスワード管理などを部員に提供しています。
作り直す前の環境には、次のような問題がありました。

- **属人化**: 構成を把握しているのが構築者だけだった
- **引き継ぎ資料がない**: 現状の構成についてのドキュメントがほとんどなかった

また、運用面では次のような課題もありました。

- **管理者アカウントを共有していた**: 各サービスの管理者アカウントを複数人で使い回していた
- **部員向けの VPN がなかった**: 部員が部室のサーバーを利用する場合、公開されている Proxmox VE の GUI を利用していた

そこで、次の目標を立てて作り直すことにしました。

- インフラ全体をコードで記述し、コマンドを流せば再構築できるようにする
- 認証を一本化し、大学の Google アカウントで全サービスにログインできるようにする
- サーバー間の通信と部員の接続を、1 つの VPN にまとめる
- 外部に公開する面を最小限にする

## 全体構成

{{< img url="./img/architecture.svg" alt="HxS のインフラの全体構成図" >}}

インフラは大きく 3 つの場所に分かれています。

| 場所 | ホスト | 主な役割 |
| --- | --- | --- |
| さくらのクラウド | sakura-base | 認証 (authentik)、VPN (Headscale)、パスワード管理 (Vaultwarden) |
| | sakura-rev-proxy | 部室のサービスを外に公開する入口 (HAProxy) |
| 部室 (Proxmox VE の VM) | manage-tailscale / member-tailscale | 管理用・部員用ネットワークへの VPN の入口 |
| | outline | 部内 Wiki (Outline) |
| | monitoring | 監視 (Prometheus / Grafana) |
| Cloudflare | ― | DNS、Proxy、Tunnel、ストレージ (R2)、メールの転送 |

役割分担の考え方は次のとおりです。

- **さくらのクラウド**: 部室のネットワークが止まっても動いていてほしいものを置きます。認証や VPN の制御サーバーが部室にあると、部室が止まったときに直しに行く手段までなくなってしまうためです
- **Proxmox VE (部室)**: スペックが必要なもの、部室の中で完結するものを置きます。部室側のポートは 1 つも開けておらず、外からの通信は、さくらの HAProxy から VPN を経由した場合にのみ届きます
- **Cloudflare**: DNS と、外からの通信の入口を担います。OpenTofu の state やバックアップの置き場所 (R2) もここにあります

## リポジトリの設計

リポジトリのディレクトリ構成は次のとおりです。

```text
config/
└── infra.yml          OpenTofu と Ansible で共有する設計値
opentofu/
├── sakura/            さくらのクラウドのサーバー、SSO
├── proxmox/           Proxmox 上の VM と、その元になる cloud image
├── cloudflare/        DNS、Tunnel、Email Routing、R2 など
└── state.s3.tfbackend state の置き場所 (R2) の共通設定
ansible/
├── inventory/         ホスト、グループ、変数
├── playbooks/         site.yml と tofu-outputs.yml
└── roles/             各サービスの構築
docs/                  構成や運用手順のドキュメント
```

### OpenTofu と Ansible の分け方

今回のプロジェクトでは、API で操作できてリソースとして管理できるものを OpenTofu で、API がなくサーバーの中で行うサービスのセットアップを Ansible で扱うことにしました。

- **OpenTofu**: サーバー、VM、DNS レコードなど
- **Ansible**: OS の設定、ミドルウェア、アプリケーションなど

OpenTofu はさくらのクラウド (`sakura`)、Proxmox (`proxmox`)、Cloudflare (`cloudflare`) の 3 つのモジュールに分けました。
それぞれが別の state を持つので、例えば DNS を変えるときに VM の差分を気にしなくて済みます。

VM の設定については cloud-init で Ansible 用のユーザーと公開鍵だけを仕込んでおき、それ以降の設定はすべて Ansible に任せています。

ただし、後述するように Headscale のリソースは例外的に Ansible で管理しています。

### tofu-outputs.yml で両者をつなぐ

VM のプライベート IP アドレスのように設計の段階で決められる値と違い、グローバル IP アドレスや Cloudflare Tunnel のトークン、証明書などは作ってみないと決まりません。
これらは OpenTofu の outputs として出力し、Ansible に渡す必要があります。

そこで、`tofu output -json` の結果を Ansible の変数ファイルに書き出す playbook `tofu-outputs.yml` を用意しました。

```yaml
- name: Export OpenTofu outputs
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    tofu_root: "{{ playbook_dir }}/../../opentofu"
    tofu_modules:
      - cloudflare
      - sakura
  tasks:
    - name: Read outputs
      ansible.builtin.command:
        cmd: tofu -chdir={{ tofu_root }}/{{ item }} output -json
      loop: "{{ tofu_modules }}"
      register: tofu_output
      changed_when: false
      no_log: true

    - name: Write outputs
      ansible.builtin.copy:
        dest: "{{ playbook_dir }}/../inventory/group_vars/all/tofu.yml"
        mode: "0600"
        content: |
          # ...outputs を {tofu: {<モジュール名>: {<output名>: 値}}} の形に詰め直す
      no_log: true
```

書き出した `group_vars/all/tofu.yml` は全ホストから読めるので、role の中では `tofu.cloudflare.vaultwarden_cftunnel_token` のように参照できます。
トークンや秘密鍵が含まれるため、ファイルのパーミッションは `0600` にし、`no_log` でログにも出さないようにしています。

また重要なルールとして、値の受け渡しは「OpenTofu で値を作成し、Ansible に渡す」方向に統一しています。
逆向きの流れを作ると、どちらを先に適用すればよいのかがわからなくなるためです。
例えば Headscale 本体は Ansible で構築するため、Headscale のリソースを OpenTofu で管理しようとすると、Ansible で Headscale を構築 → OpenTofu で認証情報を生成 → Ansible でその認証情報を配る、という適用順序になります。
これでは一方向の流れが崩れてしまうため、Headscale のリソースは Ansible で管理しています。

### state とシークレットの管理

OpenTofu の state は Cloudflare R2 に置いています。
R2 は S3 互換なので、OpenTofu の `s3` backend がそのまま使えます。
ただし、AWS の S3 にしかない API を使う確認は省く必要があります。

```hcl
bucket    = "hxs-tofu-state"
region    = "auto"
profile   = "hxs-tofu-state"
# R2 は AWS の S3 にしかない API を持たないため、それらを使う確認を省く
use_path_style              = true
skip_credentials_validation = true
skip_region_validation      = true
skip_requesting_account_id  = true
skip_metadata_api_check     = true
skip_s3_checksum            = true
# R2 の条件付き書き込み (If-None-Match) でロックする
use_lockfile = true
```

state にはトンネルのトークンや証明書の秘密鍵が入ります。
そこで、OpenTofu の state 暗号化機能を使い、パスフレーズから PBKDF2 で導出した鍵を使い、AES-GCM で暗号化してから置いています。

```hcl
encryption {
  key_provider "pbkdf2" "state" {
    passphrase               = var.state_passphrase
    encrypted_metadata_alias = "hxs-state"
  }
  method "aes_gcm" "state" {
    keys = key_provider.pbkdf2.state
  }
  state {
    method = method.aes_gcm.state
  }
  plan {
    method = method.aes_gcm.state
  }
}
```

3 つのモジュールで鍵の名前とパスフレーズをそろえているので、`cloudflare` モジュールは `terraform_remote_state` で `sakura` の state を復号し、サーバーの IP アドレスを読めます。
state の暗号化は Terraform にはない OpenTofu の機能です。
暗号化しておけば state を共有のストレージに安心して置けるので、メンバー間で state ファイルを別途受け渡す必要がなくなります。オススメです。

Ansible 側のシークレット (各サービスの DB のパスワードや OIDC のクライアントシークレットなど) は、Ansible Vault で暗号化してリポジトリに入れています。
変数名には `vault_` の接頭辞を付けて、暗号化された値だとわかるようにしました。

### config/infra.yml に設計値を集約する

ドメインやサブドメイン、VM の IP アドレス、ポート番号、グループ名といった設計値は、`config/infra.yml` にまとめて書いています。

```yaml
infra:
  domain: h-x-s.dev

  hostname:
    headscale: hs
    authentik: auth
    vaultwarden: vw
    outline: outline
    grafana: grafana

  cidr_address:
    manage_tailscale: 10.0.30.1/24
    monitoring: 10.0.30.2/24
    outline: 10.0.30.3/24
    member_tailscale: 10.0.40.1/24

  group:
    admin: hxs-admins
    officer: hxs-officers
    member: hxs-members
```

OpenTofu からは `yamldecode(file(...))` で読み、Ansible からは `group_vars/all/` に置いたシンボリックリンク経由で読みます。

```hcl
locals {
  infra = yamldecode(file("${path.module}/../../config/infra.yml")).infra
}
```

例えば authentik のサブドメインは、Cloudflare の DNS レコード (OpenTofu) と、Caddy の設定や authentik のリダイレクト URI (Ansible) の両方で使います。
同じ値を 2 か所に書くと、片方だけ変えてしまう事故が起きます。
1 つのファイルに集約したことで、値を変えるときは 1 か所を直せばよい状態にできました。

## Cloudflare

Cloudflare は、もともと手作業で設定していたものを `tofu import` で取り込み、そのうえで OpenTofu で管理するようにしました。

### DNS レコード

DNS レコードの向き先には、`sakura` モジュールの outputs から読んだ IP アドレスを使います。
サーバーを作り直して IP アドレスが変わっても、`tofu apply` するだけで DNS が追従します。

```hcl
resource "cloudflare_dns_record" "auth" {
  content  = data.terraform_remote_state.sakura.outputs.sakura_base_ipv4_address
  name     = "${local.infra.hostname.authentik}.${local.infra.domain}"
  proxied  = false # Caddy が証明書を取得する
  ttl      = 1
  type     = "A"
  zone_id  = data.cloudflare_zone.this.zone_id
}
```

どのレコードを Cloudflare の Proxy に通すかは、サービスごとに決めています。

| レコード | 向き先 | Proxy |
| --- | --- | --- |
| `outline`、`grafana` など | sakura-rev-proxy (HAProxy) | 通す |
| `auth`、`hs` | sakura-base (Caddy) | 通さない |
| `vw` | Vaultwarden 用の Tunnel | 通す |

Headscale は Cloudflare の後ろに置けず、authentik も LDAP のように Cloudflare では中継できない通信を受けます。
そのため、`auth` と `hs` は Proxy を通さず、Caddy で直接 TLS を終端しています。
Proxy を通す側は、Cloudflare と HAProxy の間を mTLS (Authenticated Origin Pulls) にしており、その証明書も OpenTofu で発行しています。

### Tunnel

Vaultwarden は Cloudflare Tunnel で公開しています。
トンネル本体と ingress の設定は OpenTofu で作り、トンネルのトークンは前述の `tofu-outputs.yml` で Ansible に渡して cloudflared のコンテナに設定します。
これにより、Vaultwarden のホストではポートを 1 つも公開していません。

### メール (Email Routing / Resend)

メールまわりも OpenTofu で管理しています。

- **受信 (Email Routing)**: 管理用メールアドレス宛てのメールを、その年の管理者全員に転送する
- **送信**: authentik や Outline などがメールを送れるよう、Resend 用の DKIM、Return-Path、DMARC のレコードを作る

Email Routing では、1 つのルールに転送先を 1 つしか指定できません。
そこで、ルールの転送先を Email Worker にし、Worker が `config/infra.yml` に書いた管理者全員のメールアドレスに転送するようにしました。

```hcl
resource "cloudflare_workers_script" "admin_email_forward" {
  account_id         = data.cloudflare_zone.this.account.id
  script_name        = "admin-email-forward"
  main_module        = "admin-email-forward.js"
  content_file       = "${path.module}/admin-email-forward.js"
  content_sha256     = filesha256("${path.module}/admin-email-forward.js")
  compatibility_date = "2026-10-01"

  bindings = [{
    name = "DESTINATIONS"
    type = "json"
    json = jsonencode(local.infra.admin_member_emails)
  }]
}
```

管理者が代替わりしたら、`config/infra.yml` のメールアドレスを書き換えて `tofu apply` するだけで転送先が変わります。
各サービスの通知先を個人のメールアドレスではなく管理用メールアドレスにしておけば、引き継ぎのたびに各サービスの設定を変えて回る必要もありません。

## authentik による SSO

認証基盤には [authentik](https://goauthentik.io/) を使いました。
すべてのサービスのログインを authentik に集約し、authentik のグループで権限を決めています。

```text
大学の Google アカウント → authentik ─(OIDC)→ Headscale / Vaultwarden / Outline / Grafana / Proxmox VE
                                      ├(SAML)→ さくらのクラウド
                                      └(LDAP)→ サーバーへの SSH ログイン (SSSD)
```

グループは部員 (`hxs-members`)、幹部 (`hxs-officers`)、管理者 (`hxs-admins`) の 3 つです。
上位のグループの人は下位のグループにも入れるので、例えば管理者は 3 つすべてのグループに入ります。
大学の Google アカウントがあれば誰でも authentik のユーザーは作れますが、グループに入るまではどのサービスも使えません。

### Blueprint ですべてをコード化する

authentik には、設定を YAML で宣言できる [Blueprint](https://docs.goauthentik.io/customize/blueprints/) という機能があります。
これを使って、グループ、ログインのフロー、OIDC のクライアント、LDAP の outpost、さくらのクラウドとの SAML / SCIM まで、authentik の中の設定をほぼすべてコードで管理しています。

Blueprint は Ansible の Jinja2 テンプレートとして書き、用途ごとにファイルを分けて、1 つのファイルに取り込んで配置します。

```jinja
version: 1
metadata:
  name: HxS
entries:

{# 後ろのファイルは前のファイルの id を !KeyOf で参照するため、順番を変えない #}
{% include 'blueprints/hxs/groups.yaml.j2' %}
{% include 'blueprints/hxs/login.yaml.j2' %}
{% include 'blueprints/hxs/invitation.yaml.j2' %}
{% include 'blueprints/hxs/oidc-scopes.yaml.j2' %}
{% include 'blueprints/hxs/ldap.yaml.j2' %}
{% include 'blueprints/hxs/oidc-clients.yaml.j2' %}
{% include 'blueprints/hxs/sakura-cloud.yaml.j2' %}
{% include 'blueprints/hxs/outline-sync.yaml.j2' %}
{% include 'blueprints/hxs/access.yaml.j2' %}
```

Jinja2 を使うことで、`config/infra.yml` のグループ名やドメインをそのまま埋め込めます。
また、OIDC のクライアントはマクロにしたので、サービスを追加するときは数行書き足すだけで済みます。
クライアントシークレットなどの秘密は Blueprint のファイルには書かず、`.env` から環境変数で渡して `!Env` タグで読んでいます。

```jinja
{% macro oidc_client(id, name, client_id, secret_env, launch_url, redirect_uris, ...) %}
  - model: authentik_providers_oauth2.oauth2provider
    id: {{ id }}-provider
    identifiers:
      name: {{ name }}
    attrs:
      client_type: confidential
      client_id: {{ client_id }}
      client_secret: !Env {{ secret_env }}
      ...
{% endmacro %}
```

注意点として、**Blueprint に書いた項目を管理画面で変えても、再適用されると元に戻ります**。
これは裏を返せば、管理画面での「ちょっとした変更」がコードと食い違ったまま残らないということでもあります。

### ログインの制限

ログインは大学の Google アカウントに限定しています。
Google の source を作り、ログイン画面には Google のボタンだけを出します。
そのうえで、Google が返す `hd` (ドメイン) が大学のものであり、メールアドレスが確認済みのときだけログインを通すポリシーを付けました。

authentik には、ユーザー名とパスワードでログインする既定のフローが最初から入っています。
既定のフローを書き換えても authentik 自身の Blueprint で戻されるので、既定のものは変えず、独自のフローを作ってブランドのログインフローに設定しています。

### 招待制による入部フロー

新入部員を `hxs-members` に入れる作業を、管理者が 1 人ずつ行うのは大変です。
そこで、招待リンクを開いて大学の Google アカウントでログインすると、自動で `hxs-members` に入るフローを Blueprint で作りました。

| 順 | ステージ | 内容 |
| --- | --- | --- |
| 0 | リダイレクト | ログインしていなければ、ログインのフローに送る。ログイン後に招待のリンクに戻ってくる |
| 10 | 招待 | 招待がない、または期限切れなら止める |
| 20 | ユーザーの書き込み | ログインしているユーザーを `hxs-members` に入れる |

フローの途中で Google にログインさせる Source stage は authentik の Enterprise 版の機能なので使えません。
代わりに、リダイレクトのステージでいったんログインのフローに送り、ログインが終わったら `next` パラメーターで招待のリンクに戻すようにしました。

管理者は、有効期限付きの招待を 1 つ作ってリンクを新入部員に配るだけで済みます。
初めて使う人も、すでに authentik のユーザーがいる人も、同じリンクで入部できます。

### さくらのクラウドへの SSO

さくらのクラウドのコントロールパネルにも、`hxs-admins` のメンバーが authentik でログインできるようにしました。

```text
opentofu/sakura ──outputs──> Ansible ──Blueprint──> authentik
SSO プロファイル、ユーザープロビジョニング         SAML provider、SCIM provider

authentik ──SCIM──> さくらのクラウド    hxs-admins のユーザーとグループを作る
authentik ──SAML──> さくらのクラウド    メールアドレスで照合してログインする
```

さくらのクラウド側の SSO プロファイルと SCIM のエンドポイントは OpenTofu (`sakura` モジュール) で作り、その outputs を `tofu-outputs.yml` で Ansible に渡して authentik の Blueprint に埋め込みます。
ここでも、OpenTofu → Ansible の一方向の流れが活きています。

これにより、さくらのクラウドの管理者アカウントを共有する必要がなくなりました。
管理者が代わったときも、authentik のグループを付け替えれば、SCIM でさくらのクラウドのユーザーも追従します。

## SSO につないだサービス

### Outline と group-sync

部内 Wiki は、以前は Wiki.js で運用していましたが、今は [Outline](https://www.getoutline.com/) に移行しました。
ログインは authentik の OIDC だけにし、メールアドレスやパスキーでのログインは Ansible が API で無効にしています。

困ったのは、**authentik のグループを Outline のグループに反映する方法がなかった**ことです。
Outline でもグループごとに権限を分けたいのですが、部員が入れ替わるたびに手で Outline のグループを直すのでは、authentik に集約した意味がありません。

そこで、authentik のグループを Outline のグループに同期する group-sync を Go で作りました。

```text
authentik ──Webhook──> group-sync ──API──> Outline
Outline   ──Webhook (users.create、users.signin)──> group-sync
group-sync ──API (グループのメンバー)──> authentik
```

同期するタイミングは 3 つあります。

- authentik でユーザーかグループが変わったとき (authentik の Notification rule の Webhook)
- Outline でユーザーが作られたとき、ログインしたとき (Outline の Webhook)
- 15 分ごとの定期同期 (Webhook の取りこぼしや、Webhook が出ない変更を拾う)

Outline のユーザーは初めてログインしたときに作られるので、Outline 側の Webhook を受けることで、ログインした直後にグループへ入れられます。

設計で意識したのは、**Webhook の中身を見ない**ことです。
Webhook は「何か変わったかもしれない」という合図としてだけ使い、受け取ったら毎回グループ全体を authentik に合わせます。
差分を Webhook の内容から組み立てると、取りこぼしや順序の入れ替わりで状態がずれていきますが、毎回全体を突き合わせればそのような心配はありません。

同期中に来た Webhook は、バッファが 1 のチャネルでまとめ、同期が終わったあとに 1 回だけ同期し直します。

```go
func (s *syncer) request() {
	select {
	case s.pending <- struct{}{}:
	default:
	}
}

func (s *syncer) run(ctx context.Context, interval time.Duration) {
	ticker := time.NewTicker(interval)
	defer ticker.Stop()
	s.request()
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
		case <-s.pending:
		}
		start := time.Now()
		if err := s.syncAll(ctx); err != nil {
			slog.Error("sync failed", "error", err)
			continue
		}
		slog.Info("sync finished", "duration", time.Since(start))
	}
}
```

ほかにも、次のような点に気を付けました。

- Outline の API キーは必ずユーザーに紐付くため、管理者個人のキーにすると、その人が卒業したときに同期が止まってしまいます。専用のユーザー `outline-bot` を authentik の Blueprint で作り、そのユーザーに API キーを持たせました
- authentik から group-sync へのリクエストは Bearer トークン、Outline からの Webhook は HMAC-SHA256 の署名で検証します
- authentik のグループが見つからないときは、そのグループの同期をスキップします (全員を外してしまわないため)

### Vaultwarden

パスワード管理には、Bitwarden 互換の [Vaultwarden](https://github.com/dani-garcia/vaultwarden) を使っています。
Vaultwarden は OIDC での SSO に対応しているので、authentik につないで幹部と管理者だけがログインできるようにしました。
メールアドレスとパスワードでの新規登録は無効にしています。

ただし、authentik が置き換えるのはログインだけで、**保管庫の復号には引き続きマスターパスワードを使います**。

つなぐときにハマった点が 2 つあります。

- **`email_verified` が `false` になる**: Vaultwarden は、IdP が `email_verified: true` を返さないと SSO で登録させません。一方、authentik の既定のマッピングは常に `false` を返します (authentik 自身はメールアドレスを確認しないため)。そこで、Google が確認したメールアドレスを属性に保存しておき、今のメールアドレスと一致するときだけ `true` を返す独自のスコープマッピングを作りました
- **トークンの更新が止まらない**: Bitwarden のクライアントは、有効期限まで残り 5 分を切ったアクセストークンを更新します。authentik の既定の有効期限は 5 分なので、発行された直後から常に更新の対象になり、更新が止まらなくなります。そこで、Vaultwarden のクライアントだけアクセストークンの有効期限を 1 時間にしました

## 前編のまとめ

前編ではリポジトリの設計と、authentik を中心にした認証基盤について書きました。

- OpenTofu で箱を作り、Ansible で中身を作る。値は `config/infra.yml` に集約し、作ってみないと決まらない値は `tofu-outputs.yml` で OpenTofu から Ansible へ一方向に流す
- Cloudflare の DNS、Tunnel、メールまで OpenTofu で管理し、管理者の交代を設定ファイル 1 か所の変更で済むようにした
- authentik の設定は Blueprint でコード化し、大学の Google アカウントと招待リンクだけで入部できるようにした
- Outline のグループ同期のように、足りないところは自作して、権限の管理を authentik に集約した

ここまでで「サービスを作って、部員にアカウントを配る」ところまでができました。
後編では、そのサービスに部員やサーバーがどうやって届くのか (Headscale による tailnet、ACL、リバースプロキシ) と、作ったものを動かし続けるための監視やバックアップについて紹介します。
お楽しみに！

後編については[こちらのカレンダー](https://qiita.com/advent-calendar/2026/hxs)からアクセスをお願いします！
