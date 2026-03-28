<img width="1221" height="250" alt="Screenshot 2026-03-27 173456" src="https://github.com/user-attachments/assets/b1c830b9-1a93-4da6-8ec7-b3958fc9be3d" />

---

# Summary
Giving terror radius's to rigs and hearing them when getting close to it.

# Explanation on the terror radius
<img width="670" height="638" alt="grafik" src="https://github.com/user-attachments/assets/194bc5d9-52dc-453f-84b9-d667f30070ea" />


### Summary
A terror radius has 3 layers. And the 3rd layer is on the target/rig.

### General description
The Layer x Start is an attribute used to determine the size of each layer so you can view the layer start variable from outside to inside.

### Additional information
The blue highlighted area is the scope of each layer from 0 to 1. That is used to determine the volume of each sound on strategy LAYER: Base volume * scope = Real volume <br>
That scope exceeds outside the layer too so you'll still get the scope 1 on layer 1 when you're on layer 2 or 3. That's why all layer sounds will play when on layer 3

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> showTerrorRadius
**Aliases** <br>
`show`, `t`, `terror`

**Description** <br>
Shows a debug area of all terror radius's

> [!IMPORTANT]
> This is only a snapshot of the current state!
>
> When changing multipliers or the config of the terror radius, run this command again to see the changes.

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> hideTerrorRadius
**Aliases** <br>
`hide`, `t`, `terror`

**Description** <br>
Hides the debug area of all terror radius's

**Arguments** <br>

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> terrorRadiusAddTargetRig
**Aliases** <br>
`add`, `target`, `t`, `terror`  

**Description** <br>
Adds a Rig to the terror radius list to hold a terror radius

**Arguments** <br>
`Rig Name: string` - The name of the Rig

> [!IMPORTANT]
> You can only give rigs a terror radius including yourself. The name "Rig" doesn't work or is unstable.

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> terrorRadiusAdjustMultiplier
**Aliases** <br>
`adjust`, `target`, `t`, `terror`

**Description** <br>
Adjusts the multiplier of a target

**Arguments** <br>
`Rig Name: string` - The rig to change the multiplier <br>
`Factor: number` - The factor to modify

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> terrorRadiusRemoveTargetRig
**Aliases** <br>
`remove`, `target`, `t`, `terror`

**Description** <br>
Removes a rig from the Terror Radius. Must be the name of the rig

**Arguments** <br>
`Rig Name: string` - The name of the rig

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> terrorRadiusSetConfig
**Aliases** <br>
`set`, `config`, `target`, `t`, `terror`

**Description** <br>
Sets a config for the global terror radius

**Arguments** <br>
- `MAX_VOLUME`: How loud one layer can be on max <br>
- `RADIUS_START`: When the layer starts relative to the target that holds the terror radius. Condition: L3_end < L3 < L2 < L1 <br>
- `RADIUS_END_L3`: Where the whole terror radius ends <br>
- `SOUND_ID`: Every sound id. Only the number is required <br>
- `STRATEGY`: How the terror radius is going to be played. Available: LAYER, FADE, DEFAULT <br>

Arguments to pass:
| Attribute | Value |
|---|---|
| MAX_VOLUME_L1 | number  |
| MAX_VOLUME_L2 | number  |
| MAX_VOLUME_L2 | number  |
| RADIUS_START_L1 | number |
| RADIUS_START_L2 | number |
| RADIUS_START_L3 | number |
| RADIUS_END_L3 | number |
| SOUND_ID_L1 | number |
| SOUND_ID_L2 | number |
| SOUND_ID_L3 | number |
| STRATEGY | string |

Strategy meaning:

| Strategy | Meaning |
|---|---|
| FADE | All sounds have their independent sound, so only one sound will play on each layer |
| LAYER | The layer sounds stack with each other, so all sounds will play on Layer 3 |
| DEFAULT | Ignores all passed attributes and uses the default config |

> [!IMPORTANT]
> There's certain checks that a config will pass:
> 
> RADIUS_START_L1 >= RADIUS_START_L2 >= RADIUS_START_L3 >= RADIUS_END_L3
>
> STRATEGY is FADE, LAYER or DEFAULT
>
> If one of these conditions are not fulfilled, the whole command will be abandoned. <br>
> To change a simple mistake, go to the terminal and press arrow up to get the last command that you executed!

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> terrorRadiusSetDefaultConfig
**Aliases** <br>
`set`, `default`, `config`, `t`, `terror`

**Description** <br>
Sets the terror radius to the default one

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> toggleTerrorRadius
**Aliases** <br>
`toggle`, `t`, `terror`

**Description** <br>
Allows you to enable/disable the terror radius for yourself only

**Arguments** <br>
`enabled: boolean` - Whether it should be enabled or not

**Permission Level** <br>
Tester