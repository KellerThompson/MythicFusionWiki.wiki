These mechanics and conditions require [Gsit](https://www.spigotmc.org/resources/gsit-modern-sit-seat-and-chair-lay-and-crawl-plugin-1-16-1-21-1.62325/) plugin to be loaded.

# ◼ Conditions

## ◻ isSitting
* Cheks if a player is sitting. If you use it on a non player entity the condition will returns false.

* Example
```
mySkill:
  Conditions:
    - isSitting true
  Skills:
    - message{m="I can say 100% you are sitting"}
```