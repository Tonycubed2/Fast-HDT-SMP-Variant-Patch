# FSMP (Faster HDT-SMP) patches

Patches for [DaymareOn/hdtSMP64](https://github.com/DaymareOn/hdtSMP64) (Faster HDT-SMP, GPLv3).
Both patches are shipped as unified diffs so they can be reviewed and applied to the matching upstream commit.

## fsmp-4.1.1  (current)

Base: upstream commit `2215ec3` ("chore: bump FSMP to version 4.1.1").

| Change | Files |
|---|---|
| NPC exemption list: NPCs whose name matches a line in `smpExemptions.ini` never get SMP registered (ArmorAttach, SkinSingleHeadGeometry, SkinAllHeadGeometry handlers) | `NPCExemptions.h/.cpp` (new), `ActorManager.cpp`, `main.cpp`, `CMakeLists.txt` |
| SEH guard around the original ActorEquipManager equip call and the BipedAnim attach call: an access violation inside them is logged and treated as a failed call instead of crashing the game | `Hooks.cpp`, `Hooks.h` |

The patch is not runtime specific. FSMP 4.1.1 builds one DLL for SE (1.5.97), AE (1.6.x) and VR; the patch does not change that.

Apply to a clean checkout of 2215ec3:

    git apply patches/fsmp-4.1.1/fsmp-4.1.1-npc-exemptions-and-seh-guards.patch

Install `smpExemptions.ini` to `Data/SKSE/Plugins/hdtSkinnedMeshConfigs/`. If the file is missing, no NPC is exempted.

## fsmp-3.0.4  (archived)

Base: upstream commit `c668c09` ("fix: null-check dynamicData before using it as vertex source (#326)").
Earlier, larger safeguards patch plus the first version of the exemption list. Superseded by fsmp-4.1.1; kept for history.
