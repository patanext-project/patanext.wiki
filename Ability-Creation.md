# Naming Standard
### Description: `<Class><Ability><Type>Ability`
If it's a simple ability, then \<Ability> become Basic\<Ability>  
If the ability name finish with Attack/Defense/..., then type can be empty  
The \<Type> parameter is optional (it must be used if the ability name is identical with other variants (eg: Basic Word Attack, Basic Word Defense))  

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

## 2. Creating the ability (core)
If you wish to create an ability for the game (not as a mod), then you must follow the naming standard. Once you understand that, create those files:
- Description File `PataNext.CoreAbilities.Mixed/Descriptions/<Class>/<File>.cs`
- Script File `PataNext.CoreAbilities.Server/Descriptions/<Class>/<File (Minus the Ability)>.cs`
- Data File (optional) `PataNext.CoreAbilities.Mixed/Abilities/<Class Prefix>/<File (Minus the Ability)>.json`

Example video of a simple ability (that move the character): "TODO Put the video link here"

### Description
```cs
namespace PataNext.CoreAbilities.Mixed.<Class>
{
	public struct <AbilityName> 
	{
	}

	public class <AbilityName>Provider : BaseRuntimeRhythmAbilityProvider<Struct Created On Top>
	{
		// This constructor is needed for compilation
		// In the future, you can set the DefaultConfiguration of abilities and additional dependencies
		public <AbilityName>Provider(WorldCollection collection) : base(collection) { }

		// The file path will be used for the data file
		protected override string FilePathPrefix => "<ClassPrefix>"; // eg: if Taterazay put "tate", if Yumiyacha "yumi", etc...

		// The MasterServerId is used for spawning the ability (and for masterserver usage)
		public override string MasterServerId => resPath.Create(new[] { "ability", "<Class>", "<Ability>" }, ResPath.EType.MasterServer); // eg: If Taterazay, put "taterazay", if Yumiyacha "yumi", etc...

		public override ComponentType GetChainingCommand()
		{
			// Available Types:
			// MarchCommand
			// AttackCommand
			// DefendCommand
			// RetreatCommand
			// JumpCommand
			// PartyCommand
			// ChargeCommand
			// BackwardCommand
			// SkipCommand
			// SummonCommand
			return AsComponent<AttackCommand>();
		}

		public override void GetComponents(PooledList<ComponentType> entityComponents) 
		{
			base.GetComponents(entityComponents);
			
			entityComponents.AddRange(new[] 
			{
				// Additional component you may want to add on your ability
			});
		}

		public override void SetEntityData(GameEntityHandle entity, CreateAbility data)
		{
			base.SetEntityData(entity, data);

			// You can set entity data here (eg: if it must be executed in hero mode, data for other components, ...)
		}
	}

}
```
### Script
```cs
namespace PataNext.CoreAbilities.Server.<Class>.<Command (optional)>
{
	public class <Ability> : ScriptBase<<Ability Provider>>
	{
		public <Ability>(WorldCollection collection) : base(collection)
		{
			// add dependencies, ...
		}

		protected override void OnExecute(GameEntity owner, GameEntity self, ref AbilityState state)
		{
			// This method is called on another thread
			// if you wish to call some functions that can only be called on the main thread use:
			// execute.Post.Schedule(() => { });
			//
			// The OnExecute() function is called for all active and chained abilities
			// The 'owner' argument is the unit/uberhero that own this ability
			// The 'self' argument is the ability entity
			// The 'state' argument is a reference that you can modify (eg: add cooldown, check the combo, etc...)
		}

		protected override void OnSetup(Span<GameEntityHandle> abilities)
		{
			// This method is called on the main thread
			// You can do stuff like checking if  the ability did hit something
			// or do one computation that can be used for OnExecute(...)
		}
	}
}
```