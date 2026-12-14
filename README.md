# ARIKA: Smartphone AR Avatars with Inverse Kinematics

[![Unity 6](https://img.shields.io/badge/Unity-6000.0-black?logo=unity)](https://unity.com/releases/unity-6)
[![AR Foundation 6](https://img.shields.io/badge/AR%20Foundation-6.0-blue)](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@6.0/manual/index.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.md)

**ARIKA** is a Unity package that gives a smartphone AR user a full-body avatar, driven only by the phone they are holding. It is the research code behind ARIKA (ISMAR 2022), UniteXR (VRST 2023) and **DPIK** (ISMAR 2025 / Empathic Computing 2026).

<p align="center">
  <a href="https://www.youtube.com/watch?v=lm-q8eDso2Q">▶ Watch the video</a>
</p>

The package contains two tracking techniques:

| | **ARIKA** (single-point IK) | **DPIK** (dual-point IK, "ARIKA 2") |
|---|---|---|
| Tracked input | Phone pose (back camera / world tracking) | Phone pose **and** the user's face (front camera) at the same time |
| Hand | IK hand holds the phone | IK hand holds the phone |
| Head | Looks at the phone | Rotation and facial expressions from face tracking |
| Body position | Estimated from a fixed offset behind the phone | Placed under the tracked face |
| Platforms | iOS (ARKit) and Android (ARCore) | iOS only (ARKit, device with TrueDepth camera and A12 chip or newer) |

On top of tracking, ARIKA adds walking and strafing animations based on how fast the user moves, and gesture emotes (wave, beckon, thumbs up/down, pointing).

## Requirements

- Unity **6000.0.22f1** or newer
- AR Foundation **6.0.3**, ARKit XR Plugin **6.0.2**, ARCore XR Plugin **6.0.2** (installed automatically as dependencies)
- An AR-capable phone. DPIK needs an iPhone or iPad that supports simultaneous world and face tracking.
- Optional: the [Ready Player Me Unity SDK](https://github.com/readyplayerme) for the Ready Player Me and DPIK samples (see the note in the [wiki](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Custom-Avatars-and-Ready-Player-Me))

## Installation

1. In Unity, open **Window → Package Manager**.
2. Click **+ → Add package from git URL…**
3. Paste:

   ```
   https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.git
   ```

   To pin a release, add the tag, for example `https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.git#2.0.3`.

Or add it to `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.vwds.arika": "https://github.com/VWDG-TU-Ilmenau/com.vwds.arika.git#2.0.3"
  }
}
```

Then enable the AR plug-in for your platform in **Project Settings → XR Plug-in Management** (ARKit for iOS, ARCore for Android).

## Quick start (ARIKA)

1. In the Package Manager, select **ARIKA → Samples** and import **ARIKA Sample**.
2. Open `Samples/ARIKA/<version>/ARIKA Sample/Scenes/SampleScene.unity`.
3. Build to your phone, move around, and watch the avatar follow you.

To add ARIKA to your own scene, drag **`Packages/ARIKA/Runtime/Prefabs/ARIKA Avatar.prefab`** into a scene that has an AR Session and an XR Origin. The prefab's `PhoneModel` finds the AR camera by itself. Full walkthrough: [Using ARIKA](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Using-ARIKA).

## Quick start (DPIK)

1. Import the **ARIKA 2 - Face Sample** (and the Ready Player Me SDK).
2. Open `ARIKA2 RPM.unity`, switch the build target to **iOS**, and build to a supported iPhone.

DPIK needs a few more wiring steps (face manager, camera, world anchor). See [Using DPIK](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Using-DPIK).

## Samples

| Sample | What it shows |
|---|---|
| **ARIKA Sample** | Minimal scene with the Y Bot ARIKA avatar following the phone |
| **Ready Player Me Sample** | ARIKA driving an avatar loaded at runtime with `ArikaRpmAvatarLoader` |
| **ARIKA 2 - Face Sample** | DPIK: phone IK plus ARKit face tracking and blend shapes on a Ready Player Me avatar |

## Documentation

The full documentation is in the **[wiki](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki)**:

- [Installation](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Installation)
- [How ARIKA works](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/How-It-Works)
- [Using ARIKA](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Using-ARIKA)
- [Using DPIK](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Using-DPIK)
- [Emotes and gestures](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Emotes-and-Gestures)
- [Custom avatars and Ready Player Me](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Custom-Avatars-and-Ready-Player-Me)
- [Component reference](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Component-Reference)
- [Troubleshooting](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Troubleshooting)
- [Publications](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Publications)

## Citing

If you use ARIKA or DPIK in your research, please cite the matching paper. All papers and BibTeX entries are on the [Publications](https://github.com/VWDG-TU-Ilmenau/com.vwds.arika/wiki/Publications) page.

**ARIKA**

```bibtex
@INPROCEEDINGS{9995369,
  author={Makled, Elhassan and Weidner, Florian and Broll, Wolfgang},
  booktitle={2022 IEEE International Symposium on Mixed and Augmented Reality (ISMAR)},
  title={Investigating User Embodiment of Inverse-Kinematic Avatars in Smartphone Augmented Reality},
  year={2022},
  pages={666-675},
  doi={10.1109/ISMAR55827.2022.00084}
}
```

**DPIK**

```bibtex
@INPROCEEDINGS{11220382,
  author={Makled, Elhassan and Broll, Wolfgang},
  booktitle={2025 IEEE International Symposium on Mixed and Augmented Reality (ISMAR)},
  title={DPIK: User Embodiment of Dual-Point Tracked Avatars Using Hand IK and Face Tracking for Smartphone AR Users},
  year={2025},
  pages={921-931},
  doi={10.1109/ISMAR67309.2025.00100}
}
```

## License

MIT. See [LICENSE.md](LICENSE.md).

Developed by the [Virtual Worlds and Digital Games Group](https://www.tu-ilmenau.de/en/university/departments/department-of-economic-sciences-and-media/profile/institutes-and-groups/group-virtual-worlds-and-digital-games-group), Technische Universität Ilmenau.
