# ◼ Description
A simple and low-budget solution to make special items with powerful skills. You can configure any MythicMob item with a set of skills, one for right-click and another for left-click. 

## ◻ Example
The way to configure a FusionItem is easy.
* First create the item you want on your MythicMobs config and the skills that it will activate.
```
#Item example

fireStaff:
  Id: STICK
  Display: '<gradient:#F25B41:#E89E41>Fire Staff</gradient>'
  Lore:
    - ''
    - '&7LeftClick: Cast a fireball'
  Enchantments:
    - DURABILITY:1
  Hide:
    - ATTRIBUTES
    - ENCHANTS
```
```
#Skill example

fireball:
  Cooldown: 0
  Conditions:
    - skillOnCooldown{skill=fireball} false
  Skills:
    - delay 0
    - setSkillCooldown{skill=fireball; seconds=3} @self
    - projectile{i=1; v=25; mr=20; hRadius=0.75; gravity=0;
      HitNonPlayers=true; HitPlayers=false; StartFOffset=0.0;
      StopAtBlock=true; StopAtEntity=true; tickinterpolation=2;
      onTick=FireBall_Tick;
      onHit=FireBall_spell_Hit;
      onEnd=FireBall_End;} @Forward{f=50; useeyelocation=true; rotate=0}

FireBall_Tick:
  Skills:
    - effect:particles{particle=reddust;color=#FF4400;a=30;hs=0.2;vs=0.2} @origin
    - effect:particles{particle=reddust;color=#FFFF00;a=15;hs=0.1;vs=0.1} @origin
    - effect:particles{particle=flame;a=10;hs=0.1;vs=0.1} @origin

FireBall_End:
  Skills:
    - effect:particles{particle=explosion_large;a=30;hs=0.3;vs=0.3;s=0.1} @origin
    - effect:explosion @origin

FireBall_spell_Hit:
  Skills:
    - skill{s=FireBall_End}
    - damage{a=10}
```
* Now just link your item with your skills in `fusionItems.yml` file in your MythicFusion folder.
```
FusionItems:
  fireStaff:
    onLeftClick: "fireball"
    onRightClick: ""
```
* Do not forget to reload mythicmobs config using `/mm reload` and mythicfusion with `/mf reload`.
* This example is automatically included in the FusionPack folder in Mythicmobs/packs, just reload your mm plugin.