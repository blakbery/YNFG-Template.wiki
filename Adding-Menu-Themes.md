### Creating your Menu Theme's system graphic
<img alt="proton_guide" src="https://github.com/user-attachments/assets/fbb1b25b-45c6-4af6-994b-c18442c786aa" />
(Thanks to Proton for the image)


* Create a `160x80` image or copy a `system` image from your `..\System\` folder
* Using the guide shown above, create your system graphic
* Save the file in `..\System\` and name your file `system_XXX` (replace `XXX` with the ID of your Menu Theme (3, for example)

### Creating your Menu Theme's menubox_get image
<img alt="menubox_guide" src="https://github.com/user-attachments/assets/d0d4950d-d622-4bce-adbb-7a806f89ab4b" />

* Create a `224x32` image or copy a `menubox_get` image from your `..\Picture\` folder
* Save the file in `..\Picture\` and name your file `menubox_get_XXX` (replace `XXX` with the ID of your Menu Theme)
* Copy the `Tiled 32x32` section from your system graphic and paste it all across the image
* Copy the `Border` sections from your system graphic and paste it in the edges of the image

### Creating your Menu Theme's menubox_preview image
<img alt="menubox_preview_guide" src="https://github.com/user-attachments/assets/dbcd37aa-a6e2-46a1-a020-31aaf72264b2" />

* Create a `32x32` image or copy a `menubox_preview` image from your `..\Picture\` folder
* Save the file in `..\Picture\` and name your file `menubox_preview_XXX` (replace `XXX` with the ID of your Menu Theme)
* Copy the `Tiled 32x32` section from your system graphic and paste it all across the image
* Copy the `Border` sections from your system graphic and paste it in the edges of the image


### Editing CE[0092:[D] Dev options]
* Edit V[102:Number of Systems] to the number of Menu Themes are in your fangame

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
* go to https://ko-4.club/guide/ynfg/textcenter and follow the steps
* Edit the Text command to read the name of your Menu Theme on the second line

### Creating an Event that unlocks your Menu Theme
* Set `V[0034: S. Graphic to Unlock]` to your Menu Theme's ID
* Add a Call Event that calls `CE[0074:[g] Unlock System graphic]`
* Add a page 2 and set the condition to `Switch[200+Menu Theme ID]` (Menu Theme unlock switches start at `V[201:[gU] Default]` and end at `V[300]`)