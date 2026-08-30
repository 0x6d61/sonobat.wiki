# Evidence Model

このページは、Sonobatがraw evidenceと、その証拠が裏付けるobjectを別々に管理するための最小モデルを定義する。

設計はApplication layer中心の最小構成と、Engagement isolationを前提とする。

関連Issueは[#60](https://github.com/0x6d61/sonobat/issues/60)と[#64](https://github.com/0x6d61/sonobat/issues/64)である。

## 分離する理由

現行のEntity、Relation、Hypothesisは、根拠Artifactを単一の`artifactId`で保持する。

この表現では、一つの主張を複数のファイルで裏付けたり、一つのファイルから複数の主張を導いたりできない。

Artifact自身の保存場所と、Artifactが裏付ける対象は別の情報である。

そのため、raw evidenceを表す**Artifact**と、証拠と対象の関連を表す**EvidenceLink**を分ける。

```text
Artifact
  ├─ EvidenceLink -> Entity
  ├─ EvidenceLink -> Relation
  └─ EvidenceLink -> Hypothesis
```

EvidenceLinkは推論結果を生成しない。

どのArtifactをどのobjectに関連付けるかは、Artifactを解釈したcallerまたはApplication Use Caseが明示する。

## Artifact

Artifactは、Sonobat外に保存したraw evidenceへの参照である。

vNextの最小形は次のとおりである。

```text
Artifact
  id
  engagementId
  uri
  mediaType?
  producedByActionId?
  createdAt
```

`uri`は将来のFilesystem以外の保存先を含めるための名前である。

local filesystem adapterは、現在の相対`path`を`uri`として扱う。

`mediaType`は任意のmetadataであり、Artifactのcontentを解析する規則を意味しない。

`producedByActionId`は、Artifactを生成したActionが分かる場合だけ設定する。

Actionが削除されてもraw evidenceを残せるよう、参照のdelete policyは別に決める。

初期実装では、既存のAction従属とroot-relative pathを維持し、schema拡張時にoptional producerへ広げる。

## EvidenceLink

EvidenceLinkは、Artifactが特定のobjectを支持するという事実を表す。

最小schemaは次のとおりである。

```text
EvidenceLink
  id
  engagementId
  artifactId
  targetType       # entity | relation | hypothesis
  targetId
  createdAt
```

`targetType`と`targetId`は、Entity、Relation、Hypothesisを参照するpolymorphic referenceである。

初期schemaでは、DBの単一外部キーでtargetを表現しない。

ApplicationがtargetTypeごとに存在確認とEngagement一致を行う。

targetごとに別テーブルを作る方式は、target種別が増え、DB側の参照制約が必要になったときに再評価する。

同じArtifactとtargetの重複linkは、次の一意制約で防ぐ。

```text
UNIQUE(engagement_id, artifact_id, target_type, target_id)
```

同じArtifactが複数targetを支持できる。

同じtargetが複数Artifactで支持される。

link自体には「supports」以外の推論強度や信頼度を持たせない。

信頼度や反証はHypothesisのvalidation resultまたは別の明示的な概念として扱う。

## 不変条件

EvidenceLinkの保存前に、Applicationが次を確認する。

1. Artifactが存在する。
2. targetTypeに対応するtargetが存在する。
3. Artifact、target、linkのEngagementが一致する。
4. 対象Engagementがactiveである。
5. 同じlinkがまだ存在しない。

Artifactからtargetへ辿るqueryと、targetからArtifactへ辿るqueryの両方を提供する。

別EngagementのArtifactやtargetを指定した場合、Applicationは`CrossEngagementReference`として拒否する。

Artifact pathのroot検証はFilesystem adapterが行う。

その検証だけではEngagement isolationを保証できないため、Applicationの所属検証も必須とする。

## 削除と訂正

raw evidenceは監査と再検証に使うため、EvidenceLinkが存在するArtifactを通常APIから削除しない。

ArtifactのファイルとDB参照を同時に削除する処理は、初期APIへ追加しない。

誤ったlinkを訂正する処理も、初期実装では公開しない。

訂正要件が生じた場合は、linkの物理削除ではなく`revokedAt`とrevoke理由を追加する案を別Issueで検討する。

この方針なら、現在の証拠判断を後から追跡できる。

## 現行モデルとの対応

現行の`artifacts`テーブルは`id`、`action_id`、`path`を持つ。

現行のEntity、Relation、Hypothesisは、それぞれ単一の`artifact_id`を持つ。

移行期間は、次の順序で新旧を共存させる。

1. EvidenceLinkテーブルを追加する。
2. 既存の`artifact_id`が指すArtifactからEvidenceLinkをbackfillする。
3. 新しいApplication Use CaseはEvidenceLinkへ書き込む。
4. queryはEvidenceLinkを正規の結果とし、legacyの単一参照を互換表示する。
5. backfill件数と参照整合性を確認する。
6. legacy `artifact_id`列と互換表示を後続migrationで削除する。

既存ArtifactはActionからEngagementを導出してbackfillする。

既存Hypothesisは既存の`engagement_id`を使う。

既存EntityとRelationのEngagementが確定していない場合は、[#63](https://github.com/0x6d61/sonobat/issues/63)のmappingを先に完了する。

backfillできない参照を推測でlinkしない。

## APIの最小形

Evidence操作は、Application Use Caseとして次の三つに分ける。

```text
registerArtifact
linkEvidence
listEvidence
```

`registerArtifact`はraw referenceを登録する。

`linkEvidence`はArtifactとtargetの関連を追加する。

`listEvidence`はArtifact起点またはtarget起点で関連を返す。

Artifactのcontent取得やParser実行はCoreの責務にしない。

MCP toolはこれらのUse Caseを呼び出し、pathの入力検証とresponse変換だけを行う。

## テスト計画

一つのArtifactからEntity、Relation、Hypothesisへ複数linkを追加できることを確認する。

一つのtargetへ複数Artifactをlinkできることを確認する。

同じlinkの二重登録が一意制約またはApplicationで拒否されることを確認する。

別EngagementのArtifactとtargetのlinkが拒否されることを確認する。

存在しないtargetTypeまたはtargetIdが拒否されることを確認する。

Artifactの相対path、root外path、シンボリックリンクの検証が従来どおり機能することを確認する。

legacy `artifact_id`からbackfillしたlinkと、元の参照先が一致することを確認する。

## 採用しない案

- ArtifactをEntity、Relation、Hypothesisのpropertiesへ複製する
- targetごとに最初から別々のlinkテーブルを作る
- EvidenceLinkへconfidence scoreやLLMの判断結果を持たせる
- Artifact contentをSQLiteへ取り込む
- linkの訂正を物理削除だけで表す

これらは、raw evidence、参照関係、推論結果の責務を再び一つへ混ぜるため採用しない。
