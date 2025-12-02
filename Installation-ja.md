# インストール

## 方法1: Unity Package Manager (推奨)

> ⚠️ **注意**: この方法にはGitのインストールが必要です

1. **Window > Package Manager** を開く
2. 左上の **+** ボタンをクリック
3. **Add package from git URL...** を選択
4. 以下のURLを入力:

```
https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1
```

5. **Add** をクリック

### Gitがインストールされていない場合

エラーメッセージ:
```
No 'git' executable was found. Please install Git on your system then restart Unity and Unity Hub
```

**解決方法**:
1. Gitをインストール
   - Windows: https://git-scm.com/download/win
   - Mac: https://git-scm.com/download/mac または `brew install git`
2. Unity と Unity Hub を完全に終了して再起動

または、下記の手動インストール方法をご利用ください。

---

## 方法2: UnityPackageからインストール（簡単）

Gitをインストールできない場合はこちらの方法を使用してください。

1. [GitHubリリースページ](https://github.com/dsgarage/FBX4VRMConversion-UPM/releases/tag/v0.0.1) にアクセス
2. **FBX4VRMConversion-v0.0.1.unitypackage** をダウンロード
3. Unityプロジェクトを開く
4. ダウンロードした `.unitypackage` をダブルクリック、またはUnityにドラッグ＆ドロップ
5. Import ダイアログで **Import** をクリック

```
YourProject/
├── Assets/
│   └── FBX4VRMConversion/  ← ここにインストールされます
│       ├── Editor/
│       ├── Runtime/
│       └── ...
├── Packages/
└── ProjectSettings/
```

---

## 方法3: ZIPファイルからPackagesにインストール（UPM形式）

1. [GitHubリリースページ](https://github.com/dsgarage/FBX4VRMConversion-UPM/releases/tag/v0.0.1) にアクセス
2. **FBX4VRMConversion-v0.0.1.zip** をダウンロード
3. ZIPを解凍
4. 解凍したフォルダ `com.dsgarage.fbx4vrmconversion` を `Packages/` フォルダに配置

```
YourProject/
├── Assets/
├── Packages/
│   ├── com.dsgarage.fbx4vrmconversion/  ← ここに配置
│   │   ├── Editor/
│   │   ├── Runtime/
│   │   ├── package.json
│   │   └── ...
│   └── manifest.json
└── ProjectSettings/
```

5. Unityを再起動

---

## 方法4: manifest.json で直接指定

`Packages/manifest.json` を編集して以下を追加:

```json
{
  "dependencies": {
    "com.dsgarage.fbx4vrmconversion": "https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1"
  }
}
```

---

## 依存パッケージ

以下のパッケージが自動的にインストールされます（方法1、4の場合）:

- UniGLTF
- UniVRM (VRM 0.x)
- VRM10 (VRM 1.0)

> **手動インストール（方法2、3）の場合**: 依存パッケージは自動インストールされません。
> 別途UniVRMをインストールしてください: https://github.com/vrm-c/UniVRM/releases

---

## インストール確認

インストールが完了すると、Unityのメニューに以下が追加されます:

- **Tools > FBX4VRM > Quick Export**
- **Tools > FBX4VRM > Export Window**
- **Tools > FBX4VRM > Bone Check**
- **Tools > FBX4VRM > Shader Check**

---

## トラブルシューティング

### パッケージが見つからない

- GitがインストールされているかPCで確認してください
- Unityを再起動してみてください
- [方法2](#方法2-unitypackageからインストール簡単) を試してください

### 依存パッケージのエラー

UniVRMのバージョン競合が発生する場合は、既存のUniVRMを削除してから再インストールしてください。
