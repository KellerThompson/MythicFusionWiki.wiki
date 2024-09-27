These mechanics and conditions require [AuraSkills](https://www.spigotmc.org/resources/auraskills.81069/) plugin to be loaded. 

# ◼ Conditions

## ◻ AuraSkill
* Checks if the target player has the required skill level or higher. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| skill | s | The skill to check. [Skill list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/skill/Skills.html) | FARMING | 
| level    | value, l| Required level for the skill| 1.0|

* Example: Sends a message to the caster if has at least 100 levels on mining.
```
mySkill:
  Conditions:
    - AuraSkill{level=100; skill=MINING} true
  Skills:
    - message{m="touch grass"}
```

## ◻ AuraSkillAverage
* Checks if the target player has the required average skill level or higher. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| level    | value, l, average, av | Required average skill level | 1.0|

* Example: Sends a message to the caster if has at least 100 levels on mining.
```
mySkill:
  Conditions:
    - AuraSkillAverage{level=500;} true
  Skills:
    - message{m="touch grass"}
```

## ◻ AuraStat
* Checks if the target player has the required stat level or higher. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| stat | s | The stat to check. [Stat list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/stat/Stats.html) | STRENGTH | 
| level    | value, l| Required level for the stat| 1.0|

* Example: Sends a message to the caster if has at least 100 levels on speed.
```
mySkill:
  Conditions:
    - AuraStat{level=100; skill=SPEED} true
  Skills:
    - message{m="Gets the Zoomies!"}
```

## ◻ AuraMana
* Checks if the target player has the required maná. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| mana | value, m | Required maná | 10 |

* Example: Sends a message to the caster if has at least 10 maná.
```
mySkill:
  Conditions:
    - AuraMana{m=10} true
  Skills:
    - message{m="You can use this awesome skill"}
```

## ◻ AuraMaxMana
* Checks if the target player has maximum maná. If you use it on a non player entity the condition will returns false.

* Example: Sends a message to the caster if he has maximum maná.
```
mySkill:
  Conditions:
    - AuraMaxMana true
  Skills:
    - message{m="You can use this awesome skill x2"}
```

## ◻ AuraLuck
* Similar to [chance mechanic]() but it's based on the luck stat, you can use a factor to determine how much the probability of winning increases for each level of luck. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| factor | f | With a factor of 100 each level of luck increases the probability by 1%. Change it according to your needs. | 100.0 |
| minLuck | ml | You can also set a minimum winning percentage, useful in case the player's luck level (divided by the factor) does not reach a minimum value. Remember that the value must be a number between `0.0 and 1.0`. | 0.0 |

* Example: With a factor of 50, each level of luck increases the probability of winning by 2%. The player needs to have at least 25 levels of luck to have a 50% chance of winning.
```
mySkill:
  Conditions:
    - AuraLuck{factor=50; minLuck=0.01} true
  Skills:
    - message{m="good luck!"}
```

# ◼ Mechanics

## ◻ AddStat
* Adds a stat modifier to a player.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| modifierName| name, n | Name to identify the modifier, cannot be null. |   |
| stat | s | The stat for the modifier. [Stat list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/stat/Stats.html) | STRENGTH | 
| value | v | Value for the modifier | 0.0 |
| log | l | Should it be logged in the console when the modifier is applied? | false |

* Example
```
mySkill:
  Skills:
    - AddStat{name=healthBuff; stat=HEALTH; value=50; log=true}
```

## ◻ RemoveStat
* Removes a stat modifier from a player. 

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| modifierName| name, n | Name to identify the modifier, cannot be null. |   |
| log | l | Should it be logged in the console when the modifier is removed? | false |

* Example
```
mySkill:
  Skills:
    - AddStat{name=healthBuff; stat=HEALTH; value=50; log=true}
    - delay 200
    - RemoveStat{name=healthBuff; log=true}
```

## ◻ GiveMana
* Gives some maná to the player. 

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| mana | value, m | Maná to give | 10  |

* Example
```
mySkill:
  Skills:
    - GiveMana{m=50}
```

## ◻ ConsumeMana
* Consumes some maná from the player. 

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| mana | value, m | Maná to consume | 10  |

* Example
```
mySkill:
  Skills:
    - ConsumeMana{m=50}
```

## ◻ AuraSkillXP
* Gives the player experience for a specific skill.  

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| skill | s | The skill. [Skill list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/skill/Skills.html) | FARMING |
| xp | value, v | Amount of experience to give. The total amount of experience is affected by the player's active multipliers. | 1.0 |
| log | l | Should it be logged in the console? | false |

* Example: Maybe give some xp after killing a mob `@Trigger ~onDeath` wink wink
```
mySkill:
  Skills:
    - AuraSkillXP{xp=10; log=true; skill=MINING}
```

## ◻ AuraDamage
* Similar to [damage mechanic](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/skills/mechanics/damage), the difference is that the amount is determined by the level of a specific stat.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| stat | s | The stat. [Stat list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/stat/Stats.html) | STRENGTH | 
| maxAmount | limit | The maximum value of the amount of damage to be considered. It works to prevent a player from doing exaggerated damage if he has a very high stat. | 100.0
| minAmount | min | The minimum value of the amount of damage to be considered. | 0.1 |
| percentage | p | The stat percentage to be considered for the amount of damage. | 1.0 |

* Example: Damages nearby entities by 50% of their stat health.
```
mySkill:
  Skills:
    - AuraDamage{stat=HEALTH; p=0.5} @EIR{r=5}
```

# ◼ Events

Execute skills on specific events. For this to work you need to **create a skill in your MythicMobs configuration**. The caster of the skill will be the player related to the event.

| Event    | Skill name|
|--------------|--------------|
|SkillLevelUpEvent|onSkillLevelUp|
|ManaAbilityActivateEvent|onManaAbilityActivate|
|ManaAbilityRefreshEvent|onManaAbilityRefresh|

* Example: When a player levels up a skill a stat boost is given for 5 min.
```

onSkillLevelUp:
  Skills:
    - Aura{auraName=healthBuffAura; duration=6000; onStartSkill=startBuff; onEndSkill=endBuff;} @self

startBuff:
  Skills:
      - AddStat{name=healthBuff; stat=HEALTH; value=50;}

endBuff:
  Skills:
      - RemoveStat{name=healthBuff;}
```