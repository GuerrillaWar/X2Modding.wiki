Note: this advice could be unstable (will require more testing, but could be a great way forward)

Child Archetypes are an effective way to make some small modifications to the existing archetypes in the game, but they have a big problem, they don't play nice with other mods - Only one archetype will ever get used.

But Archetypes are really just a representation of a class in UnrealScript, and they also get cached after their first access by the ContentManager, so what if we just change the archetype directly:

```
// This is an Unreal Script

class GW_Archetypes_UpdateCarryAnimSets extends Object
	dependson(XComContentManager, X2CharacterTemplateManager);

static function UpdateCharacterArchetypes()
{
	local X2CharacterTemplateManager Manager;

	Manager = class'X2CharacterTemplateManager'.static.GetCharacterTemplateManager();

	// start of difficulty cycling code omitted:  https://github.com/GuerrillaWar/X2Modding/wiki/Modifying-All-Difficulties-when-altering-templates

	`log("GuerrillaWar :: Updating Character Templates");
	UpdateCharacterForCarrying(Manager.FindCharacterTemplate('AdvCaptainM1'));
	UpdateCharacterForCarrying(Manager.FindCharacterTemplate('AdvCaptainM2'));
	UpdateCharacterForCarrying(Manager.FindCharacterTemplate('AdvCaptainM3'));
	// and so on for the remaining Character Enemy Templates

	// end of difficulty cycling code omitted:  https://github.com/GuerrillaWar/X2Modding/wiki/Modifying-All-Difficulties-when-altering-templates
}

static function UpdateCharacterForCarrying(X2CharacterTemplate Template)
{
	local string ArchetypeIdentifier;
	local XComAlienPawn APawn;
	local XComContentManager ContentMgr;
	ContentMgr = `CONTENT;

	Template.bCanBeCarried = true;
	class'X2CharacterTemplateManager'.static.GetCharacterTemplateManager().AddCharacterTemplate(Template, true);

	foreach Template.strPawnArchetypes(ArchetypeIdentifier)
	{
		`log("GuerrillaWar :: Adding Carry Animations to" @ ArchetypeIdentifier);
		APawn = XComAlienPawn(ContentMgr.RequestGameArchetype(ArchetypeIdentifier));
		APawn.CarryingUnitAnimSets.AddItem(AnimSet'Soldier_ANIM.Anims.AS_Carry');
		APawn.BeingCarriedAnimSets.AddItem(AnimSet'Soldier_ANIM.Anims.AS_Body');
	}
}
```

The Archetype being updated in this case is an XComAlienPawn, but this could just as easily apply to XComWeapon, or any other archetype being used. This way we can potentially avoid all the archetype collisions that can currently happen, and maybe even make mods that can alter Archetypes for brand new content made by modders.