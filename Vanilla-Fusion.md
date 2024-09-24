These are mechanics and conditions that only need MythicMobs plugin to be loaded.

# Conditions

## hasExpired
* A condition that checks if the given date has expired. Useful for limited time skills or events.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| date | d | The given date to check | 31-12-2000 23:00:00 |
| format | t | Format for the date, basically you can use any format supported by [SimpleDateFormat Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/text/SimpleDateFormat.html) | MM-dd-yyyy HH:mm:ss |
| zoneId| z | A time-zone ID, use any ID supported by [ZoneId Class](https://docs.oracle.com/javase/8/docs/api/java/time/ZoneId.html) or see this simple [list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).  | America/New_York |

* Example: Send a message to the caster if the date has expired.
```
mySkill:
  Conditions:
    - hasExpired{date=31-12-2000 23:00:00} true
  Skills:
    - message{m="too late :c"}
```

## timePlayed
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

## sameWorld
* A simple condition that checks if the caster and the target are in the same world. At the time I made this condition, the [distance](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Skills/conditions/distance) condition returned an error if the caster and the target were in different worlds, it had no other purpose.

* Example
```
mySkill:
  Conditions:
    - sameWorld true
  Skills:
    - message{m="yeah, same world idk"}
```

# Mechanics