# プリセット

## プリセットとは

プリセットは、エクスポート設定を保存・再利用するための機能です。用途別（VRChat、Cluster等）に最適な設定を素早く適用できます。

## デフォルトプリセット

FBX4VRMには以下のデフォルトプリセットが含まれています：

### VRChat
VRChat向けの最適化設定

| 設定 | 値 |
|------|-----|
| VRM Version | 0.x |
| lilToon Conversion | ON |
| SpringBone Conversion | ON |
| Expression Mapping | ON |

### Cluster
Cluster向けの最適化設定

| 設定 | 値 |
|------|-----|
| VRM Version | 1.0 |
| lilToon Conversion | ON |
| SpringBone Conversion | ON |
| Expression Mapping | ON |

## プリセットの作成

### 1. ScriptableObjectとして作成

1. **Assets** フォルダで右クリック
2. **Create > FBX4VRM > Export Preset** を選択
3. 新しいプリセットアセットが作成されます
4. Inspectorで設定を編集

### 2. プリセット設定項目

#### Preset Info
| 項目 | 説明 |
|------|------|
| Preset Name | プリセットの表示名 |
| Description | プリセットの説明文 |
| Tags | 用途タグ（VRChat, Cluster等） |

#### Export Settings
| 項目 | 説明 |
|------|------|
| VRM Version | 0 = VRM 0.x, 1 = VRM 1.0 |
| Output Folder | 出力先フォルダ |
| Disabled Processors | 無効化するProcessor一覧 |

#### Material Settings
| 項目 | 説明 |
|------|------|
| Enable lilToon Conversion | lilToon変換の有効/無効 |
| Enable HDR Clamp | HDRクランプの有効/無効 |

#### Expression Settings
| 項目 | 説明 |
|------|------|
| Enable Expression Mapping | 表情マッピングの有効/無効 |
| Custom Expression Mappings | カスタムマッピング設定 |

#### SpringBone Settings
| 項目 | 説明 |
|------|------|
| Enable SpringBone Conversion | SpringBone変換の有効/無効 |

#### VRM Metadata
VRMファイルに埋め込むメタデータのデフォルト値

| 項目 | 説明 |
|------|------|
| Title | アバター名 |
| Version | バージョン |
| Author | 作者名 |
| Contact Information | 連絡先 |
| Avatar Permission | 利用許諾（本人のみ/許可者のみ/全員） |
| Commercial Usage | 商用利用（個人非営利/個人営利/法人） |

## プリセットの使用

### Quick Exportで使用

1. **Tools > FBX4VRM > Quick Export** を開く
2. **Preset** ドロップダウンからプリセットを選択
3. **Export VRM** をクリック

### プリセットの複製

既存のプリセットをベースに新しいプリセットを作成：

1. プリセットアセットを選択
2. `Ctrl+D`（Windows）または `Cmd+D`（Mac）で複製
3. 複製したプリセットを編集

## Processor ID一覧

`Disabled Processors` で指定できるProcessor IDの一覧：

| Processor ID | 機能 |
|--------------|------|
| `root_validation` | ルートオブジェクト検証 |
| `humanoid_validation` | Humanoid検証 |
| `liltoon_detect` | lilToon検出 |
| `liltoon_convert` | lilToon→MToon変換 |
| `gltf_value_clamp` | glTF値クランプ |
| `pose_freeze` | ポーズ固定 |
| `bone_orientation` | ボーン向き正規化 |
| `expressions_setup` | Expression設定 |
| `springbone_convert` | SpringBone変換 |
