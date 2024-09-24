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

# Mechanics