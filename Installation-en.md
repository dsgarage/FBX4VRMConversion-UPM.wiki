# Installation

## Method 1: Unity Package Manager (Recommended)

> ⚠️ **Note**: This method requires Git to be installed

1. Open **Window > Package Manager**
2. Click the **+** button in the top left
3. Select **Add package from git URL...**
4. Enter the following URL:

```
https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1
```

5. Click **Add**

### If Git is Not Installed

Error message:
```
No 'git' executable was found. Please install Git on your system then restart Unity and Unity Hub
```

**Solution**:
1. Install Git
   - Windows: https://git-scm.com/download/win
   - Mac: https://git-scm.com/download/mac or `brew install git`
2. Completely close Unity and Unity Hub, then restart

Or use the manual installation methods below.

---

## Method 2: Install from UnityPackage (Easy)

Use this method if you cannot install Git.

1. Go to [GitHub Releases page](https://github.com/dsgarage/FBX4VRMConversion-UPM/releases/tag/v0.0.1)
2. Download **FBX4VRMConversion-v0.0.1.unitypackage**
3. Open your Unity project
4. Double-click the downloaded `.unitypackage` or drag & drop it into Unity
5. Click **Import** in the Import dialog

```
YourProject/
├── Assets/
│   └── FBX4VRMConversion/  ← Installed here
│       ├── Editor/
│       ├── Runtime/
│       └── ...
├── Packages/
└── ProjectSettings/
```

---

## Method 3: Install from ZIP to Packages (UPM Format)

1. Go to [GitHub Releases page](https://github.com/dsgarage/FBX4VRMConversion-UPM/releases/tag/v0.0.1)
2. Download **FBX4VRMConversion-v0.0.1.zip**
3. Extract the ZIP
4. Place the extracted folder `com.dsgarage.fbx4vrmconversion` in the `Packages/` folder

```
YourProject/
├── Assets/
├── Packages/
│   ├── com.dsgarage.fbx4vrmconversion/  ← Place here
│   │   ├── Editor/
│   │   ├── Runtime/
│   │   ├── package.json
│   │   └── ...
│   └── manifest.json
└── ProjectSettings/
```

5. Restart Unity

---

## Method 4: Direct manifest.json Edit

Edit `Packages/manifest.json` and add:

```json
{
  "dependencies": {
    "com.dsgarage.fbx4vrmconversion": "https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1"
  }
}
```

---

## Dependencies

The following packages are automatically installed (Methods 1, 4):

- UniGLTF
- UniVRM (VRM 0.x)
- VRM10 (VRM 1.0)

> **For manual installation (Methods 2, 3)**: Dependencies are NOT automatically installed.
> Install UniVRM separately: https://github.com/vrm-c/UniVRM/releases

---

## Verify Installation

After installation, the following menu items will be available:

- **Tools > FBX4VRM > Quick Export**
- **Tools > FBX4VRM > Export Window**
- **Tools > FBX4VRM > Bone Check**
- **Tools > FBX4VRM > Shader Check**

---

## Troubleshooting

### Package Not Found

- Make sure Git is installed on your computer
- Try restarting Unity
- Try [Method 2](#method-2-install-from-unitypackage-easy)

### Dependency Errors

If you encounter UniVRM version conflicts, remove existing UniVRM packages before reinstalling.
