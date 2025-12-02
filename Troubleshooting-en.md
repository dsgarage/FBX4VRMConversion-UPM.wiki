# Troubleshooting

## Common Issues and Solutions

### Installation Issues

#### Cannot Install Package

**Symptom**: Error displayed in Package Manager

**Solution**:
1. Verify Git is installed
   ```
   git --version
   ```
2. Restart Unity
3. Clear Package Manager cache
   - Windows: `%LOCALAPPDATA%\Unity\cache`
   - Mac: `~/Library/Unity/cache`

#### UniVRM Version Conflict

**Symptom**: Conflict error with existing UniVRM

**Solution**:
1. Remove existing UniVRM packages
2. Restart Unity
3. Reinstall FBX4VRM

---

### Export Issues

#### "Not Humanoid" Error

**Symptom**: Model is not recognized as Humanoid

**Solution**:
1. Check FBX Import Settings
2. Set **Animation Type** to **Humanoid** in the **Rig** tab
3. Click **Apply**

#### Avatar Reference Not Found

**Symptom**: Avatar asset not found error

**Solution**:
1. Open FBX Import Settings
2. Verify **Avatar Definition** is correctly set in the **Rig** tab
3. Check bone mapping with the **Configure** button

#### Output File is Empty

**Symptom**: VRM file is 0 bytes

**Solution**:
1. Verify UniVRM is correctly installed
2. Check Console for error messages
3. Verify model has SkinnedMeshRenderer components

---

### Material Issues

#### lilToon Conversion Fails

**Symptom**: Materials are not converted correctly

**Solution**:
1. Verify lilToon is up to date
2. Check details in **Shader Check** window
3. Manually adjust complex shader settings

#### Colors Are Washed Out

**Symptom**: Colors don't display correctly in VRM viewers

**Solution**:
1. Verify **Enable HDR Clamp** is ON
2. Check if material Emission values are abnormally high

#### Transparency Not Working

**Symptom**: Semi-transparent parts appear opaque

**Solution**:
1. Set **Transparent Mode** to **Transparent**
2. Check original material's RenderingMode

---

### Bone Issues

#### Not in T-Pose

**Symptom**: Exported VRM is not in T-Pose

**Solution**:
1. Verify **Enable T-Pose Normalization** is ON
2. Check pose in **Bone Check** window
3. Verify original model's bone rotations

#### Armature Rotation Problems

**Symptom**: Model is rotated or tilted

**Solution**:
1. Verify **Enable Armature Rotation Bake** is ON
2. Check **Convert Units** in FBX Import Settings
3. Verify axis settings in original Blender file

---

### Expression Issues

#### BlendShapes Not Mapped

**Symptom**: Expressions are not recognized

**Solution**:
1. Check BlendShape naming conventions
2. Set appropriate **Expression Naming Convention**
3. Configure **Custom Expression Mappings** in preset

---

### SpringBone Issues

#### PhysBone Not Converted

**Symptom**: VRChat PhysBone not converted to VRM SpringBone

**Solution**:
1. Verify **Enable SpringBone Conversion** is ON
2. Verify VRC SDK is installed
3. Verify PhysBone components are correctly configured

---

## Checking Logs

### Console Window
Check logs in **Window > General > Console**

FBX4VRM logs are output with `[FBX4VRM]` or `[QuickExport]` prefix.

### Export Report
After export completion, check detailed reports in the **Export Report** window.

---

## Bug Reports

If issues persist, please submit a bug report:

1. Open **Tools > FBX4VRM > Bug Report**
2. Attach screenshots
3. Describe the issue in comments
4. Click **Send**

Or report on GitHub Issues:
https://github.com/dsgarage/FBX4VRMConversion-UPM/issues
