# Previous Versions

\#0-SCore

&nbsp;

The 0-SCore is the key component to enable extra functionality for 7 Days To Die. Using a mixture of Harmony, SDX Patch Scripts, and Scripts,&nbsp;

new features are enabled for modders and players to use.

&nbsp;

\| Folder \| Description \|

\| ----------- \| ----------- \|

\| Config \| XML Files that serve as documentation, basic setup for required items. blocks.xml contains many default settings to review and adjust as needed.\|

\| Harmony \| Many harmony scripts to make small adjustments to the game. These scripts, for the most part, can be turned on and off via the blocks.xml\|

\| Scripts \| Many Scripts which include new classes. References to these scripts would be&nbsp; \`\`\`\<className\>, SCore\`\`\`&nbsp; \|

\|Features \| Features will contain all the code necessary for a particular feature, grouping the code so it can be easily found and extracted. \|

&nbsp;

\### Direct Downloads

Direct Download to the 0-SCore.zip available on gitlab mirror: https://github.com/SphereII/SphereII.Mods/releases/latest

&nbsp;

\### TODO

&nbsp; &nbsp; - Fix random sounds from NPC, like stamina exhaustion

&nbsp; &nbsp; - Fix an issue with remote crafting where all ingredients are not in the same storage box

&nbsp;

\### Change Logs

&nbsp;

\[ Change Log \]

Version: 1.0.83.950

&nbsp; &nbsp; \[ Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference with the OnClientKill when the game would trigger the event after the game killed.

&nbsp;

&nbsp; &nbsp; \[ Challenges \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added an optional cvar attribute for StealthKillStreak.

&nbsp; &nbsp; &nbsp; &nbsp; - This cvar will hold the longest recorded kill streak.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="StealthStreak, SCore" count="2" cvar="longestStreakCVar" /\>

&nbsp;

&nbsp; &nbsp; \[ SCore Utilities \]

&nbsp; &nbsp; &nbsp; &nbsp; - Created a window group for the SCore Utilities button

&nbsp; &nbsp; &nbsp; &nbsp; - Added it to the xui.xml, rather than the existing in game-menu

&nbsp; &nbsp; &nbsp; &nbsp; - Removed the background and cleaned up the SCore Utilities creen.

&nbsp;

Version: 1.0.82.935

&nbsp;

&nbsp; &nbsp; \[ Fire Mod \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Events:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - OnExtinguish - Triggered when a fire is extinguished

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - OnFireUpdate - Triggered when a CheckBlocks on the fire mod finishes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - OnStartFire - Triggered when a new block is put on fire.

&nbsp;

&nbsp; &nbsp; \[ Challenges \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference with the KillWith

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed up LocalizationKey entry for some Challenge Objectives

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Decapitation

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge to keep track of decapitations. Supports xml attributes from KillWithItem

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="Decapitation, SCore" count="10" item\_tag="gun"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="Decapitation, SCore" count="10" item\_tag="knife,machete"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Craft With Ingredient

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge objective to allow a player to craft with a certain ingredient, rather than a recipe itself.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="CraftWithIngredient, SCore" count="2" ingredient="resourceLegendaryParts"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Burn Down a Building

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge to reward a player for burning down a house using the fire mod.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroyedByFire, SCore" count="20" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Start a Fire

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge to reward a player for starting a fire.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="StartFire, SCore" count="20" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Out of Control Fire

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge to reward a player for having a large fire

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BigFire, SCore" count="20" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Extinguish Fire

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New challenge to reward a player for extinguishing some blocks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="ExtinguishFire, SCore" count="20" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - World's more boring challenge for a pyro

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Break a block or a material on a block, and further define if it's in a certain biome and/or poi / poi\_tag.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" biome="burn\_forest"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" biome="burn\_forest" poi="traderJen" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" material="Mmetal" biome="pine\_forest" poi\_tags="wilderness" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Updated SphereII Challenges with examples.&nbsp;

&nbsp;

Version: 1.0.81.1118

&nbsp;

&nbsp; &nbsp; \[ SCore Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added two new events:

&nbsp; &nbsp; &nbsp; &nbsp; - OnRallyPointActivated

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a Rally Point is activated, this event is called

&nbsp; &nbsp; &nbsp; &nbsp; - OnClientKill

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When an entity gets killed, this event is called.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This event differs from the vanilla's Kill event, as it includes the DamageResponse.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Vanilla event fires too early to have the Damage Response included in it.

&nbsp;

&nbsp; &nbsp; \[ Project \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new SphereII Challenges project.

&nbsp; &nbsp; &nbsp; &nbsp; - This includes a full page of Challenges that involve the new SCore events and new Challenge Objectives

&nbsp;

&nbsp; &nbsp; \[ Process Options \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the graphic settings were not running

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check for the blocks.xml for some settings, before reading the cvar.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Lock Picking \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a buff check to see if the Jail Breaking buff was active

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If active, break time is drastically increased, as well as the max angle to turn.

&nbsp; &nbsp; &nbsp; &nbsp; - Feel a bit limited on how to further cheese a skilled based game on candy.

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting / Repair \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a tool tip to display if there's an enemy nearby, blocking you from pulling

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where you could not repair even from your backpack, when enemies were near.

&nbsp;

&nbsp; &nbsp; \[ Challenges \]

&nbsp;&nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -CompleteQuestStealth, SCore

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A new challenge objective to monitor your stealth kills during a quest.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; To pass this challenge, you must do consecutive stealth kills until you've reached the desired count.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the stealth kill chain is broken, the Challenge is reset.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the intention is that the full quest be done 100% stealth, set the count to be higher than the expected number of zombies

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Once the Sleeper volumes are all cleared for the QuestObjectiveClear, then the challenge will complete, regardless if

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; the Count is equaled to the count specified.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Examples:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Kill two entities in a row with a stealth kill, during a quest. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="CompleteQuestStealth, SCore" count="2"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Kill all entities in a row with a stealth kill, during a quest. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="CompleteQuestStealth, SCore" count="1000"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -KillWithItem, SCore

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; To pass this challenge, you must killed zombies with the specified item. This extends the KillByTag objective, and thus supports

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; all those attributes as well. Multiple item="" can be listed as a comma-delimited list.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Kill two zombies in a row with a gunHandgunT1Pistol --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="KillWithItem, SCore" count="2" item="gunHandgunT1Pistol" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Rather than item name itself, you could also use item\_tag

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="KillWithItem, SCore" count="2" item\_tags="handgunSkill"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ItemName is checked first, then item tags. If either passes, then vanilla code is checked for the other tags and checks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; You may also add the option entity tags and target\_name\_key for localization.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; By default, the entity\_tags and target\_name\_key is zombie and xuiZombies, respectively. These can be over-ridden via xml.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="KillWithItem, SCore" count="2" item="gunHandgunT1Pistol" entity\_tags="zombie" target\_name\_key="xuiZombies" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Other attributes available are:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; target\_name="zombieMarlene"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; biome="snow"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; killer\_has\_bufftag="buff\_tags"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; killed\_has\_bufftag="buff\_tags"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; is\_twitch\_spawn="true/false"

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Note About Traps:&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the item is a trap, such as a landmine, then the owner ID is not set on it. There is no way to track down, or give exp to a player

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; for the kill. I did add a check for this, so that you can use a landmine for a challenge.&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If a zombie dies from a trap, and the player is within 50 blocks, it will count towards the challenge.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - StealthStreak Challenge&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A new challenge objective to monitor your stealth kills

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; To pass this challenge, you must do consecutive stealth kills until you've reached the desired count.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If a kill is registered, and is not a sneak kill, then the challenge resets.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Kill two entities in a row with a stealth kill --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="StealthStreak, SCore" count="2"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This challenge extends from KillWithItem, and supports all those tags as well.

&nbsp;

Version: 1.0.75.721

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference error when world is null / not ready.

&nbsp;

Version: 1.0.72.659

&nbsp; &nbsp; \[ Process Options \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added additional checks again a player being null or being on dedi.

&nbsp;

Version: 1.0.71.2148

&nbsp; &nbsp; \[ Remote Crafting / Repair \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where 2x the amount of resources was available. Display only bug.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed debug lines.

&nbsp;

Version: 1.0.70.1352

&nbsp; &nbsp; \[ Remote Crafting / Repair \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where ItemActionEntryRepair wasn't detecting ingredients from an open container.

&nbsp; &nbsp; &nbsp; &nbsp; - Added checks for IsUserAccessing to check if the current user has a chest open, allowing them to pull resources from that container.

&nbsp;

&nbsp; &nbsp; \[ CanSway \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference when exiting a game.

&nbsp;

Version: 1.0.65.1554

&nbsp;

&nbsp; &nbsp; \[ No Changes to SCore, only Better Life \]

&nbsp;

&nbsp; &nbsp; \[ SphereII A Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; - 1.0.19.1554

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where errors would occur without NPC Core installed, due to factions.

&nbsp;

&nbsp;

Version: 1.0.64.2041

&nbsp; &nbsp; &nbsp; &nbsp; \[ SCore Options \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added toggle for WeaponSway

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added Toggle for gfx st set 0

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Game needs to be restarted after checked.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Every start after will have that automatically running.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added Toggle for gfx pp enable 0

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Game needs to be restarted after checked.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Every start after will have that automatically running.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \[ Weapon Sway \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added patches to vp\_Weapon / vp\_Camera to block swaying and bob code from running.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This feature is configured via a cvar called "$WeaponSway".&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Value of 0 will enable sway.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Value of 1 or more will disable sway.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is included into 0-SCore, and as a standalone mod.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The standalone mod disables it completely, with no option to toggle it back on.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This feature can be toggled using the SCore Utilities, or through a console command

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added new console Command weaponsway

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - "weaponsway true" will turn on weapon and camera sway.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - "weaponsway false" will turn off weapon and camera sway.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \[ Zombie Random Walk Type \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Removed default Spider / Crawler walk types

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Spider's head position look wonky, and crawlers were too slow.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \[ A Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added notrample tag on fish

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Merged in new plants from blue name.

&nbsp;

Version: 1.0.60.1241

&nbsp; &nbsp; &nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a new MinEvent to allow changing local transform / rotation on a particular transform on an entity.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; action="AdjustTransformValues, SCore" &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; parent\_transform="AK47"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; local\_offset="-0.05607828,0.07183618,-0.02150292"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; local\_rotation="-3.98,-9.826,-5.901"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Optional. Defaults to false --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; debug="true" &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \[ Console Command \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a new console command to assist testing of the above MinEvent.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Use this cautiously.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ReloadSCore buffs

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ReloadSCore entityclasses

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \[ Particles On Block \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Fixed a few issues where particles were being loaded incorrectly, causing a hard crash

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a patch on the init to pre-load Particles

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a check for to keep a particle upon removal of its block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PeristAfterRemove" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Somewhat realistic example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[contains(@name,'emberPile')\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="Particles" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnSpawnParticle" value="#@modfolder(0-SCore\_sphereii):Resources/gupFireParticles.unity3d?gupBeavis02-CampFire,#@modfolder(0-SCore\_sphereii):Resources/gupFireParticles.unity3d?gupBeavis03-Cartoon,#@modfolder(0-SCore\_sphereii):Resources/gupFireParticles.unity3d?gupBeavis04-SlowFire,#@modfolder(0-SCore\_sphereii):Resources/gupFireParticles.unity3d?gupBeavis06-HeavyLight"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnSpawnProb" value="0.1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PeristAfterRemove" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp;

Version: 1.0.59.1007

&nbsp; &nbsp; &nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added missing FreshnessOnly check on the ModifyCVar minevent patch.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The FreshnessOnly patch to execute if the item has the "FreshnessBonus" property on the item, and it's set to true.

&nbsp;

&nbsp;

Version: 1.0.58.1256

&nbsp; &nbsp; \[ Resharpen \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where I confused UseTimes with Quantity.

&nbsp; &nbsp; &nbsp; &nbsp; - When you sharpen an item, it'll remove a random amount from the UseTime, capped at 20% of the total max usages

&nbsp; &nbsp; &nbsp; &nbsp; - Added 2 no location entries to be over-ridden in Localization.txt

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; TooDamagedToSharpen,"This item is too worn out to be resharpened.",""

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; NotDamagedEnoughToSharpen,"This item is still in pretty good shape.",""

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up the code to make it seem like it wasn't developed by a drug addled raccoon.

&nbsp; &nbsp; &nbsp; &nbsp; - If you have used the item 70 times, with a max usage of 250

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - A Random number between 51 and 70 is generated.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - 51 comes from 250 max usage \* 0.2.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - At most, the Use times will be reduced to 51, with a possible minimum of 69.

&nbsp;

&nbsp; &nbsp; \[ Powered Workstation \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check to see if fuel slots were null before checking if anything was in them.

&nbsp;

&nbsp; &nbsp; \[ EntityVehicle \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Harmony patch to EntityVehicle's Kill() to trigger EntityAlive's dropCorpseBlock()

&nbsp; &nbsp; &nbsp; &nbsp; - If the entity vehicle is configured using the following parameters, it'll drop a corpse block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CorpseBlock" value="goreBlockAnimal"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CorpseBlockChance" value="1"/\>

&nbsp;

&nbsp; &nbsp; \[ Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added two new Mod events to subscribe too

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - OnBloodMoonStart / OnBloodMoonEnd. &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - This feature is still under development.

&nbsp;

&nbsp; &nbsp; \[ Solution \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Peace of Mind and Sample Project to SphereII.Mods Solution

&nbsp;

&nbsp; &nbsp; \[ Peace of Mind \] &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the noose block was causing a warning \[ thanks blue name \]

&nbsp;

&nbsp; &nbsp; \[ Sample Project \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an a block warning \[ thanks blue name \]

&nbsp;

&nbsp;

&nbsp;

Version: 1.0.56.1453

&nbsp; &nbsp; \[ Sprinklers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where water sprinklers were not turning on and off on dedicated servers

&nbsp;

&nbsp; &nbsp; \[ Freshness \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed test buff of "buffFreshnessSCore" when using the Freshness system and Food Spoilage.

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference when adding a portal key to the text

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another null reference where there was not a smart mesh on the block

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the player would exist in the same block space as the portal, causing the player unstuck message

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Moved player position up by 1 on teleport.

&nbsp;

&nbsp; &nbsp; \[ Advanced Items - Sharpen \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed the Sharpen feature to put new item right into backpack / ground, rather than through the crafting queue

&nbsp; &nbsp; &nbsp; &nbsp; - Previously, if you cancelled the resharpen from the crafting queue, you'd get the ingredients of the item back, and not the item you were sharpening.

&nbsp;

&nbsp; &nbsp; \[ Spawn Particle On Block \]

&nbsp; &nbsp; &nbsp; &nbsp; - Experimental

&nbsp; &nbsp; &nbsp; &nbsp; - Added a series of Harmony patches under Features/Particles/Harmony/Blocks.xml

&nbsp; &nbsp; &nbsp; &nbsp; - OnBlockDamaged, OnBlockAdded, OnBlockRemove

&nbsp; &nbsp; &nbsp; &nbsp; - This will add the specified particle to the block whenever those events are added, if defined on the block.

&nbsp; &nbsp; &nbsp; &nbsp; - The following syntax is supported:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<block name="blah" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="Particles" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Use this particle when the block is added to the world. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- comma delimited, if you want to randomize which particle. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- otherwise, just a single bundle reference.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnSpawnParticle" value="unitybundle,unitybundle2"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If you want to change the particle based on biome?--\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Use OnSpawn\_\<biome name\> --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnSpawnParticle\_pine\_forest" value="unitybundle,unitybundle2"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Probably of each block that gets a particle --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnSpawnProb" value="0.2"/\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If you want a different particle for when it gets damaged --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnDamagedParticle" value="unitybundle,unitybundle2"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnDamagedParticle\_snow" value="unitybundle,unitybundle2"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="OnDamagedProb" value="0.2"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp; &nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

Version: 1.0.51.1516

&nbsp; &nbsp; \[ Resharpen \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the option would not be properly enabled.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Was looking for the wrong property name.

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="SharpenItem" value="sharpeningStone" /\>

&nbsp;

&nbsp; &nbsp; \[ SphereII A Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; - Many fixes to the models to improve and add hit boxes ( xyth )

&nbsp; &nbsp; &nbsp; &nbsp; - Enables more fishes from pipermac. (xyth)

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed the ModInfo.xml's name entry so it's properly ordered.

&nbsp;

Version: 1.0.49.1202

&nbsp;

&nbsp; &nbsp; \[ Repair From Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted ordering of Nearby Enemy filter

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Check to see if in Party

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Check if nearby entity is in party

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Check if nearby entity is an ally

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Then check if nearby entity can damage you.

&nbsp; &nbsp; &nbsp; &nbsp; - Previously, the "can damage you" check was before the Party check

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved Food Spoilage to a Feature folder

&nbsp; &nbsp; &nbsp; &nbsp; - Food Spoilage items will have a new MetaData called "Freshness", which is a percentage of freshness less max durability.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; currentSpoilage / maxSpoilage

&nbsp; &nbsp; &nbsp; &nbsp; - Freshness percentage is stored as 0,1 value, with 0.1 being 10%, and 1 being 100% fresh.

&nbsp; &nbsp; &nbsp; &nbsp; - The following vanilla code should be able to compare it through a requirement.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionEnd" action="AddBuff" buff="buffStillFresh"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="CompareItemMetaFloat" operation="GTE" value="0.1" key="Freshness"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</triggered\_effect\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New Harmony Patches to allow custom Item Type Icons.

&nbsp; &nbsp; &nbsp; &nbsp; - If the Freshness % is above 0%, it will use the AltItemTypeIcon, if it's defined.

&nbsp; &nbsp; &nbsp; &nbsp; - If no AltItemTypeIcon is defined, nothing will display.

&nbsp; &nbsp; &nbsp; &nbsp; - Once freshness reaches 0%, the ItemTypeIcon will be used, if it's defined.

&nbsp; &nbsp; &nbsp; &nbsp; - Example item entry.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If there's freshness still available, display the campfire icon --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AltItemTypeIcon" value="campfire"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If there's no freshness left, display the cold&nbsp; icon --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ItemTypeIcon" value="cold"/\>

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ FreshnessOnly - A Food Spoilage Sub-Feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Freshness Only property for ItemClass entry.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FreshnessOnly" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - This FreshnessOnly property unlocks a light-weight food spoilage implementation.

&nbsp; &nbsp; &nbsp; &nbsp; - The concept of this feature is to provide an incentive to eat food fresh, without punishing players who are not interested in it.

&nbsp; &nbsp; &nbsp; &nbsp; - If the FreshnessCVar property is defined, then only the cvars listed will be executed again with the multiplier.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FreshnessCVar" value="cvar1,cvar2" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - By default, FreshnessCVar is "all".&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If FreshnessCVar is "none", then all ModifyCVars will be ignored from the multiplier.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Items with this property set to true will not downgrade to another item when spoiled.

&nbsp; &nbsp; &nbsp; &nbsp; - All items in the same stack will lose its freshness at once.

&nbsp; &nbsp; &nbsp; &nbsp; - If this freshness value is 0%, then it will no longer perform calculations

&nbsp; &nbsp; &nbsp; &nbsp; - If this freshness value is 0%, the durability bar will disappear, and the item will appear normally.

&nbsp; &nbsp; &nbsp; &nbsp; - If a freshness value is greater than 0%, then the value of the consumable will be multiplied by that percentage

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionEnd" action="ModifyCVar" cvar="$waterAmountAdd" operation="add" value="20"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; With a freshness value of 0.5 ( 50% )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - the $waterAmountAdd will be increased by 20

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - the $waterAmountAdd will be further increased by 10.&nbsp; &nbsp; 20 \* (.50 + 1 )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The total $waterAmount will be 30

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - When a consumable is ate when it's still fresh, a buff will be applied, letting the player know a bonus is active.

&nbsp; &nbsp; &nbsp; &nbsp; - Example Implementation:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/items/item\[@name='drinkJarBlackStrapCoffee'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Spoilable" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpoiledItem" value="drinkJarBlackStrapCoffee" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ShowQuality" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpoilageMax" value="1000" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FreshnessOnly" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- if specified, it'll only re-trigger the following cvars --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FreshnessCVar" value="cvar1,cvar2" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If there's freshness still available, display the campfire icon --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AltItemTypeIcon" value="campfire"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If there's no freshness left, display the cold&nbsp; icon --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ItemTypeIcon" value="cold"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ SphereII Larger Party \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a XUi/Config/windows.xml to increase the side of the window for more players.

&nbsp;

Version: 1.0.46.1010

&nbsp; &nbsp; \[ EntitySwimingSDX / EntitySwimmingSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where fish were leaving the water.

&nbsp; &nbsp; &nbsp; &nbsp; - Each fish searches for water blocks in its area, and uses that to validate it's pathing.

&nbsp; &nbsp; &nbsp; &nbsp; - If a fish has less than 20 water blocks, it'll despawn.

&nbsp; &nbsp; &nbsp; &nbsp; - If a fish leaves the water, it'll despawn.

&nbsp; &nbsp; &nbsp; &nbsp; - Added new class reference to fix spelling error in Swimming.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EntitySwimmingSDX and EntitySwimingSDX are the same, code-wise.

&nbsp; &nbsp; &nbsp; &nbsp; - Kept spelling error to maintain references

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ A Better Life 1.0.0.732 \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the ModInfo.xml's Name value

&nbsp; &nbsp; &nbsp; &nbsp; - Added the ability to auto-generate the version number.

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the entityclasses.xml for class reference for extends.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 1.0.45.1058

&nbsp; &nbsp; \[ Check Items For Valid Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another null reference when blocking an item from the NPC's loot container.

&nbsp; &nbsp; &nbsp; &nbsp; - Added filter for ItemValue's MetaData to exclude them from being added to a chest

&nbsp; &nbsp; &nbsp; &nbsp; - If an ItemValue has a Meta Data of "NoStorage", with a value greater than 0, it will be blocked.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a few new properties to NPCs to block them from being added to storage.

&nbsp; &nbsp; &nbsp; &nbsp; - These are processed regardless of tags on the storage container or item.

&nbsp; &nbsp; &nbsp; &nbsp; - When an NPC is being picked up, NoStorage is read from the entityclass.

&nbsp; &nbsp; &nbsp; &nbsp; - By default, without this property, storage is allowed.

&nbsp; &nbsp; &nbsp; &nbsp; - npcNoStorage localization is added to the 0-SCore's Localization

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example syntax:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/entity\_classes/entity\_class\[@name='npcMeleeTemplate'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="NoStorage" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisallowedKey" value="npcNoStorage" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;&nbsp; &nbsp;

Version: 1.0.45.853

&nbsp; &nbsp; \[ Check Items For Valid Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference when opening up zombie loot bags, because they do not have block properties.

&nbsp; &nbsp; &nbsp; &nbsp; - Questioning life choices that I did not name this feature correctly, and will be forever doomed calling it "Check Items For valid Containers"

&nbsp; &nbsp; &nbsp; &nbsp; - Added additional check for block at the tile location's position

&nbsp;

&nbsp; &nbsp; \[ ModEvents \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed a usefuless warning about duplicate mods folder ( this is the standard now )

&nbsp; &nbsp; &nbsp; &nbsp; - This provides a quick hash of all installed mods, allowing overhauls to quickly see at a glance if it matches the expected value.

&nbsp; &nbsp; &nbsp; &nbsp; - The hash is made up of modlet name + version number.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If more mods are installed than expected, or it has different version numbers, the hash will change.

&nbsp; &nbsp; &nbsp; &nbsp; - Changed the mod hash from a GetHashCode() to a truncated Sha256 value

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Modlet List Hash: 7E5FF

&nbsp;

Version: 1.0.44.1602

&nbsp; &nbsp; \[ Check Items For Valid Containers\]

&nbsp; &nbsp; &nbsp; &nbsp; - Introduced a new feature through a series of Harmony patches that allows you to filter items from storage containers.

&nbsp; &nbsp; &nbsp; &nbsp; - Allows you to filter items being added to any given Loot Container based on tags.

&nbsp; &nbsp; &nbsp; &nbsp; - A container with the AllowTags set to "all", will allow all items.

&nbsp; &nbsp; &nbsp; &nbsp; - A container with no AllowTags or DisallowTags will not be checked at all, and act normally.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a loot container has the following property, then it will only allow items that have those tags to be stored.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Only melee, axe, and repairTool items are allowed to be added --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- But it will not accept any lightarmor --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllowTags" value="melee,axe,repairTool" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisallowTags" value="lightarmor" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Items.xml entry --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<item name="meleeToolRepairT0StoneAxe"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Tags" value="axe,melee,light,tool,longShaft,repairTool,miningTool,attStrength,perkMiner69r,perkMotherLode,perkTheHuntsman,canHaveCosmetic,harvestingSkill,corpseRemoval"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Example --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<block name="cntSphereTagTest"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="cntWoodWritableCrate"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="LootList" value="playerWoodWritableStorage"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllowTags" value="melee,axe,repairTool" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If an item is blocked, a denied UI sound will be triggered.

&nbsp; &nbsp; &nbsp; &nbsp; - If an item is dragged and dropped in a blocked container, a tooltip will also display.

&nbsp; &nbsp; &nbsp; &nbsp; - Shift clicking on an item to move it will play the denied UI.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a block has the following Property, this will be used to check for localization and display a custom blocked message.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisallowedKey" value="NoPickUpForNPCs" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - This property can also exist on the Item entry as well, and will over-ride the block's message, if it's set.

&nbsp; &nbsp; &nbsp; &nbsp; - If not otherwise set, the default localization entry will be displayed.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

Version: 1.0.43.1207

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed the DynamicMeshChunk update, which was likely needless, and likely caused a performance issue.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property on a block to replace the target block with an ExtinguishedUpgradeBlock.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name='ExtinguishedUpgradeBlock' value='burntBlock' /\>

&nbsp; &nbsp; &nbsp; &nbsp; - When a block is extinguished, it will turn into this block.

&nbsp; &nbsp; &nbsp; &nbsp; - Damage from the original block is transfered over to the new block

&nbsp; &nbsp; &nbsp; &nbsp; - If the damage from the original block is greater than the new block's max health, it'll turn into an air block.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ SphereII Larger Parties \]

&nbsp; &nbsp; &nbsp; &nbsp; - New modlet that allows Parties up to 100 members.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Minimum exp value for shared exp.

&nbsp; &nbsp; &nbsp; &nbsp; - Default Minimum Exp is 200.

&nbsp; &nbsp; &nbsp; &nbsp; - Not included into 0-SCore, because there is a transpiler patch.

&nbsp;

Version: 1.0.39.746

&nbsp;

&nbsp; &nbsp; \[ One Block Crouch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled one block crouch by default.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Take And Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the original default behaviour was broken.

&nbsp; &nbsp; &nbsp; &nbsp; - A new Configuration Block entry called "Legacy" is set to true, going to default behaviour.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- To enable advance configuration settings. --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPickUpAndPlace'\]/property\[@name='Legacy'\]/@value"\>false\</\>

&nbsp;

Version: 1.0.38.1615

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted references within the patches to use their full \_\_instance values, rather than creating shorter forms for cleanliness

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a stack was spamming unlimited rotten meat

&nbsp;

&nbsp; &nbsp; \[ 0-SCore Blocks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new class to blocks.xml to support PickUpAndReplace features.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="AdvancedPickUpAndPlace"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Logging" value="false"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT1ClawHammer" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp;

&nbsp; &nbsp; \[ Take And Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - When a TakeWithTools property is set, the default item of clawHammer gets cleared.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed the ordering of material checks according to the xml defined order.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> is Block a Valid Material to pick up?

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Do we need to check the hand item for pick up?

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Are we holding one of those tools?

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Does our current hand item have the proper material tag?

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Trying a new design pattern.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Hold unto your hats.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Created some helper shortcuts in order to reduce hard coding many references in the blocks.xml/shapes.xml

&nbsp; &nbsp; &nbsp; &nbsp; - If the TakeWithTool property exists on the block / shape, then a lookup against the AdvancedPickUpAndPlace class is triggered.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> ValidMaterials operates the same style of lookup.

&nbsp; &nbsp; &nbsp; &nbsp; - This lookup uses the value of the TakeWithTool from the block/shape as a key to an entry in AdvancedPickUpAndPlace.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; For Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- blocks.xml --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="WoodenFenceTools" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ValidMaterials" value="woodMaterial"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Config Block --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="AdvancedPickUpAndPlace"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Logging" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT1ClawHammer" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WoodenFenceTools" value="meleeToolRepairT0StoneAxe,meleeToolRepairT0TazasStoneAxe,meleeToolRepairT1ClawHammer,meleeToolAxeT1IronFireaxe,meleeToolAxeT2SteelAxe,meleeToolAxeT3Chainsaw"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="woodMaterial" value="Mwood\_weak,Mwood\_regular"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - You may append to the class with your own unique keys

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPickUpAndPlace'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WoodenFenceTools" value="meleeToolRepairT0StoneAxe,meleeToolRepairT0TazasStoneAxe,meleeToolRepairT1ClawHammer,meleeToolAxeT1IronFireaxe,meleeToolAxeT2SteelAxe,meleeToolAxeT3Chainsaw" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

Version: 1.0.37.1432

&nbsp; &nbsp; \[ Localization \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated some missing localization entries.

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a stack was spamming unlimited rotten meat

&nbsp; &nbsp; &nbsp; &nbsp; - Issue was related to the Spoilage meter on an item not being reset properly after each spoiled item.

&nbsp;

&nbsp; &nbsp; \[ Jiggle Adjustments \]

&nbsp; &nbsp; &nbsp; &nbsp; - If you are under 18, stop reading.

&nbsp; &nbsp; &nbsp; &nbsp; - This is mostly for xyth, who is more assuredly considered old enough to view.

&nbsp; &nbsp; &nbsp; &nbsp; - Exposed two properties for EntityAlive's:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Always enable the jiggle script, regardless of distance --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AlwaysJiggle" value="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Never downscale the AI, regardless of distance --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="NeverScaleAI" value="true" /\>

&nbsp;

&nbsp;

Version: 1.0.32.940

&nbsp;

&nbsp; &nbsp; \[ CompoPackTweaks \]

&nbsp; &nbsp; &nbsp; &nbsp; - main host for the CompoPackTeaks, which is used by the CompoPack Team

&nbsp; &nbsp; &nbsp; &nbsp; - You do not need to install this yourself for compopack; they supply it.

&nbsp; &nbsp; &nbsp; &nbsp; - Removes the warning for the DMS when new traders are added.

&nbsp; &nbsp; &nbsp; &nbsp; - Can be used by other groups for the same purpose.

&nbsp;

&nbsp; &nbsp; \[ ObjectiveGiveBuffSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed the hard-coded "buff" word after the "Get \<Buff\>" string.

&nbsp;

&nbsp; &nbsp; \[ Take And Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a property option to block / shape to allow filtering based on hand item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="clawHammer,stoneAxe" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - If this property is specified, the Take Prompt will only show when you are holding that item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This happens after we've checked ValidMaterial, and passed the material check for pick up.

&nbsp; &nbsp; &nbsp; &nbsp; - If this property is not specified, then the Take Prompt will show up for those blocks.

&nbsp; &nbsp; &nbsp; &nbsp; - Note: HoldingItem property is still valid. The item(s) specified in this property will half the time it takes for the block.&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If the item that you are holding has the tag "silenttake", then no sound will be played when a block is taken.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This happens regardless if the tool is specified in TakeWithTool or HoldingItem.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If you can take a block, and have that tag on your hand item, no sound will be played.

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the "Take Sound" to be more appropriate for the material you are taking.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Wooden sound for wood materials. Steel sound for steel materials.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a property option CheckToolForMaterial, with the default being false.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CheckToolForMaterial" value="true"/

&nbsp; &nbsp; &nbsp; &nbsp; - If this property is defined and set to true, then the block will check for a tag on the holding item

&nbsp; &nbsp; &nbsp; &nbsp; - The tag on the holding item must be the material ID that is allowed to be picked up.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<item name="meleeToolRepairT0StoneAxe"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Allow the stone axe to pick up any block that is Mwood\_weak or Mwood\_regular.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Tags" value="\<ommitted for clarity\>,Mwood\_weak, Mwood\_regular"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- full example : --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/shapes/shape\[@name='windowBoarded'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="TakeAndReplace, SCore"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CanPickup" value="true"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeDelay" value="8"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PickUpBlock" value="woodShapes:VariantHelper"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Only allow picking up window board blocks that are weak or regular wood --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ValidMaterials" value="Mwood\_weak,Mwood\_regular"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Only allow picking up blocks with this tool being held. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT0StoneAxe,meleeToolRepairTazaStoneAxe"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Check the currently held tool's tag for the material of the block / shape being picked up --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- note: That means that the stone axes must have a Mwood\_weak tags in order to pick up those blocks --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CheckToolForMaterial" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp;

&nbsp;

Version: 1.0.31.1121

&nbsp; &nbsp; \[ Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new folder Scripts/Events

&nbsp; &nbsp; &nbsp; &nbsp; - Added new event EventOnBuffAdded.OnBuffAdded, which is triggered whenever a buff is added.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This event was not strictly necessary for the ObjectiveBuffSDX quest, but left just in case it's useful.

&nbsp; &nbsp; &nbsp; &nbsp; - Moved EventOnEnterPoi.OnEnterPoi to this new folder. This event is fired whenever a player enters the POI bounds.

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with ObjectiveBuffSDX by adding in the necessary event hooks

&nbsp; &nbsp; &nbsp; &nbsp; - ObjectiveBuffSDX will be checked whenever a buff is added, or if a buff is already present, when the objective is current.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up QuestActionGiveBuff

&nbsp; &nbsp; &nbsp; &nbsp; - Added example syntax in quests.xml of 0-SCore

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BuffSDX, SCore" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="phase" value="3" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="buff" value="buffIsOnFire" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</objective\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="GiveBuffSDX, SCore"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="value" value="buffRadiation01" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="on\_complete" value="false"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="phase" value="4" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</action\>

&nbsp;

&nbsp; &nbsp; \[ Take and Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a material filter to the PickUpAndReplace block.

&nbsp; &nbsp; &nbsp; &nbsp; - If the block or shape does not have the listed material, the prompt will not show up, nor will the block work.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed some default shapes and blocks from the Take And Replace modlet.

&nbsp; &nbsp; &nbsp; &nbsp; - Default: "Mwood\_weak,Mwood\_weak\_shapes,Mwood\_shapes";

&nbsp; &nbsp; &nbsp; &nbsp; - If a block / shape has the following property, it will use them over the default.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ValidMaterials" value="" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - It is a comma-delimited list.&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

Version: 1.0.30.1042

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue when NPCs could not move around, and were stuck in inital pose.

&nbsp;&nbsp; &nbsp;

&nbsp;

Version: 1.0.29.1609

&nbsp;

&nbsp; &nbsp; \[ SmartText Mesh \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Harmony patch to protect against null reference due to the Signs Feature.

&nbsp; &nbsp; &nbsp; &nbsp; - Sign Feature hides the wooden mesh and Text from showing up. This harmony patch protects against

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; when the text is changing, and the TextMesh isn't enabled (yet).

&nbsp;

&nbsp; &nbsp; \[ Signs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed issues with signs not generating correctly.

&nbsp; &nbsp; &nbsp; &nbsp; - ImageWrapper, the basis of the image signs, has been modified to support a VideoPlayer

&nbsp; &nbsp; &nbsp; &nbsp; - Gifs are no longer supported unfortunately due to shader issues.

&nbsp; &nbsp; &nbsp; &nbsp; - Gif and Gifv links are converted by ImageWrapper to be a mp4 URL.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This probably only effectively works if you use an imgur link.

&nbsp; &nbsp; &nbsp; &nbsp; - This is then fed to the VideoPlayer as a Source URL.

&nbsp; &nbsp; &nbsp; &nbsp; - When the http:// link is removed, the sign is reverted back to vanilla texture and mesh.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

Version: 1.0.28.1841

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference when picking up an NPC and selecting their item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It was storing a LootListName, which may be null, causing the null ref.

&nbsp;

&nbsp; &nbsp; \[ Signs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with http:// images not displaying correctly on signs.

&nbsp; &nbsp; &nbsp; &nbsp; - Problem was identified that the new shader on the signs weren't allowing it.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a SCoreModEvents.GetStandardShader() that returns a Standard shader.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When using a custom http:// link, it will switch to this shader.

&nbsp; &nbsp; &nbsp; &nbsp; - A Redesign is necessary.

&nbsp; &nbsp; &nbsp; &nbsp; - Known Issue: URL text still shows up. Sometimes image doesn't.

&nbsp;

Version: 1.0.25.1115

&nbsp; &nbsp; - Rebuilt, and fixed against b326.

&nbsp;

&nbsp; &nbsp; \[ Take And Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference if the PickedUpItemValue was null on a block.

&nbsp;

Version: 1.0.23.1434

&nbsp;

&nbsp; &nbsp; \[ Soft Hands \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where Soft hands was not negated by the new equipment system

&nbsp;

&nbsp; &nbsp; \[ Take And Replace \]

&nbsp; &nbsp; &nbsp; &nbsp; - Modifed the class to better support shapes.

&nbsp; &nbsp; &nbsp; &nbsp; - If a property called PickUpBlock is available, it'll give you whatever resource is listed there.

&nbsp; &nbsp; &nbsp; &nbsp; - If the property is not there, it'll give you the same block you pulled off.

&nbsp; &nbsp; &nbsp; &nbsp; - Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/shapes/shape\[@name='windowBoarded'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="TakeAndReplace, SCore"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CanPickup" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeDelay" value="8"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PickUpBlock" value="resourceWood"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp; &nbsp; &nbsp; &nbsp; -\> Order of reading PickUpBlock:&nbsp; current block, PickUpBlock from Shape, and PickUpBlock from block.

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a Portal Null reference when trying to access the block.

&nbsp;

Version: 1.0.22.1055

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up old debug statements.

&nbsp;

&nbsp; &nbsp; \[ NPC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null reference when opening a backpack from a dead NPC

&nbsp;

&nbsp; &nbsp; \[ Broadcast \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the button was not working properly

&nbsp;

&nbsp; &nbsp; \[ Localization \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed some localization settings.

&nbsp;

Version: 1.0.19.1056

&nbsp; &nbsp; - Restructured Repo to include a top level Mods folder.

&nbsp;

Version: 1.0.19.944

&nbsp; &nbsp; \[ Powered Workstations \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where workstations would get free power if they did not have RequirePower set to true.

&nbsp;

Version:1.0.18.1549

&nbsp;

&nbsp; &nbsp; \[ Pathing Cube \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a Pathing cube would throw a null reference.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Got an updated block from xyth

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Updated the code to work with TextMesh.

&nbsp;

&nbsp; &nbsp; \[ Challenges \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a challenges.xml file, all commented out.

&nbsp; &nbsp; &nbsp; &nbsp; - Shows how to add a new category, group, and challenges.

&nbsp;

Version: 1.0.18.2207

&nbsp;

&nbsp; &nbsp; - Rebuild against b317

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed broken reference in UAITaskMoveToTarget.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This used to set a reference to the closes enemy and player. However, those fields are no longer available.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Player reference is now set up for aiClosestPlayer.

&nbsp;

Version: 1.0.17.1452

&nbsp; &nbsp; - Recompiled against latest experimental build

&nbsp; &nbsp; - Fixed a few over-rides that changed in EntityAliveSDX, and AddBuff()

&nbsp;

&nbsp; &nbsp; \[ Known Issues \]

&nbsp; &nbsp; &nbsp; &nbsp; - Pathing Cubing Errors out on save.

&nbsp;

&nbsp; &nbsp; \[ Advanced Items - Scrap \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another issue where the temporary recipe was adjusting the master recipe, causing scrap information to be lost.

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Documenting a global Block Property for FullStackSpoil. This will cause the entire stack to spoil at once, rather than individual.

&nbsp; &nbsp; &nbsp; &nbsp; - \<property name="FullStackSpoil" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - This property may be defined on individual items to over-ride the global result.

&nbsp;

&nbsp; &nbsp; \[ ItemValue Clone() \]

&nbsp; &nbsp; &nbsp; &nbsp; - Modified the Patch to ItemValue to be a Postfix, and only re-does the Metadata dictionary, if conditions are correct to execute.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - See previous release notes about the Meta Data for details.

&nbsp;

Version: 1.0.15.1402

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where PreserveBonus was not being calculated correctly.

&nbsp; &nbsp; &nbsp; &nbsp; - NOTE

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Identified a potential issue with the ItemValue's Meta data is not being properly disconnected when a stack is split.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The result of that is when we store the Item's next spoilage tick is shared between the stack.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a stack is split, the next spoilage tick is still synced up with all stacks from the original

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When spoilage is applied to the first stack, all child stacks will also spoil at the same rate, regardless of location.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - As a workaround, I have added a new blocks.xml property that patches ItemValue's Clone() call.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This patch is only fired when Food spoilage is enabled, and only if the item supports food spoilage itself.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Default is false, do not apply this patch regardless.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='FoodSpoilage'\]/property\[@name='UseAlternateItemValue'\]/@value"\>true\</set\>

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Advanced Items - Scrap \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue when scrapping an item, it would allow unlimited crafting of that item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - oops.

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up code a bit.

&nbsp;

Version: 1.0.14.1543

&nbsp; &nbsp; \[ Anti Nerd Pole \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a block was consumed on a failed placement.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Still needs testing on MP.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Lock Code \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed a Debug statement about Mouse 0.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a CanCollideWith() check, from EntityAliveV2.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - To enable this, set \<property name="CanCollideWithLeader" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Default is true, it can collide with leader.

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Refactored Food Spoilage to use ItemValue's MetaData, instead of UseItem

&nbsp; &nbsp; &nbsp; &nbsp; - Created several helper methods, and cleaned up references

&nbsp; &nbsp; &nbsp; &nbsp; - Updated variables to follow project standards.

&nbsp;

Version: 1.0.10.1107

&nbsp; &nbsp; \[ SCore Utility Settings \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Sirillion modified window

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toggle to force vanilla lock picking, if Locks is installed

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toggle to force Locks to be used, if installed, regardless of keyboard / controller

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toggle to mute Trader Rekt

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toggle to mute all Trader's voices.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toggle to mute NPC foot steps

&nbsp; &nbsp; &nbsp; &nbsp; - This screen can be manipulated through xpath to remove features in overhauls that may not be desirable.

&nbsp;

&nbsp; &nbsp; \[ Advanced Lock Picking \]

&nbsp; &nbsp; &nbsp; &nbsp; - New-ish UI window for Advanced Lock picks with some cleaner description.

&nbsp; &nbsp; &nbsp; &nbsp; - Added new lines in the blocks.xml to allow customized key bindings

&nbsp; &nbsp; &nbsp; &nbsp; - These are comma delimited list, so you may add more to the list.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Left" value="Keypad4" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Right" value="Keypad6" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Turn" value="Keypad8,Keypad5,Keypad2" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Defaults are still hard coded:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - A / D / Space

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Joy stick support

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Mouse support - Scroll up / down to move, click to try.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Follows mouse position as well.

&nbsp;

&nbsp; &nbsp; \[ Challenges \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added support for custom challenges

&nbsp; &nbsp; &nbsp; &nbsp; - Features/Challenges

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Uses a Harmony patch to allow proper checks

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; - Added new Enter POI Challenge.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; POIs can be referenced by prefab name using the prefab attribute.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="EnterPOI, SCore" prefab="abandoned\_house\_04" count="10"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; POIs can also be referenced by POI Tags.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="EnterPOI, SCore" tags="wilderness" count="1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Objectives that list both name, and tags, must match both to pass the objective.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="EnterPOI, SCore" prefab="abandoned\_house\_04" tags="wilderness" count="1"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ Auto Redeem Challenges \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed a check on the MinEventActionAutoRedeemChallenges that was checking if there was any any challenges to redeem

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In reality, this was just duplicating the same loop as it was going to do anyway.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added Harmony Patch and cvar for AutoRedeeming, available through the SCore Utility Screen

&nbsp;

&nbsp; &nbsp; \[ Disable Flickering \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Harmony patch to disable flickering lights and lightening flashes.

&nbsp; &nbsp; &nbsp; &nbsp; - See Config/blocks.xml to toggle on or off.

&nbsp;

&nbsp; &nbsp; \[ Block Configuration \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new optional parameter to CheckFeatureStatus().

&nbsp; &nbsp; &nbsp; &nbsp; - Defaults to false, which is typical behaviour of checking the Configuration Block for the setting.

&nbsp; &nbsp; &nbsp; &nbsp; - If true is passed as the third parameter, then it'll check the local player's cvar.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; public static bool CheckFeatureStatus(string strClass, string strFeature, bool checkCVarFirst = false)

&nbsp; &nbsp; &nbsp; &nbsp; - This is useful if there's a feature you want to expose to the SCore Utility Settings screen

&nbsp;

&nbsp; &nbsp; \[ Transmogrifier \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a FastTag check for Crawler to exclude them

&nbsp;

&nbsp; &nbsp; \[ TriggeredSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a typo that could cause a null ref if a property was not specified

&nbsp; &nbsp; &nbsp; &nbsp; - Added support for passing cvar from player to animators

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CopyCVarToAnimator" value="cvar1;cvar2;cvar3" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - This will loop around the animator, doing a SetFloat() on the animator, using the cvarname, and cvar value.

&nbsp;

&nbsp; &nbsp; \[ ToggleButtonCVar \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new controls.xml entry for ToggleButtonCVar

&nbsp; &nbsp; &nbsp; &nbsp; - This allows you to define a cvar and have it tied to a cvar on the local player

&nbsp; &nbsp; &nbsp; &nbsp; - This is used in the SCoreUtilities to allow adding toggle buttons quicker, without modifying c# code.

&nbsp; &nbsp; &nbsp; &nbsp; - Add in a new toggleButtonCVar to SCoreUtilities window.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<togglebuttonCVar name="xuiSCoreUtilsLockPick" caption\_key="xuiSCoreUtilsLockPick" cvar="LegacyLockPick"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; tooltip\_key="xuiLockPickingToolTip" width="290" height="32" depth="3" /\>

&nbsp;

Version: 1.0.5.826

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added code to disable sound from a sprinkler when being destroyed.

&nbsp; &nbsp; &nbsp; &nbsp; - Merged Yakov's changes for optional setting for Sprinklers to require to be connected to pipes to work.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RequirePipesForSprinklers" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Default is false; no change from original.

&nbsp;

&nbsp; &nbsp; \[ TriggeredSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up class a bit

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the prompt would not show up when needed.

&nbsp;

&nbsp; &nbsp; \[ SphereII Peace of Mind \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged SphereII PG13 into Peace of Mind modlet

&nbsp; &nbsp; &nbsp; &nbsp; - Mutes Rekt's audio to clean up his abbrasive attitude

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This was easier than trying to go through each of his audio dialogs, and finding out which ones

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; where least offensive.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed Noose blocks, replacing them with Air.

&nbsp; &nbsp; &nbsp; &nbsp; - Changes the Party Girl's model to be that of Marlene's.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Quests, Challenges, etc are still working.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed the block with bodies hanging from pillar.

&nbsp; &nbsp; &nbsp; &nbsp; - If 0-SCore is available, flickering / pulsating lights will stay constantly on.

&nbsp; &nbsp; &nbsp; &nbsp; - Removes the lightning flashes.

&nbsp;

&nbsp;

Version: e1.0.1.1224

&nbsp;

&nbsp; &nbsp; Available: https://github.com/SphereII/SphereII.Mods/tree/1.0e

&nbsp;

&nbsp; &nbsp; - Initial release of 0-SCore for 1.0 experimental.

&nbsp; &nbsp; - There is probably a TON of broken stuff still

&nbsp; &nbsp; - Overhaulers can start to consume and test out their features.

&nbsp;

&nbsp; &nbsp; \[ 1.0 Port \]

&nbsp; &nbsp; &nbsp; &nbsp; - Update public field changes in the console commands

&nbsp; &nbsp; &nbsp; &nbsp; - Update many FastTags

&nbsp; &nbsp; &nbsp; &nbsp; - Removed UMA Patches

&nbsp; &nbsp; &nbsp; &nbsp; - Probably much to do&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Converted CheckBlocks into a coroutine.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Will process 10 blocks per frame now.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Changes are still distributed to all clients at the same time

&nbsp; &nbsp; &nbsp; &nbsp; - Added a rainfall check.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Gives a bonus to extinguish chance when raining.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Doubles the Change To Extinguish.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This might not stay.

&nbsp; &nbsp; &nbsp; &nbsp; - If FireSound is set to None, then no sound will play.

&nbsp; &nbsp; &nbsp; &nbsp; - Changed CheckFireProximity to default to -1 if not close to fire.

&nbsp;

&nbsp; &nbsp; \[ MinEffect \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added an AutoRedeemChallenges mineffect. Add to something like buffstatus01

&nbsp; &nbsp; &nbsp; &nbsp; - Auto redeems all completed challenges.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger = "onSelfBuffUpdate" action="AutoRedeemChallenges, SCore"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting / Repair \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated code to use the TEFeature for lootable

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up repair code

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ skipnewsscreen \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added command line parameter to skip starting news screen

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -skipnewsscreen

&nbsp; &nbsp; &nbsp; &nbsp; - When the score's -autostart command argument is used, it will also skip the news screen.

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Powered Workstation \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted fuel checks on wireless power feature.

&nbsp; &nbsp; &nbsp; &nbsp; - If there's alternative fuel, such as wood, this will be used as a priority.

&nbsp; &nbsp; &nbsp; &nbsp; - If there's no alternative fuel, then it will check for wireless power.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If wireless power is found, then burn time will be set to 15f.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a wireless power is not found, then burn time will be set to 0.

&nbsp;

&nbsp; &nbsp; \[ Spawn Entity On Death \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where, when using an entitygroup, was always picking the first entry

&nbsp;

Version: 21.2.205.1412

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the random expiry time for extinguished smoke.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed an additional RemoveFire() from the Extinguish MinEffect.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It was removing the fire, then extinguishing the fire, which also removed the fire.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where resetting a POI with a fire trap on would extinguish the fire trap, although keep its damaging effect.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Changed the SetBlock to check if the burning block is in the Fire Map before resetting it's particle.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This may have a side effect where there is a potential that not all fire will be extinguished from a quest-resetted POI.

&nbsp;

&nbsp; &nbsp; \[ Powered Workstation \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed a check on if the current fuel is below 0.5.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Powered workstation will now check on each Update Tick, and add 15 fuel

&nbsp; &nbsp; &nbsp; &nbsp; - Removed a call to get the block from the chunk position, rather than using the locally available block information.

&nbsp;

&nbsp; &nbsp; \[ Spawn On Death \]

&nbsp; &nbsp; &nbsp; &nbsp; - The Spawn on Death hooks have been expanded to support passing cvar and buffs over to the new entity.

&nbsp; &nbsp; &nbsp; &nbsp; - This change also introduces a new method to spawn entities that need this functionality.

&nbsp; &nbsp; &nbsp; &nbsp; - The following new properties are supported on the source entity (ie, the entity that is dying)

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Spawn in using a method from FuriousRamsay to simplying spawning --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This can be set without actually copying over cvars and buffs --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathAltSpawn" value="true" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If any of the following properties are not found, then nothing is done for them --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Copy all cvars over from the source to the new entity. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathCVarFilter" value="all" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Copy all cvars that contain the word guppy. Position of the \* does not matter. It's a contains check. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathCVarFilter" value="guppy\*" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Copy all buffs over from the source to the new entity. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathBuffFilter" value="all" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Copy all buffs that contain the word guppy. Position of the \* does not matter. It's a contains check. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathBuffFilter" value="guppy\*" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Both style of filters are comma delimited. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathBuffFilter" value="buffStatus, buffIsOnFire, buffIs\*" /\>

&nbsp;

Version: 21.2.170.702

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed miswording on comment on smoke particle

&nbsp; &nbsp; &nbsp; &nbsp; - Made a change to particle rotation in an attempt to fix sideway smokes.

&nbsp; &nbsp; &nbsp; &nbsp; - Changed the ordering of fire/smoke particles to read RandomParticles first, then checks if blocks / materials had overrides

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Previously, if Random Particles was used, they would over-ride individual blocks

&nbsp; &nbsp; &nbsp; &nbsp; - Documenting that RandomFireParticle and RandomSmokeParticle exist.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is the documentation evidence.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will randomly select one of the particles in each one to display.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - You may use "NoParticle" to add a blank, ie skip, a particle.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='FireManagement'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RandomFireParticle" value="#@modfolder(0-SCore\_sphereii):Resources/guppySmokeParticles.unity3d?gupSmoke1,#@modfolder(0-SCore\_sphereii):Resources/guppySmokeParticles.unity3d?gupSmoke2,#@modfolder(0-SCore\_sphereii):Resources/guppySmokeParticles.unity3d?gupSmoke5" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RandomSmokeParticle" value="#@modfolder(0-SCore\_sphereii):Resources/guppySmokeParticles.unity3d?gupSmoke3,#@modfolder(0-SCore\_sphereii):Resources/guppySmokeParticles.unity3d?gupSmoke4" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue in the ObjectiveGotoPOISDX where the random prefab name was being selected at initialiation,

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; rather than each time the quest is triggered.

&nbsp; &nbsp; &nbsp; &nbsp; - Before searching for the prefab, if the property name PrefabNames is set, it'll randomly pick one.

&nbsp; &nbsp; &nbsp; &nbsp; - Removed extra debug logs from ObjectiveBuffSDX

&nbsp;

Version: 21.2.151.1612

&nbsp;

&nbsp; &nbsp; \[ Quests.xml \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a starting comment was missing.

&nbsp;

&nbsp; &nbsp; \[ Encumbrance \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check for mods on items, and calculate those item weights appropriately.

&nbsp; &nbsp; &nbsp; &nbsp; - Refactored a bit of the code to clean it up, and reduce duplicate checks.

&nbsp;

&nbsp; &nbsp; \[ One Block Crouch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Is Crouched check before lowering the camera.

&nbsp;

&nbsp; &nbsp; \[ Code Added, but not compiled \]

&nbsp; &nbsp; &nbsp; &nbsp; - NPCv2 code has been added, but excluded from building

&nbsp;

Version: 21.2.101.931

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; New Property in the blocks.xml called EnemyDistanceToTalk, under AdvancedNPCFeatures.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="EnemyDistanceToTalk" value="10" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; This value is used to determine how close an enemy needs to be, to block the NPC from talking with you.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A value of 0 or less will block this check, allowing you to talk to NPCs in all conditions.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A value of 5 will block NPC dialog options if an enemy is within 5 blocks of it.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Default is a value of 10.

&nbsp;

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; Added new requirement to dialog called EnemyNearBy. This is meant to work in conjunction with the EnemyDistanceToTalk,

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; allowing you to disable an enemy check for the overall dialog, while also providing the ability to hide certain dialog&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; responses that may not be appropriate when in a battle.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; This will show the requirement if it the enemy is within 10 blocks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="EnemyNearby, SCore" id="10" requirementtype="Hide" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; This will hide the requirement if it the enemy is within 10 blocks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="EnemyNearby, SCore" id="10" value="not" requirementtype="Hide" /\>

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; Added additional check for EnemyNearBy for remote crafting to take in consideration if a player is nearby,

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if they are in the same party, or are friends with each other.

&nbsp;

&nbsp;

Version: 21.2.80.1026

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged khzmusik's fix to protect a player's followers from their own explosions.

&nbsp;

&nbsp;

Version: 21.2.78.935

&nbsp;

&nbsp; &nbsp; \[ Lock Pick \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed Debug.Log in Lock picking, and replaced with a Logging check to display.

&nbsp;

&nbsp; &nbsp; \[ Particle Attractor \]

&nbsp; &nbsp; &nbsp; &nbsp; - Refactored FromAttackTarget to enhance functionality.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Minimum Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="SetParticleAttractorFromAttackTarget, SCore" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Typical Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="SetParticleAttractorFromAttackTarget, SCore" cansee="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Full Example:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="SetParticleAttractorFromAttackTarget, SCore"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; cansee="false" &nbsp; \<\!-- Does the zombie need to see the player? --\>&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; speed="10" &nbsp; \<\!-- Optional. Default to 5.&nbsp; How fast the particle should go.&nbsp; --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; transform="Particle attractor"&nbsp; &nbsp; \<\!--&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Optional. If not specified, it'll look for the first particleAttractorLinear script.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Searches through the entire zombie for the transform with this name.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; It actually searches for all Particle Systems, then checks the transform name

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; so the effect is the same.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \*\* If the particleAttractorLinear does not appear on the transform, it'll add it \*\*

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; target\_transform="hips" /\>&nbsp; &nbsp; &nbsp; &nbsp; \<\!--&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Optional. If not specified, it'll attach to the Head.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This allows you to specify a target transform, which transform to attach the particle too.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If this transform does not actually exist, it won't attach to any.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "head" and "hips" are shortcuts to GetHeadTransform() and GetPelvisTransform().

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; All others search.&nbsp; --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp;

Version: 21.2.54.843

&nbsp; &nbsp; \[ Disable Flickering Lights \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Feature for Flickering Lights, and a matching Config Block Entry

&nbsp; &nbsp; &nbsp; &nbsp; - This will change all the Flickering lights to be static lights.

&nbsp; &nbsp; &nbsp; &nbsp; - This will disable lightning effects.

&nbsp;

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPrefabFeatures'\]/property\[@name='DisableFlickeringLights'\]/@value"\>true\</set\>

&nbsp;

&nbsp; &nbsp; \[ Peace Of Mind 21.2.1.0 \]&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Updated Peace of Mind to only remove the Noose block with an air, leaving the other ropes available.

&nbsp; &nbsp; &nbsp; &nbsp; - Added Disabling of Flickering lights, if 0-SCore is available.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If SCore is not available, it'll display a harmless warning.

&nbsp;

Version: 21.2.52.1028

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged in khzmusik's dialog changes:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added new DialogRequirement of IsSleeper

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Requires that the dialog's NPC must have been spawned into a prefab sleeper volume.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added \`IDialogOperator\` interface for requirements and actions that accept an "operator" attribute

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Updated Harmony patches to \`DialogFromXML\` to use the interface

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - \`DialogActionAddCVar\`, \`DialogRequirementFactionValue\`, \`DialogRequirementHasCvar\`, and \`DialogRequirementNPCHasCVar\` now all implement that interface

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Major refactoring of \`DialogRequirementNPCHasCVar\`

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - \`DialogRequirementHasCVar\` handles "not" operator better

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - \`DialogRequirementLeader\` supports "not" as a value, which checks that the NPC is not hired by the player talking to it (as opposed to "HiredSDX" which just checks whether or not the NPC is hired by \_any\_ player)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added XPath in \`dialogs.xml\` that will test the various values of "HasCVarSDX" (the XPath is commented out)

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ Entity Alive SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated WeaponSwap to force an avatar update on placement

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It was observed that NPCs were not full initializing their weapons properly when the weapon

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; was using a different hand to hold it in.

&nbsp;

&nbsp; &nbsp; \[ Particle Attractor \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new feature "Particle Attractor"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This allows running a particle between two points, one being the source entity and then the target entity.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The script runs on the zombie, and needs to know a "target" to set the destination for the particle.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - To add the particleAttractorLinear to the zombie, the following line can be used:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- if the zombie has the "Particle attractor" transform, it'll attach the script to it. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="AddScriptToTransform, SCore"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; transform="Particle attractor" script="particleAttractorLinear, SCore"/\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added 3 new MinEventActions to support this feature, along with examples:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Note: the trigger="" is just used as an example. Add the appropriate trigger for your use case.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If the zombie has an in-game attack target, such as a player, this will set the "target" in the particleAttractorLinear to it. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This will cause the particle to go from the zombie to the target, ie, the player. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- An optional cansee flag can be toggle, which will do a visibility check before applying the target --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="SetParticleAttractorFromAttackTarget, SCore" cansee="false"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This MinEvent runs on the Player, and can use the position AoE to find zombies in range which may have

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; an ParticleAttractor. If a zombie is found with the ParticleAttractor, it'll set the player as the target. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="SetParticleAttractorFromPlayer, SCore"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This MinEvent runs on the zombie, and can use the position AoE to find a player in range.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the zombie has a ParticleAttractor, it'll set the first player it finds as the target. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="SetParticleAttractorFromSource, SCore"/\>

&nbsp;

Version: 21.2.49.751

&nbsp;

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Dialog Requirement that checks cvar on the NPC.

&nbsp; &nbsp; &nbsp; &nbsp; - Follows the same format as the Player's HasCVar check.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="NPCHasCVarSDX, SCore" value="1" requirementtype="Hide" operator="GTE"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; id="quest\_Samara\_Diary" /\>

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the TeleportNow feature to be a bit more fault tolerant from teleporting NPCs into walls.

&nbsp; &nbsp; &nbsp; &nbsp; - Added new cvar to a few of the order buffs:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="ModifyCVar" cvar="Guarding" operation="set" value="1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; - This is meant to set a flag so we know if the NPC is supposed to be guarding, and will ignore commands.

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; Added new Min Event called TeleportNow

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="TeamTeleportNow, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Any NPC within a 50 block range will teleport to you immediately. This is a short cut to the Come Here\! command

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; in the Companion screen.

&nbsp; &nbsp; &nbsp; &nbsp; - If the NPC has the Guarding cvar, it will ignore this order.

&nbsp; &nbsp; &nbsp; &nbsp; - Added buff buffTeleportCooldown after TeleportNow as a cool down. Default is 5 seconds.

&nbsp; &nbsp; &nbsp; &nbsp; - Added item scoreTeleportNow for an example.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

Version: 21.2.47.1657

&nbsp;

&nbsp; &nbsp; \[ MinEventActionOpenWindow \]

&nbsp; &nbsp; &nbsp; &nbsp; - To Better support modders' use of the Companions screen, a new minevent has been created.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionEnd" action="OpenWindow, SCore" window="SCoreCompanionsGroup"/\>

&nbsp; &nbsp; &nbsp; &nbsp; - This will open the xui.xml's Window Group

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - A test item called scoreOpenNPCWindow has been added showing an example:

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="Action0"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="Eat"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Consume is set to false so the item doesn't get used up --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Consume" value="false"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Delay" value="1.0"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="UseAnimation" value="false"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Sound\_start" value="read\_mod"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Sound\_in\_head" value="true"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<effect\_group tiered="false"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionEnd" action="OpenWindow, SCore" window="SCoreCompanionsGroup" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</effect\_group\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

Version: 21.2.47.1616

&nbsp;

&nbsp; &nbsp; \[ XUiC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a "Come Here\!" to the list of commands.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is a Range-based, as are the other commands.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It is intended to be used when the NPC is in a different room than you, and are stuck.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This applies the Follow Buff to the NPC, so if they were told to Stay previously, they'll still come to you.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This teleports to the Player position + 1. It's a very tight teleport.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 21.2.46.1336

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check in Chunk.SetBlock(), that if the SetBlock is from a POI Reset, to remove the fire from any blocks that may be burning.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a buff check in LeaderUpdate() to prevent a timing issue when you are dismissing an NPC

&nbsp;

&nbsp; &nbsp; \[ XUiC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Shrunk the Utilities screen, and moved it to the center of the screen.

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Companion Screen. These are defined in the xui.xml.

&nbsp; &nbsp; &nbsp; &nbsp; - Access to these screens are available in the Esc menu in-game.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Companion screen shows all hired NPCs, their name, their distance, and allows you to give them orders.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Orders are based on range, roughly 50 blocks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the NPC is more than 50 blocks away, the commands are ignored.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Dismissing an NPC through this screen is instant, and has no range check.

&nbsp;

Version: 21.2.44.1541

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Another fix for Fire not damaging players on a dedicated server

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed various typoes in a single debug log caused by a stroke.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed one of the checks preventing you from talking to an NPC that was in battle.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Previously, there was a check to see if the NPC had an attack target. This was removed.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Another check, right after that one, is still active. It scans to find enemies within 10 blocks, and prevents talking then.

&nbsp;

&nbsp; &nbsp; \[ NPC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Small tweak to the CheckBlocked() to determine if the NPC will jump off the building after you.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Previously, this just inched the NPC forward until they gracefully fell, but it may not have been enough in all cases.

&nbsp;

Version: 21.2.42.1753

&nbsp;

&nbsp; &nbsp; \[ XUiC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new XUiC\_SCoreUtilities controller to allow personalization of player experiences

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Personalization is limited to SCore features that some users may not like, and offer

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; no benefit other than comfort.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Currently feature:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The ability to turn off the Lock MiniGame, if Locks is available.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The ability to turn off hired NPC foot steps, so you aren't hearing it constantly.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - By default, this screen is added to the inGameMenu window.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Pressing ESC to see the Exit / Option window will show it.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ Farming Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted GetWaterPercent() to be a lower value to determine if its a plantable area.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Another potential fix for fire not hurting a player when in a multipler server.

&nbsp;

&nbsp; &nbsp; \[ EntityAlive SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; -Merged in Pull Request 85 from khzmusik

&nbsp; &nbsp; &nbsp; &nbsp; - Remove the prompt to talk with enemy NPCs

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New blocks.xml Property to&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Set to true if some enemy NPCs are "advanced" NPCs that use EntityAliveSDX. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AdvancedEnemyNPCs" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When enabled, it'll remove the prompt to talk to non-friendly NPCs.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

Version: 21.2.40.1024

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with Weapon Swapping that would get triggered when an NPC only has an HandItem specified, and not

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; given an item through ItemsOnEnterGame.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This generated the "Item Not Found" error.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Blind potential fix for fire not hurting a player, when in a Multiplayer server.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When the fire buff is applied now to the player, the player itself will be the source of the damage (instigator id ).

&nbsp;

Version: 21.2.37.1618

&nbsp;

&nbsp; &nbsp; \[ TileEntitySign \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where png files were not being displayed.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Note: Gifs hosted on Imgur may not work. This is being looked at.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the UseTimes on an item was not being preserved by an NPC

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This caused the UseTime to be reset when you pick up and place down an NPC.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This was mostly evident by giving an NPC a partially spoiled item, then picking up and placing down the NPC to reset the spoilage counter.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This was actually fixed in 21.2.31.1132

&nbsp;

Version: 21.2.31.1132

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property StartingItems to specify items that will appear in the NPC's loot container on spawn in.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="StartingItems" value="drinkJarBoiledWater=2,foodCanChili,medicalFirstAidBandage,meleeToolTorch,keystoneBlock,noteDuke01"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Once added, it sets a cvar called "InitialInventory" to flag it was already done.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Also updated DeployNPCSDX to support this.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where weapon swap got broken over a bad check

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property PickUpItem to allow a custom item to be selected.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PickUpItem" value="MyNPCItem" /\>

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the property is not there, it will use the default spherePickUpNPC.

&nbsp;

&nbsp; &nbsp; \[ DeployNPCSDX \]

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added 2 new properties for the PickUp Item, to allow placing down an NPC pre-configured.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will allow you to recieve an NPC as an item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the AutoHire property is set to true, it will auto-hire the NPC to the player placing it down.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the AutoHire property is not set, the NPC will not be hired on placing it down.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the property EntityName is set, it will assign that name to the NPC.&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<item name="spherePickUpNPC2"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="spherePickUpNPC" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="EntityClass" value="npcBakerClub" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AutoHire" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="EntityName" value="John Wayne" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</item\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; Added a check to disable fire when Particle index is set to 0.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if (\_\_\_explosionData.ParticleIndex == 0) return;

&nbsp;

&nbsp;

&nbsp;

Version: 21.2.27.1542

&nbsp;

&nbsp; &nbsp; \[ Trader Protection \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check to allow you to talk to the trader during the night, when trader protection is off.

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check for invalid portal positions

&nbsp;

Version: 21.2.18.1001

&nbsp; &nbsp; \[ Trader Protection \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check to disable Trader Teleport when crossing the bounds of a trader.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Portal \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added the ability to define a buff to activate the portal.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ActivateBuff" value="myBuff" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - If this buff is defined, the buff must be active in order to use the teleport.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When denied, the Portal will chime a Denied sign, and show the localization entry for xuiPortalDenied.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the Localization entry for xuiPortalDenied is an empty string, it will not chime, or show a tool tip on denial.

&nbsp; &nbsp; &nbsp; &nbsp; - For Powered Portals, this check happens after checking if the portal is powered.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a sanity check for loot container size.

&nbsp;

&nbsp; &nbsp; \[ Spook \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the sky was not as dark as it was supposed to be.

&nbsp;

Version: 21.2.11.1647

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where fires could not be extinguished on servers.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a potential issue with an excessive amount of net packages being sent.

&nbsp;

&nbsp; &nbsp; \[ NPC Weapon Swap \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed NetPackage for weapon swap

&nbsp; &nbsp; &nbsp; &nbsp; - Added new helper method in EntityAliveSDX to better handle it

&nbsp; &nbsp; &nbsp; &nbsp; - Added a preventative null check on FindWeapon()

&nbsp;

&nbsp;

Version: 21.2.1.1646

&nbsp; &nbsp; \[ Rebuild \]

&nbsp; &nbsp; &nbsp; &nbsp; - Re-built and re-linked against Alpha 21.2

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting Utils \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a change in the TryStackItem in the loot container.

&nbsp;

Version: 21.1.111.950

&nbsp; &nbsp; \[ Merging changes \]

&nbsp; &nbsp; &nbsp; &nbsp; The EntityName property setter is called in (at least) two cases for NPCs:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; During EntityFactory.Create, when it is set to the entity class name

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; When the NPC entity is being re-created after being picked up and put down

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; We should not set the private \_strMyName in the first case, since that erases the random name chosen from the "Names" property in the entity class XML.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; But in the second case, the name that is being set was previously taken from the EntityName property, so should be the correct value chosen from "Names".

&nbsp;

Version: 21.1.110.1032

&nbsp; &nbsp; \[ Buff / Quest From Sounds \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where buffs / quests were not being properly read by sounds.

&nbsp;

&nbsp; &nbsp; \[ Hire CVars \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new cvar "CurrentHireCount" to keep track of the number of hired NPCs.

&nbsp; &nbsp; &nbsp; &nbsp; - This is cvar is updated when:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - An Entity is hired, the CheckStaleHires is ran, updating the cvar.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When the MinEvent for ClearStaleHires fires:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger = "onSelfBuffUpdate" action="ClearStaleHires, SCore"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - This cvar can be used in the dialog system as well, for requirements

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasCVarSDX, SCore" requirementtype="Hide" id="CurrentHireCount" operator="LTE" value="3" /\>&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Quest Objective Block Destroy \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue because I was calling the wrong net package, and changes were not being distributed properly to the party.

&nbsp;

Version: 21.1.97.930

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where valves did not work properly on dedi

&nbsp;

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added support to trigger an action from a statement, rather than only a response.

&nbsp;

&nbsp; &nbsp; \[ RequirementInVehicleSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a fix for the name space.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is waiting for a fix in vanilla before it functions.

&nbsp;

&nbsp; &nbsp; \[ Inert \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where Inert was making invisible entities when paused.

&nbsp;

Version: 21.1.89.1227

&nbsp; &nbsp; \[ Game Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed typo in Vehicle.

&nbsp; &nbsp; &nbsp; &nbsp; - Added RequirementInVehicleSDX game events that takes a tag.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; I don't even know if you can make this call from here. But the script is written.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement class="InVehicleSDX , SCore"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="invert" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="entity\_tags" value="mytags" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</requirement\>

&nbsp;

Version:21.1.89.946

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where NPCs could loot, but wouldn't keep any of the items it looted.

&nbsp; &nbsp; &nbsp; &nbsp; - Rolled back UAI change that caused the considerations to be calculated differently.

&nbsp;

&nbsp; &nbsp; \[ Game Events \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added RequirementInVehicleSDX game events that takes a tag.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; I don't even know if you can make this call from here. But the script is written.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement class="InVehicleSDX , SCore"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="invert" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="entity\_tags" value="mytags" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</requirement\>

&nbsp;

Version: 21.1.73.1834

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; Added new MinEventActionConverItem ( Completely Untested. Should be okay. Probably. )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The intended usage for this is to allow a limited use item that is not connected to the durability,

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; and allows it to change into another item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; I didn't even test this one.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This MinEvent will add a "MaxUsage" meta data entry using MaxUsage as a starting value.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Each time the event is fired on the item, it will count the usage down.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Not even joking.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; When the item is down to 0, it will turn the item into the specified downgradeItem.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionEnd" action="ConvertItem, SCore" downgradeItem="meleeClub" maxUsage="10" /\>

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the UAI considerations were a bit off. Thanks khzmusik

&nbsp;

&nbsp; &nbsp; \[ Tools \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Unity Debugging DLLs for Alpha 21.x. Thanks to Yakov.

&nbsp;

Version: 21.1.56.1705

&nbsp;

&nbsp; &nbsp; \[ Requirements \]

&nbsp; &nbsp; &nbsp; &nbsp; Added invert support for RequirementIsBloodMoon.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="RequirementIsBloodMoonDMT, SCore" invert="true" /\>

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added an additional check to see if a farm plot is empty.

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the UAI Farming Task

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Consumes seed items in the inventory now

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Resets farm plots after they are all visited, so that the farmer will revisit them

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where Farmers won't tend to a farm plot that you have harvested.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the farmer wasn't looking at the plant correctly enough

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the farmer was too far away from a farm plot to visually have an effect on it.

&nbsp; &nbsp; &nbsp; &nbsp; - To help with testing, the farmer will place the smoke particle on the farm plot its currently working on.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will be removed after some tests are complete.

&nbsp;

&nbsp; &nbsp; \[ Bloom's Family Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the MyFarmer's test entity properties with notrample tag, more UAI, and allow spawns from menu.

Version: 21.1.55.858

&nbsp;

&nbsp; &nbsp; \[ Drop Box Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where items were not removed from drop box in multiplayer

&nbsp;

&nbsp; &nbsp; \[ Spawn On Death \]

&nbsp; &nbsp; &nbsp; &nbsp; Added new Property to allow leaving of the body when spawning a new entity.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpawnOnDeathLeaveBody" value="true" /\>

&nbsp;

Version: 21.1.53.1324

&nbsp; &nbsp; \[ Trader Protection \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new option to allow placing blocks within a Trader Area, under the AdvancedPrefabFeatures ConfigBlock

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllowBuildingInTraderArea" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Disable Trader Protection must be set to true, in addition to this setting, to allowing placing of blocks.

&nbsp; &nbsp; &nbsp; &nbsp; - Land Claims are still denied from being claimed, to prevent hijacking of a trader by a player.

&nbsp;

&nbsp;

Version: 21.1.52.1544

&nbsp; &nbsp; \[ Enhanced Signs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed hard crash when an invalid URL was used.

&nbsp;

Version: 21.1.52.1357

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added support for SpoiledItem's value being "None" to skip downgrading the item into something else.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpoiledItem" value="None" /\>

&nbsp;

Version: 21.1.51.1344

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Re-Added Exp Sharing.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the Hired NPC has a Player, but the Player does not have a Party, the NPC will share exp directly with that player.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the Player has a party, the exp will share with the entire party.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with weapon swapping.&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Drop Box(tm) Support

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added the ability to set up a container to be considered a drop box to distribute items to other storage boxes.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Any container with the Property "DropBox" with a value of true is handled specially.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DropBox" value="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Optionally, there is a new block class that can be used.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<block name="cntSphereDropBoxTest"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Doesn't need to be signed container, but might make the most sense --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="cntStorageGenericSigned"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="DropBoxContainer, SCore"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Default is 100 ticks --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="UpdateTick" value="200" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Optionally trigger the distribution when the user closes the box --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DropBox" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Optional Distance this box can scan to redistribute. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If not defined, the value from AdvancedRecipes's distance is used. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Distance" value="30" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Blocks that use the DropBoxContainer class will trigger redistribution at regular intervals,&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; in case the player makes changes to surrounding boxes.

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When this type of container is closed, it will scan the local TileEntities using the same rules as the Items From Containers for crafting.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Rules include broadcasting is enabled, player is allowed to access, if the container is not opened, and within the distance.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Other containers with the property "DropBox" are ignored as potential targets.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It will try to fill any partial stacks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If existing stacks are full, it will add a new stack to the container.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Any items that cannot be added, either partially or fully, will be left in the DropBox.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If you are adjust your storage containers to add items, the DropBox must be opened, and closed for it to distribute to the new containers.

&nbsp;

Version: 21.1.50.839

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed pre-check cuz I'm dumb, and introduced a free-crafting mechanic.

&nbsp;

Version: 21.1.48.1604

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a few null checks for when player backpack or tool belt may not be available.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a pre-check if the player has the required items in their backpack / tool belt, that it'll use those first

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Should provide better performance, and protect against the above mentioned null ref.

&nbsp;

Version: 21.1.48.955

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another issue where toolbelt items were not being consumed when riding in a vehicle and crafting.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The original code would read the localPlayer's bag and toolbelt slots for items. These were empty.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The fix was to pass the bag and toolbelt from the XUiM\_PlayerInventory

&nbsp;

Version: 21.1.47.1805

&nbsp;

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another issue where materials would not be returned upon cancellation when pulled from container

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed another issue where crafting would be approved without all the ingredients.

&nbsp;

Version: 21.1.39.1623

&nbsp;

&nbsp; &nbsp; \[ Water System \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the block's custom description wouldn't show up depending on DisplayInfo

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where water range wasn't being properly used for crops.

&nbsp;

Version: 21.1.39.1422

&nbsp;

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue when a cancelling a recipe that had an ingredient with a quality value would result in no returned items.

&nbsp;

Version: 21.1.34.952

&nbsp;

&nbsp; &nbsp; \[ EntityAlive SDX ( NPCs )\]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where inventory was not being preserved or distributed to clients.

&nbsp; &nbsp; &nbsp; &nbsp; - Code clean up on class

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPC could continue to use a weapon that no longer exists in thein loot container.

&nbsp;

&nbsp; &nbsp; \[ SCore Integrity Check \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new feature to SCore's ModEvents.Init() to provide a quick look integrity check.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Intention:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This checks all the modlets installed locally.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It's intended to be a Quick Look to see if an overhaul is installed correctly.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Each release of an overhaul would have a unique, and repeatable Hash Code.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - A Hash Code is a 10 digit numeric code.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a modlet is added, removed, or is a different version, the Hash Code will be different.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will not stop a game from loading ( You do you, boo ).

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; What It Checks:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will add new entry's to the game load, printing after the "Loaded Mod:" step.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will check, and print the path, if there's a Mods folder in the UserDataFolder or local folder.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If there's a mods folder in both, it will display a warning in the log file:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; WARNING: Loaded Mods From two Folders\!

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This isn't a fatal warning, but rather helps you at a glance to see if they are potentially loading mods from two different places.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Loading Mods from two locations is not an error, or bug.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Some people install a mod to UserDataFolder / Local Mods folder and forget about it.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It will loop around all Loaded Mods, do a GetHashCode() on the Modlet Name and Version number.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - GetHashCode() returns an 10 digit numeric code.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - All the HashCode for the Loaded Mods are added to a string.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - At the end, it will print a GetHashCode() from the combined string, giving a summary.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2023-09-02T07:49:59 4.454 INF SCore:: Checking Installed Modlets...

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2023-09-02T07:49:59 4.454 INF Loaded Mods From C:/Program Files (x86)/Steam/steamapps/common/7 Days To Die/7DaysToDie\_Data/../Mods

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2023-09-02T07:49:59 4.455 INF Modlet List Hash: 1788120558

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2023-09-02T07:49:59 4.455 INF SCore:: Done Checking Installed Modlets

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Aded the consideration / Task to the VC Proj of SCore

&nbsp;

&nbsp; &nbsp; \[ Build Tooling \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new obj Clean Target to be triggered after "AfterBuild".

&nbsp; &nbsp; &nbsp; &nbsp; - This will remove the contents of the obj file after the building / linking.

&nbsp; &nbsp; &nbsp; &nbsp; - Any project that loads the Directory.Build.targets file as a reference.

&nbsp;

&nbsp;

Version: 21.1.24.928

&nbsp;

&nbsp; &nbsp; \[ EntityEnemySDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Integrated khzmusik's changes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a EntityEnemySDX check for an AvatarController Patch

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Rebased EntityEnemySDX against EntityHuman

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Integrated khzmusik's changes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added new Consideration: HasinvestigatePosition

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added UAI Task: ApproachSpotSDX

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up UAI Task AttackTargetEntity

&nbsp;&nbsp; &nbsp;

Version: 21.1.22.727

&nbsp; &nbsp; \[ Transmogrifier \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved the crawler gate up a bit, as it was getting random walk types when it really shouldn't have.

&nbsp;

Version: 21.1.21.1021

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed Debug statement for UAIAttackTargetEntity

&nbsp;

&nbsp; &nbsp; \[ DecoAoE \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added additional code in an attempt to make them quest resets work.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Further updates may be needed

&nbsp;

Version: 21.1.20.1053

&nbsp; &nbsp; Note: When reference an asset bundle from another modlet, you must use the Name value from the ModInfo.xml

&nbsp; &nbsp; For example:

&nbsp; &nbsp; &nbsp; &nbsp; \<xml\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Name value="0-SCore\_sphereii" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Author value="sphereii" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Description value="SCore Mod" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<DisplayName value="0-SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Website value="" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Version value="21.1.20.945" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \</xml\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='FireManagement'\]/property\[@name='FireParticle'\]/@value"\>#@modfolder(0-SCore\_sphereii):Resources/gupFireParticles.unity3d?gupBeavis06-HeavyLight\</set\>

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Water System \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a possible null ref when reading from a quest-reset

&nbsp; &nbsp; &nbsp; &nbsp; - Added a OnBlockLoaded for the sprinkler.

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled a call that created a player party if they hired an NPC, potentially causing other party invites to fail.

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a + 1 to the y value when doing the IsInside consideration to give it a chance to get out a block or entity to do the check.

&nbsp;

&nbsp; &nbsp; \[ Deco Block \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a ischild check for multi-dim blocks

&nbsp; &nbsp; &nbsp; &nbsp; - Added a IsTileEntitySavedInPrefab() call to persist in resets

&nbsp;

Version: 21.1.16.1542

&nbsp;

&nbsp; &nbsp; \[ NPCS \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPC wasn't facing at its target

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a bag drop may throw null ref.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPC wouldn't turn around to face the target, when backing up.

&nbsp;

Version: 21.1.12.1115

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with a null ref on the read/write for loot containers

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where NPC backpacks weren't preserving on dedi.

&nbsp;

Version: 21.1.10.1805&nbsp; ( For A21.1 stable )

&nbsp; &nbsp; \[ NPCS \]

&nbsp; &nbsp; &nbsp; &nbsp; - Quite a few failed attempts at making inventory persists reliably / weeapon select on respawn

&nbsp;

&nbsp; &nbsp; \[ Locks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where players could not lock their own doors.

&nbsp;

Version: 21.1.3.950

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPCs were not preserving their inventory (for realisies?)

&nbsp;

Version: 21.1.1.830

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Dialog Fixed for the PickMe Up functionality.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Now works on dedicated and single player.

&nbsp; &nbsp; &nbsp; &nbsp; - Dialog fixed for weapon swap.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where NPCs were not preserving their inventory

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPCs were not respawning with the right weapon.

&nbsp;

&nbsp; &nbsp; \[ Trader Protection \]

&nbsp; &nbsp; &nbsp; &nbsp; - Re-implemented a Remove Trader Protection Patch

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Allows compound to be destructive

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Traders never close

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Zombies can wander into compound, but do not spawn in the compound.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Quests work.

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added AnimatorFireTriggerSDX

&nbsp; &nbsp; &nbsp; &nbsp; - It will recursively look for all animators on each target, firing the trigger one each animator.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="AnimatorFireTriggerSDX, SCore" trigger="triggerName"/\>

&nbsp;

&nbsp; &nbsp; \[ One Block Crouch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the crouch adjustment from -0.40 to -.31f. Camera will be slightly higher, but still avoid clipping

&nbsp; &nbsp; &nbsp; &nbsp; - Added a safety check to not run if player is in a vehicle.

&nbsp;

&nbsp; &nbsp; \[ Power Block \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; It allows to use the wire tool anywhere on a MultiDim Block - from ocbMaurice

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MultiDimPowerBlock" value="true"/\>

&nbsp;

Version: 21.0.51.708

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added all portals to be chunk observers.

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the teleport position to be one block above the portal itself.

&nbsp;

Version: 21.0.49.1542

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where portals would error out on game reload, without exiting the game completely.

&nbsp;

&nbsp; &nbsp; \[ Documentation \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed documentation to save on space.

&nbsp;

Version: 21.0.49.958

&nbsp; &nbsp; \[ HoldingItemDurability \]

&nbsp; &nbsp; &nbsp; &nbsp; - Commented out debug statement

&nbsp;

&nbsp; &nbsp; \[ Locks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where cop cars would triggers errors when lock picking, resulting in no loot.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added a check for LockpickDowngradeBlock property. If it's a non-air block, it will use that downgrade option instead.

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue when a recipe required multiple ingredients, not all ingredients would be consumed.

&nbsp;

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Flipped the conditional check for the MinThreshold; it does opposite of what it did before.

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged in changes for the UAI tasks to trigger alert, sense, and give up sounds.

&nbsp;

Version: 21.0.46.2014

&nbsp; &nbsp; \[ EAI \]

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; - Remove debug statement

&nbsp;

Version: 21.0.46.1832

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added null checks to items before trying to use their upgrade sound.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where item dupes were possible.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Items are now removed properly from the backpack, toolbelt, then from Tile entities correctly.

&nbsp;

&nbsp; &nbsp; \[ Bugs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an null ref on the animator when playing a game, exiting to main menu, then re-loading.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null ref when exiting the game when a drone and hired NPC are available.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This was due to the fact that NPCs were being added as an OwnedByPlayer, and the DroneManager

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; did not consider it would have been a non-vehicle entity.

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled fire manager in prefab editor / play testing worlds.

&nbsp;

&nbsp; &nbsp; \[ Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; - Some fixes for the fish swimming are in the SCore, with some modification to the entityclasses.xml

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - EAI isn't used by fish, so they do not need to be defined.

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the IsInFront check to make sure the NPC is facing a target correctl, replacing the old, buggy one.

&nbsp;

Version: 21.0.45.1205

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the EntityUtilities.Stop() to have an optional parameter: full, default is false.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a full stop is requred, it will zero out the animator's speed / strafe

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Full is triggered when Dialog is open, and when the Idle Task is triggered

&nbsp;

&nbsp; &nbsp; \[ Animator \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a postfix to adjust the animator's speed / strafe when dealing with very small numbers.

&nbsp;

&nbsp; &nbsp; \[ Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed MecanimSDX to AvatarAnimalController to fix the animator bug.

&nbsp; &nbsp; &nbsp; &nbsp; - Could still be issues

&nbsp;

Version: 21.0.42.1007

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Dialog Requirement For Tag. This will check the listed tags in the value against the NPC you are talking to.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasTag, SCore" requirementtype="Hide" value="zombie" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasTag, SCore" requirementtype="Hide" value="zombie,human" /\>

&nbsp;

Version: 21.0.41.1943

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where items weren't being properly consumed from the backpack / toolbelt.

&nbsp;

Version: 21.0.39.859

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPCs would shuffle in place

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where non-hired NPCs wouldn't face you.

&nbsp;&nbsp; &nbsp;

Version: 21.0.38.1508

&nbsp;

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to determine when a deep cave threshold would be considered

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Spawning and cave decorations would be considered \_Deep when at this level or below --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This setting is used for spawning as well --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DeepCaveThreshold" vallue="30" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to determine how deep the first cave level is from the top

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Determines how far below the surface to begin spawning caves. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="StartCaveThreshold" value="15" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to determine minimum terrain height to start generating caves

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Default value is -1, no consideration of terrain height --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MinStartCaveThreshold" value="-1" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If the terrain height is 40, but the threshold is 41, do not generate a cave --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MinStartCaveThreshold" value="41" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the max levels wasn't being respected.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up IdleSDX

&nbsp;

Version: 21.0.37.1546

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where caveAir was used instead of regular air, so decorations weren't being placed.

&nbsp; &nbsp; &nbsp; &nbsp; - Added arramus' fixes for the prefabs (thanks\!)

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to to the Config Block:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will generate caves in all biomes ( after all the other checks for caves are passed )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllowedBiomes" value="All" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will only generate caves in wasteland and pine\_rest biomes&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllowedBiomes" value="wasteland,pine\_forest" /\>

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Expanded the attack angle from -15 and 15 to -30 and 30, to give a wider angle to attack from.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 21.0.30.1335

&nbsp; &nbsp; \[ Entity Alive Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added patch from Zilox to fix the animation issue on animals that do not use root motion, on servers.

&nbsp; &nbsp; \[ Fixes \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixes for the LootContainer's spawn calls, which have seen a parameter change in A21 b232.

&nbsp;

Version: 21.0.28.902

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a broken reference to the broadcast button

&nbsp;

&nbsp; &nbsp; \[ Food spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Integrated khzmusik's food spoilage adaptage to use the ItemValue dictionary.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \[ This change may be a save-breaking change \]

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the ConsiderationCanSeeTarget to remove the 20 distance change.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will now use the CanSee Distance from the entity itself.

&nbsp; &nbsp; &nbsp; &nbsp; - Code formatting clean up for Wander Task

&nbsp;

Version: 21.0.24.1146

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Code moved to Features

&nbsp; &nbsp; &nbsp; &nbsp; - Added support for new water system

&nbsp; &nbsp; &nbsp; &nbsp; - Added readme.md description its functionality.

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Code moved to Features

&nbsp; &nbsp; &nbsp; &nbsp; - Code refactored for clarity

&nbsp;

Version: 21.0.22.1422

&nbsp;

&nbsp; &nbsp; Introducing the Features Folder

&nbsp; &nbsp; &nbsp; &nbsp; Features folder will contain the harmony and scripts for an isolated feature set, rather than spread across the Harmony and Scripts folder now.

&nbsp; &nbsp; &nbsp; &nbsp; This will help with future extraction into seperate DLLs.

&nbsp;

&nbsp; &nbsp; \[ Locks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed Unity crash when pick locking doors.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Sound was trying to play on a non-main thread.

&nbsp; &nbsp; &nbsp; &nbsp; - Code moved to Features

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Modified the Walk On Fire trigger to fire off the block, rather than the entity.

&nbsp; &nbsp; &nbsp; &nbsp; - Code moved to Features

&nbsp; &nbsp; &nbsp; &nbsp; - Added documentation to the Features/Fire/Readme.md

&nbsp;

Version: 21.0.21.1610

&nbsp; &nbsp; \[ Broadcast Feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the game would allow you to craft if you had a single ingredient.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPC would not face you when following

&nbsp; &nbsp; &nbsp; &nbsp; - Added a rotation of 90f in the TaskMoveToTargetSDX for when the entity is blocked.

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added yet another fix to the jumping.

&nbsp;

Version: 21.0.20.1553

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a toolbar / bag search for the NPCHasItemSDX Condition

&nbsp;

&nbsp; &nbsp; \[ NPC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the NPC would stare at a dead body

&nbsp; &nbsp; &nbsp; &nbsp; - Added the ability to add items directly into the NPC's private bag slot, defined in the entityclass.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="BagItems" value="itemMeleeStoneAxe" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="BagItems" value="itemMeleeStoneAxe, foodWater=2" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - If the leader has the cvar "quietNPC" set, the hired NPCs will not make foot steps.

&nbsp; &nbsp; &nbsp; &nbsp; - Added Shared EXP, so hired NPCs will share their exp with you, and the party members.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a few issues with angles

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed shared exp with party

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed issue where dead zombies stayed standing

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ Broadcast Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added FuriousRamsay's suggestion to filter button when in entity or vehicle.

&nbsp;

&nbsp; &nbsp; \[ Console Command \]

&nbsp; &nbsp; &nbsp; &nbsp; - Created a new console command to set cvar's on the player.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setcvar \<cvarName\> \<cvarValue\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - To Remove a cvar, set it to 0

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setcvar \<cvarName\> 0 &nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setcvar quietNPC 1 &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; setcvar FailOnDistanceToLeader 10

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the FailOnDistanceToLeader consideration to check the distance of the target entity, to see if the entity is outside of the allowed range.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This should prevent the NPC from walking halfway to a zombie, then turning around, as it'd take it out of this range.

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the FaceToEntity code to try to look at the player a bit more often.

&nbsp; &nbsp; &nbsp; &nbsp; - When the NPC starts the Follow Task, it will clear its attack / revenge targets, as not to obsess over them.

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the yaw and pitch of NPCs to be 8f,8f, which should line them up better.&nbsp;

Version 21.0.15.1058

&nbsp; &nbsp; \[ Upgrade log \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated all XMLAttributes to XAttributes. Gosh

&nbsp; &nbsp; &nbsp; &nbsp; - Removed QuestTags and converted over to FastTags

&nbsp; &nbsp; &nbsp; &nbsp; - Oh geeze, XMLAttributes are everywhere

&nbsp;

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; Added a DialogActionSwapWeapon to allow a NPC to change weapon

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="SwapWeapon, SCore" id="gunNPCPipeShotgun"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; Added DialogActionAnimatorSet to change parameter.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="AnimatorSet, SCore" id="PistolUser" value="0" /\>

&nbsp; &nbsp; &nbsp; &nbsp; Added a DialogActionRemoveBuffNPCSDX to remove a buff from a NPC

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="RemoveBuffNPCSDX, SCore" id="PistolUser" /\>

&nbsp; &nbsp; &nbsp; &nbsp; Added a DialogActionPickUpNPC, allowing you to pick up an NPC as an Item

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="PickUpNPC, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Item is hard coded, and defined in SCore's items.xml

&nbsp; &nbsp; &nbsp; &nbsp; Added A DialogActionDisplayInfo to dump the NPCs Buffs and CVars to thelog file.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="DisplayInfo, SCore" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Reminder: Console command&nbsp; dialog &nbsp; or dialogs&nbsp; &nbsp; will reload dialogs.xml without restarting the game.

&nbsp;

&nbsp; &nbsp; \[ EntityAlive SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; Added New Feature to allow NPCs to change weapons on the fly.

&nbsp; &nbsp; &nbsp; &nbsp; Added a UpdateWeapon( item ) call to allow an NPC to change weapons

&nbsp; &nbsp; &nbsp; &nbsp; Added PickUp NPC option.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This preserves ownership and name of Entity.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Entity gets created into an items.xml entry (defined in SCore's Items.xml

&nbsp; &nbsp; &nbsp; &nbsp; Re-added Progression for NPCs under the following conditions:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If they are EntityAliveSDX

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If they do not hava a cvar called "noprogression" with a value greater than 0

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - if they do not have a tag called "noprogression"

&nbsp; &nbsp; &nbsp; &nbsp; Fixed an issue where the PhysicsTransform was not active, allowing NPCs to clip inside of each other.

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; Added MinEventActionAnimatorSetFloatSDX

&nbsp; &nbsp; &nbsp; &nbsp; Added MinEventActionAnimatorSetIntSDX

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Triggers as UpdateInt / UpdateFloat on the animator, updating the parameter with the supplied value.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the value starts with a @, the cvar value will be used.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="AnimatorSetIntSDX, SCore" property="HoldType" value="@WeaponType" duration="1" /\>&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Added MinActionSwapWeapon

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Causes the NPC to have the specified Item.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="SwapWeapon, SCore" item="meleeClub" /\>

&nbsp;

&nbsp; &nbsp; \[ Entity Player \]

&nbsp; &nbsp; &nbsp; &nbsp; Fixed One Block Crouch to prevent clipping in terrain.

&nbsp;

&nbsp; &nbsp; \[ Winter Project Snow \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where terrain was bumpy around POIs when buried in snow ( Winter Project Only )

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with snow material that caused collapses.

&nbsp;

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Pillars from bedrock to strengthen POIs weakened SI

&nbsp;

&nbsp; &nbsp; \[ Lock Picking \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a hard crash when trying to access Progression

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added the ability to specify on a per block basis the chance to extinguish itself.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ChanceToExtinguish" value="0.05" /\> \<\!-- 5% chance to exintguish --\>

&nbsp; &nbsp; &nbsp; &nbsp; Note: This is checked per block, per CheckInterval.

&nbsp;

Version: 20.6.471.1518

&nbsp; &nbsp; \[ Quest Utils \]

&nbsp; &nbsp; &nbsp; &nbsp; - Uncommented code that was accidentally commented out.

&nbsp;

Version: 20.6.470.1151

&nbsp;

&nbsp; &nbsp; \[ Quests / Entity Targetting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged in a bug fix for khzmusik.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; The revenge targets were being set on all entities in bounds, including the player hires.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; This is now fixed, and in addition the revenge targets also will not be set on other players in the party,&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; provided those players are protected from friendly fire.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; To detect whether an entity is an ally of the player's party, I created a new IsAllyOfParty method in EntityTargetingUtilities.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; I did not change any existing methods so there should be no risk of breaking anything.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; I also fixed an issue where the POI's full area was not covered (the Bounds constructor shrinks the size vector&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; argument in half so only a quarter of the prefab was covered).

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -Added a MinEvent to attach scripts to entity transforms.

&nbsp; &nbsp; &nbsp; &nbsp; - Note: This should not be used yet. I've added it for xyth's testing for getting zombies to create foot prints in the snow.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<effect\_group\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfFirstSpawn"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; action="AddScriptToTransform, SCore"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; transform="RightFoot"&nbsp; &nbsp; // The Game Object's Name to target.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; script="GlobalSnowEffect.GlobalSnowCollisionDetector, SphereII\_Winter\_Project"&nbsp; // The script you want to attach:&nbsp; Namespace.Script, Assembly

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfFirstSpawn" action="AddScriptToTransform, SCore" transform="LeftFoot" script="GlobalSnowEffect.GlobalSnowCollisionDetector, SphereII\_Winter\_Project"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</effect\_group\>

&nbsp;

Version:&nbsp; 20.6.467.917

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged khzmusik's new Quest Action.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This quest objective sets the revenge targets of all entities in range.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="SetRevengeTargetsSDX" id="party" value="location" phase="2" /\>

&nbsp;

&nbsp; &nbsp; \[ Lock Pick \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted MaxGiveAmount to be 2 \* the perk level

&nbsp;

&nbsp; &nbsp; \[ Music Boxes \]

&nbsp; &nbsp; &nbsp; &nbsp; - Reformatted, and refactored

&nbsp;

&nbsp; &nbsp; \[ IsActive \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed some issues with the TileEntity AlwaysActive

&nbsp; &nbsp; &nbsp; &nbsp; - Re-enabled full Winter-Project support

&nbsp;

&nbsp; &nbsp; \[ Inert \]

&nbsp; &nbsp; &nbsp; &nbsp; - When an entity is inert, the entity is paused. No animations, no sound, no attacks, and takes no damage.

&nbsp; &nbsp; &nbsp; &nbsp; - When an entity has the following property, it will only be active at night. Otherwise, it'll be considered inert.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="EntityActiveWhen" value="night" /\> \<\!-- alternative is day --\>

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check for TargetIsAlive if the entity is Inert or not. If it is, it's ignored.

&nbsp; &nbsp; &nbsp; &nbsp; - Added checks for IsEnemyNearby, and CanSeeTarget to do Inert checks.

&nbsp; &nbsp; &nbsp; &nbsp; - Added patches so inert entities will not make a sound.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Tagged Material: Mhay to be flammable.

&nbsp; &nbsp; &nbsp; &nbsp; - Re-factored FireManager to be clearer.

&nbsp; &nbsp; &nbsp; &nbsp; - Added some performance tweaks:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Sound will not always play on each fire block. Instead, each block will have a random chance to either play a sound or not. (10% chance to play a sound)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added 5% chance for a block to self-extinguish. &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - These checks are re-evaluable on the CheckInterval time.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check for Explosion.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a block has an explosion property, and is set as flammable, the block will trigger an explosion when it downgrades.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ Explosion Particles \]

&nbsp; &nbsp; &nbsp; &nbsp; - The vanilla prefabExplosions array that maintains a list of possible explosion particles via the Explosion.ParticleIndex is set to 20.

&nbsp; &nbsp; &nbsp; &nbsp; - When a game starts, the SCore will check it's ConfigurationBlock's ExternalParticles node for external particles.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="ExternalParticles"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- The name is not used by the system. The index value will be displayed in the log during a game boot up. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Review the log to find out your index. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- The Index is a GetHashCode() on the value. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeParticle" value="#@modfolder:Resources/PathSmoke.unity3d?P\_PathSmoke\_X" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireParticle" value="#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis05-Heavy" /\>&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a particle entry is detected, this particle will be registered with the main ParticleEffect.RegisterBundleParticleEffect.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is the same particle effect that is used elsewhere in the system, including the Fire Manager.

&nbsp; &nbsp; &nbsp; &nbsp; - The index of this particle will be the bundle's GetHashCode().&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This value can be viewed in the log file:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Registering External Particle: Index: -87591912 for #@modfolder(0-SCore):Resources/PathSmoke.unity3d?P\_PathSmoke\_X

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This index is what you should use in your Explosion.ParticleIndex.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Explosion.ParticleIndex" value="-87591912"/\>&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - This check is applied via a Harmony patch to GameManager's ExplosionClient, and will be triggered if the ParticleIndex is not within a range of 0 and 20.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Append to SCore's ConfigurationBlock's ExternalParticles Entry.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.6.453.1912

&nbsp;

&nbsp; &nbsp; \[ Effect Group Requirement \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where it just didn't work.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Tested Configuration, other combinations may work:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<effect\_group name="RETURN BROKEN"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfPrimaryActionStart" action="CreateItemSDX, SCore" item="resourceBone" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="HoldingItemDurability, SCore" operation="Equals" value=".1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</triggered\_effect\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</effect\_group\>

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - No code change, however wanted to say that the SetLightOff was moved from the GameUpdate loop, and moved behind the check interval.

&nbsp; &nbsp; &nbsp; &nbsp; - Performance increase potential.

&nbsp;

Version: 20.6.453.1540

&nbsp;

&nbsp; &nbsp; \[ Fire Spread \]

&nbsp; &nbsp; &nbsp; &nbsp; - New property in Config/blocks.xml.

&nbsp; &nbsp; &nbsp; &nbsp; - If FireSpread is false, fire will not spread to neighboring blocks.

&nbsp; &nbsp; &nbsp; &nbsp; - Default is true, fire will spread.

&nbsp;

&nbsp; &nbsp; \[ EntityAliveSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged in FuriousRamsay's changes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Remove the colliders on death, so you can keep bodies around afterwards

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added lootable corpses.

&nbsp;

&nbsp; &nbsp; \[ Spook Theme \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where Spook wasn't spookie. Effects easier to tell at night.

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Effect Group Requirements \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new Requirement, meant to be used in the effect\_group / triggered events.

&nbsp; &nbsp; &nbsp; &nbsp; - Note: This is completely untested.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- True when the item is 100% broken --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="HoldingItemDurability, SCore" value="1"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- True when the item is 50% broken --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="HoldingItemDurability, SCore" value="0.5"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example on an items.xml reference:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<effect\_group name="Check For Broken" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="HoldingItemDurability, SCore" value="1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfSecondaryActionStart" action="CreateItemSDX, SCore" item="whatever" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</effect\_group\>

&nbsp;

&nbsp;

Version: 20.6.442.1932

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added an additional check for PreserveBonus -99 to not spoil when taken out.

&nbsp;

&nbsp; &nbsp; \[ Lock Picking \]

&nbsp; &nbsp; &nbsp; &nbsp; - If keyboard is not detected as the primary input device (ie, a controller is), then disable the lock mini game, and fall back to vanilla

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a cvar check to fall back to regular lock picking

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the player has the cvar LegacyLockPick&nbsp; of greater value than 0, default lock picking will be used, skipping the mini-game.

&nbsp;

&nbsp; &nbsp; \[ MinEffect \]

&nbsp; &nbsp; &nbsp; &nbsp; Added Soleil Plein's new Console command that executes commands and passes cvar values to it.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger = "onSelfBuffStart" action = "ExecuteConsoleCommandCVars, SCore" command = "testCommand {0} {1}" cvars = "cvar1,cvar2" /\>

&nbsp;

&nbsp; &nbsp; \[ Encumbrance \]

&nbsp; &nbsp; &nbsp; &nbsp; - Needed a way to re-calculate the encumbrance when the cvar for max encumbrance triggers.

&nbsp; &nbsp; &nbsp; &nbsp; - Not many good ways came to me for this, so I wrote a MinEffect. This will recalculate the encumbrance values.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger = "onSelfBuffStart" action = "RecalculateEncumbrance, SCore"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; \[ Legacy Distance Terrain \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disable Legacy Distant Terrain in GameModeEditWorld mode due to reported lag.

&nbsp;

Version: 20.6.247.845

&nbsp; &nbsp; \[ Vehicle No Pick Up \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed spelling error in NoVehicleTake.cs

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Left old name as an empty, mispelled file to be removed for A21... if I remember.

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added property check for Direct Water Source.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterType" value="Unlimited" /\>

&nbsp; &nbsp; &nbsp; &nbsp; - Any block with that set will be an unlimited water source, and will not take damage from crops.

&nbsp; &nbsp; &nbsp; &nbsp; - Add to bedrock, or any other block you want.

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - ObjectiveBuffSDX now displays the localized name\_key for the buff.

&nbsp;

Version: 20.6.422.831

&nbsp;

&nbsp; &nbsp; \[ Vehicle No Pick Up \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where removing the "take" option just shifted the index, not remove the functionality.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a few filtering options, allowing modders to fine tune which vehicles can be picked up or not.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - The follow conditions allow for vehicle pick up, listed by the order in which they are evaluated, if the feature is enabeld in the Config Block's VehicleNoTake

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the vehicle has the tag: takeable

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the Player has the cvar: {EntityVehicleName}\_pickup, and this value is greater than 0. &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example: &nbsp; &nbsp; vehicleBicycle\_pickup = 1

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the Player has the cvar: PickUpAllVehicles, and this value is greater than 0.

&nbsp; &nbsp; &nbsp; &nbsp; - In all other cases, the vehicle's "take" command will be disabled.

&nbsp;

&nbsp;

&nbsp;

Version: 20.6.420.840

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Encumbrance \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check that for block weight.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Previous was only checking if the Item entry had a weight.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Now checking ItemWeight, and if not found, will check the Block weight.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If both item and block has different weight, the Item weight will take priority

&nbsp;

&nbsp; &nbsp; \[ Repair From Container \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed the issue where the tool belt items were not being consumed.

&nbsp; &nbsp; &nbsp; &nbsp; - Activated original Repair Block code. Code was not added to project and not built.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Disabled my own crummy implementation which was causing more bugs.

&nbsp;

&nbsp;

Version: 20.6.416.1123

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; Added MinEventActionSetDateToCVar

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This will set the Current Day to the CVAR $CurrentDay.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="SetDateToCVar, SCore" target="self"/\>&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; CVar $CurrentDay will have the current game day.

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added debug information to water pipes, farm plots, and crops.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the player holds down the "Activate" key, it will display the information about water.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Ie: holding down \<E\> by default will show information about some blocks.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the way that the Farming Task extracts Harvest / Items

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Seeds:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The first planted\*1 item it finds will be the seed which is replanted.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<drop event="Destroy" name="plantedBlueberry1" count="1" prob="0.5"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - All planted\*1 items will be removed from the harvest / destroy lists.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The Farming Task will generate a new item to be used for planting.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Harvest:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - By default, all harvesting will continue as expected.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the NPC has a cvar for the Harvest item, it will set the min and max count to that value.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If MyFarmer has a cvar called "foodCropBlueberries", with a value of 5, MyFarmer will get 5 blueberries from each harvest,

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; regardless of prob or min / max count defined in the Harvest line.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted Farming Task Scanning to include tending to wilted plants.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Updated BlockWaterSourceSDX to be able to supply unlimited water, without requiring a water block itself, or doing damage.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterType" value="Unlimited" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Default is limited, and is equivalent to&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterType" value="Limited" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - The above property can also be applied to a BlockLiquidv2, and will have the same effect.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Default is limited.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.6.414.1626

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where the Farmer would not see FarmPlots

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The BlockFarmPlosSDX was not setting IsNotifyOnLoadUnload to true, thus it was not registering being loaded and unloaded.

&nbsp;

&nbsp; &nbsp; \[ Encumbrance \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where the encumbrance of equipment was not being done correctly

&nbsp;

Version: 20.6.413.1556

&nbsp;

&nbsp; &nbsp; \[ Craft / Repair From Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted permission for Broadcast feature to allow members of the same party to access locked containers.

&nbsp;

&nbsp;

Version: 20.6.412.1907

&nbsp;

&nbsp; &nbsp; \[ Craft / Repair From Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Rolled back a fix when count of items were doubled.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Seems this fixes it for some containers, but for others, it displays no items.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Integrated FuriousRamsay's fix for the MinEffectAddFireDamage.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In some cases, a melee weapon will set fire to contents on the other side of a wall or door, if the ray cast went through the block.

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a water plant was doing damage to a sprinkler, instead of water block

&nbsp; &nbsp; &nbsp; &nbsp; - Added an additional scan for UAITaskFarming to do a wider scan if it doesn't find anything interesting.

&nbsp;

Version: 20.6.409.1626

&nbsp;

&nbsp; &nbsp; \[ Craft / Repair From Containers \] &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a container is open, do not include the contents in the broadcast scan.

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a Plant could not consume water from the water, through the sprinkler.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a fix to help improve Farmer to reach corner farm plots

&nbsp; &nbsp; &nbsp; &nbsp; - If a PlantGrowingSDX block has a PlantGrowing.Wilt, it will flag the plant to wilt if there's no water

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Config Block Entry called WaterParticle on CropManagement node.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a plant consumes water, this particle will be applied.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a plant is first planted, this particle will be applied.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Default particle in Bloom's Family Farming is from Guppycur.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; It will run for 5 seconds, then stop looping.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The particle is not removed until the plant is removed.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Default:&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterParticle" value="NoParticle" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Bloom's Family Farming XPath:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CropManagement'\]/property\[@name='WaterParticle'\]/@value"\>#@modfolder:Resources/guppyFountainDisplay.unity3d?gupFountainDisplay\</set\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Each Plant can over-ride the particle at the block level, using the same property.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- No particle for this particular plant --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterParticle" value="NoParticle" /\>

&nbsp;

Version: 20.6.408.1442

&nbsp;

&nbsp; &nbsp; \[ Craft From Containers&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where craft / repair from containers was checking tool belt, then containers.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; It was checking to see if the item was in the backpack, but not consuming it.

&nbsp;

&nbsp;

Version: 20.6.408.1121

&nbsp;

&nbsp; &nbsp; \[ Craft From Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where GetItemCount() patch was searching for ingredients twice, resulting in mis-reporting (2x amount actually available )

&nbsp;

&nbsp; &nbsp; \[ Encumbrance \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added basic encumbrance.

&nbsp; &nbsp; &nbsp; &nbsp; - Encumbrance check fires when something is added / removed from back pack, toolbelt, and equipment.

&nbsp; &nbsp; &nbsp; &nbsp; - Once encumbrance is calculated, it's total value is added to a cvar, specified in the Config block. By default, this is encumbranceCVar.

&nbsp; &nbsp; &nbsp; &nbsp; - The value of the cvar is based on percent.&nbsp; When set to 1f, the player is considered at MaxEncumbrance.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - A value of 1.5 means the player is considered to b e 50% over encumbered.

&nbsp; &nbsp; &nbsp; &nbsp; - Maximum Encumbrance is read from the Config Block. However, if the CVar "MaxEncumbrance" is set, it will use that value instead.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If Max Encumrabrance drops below 0, it will be reset to the Config Block Entry.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The CVar will not be reset, only the value being used to perform the calculation.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New configuration options added to SCore's Config block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Enables item weight encumbrance on the Player bag --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Encumbrance" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- how much encumbrance before "max" threshold is set, and penalties are incurred. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MaxEncumbrance" value="10000" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- This cvar value will be placed on the player and will be a percentage of encumbrance. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- 1f = at max encumbrance. 1.5, 50% over encumbrance --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="EncumbranceCVar" value="encumbranceCVar" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Include Tool belt? --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Encumbrance\_ToolBelt" value="false" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Include equipment ? --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Encumbrance\_Equipment" value="false" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Each item that does not have a ItemWeight property will be weighed at this value. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MinimumWeight" value="0.1" /\>

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Recommend XPath:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance'\]/@value"\>true\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance\_ToolBelt'\]/@value"\>true\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance\_Equipment'\]/@value"\>true\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='MinimumWeight'\]/@value"\>1\</set\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Each item can have a property called ItemWeight which will over-ride the MinimumWeight from the SCore's block's entry.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ItemWeight" value="10" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - ItemWeight can be 0, and can also be negative numbers.

&nbsp;

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where a water sprinkler was acting as an independent water source.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Water sprinkler is now checking to see if its connected to a valid water source

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where crops could be planted after a sprinkler was removed, and the area was no longer watered.

&nbsp; &nbsp; &nbsp; &nbsp; - Added debug information on pipes to show water source, and how much water is left.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Custom description for BlockPlantGrowing to show water information. This is for testing purposes.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisplayInfo" value="Custom"/\>

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where Farmer would get bored and do nothing.

&nbsp;

&nbsp;

Version:&nbsp; 20.6.405.854

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where the water range check was incorrectly using the water range of air, rather than the plant.

&nbsp;

Version: 20.6.403.1003

&nbsp;

&nbsp; &nbsp; \[ Farming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the sprinkler blocks were not registering themselves to the Valve System.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Plants will check all valves ( sprinklers ) for their water range, then calculate if its within range of the valve.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If there are no valves within range, plant will check for surrounding blocks for water.

&nbsp;

&nbsp;

Version: 20.6.403.2043

&nbsp;

&nbsp; &nbsp; \[ Broadcast Feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added code for Repair / Upgrade from storage

&nbsp; &nbsp; &nbsp; &nbsp; - Added check to see if enemy was nearby for Repair / Upgrade from storage

&nbsp;

&nbsp; &nbsp; \[ UAI Farming Task \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved seed decrements from UAI Task to the Manage method, to more accurately subtrack seed usage.

&nbsp; &nbsp; &nbsp; &nbsp; - Added water check to see if NPC can actually plant at the location.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a Water Valve Check

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a water block will scan for a water source, it'll check all the valves registered, and check if the plant is within range of the water block's water range

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In order for this water valve to be registered, it must be on. Just having a water valve that is not on, will not be sufficient for plant needs.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is different behaviour than using a regular non-valve water source.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the original valve is off when a plant checks, it will look for other valves to see if there's any water available on them.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If none are found, it'll resort to legacy behaviour, and scan for water sources.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - BlockWaterSourceSDX has a new property. Default is 5f.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterRange" value="5" /\>

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Trample Code \]

&nbsp; &nbsp; &nbsp; &nbsp; - Entities that have "notrample" cvar value greater than 0, will not cause crops to be damaged, if the crops damaged feature is enabled.

&nbsp; &nbsp; &nbsp; &nbsp; - Entities that have a "notrample" tag will not cause crops to be damaged.

&nbsp;

&nbsp; &nbsp; \[ Quest \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Localization support.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ObjectiveBuffSDX\_keyword&nbsp; ( fall back is ObjectiveBuff\_keyword, which is simply Get in English )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<buff\> If the buff name has a localization setting, it'll use that, in conjunaction with the keyword&nbsp; Get \<my buff\>

&nbsp;

Version: 20.6.381.1359

&nbsp;

&nbsp; &nbsp; \[ Merge from khzmusik \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null ref when an NPC would shoot a drone.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Enhanced support for NPC Guard

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The Guard command, when issued from a pathing cube, sets the NPC order to Guard. Since it is not issued by the NPCs leader or owner, the guard position is set to (exactly) where the NPC is standing.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This is different from the "GuardHere" response (aka "Stay where I am standing") in the hired NPC dialog menu. That dialog response sets the current order to Stay, and since it is issued by a player,&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; the guard position is set to the center of the block where the player is standing.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This is all done by buffs. The buff from the pathing cube was already named "buffOrderGuard" in the C# code, but there was never a buff by that name in buffs.xml. So, I created a new buff for use by that code.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The buff used by the dialogs was "buffOrderGuardHere", which matched an existing buff in buffs.xml. That buff is unchanged.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Because the order is Guard, any NPC Core utility AI tasks that will not fire when the order is Stay, will still fire. This means NPCs will still run after enemies, reload, etc.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; In order to have them stay where they are when initially spawned in, and return to their guard positions after they're done attacking enemies, a new AI task will need to be&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; added in utilityai.xml. But this is not done in SCore.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; No existing behavior should be affected by these changes; only POIs that have pathing cubes with "task=guard" will need these changes, and to my knowledge nobody is doing that.

&nbsp;

&nbsp;

Version: 20.6.368.1433

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with -99 not stopping spoilage when using PreserveBonus -99

&nbsp;

&nbsp; &nbsp; \[ RandomDeathSpawn \]

&nbsp; &nbsp; &nbsp; &nbsp; Bug Report #61:&nbsp; &nbsp; Wrong spawns on multiplayer of "Burn Victim" #61 (https://github.com/SphereII/SphereII.Mods/issues/61 )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added isEntityRemote check before determine to spawn or not.

&nbsp;

&nbsp; &nbsp; \[ ObjectiveBlockDestroySDX \]

&nbsp; &nbsp; &nbsp; &nbsp; Added a NetPackage to help distribute the block being destroyed count to the party for shared accumulation

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled the extinguished check to see if a block has been flagged as extinguished or not.

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check where extinguished removed a block from the fire map.

&nbsp; &nbsp; &nbsp; &nbsp; - New functionality is that each time a block is extinguished, it'll set the expired time, regardless if it's already in the list, counting down.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If BlockA was extinguished, it can smoke for 20 seconds.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - After 20 seconds, BlockA can catch fire again.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If BlockA is re-extinguished before the 20 seconds are past, expired time will be set back to 20.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Old functionality is that each time a block is extinguished, it'll expire after the expired time, allowing it to re-ignite.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If BlockA was extinguished, it can smoke for 20 seconds.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - After 20 seconds, BlockA can catch fire again.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If BlockA is re-extinguished before the 20 seconds are past, it won't reset that time period.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.6.297.1109

&nbsp;

&nbsp; &nbsp; \[ Enitity Alive SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - changes by kgiesing

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - With these changes, both EntityAliveSDX and EntityEnemySDX will implement that interface.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This should allow EntityEnemySDX to behave similarly to EntityAliveSDX

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This creates a new interface named IEntityOrderReceiverSDX, which should be used on any entity that can accept orders.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Also, order-related blocks, MinEvents, and AI tasks are updated to use the interface type, rather than EntityAliveSDX directly.

&nbsp;

Version: 20.6.295.807

&nbsp;

&nbsp; &nbsp; \[ Broadcast Manager \]

&nbsp;

&nbsp; &nbsp; - possible fix for Broadcastmanager not saving on Multiplayer games : by FuriousRamsay

&nbsp;

Version: 20.6.285.831

&nbsp;

&nbsp; &nbsp; \[ Broadcast Manager \]

&nbsp;

&nbsp; &nbsp; - Broadcastmanager will now save and cleanup on exiting

&nbsp;

&nbsp; &nbsp; - It should now be possible to broadcast from storages put down by other players

&nbsp; &nbsp; &nbsp; &nbsp; (storage must be locked if you don't want other players be able to remote craft from your storage)

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; - Changed Button code for better support in custom UIs.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Remote Crafting / Repairs \]

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; - added remote repair/upgrade on&nbsp; blocks by FuriousRamsay

&nbsp; &nbsp; - added blocking repair/upgrade when enemies nearby

&nbsp;

&nbsp;

Version: 20.6.259.937

&nbsp;

&nbsp; &nbsp; \[ BlockClockDMT \]

&nbsp; &nbsp; &nbsp; &nbsp; - added in BlockClockDMT, which gives a working clock, updating an animator on the unity object every hour.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="ClockDMT, SCore"/\>

&nbsp;

&nbsp; &nbsp; \[ Spawn On Death \]

&nbsp; &nbsp; &nbsp; &nbsp; - Commented out code that would destroy the gore block, which may not be relevant anymore.

&nbsp;

&nbsp; &nbsp; \[ Remote Crafting \]

&nbsp; &nbsp; &nbsp; &nbsp; - Solved bug where broadcast button was not being hidden when broadcastmanager was disabled

&nbsp;

Version: 20.6.250.1020

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a potential null ref when the fire check is firing before the game is fully loaded.

&nbsp;

Version: 20.6.249.1333

&nbsp;

&nbsp; &nbsp; \[ Random Death Spawn \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated spawn code to reflect the changes from SpawnEntity MinEffect to avoid duplicating entities

&nbsp;

&nbsp; &nbsp; \[ Linux Fixes \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed null reference errors when running on Linux client for crop trample and IsAlwaysActive

&nbsp;

Version: 20.6.247.1047

&nbsp;

&nbsp; &nbsp; \[ Entity Stats \]

&nbsp; &nbsp; &nbsp; &nbsp; Using patch from haidr'gna.&nbsp; Sets cvars on the character that contains the current rain fall, current snow fall, and current cloud percent

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; CVar:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_sc\_rain

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_sc\_snow

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_sc\_cloud

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_\_instance.Entity.Buffs.SetCustomVar("\_sc\_rain", rain, true);

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_\_instance.Entity.Buffs.SetCustomVar("\_sc\_snow", snow, true);

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \_\_instance.Entity.Buffs.SetCustomVar("\_sc\_cloud", cloud, true);

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If an entity has a property set for SpreadFire set to false, an explosion from it will not spread the fire.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SpreadFire" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If an entity has a cvar called SpreadFire, and is set to -1, an explosion from it will not spread the fire.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Commented out OnEntityWalkingPatchFire, as I believe UpdateCurrentPositionAndValue patch is sufficient to catch an entity on fire.

&nbsp;

&nbsp; &nbsp; \[ Block Utilities \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check to not add particles if the system is on a dedicated server

&nbsp;

&nbsp;

Version: 20.6.242.1151

&nbsp;

&nbsp; &nbsp; \[ Cave Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted math for Heigh map

&nbsp;

Version: 20.6.240.913

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Potential fix for stack error on Linux

&nbsp;

&nbsp; &nbsp; \[ Cave Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted math for HeightMap mode

&nbsp; &nbsp; &nbsp; &nbsp; - Added new default height map as cave1.png.

&nbsp;

Version: 20.6.238.1937

&nbsp;

&nbsp; &nbsp; \[ Cave System \]

&nbsp; &nbsp; &nbsp; &nbsp; - Initial implementation of Heighmap cave system.

&nbsp; &nbsp; &nbsp; &nbsp; - Samples under 0-SCore/Caves/Stamps

&nbsp; &nbsp; &nbsp; &nbsp; - To enable Height Map Caves using xpath:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CaveConfiguration'\]/property\[@name='CaveEnabled'\]/@value"\>true\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CaveConfiguration'\]/property\[@name='GenerationType'\]/@value"\>HeightMap\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CaveConfiguration'\]/property\[@name='CavePath'\]/@value"\>@modfolder:/Caves/Stamps/cave11.png\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CaveConfiguration'\]/property\[@name='CavePrefab'\]/@value"\>Large\</set\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Default is cave11.png

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Teleport to 0 0, then look for underground. The top corner of your target png is currently set to 0,0

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> You can also look at the log for:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Cave Teleport:&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This will give you the coordinates to teleport to. Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Cave Teleport: 57 0

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; teleport 57 0

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Log file is kind of spammy.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - During initial load up, it will display lines of numbers for the cave mapping as the system sees it.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a cave is being drawn, it'll display Target Depth.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - The CavePrefabs placeholders are currently defined as follows:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Large:&nbsp; 3x4x3 block of air

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Medium: roughly 3x1x3

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Small:&nbsp; &nbsp; 1x1x1

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will be fleshed out more, but this is what you can start off with. I don't find Medium and Small very useful, but your heightmaps may need adjustments

&nbsp;

&nbsp;

Version: 20.6.238.1305

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated two Harmony patches that give buffs to check if the block is on fire and has a particle.

&nbsp;

&nbsp; &nbsp; \[ Random Death Spawn \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed blocking Check:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if (\_\_instance.Buffs.HasCustomVar("NoSpawnOnDeath")) return true ;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added another line of guppy code to prevent spawns:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if (strSpawnGroup == "SpawnNothing") return true;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Resynced Guppycur's changes

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If an entity has a custom cvar called RandomSize, and a custom cvar called SpawnCopyScale, the newly spawned entity will spawn with the same scale as the original

&nbsp;

&nbsp; &nbsp; \[ UMA \]

&nbsp; &nbsp; &nbsp; &nbsp; - Brought forward some UMA patches that are disabled by default; toggle in Config/blocks.xml

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If UMAs are set to type="Zombie", create the Data/UMATextures Folder

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If UMATweaks is enabled, this folder is created when a type is Zombie.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If UMAs are set to type="Player", you do not need a Data/UMATextures folder

&nbsp;

Version: 20.6.235.1604

&nbsp;

&nbsp; &nbsp; \[ ObjectiveBlockDestroySDX \]

&nbsp; &nbsp; &nbsp; &nbsp; -\> Added support for a comma-delimited list for the block names that are valid.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroySDX, SCore" id="woodChair1,officeChair01VariantHelper,woodChair1Broken" value="1" phase="2"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -\> Added support for comma-delimited list of tags. If the objective's ID does not match any known block, the objective will assume the id is a potential comma-delimited list of tags.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroySDX, SCore" id="ore,deepOre" value="1" phase="2"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -\> Note: Order of checks is: comma-delimited block name, block name, comma-delimited tag. This is important because some tags will match a block name (terrGravel, wha u doin')

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; -\> Note: Count is unified, so a woodChair1 and woodChair1Broken counts as 2 towards this objective&nbsp;

&nbsp;

&nbsp; &nbsp; \[ XUI Menu \]

&nbsp; &nbsp; &nbsp; &nbsp; -\> Added a Config/XUi\_Menu/windows-Template.xm to expose over-ride options using w00kie n00kie's Custom Game Option mod: https://gitlab.com/wookienookie/CustomGameOptions.git

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> other settings can be exposed with just XML settings. Some documentation exists in the windows.xml on how to map the settings to the xui.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> This file is just a template file. Using it as-is is NOT recommended, as it will not display properply.

&nbsp; &nbsp; &nbsp; &nbsp; -\> This is an optional feature that will not work without the CustomGameOptions.

&nbsp;

Version: 20.6.234.911

&nbsp;

&nbsp; &nbsp; \[ EntityAlive Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a chunk of Guppycode I missed

&nbsp;

&nbsp; &nbsp; \[ SpawnCubeSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - If the keep variable is on the Config line (the value does not matter.. keep=0), then it will not self-destroy

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> When keep is available, it'll set a scheduled update into the future.

&nbsp;

&nbsp; &nbsp; \[ Entity Swimming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where fish were outside of water

&nbsp;

&nbsp; &nbsp; \[ A Better Life \]

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted spawn rate in the biomes.xml for fish spawns.

&nbsp;

Version: 20.6.233.1938

&nbsp;

&nbsp; &nbsp; \[ Entity Alive Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new cvar check to disable SpawnOnDeath

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If a particular entity has a cvar called: NoSpawnOnDeath, then it will skip the SpawnOnDeath

&nbsp;

&nbsp; &nbsp; \[ Headshot Only Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed typos

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - If SmokeTime is set to 0 or below, no smoke will be placed.

&nbsp;

&nbsp; &nbsp; \[ 0-SCore Development \]

&nbsp; &nbsp; &nbsp; &nbsp; - Re-visited AssemblyInfo.tt and fixed up a issues, simplyfing it and adding leading 0s

&nbsp;

&nbsp; &nbsp; \[ SpawnCubeSDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property called keep=0. This will keep the spawn block from destorying itself, which was affecting water spawned entities.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<block name="terrWaterSpawner"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="SpawnCube"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="SpawnCube2SDX, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Config" value="eg=AnimalSwiming;buff=buffOrderStay;pc=0;keep=0" /\>

&nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

Version: 20.6.231.98

&nbsp;

&nbsp; &nbsp; \[ Entity Alive Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved SpawnOnDeath() to a prefix rather than postfix, to remove ragdoll

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a threading issue where a zombie hand attack would crash if it tried to add fire.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where a Material does not have MaterialDamage setting (error reported by magejosh)

&nbsp;

Version: 20.6.230.1610

&nbsp;

&nbsp; &nbsp; \[ Entity Alive Patch \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where entity's using the Vulture class were stuck in their jump pose.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a ForceDespawn() call to the SpawnOnDeath() feature.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved registering of particles to the Block.Init()

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Checks the block and material for FireParticle and SmokeParticle.

&nbsp;

&nbsp;

Version:&nbsp; 20.6.230.86

&nbsp;

&nbsp; &nbsp; \[ Remote Storage \]

&nbsp; &nbsp; &nbsp; - Fixed Bug where items with ItemQuality where not removed from containers from matteo

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed test code that turned terrain into burn forest when burned.

&nbsp; &nbsp; &nbsp; &nbsp; - Updated Explosion patch.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Explosion.BlockDamage" value="0"/\>&nbsp; \<\!-- Setting it to 0 neither starts nor puts out a fire --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Explosion.BlockDamage" value="-1"/\>&nbsp; \<\!-- extinguishes. Value less than 0 --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Explosion.BlockDamage" value="1"/\>&nbsp; \<\!-- lights fire. Value higher than 0 --\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

Version: 20.6.229.1021

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added optional cvar flag to MinEffect for CheckFirePRoxity. By default, this is \_closeFires

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="CheckFireProximity, SCore" range="5" cvar="\_closeFires" /\>\_

&nbsp; &nbsp; &nbsp; &nbsp; - This allows you to specify different cvars for different ranges

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added support for a FireDowngradeBlock property on a block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireDowngradeBlock" value="terrSnow" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> This will downgrade a block that is damaged by fire only.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If set, the downgraded block will go through the blockplaceholders for other options.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If the new block is flammable, it will remain on fire.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If the new block is not flammable, it will get extinguished.

&nbsp;

&nbsp;

Version: 20.6.229.2113

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where zombies do not catch fire walking through fire.

&nbsp;

&nbsp;

Version: 20.6.229.2113

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Hot fix to prevent crashing when adding sound (like trees)

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Exposed new properties in Config/blocks.xml

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeTime" value="60" /\>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- How long the smoke will stay on a block. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireSound" value="FireMediumLoop" /\>&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Sound Data Node to use. Can be over-ridden by individual block --\>

&nbsp; &nbsp; &nbsp; &nbsp; - FireSound can be over-written on a block by basis. &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.5.228.1520

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new buff Requirement to determine if you were close to a fire block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<requirement name="RequirementIsNearFire, SCore" range="5" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new MinEffect to determine how many burning blocks are within the player.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffUpdate" action="CheckFireProximity, SCore" range="5"&nbsp; /\> &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> This sets a cvar called \_closeFires with how many burning blocks are near by.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added sound effects for fire.

&nbsp;

&nbsp; &nbsp; \[ Remote Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Invert feature to disabledsender

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If Enabled only mentioned containers share inventory

&nbsp; &nbsp; &nbsp; &nbsp; - Added grouping of workstations to nottoworkstation and bindtoworkstation

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> It is now possible to group multiple workstations to a group of storages

&nbsp;

&nbsp;

Version: 20.5.227.1659

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated the code to set fire to players to use AddBuff instead of AddBuffNetwork

&nbsp;

&nbsp; &nbsp; \[ SpawnCube2SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added two new mineffect to set and clear owner of the SpawnCube2SDX

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="ClearOwner, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="SetOwner, SCore" /\>

&nbsp;

Version: 20.5.227.925

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Remote Recipes \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged changes from matteo

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; added features requested by pipermac...

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; updated searchnearbycontainers since checks are already done by gettileentities.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; changed some methods to use searchnearbycontainers instead of gettileentities.

&nbsp;

Version:&nbsp; 20.5.227.95

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ SpawnCube2SDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Harmony patch to preserve ownership during upgrades / downgrades

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Downgrade / Upgrade targets must use the same SpawnCube2SDX class

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="SpawnCube2SDX, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Config property line can be ommitted, or blanked, for non-spawning spawnCube.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp;

&nbsp;

Version: 20.5.226.2037

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with the FireManager not tracking fires on dedi correctly

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where melee attack does not set fires correctly (only partially applying fire )

&nbsp; &nbsp; &nbsp; &nbsp; - Updated default Config/blocks.xml's entry for what is flammable or not.

&nbsp; &nbsp; &nbsp; &nbsp; - Added protection gate for MinEffects when fire manager is off line.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.5.226.1035

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Moved fire buff on walk to Entityalive patch rather than block

&nbsp; &nbsp; &nbsp; &nbsp; - Fire hurts now.

&nbsp;

&nbsp; &nbsp; \[ Config/blocks.xml \]

&nbsp; &nbsp; &nbsp; &nbsp; - Cleaned up an old Broadcastmanager node.

&nbsp;

Version: 20.5.224.1353

&nbsp; &nbsp; \[ Broadcast feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - Update from matteo, removing second button, updating sprites

&nbsp;

&nbsp;

Version: 20.5.224.1021

&nbsp;

&nbsp; &nbsp; \[ Broadcast feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with a null ref when the xui.currentworkstation is empty

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new ObjectiveBlockDestroySDX, SCore. Example in Config/quests.xml

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="BlockDestroySDX, SCore" id="frameShapes" value="1" phase="2"/\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

Version: 20.5.223.110

&nbsp; &nbsp; \[ Broadcast feature \]

&nbsp; &nbsp; &nbsp; &nbsp; - New Broadcast Manager feature by matteo ( https://youtu.be/BGPSIc5HUgg )

&nbsp; &nbsp; &nbsp; &nbsp; - New NetPackages to support broadcast feature

&nbsp;

&nbsp; &nbsp; \[ Remote Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fix by matteo with regards to pulling ingredients for forge

&nbsp;

Version: 20.5.221.934

&nbsp;

&nbsp; &nbsp; \[ Remote Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged fixes from matteo

&nbsp;

&nbsp; &nbsp; \[ EntityEnemySDX \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged fix for IsAlwaysAwake

&nbsp;

&nbsp;

Version: 20.5.220.1149

&nbsp;

&nbsp; &nbsp; \[ Remote Containers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where items were not being removed from the container.

&nbsp;

Version: 20.5.218.1914

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a null ref when fire manager is first started when DyanmicMesh system isn't online

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added optional feature where randomized fire and smoke particles can be used, using a comma-seperated format.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If this property is not defined on the Configuration block, it uses default Fire/Smoke particle.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example in Config/blocks.xml, but also here:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RandomFireParticle" value="#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis05-Heavy,#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis02-CampFire,#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis03-Cartoon,#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis04-SlowFire,#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis06-HeavyLight" /\>

&nbsp;

Version: 20.5.218.174

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a call to update dynamic mesh so a burned down prefab looks as you'd expect.

&nbsp; &nbsp; &nbsp; &nbsp; - Merged in ocbMaurice's light changes.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - These will turn on and off lights from the fire to improve performance

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled ChunkObserver setting for Portals, as it was causing an error on the dedicated servers

&nbsp;

&nbsp;

&nbsp;

Version: 20.5.216.1632

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Expanded SmokeParticle, FireParticle, and FireDamage to be read from the block's material entry.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireDamage" value="50" /\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- How much damage each time it checks will do the block. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeParticle" value="#@modfolder:Resources/PathSmoke.unity3d?P\_PathSmoke\_X" /\>&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Fire particle to use --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireParticle" value="#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis05-Heavy" /\> \<\!-- Fire particle to use --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Priority Order: &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Material Entry

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Block Entry

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Global Entry

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added a delayTime to the MinEffectAddFireDamage.&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The value is in milliseconds. Default is 0, with no delay.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamage, SCore" target="positionAOE" range="5" delayTime="1000" /\> \<\!-- 1 second before fire starts --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.5.216.1451

&nbsp;

&nbsp; &nbsp; \[ Entity \]

&nbsp; &nbsp; &nbsp; &nbsp; - New MinEffect to spawn an entity. The actual spawn location is hit position + 1 block up.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; For example, adding this to the ammo of a cross bolt will spawn an entity at the hit location.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onProjectileImpact" action="SpawnEntityAtPoint, SCore" SpawnGroup="ZombiesBurntForest"&nbsp; /\>

&nbsp;

&nbsp;

Version: 20.5.215.1938

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Removed verbose log output

&nbsp;

Version: 20.5.215.1628

&nbsp;

&nbsp; &nbsp; \[ TileEntity AOE \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an invalid cast from bad copy and paste job.

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added debug output to MinEffects, enabled via turning Logging on in the FireManagement

&nbsp;

&nbsp;

&nbsp;

Version: 20.5.214.1558

&nbsp; &nbsp; \[ Ingredients From Container patches by matteo \]

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; https://github.com/SphereII/SphereII.Mods/pull/46

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; changed some stuff to linq for better readabilty.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Note: Please report any kind of performance slows downs. &nbsp; &nbsp;

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Updated to use NetPackages.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Particles should work on Fires, extingusihes, and auto-expire

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new NetPackages to distribute the server's data to client's

&nbsp;

Version: 20.5.214.743

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Ingredients From Container Patches by matteo \]

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; https://github.com/SphereII/SphereII.Mods/pull/45

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; fixed some issues with items not being removed correctly.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \[ Entity Swiming \]

&nbsp; &nbsp; &nbsp; &nbsp; - Pushed a fix to avoid spawning fish randomly in the world.

&nbsp;

&nbsp; &nbsp; \[ Fire \]

&nbsp; &nbsp; &nbsp; &nbsp; Note: Fire System is being refactored to fix a variety of issues.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed particles not showing on dedi / P2P clients.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Changed Fire Instance start to ModEvent for GameStartDone.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added Cleanup call to clear possibly stale data on client restart.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added Reset() to clear all existing game blocks that are on fire or smoldering.

&nbsp; &nbsp; &nbsp; &nbsp; - Added new console command called:&nbsp; fireclear

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Removes all recorded blocks that were on fire or extinguished, and removes their particles.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with the NetPackageRemoveParticleEffect() with a useless write call.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Explosions that cause BlockDamage -1, will extingish fires. BlockDamage other than -1 will set fires.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Explosion.BlockDamage" value="-1"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to Config/blocks.xml to control the amount of smoke time at the end of a fire, in seconds.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeTime" value="60" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Removed smoke particles from fires that burn themselves out. Reserving them now when you intentionally extinguish them.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Modified MinEvent FireDamage / FireDamageCascade to support ranged targets.

&nbsp;

Version: 20.5.211.1016

&nbsp;

&nbsp; &nbsp; \[ Fire \]

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Config/blocks.xml entry to allow filtering Material ID. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MaterialID" value="Mplants, Mcorn" /\> &nbsp; &nbsp; \<\!-- Checks the material's id to see if it should ignite&nbsp; --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Order of Material Checks, in terms of priority:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ID

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; DamageCategory

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; DamageSurface

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New block properties have been exposed, over-riding global defaults for FireParticle / SmokeParticle

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireParticle" value="#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis05-Heavy" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeParticle" value="#@modfolder:Resources/PathSmoke.unity3d?P\_PathSmoke\_X" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Using NoParticle will skip the particle effect:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireParticle" value="NoParticle" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeParticle" value="NoParticle" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; To mass add custom particles above to blocks, consider using an xpath similar to this:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Search for all blocks that have a Material property called Mcloth, and add in the properties to that block --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[ property\[@name='Material' and @value='Mcloth'\] \]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireParticle" value=#@modfolder:Resources/gupFireParticles.unity3d?gupBeavis05-Heavy"" /\> &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SmokeParticle" value="#@modfolder:Resources/PathSmoke.unity3d?P\_PathSmoke\_X" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Add new NetPackage in attempt for particles on dedi. Needs testing.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new MinEvent called AddFireDamageCascade. Defaults to block type.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This minevent works similar to the Extinguish Minevent, in which multiple blocks of the same type around the target is affected. Rather than extinguish, it ignites those blocks instantly.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Supported formats:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- The same type of block --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamageCascade, SCore" range="4" filter="Type" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Shares the same material --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamageCascade, SCore" range="4" filter="Material" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Shares the same material damage classification --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamageCascade, SCore" range="4" filter="MaterialDamage" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Shares the same material surface classification --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamageCascade, SCore" range="4" filter="MaterialSurface" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example, if you hit a curtain block, it will catch fire. In addition, all curtain blocks in the range of 4 are also immediately lit.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

Version: 20.5.210.1950

&nbsp;

&nbsp; &nbsp; \[ Fire \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed default buff when you step into the fire to be buffBurningMolotov&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new particle from guppycur ( commented in Config/blocks.xml )

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fire will not be added to trader-protected zones. We have to protect Jen.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Config/blocks.xml properties to configure materials and surface categories to xml. Case sensitive.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example, and default:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MaterialDamage" value="wood, cloth" /\> \<\!-- Checks the material's damage category to see if it should ignite&nbsp; --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MaterialSurface" value="wood, cloth" /\> \<\!-- Checks the material's surface category to see if it should ignite --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Config/blocks.xml to configure heat per burning block. Default is 1. Setting to 0 disables it.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="HeatMapStrength" value="1"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Determines how much each block contributes to heat --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new block's property to control how much fire damage the block is to take. Integer.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This over-rides the default global configuration.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="FireDamage" value="40" /\>

&nbsp;

&nbsp;

&nbsp;

Version: 20.5.210.1020

&nbsp; &nbsp; \[ Fire \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with the particles not working at all. Great job, SphereII.

&nbsp;

&nbsp;

Version: 20.5.210.859

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Fire \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed MinEvent on the RemoveFire damage to work at aim point, rather than the barrel of extinguisher

&nbsp; &nbsp; &nbsp; &nbsp; - Put in a potential fix for dedi particles. Unlikely to work.

&nbsp;

Version: 20.5.209.1530

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Applying Fire Particle on hit, instead of delayed

&nbsp; &nbsp; &nbsp; &nbsp; - Adjusted the CheckInterval from 10 to 20

&nbsp; &nbsp; &nbsp; &nbsp; - Updated fire particle from guppycur

&nbsp; &nbsp; &nbsp; &nbsp; - Updated default fire particle to be Heavy

&nbsp;

&nbsp;

Version: 20.5.209.1414

&nbsp;

&nbsp; &nbsp; \[ Fire Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added initial implementation for lighting blocks on fire.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a block is added to the FireManager, it is added to a loop that checks:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Is it still flammable?

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Has it been extinguished?

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Does damage on the block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> If damage exceeds the block, it gets downgraded, or replaced with air. (uses block placeholder)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; -\> Once all blocks are checked and calculated, it updates the chunks.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; What makes a block flammable or not?

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If it's a child, it won't catch fire. If its air, water, or is near water, it will not catch fire. &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the block has a tag of 'inflammable', it will not be burnable.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the block has a tag of 'flammable', it will be marked as burnable.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[@name='terrGravel'\]/property\[@name='Tags'\]/@value"\>,flammable\</append\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If there is not tag, and passes the other checks, it'll check the block material from materials.xml.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if its DamageCategory is wood, or if its SurfaceCategory is plant, it will be flammable.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New config entry in Config/blocks.xml

&nbsp; &nbsp; &nbsp; &nbsp; - New Harmony patch on OnEntityWalking, which checks if the block is burning and delivers a buff to an entityalive that walks through it.

&nbsp; &nbsp; &nbsp; &nbsp; - New Harmony patch to Explosion to include blocks affected by them to catch fire.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New test items:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sphereTorch - When a block is struck, it is lit on fire.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; sphereExtinguish - When a block is struck, blocks in a range of 2 of the strike position is considered extinguished.

&nbsp;

&nbsp; &nbsp; \[ Triggered Effect \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added two new triggered effects to provide support for Fire Manager

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- When an item has this triggered effect hits a block that is flammable, the block will catch fire --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="AddFireDamage, SCore" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- When an item has this triggered effect hits a block that is on fire, the fire still be extinguished. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedBlock" action="RemoveFire, SCore" target="positionAOE" range="5"/\>

&nbsp;

&nbsp;

Version: 20.5.207.98

&nbsp;

&nbsp; &nbsp; \[ Block \]

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; New Block to throw an AoE at all times. Full example xml in Config/blocks.xml.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<block name="sphereiiAoETest"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="DecoAoE, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ActiveRadiusEffects" value="buffCampfireAOE(3)"/\>

&nbsp;

&nbsp;

Version: 20.5.194.1350

&nbsp;

&nbsp; &nbsp; \[ Crop Management \]

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled unlimited water from bedrock block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If desired to have bedrock as an unlimited water source, add the following property to the bedrock block:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterSource" value="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added new property to global crop data that determines how much damage to a water block happens when a crop consumes.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This property is defined in the CropManagement block of the SCore's configuration block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Individual plants can over-ride this property if they have it defined on their block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This is done on a block by block basis. If your plant has 3 growth cycles, you will have to define it for each block, with various possible amounts.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Default is 1.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterDamage" value="1" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a water source has a the WaterSource property, it is considered an unlimited source of water, so be mindful of this.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - When a water pipe is removed, and the particle is still enabled, the particle will now be removed.

&nbsp;

Version:&nbsp; 20.5.177.1415

&nbsp;

&nbsp; &nbsp; \[ Sleepers \]

&nbsp; &nbsp; &nbsp; &nbsp; - Merged pull request to wake up sleepers automatically in Active sleeper volumes.

&nbsp;

Version: 20.5.174.1938

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the requiredPower wasn't being checked correctly for the animation.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Animation may still be a bit wonky, but should be slightly improved.

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the sign data wasn't being saved correctly.

&nbsp;

Version: 20.5.174.218

&nbsp;

&nbsp; &nbsp; \[ Sleepers \]

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added the EntityEnemeySDX to the SetSleeperActive(). This was already being done for EntityAliveSDX.

&nbsp;

Version: 20.5.169.98

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed location for when animations on portal starts

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Changed how the EntityEnemySDX and EntityAliveSDX kills are recorded; more in line with vanilla now for MP compatibility.

&nbsp;

&nbsp;

Version: 20.5.165.1145

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug with the dialog teleport

&nbsp;

&nbsp; &nbsp; \[ Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Reduced default range from 30 to 10

&nbsp;

&nbsp;

Version: 20.5.162.1349

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Reproduced and fixed teleporting through buff / dialog and landing on a roof

&nbsp; &nbsp; &nbsp; &nbsp; - Added samplePortal06 which acts like a non-powered, player-editable test portal.

&nbsp;

&nbsp; &nbsp; \[ Storage \]

&nbsp; &nbsp; &nbsp; &nbsp; - Highly Experimental Feature

&nbsp; &nbsp; &nbsp; &nbsp; - New property in blocks.xml to turn this highly experimental feature on.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="AdvancedRecipes" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ReadFromContainers" value="true"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Distance" value="30" /\>&nbsp; \<\!-- This is not 30 blocks, but rather a distance between you and the container. This is roughly about 6 or 7 blocks.--\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - When set to true, this highly experimental feature will read from containers around the player, pulling items out, to be used in crafting recipes.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If crafting is cancelled, this highly experimental feature will dump the ingredients into the player backpack, rather than their original location.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - With regards to testing this highly experimental feature, high concentrations of containers may induce lag. We may need to put in limits on how many containers it will check.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Note: This is highly experimental feature.&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - If the container's Preserve bonus is set to -99, no food spoilage will occur.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PreserveBonus" value="-99" /\>

&nbsp;

&nbsp;

Version: 20.5.155.1359:

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; Fixed a bug with ObjectiveEntityEnemySDXKill not recording.

&nbsp;

Version: 20.5.155.1247

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added ability to define a Prefab's nameon the location line. Full example in blocks.xml as samplePortal05.

&nbsp; &nbsp; &nbsp; &nbsp; - If the destination= portal isn't registered, and the prefab is defined on the location line, the Portal Manager

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; will search inside of the first prefab instance it finds, with that name, with that portal.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- I am samplePortal05, I go to samplePortal03, which is inside a prefab called farm\_02 --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Location" value="source=samplePortal05,destination=samplePortal03,prefab=farm\_02" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed a bug where requiredPower wasn't being accurately checked.

&nbsp; &nbsp; &nbsp; &nbsp; - Made Portals be ChunkObservers

&nbsp;

Version: 20.5.151.934

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Lock Picks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a new property to be read from Doors. If set to false, the doors are not pickable, and revert to vanilla

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Pickable" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If the door has an Owner ( Player-placed), the door will not be pickable.

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new EntityEnemySDX objective

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="EntityEnemySDXKill, SCore" id="npcHarleyEmptyHand" value="2" phase="3"/\>

&nbsp;

&nbsp; &nbsp; \[ Food Spoilage \]

&nbsp; &nbsp; &nbsp; &nbsp; - No code changes, documentation only:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Added an example items.xml entry to show how to specify food spoilage on the food items. Turning on the food spoilage in the blocks.xml does not fully activate food spoilage.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - The blocks.xml needs to enable the food spoilage, and the foot items must contain new properties to allow spoiling.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - khzmusik has an excellent modlet for this: https://gitlab.com/karlgiesing/7d2d-a20-modlets/-/tree/main/khzmusik\_Food\_Spoilage

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added a check to see if the teleport request is either legacy support or the newer style.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This should fix the MinEvent Teleport and other one-way teleports.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a location= only contains a single value, it's determined to be legacy

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - It will check all the portals for destination=, and then check its source=

&nbsp;

&nbsp; &nbsp; \[ Dialogs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added in a crude extend option which will be expanded more. I wouldn't use this yet, if I were you.

&nbsp;

Version:20.5.149.1038

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - When a new portal is added, it checks if the source location already exists, and how many times. If there's already 2, the portal is marked as invalid, and is not linked in.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Operates on first set basis. New portals will NOT over-write existing portal locations. They must be removed before they can be re-assigned.

&nbsp; &nbsp; &nbsp; &nbsp; - Sunsetting Portal, SCore blocks. It'll now pass through to PoweredPortal, SCore

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Note: Portal2, SCore exists in code to replicate the original code, but not intended to be used.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - The difference between a Powered Portal and non-Powered Portal is the RequiredPower value.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RequiredPower" value="7"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; When the property is not set, it defaults to -1, and the portal does not need power to operate.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Set to 0 to disable a portal from getting power through extends.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; MinEffectTeleport and DialogActionTeleport should accept&nbsp; location="destination=portal2".&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Source is not set up for these methods, unless someone has a use-case.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - If a PoweredPortal requires power, then the destination must be powered to go there.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If its not powered, teleport does not occur.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Added new samplePortal01b block. Source is samplePortal01cb, but destination is samplePortal01b

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Add buff buffTeleportTest to teleport to this portal

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added SCoreQuestEventManager to manage custom events for future quests

&nbsp; &nbsp; &nbsp; &nbsp; - Added ObjectiveEntityAliveSDXKill, modelled off ObjectiveAnimalKill

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="EntityAliveSDXKill, SCore" id="npcHarley" value="2" phase="3"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Example in quests.xml

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Merged khzmusik's quest changes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Adds an objective that is a drop-in replacement for RandomPOIGoto except you can specify:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; tags a POI must have to be included in the search, in the "include\_tags" property

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; tags a POI cannot have to be included in the search, in the "exclude\_tags" property

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A distance from the quest giver, as either a max distance or range (in-game meters)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; All of the properties from RandomPOIGoto are also supported.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A sample quest is included.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; For servers, a new Net Package implementation is included.

&nbsp;

&nbsp;

Version: 20.5.147.746

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed null reference when using Legacy portal in PortalManager

&nbsp; &nbsp; &nbsp; &nbsp; - Added IsPowered check to Teleport method, and to animate method

&nbsp; &nbsp; &nbsp; &nbsp; - Added check to confirm destination is powered and available before teleporting.

&nbsp;

Version: 20.5.146.1672

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Powered Portals. May need model work to add the 'electrical connection.'

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<block name="samplePortal04"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="portalMaster"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="PoweredPortal, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisplayType" value="blockMulti"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MultiBlockDim" value="3,3,3"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Model" value="Entities/Electrical/power\_switchPrefab"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!--property name="Model" value="#@modfolder:Resources/gupFuturePortal.unity3d?guppyFuturePortal"/--\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Display" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

Version: 20.5.145.728

&nbsp;

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added sanity check against a negative value for max range - Chasing possible bug with vehicle + cave connection

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - New configuration option for blocks.xml entry for portals

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the Display property is false, nothing will show up to the user when they are looking at the portal.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Display" value="true" /\>&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the Display is set to true, and the player has the buff "buffyours", they will see "Teleport To \<Portal Destination\>"

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="DisplayBuff" value="buffyours" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If Display is set to true, but the player does not have the buff, they will see "Telport To..."

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - New \<property name="Location" value="" /\> Changes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the value is simply Portal01, then it will act as a two-way portal to the other Portal with the same name.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; MinEffect and Dialog teleport triggers use this syntax as well.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - New syntax:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Location" value="source=Portal01,destination=Portal02" /\>&nbsp; I am Portal01, but I send the player to Portal02

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Location" value="source=Portal01,destination=NA" /\>&nbsp; I am Portal01, but I have no destination. I am a one way portal (people can port to me, but not from me)

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue with PortalMaps not being cleared from one game to another

&nbsp;

Version: 20.5.143.1141

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; Added in GiveBuff as quest award

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<reward type="GiveBuff, SCore" id="yourbuff" /\>

&nbsp;

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Removed OnBlockCollided, and OnWalk on triggers. Players must interact with it now.

&nbsp; &nbsp; &nbsp; &nbsp; - Added 2 second delay before teleport begins, starting after cooldown buff is specified.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CooldownBuff" value="buffTeleportCooldown" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Delay" value="1000" /\> \<\!-- Micro seconds, whole numbers only. Default is 1000ms&nbsp; --\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added XML configuration for fixed portals

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Location" value="Portal01" /\>

&nbsp;

&nbsp; &nbsp; \[ MinEvent \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new MinEvent to teleport the player to a certain location

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="Teleport, SCore" location="Portal01" /\>

&nbsp;

&nbsp; &nbsp; \[ Dialog \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Dialog action to trigger a teleport. It supports the following, most of which is not tested.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Teleports to a Portal

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="Teleport, SCore" id="Portal01" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Teleports to the player's current bedroll

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="Teleport, SCore" id="Bedroll" /\>

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Teleports to the player's landclaim

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="Teleport, SCore" id="Landclaim" /\>

&nbsp;&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Teleports to the player's backpack

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action type="Teleport, SCore" id="Backpack" /\>

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Faction Manager \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed null ref for faction manager's update call

&nbsp;

&nbsp; &nbsp; \[ XML \]

&nbsp; &nbsp; &nbsp; &nbsp; - Commented out the error with the PortalPrefab

&nbsp;

&nbsp;

Version: 20.4.126.2131

&nbsp; &nbsp; \[ NPC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Allowed override on a per-entity base for&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AllEntitiesUseFactionTargeting" value="true" /\>

&nbsp; &nbsp; \[ Portals \]

&nbsp; &nbsp; &nbsp; &nbsp; - Preliminary code for setting Portals ready for testing. Portals are fancy signs. Add the same Text to two Portals, and they will be linked.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In the case of multiple named portals, the first one discovered will be used.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Video Example: https://youtu.be/cvYxVzY\_lO4

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2 Portal Blocks have been defined in blocks.xml, using models provided by guppycur

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; guppyPortalMagic

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; guppyFuturePortal

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

Version: 20.4.119.941

&nbsp; &nbsp; \[ NPC \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added Chunk visible feature for the NPCs.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; When the chunk is not visible, the NPC's gravity will be turned off.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; When thec hunk is visible, the NPC's gravity will be turned on.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This is a potential fix for NPCs disappearing at bases, with the theory that they are falling out of the world.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Thanks to closer\_ex

&nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - New Utility AI task.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Look for a PathingCode on the NPC, and start patrolling about between all the codes.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - NPC will scan for all PathingCubes nearby for a code that matches its Cvar PathingCode.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Optional buff will fire when the NPC reaches its target point.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Task will not end until the buff expires

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Once buff expires, NPC will go to its next location.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If you want an NPC to walk to a point, and stand there for 10 seconds, have the buff's duration set to 10.

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Basic Example:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action name="Patrol" weight="3" entity\_filter="IsSelf" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<task class="Patrol, SCore" run="false" buff="IsGathering"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="HasPathingCode, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="EnemyNotNear, SCore" distance="15"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</action\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setting pc=5 on a SpawnCube will set nearby NPC to path to cubes with the number 5.

&nbsp;

&nbsp;

Version: 20.4.116.1950

&nbsp;

&nbsp; &nbsp; \[ Blocks \]

&nbsp; &nbsp; &nbsp; &nbsp; - Re-added crop trample

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Add&nbsp; fcropsDestroy to the FilterTags to enable:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- To make all crops destroy on touch --\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block/property\[@name='FilterTags' and contains(@value, 'SC\_crops')\]/@value"\>,fcropsDestroy\</append\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added Guppycur's sprinkler to Bloom's Family Farming

&nbsp; &nbsp; &nbsp; &nbsp; - Added the Farmer NPC back for MyFarmer entity in Bloom's

&nbsp;

Version: 20.3.113.106

&nbsp;

&nbsp; &nbsp; Demo and water / crop overview: https://youtu.be/ApcwwfexxWU

&nbsp;

&nbsp; &nbsp; "Bloom's Family Farming" Modlet contains sample XML configuration to:

&nbsp; &nbsp; &nbsp; &nbsp; - Turn on water requirement feature

&nbsp; &nbsp; &nbsp; &nbsp; - Update all crops to require water

&nbsp; &nbsp; &nbsp; &nbsp; - Updated metalPipe's to water pipe class

&nbsp; &nbsp; &nbsp; &nbsp; - Added My Farmer NPC ( Uses Nurse model from 1-NPCCore (required))

&nbsp; &nbsp; &nbsp; &nbsp; - Added Crop Control Panel

&nbsp; &nbsp; &nbsp; &nbsp; -Add Farm UAI

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Use this Modlet with the latest SCore and latest 1-NPCCore for a complete test environment.

&nbsp;

&nbsp; &nbsp; \[ Crop Management \]

&nbsp; &nbsp; &nbsp; &nbsp; - Improved the valve system to be a bit more reliable

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed BloomTest01 Prefab used for testing:&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Includes water tower, valves, pipes, and farm plots

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ UAI \]

&nbsp; &nbsp; &nbsp; &nbsp; - Improved Farming Task

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Farmer task now harvests and replants crops

&nbsp;

Version: 20.3.111.x

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Crop Management \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixes for the UAI Task for planting/ checking

&nbsp; &nbsp; &nbsp; &nbsp; - NPCs will be able to:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; a) Look in their inventory to find seeds

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; b) Plant those seeds

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; c) Once all seeds are gone, they maintain the crops

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Checking for bugs ( SCore doesn't have bugs, but the plants may)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Potentially watering the crops, avoiding water waste

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; d) Harvest crops when they are ready, and store crops in their inventory.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Any seeds harvested will be replanted.

&nbsp;

Version: 20.3.110.1815

&nbsp; &nbsp; \[ Blocks \]

&nbsp; &nbsp; &nbsp; &nbsp; BlockTakeAndReplace has a new property to allow you to specify which item is allowed. This is a comma delimited list.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="HoldingItem" value="meleeToolRepairT1ClawHammer" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="HoldingItem" value="meleeToolRepairT1ClawHammer,meleeStoneTool" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Updated BlockUtilities to add particles centered to the block, instead of at the edge.

&nbsp;

&nbsp; &nbsp; \[ Crop Management \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added new Blocks for support:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockCropControlPanel - Used to debug and control the pipe system

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockFarmPlotSDX - Used to update the vanilla's FarmPlots

&nbsp; &nbsp; &nbsp; &nbsp; -Added new FarmPlotData to hold FarmPlot information

&nbsp; &nbsp; &nbsp; &nbsp; -Added PlantData to hold plant data

&nbsp; &nbsp; &nbsp; &nbsp; -Added Pipe class to hold piping information

&nbsp; &nbsp; &nbsp; &nbsp; -Added FarmPlotManager and WaterPipeManager to handle their tasks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Removed pipe management from crop

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ Utility AI\]

&nbsp; &nbsp; &nbsp; &nbsp; - Added IsNearFarm consideration&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Added UAITaskFarming task

&nbsp;

&nbsp; &nbsp; \[ Modlet \]

&nbsp; &nbsp; &nbsp; &nbsp; Added new Bloom's Family Farming modlet to the SphereII.Mods repo

&nbsp; &nbsp; &nbsp; &nbsp; This modlet contains XML to turn on and manage the crop management system with examples

&nbsp; &nbsp; &nbsp; &nbsp; Also includes a prefab called BloomTest01

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - From menu, go into Prefab Tools and load up BloomTest01, then Play test.

&nbsp; &nbsp; &nbsp; &nbsp; Added SphereiiFlat world to be used for durability testing.

&nbsp;

Version: 20.3.105.1149

&nbsp;

&nbsp; &nbsp; \[ Quests \]

&nbsp; &nbsp; &nbsp; &nbsp; - FuriousRamsay has been working on fixing the distance restriction bug on quests

&nbsp; &nbsp; &nbsp; &nbsp; - New Objectives:&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; RandomGotoSDX, SCore

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="RandomGotoSDX, SCore" value="700-800" phase="1"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="completion\_distance" value="50"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="nav\_object" value="quest" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</objective\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; RandomPOIGotoSDX, SCore

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="RandomPOIGotoSDX, SCore" value="400-800"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="phase" value="1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="nav\_object" value="quest" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</objective\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - NetPackageQuestGotoPointSDX and NetPackageQuestGotoPointSDX to allow distance checks to work on dedicated servers ( FuriousRamsay )

&nbsp;

&nbsp; &nbsp; \[ MinEvents \]

&nbsp; &nbsp; &nbsp; &nbsp; MinEventActionChangeFactionSDX2: Same as the MinEventActionChangeFactionSDX, except it resets the entity's attack and revenge target ( FuriousRamsay )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfBuffStart" action="ChangeFactionSDX2, SCore" target="self" value="undead" /\>&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; MinEventActionResetTargetsSDX: Resets the target's attack and revenge targets.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<triggered\_effect trigger="onSelfDamagedOther" action="MinEventActionResetTargetsSDX, SCore"/\>

&nbsp;

&nbsp;

&nbsp; &nbsp; \[ NPCs \]

&nbsp; &nbsp; &nbsp; &nbsp; - Added FuriousRamsay's fixes for SetDead(), and OnMission collision ( should be able to fly with NPCs now )

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \[ Caves \]

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed issue where random blocks would appear underground during the decoration phase.

&nbsp; &nbsp; &nbsp; &nbsp; - Modified Cave prefab locations to help avoid isolated prefabs

&nbsp; &nbsp; &nbsp; &nbsp; - Fixed an issue where the first level of caves did not have decorations.

&nbsp; &nbsp; &nbsp; &nbsp; - Currently, no cave openings are available when cave types are Mountain or DeepMountain.

&nbsp;

&nbsp; &nbsp; \[ Crop Management \] &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Initial Implementation of Advanced Crop Management features. This will likely be buggy.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - There's a lot to unpack here. Buckle up.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - When enabled, crops will need to be within a 5x5 block radious of water block.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; This is configurable with the WaterRange on a per-plant basis. Default is 5.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Each plant will record where it's water blocks are.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The CheckInterval is used to determine how often the plant will check its water source.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If the water is gone when checked, the plant will rescan for a new block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If no new water block is found, it will wilt.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Whenever a plant successfully checks in with water, it will do 1 point of damage to the water.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - When a water block's damage exceeds its max damage (100 by default), it will turn into air.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Crop data is not persisted to disk. Rather, if data is missing, it simply rechecks and re-discovers.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - SCore's blocks.xml contains a new entry:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Turns on support for the PlantGrowingSDX, SCore features for more advanced crop --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="CropManagement" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Turns on logging to help debug --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Logging" value="false"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Controls if crops are to be managed --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CropEnable" value="false"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- How often the crops should check for water --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="CheckInterval" value="600" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- How many pipes to scan --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="MaxPipeLength" value="500" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; As always, it is not recommended to change the SCore's blocks.xml directly when adjusting, but rather use a modlet:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Turning on Crops--\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CropManagement'\]/property\[@name='CropEnable'\]/@value"\>true\</set\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Checks how often the Crop Manager will check in with the plants. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='CropManagement'\]/property\[@name='CheckInterval'\]/@value"\>120\</set\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - Crops that you want to manage under the advanced crop management must use the new classes:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockPlantGrowingSDX

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; It supports the following properties:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; RequireWater: \[ true/false \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Allows invidiaul plants to control whether they need water or not.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This can be read using extends, but overridden by the individual block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; WaterRange: \[ 5 \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Allows individual plants to control how far away their water can be.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This can be read using extends, but overridden by the individual block

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; PlantGrowing.Wilt: \[ treeDeadPineLeaf \]

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If a plant goes without water for tool long, it will wilt into this block.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Can be air as well.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Wilt: \[ true / false \]: default false.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - If a plant cannot find a water source, it will wilt and destroy itself.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example XML to convert all growable crops to use water.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Setting up defaults --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Changing all crops to using the PlantGrowingSDX class --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='cropsGrowingMaster'\]/property\[@name='Class'\]/@value"\>PlantGrowingSDX, SCore\</set\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[@name='cropsGrowingMaster'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- If the crop needs water to survive. Default: false --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="RequireWater" value="true" /\>&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- how far away that block can be from a water source: Default is 5 --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterRange" value="5" /\> &nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- The block the crop downgrades too if its dead. Default: Air--\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="PlantGrowing.Wilt" value="treeDeadPineLeaf"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- if set to true, the plant will die when there is no water near by. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Wilt" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - In order to better support crops, and make them more fun, support for water pipes have been added.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Two new classes have been written:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockWaterPipeSDX: This block designates a block as a water carrier. It is not a water source itself, but can allow water to 'move' through.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - One section of the pipe must touch a water source block.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In this example, I convert all metalPipe's to be used as water pipes

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/blocks/block\[starts-with(@name, 'metalPipe')\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="WaterPipeSDX, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockWaterSourceSDX: This block designates a block as a water distributor. It is not a water source itself.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - if the BlockWaterSourceSDX is connected to a series of BlockWaterPipeSDX which is connected to a water source block, it will act like a water source block.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - In this example, I'm using the metalPipeValue as a distributor

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<set xpath="/blocks/block\[@name='metalPipeValve'\]/property\[@name='Class'\]/@value"\>WaterSourceSDX, SCore\</set\>

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; A water source block is currently defined as:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; BlockLiquidV2 : Water from a river, lake, or dumped from a bucket

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; terrBedRock: if you connect a pipe to bedrock, it will act as an unlimited water source.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Any block is the property WaterSource is set on it, and set to true

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WaterSource" value="true" /\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

Version: 20.3.101.172

&nbsp; &nbsp; - Fixed recursive method that was causing crashes on MarkToUnload()

&nbsp; &nbsp; - Modified TileEntityAlwaysActive patch.

&nbsp; &nbsp; &nbsp; &nbsp; If any TileEntity has this XML property, it will be Always On.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="AlwaysActive" value="true" /\>

&nbsp; &nbsp; &nbsp; &nbsp; This feature can be used on any other TileEntities to distribute a buff similar to the CampFire's warming buff.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Note: This excludes Forge and Workstation Tile Entities.

&nbsp; &nbsp; - Disabled the IsQuestGiver on the Entities

&nbsp;

Version: 20.3.100.1629

&nbsp; &nbsp; - Fixed SpawnCube2 issue on dedi where preview was not being cleared.

&nbsp; &nbsp; - Fixed GotoPOISDX to prefer exact names, rather than wild card

&nbsp;

Version: 20 3.100.1044

&nbsp; &nbsp; - Reverted Sebastian Cave changes, and changed default to Legacy

&nbsp; &nbsp; - Added working cave entrances

&nbsp; &nbsp; - Widened cave system to allow more room, and some chaos.

&nbsp; &nbsp; - Fixed cave spawning of zombies.

&nbsp; &nbsp; &nbsp; &nbsp; - Spawning may be a bit sparse, due to the many levels of the cave systems and max zombies.

&nbsp; &nbsp; &nbsp; &nbsp; Suggestions on fleshing it out more would be to add in SpawnCubes to the blockplaceholders that spawn more zombies.

&nbsp; &nbsp; - Fixed double spawns on SpawnCube on dedi

&nbsp; &nbsp; - Turned off SmarterEntities by default in blocks.xml, to get rid of the path node warnings.

&nbsp; &nbsp; &nbsp; &nbsp; - Max revisit later if functionality has changed due to turning it off.

&nbsp; &nbsp; - Turned off Sound when NPC is on a mission.

&nbsp;

&nbsp;

Version: 20.3.93.840

&nbsp; &nbsp; - Reduced the height position of the SetPosition() to calm their leader when on a mission.

&nbsp; &nbsp; - Overrode ProcessDamageResponse() not to process damage if NPC is on a mission

&nbsp; &nbsp; - Overrode IsImmuneToLegdamage, returning true if OnMission.

&nbsp; &nbsp; - Fixed possible null ref in IsInertEntity()

&nbsp; &nbsp; - Updated MarkToUnload to go to base class when NPC is ordered to Stay or Patrol.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; - This is an attempt to fix the disappearing NPCs at the bases.

&nbsp;

Version: 20.3.84.x

&nbsp;

&nbsp; &nbsp; - When driving in a vehicle, NPCs will no longer teleport to you after a distance, but does a SetPosition() on a tighter range

&nbsp; &nbsp; - NPCMOD-FT-0045 : Added DespawnNPC MinEffect: \<triggered\_effect trigger="onSelfBuffRemove" action="DespawnNPC, SCore" /\>

&nbsp; &nbsp; - Added new Property for entities, which controls if they run "leader checks" for increase performance. Defaults to True.

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="Hirable" value="false" /\>

&nbsp; &nbsp; - Added new Property for entities, which controls if they can give or process quests. Defaults to true.

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="IsQuestGiver" value="false" /\>

&nbsp;

&nbsp;

Version: 20.2.83.1240

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; - Performance Tweaks:

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled DrawLine in Utils from raycasting path finding

&nbsp; &nbsp; &nbsp; &nbsp; - Disabled Progression on NPCs

&nbsp; &nbsp; - Updated Pathing Cube to disallow non-owners to edit

&nbsp; &nbsp; - Similar change to the SpawnCube with above change

&nbsp; &nbsp; - Added TimeToDie for EntityEnemySDX

&nbsp; &nbsp; - Added DialogAction for AddItemSDX, SCore

&nbsp;

Version: 20.2.60.742

&nbsp;

&nbsp; &nbsp; - Merged khzmusik's fix for infinite resource bug

&nbsp;

&nbsp;Version: 20.2.57.x

&nbsp; &nbsp; - Loot task work.

&nbsp; &nbsp; - SpawnCube breaks after trigger now.

&nbsp;

Version: 20.2.56.x

&nbsp; &nbsp; - Added more enhancements for SpawnCube2SDX. See blocks.xml for examples on advanced configuration.

&nbsp; &nbsp; - Fixed issue with Sleepers not getting the correct buffs on waking up.

&nbsp; &nbsp; - Fixed issue with Attack UAI being locked when target was still visible but not accessible.

&nbsp;

Version: 20.2.55.x

&nbsp; &nbsp; - Fixed issue with bad ray cast, causing NPCs to shoot through doors and walls

&nbsp; &nbsp; - Multiple fixes to the BlockSpawnCube2SDX. This cube will allow you to spawn in a one-time entity.

&nbsp; &nbsp; &nbsp; &nbsp; Example Usage:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="SpawnCube2SDX, SCore" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Will spawn NPC furiousRamsayBristonStart\_FR, give them the buffOrderStay, pathing cube 0, and auto-assigns yourself as their leader --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Config" value="ec=FuriousRamsayBristonStart\_FR;buff=buffOrderStay;pc=0;leader=true" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Will spawn the NPC and ordered to Stay. They do not have a pathing code, no leader --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Config" value="ec=FuriousRamsayBristonStart\_FR;task=stay" /\>

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Note: There is a delay of about 5 seconds on MP servers for the leader to be auto-assigned.

&nbsp;

&nbsp; &nbsp; - Added support for new cvar called FailOnDistance.

&nbsp; &nbsp; &nbsp; &nbsp; - If this cvar is set on the player, all hired NPCs will use this FailOnDistance range, rather than the one hard coded in the utilityai.

&nbsp; &nbsp; &nbsp; &nbsp; - If this cvar is set on the NPC, then that NPC will use that range, instead of the one on the player or utilityai.

&nbsp;

&nbsp;

Version: 20.2.45

&nbsp; &nbsp; - Added IsAlwaysAwake to be false. This allows Sleeping NPCs to be fully awake on spawn in.

&nbsp; &nbsp; &nbsp; &nbsp; XML Property can be toggled with the following line:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SleeperInstantAwake" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="SleeperInstantAwake" value="true" /\>

&nbsp;

&nbsp; &nbsp; - Reduced the Auto-scan for pathing cubes to be a lot smaller (about a block away)

&nbsp; &nbsp; - Default PathingCode is -1, so avoid this number, as its equivalent to not having a code.

&nbsp; &nbsp; - Gave sleeping NPCs hearing for a threhold to wake them up.

&nbsp; &nbsp; - Disable UAI when NPCs are sleeping

&nbsp;

&nbsp; &nbsp; - Slightly changed the consideration for InWeaponRange, to take in effect if it should shoot a player, if it could see it, but not reach it.

\[ XUI \]

&nbsp; &nbsp; - Added a few more bindings to npc stat window

&nbsp;

Version: 20.2.44

&nbsp;

&nbsp; &nbsp; - Added toggle to turn on and off Advanced signs (0-SCore/Config/blocks.xml) to turn off gif / img support&nbsp;

&nbsp; &nbsp; - Moved Sign reading data to a universal class to allow EntityAliveSDX to re-use code

&nbsp; &nbsp; - Added EntityAliveSDX to read from a nearby Pathing Cube

&nbsp; &nbsp; &nbsp; &nbsp; Using the PathingCube (or PathingCube2) blocks, you can place an invisible sign near a sleeper

&nbsp; &nbsp; &nbsp; &nbsp; Once placed, you can configure it as follows

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Task=stay&nbsp; \[ wander, guard, follow \]&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - This will give the nearby EntityAliveSDX a starting order.&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Example, you could put in Task=stay for NPCs that you want to behave like a turret

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Internally, the above tasks gives SCore's based-buffs&nbsp; ( buffOrderStay, buffOrderWander, etc)

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Task can also be used to specify a general buff.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example: https://youtu.be/IuK\_sN3WHZ4

&nbsp;

&nbsp; &nbsp; - Fixed a null ref where NPC following a NPC leader

&nbsp; &nbsp; &nbsp; &nbsp; With this error fixed, the old herd spawner now works. This spawner is a special EntityClass that you can add to your sleeper volume, or in entitygroups, and will spawn multiple entities.

&nbsp; &nbsp; &nbsp; &nbsp; This can be used, for example, to set up a Solider Group, which could have an officer, along with a few grunts. The soldiers will follow the officer around as they would if hired by a player.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; For this to work, you must give them the NPCHired, or equivalent, UAI. These do not need to be hirable by the player, but must contain the follow tasks.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; When you spawn in the SoldierPackMelee entity, it'll spawn the leader and followers.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Example: https://youtu.be/OSlfwuX9r6Y

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; EntityClasses.xml example:

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<append xpath="/entity\_classes"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<entity\_class name="spawnerStub"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Mesh" value="Gore/gore\_block1\_bonesPrefab"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="ModelType" value="Custom"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Prefab" value="Backpack"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Class" value="EntityAliveEventSpawnerSDX, SCore"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Parent" value="Animals"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="TimeStayAfterDeath" value="1"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="IsEnemyEntity" value="false"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="LootListOnDeath" value="banditLoot"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Faction" value="animals"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</entity\_class\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- the Leader is spawned in first, then the Followers. The Followers set their Leader cvar to that of the Leader. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<entity\_class name="SoldierPackMelee" extends="spawnerStub"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Prefab" value="Backpack"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="SpawnSettings" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Leader" value="survivorOfficerDPistol" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Params 2,3. This means that 2 to 3 of each of the followers will be spawned. --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Followers" value="survivorSoldier1Club,survivorSoldier2Knife,survivorSoldier4Machete" param1="2,3"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</entity\_class\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<entity\_class name="SoldierPackRanged" extends="spawnerStub"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Prefab" value="Backpack"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property class="SpawnSettings" \>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Leader" value="survivorOfficerTRifle" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Followers" value="survivorOfficerAK47,survivorOfficerSMG,survivorSoldier1TRifle,survivorSoldier3AK47" /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</property\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</entity\_class\>

&nbsp; &nbsp; &nbsp; &nbsp; \</append\>

&nbsp;

Version: 20.2.43.147

&nbsp;

&nbsp; &nbsp; - Version bump to catch up to the Alpha 20.2

&nbsp;

\[ NPC Fixes \]

&nbsp;

&nbsp; &nbsp; - Due to the refactoring for the damage to block code, some issues are listed as potentially fixed only.

&nbsp;

&nbsp; &nbsp; - NPCMOD-FT-0038&nbsp; &nbsp; &nbsp; &nbsp; NPCs be given the ability to damage blocks

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; Tested:

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action name="MeleeAttackBlock" weight="3"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<task class="AttackTargetEntitySDX, SCore" action\_index="0"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="PathBlockedSDX, SCore"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="TargetType" type="Block"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</action\>

&nbsp; &nbsp; &nbsp; &nbsp; - Recommended that NotPathBlockedSDX, SCore for approach-style tasks

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; - NPCMOD-SP-0071&nbsp; &nbsp; &nbsp; &nbsp; Hired NPC names show up twice above their heads ( Potentially )

&nbsp; &nbsp; - NPCMOD-SP-0062&nbsp; &nbsp; &nbsp; &nbsp; Melee NPCs run max distance away from their target then begin their approach ( Potentially )

&nbsp; &nbsp; - NPCMOD-SP-0075&nbsp; &nbsp; &nbsp; &nbsp; NPCs will get stuck on certain blocks (like trees) ( Potentially )

&nbsp; &nbsp; - NPCMOD-SP-0048&nbsp; &nbsp; &nbsp; &nbsp; NPCs can talk to the player while fighting, until they are hit by an enemy

&nbsp; &nbsp; &nbsp; &nbsp; - Added a call to the UAI System IsEnemyNearBy() call (10 distance).

&nbsp; &nbsp; - NPCMOD-DEDI-0006&nbsp; &nbsp; NPCs can be hired by another player after you've hired them and log out

&nbsp; &nbsp; &nbsp; &nbsp; - Changed the GetLeaderOrOwner() call to just check for existence of cvars as a gap solution,&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; rather than expecting the entity to be online in order for it to be valid.

&nbsp;

&nbsp; &nbsp; - Added a new fun task ( Work in Progress. Don't use in production )

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Allows the entity to place a timed charge on a door --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<action name="DoorBuster" weight="4"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<task class="BreakBlock, SCore" action\_index="0"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="PathBlockedSDX, SCore"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<consideration class="TargetType" type="BlockDoorSecure"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</action\>

&nbsp;

&nbsp; &nbsp; - Many, many UAI tweaks, cleaning up old code, ironing out behaviours.

&nbsp; &nbsp; - Gound work for expanding the available ItemActions 2,3,4.

&nbsp; &nbsp; - Added MeleeSDX to allow non-EntityEnemy's target blocks effectively.

&nbsp;

\[ UI \]

&nbsp; &nbsp; - Fixed the NPCStatWindow to update properly

&nbsp; &nbsp; - Fixed Respondent Name to display

&nbsp;

Version: 20.0.39

&nbsp;

\[ NPC Fixes \]

&nbsp; &nbsp; Initial implementation of Break Blocks functionality.

&nbsp;

\[ Block Changes \]

&nbsp; &nbsp; - Added the ability to trigger SpawnCube when placed by a player.

&nbsp;

&nbsp; &nbsp; Sample XML, which will spawn an empty handed nurse on placement, and ordered to stay:

&nbsp; &nbsp; &nbsp; &nbsp; \<block name="TestSpawnCube"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Extends" value="SpawnCube"/\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="Config" value="ec=npcNurseEmptyHand;buff=buffOrderStay;pc=0" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \</block\>

&nbsp;

Version: 20.0.38

&nbsp;

\[ NPC Fixes \]

&nbsp; &nbsp; NPCMOD-SP-0072&nbsp; Hired NPC names disappear from life bars when you enter a vehicle

&nbsp; &nbsp; NPCMOD-SP-0076&nbsp; Limit opening of doors to IsHuman or IsHired

&nbsp; &nbsp; NPCMOD-SP-0073&nbsp; Hired NPC footsteps can be heard when you hop on a bike and travel

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Also disable footsteps when flying tags is used

&nbsp; &nbsp; NPCMOD-SP-0075&nbsp; Potentially fixed:&nbsp; NPCs will get stuck on certain blocks (like trees)&nbsp;

&nbsp;

&nbsp; &nbsp; Hired NPCs which are ordered to Stay will unload when a chunk is unloaded, and re-load back in.

&nbsp; &nbsp; Merged Food Spoilage patch

&nbsp;

&nbsp;

Version: 20.0.33.1824

&nbsp;

\[ Dialog \]

&nbsp; &nbsp; - Made Dialog requirement Hired simpler

&nbsp;

\[ NPC Fixes \]

&nbsp; &nbsp; - Removed NPCs that were told to guard / stay not to show up in Companion screen

&nbsp; &nbsp; &nbsp; &nbsp; - This leaves room for NPCs that are currently with you.

&nbsp;

\[ Fixes \]

&nbsp; &nbsp; - Fixed a bug with QuickContinue when steam wasn't running at all.

&nbsp;

Version: 20.0.32.x

&nbsp;

\[ Debug Information \]

&nbsp; &nbsp; - Added Logging for when NPC has died, it will display its active buffs in the log file

&nbsp;

\[ NPC Fixes \]

&nbsp; &nbsp; - Fixed an issue where NPCs would get confused when two players were nearby

&nbsp; &nbsp; - Fixed an issue where NPCs wouldn't talk to you without a very long delay after a fight

&nbsp;

Version: 20.0.30.x

&nbsp;

\[ Configuration Change \]

&nbsp; &nbsp; - Disabled Advanced Workstation from being enabled by default

&nbsp;

\[ NPC Fixes \]

&nbsp; &nbsp; - Hired NPCs will drop their backpacks, if anything is in them

&nbsp; &nbsp; - Fixed Bandit loot containers

&nbsp;

&nbsp;

&nbsp;

Version: 20.0.29.x

&nbsp;

\[ Fixes \]

&nbsp; &nbsp; - Fixed null ref when trying to get a block outside of world bounds in GetGamePath.

&nbsp; &nbsp; - Fixed Spook's SkyManager reference with IsBloodMoonVisible.

&nbsp; &nbsp; - Connected progression into lock picking, and adjusted default difficulties ( adjustments in the Configuration Blocks.xml of the SCore)

&nbsp; &nbsp; - Fixed a potential issue with Buried Supplies not working when Trader Protection is removed

&nbsp; &nbsp; &nbsp; &nbsp; - Note to Self: If you want to test Clear Zombies quest, remember to enable Enenmy Spawning. It'll save a lot of confusion.

&nbsp;

\[ XUI Changes \]

&nbsp; &nbsp; - Added new XUiC\_NPCStatWindow for Sirillion hooks

&nbsp; &nbsp; - Fixed issue where a null reference would happen on empty strings.

&nbsp;

\[ Quest Changes \]

&nbsp; &nbsp; - Added NetPackage to better handle GotoPOISDX

&nbsp; &nbsp; - Added Biome Filtering for GotoPOISDX:

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="biome\_filter\_type" value="ExcludeBiome" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="biome\_filter" value="wasteland" /\>

&nbsp; &nbsp; - Added additional debug for GotoPOISDX. Enter in dm mode to see.

&nbsp; &nbsp; - Note: If a quest does not show up on the map, confirm you have nav\_object property inside the objective

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="nav\_object" value="return\_to\_trader" /\>

&nbsp; &nbsp; - Changed GetPOIPrefabs() to GetDynamicPrefabs() for searching for GotoPOISDX

&nbsp; &nbsp; - Fixed null ref when PrefabName was not set.

&nbsp; &nbsp; - Created a QuestUtils static class to share code between NetPackage and GotoPOIS

&nbsp;

\[ NPC Changes \]

&nbsp; &nbsp; - Added hired NPCs to show up in Companions window (Configuration block option to toggle)

&nbsp; &nbsp; - Color adjusted the hired NPCs on compass to match companion window, when enabled.

&nbsp; &nbsp; - Partial hook up for NPCs to earn experience

&nbsp; &nbsp; - If an entity is dead, pass the CanTakeDamage checks. The dead get no reprieve.

&nbsp; &nbsp; - Fixed wander where the position was in the air, causing NPCs to stop trying to move there. &nbsp; &nbsp;

&nbsp; &nbsp; - Hired NPCs will no longer take damage from traps (BlockDamage).&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; If they are smart enough to get paid, they are smart enough to step carefully through barb wire

&nbsp; &nbsp; - If NPCs have anything in their bag (backpack)&nbsp; or loot container (what the player has access too), a bag will drop with the contents.

&nbsp; &nbsp; &nbsp; &nbsp; -&nbsp; If no contents, then no bag drops.

&nbsp;

\[ Buffs.xml Changes \]

&nbsp; &nbsp; - New Buff orders:

&nbsp; &nbsp; &nbsp; &nbsp; buffOrderGuardHere Sets cvar to Order 2, and sets guardPosition to where the player is standing.

&nbsp;

&nbsp; &nbsp; - Updated Buff Order:

&nbsp; &nbsp; &nbsp; &nbsp; buffOrderStay updated to set guardPosition to be where the NPC is standing.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

\[ Dialog Changes \]

&nbsp; &nbsp; - Added new Dialog requirements: &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasPackage, SCore" requirementtype="Hide" value="NPCAnimalBasic" /\> \<\!-- true if this UAI Package is on this NPC--\>

&nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasPackage, SCore" requirementtype="Hide" value="\!NPCAnimalBasic" /\> \<\!-- true if this UAI package is NOT on this NPC --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasTask, SCore" requirementtype="Hide" value="LootBasic" /\> \<\!-- True if this UAI Action Name is on the NPC --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<requirement type="HasTask, SCore" requirementtype="Hide" value="\!LootBasic" /\> \<\!-- True if this UAI Action name is NOT on this NPC --\>

&nbsp;

\[ UAI Changes \]

&nbsp;

&nbsp; &nbsp; - Added new UAI Task called Guard. This task can replae the Stay action using IdleSDX.

&nbsp; &nbsp; &nbsp; &nbsp; - Guard is similar to Stay and can be a replacement for Stay.

&nbsp; &nbsp; &nbsp; &nbsp; - Two new MinEffectActions have been created for this, and is applied by the buff in the SCore's buffs.xml

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - MinEventActionGuardHere : This sets the NPC's guard position to match the player's current position, as well as the direction the player is looking.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - MinEventActionGuardThere: This sets the NPC's guard position to match where the NPC is currently staying, with the look direction the same.

&nbsp; &nbsp; - Added additional feature for the Wander UAI task:

&nbsp; &nbsp; &nbsp; &nbsp; \<task class="WanderSDX, SCore" interest="Loot:cntBirdnest"/\>

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; When interest is specified, there is a 30% chance triggering a TileEntity scan matching the value.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; For example, interest="Loot" will search for all Loot containers in the area, and pick one.

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; If the TileEntity's entry has a :, that further allows filtering based on block name.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<task class="WanderSDX, SCore" interest="Loot:cntBirdnest"/\> \<\!-- scan for any loot container that has a block name that starts with cntBirdNest --\>

&nbsp;

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; If interest is not specified, a standard wander is triggered.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; - Fixed a bug in AttackTarget where an NPC that was told to stay, would take a few steps out of position to attack

&nbsp;

\[ Mecanim Animation \]

&nbsp; &nbsp; - Added simple null check when the entity using Mecanim is invalid.

***
_Created with the Personal Edition of HelpNDoc: [Step-by-Step Guide: How to Turn Your Word Document into an eBook](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-word-docx-file-to-an-epub-or-kindle-ebook/>)_
