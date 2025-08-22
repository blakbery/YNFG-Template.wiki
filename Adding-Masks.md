### Editing CE[0092:[D] Dev options]
* Edit V[103:Number of Masks] to the number of Masks are in your fangame

### Editing CE[0072:[g] Set Player graphic]
* Copy the Conditional Branch: V[0037:Current Mask] == 1 block
* Paste the block at the end of the `---- Masks` list
* Edit the Conditional Branch and change `1` to the ID of your Mask
* Edit the Change Actor Graphic and Change Actor Faceset to the graphics your Mask will use