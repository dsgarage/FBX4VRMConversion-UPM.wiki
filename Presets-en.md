# Presets

## What are Presets?

Presets are a feature to save and reuse export settings. You can quickly apply optimal settings for different purposes (VRChat, Cluster, etc.).

## Default Presets

FBX4VRM includes the following default presets:

### VRChat
Optimized settings for VRChat

| Setting | Value |
|---------|-------|
| VRM Version | 0.x |
| lilToon Conversion | ON |
| SpringBone Conversion | ON |
| Expression Mapping | ON |

### Cluster
Optimized settings for Cluster

| Setting | Value |
|---------|-------|
| VRM Version | 1.0 |
| lilToon Conversion | ON |
| SpringBone Conversion | ON |
| Expression Mapping | ON |

## Creating Presets

### 1. Create as ScriptableObject

1. Right-click in the **Assets** folder
2. Select **Create > FBX4VRM > Export Preset**
3. A new preset asset is created
4. Edit settings in the Inspector

### 2. Preset Configuration Items

#### Preset Info
| Item | Description |
|------|-------------|
| Preset Name | Display name for the preset |
| Description | Description text |
| Tags | Usage tags (VRChat, Cluster, etc.) |

#### Export Settings
| Item | Description |
|------|-------------|
| VRM Version | 0 = VRM 0.x, 1 = VRM 1.0 |
| Output Folder | Output destination folder |
| Disabled Processors | List of processors to disable |

#### Material Settings
| Item | Description |
|------|-------------|
| Enable lilToon Conversion | Enable/disable lilToon conversion |
| Enable HDR Clamp | Enable/disable HDR clamping |

#### Expression Settings
| Item | Description |
|------|-------------|
| Enable Expression Mapping | Enable/disable expression mapping |
| Custom Expression Mappings | Custom mapping settings |

#### SpringBone Settings
| Item | Description |
|------|-------------|
| Enable SpringBone Conversion | Enable/disable SpringBone conversion |

#### VRM Metadata
Default values for metadata embedded in VRM files

| Item | Description |
|------|-------------|
| Title | Avatar name |
| Version | Version |
| Author | Author name |
| Contact Information | Contact info |
| Avatar Permission | Usage permission (Author only/Licensed/Everyone) |
| Commercial Usage | Commercial use (Personal non-profit/Personal profit/Corporate) |

## Using Presets

### In Quick Export

1. Open **Tools > FBX4VRM > Quick Export**
2. Select a preset from the **Preset** dropdown
3. Click **Export VRM**

### Duplicating Presets

Create a new preset based on an existing one:

1. Select the preset asset
2. Press `Ctrl+D` (Windows) or `Cmd+D` (Mac) to duplicate
3. Edit the duplicated preset

## Processor ID List

Processor IDs that can be specified in `Disabled Processors`:

| Processor ID | Function |
|--------------|----------|
| `root_validation` | Root object validation |
| `humanoid_validation` | Humanoid validation |
| `liltoon_detect` | lilToon detection |
| `liltoon_convert` | lilToon→MToon conversion |
| `gltf_value_clamp` | glTF value clamping |
| `pose_freeze` | Pose freeze |
| `bone_orientation` | Bone orientation normalization |
| `expressions_setup` | Expression setup |
| `springbone_convert` | SpringBone conversion |
