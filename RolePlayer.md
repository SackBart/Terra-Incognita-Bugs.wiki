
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

**Permission Level** <br>
Tester


# <img width="25" height="25" alt="MethodBlock" src="https://github.com/user-attachments/assets/c77cfb71-6b55-4361-8442-1bb2ea1cb5bb" /> rolePlayerRemoveSpeedAdjustment
**Aliases** <br>
`remove`, `speed`, `role`

**Description** <br>
Removes the speed adjustment module

**Permission Level** <br>
Tester