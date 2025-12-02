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

---

## Method 2: Manual Installation from ZIP

Use this method if you cannot install Git.

1. Go to [GitHub Releases page](https://github.com/dsgarage/FBX4VRMConversion-UPM/releases/tag/v0.0.1)
2. Download **FBX4VRMConversion-v0.0.1.zip**
3. Extract the ZIP
4. Place the extracted folder at `Packages/com.dsgarage.fbx4vrmconversion`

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

## Method 3: Direct manifest.json Edit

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

The following packages are automatically installed:

- UniGLTF
- UniVRM (VRM 0.x)
- VRM10 (VRM 1.0)

> **For manual installation (Method 2)**: Dependencies are NOT automatically installed.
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
- Try [Method 2](#method-2-manual-installation-from-zip)

### Dependency Errors

If you encounter UniVRM version conflicts, remove existing UniVRM packages before reinstalling.
