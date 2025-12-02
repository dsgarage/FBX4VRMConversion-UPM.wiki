# インストール

## Unity Package Manager (推奨)

1. **Window > Package Manager** を開く
2. 左上の **+** ボタンをクリック
3. **Add package from git URL...** を選択
4. 以下のURLを入力:

```
https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1
```

5. **Add** をクリック

## manifest.json で直接指定

`Packages/manifest.json` を編集して以下を追加:

```json
{
  "dependencies": {
    "com.dsgarage.fbx4vrmconversion": "https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1"
  }
}
```

## 依存パッケージ

以下のパッケージが自動的にインストールされます:

- UniGLTF
- UniVRM (VRM 0.x)
- VRM10 (VRM 1.0)

## インストール確認

インストールが完了すると、Unityのメニューに以下が追加されます:

- **Tools > FBX4VRM > Quick Export**
- **Tools > FBX4VRM > Export Window**
- **Tools > FBX4VRM > Bone Check**
- **Tools > FBX4VRM > Shader Check**

## トラブルシューティング

### パッケージが見つからない

- GitがインストールされているかPCで確認してください
- Unityを再起動してみてください

### 依存パッケージのエラー

UniVRMのバージョン競合が発生する場合は、既存のUniVRMを削除してから再インストールしてください。
