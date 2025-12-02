# Export Settings

## Setting Categories

FBX4VRM has the following setting categories:

1. [Basic Settings](#basic-settings)
2. [Material Conversion](#material-conversion)
3. [Skeleton / Pose](#skeleton--pose)
4. [Expression](#expression)
5. [Physics (SpringBone)](#physics-springbone)
6. [Output Settings](#output-settings)

---

## Basic Settings

### VRM Version
Select the VRM version for output.

| Value | Description | Recommended Use |
|-------|-------------|-----------------|
| VRM 0.x | Traditional VRM format | VRChat, most applications |
| VRM 1.0 | New VRM format | Cluster, latest apps |

> ⚠️ **Note**: VRM 1.0 may have bugs in Avatar construction.

### Preset Name
The name of the preset being used.

---

## Material Conversion

### Enable lilToon Conversion
**Default**: ON

Automatically converts lilToon shaders to MToon shaders.

**Converted properties**:
- Base color / texture
- Normal map
- Emission
- Rim light
- Outline

### Enable HDR Clamp
**Default**: ON

Clamps HDR values (color values exceeding 1.0) to the glTF specification range (0-1).

Without this, colors may appear washed out in VRM viewers.

### Enable Outline Conversion
**Default**: ON

Converts lilToon outline settings to MToon outlines.

### Transparent Mode
Specifies how transparency is handled.

| Mode | Description |
|------|-------------|
| Auto | Follow original shader settings |
| Cutout | Alpha threshold cutout |
| Transparent | Process as semi-transparent |
| Opaque | Force opaque |

---

## Skeleton / Pose

### Enable T-Pose Normalization
**Default**: ON

Normalizes the model to T-Pose. VRM specification requires models to be in standard T-Pose.

### Enable Armature Rotation Bake
**Default**: ON

Bakes Armature (root bone) rotation into the mesh.

Some models have -90 degree rotations on the Armature, which this normalizes.

### Enable Bone Orientation Normalization
**Default**: ON (VRM 1.0)

Normalizes bone orientations to conform to VRM specification. Especially important for VRM 1.0.

---

## Expression

### Enable Expression Auto Mapping
**Default**: ON

Automatically maps BlendShapes to VRM Expressions.

**Auto-recognized expressions**:
- Mouth shapes: aa, ih, ou, E, oh
- Emotions: happy, angry, sad, surprised
- Blink: blink, blink_L, blink_R

### Expression Naming Convention
Specifies the naming convention for BlendShape names.

| Convention | Examples |
|------------|----------|
| Auto | Auto-detect |
| VRChat | vrc.v_aa, vrc.blink |
| Japanese | あ, い, まばたき |
| English | aa, ih, happy, blink |
| ARKit | jawOpen, eyeBlinkLeft |

---

## Physics (SpringBone)

### Enable SpringBone Conversion
**Default**: ON

Converts VRChat PhysBone or DynamicBone to VRM SpringBone.

**Supported sources**:
- VRChat PhysBone (VRC.SDK3)
- DynamicBone
- Existing VRM SpringBone

### Enable Collider Conversion
**Default**: ON

Converts PhysBone/DynamicBone colliders to VRM SpringBone colliders.

---

## Output Settings

### Output Folder
Specifies the output folder for VRM files.

- Relative path: Relative to project folder
- Absolute path: Full path

**Default**: `VRM_Export`

### File Name Mode
Specifies how the output filename is determined.

| Mode | Description | Example |
|------|-------------|---------|
| Auto | Auto-generate from model name | `MyAvatar.vrm` |
| Custom | Use custom filename | Your specified name |
| WithTimestamp | Include timestamp | `MyAvatar_20231201_1234.vrm` |

### Custom File Name
The filename used when `File Name Mode` is set to `Custom`.

---

## Next Steps

- [Presets](Presets-en) - Save settings as presets
- [Troubleshooting](Troubleshooting-en) - When issues occur
