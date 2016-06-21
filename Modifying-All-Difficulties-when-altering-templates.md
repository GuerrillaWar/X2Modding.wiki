OnPostTemplatesCreated is the hook of choice these days if you want to alter templates, but be aware that ALL templates have difficulty variants, however not all TemplateManagers give you all of them, some of them will only give you templates based on the currently set difficulty.

This is a problem if you want to modify templates from ALL difficulties, so how do we get around it? What we're going to do is set a context within which the TemplateManager will give us templates from a specific difficulty. Then we can just cycle through all the difficulties, and run our template modifying code on each of them.

```
static function DoThingsToTheWeaponTemplates()
}
	local X2ItemTemplateManager Manager;
	local XComGameStateHistory History;
	local XComGameStateContext_StrategyGameRule StrategyStartContext;
	local XComGameState StartState;
	local XComGameState_CampaignSettings Settings;
	local int DifficultyIndex;
	local array<X2WeaponTemplate> Templates;
	local X2WeaponTemplate Template;

	Manager = class'X2ItemTemplateManager'.static.GetItemTemplateManager();

	History = `XCOMHISTORY;
	
	StrategyStartContext = XComGameStateContext_StrategyGameRule(class'XComGameStateContext_StrategyGameRule'.static.CreateXComGameStateContext());
	StrategyStartContext.GameRuleType = eStrategyGameRule_StrategyGameStart;
	StartState = History.CreateNewGameState(false, StrategyStartContext);
	History.AddGameStateToHistory(StartState);

	Settings = new class'XComGameState_CampaignSettings'; // Do not use CreateStateObject() here
	StartState.AddStateObject(Settings);
	
	for( DifficultyIndex = `MIN_DIFFICULTY_INDEX; DifficultyIndex <= `MAX_DIFFICULTY_INDEX; ++DifficultyIndex )
	{
		`log("WeaponBasedSuppression :: Iterating difficulty templates for" @ DifficultyIndex);
		Settings.SetDifficulty(DifficultyIndex);

		// template modifying code starts here
		Templates = Manager.GetAllWeaponTemplates();

		foreach Templates(Template)
		{
			// do whatever we like to change a template here
			Manager.AddItemTemplate(Template, true);
		}

		// template modifying code ends here
	}
	History.ResetHistory(); // Discard the history as it's not necessary
}
```

A lot of this is just boilerplate, just create a context in which our template fetching and modifying code can do its' thing, but nonetheless this a straightforward way to make sure you get EVERY template you're supposed to.