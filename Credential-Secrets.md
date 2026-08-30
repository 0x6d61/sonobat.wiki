# Credential Secrets

このページは、Credential Entityのmetadataとsecret valueを分離する最小設計を定義する。

設計はApplication layer中心の最小構成と、Engagement isolationを前提とする。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#65](https://github.com/0x6d61/sonobat/issues/65)である。

## 分離する理由

現行のCredentialは、Entityの`properties`へprincipal、kind、valueをまとめて保存する。

この形では、通常のGraph query、MCP response、debug log、エラーがsecret valueを運ぶ経路になり得る。

CredentialはAttack Data Graph上のEntityとして残す。

ただし、world modelにはsecretそのものを保存せず、secretを解決するためのopaqueな**secretRef**だけを保存する。

```text
Credential Entity
  principal
  kind
  secretRef
```

`secretRef`からsecret valueを推測できないよう、ランダムな識別子を使う。

## Credential Entity

CredentialのEntity propertiesは、secret valueを含まないmetadataに限定する。

最小形は次のとおりである。

```json
{
  "principal": "alice",
  "kind": "password_hash",
  "secretRef": "secret://<opaque-id>"
}
```

`principal`はアカウント名やSubjectを表す。

`kind`はpassword、password_hash、private_key、api_key、token、certificateなどの形式を表す。

`secretRef`はSecret Storeの内部keyを参照するURIである。

Credential Entityの`naturalKey`には、secret valueを含めない。

同じprincipalでsecretをrotationする場合は、secretRefを更新し、古いsecretの失効をSecret Store側で行う。

Credentialのpropertiesへ`value`、`secret`、`token`などの実値を保存しない。

## Secret Storeの境界

Secret StoreはSonobat Coreのworld modelではない。

初期実装では、local development向けのFilesystem adapterだけを用意する。

このadapterは、opaqueなsecretRefと実値を別のroot directoryへ保存する。

```text
~/.sonobat/secrets/
  <opaque-id>
```

directoryは0700、secret fileは0600で作成する。

root directoryはArtifact directoryと分ける。

Artifactのpath検証規則をsecretへ流用しない。

Secret Storeの最小操作は次の三つである。

```text
put(value) -> secretRef
resolve(secretRef, context) -> value
revoke(secretRef, context)
```

local adapterは、暗号化されたenterprise secrets managerの代替ではない。

共有ホストや本番運用では、同じ境界を外部Secret Store adapterへ置き換える。

Repository portや別packageを最初から導入しない。

Secret Storeが二種類以上必要になった時点で、既存Applicationから呼び出す小さなadapter契約を抽出する。

## secretを解決できる主体

通常のEntity queryはsecretを解決しない。

MCPのget、list、summary responseにもsecret valueを含めない。

secret解決は、明示的な処理であり、次の条件を満たす場合だけ許可する。

1. caller contextが対象Engagementへアクセスできる。
2. secretRefが対象EngagementのCredentialから取得されたものである。
3. callerが現在のActionを実行する権限を持つ、または明示的なsecret access policyがある。
4. 解決結果を返すadapterが、response、log、errorへ値を複製しない。

Sonobatは外部コマンドを実行しない。

したがって、secretを実際に使うのは、Actionを実行する外部executorか、明示的に許可されたadapterである。

MCPへsecret resolve toolを最初から公開しない。

必要になった場合も、secret valueを返すのではなく、許可されたexecutor境界へ一時的に渡す方法を優先する。

## Applicationでの防御

MCP toolはsecret inputを受け取る場合があるが、受け取った値を通常のEntity upsertへ渡さない。

Credential登録は次の順序で行う。

1. ApplicationがEngagementとcallerを検証する。
2. Secret Storeへvalueを渡し、secretRefを受け取る。
3. `principal`、`kind`、`secretRef`だけをCredential Entityへ保存する。
4. responseはCredential metadataだけを返す。
5. valueを保持する変数の生存範囲を登録処理内に限定する。

通常のGraph upsertで`properties.value`を受け取った場合は拒否する。

移行期間にlegacy valueを読み取る処理は、内部migrationに限定する。

Entityを返すApplication DTOは、`value`、`secret`、`token`などのlegacy keyをredactする。

RepositoryをMCP handlerから直接呼び出さない。

## ログとエラー

secret value、secretRefの解決結果、Secret Storeのファイル内容をログへ出さない。

エラーにはsecretRefを含めてもよいが、valueとproperties全体は含めない。

次のエラーは、値を返さずに失敗理由だけを表す。

- `SecretRequired`
- `SecretNotFound`
- `SecretAccessDenied`
- `CredentialValueForbidden`
- `SecretStoreUnavailable`

監査記録にはactor、Engagement、Credential ID、操作種別、結果を残す。

監査記録へsecret valueを保存しない。

## 既存データの移行

現行v9 DBでは、Credentialの実値が`entities.props_json`へ保存されている可能性がある。

この値を自動的に削除すると、Secret Storeへの保存失敗時に復旧できない。

次の順序で一件ずつ移行する。

1. DBとArtifactを権限を制限した場所へバックアップする。
2. Credential Entityを抽出し、`properties.value`の有無を確認する。
3. Secret Storeへvalueを保存し、secretRefを生成する。
4. Secret Storeから同じrefを解決できることを確認する。
5. Entity propertiesをprincipal、kind、secretRefだけへ更新する。
6. 更新後のqueryとMCP responseにvalueが含まれないことを確認する。
7. Secret Storeへの保存または検証に失敗した行は更新せず、移行エラーとして報告する。
8. 全行の移行が完了した後、legacy valueを含むDBバックアップを保管方針に従って廃棄または暗号化保管する。

複数のEngagementがある場合、[#63](https://github.com/0x6d61/sonobat/issues/63)の所属mappingを先に確定する。

移行中のlegacy valueは、通常のApplication queryから返さない。

ログやArtifactへ既に複製された可能性がある値は、移行だけでは消えない。

その場合は対象Credentialをrotationし、旧secretをrevokeする。

この移行はEntity schemaだけを変更する場合がある。

新しいmigrationが必要になった場合も、既存migrationを書き換えず新しいversionを追加する。

## APIの最小形

Credential操作は、既存の汎用Graph操作へsecretの特例を混ぜない。

最小のApplication操作は次のとおりである。

```text
registerCredentialMetadata
storeCredentialSecret
rotateCredentialSecret
```

`registerCredentialMetadata`はsecretRefを受け取ってmetadataを保存する。

`storeCredentialSecret`はvalueをSecret Storeへ保存し、secretRefだけを返す。

`rotateCredentialSecret`は新しいrefを作り、Credential Entityを更新する。

通常のqueryには、Credential metadataとsecretRefを返してよい。

secretRef自体をsecret valueと同じ扱いにする運用では、responseからも隠すprojectionを選ぶ。

## テスト計画

Credentialを登録したqueryにsecret valueが含まれないことを確認する。

MCP response、MCP error、アプリケーションログにsecret valueが含まれないことを確認する。

secretRefからvalueを推測できない形式になっていることを確認する。

Engagementの異なるCredentialのsecretRefを解決できないことを確認する。

権限のないactorがsecretをresolveまたはrevokeできないことを確認する。

Secret Storeへの保存に失敗した場合、Credential Entityが中途半端に更新されないことを確認する。

legacy `properties.value`のbackfill後に、通常queryがvalueを返さないことを確認する。

## 非目標

- 暗号化方式の設計
- enterprise Secret Managerの選定
- Sonobatによる外部コマンド実行
- secret valueを含むAction resultの自動解析
- Credentialを独立したGraph外Domainへ移すこと
