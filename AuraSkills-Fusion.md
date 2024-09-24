# Conditions

## AuraSkill
* Checks if the target player has the required skill level or higher. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| skill | s | The skill to check, [skills list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/skill/Skills.html) | FARMING | 
| level    | value, l| Required level for the skill| 1.0|

* Example: Sends a message to the caster if has at least 100 levels on mining.
```
mySkill:
  Conditions:
    - AuraSkill{level=100; skill=MINING} true
  Skills:
    - message{m="touch grass"}
```

## AuraStat
* Checks if the target player has the required stat level or higher. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| stat | s | The stat to check, [stats list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/stat/Stats.html) | STRENGTH | 
| level    | value, l| Required level for the stat| 1.0|

* Example: Sends a message to the caster if has at least 100 levels on speed.
```
mySkill:
  Conditions:
    - AuraStat{level=100; skill=SPEED} true
  Skills:
    - message{m="Gets the Zoomies!"}
```

## AuraMana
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

## AuraMaxMana
* Checks if the target player has maximum maná. If you use it on a non player entity the condition will returns false.

* Example: Sends a message to the caster if he has maximum maná.
```
mySkill:
  Conditions:
    - AuraMaxMana true
  Skills:
    - message{m="You can use this awesome skill x2"}
```

## AuraLuck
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

# Mechanics

## AddStat
* Adds a stat modifier to a player.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| modifierName| name, n | Name to identify the modifier, cannot be null. |   |
| stat | s | The stat for the modifier, [stats list](https://docs.aurelium.dev/auraskills-api-bukkit/dev/aurelium/auraskills/api/stat/Stats.html) | STRENGTH | 
| value | v | Value for the modifier | 0.0 |
| log | l | Should it be logged in the console when the modifier is applied? | false |

* Example
```
mySkill:
  Skills:
    - AddStat{name=healthBuff; stat=HEALTH; value=50; log=true}
```

## RemoveStat
* Removes a stat modifier from a player. 

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| modifierName| name, n | Name to identify the modifier, cannot be null. |   |
| log | l | Should it be logged in the console when the modifier is applied? | false |

* Example
```
mySkill:
  Skills:
    - RemoveStat{name=healthBuff; log=true}
```

## GiveMana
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

## ConsumeMana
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