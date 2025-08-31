# Common Events
## [E] Effect Logic
### 0002: [E] Equip
* Equips an effect based on the value of `V[0027:Current Effect]`
* Called every time an Effect is equipped, can be manually called to force the player to equip an Effect

### 0003: [E] Pre-Equip
* Called every time an Effect is equipped, right before `CE[0002:[E] Equip]`

### 0004: [E] Unlock
* Unlocks an based on the value of `V[0038:Effect to Unlock]`

### 0005: [E] Count
* Counts number of Effects the player has and stores it in `V[0039:Effect Count]`
* Called every time the player is granted an Effect

## [e] Effects
### 0011-0050: [e] Effect CEs
* Called every time the respective switch is enabled

## [A] Actions
### 0082: [A] NPC kill
* Call when an NPC is interacted with while `V[0028:Holding Weapon]` is ON

### 0083: [A] Drop money
* Gives the player money (1/8 chance by default)
* Called after `CE[0082:[A] NPC kill]`

### 0084: [A] Select mask
* Changes `V[0037:Current Mask]` and the equips associated Mask
* Called when using the Mask select Effect action

# Switches
### 0001-0020: Local Switches
* Switches that any map can use, reset with `CE[0062:[P] Map transition]`

### 0021: Player is Moving
* _**!! DO NOT SET THIS MANUALLY !!**_
* Automatically set to ON when the player is not aligned with a tile and OFF when the player is (Calculated in CE[0065:[P] Check tile aligned])
* Check if this switch is OFF before putting the player in a move route

### 0022: Player in Move Route
* Set this to ON if the player is in a move route and OFF when the move route is over (Use Wait For All Movement)
* Check if this switch is OFF before putting the player in a move route

### 0023: Allow Actions
* Use `CE[0085:[A] Enable actions]` and `CE[0086:[A] Disable actions]` instead of setting this switch's state
* Automatically set to ON in `CE[0085:[A] Enable actions]`
* Automatically set to OFF  in `CE[0086:[A] Disable actions]`

### 0024: [A] Wake Up
* todo

### 0025: is Player Dreaming?
* todo

### 0026: [A] Stop All Movement
* Set to ON to disable all movement
* Set to OFF to enable all movement

### 0027: Enable Alt. Sight
* Set to ON in a `CE[0002:[E] Equip]` branch if your Effect allows the player toAlt. Sight

### 0028: Holding Weapon
* Set to ON in a `CE[0002:[E] Equip]` branch if your Effect allows the player to kill NPCs

### 0029: Player is Sitting
* _**!! DO NOT SET THIS MANUALLY !!**_
* Automatically set to ON when the player is sitting down (`CE[]`)

### 0029: Player is Climbing
* _**!! DO NOT SET THIS MANUALLY !!**_
* Automatically set to ON when the player is climbing on a ladder (`CE[]`)

### 0031-0034: Allow sit from (Direction)
* Set these switches to ON in the seat event before calling `CE[]` to allow the player to sit from those angles
* Automatically set to off when standing up from the seat

### 0035: Player Can Fly
* Set to ON in a `CE[0002:[E] Equip]` branch if your Effect allows the player to fly

### 0036: Player is Invisible
* Used by chaser NPCs to check if they can "see" the player
* Set to ON in a `CE[0002:[E] Equip]` branch if your Effect allows the player to hide from chasers

### 0037: Attract NPC
* todo

### 0038: Repel NPC
* todo

### 0039: World is Dark
* todo

### 0041: Player is Sprinting
* todo

### 0042: Just Toggled Sprint
* todo

### 0043: Just Unlocked Wallpaper
* todo

### 0044-0050: Just Unlocked ---
* todo

### 0051: Change Effect
* todo

### 0052: Use Instructions
* todo

### 0053: Wakeup Animation
* todo

### 0101: Let Player Sprint?
* todo

### 0102: Use Custom Menu?
* todo

### 0103: Using Maniacs Patch?
* todo

### 0104: Disable Notifications
* todo

# Variables
### 0001-0020: Local Variables
* Variables that any map can use, reset with `CE[0062:[P] Map transition]`

### 0021: Player X
* todo

### 0022: < Frame Player X
* todo

### 0023: Player Y
* todo

### 0024: < Frame Player Y
* todo

### 0025: Player Map
* todo

### 0026: < Frame Player Map
* todo

### 0027: Current Effect
* Returns the currently equipped effect

### 0028: Last Effect
* Returns the effect that was previously equipped

### 0029: Player Speed
* todo

### 0030: Player Screen X (TA)
* todo

### 0031: Player Screen Y (TA)
* todo

### 0032: Player Graphic
* todo

### 0033: System Graphic
* todo

### 0034: S. Graphic to Unlock
* todo

### 0035: Player Tile ID
* todo

### 0036: < Frame Player Tile ID
* todo

### 0037: Current Mask
* todo

### 0038: Effect to Unlock
* The value of the Effect you want to unlock, set right before calling `CE[0004:[E] Unlock]`

### 0038: Effect Count
* The amount of Effects the player has

### 0083-0086: Local Effect Vars
* Variables that any Effect can use, reset with `CE[0002:[E] Equip]`

### 0090: Per Dream Random Var
* Variable that is automatically set to 0-255 everytime `CE[0123:[G] Sleep]` is called

# String Variables
### 0001-0020: Local String Variables
* String Variables that any map can use, reset with `CE[0062:[P] Map transition]`

### 0021-0030: System Temp Strings
* String Variables that system CEs use

### 0031: Player Map Name
* Returns the name of the current map
* Automatically set whenever a map is entered `CE[0063:[P] Map entered]`

### 0031: < Frame Player Map Name
* Returns the name of the previous map
* Automatically set whenever a map is entered `CE[0063:[P] Map entered]`

# Code Guidelines
## Event Commands
### Preventing Set Move Route Softlocks (`CE[0292]`)
Set Move Route is notorious for causing softlocks, by following these rules you can prevent most easy softlocks that it can cause.
1. Only run your command if `S[0021:Player is Moving]` and `S[0022:Player in Move Route]` are both OFF
2. Set `S[0022:Player in Move Route]` to ON
3. Run whatever Set Move Routes you need to
4. Below your Set Move Routes, place a Wait for All Movement
5. Finally, Set `S[0022:Player in Move Route]` to OFF

### Comments
todo