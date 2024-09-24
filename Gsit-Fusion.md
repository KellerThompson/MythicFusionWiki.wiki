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