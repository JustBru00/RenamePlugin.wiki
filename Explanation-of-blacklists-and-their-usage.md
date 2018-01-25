# Explanation of blacklists

Blacklists are used to restrict what materials or text can be used with the commands provided in EpicRename.
These are edited in the config and each have their own bypass permissions.
Blacklists are often more useful than setting permissions for every item but one. It allows you to give your players the `epicrename.rename.materials.*` permission then restrict a few items. This also gives better support for future versions because you don't have to add new permissions after the next update.

### Text Blacklist
The text blacklist currently applies to the following commands: /rename, /lore, and /setloreline.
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
The material blacklist currently applies to the following commands: /rename, /lore, /setloreline, /removeloreline, /glow, and /removeglow.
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
