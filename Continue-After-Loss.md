![Continue After Loss Header](https://i.imgur.com/ABSRibt.gif)

# do not download this yet. it is not ready for use.

# Introduction
![Continue after loss functionality versus regular functionality demo](https://user-images.githubusercontent.com/77138753/184555546-96872bb1-d5e0-49f0-bc78-77fe16f41a67.png)

In many video games, it is common to have a foe that you simply cannot defeat. In Emerald, when your character whites out, you are normally transported back to the last heal location you used. This modification will allow you to continue the game and is designed primarily for use in cutscenes.

**Thank you very much** to Jaizu who both contributed to this modification. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/Continue-After-Loss/#contributions)

# Installation
# do not download this yet. it is not ready for use.
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf continue-after-loss #This pulls in the continue-after-loss feature branch
```
## Manual merge
If your project is:
* Too far behind pokeemerald
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/continue-after-loss/) as a guide. You will need to manually edit or create each of these files in your own project to recreate the feature properly.

## Warnings
### No Intro
This functions exactly the same as Emerald's `trainerbattle_no_intro` macro - it does not take an introduction string, expects the developer to handle script execution directly after the battle, and does not handle trainer flags and match call registration in the same way as normal usage of `trainerbattle_single`.

### Heal Party
If the player does lose the battle as planned, their party still be knocked out. The player will need to be healed before their next encounter. One example fix is to use
```c
special HealPlayerParty
```
directly after the use of `trainerbattle_continue_after_lose`.


## Usage & Scripting Commands

### Start Battle
![Rival Battle 1 using Continue After Loss functionality](https://user-images.githubusercontent.com/77138753/184555571-3a79b348-0d62-46dd-87d2-70b3d58cc329.png)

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
	trainerbattle_continue_after_lose TRAINER_MAY_ROUTE_103_TREECKO, Route103_Text_MayDefeated
	goto Route103_EventScript_AfterMayBattle
	end
```

This will allow the player to lose the [first rival battle on Route 103](https://bulbapedia.bulbagarden.net/wiki/Brendan_(game)#First_battle_2), and still proceed normally with the game.

# Support
If you have read all of the documentation here and still have questions, please [ask a good question](https://www.freecodecamp.org/news/how-to-ask-good-questions-as-a-developer-9f71ff809b63/) in the [pokeemerald](https://discord.gg/yG8zpMVr8x) channel of the pret Discord server. You can tag `psf#2983` and we will try to help if we can.

# Donations
If you got some use out of this feature, please consider donating. 
We are currently not taking any donations, so please donate to some of our favorite charities.

* [Centre for Effective Altruism USA Inc.](https://www.charitynavigator.org/ein/471988398)
* [Doctors Without Borders, USA](https://www.charitynavigator.org/ein/133433452)
* [The Climate Reality Project](https://www.charitynavigator.org/ein/870745629)
* [First Nations Development Institute](https://www.charitynavigator.org/ein/541254491)

# Contributors 
## [Jaizu#2172](https://jaizu.moe/)
* Originally suggested the modification of `CB2_EndTrainerBattle`

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

* New functionality will be added to allow normal usage of `trainerbattle` but with a particular parameter to indicate a "scripted loss". This will allow more versatile use of this functionality outside of specific cutscenes. This work has not been started and has estiamated start time or completion date.

## [1.0.1] - 2022-08-14
### Fixed
* The string for when the player wins was not being properly loaded. When the player won a battle instead of the planned loss, the game would return garbage text instead of the proper string. ([Lunos#4026](https://github.com/LOuroboros))
