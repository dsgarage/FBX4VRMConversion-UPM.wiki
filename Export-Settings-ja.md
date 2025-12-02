# エクスポート設定

## 設定カテゴリ

FBX4VRMには以下の設定カテゴリがあります：

1. [基本設定](#基本設定)
2. [マテリアル変換](#マテリアル変換)
3. [骨格・ポーズ](#骨格ポーズ)
4. [表情（Expression）](#表情expression)
5. [物理（SpringBone）](#物理springbone)
6. [出力設定](#出力設定)

---

## 基本設定

### VRM Version
出力するVRMのバージョンを選択します。

| 値 | 説明 | 推奨用途 |
|----|------|---------|
| VRM 0.x | 従来のVRM形式 | VRChat、多くのアプリケーション |
| VRM 1.0 | 新しいVRM形式 | Cluster、最新対応アプリ |

> ⚠️ **注意**: VRM 1.0はAvatar構築にバグがある場合があります。

### Preset Name
使用するプリセットの名前です。

---

## マテリアル変換

### Enable lilToon Conversion
**デフォルト**: ON

lilToonシェーダーをMToonシェーダーに自動変換します。

**変換される項目**:
- ベースカラー / テクスチャ
- ノーマルマップ
- エミッション
- リムライト
- アウトライン

### Enable HDR Clamp
**デフォルト**: ON

HDR値（1.0を超える色値）をglTF仕様の範囲（0-1）にクランプします。

HDRを無効にしないと、VRMビューアーで色が白飛びする場合があります。

### Enable Outline Conversion
**デフォルト**: ON

lilToonのアウトライン設定をMToonのアウトラインに変換します。

### Transparent Mode
透過処理の方法を指定します。

| モード | 説明 |
|--------|------|
| Auto | 元のシェーダー設定に従う |
| Cutout | アルファ閾値で切り抜き |
| Transparent | 半透明として処理 |
| Opaque | 不透明に強制 |

---

## 骨格・ポーズ

### Enable T-Pose Normalization
**デフォルト**: ON

モデルをT-Poseに正規化します。VRM仕様では、モデルは標準的なT-Poseである必要があります。

### Enable Armature Rotation Bake
**デフォルト**: ON

Armature（ルートボーン）の回転をメッシュにベイクします。

一部のモデルではArmatureに-90度などの回転が設定されている場合があり、これを正規化します。

### Enable Bone Orientation Normalization
**デフォルト**: ON (VRM 1.0)

ボーンの向きをVRM仕様に合わせて正規化します。VRM 1.0では特に重要です。

---

## 表情（Expression）

### Enable Expression Auto Mapping
**デフォルト**: ON

BlendShapeを自動的にVRM Expressionにマッピングします。

**自動認識される表情**:
- 口の形: あ(aa)、い(ih)、う(ou)、え(E)、お(oh)
- 感情: 喜び(happy)、怒り(angry)、悲しみ(sad)、驚き(surprised)
- まばたき: blink、blink_L、blink_R

### Expression Naming Convention
BlendShape名の命名規則を指定します。

| 規則 | 例 |
|------|-----|
| Auto | 自動検出 |
| VRChat | vrc.v_aa, vrc.blink |
| Japanese | あ, い, まばたき |
| English | aa, ih, happy, blink |
| ARKit | jawOpen, eyeBlinkLeft |

---

## 物理（SpringBone）

### Enable SpringBone Conversion
**デフォルト**: ON

VRChat PhysBoneまたはDynamicBoneをVRM SpringBoneに変換します。

**対応ソース**:
- VRChat PhysBone (VRC.SDK3)
- DynamicBone
- 既存のVRM SpringBone

### Enable Collider Conversion
**デフォルト**: ON

PhysBone/DynamicBoneのコライダーをVRM SpringBoneコライダーに変換します。

---

## 出力設定

### Output Folder
VRMファイルの出力先フォルダを指定します。

- 相対パス: プロジェクトフォルダからの相対パス
- 絶対パス: フルパスで指定

**デフォルト**: `VRM_Export`

### File Name Mode
出力ファイル名の決定方法を指定します。

| モード | 説明 | 例 |
|--------|------|-----|
| Auto | モデル名から自動生成 | `MyAvatar.vrm` |
| Custom | カスタムファイル名を使用 | 設定した名前 |
| WithTimestamp | タイムスタンプ付き | `MyAvatar_20231201_1234.vrm` |

### Custom File Name
`File Name Mode` が `Custom` の場合に使用されるファイル名です。

---

## 次のステップ

- [プリセット](Presets-ja) - 設定をプリセットとして保存
- [トラブルシューティング](Troubleshooting-ja) - 問題が発生した場合
