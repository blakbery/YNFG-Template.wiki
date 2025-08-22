### Creating your Menu Theme's graphic
* Save the file in `..\System\` and name your file `system_XXX` (replace `XXX` with the ID of your Menu Theme (3, for example)

### Creating your Menu Theme's menubox image
* Save the file in `..\Picture\` and name your file `menubox_get_XXX` (replace `XXX` with the ID of your Menu Theme)

### Editing CE[0073:[g] Set System Graphic]
* Copy the `Conditional Branch: V[0033:System Graphic] == 1` block
* Paste the block at the end of the list (or whatever numerical order you are following)
* Edit the Conditional Branch and change `1` to the ID of your Menu Theme
* Edit the Change System Graphic command to use your Menu Theme's image

### Editing CE[0102:[N] Bar notification]
* Scroll down and copy the `Conditional Branch: V[0041:System Temp 1] == 1` block
* Paste the block right above the `Show text` comment
* Edit the Conditional Branch and change `1` to the ID of your Menu Theme
* Edit the Show Picture command to your `menubox_get_XXX` image
* Scroll down and copy the `Conditional Branch V[0034:S. Graphic to Unlock] == 1` block
* Paste the block right above the `Call Event` command
* Edit the Conditional Branch and change `1` to the ID of your Menu Theme
* Edit the Change System Graphic command to use your Menu Theme's image
* Edit the Text command to read the name of your Menu Theme (make sure the text is aligned properly!)