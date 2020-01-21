# Explanation of blacklists

Blacklists are used to restrict what materials or text can be used with the commands provided in EpicRename.
These are edited in the config and each have their own bypass permissions.
Blacklists are often more useful than setting permissions for every item but one. It allows you to give your players the `epicrename.{CMD}.material.*` permission then restrict a few items. This also gives better support for future versions because you don't have to add new permissions after the next update.

### Text Blacklist
The text blacklist currently applies to the following commands: /rename, /lore, /setloreline, and /insertloreline.
You can set words or phrases in the config section `blacklists.text`
Text is compared without color codes and in all lower case.
The text blacklist can be bypassed with the permission `epicrename.bypass.textblacklist`.
An example of this:
```
blacklists:
  material:
    - 'DIAMOND_SWORD'
    -
  
  text:
    - 'badword'
    - 'i am from planet minecraft'
```

### Material Blacklist
The material blacklist currently applies to the following commands: /rename, /lore, /setloreline, /removeloreline, /insertloreline, /glow, and /removeglow.
The material blacklist checks against the list found at `blacklists.material` in the config. If the material of the proposed item matches one listed in the config it is blocked. Only exact bukkit materials are accepted. You can find the full list [here.](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) The player can bypass the blacklist with the permission. (`epicrename.bypass.materialblacklist`)
```
blacklists:
  material:
    - 'DIAMOND_SWORD'
    - 'STONE'
    - 'ARROW'
  
  text:
    - 'badword'
    - 'i am from planet minecraft'
```     

### Existing Name Blacklist
The existing name blacklist is located at `blacklists.existingname`. It currently applies to /rename, /lore, /setloreline, /removeloreline, /insertloreline, /glow, and /removeglow. This blacklist checks if the item the player is attempting to edit is already named with one of the names listed in the config. The names are checked without formatting codes and is case insensitive.
Config Example:
```
 #These values are checked without color and are case insensitive.  
  existingname:
    - 'a name that is not case sensitive'
    - 'Voting Token'
```   

### Existing Lore Line Blacklist
The existing lore line blacklist is located at `blacklists.existingloreline`. It currently applies to /rename, /lore, /setloreline, /removeloreline, /insertloreline, /glow, and /removeglow. This blacklist checks if the item the player is attempting to edit already has some text on one of the lines of lore. The text from the config is checked against every line separately without formatting codes and is case insensitive. 
Config Example:
```
 #These values are checked without color and are case insensitive.    
  existingloreline:
    - 'a string of text to check for every lore line that is not case sensitive'
    - 'Worth: $' #To prevent an item such as "Worth $1000" being changed to "Worth $1000000"
```
 

