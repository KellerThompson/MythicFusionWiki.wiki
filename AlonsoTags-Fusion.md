These are mechanics and conditions that require [AlonsoTags](https://www.spigotmc.org/resources/%E2%9C%85-alonsotags-1-8-%E2%80%A2-unlimited-tags-textures-custom-model-data.83664/) plugin to be loaded.

# ◼ Conditions

## ◻ useATag
* Checks if the player has the given tag. If you use it on a non player entity the condition will returns false.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| tagId | tag, t | The internal tag id you declare in Alonsotags config | new-tag |

* Example: Send a message to the caster if has active the given tag.
```
mySkill:
  Conditions:
    - useATag{tag=new-tag} true
  Skills:
    - message{m="Yep, has the new-tag"}
```

# ◼ Mechanics

## ◻ cleanATag
* Removes the player's tag

* Example
```
mySkill:
  Conditions:
    - useATag{tag=new-tag} true
  Skills:
    - cleanATag
    - message{m="You can not use that tag >:C"}
```
## ◻ setATag
* Set to the player the given tag.

| Attributes    | Alias  | Description   | Default |
|--------------|--------------|--------------|--------------|
| tagId | tag, t | The internal tag id you declare in Alonsotags config | new-tag |

* Example
```
mySkill:
  Skills:
    - setATag{tag=vip}
```