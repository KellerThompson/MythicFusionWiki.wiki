These mechanics and conditions require [VotingPlugin](https://www.spigotmc.org/resources/votingplugin.15358/) plugin to be loaded.

# ◼ Conditions

## ◻ hasVotes
* Checks if the player has enough vote points. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| votes | v, amount, a | The required amount of vote points | 1 |

* Example
```
mySkill:
  TargetConditions:
    - hasVotes{votes=50} true
  Skills:
    - message{m="Thank you for your support!"}
```

# ◼ Mechanics

## ◻ removeVotes
* Removes vote points from a player.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| votes | v, amount, a | The required amount of vote points | 1 |

* Example
```
mySkill:
  TargetConditions:
    - hasVotes{votes=10} true
  Skills:
    - removeVotes{votes=10}
    - giveitem{i=diamond_sword}
```