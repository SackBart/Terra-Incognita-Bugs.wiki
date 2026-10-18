<img width="1010" height="260" alt="grafik" src="https://github.com/user-attachments/assets/0d062a99-5ac9-43ec-8fd0-5831a965a1cc" />

---

# Alpha Release

Welcome to the Alpha Release Page. <br>
In this page you can find every Information about the Features and how to interact with them.

> [!CAUTION]
> Don't use Reset on the settings, I didn't disable it yet.

# Reporting Bugs
If you found a bug, then refer to this form and report it in the [Issues](https://github.com/SackBart/Terra-Incognita-Bugs/issues) (You need an account for that). [Create an Issue right now](https://github.com/SackBart/Terra-Incognita-Bugs/issues/new). <br>
You can copy and paste this form and fill it out in the issue.

```
## Describe the Issue 

## Expected Behaviour

## Actual Behaviour

## Steps to reproduce

## Additional Files worth sharing
```

# Recommended Commands
Open/Close the Command bar with the Key `F2`

- [Terror Radius](https://github.com/SackBart/Terra-Incognita-Bugs/wiki/Terror-Radius) <br>

- `toggleScavenger [Player] [enabled (1/0)]`  <br>
Let's a player become or not become a Scavenger. 
1: Player -> Scavenger
0: Scavenger -> Player

- `toggleGolem [Player] [enabled (1/0)]`  <br>
Let's a player become or not become a Killer, in that case the Golem.
1: Player -> Golem
0: Golem -> Scavenger

- `startTestsAsync` <br>
Starts all automatic Tests.

> [!NOTE]
> All other Commands are also available, but are not really needed to do debugging. 
> I haven't used them in a while.

> [!NOTE]
> Cmdr, the module I use to execute commands, supports autofill, so you can press Tab to autofill commands

# Map
The Map contains all features we have implemented so far and they're spread around the map. Each Feature contains a Sign and gives a brief description of what it can do.

# Active Features
## Interactions
Scavengers and Killers can Interact with certain stuff. In this case it's the Door, Window and the Tesla Gate.

Each Interaction has a small admin panel to try out more stuff. 
Component Management means to add/remove the logic of the interaction; it will be used to refresh a map.

- **Door** <br>
Scavengers can close the Door and if the Door is closed, it will take 90 seconds for it to go back up, or the Killer destroys it and it goes back up.
You can also manually set a state with the panel **Set state**

- **Tesla Gate** <br>
If you run fast enough, you trigger the Tesla Gate and it will quickly burst a charge, dealing 50hp to all Scavengers and stun the killer inside the sparkles. The Tesla Gate then will have a cooldown of 6 seconds. If a charge didn't hit anyone, it will be ready to burst another charge after 1.5 seconds.

- **Window** <br>
Both Killer and Scavenger can Vault a window. A killer only has one type of vaulting while the Scavenger has 3 (Fast, Medium, Slow)

---

## Zones
Scavengers can change their own status when in different Zones. The Killer can't see them

## Health Buddies
They're here to test out the damage that you can deal as a killer. Health won't be restored 

## Darkness
Darkness is pitch black. As a scavenger, use the key `F` to turn your flashlight on/off. 

## Pupil Light Adjustment
Light Exposure is dependent on how much light is going into your eyes. Try it out!

## Looking back
You can look back as a scavenger, hold the key `Q` to look back

## Terror Radius
The Terror Radius will be applied to the Killer automatically but can also be added to rigs too, try adding it to TerrorRadius and TerrorRadius2

# Passive Features
## Viewport Animations
Both Killer and Scavenger have a First-Person model, which will have their own animations. Currently the killer doesn't have its own Viewport model, so it will be also the Scavenger one.
## UI
Both Killer and Scavenger have a UI that will be enabled when you become one of them