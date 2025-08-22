# I've gone over the Effect/Unlockables limit! How do I get more?
## Effects
### Editing the Items tab
* Change the Maximum Number from `100` to any higher multiple of `2` (e.g. `200`, for 50 more effects)

### Editing CE[0004:[E] Unlock]
* Add a Conditional Branch above `S[V[0041:System Temp 1]] = ON` that checks for if `V[0041:System Temp 1] >= 201`
* Add `600` to `V[0041:System Temp 1]`. This will now set unlock switches for Effects past 50 from `V[801]` (201+600=801)
* Add whatever amount of effects slots you want (e.g. 50) to `V[0038:Effect to Unlock]`.
<img alt="limit_effect_1" src="https://github.com/user-attachments/assets/160006ba-a68c-48ca-b4a8-4c31e4652310" />
* Make sure you write down where the new Effect ID list should end. (e.g. `V[801]` to `V[850]` for 50 more effect slots)

### Editing CE[0005:[E] Count]
todo

## Menu Themes
todo

## Masks
todo

## Wallpapers
todo
