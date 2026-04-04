
<img width="1218" height="352" alt="Screenshot 2026-01-21 034445" src="https://github.com/user-attachments/assets/dec2f2b7-e645-48da-959f-bc342b1a1be2" />


---

# Summary
A General Class to make a character for the game

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> newRolePlayer 
**Aliases** <br>
`new`, `rolePlayer`, `n`

**Description** <br>
Makes a new RolePlayer for the player to use

> [!IMPORTANT]
> This command is necessary before using the other commands below

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> destroyRolePlayer 
**Aliases** <br>
`destroy`, `d`, `rolePlayer`, `remove`

**Description** <br>
Removes RolePlayer from the player

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerApplyAvatar
**Aliases** <br>
`apply`, `avatar`, `a`, `applyAvatar`

**Description** <br>
Applies an avatar on the character.
> [!NOTE]
> The command doesn't work back-to-back. <br>
> In order to use another avatar, use `rolePlayerRevertAvatar` and then `rolePlayerApplyAvatar` again

Available Avatars:
- Scavenger
- Butcher

**Arguments** <br>
AvatarName - The avatar to apply

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerRevertAvatar 
**Aliases** <br>
`revert`, `avatar`, `r`, `revertAvatar`

**Description** <br>
Reverts the avatar back to the original character

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerToggleJump
**Aliases** <br>
`toggle`, `jump`, `t`, `j`, `toggleJump`

**Description** <br>
Toggles the jump for the character

**Arguments** <br>
Enabled - If the character can jump

**Permission Level** <br>
Tester

---

# Speed stuff

---

# Information
## Calculation of the speed
n is the amount of haste inside the list

<img width="547" height="114" alt="image" src="https://github.com/user-attachments/assets/7c0de2ac-f571-4c92-a6ea-3aa4e00f5cd1" />

What this means is for each haste with a decimal percentage [1] it gets added to the base speed.

Example: haste1 = 0.5, haste2 = 0.3, baseSpeed = 10

<img width="634" height="151" alt="image" src="https://github.com/user-attachments/assets/141288c7-10d2-4f93-abac-e602953e901d" />


[1] Decimal percentage => 0.5 which is 50% so to go from percentage to decimal, do: x/100, whereas x is the percentage number


## Haste
Each haste has its own identifier (Id) that can be accessed via commands. 

For example if I add 0.5 haste with the Id "Custom", I can later change the value to something else with the same Id. 

You can also add more haste with different Id's. Id's can also be negative.

## BaseSpeed
BaseSpeed is the walkSpeed of the character when no haste is applied. Different behaviours like walk, crouch or run have different base speeds.

> [!IMPORTANT]
> Killers have the behaviour `Walk` and `Run` 
>
> and Scavengers have the behaviour `Walk`, `Run` and `Crouch`
>
> So use that when changing their BaseSpeed! 


# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerToggleWalkSpeed `Not Implemented`
**Aliases** <br>
`toggle`, `walk`, `t`, `w`, `toggleWalkSpeed`

**Description** <br>
Toggles the walk speed. false is 0 WalkSpeed, true is baseWalkSpeed + haste * baseWalkSpeed

**Arguments** <br>
Enabled - If the Character gets the speed adjustment

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerSetSpeed
**Aliases** <br>
`set`, `speed`, `s`, `setSpeed`

**Description** <br>
Sets the walkspeed of the character

> [!WARNING]
> setSpeed will get overwritten by initSpeedAdjustment

**Arguments** <br>
Speed - The speed to set

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerInitSpeedAdjustment
**Aliases** <br>
`init`, `speed`, `role`

**Description** <br>
Initiates the speed adjustment module

> [!IMPORTANT]
> Load an AnimationGroup first. Any Group is possible

**Permission Level** <br>
Tester


# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerRemoveSpeedAdjustment
**Aliases** <br>
`remove`, `speed`, `role`

**Description** <br>
Removes the speed adjustment module

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerSetHaste
**Aliases** <br>
`set`, `rolePlayer`, `haste`

**Arguments** <br>
`ID: string` - The unique id to that haste <br>
`Haste: number` - The additional speed for that player (Decimal percentage)

**Description** <br>
Sets a haste to the player with a unique identifier

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerModifyHaste
**Aliases** <br>
`modify`, `rolePlayer`, `haste`

**Arguments** <br>
`ID: string` - The unique id to that haste <br>
`Haste: number` - The new haste for that player (Decimal percentage)

**Description** <br>
Modifies the haste with the given id for the player

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerRemoveHaste
**Aliases** <br>
`remove`, `rolePlayer`, `haste`

**Arguments** <br>
`ID: string` - The unique id to that haste <br>

**Description** <br>
Removes haste with the given id from the player

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerRemoveAllHaste
**Aliases** <br>
`remove`, `rolePlayer`, `haste`

**Description** <br>
Removes all haste from the player

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerSetBaseSpeed
**Aliases** <br>
`set`, `rolePlayer`, `speed`, `base`

**Arguments** <br>
`Behaviour: string` - The behaviour of the character <br>
`Speed: number` - The speed for that behaviour

**Description** <br>
Sets a base walk speed on the corresponding behaviour

**Permission Level** <br>
Tester

# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerSetDefaultBaseSpeed
**Aliases** <br>
`set`, `rolePlayer`, `default`, `speed`, `base`

**Description** <br>
Sets the base speed back to default

**Permission Level** <br>
Tester