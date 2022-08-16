![No Whiteout After Player Loss](https://user-images.githubusercontent.com/77138753/184964171-5c1516be-d471-42e7-b872-89af2ae8ae2b.png)

# Introduction
![No whiteout functionality versus regular functionality demo](https://user-images.githubusercontent.com/77138753/184756042-67682568-822d-4941-ba59-5e35f6d5cfe0.png)

In many video games, it is common to have a foe that you simply cannot defeat. In Emerald, when your character whites out, you are normally transported back to the last heal location you used. This modification will allow the player to continue after losing and is designed primarily for use in cutscenes and special events.

**Thank you very much** to Jaizu who contributed to this modification. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/No-Whiteout-After-Player-Loss#contributors)

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf no-whiteout #This pulls in the no-whiteout feature branch
```
## Manual merge
If your project is:
* Too far behind pokeemerald
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/master...no-whiteout) as a guide. You will need to manually edit or create each of these files in your own project to recreate the feature properly.

## Warnings
### Heal Party
If the player does lose the battle as planned, their party still be knocked out. The player will need to be healed before their next encounter. One example fix is to use
```c
special HealPlayerParty
```
directly after the battle.


## Usage & Scripting Commands
### No Intro
![Rival Battle 1 using Continue After Loss functionality](https://user-images.githubusercontent.com/77138753/184772540-d1457173-7c8d-4824-b90d-3a6a35d758b1.png)

```c
Route103_EventScript_RivalMay::
	msgbox Route103_Text_MayRoute103Pokemon, MSGBOX_DEFAULT
	closemessage
	playbgm MUS_ENCOUNTER_MAY, TRUE
	applymovement LOCALID_RIVAL, Common_Movement_FacePlayer
	waitmovement 0
	applymovement LOCALID_RIVAL, Common_Movement_ExclamationMark
	waitmovement 0
	applymovement LOCALID_RIVAL, Common_Movement_Delay48
	waitmovement 0
	msgbox Route103_Text_MayLetsBattle, MSGBOX_DEFAULT
	switch VAR_STARTER_MON
	case 0, Route103_EventScript_StartMayBattleTreecko
	case 1, Route103_EventScript_StartMayBattleTorchic
	case 2, Route103_EventScript_StartMayBattleMudkip
	end

Route103_EventScript_StartMayBattleTreecko::
	trainerbattle_no_intro_no_whiteout TRAINER_MAY_ROUTE_103_TREECKO, Route103_Text_MayDefeated
	goto Route103_EventScript_AfterMayBattle
	end
```

This will allow the player to lose the [first rival battle on Route 103](https://bulbapedia.bulbagarden.net/wiki/Brendan_(game)#First_battle_2), and still proceed normally with the game.

### Continue Script
![Demo of No White Out Continue Script Functionality](https://user-images.githubusercontent.com/77138753/184782133-383d9ff4-8e7d-43c8-b81b-c1c5d53c3fd7.png)

```c
Route103_EventScript_RivalMay::
	msgbox Route103_Text_MayRoute103Pokemon, MSGBOX_DEFAULT
	closemessage
	playbgm MUS_ENCOUNTER_MAY, TRUE
	applymovement LOCALID_RIVAL, Common_Movement_FacePlayer
	waitmovement 0
	applymovement LOCALID_RIVAL, Common_Movement_ExclamationMark
	waitmovement 0
	applymovement LOCALID_RIVAL, Common_Movement_Delay48
	waitmovement 0
	msgbox Route103_Text_MayLetsBattle, MSGBOX_DEFAULT
	switch VAR_STARTER_MON
	case 0, Route103_EventScript_StartMayBattleTreecko
	case 1, Route103_EventScript_StartMayBattleTorchic
	case 2, Route103_EventScript_StartMayBattleMudkip
	end

Route103_EventScript_StartMayBattleTreecko::
	trainerbattle_no_whiteout_continue_script TRAINER_MAY_ROUTE_103_TREECKO,Route103_Text_MayLetsBattle, Route103_Text_MayDefeated,Script_PostBattle
	end

Script_PostBattle::
	specialvar VAR_RESULT, GetBattleOutcome
	compare VAR_RESULT, B_OUTCOME_WON
	goto_if_eq Route103_EventScript_AfterMayBattle
	msgbox Script_PostBattle_Text_1

Script_PostBattle_1:
	givemon SPECIES_LUGIA, 100, ITEM_CHOICE_BAND
	closemessage
	return

Script_PostBattle_Text_1:
	.string "You are too weak to face me.$"
```

This version allows the developer to define intro text and an explicit script to execute after battle.

# Support
If you have read all of the documentation here and still have questions, please [ask a good question](https://www.freecodecamp.org/news/how-to-ask-good-questions-as-a-developer-9f71ff809b63/) in the [pokeemerald](https://discord.gg/yG8zpMVr8x) channel of the pret Discord server. You can tag `psf#2983` or `JaizuFangaming#2172` and we will try to help if we can.

# Donations
If you got some use out of this feature, please consider donating. 

* [Jaizu's Ko-fi](https://ko-fi.com/jaizu)
* [Centre for Effective Altruism USA Inc.](https://www.charitynavigator.org/ein/471988398)
* [Doctors Without Borders, USA](https://www.charitynavigator.org/ein/133433452)
* [The Climate Reality Project](https://www.charitynavigator.org/ein/870745629)
* [First Nations Development Institute](https://www.charitynavigator.org/ein/541254491)

# Contributors 
## [JaizuFangaming#2172](https://jaizu.moe/)
* Originally [suggested](https://discord.com/channels/442462691542695948/442465020291317760/867347113477406740) the modification of [`CB2_EndTrainerBattle`](https://github.com/pret/pokeemerald/blob/26734d80f30620110aa771367ad62640b12d15aa/src/battle_setup.c#L1326)
* Provided improvements seen in [v1.1.1](https://github.com/PokemonSanFran/pokeemerald/wiki/No-Whiteout-After-Player-Loss#111---2022-08-15)

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

* n/a

## [1.1.1] - 2022-08-15
### Added
* "{PLAYER} lost the battle!" is now printed instead of "{PLAYER} whited out!}" · ([050b47b](https://github.com/PokemonSanFran/pokeemerald/commit/050b47b411293bb7842edd4323e263963b9c517a))
* `trainerbattle_no_whiteout_continue_script` can now be used as well. This takes intro text and an explicit event script to be executed post battle · ([050b47b](https://github.com/PokemonSanFran/pokeemerald/commit/050b47b411293bb7842edd4323e263963b9c517a))

## [1.0.1] - 2022-08-14
### Fixed
* The string for when the player wins were not properly loaded. When the player won a battle instead of the planned loss, the game would return garbage text instead of the proper string. ([Lunos#4026](https://github.com/LOuroboros))