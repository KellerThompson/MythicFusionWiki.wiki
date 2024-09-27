# 0.1 - BETA

Added new mechanics and conditions for the following plugins:

* New Conditions

| Plugin     | Condition   | Description |
|------------|--------------|--------------|
|AlonsoTags  |useATag       | Checks if the player has the given tag.|
|AuraSkills  |AuraSkill| Checks if the target player has the required skill level or higher. |
|AuraSkills  |AuraStat| Checks if the target player has the required stat level or higher. |
|AuraSkills  |AuraMana| Checks if the target player has the required maná.  |
|AuraSkills  |AuraMaxMana| Checks if the target player has maximum maná. |
|AuraSkills  |AuraLuck| Similar to [chance mechanic](https://github.com/KellerThompson/MythicFusionWiki/wiki/AuraSkills-Fusion) but it's based on the luck stat |
| Essentialsx |isAfk| Checks if the player is afk.|
| Essentialsx |isMuted| Checks if the player is muted. |
| Essentialsx |isJailed| Checks if the player is jailed.|
| Essentialsx |isFlying| Checks if the player is flying.|
| Essentialsx |isVanished| Checks if the player is vanished.|
| Gsit       |isSitting| Cheks if a player is sitting.|
|LibDisguise  |disguised| Cheks if a target is disguised.|
| Vanilla |hasExpired| A condition that checks if the given date has expired. |
| Vanilla |timePlayed| A simple condition that checks for the hours a player has played. |
| Vanilla |sameWorld|  Checks if the caster and the target are in the same world. |

* New Mechanics

| Plugin     | Mechanic | Description |
|------------|-----------|--------------|
|AlonsoTags  |cleanATag  | Removes the player's tag.|
|AlonsoTags  |setATag    |Set to the player the given tag.|
|AuraSkills  |AddStat| Adds a stat modifier to a player.|
|AuraSkills  |RemoveStat| Removes a stat modifier from a player.|
|AuraSkills  |GiveMana| Gives some maná to the player.|
|AuraSkills  |ConsumeMana| Consumes some maná from the player.|
|AuraSkills  |AuraSkillXP| Gives the player experience for a specific skill.|
|AuraSkills  |AuraDamage| Similar to [damage mechanic](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/skills/mechanics/damage), the difference is that the amount is determined by the level of a specific stat.|
| Essentialsx |EssAfk| Change the player's afk status. Similar to use the command /afk.|
| Essentialsx |EssFly| Change the player's flying status. Similar to use the command /fly.|
| Essentialsx |EssVanish| Change the player's vanish status. Similar to use the command /vanish.|
| Essentialsx |EssMute| Mutes a player. Similar to use the command /mute <player> <time>.|
| Essentialsx |EssJail| Sends a player to jail. Similar to use the command /jail <player> <jailId> <time>.|
| Essentialsx |SetLastLocation| When a player teleports, essentialsx saves his last position in order to be able to use the /back command. This mechanic is used to change that location.|
| Vanilla |DiscordWeebHook| Send a message to a discord using weebhooks. |