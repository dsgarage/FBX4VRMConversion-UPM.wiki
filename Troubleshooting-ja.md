# トラブルシューティング

## よくある問題と解決方法

### インストール関連

#### パッケージがインストールできない

**症状**: Package Managerでエラーが表示される

**解決方法**:
1. Gitがインストールされているか確認
   ```
   git --version
   ```
2. Unityを再起動
3. Package Managerのキャッシュをクリア
   - Windows: `%LOCALAPPDATA%\Unity\cache`
   - Mac: `~/Library/Unity/cache`

#### UniVRMバージョン競合

**症状**: 既存のUniVRMとの競合エラー

**解決方法**:
1. 既存のUniVRMパッケージを削除
2. Unityを再起動
3. FBX4VRMを再インストール

---

### エクスポート関連

#### "Not Humanoid" エラー

**症状**: モデルがHumanoidとして認識されない

**解決方法**:
1. FBXのImport Settingsを確認
2. **Rig** タブで **Animation Type** を **Humanoid** に設定
3. **Apply** をクリック

#### Avatar参照が見つからない

**症状**: Avatarアセットが見つからないエラー

**解決方法**:
1. FBXのImport Settingsを開く
2. **Rig** タブで **Avatar Definition** が正しく設定されているか確認
3. **Configure** ボタンでボーンマッピングを確認

#### 出力ファイルが空になる

**症状**: VRMファイルが0バイト

**解決方法**:
1. UniVRMが正しくインストールされているか確認
2. Consoleでエラーメッセージを確認
3. モデルにSkinnedMeshRendererがあるか確認

---

### マテリアル関連

#### lilToon変換が失敗する

**症状**: マテリアルが正しく変換されない

**解決方法**:
1. lilToonが最新版か確認
2. **Shader Check** ウィンドウで詳細を確認
3. 複雑なシェーダー設定は手動で調整

#### 色が白飛びする

**症状**: VRMビューアーで色が正しく表示されない

**解決方法**:
1. **Enable HDR Clamp** がONになっているか確認
2. マテリアルのEmissionが異常に高くないか確認

#### 透過が正しく動作しない

**症状**: 半透明部分が不透明になる

**解決方法**:
1. **Transparent Mode** を **Transparent** に設定
2. 元のマテリアルのRenderingModeを確認

---

### ボーン関連

#### T-Poseにならない

**症状**: エクスポートしたVRMがT-Poseでない

**解決方法**:
1. **Enable T-Pose Normalization** がONか確認
2. **Bone Check** ウィンドウでポーズを確認
3. 元モデルのボーン回転を確認

#### Armature回転の問題

**症状**: モデルが回転している、または傾いている

**解決方法**:
1. **Enable Armature Rotation Bake** がONか確認
2. FBXのImport Settingsで**Convert Units**を確認
3. 元のBlenderでの軸設定を確認

---

### 表情関連

#### BlendShapeがマッピングされない

**症状**: 表情が認識されない

**解決方法**:
1. BlendShapeの命名規則を確認
2. **Expression Naming Convention** を適切に設定
3. プリセットで**Custom Expression Mappings**を設定

---

### SpringBone関連

#### PhysBoneが変換されない

**症状**: VRChat PhysBoneがVRM SpringBoneに変換されない

**解決方法**:
1. **Enable SpringBone Conversion** がONか確認
2. VRC SDKがインストールされているか確認
3. PhysBoneコンポーネントが正しく設定されているか確認

---

## ログの確認方法

### Consoleウィンドウ
**Window > General > Console** でログを確認

FBX4VRMのログは `[FBX4VRM]` または `[QuickExport]` プレフィックスで出力されます。

### Export Report
エクスポート完了後、**Export Report** ウィンドウで詳細なレポートを確認できます。

---

## バグ報告

問題が解決しない場合は、バグ報告をお願いします：

1. **Tools > FBX4VRM > Bug Report** を開く
2. スクリーンショットを添付
3. 問題の詳細をコメントに記入
4. **送信** をクリック

または、GitHubのIssueで報告：
https://github.com/dsgarage/FBX4VRMConversion-UPM/issues
