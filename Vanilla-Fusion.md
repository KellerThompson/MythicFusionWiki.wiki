These mechanics and conditions only need [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-free-version-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/) plugin to be loaded.

# ◼ Conditions

## ◻ hasExpired
* A condition that checks if the given date has expired. Useful for limited time skills or events.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| date | d | The given date to check | 31-12-2000 23:00:00 |
| format | t | Format for the date, basically you can use any format supported by [SimpleDateFormat Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/SimpleDateFormat.html) | MM-dd-yyyy HH:mm:ss |
| zoneId| z | A time-zone ID, use any ID supported by [ZoneId Class](https://docs.oracle.com/javase/8/docs/api/java/time/ZoneId.html) or see this [list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).  | America/New_York |

* Example: Send a message to the caster if the date has expired.
```
mySkill:
  Conditions:
    - hasExpired{date=31-12-2000 23:00:00} true
  Skills:
    - message{m="too late :c"}
```

## ◻ timePlayed
* A simple condition that checks for the hours a player has played. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| hours | h, time, t | Playing hours | 1.0 |

* Example: Send a message to the caster if has at least 100 hours of game time.
```
mySkill:
  Conditions:
    - timePlayed{h=100} true
  Skills:
    - message{m="touch grass"}
```

## ◻ sameWorld
* A simple condition that checks if the caster and the target are in the same world. At the time I made this condition, the [distance](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/conditions/distance) condition returned an error if the caster and the target were in different worlds, it had no other purpose.

* Example
```
mySkill:
  Conditions:
    - sameWorld true
  Skills:
    - message{m="yeah, same world idk"}
```

# ◼ Mechanics

## ◻ DiscordWeebHook
* Send a message to a discord using weebhooks, the message to send need to be stored as a `json` file in `server/plugins/MythicFusion/discord/`. You can use a page as [discohook.org](https://discohook.org/) to fully edit a message and get the json data.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| webhook | url | The weebhook url | https://discord.com/api/webhooks/xxxx |
| json | file | The name of the file, do not include the extension .json| example |

* Example
```
#Make sure to use your weebhook url
mySkill:
  Skills:
    - DiscordWeebHook{url=https://discord.com/api/webhooks/000yourUrl0000; file=myFile}
```

# ◼ Events

Execute skills on specific events. For this to work you need to **create a skill in your MythicMobs configuration**. The caster of the skill will be the player related to the event.

| Event    | Skill name|
|--------------|--------------|
|PlayerRespawnEvent|onPlayerRespawn|
|RaidTriggerEvent|onRaidTrigger|
|PlayerChangedWorldEvent|onPlayerChangedWorld|
|PlayerJoinEvent|onPlayerJoin|

* Example: When a player starts a raid, a stat boost is given for 5 min and a message is sent to all other players.
```
#addStat and removeStat mechanic needs AuraSkill plugin to work
onRaidTrigger:
  Skills:
    - message{m="<caster.name> has triggerd a raid"} @server
    - Aura{auraName=healthBuffAura; duration=6000; onStartSkill=startBuff; onEndSkill=endBuff;} @self

startBuff:
  Skills:
      - AddStat{name=healthBuff; stat=HEALTH; value=50;}

endBuff:
  Skills:
      - RemoveStat{name=healthBuff;}
```