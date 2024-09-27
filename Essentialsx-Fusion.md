These mechanics and conditions require [Essentialsx](https://essentialsx.net/downloads.html) plugin to be loaded.

# ◼ Conditions

## ◻ isAfk
* Checks if the player is afk. If you use it on a non player entity the condition will returns false.

* Example: 
```
mySkill:
  Conditions:
    - isAfk true
  Skills:
    #- do something 
```

## ◻ isMuted
* Checks if the player is muted. If you use it on a non player entity the condition will returns false.

* Example: 
```
mySkill:
  Conditions:
    - isMuted true
  Skills:
    #- do something 
```

## ◻ isJailed
* Checks if the player is jailed. If you use it on a non player entity the condition will returns false.

* Example: 
```
mySkill:
  Conditions:
    - isJailed true
  Skills:
    #- do something 
```

## ◻ isFlying
* Checks if the player is flying. If you use it on a non player entity the condition will returns false.

* Example: 
```
mySkill:
  Conditions:
    - isFlying true
  Skills:
    #- do something 
```
## ◻ isVanished
* Checks if the player is vanished. If you use it on a non player entity the condition will returns false.

* Example: 
```
mySkill:
  Conditions:
    - isVanished true
  Skills:
    #- do something 
```

# ◼ Mechanics

## ◻ EssAfk
* Change the player's afk status. Similar to use the command `/afk`.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| set |  | The new value, can be true or false | true |

* Example
```
mySkill:
  Skills:
    - EssAfk{set=true}
```

## ◻ EssFly
* Change the player's flying status. Similar to use the command `/fly`.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| set |  | The new value, can be true or false | true |

* Example
```
mySkill:
  Skills:
    - EssFly{set=true}
```

## ◻ EssVanish
* Change the player's vanish status. Similar to use the command `/vanish`.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| set |  | The new value, can be true or false | true |
| checkPerms | | Before change the vanish status checks if the player has permission "essentials.vanish". | true |

* Example
```
mySkill:
  Skills:
    - EssVanish{set=true}
```

## ◻ EssMute
* Mutes a player. Similar to use the command `/mute <player> <time>`.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| set |  | The new value, can be true or false | true |
| time|  | Time to mute the player | 1h |

* Example
```
mySkill:
  Skills:
    - EssMute{set=true; time=5h}
```

## ◻ EssJail
* Sends a player to jail. Similar to use the command `/jail <player> <jailId> <time>`.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| set |  | The new value, can be true or false | true |
| time |  | Time in jail | 1h |
| jailId |  | The identifier for the jail | jail1 |

* Example
```
mySkill:
  Skills:
    - EssJail{set=true; time=5h; jailId=thePit}
```

## ◻ SetLastLocation
* When a player teleports, essentialsx saves his last position in order to be able to use the `/back` command. This mechanic is used to change that location.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| world |  | name of the world | world |
| x |  |  `x` coord | 0.0 |
| y |  |  `y` coord | 100.0 |
| z |  |  `z` coord | 0.0 |
| yaw |  | Yaw value  | 0 |
| pitch |  | Pitch value | 0 |

* Example
```
mySkill:
  Skills:
    - SetLastLocation{world=hub; y=80;}
```

# ◼ Events

Execute skills on specific events. For this to work you need to **create a skill in your MythicMobs configuration**. The caster of the skill will be the player related to the event.

| Event    | Skill name|
|--------------|--------------|
|JailStatusChangeEvent|onJail|
|MuteStatusChangeEvent|onMute|

* Example: When a player is sent to jail, a stat debuff is given for 5 min and a message is sent to all other players.
```
#addStat and removeStat mechanic needs AuraSkill plugin to work
onJail:
  Skills:
    - message{m="<caster.name> has been sent to jail"} @server
    - Aura{auraName=healthDebuffAura; duration=6000; onStartSkill=startDebuff; onEndSkill=endDebuff;} @self

#AddStat mechanic can be used with negative values to create a debuff effect
startDebuff:
  Skills:
      - AddStat{name=healthdebuff; stat=HEALTH; value=-20;}

endDebuff:
  Skills:
      - RemoveStat{name=healthdeuff;}
```