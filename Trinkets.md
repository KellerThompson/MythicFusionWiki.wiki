# ◼ Description
_In World of Warcraft, trinkets are special items that players equip to gain unique bonuses or powerful abilities. These can provide passive stat boosts or grant effects, such as healing, damage increases, or utility abilities, enhancing combat and gameplay strategy._ That was my inspiration for create this system.

The `Trinket System` allows players to trigger specific skills by having designated MythicMobs items in their inventory. Each trinket is linked to a predefined skill that activates automatically if the item is present.

* By default the trinket system checks on player inventory every 200 ticks (10 sec), this can be changed in the config.yml file. 
* You also can enable the searching on shulkers in player's inventory. 
* The trinket system can be disable on the config file. 
* All executed skills by trinkets takes the **player as the caster**.

## ◻ Example
The way to configure a trinket is easy. 
* First create the item you want on your MythicMobs config and the skill that it will activate.
```
#Item example

shinyDiamond:
  Id: DIAMOND
  Display: '<gradient:#00ff00:#00ffff>Diamante Brillante</gradient>'
  Lore:
    - ''
    - '&7A diamond that consumes &b5 mana points'
    - '&7 every &e10 sec&7 and grants regeneration.'
  Enchantments:
    - DURABILITY:1
  Hide:
    - ATTRIBUTES
    - ENCHANTS
```
```
#Skill example

regenBuff:
  Conditions:
    - AuraMana{value=5} true
  Skills:
    - ConsumeMana{mana=5} @self
    - potion{type=REGENERATION; duration=240; level=0} @self
```

* Now you just have to add in the **MythicFusion config file**, on the List section, the pair `MythicType: "SkillName"`, just like this.
```
  List:
    myMythicMobItem: "skillToActivate"
    shinyDiamond: "regenBuff"
```

Use the command `/mf reload` to reload the list of trinket. With this, if the player has a shiny diamond in his inventory and if he has at least 5 mana points, he will get regeneration effect.