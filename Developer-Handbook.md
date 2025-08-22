## Common Events
### 0002: [E] Equip
Equips an effect based on the value of `V[0027:Current Effect]`
Called every time an Effect is equipped, can be manually called too

### 0003: [E] Pre-Equip
Called every time an Effect is equipped, right before `CE[0002:[E] Equip]`

### 0004: [E] Unlock
Unlocks an based on the value of `V[0038:Effect to Unlock]`

## Switches
### 0001 - 0020: Local Switches
Switches that any map can use, reset with `CE[0062:[P] Map transition]`

## Variables
## 0001 - 0020: Local Variables
Variables that any map can use, reset with `CE[0062:[P] Map transition]`

### 0027: Current Effect
Returns the currently equipped effect

### 0028: Last Effect
Returns the effect that was previously equipped

### 0038: Effect to Unlock
The value of the Effect you want to unlock, set right before calling `CE[0004:[E] Unlock]`

## String Variables
### 0001 - 0020: Local String Variables
String Variables that any map can use, reset with `CE[0062:[P] Map transition]`
