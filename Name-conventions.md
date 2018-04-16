### For my projects, I use a special convention for naming:

Characters in **bold** are obligated to be present, characters in italic are optionnal.

___

**Entities:**
- Entity Data Component: **D**Name**Data**
  - Exemples: `DCharacterInformationData, DWorldPositionData, P4Default_DEntityInputData`
  - If the component is present in a package, it may have a prefix (`P4Default_...`)
- Entity Data Component Wrapper: **D**Name**Wrapper**
  - Exemples: `DWorldRotationWrapper, P4Default_DMovementDetailWrapper`
  - If the component is present in a package, it may have a prefix (`P4Default_...`)
- Some exceptions can occur (`UserEntity` is a component data, but it only hold a reference to the user.)

___

**Others:**
- Classes: **C***Function*Name
  - Exemples: `CDataUser, CDataMission, CDataMap, CGameScenar`
- Structs: **S***Function*Name
  - Exemples: `SInputResult, SRythmResult, SRythmInputInfo, SGameBgm`