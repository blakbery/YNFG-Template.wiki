# I've gone over the Effect/Unlockables limit! How do I get more?
## Effects
### Editing CE[0004:[E] Unlock]
*Add a Conditional Branch above `S[V[0041:System Temp 1]] = ON` that checks for if `V[0041:System Temp 1] >= 201`
* Set `V[0041:System Temp 1]` to `V[0038:Effect to Unlock] + 750`. This will now set unlock switches for Effects past 50 from `V[801]`
* Make sure you write down where the new Effect ID list should end, for example, `V[801]` to `V[850]` will give you +50 Effect slots

### Editing CE[0005:[E] Count]
todo

## Menu Themes
todo

## Masks
todo

## Wallpapers
todo
