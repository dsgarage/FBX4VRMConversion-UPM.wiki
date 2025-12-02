# Installation

## Unity Package Manager (Recommended)

1. Open **Window > Package Manager**
2. Click the **+** button in the top left
3. Select **Add package from git URL...**
4. Enter the following URL:

```
https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1
```

5. Click **Add**

## Direct manifest.json Edit

Edit `Packages/manifest.json` and add:

```json
{
  "dependencies": {
    "com.dsgarage.fbx4vrmconversion": "https://github.com/dsgarage/FBX4VRMConversion-UPM.git#v0.0.1"
  }
}
```

## Dependencies

The following packages are automatically installed:

- UniGLTF
- UniVRM (VRM 0.x)
- VRM10 (VRM 1.0)

## Verify Installation

After installation, the following menu items will be available:

- **Tools > FBX4VRM > Quick Export**
- **Tools > FBX4VRM > Export Window**
- **Tools > FBX4VRM > Bone Check**
- **Tools > FBX4VRM > Shader Check**

## Troubleshooting

### Package Not Found

- Make sure Git is installed on your computer
- Try restarting Unity

### Dependency Errors

If you encounter UniVRM version conflicts, remove existing UniVRM packages before reinstalling.
