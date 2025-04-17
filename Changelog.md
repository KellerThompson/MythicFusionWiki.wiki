# 0.6 - BETA
**Fusion Items**
* Now players can execute skills using `left- or right-click` with MythicMobs items. I know there are better options for this, but if you're on low-budget this can be a solution. [Config Example](https://github.com/KellerThompson/MythicFusionWiki/wiki/Fusion-Items)

**⚠ Updated Dependencies**
* Mythicmobs: `5.8.2`
* AuraSkills: `2.2.8`
* Essentialsx: `2.21.0`
* Gsit: `2.3.1`
* LibDisguise: `11.0.5`
* VotingPlugin: `6.18.4`

# 0.5.3 - BETA
**Commands**
* Internal change, rewritten command code for better handling.

**Custom Mechanics**
* Added additional check for custom mechanics when the respective plugin is not active.

# 0.5.1 - BETA
**SudoSkill Command**
* New command that allows forcing a player to cast a skill.
* Can be use on console or by a player with the permission.

**Skill Command**
* Added validations for the command

# 0.5 - BETA
**Skill Command**
* Now players can execute a skill using a command. The player needs to have permission for the subcommand (`mythicfusion.skill`) and for the specific skill (`mythicfusion.skill.<skillName>`). 
* Also you can use `mythicfusion.skill.*` to give permission for every skill.
* Don't forget to give permission for the base command (`mythicfusion.basecommand`).

**FusionPack**
* Added new trinket example to the FusionPack, this pack is loaded at each server restart in the MythicMobs/packs folder. 

**Fix**
* Deleted some duplicated files.

# 0.4 - BETA
New skill/items examples are loading as a pack in the MythicMobs/packs folder. 
* These examples must be overwritten at each restart for future updates.
* If you want to create new items/skills I recommend you to do it in a new file in your mythicmobs configuration.

Change in the [Trinket System](https://github.com/KellerThompson/MythicFusionWiki/wiki/Trinkets), now it is not necessary to include the item-skill pair. 
* The only requirement is that the skill has the same name as the item.

# 0.3 - BETA
New feature, the [Trinket System](https://github.com/KellerThompson/MythicFusionWiki/wiki/Trinkets) allows players to trigger specific skills by having designated MythicMobs items in their inventory. Each trinket is linked to a predefined skill that activates automatically when the item is present.

Added main command and reload subcommand.

# 0.2 - BETA

New feature, execute skills on specific events. For this to work you need to create a skill in your MythicMobs configuration. The caster of the skill will be the player related to the event.

| Plugin    | Event    | Skill name|
|------------|--------------|--------------|
|[AuraSkills](https://github.com/KellerThompson/MythicFusionWiki/wiki/AuraSkills-Fusion#-events)|SkillLevelUpEvent|onSkillLevelUp|
|[AuraSkills](https://github.com/KellerThompson/MythicFusionWiki/wiki/AuraSkills-Fusion#-events)|ManaAbilityActivateEvent|onManaAbilityActivate|
|[AuraSkills](https://github.com/KellerThompson/MythicFusionWiki/wiki/AuraSkills-Fusion#-events)|ManaAbilityRefreshEvent|onManaAbilityRefresh|
|[Essentialx](https://github.com/KellerThompson/MythicFusionWiki/wiki/Essentialsx-Fusion#-events)|JailStatusChangeEvent|onJail|
|[Essentialx](https://github.com/KellerThompson/MythicFusionWiki/wiki/Essentialsx-Fusion#-events)|MuteStatusChangeEvent|onMute|
|[Vanilla](https://github.com/KellerThompson/MythicFusionWiki/wiki/Vanilla-Fusion#-events)|PlayerRespawnEvent|onPlayerRespawn|
|[Vanilla](https://github.com/KellerThompson/MythicFusionWiki/wiki/Vanilla-Fusion#-events)|RaidTriggerEvent|onRaidTrigger|
|[Vanilla](https://github.com/KellerThompson/MythicFusionWiki/wiki/Vanilla-Fusion#-events)|PlayerChangedWorldEvent|onPlayerChangedWorld|
|[Vanilla](https://github.com/KellerThompson/MythicFusionWiki/wiki/Vanilla-Fusion#-events)|PlayerJoinEvent|onPlayerJoin|

Added new mechanics and conditions for the following plugins:

* New Conditions

| Plugin     | Condition   | Description  |
|------------|-------------|--------------|
|AuraSkills  | AuraSkillAverage| Checks if the target player has the required average skill level or higher. |
|VotingPlugin | hasVotes| Checks if the player has enough vote points. |

* New Mechanics

| Plugin     | Mechanic  | Description  |
|------------|-----------|--------------|
|VotingPlugin | removeVotes| Removes vote points from a player. |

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