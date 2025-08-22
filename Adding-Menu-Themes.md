### Creating your Menu Theme's system graphic
![Credit: Proton](https://media.discordapp.net/attachments/1086175732163674142/1363448892129284240/image.png?ex=68a98c3b&is=68a83abb&hm=0deac83d0dfb60c71df9c3566c261e7529ee81ea44f591259f4ed700f5283da9&=&format=webp&quality=lossless&width=1551&height=776)
![Credit: Proton](<img width="160" height="80" alt="image" src="https://github.com/user-attachments/assets/27addb43-4234-419b-8583-e21428fe4fb5" />)
Thanks to Proton for the guide
* Create a `160x80` image or copy a `system` image from your `..\System\` folder
* Using the guide shown above, create your system graphic
* Save the file in `..\System\` and name your file `system_XXX` (replace `XXX` with the ID of your Menu Theme (3, for example)

### Creating your Menu Theme's menubox image
* Create a `224x32` image or copy a `menubox_get` image from your `..\Picture\` folder
* Save the file in `..\Picture\` and name your file `menubox_get_XXX` (replace `XXX` with the ID of your Menu Theme)
* Copy the `Tiled 32x32` section from your system graphic and paste it all across the image
* Copy the `Border` sections from your system graphic and paste it in the edges of the image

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