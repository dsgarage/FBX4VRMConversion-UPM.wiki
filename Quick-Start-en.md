# Quick Start

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────┐
│                   FBX4VRM Conversion Flow                    │
└─────────────────────────────────────────────────────────────┘

    ┌──────────────┐
    │  FBX/Prefab  │
    │  (Humanoid)  │
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │ Quick Export │ ← Tools > FBX4VRM > Quick Export
    └──────┬───────┘
           │
           ▼
    ┌──────────────┐
    │ VRM Exported │
    └──────┬───────┘
           │
     ┌─────┴─────┐
     │           │
     ▼           ▼
┌─────────┐ ┌─────────┐
│ No Issues│ │ Issues  │
└────┬────┘ └────┬────┘
     │           │
     ▼           ▼
┌─────────┐ ┌─────────────────────────────────┐
│ Use VRM │ │      Review & Report            │
└─────────┘ │                                 │
            │  ┌───────────────┐              │
            │  │ Bone Check    │ ← Check bones │
            │  └───────────────┘              │
            │  ┌───────────────┐              │
            │  │ Shader Check  │ ← Check shaders│
            │  └───────────────┘              │
            │  ┌───────────────┐              │
            │  │ Bug Report    │ ← Report issue │
            │  └───────────────┘              │
            └─────────────────────────────────┘
```

## Basic Usage

### 1. Prepare Your Model

- Have a Humanoid-rigged FBX or Prefab ready
- Place it in the scene or select it in the Assets folder

### 2. Open Quick Export

**Tools > FBX4VRM > Quick Export** (Shortcut: `Ctrl+Shift+E`)

### 3. Configure Settings

1. **Export Target**: Select the model to convert
2. **Preset**: Choose a preset for your use case
   - `VRChat` - For VRChat (VRM 0.x)
   - `Cluster` - For Cluster (VRM 1.0)

### 4. Execute Export

Click the **⚡ Export VRM** button

### 5. Check Results

#### If Successful
- A dialog appears showing the output location
- Click "Show in Finder" to open the output folder
- Use the VRM file on your target platform

#### If There Are Issues

After export, you can use these tools to investigate:

##### Bone Check
**Tools > FBX4VRM > Bone Check**
- Visually inspect bone structure issues
- Check T-Pose, bone rotation, hierarchy
- Play animations to verify movement

##### Shader Check
**Tools > FBX4VRM > Shader Check**
- Review material conversion results
- List of unsupported shaders
- MToon conversion details

##### Bug Report
Select "Report Issue" in the export dialog, or
**Tools > FBX4VRM > Bug Report**
- Report issues with screenshots
- Direct feedback to developers

## Next Steps

- [Export Settings](Export-Settings-en) - Detailed setting options
- [Presets](Presets-en) - Creating and managing presets
- [Troubleshooting](Troubleshooting-en) - Common issues and solutions
