# Naming Standard
### Description: `<Class><Ability><Type>Ability`
If it's a simple ability, then <Ability> become Basic<Ability>  
If the ability name finish with Attack/Defense/..., then type can be empty  
The <Type> parameter is optional (it must be used if the ability name is identical with other variants (eg: Basic Word Attack, Basic Word Defense))  

- YumiyachaBasicAttackAbility (Class=Yumiyacha, Ability=Basic Attack, Type=Attack)
- MegaponBasicWordAttackAbility (Class=Megapon, Ability=Basic Word Attack, Type=Attack)
- TaterazayCounterAbility (Class=Taterazay, Ability=Counter)

# The basis of creating an ability
## 1. Structure of an ability
An ability is divided into two parts in the code:
- The description.
- The script.

The description contains the ability component and ability provider which:
- Can spawn the ability entity
- Has the Resource Path (ResPath) linked (used for determining the Id of the ability for masterserver and to spawn it)

The script contains:
- The function to execute code on all abilities of this type

There is also another part that contains .json data of abilities, they contains stats and other options.

Existing abilities that can be used as an example:
- PartyAbility:
  - Description: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Descriptions/Defaults/DefaultPartyAbility.cs
  - Script: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Server/Defaults/PartyCommand/DefaultParty.cs
- Taterazay Attack Ability:
  - Description: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Descriptions/CTate/TaterazayBasicAttackAbility.cs
  - Script: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Server/Tate/AttackCommand/TaterazayBasicAttack.cs
  - Data: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Abilities/tate/AttackCommand/TaterazayBasicAttack.json

## 2. Scripting
todo