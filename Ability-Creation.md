# The basis of creating an ability

Navigation:
- [(Structure of an Ability)](#Structure-of-an-ability)
- [(Tutorials)](#Examples-from-scratch-with-the-worktable)
- [(Module and testing your ability)](#Testing-your-ability)

## Structure of an ability
An ability is divided into two parts in the code:
* The description.
* The script.

### The description
* The ability component:
  * It contains the settings of the ability
  * It may have a state component that will contains state such as:
    * Cooldown
    * Timers

* The ability Provider system:
  * Is linked with a Resource Path, which is used to identify the ability from both external code and MasterServer.
  * It will spawn the ability on request.

### The script
* The script will automatically execute all abilities of this type.
* It has a Setup function called every frame for all abilities of this type.
* It has an Execute function called in parallel for all abilities of this type.

### (Optional) .Json file containing ability statistics and data.
Your ability may be accompagnied with a .json file that will modify the settings and statistics (such as attack power, defense, etc...)

## Samples from the codebase
Existing abilities that can be used as an example:
- PartyAbility:
  - Description: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Descriptions/Defaults/DefaultPartyAbility.cs
  - Script: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Server/Defaults/PartyCommand/DefaultParty.cs
- Taterazay Attack Ability:
  - Description: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Descriptions/CTate/TaterazayBasicAttackAbility.cs
  - Script: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Server/Tate/AttackCommand/TaterazayBasicAttack.cs
  - Data: https://github.com/guerro323/patanext/blob/master/PataNext.CoreAbilities.Mixed/Abilities/tate/AttackCommand/TaterazayBasicAttack.json

## Examples from scratch with the worktable
### Worktable
These examples will use the worktable project ([Link](https://docs.google.com/document/d/17uTkQ_0Kdc4aVCv5szweENUWyivKIzvI3pyF0GQ1F3U))

### Plan
1. [Creating an ability that move the character, and jump when it's charged](../wiki/Worktable:-Ability-Example-1)

## Testing your ability
### Module
Your module must include an AbilityDescStorage in its context, add this in your Module body
```cs
Storage.Subscribe((_, exteriorStorage) =>
{
    var storage = exteriorStorage switch
    {
        {} => new StorageCollection {exteriorStorage, DllStorage},
        null => new StorageCollection {DllStorage}
    };

    Ctx.BindExisting(new AbilityDescStorage(storage.GetOrCreateDirectoryAsync("Abilities").Result));
}, true);
```

### Worktable
In your worktable's module, add this code
```cs
ApplicationTracker.Track(this, (SimulationApplication app) => {
    // ...

    AddDisposable(new RuntimeTestCoopMission(app.Data.Collection, RuntimeTestCoopMission.UberheroOnlyArmy, (_, _, unit) =>
    {
        unit.AddData<UnitTargetControlTag>();
        unit.GetBuffer<UnitDefinedAbilities>().Add(new("MoveNdJump", AbilitySelection.Horizontal));
    }, new(ResPath.EType.MasterServer, "st", "pn", new[] { "mission", "debug" })));

    // ...
}
```
Modify `MoveNdJump` to whatever your ability `MasterServerId` is.
If you have a compilation error doing this, it may be possible that your patanext project isn't up to date.

Run the Unity client to have it render your uberhero.
If you can't or don't want to run it, then you can use `Console.WriteLine` and friends to check if your ability is working or not.

Use the numpad for drums