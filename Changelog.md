# 0.1 - BETA

Added mechanics and conditions for the following plugins:

* AlonsoTags

| Conditions | Description |
|------------|--------------|
|useATag| Checks if the player has the given tag.|

| Mechanics | Description |
|------------|--------------|
|cleanATag | Removes the player's tag.|
|setATag|Set to the player the given tag.|

* AuraSkills

| Conditions | Description |
|------------|--------------|
|AuraSkill| Checks if the target player has the required skill level or higher. |
|AuraStat| Checks if the target player has the required stat level or higher. |
|AuraMana| Checks if the target player has the required maná.  |
|AuraMaxMana| Checks if the target player has maximum maná. |
|AuraLuck| Similar to [chance mechanic](https://github.com/KellerThompson/MythicFusionWiki/wiki/AuraSkills-Fusion) but it's based on the luck stat |

| Mechanics | Description |
|------------|--------------|
|AddStat| Adds a stat modifier to a player.|
|RemoveStat| Removes a stat modifier from a player.|
|GiveMana| Gives some maná to the player.|
|ConsumeMana| Consumes some maná from the player.|
|AuraSkillXP| Gives the player experience for a specific skill.|
|AuraDamage| Similar to [damage mechanic](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/skills/mechanics/damage), the difference is that the amount is determined by the level of a specific stat.|

* Essentialsx

| Conditions | Description |
|------------|--------------|
|isAfk| Checks if the player is afk.|
|isMuted| Checks if the player is muted. |
|isJailed| Checks if the player is jailed.|
|isFlying| Checks if the player is flying.|
|isVanished| Checks if the player is vanished.|

| Mechanics | Description |
|------------|--------------|
|EssAfk| Change the player's afk status. Similar to use the command /afk.|
|EssFly| Change the player's flying status. Similar to use the command /fly.|
|EssVanish| Change the player's vanish status. Similar to use the command /vanish.|
|EssMute| Mutes a player. Similar to use the command /mute <player> <time>.|
|EssJail| Sends a player to jail. Similar to use the command /jail <player> <jailId> <time>.|
|SetLastLocation| When a player teleports, essentialsx saves his last position in order to be able to use the /back command. This mechanic is used to change that location.|

* Gsit 

| Conditions | Description |
|------------|--------------|
|isSitting| Cheks if a player is sitting.|

* LibDisguise 

| Conditions | Description |
|------------|--------------|
|disguised| Cheks if a target is disguised.|

* Vanilla

| Conditions | Description |
|------------|--------------|
|hasExpired| A condition that checks if the given date has expired. |
|timePlayed| A simple condition that checks for the hours a player has played. |
|sameWorld|  Checks if the caster and the target are in the same world. |

| Mechanics| Description |
|------------|--------------|
|DiscordWeebHook| Send a message to a discord using weebhooks. |